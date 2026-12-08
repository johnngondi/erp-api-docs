# Document Templates — Frontend Integration Guide

For the Vue developer building the template designer. This is the contract: what
each endpoint returns, the layout JSON your designer must produce, how to build
the settings forms and Data tab from the registry, and how to preview/print.

**Golden rule:** the backend is the single source of truth. Fetch the registry
and payload schema — never hardcode block lists, field lists, or config options.

All paths are under `/api/v1/app/{company}/property-management/…` and require the
normal auth (Sanctum). `{company}` is the company id in the URL.

> **v2 note for anyone who built against the earlier version of this doc:** the
> block set, the canonical payload shape, and several validated keys all changed.
> `customer_details`, `document_details`, `line_items`, `summary_totals`,
> `qr_code`, `barcode`, `signature` and the old receipt-only `payment_details`
> are **gone** — replaced by per-type blocks (§1). The payload no longer has a
> `customer`/`payment` key — see §2. Read this version fresh rather than diffing.

---

## 0. The mental model

- A template has a **layout**: a JSON tree of **sections** (CSS-grid containers)
  and **blocks** (leaf content units).
- A **section** has `rows × cols` and a list of **cells**; each cell holds one
  child (a block or a nested section).
- A **block** has a `block` type key and a `config` object. What goes in `config`
  is described by that block's `config_schema` from the registry.
- Each block also carries a **`presentation`**: `fields | table | image | qr | text | divider`
  — how to draw it, independent of `is_flow` (whether it paginates). Use it to
  pick the right renderer component; don't infer it from the block key.
- The frontend renders the **palette** and every **settings form** from the
  registry. The **Data tab** is rendered from the payload schema.
- Preview and the real PDF run through the same server renderer, so the preview
  is faithful.

---

## 1. Load the palette + settings schema — `registry`

```
GET …/settings/documents/templates/registry?document_type=facility_invoice
```

```jsonc
{
  "data": {
    "document_type": "facility_invoice",
    "blocks": [
      {
        "key": "tenant_details",
        "label": "Tenant details",
        "description": "Tenant name, contacts, unit",
        "icon": "user",
        "presentation": "fields",
        "is_flow": false,
        "document_types": ["facility_invoice", "facility_receipt", "facility_credit_note"],
        "allowed": true,
        "available_fields": [
          { "key": "tenant.name", "default_label": "Tenant name", "data_path": "tenant.name", "type": "string", "format": null },
          { "key": "tenant.lease_id", "default_label": "Lease", "data_path": "tenant.lease_id", "type": "string", "format": null },
          { "key": "tenant.tax_pin", "default_label": "KRA PIN", "data_path": "tenant.tax_pin", "type": "string", "format": null },
          { "key": "tenant.phone", "default_label": "Phone", "data_path": "tenant.phone", "type": "string", "format": null },
          { "key": "tenant.email", "default_label": "Email", "data_path": "tenant.email", "type": "string", "format": null },
          { "key": "tenant.unit", "default_label": "Unit", "data_path": "tenant.unit", "type": "string", "format": null },
        ],
        "config_schema": {
          "heading_text": { "type": "string", "label": "Heading text", "default": null },
          "show_labels": { "type": "boolean", "label": "Show field labels", "default": true },
          "show_empty_fields": { "type": "boolean", "label": "Show empty fields as \"Not Available\"", "default": null },
          "label_position": { "type": "enum", "label": "Label position", "options": ["left", "top"], "default": "left" },
          "font_size": { "type": "number", "label": "Font size", "default": 9, "min": 6, "max": 24 },
          "align": { "type": "enum", "label": "Alignment", "options": ["left", "center", "right"], "default": "left" },
          "fields": { "type": "field_list", "label": "Fields to show", "options": ["tenant.name", "…"], "default": ["tenant.name", "…"] },
          "field_labels": { "type": "label_map", "label": "Field label overrides", "default": {} },
        },
      },
      // … one entry per block valid for this document type — see §1.1 for the full 25-block catalog
    ],
    "default_page_setup": {
      "paper": "A4",
      "orientation": "portrait",
      "margins": { "top": 15, "right": 15, "bottom": 15, "left": 15 },
      "repeat_header": true,
    },
  },
}
```

- **Palette** = `data.blocks` (each has `label`, `description`, `icon`,
  `presentation`, `is_flow`). Only blocks valid for the type are returned.
- **Settings form** for a selected block = render a control per `config_schema`
  entry (see §4).
- `default_page_setup` seeds the Page tab when starting a new template.

> Re-fetch the registry when the user switches `document_type`.

### 1.1 The 35 blocks

**Shared / layout — all six types**

| Key | Presentation | Fields / config |
| --- | --- | --- |
| `logo` | image | `company.logo_url`; `max_height_mm`, `min_height_mm` (bounds the `<img>` itself — distinct from the `style.min_height` every block also accepts, §4.3), `align`, `source_url` (absolute http(s) URL that replaces the company logo for this template; `""` = use `company.logo_url`; other schemes are a `422`) |
| `company_header` | fields | `company.name`, `.tax_pin`, `.address`, `.phone`, `.email`, `.website`, `.tagline`. No logo toggle — logo is its own block. |
| `document_title` | text | The document's own name in large type — `document.title`, overridable per template. See §1.4 |
| `free_text` | text | `heading_text` + static `content` |
| `divider_line` | divider | `orientation`, `line_color`, `line_width`, `margin_top`/`margin_bottom` (px nudge, not a flow margin) |

**Party blocks**

| Key | Types | Fields |
| --- | --- | --- |
| `landlord_details` | invoice, receipt, credit note, lpo, remittance | `landlord.name`, `.tax_pin`, `.phone`, `.email`, `property.name`, `.address`, `.lr_number` |
| `tenant_details` | invoice, receipt, credit note | `tenant.name`, `.lease_id`, `.tax_pin`, `.phone`, `.email`, `.unit` |
| `vendor_details` | lpo | `vendor.name`, `.tax_pin`, `.phone`, `.email`, `.address` |

**Per-type detail blocks** (fixed `document.*` fields, no per-type variance in the class)

| Key | Type | Fields |
| --- | --- | --- |
| `invoice_details` | invoice | `document.number`, `.issued_at`, `.due_at`, `.status`, `.currency` |
| `credit_note_details` | credit note | `document.number`, `.issued_at`, `.status`, `.currency`, `.invoice_number` |
| `receipt_details` | receipt | `document.number`, `.issued_at`, `.served_by`, `.status`, `.currency` |
| `lpo_details` | lpo | `document.number`, `.issued_at`, `.due_at` (delivery), `.status`, `.currency` |
| `lpo_title` | lpo | `lpo.title` (the order's title: a direct LPO's as entered, a workflow LPO's copied from its request), `document.notes` |

**Content blocks**

| Key | Types | Presentation | Notes |
| --- | --- | --- | --- |
| `fiscal_qr` | invoice, credit note | qr | Fixed to `document.verify_url`; config `size_mm`, `align`, `caption`, `show_cu_invoice_number`, `show_cu_serial_number` (stacks `document.cu_invoice_number`/`.cu_serial_number` beneath the code) |
| `document_notes` | invoice, credit note, lpo | text | Binds `document.notes` |
| `invoice_items` | invoice | table, **flow** | `items.notes`, `.quantity`, `.amount`, `.tax`, `.total`. Meter photos are no longer drawn in the table. `show_utility_readings` was removed, and sending it is now a 422. Use `meter_reading_images` instead |
| `meter_reading_images` | invoice | image, **flow** | Large previous/current meter photos. There is one group per `items[]` entry where `is_utility_bill` is true and at least one reading has an `image_url`. The group is titled with the item description, plus `· Meter {meter.number} ({meter.name})`. Below the title, "Previous reading" (left) and "Current reading" (right) sit side by side, each with `Reading: {value} · {read_at}`, then `Consumption: {consumption}`. A side with no photo shows a "No photo captured" box. On a first bill the line has no previous reading, so the previous side is the meter's initial reading (`previous_reading.is_initial_reading: true`, no photo, no date): its box reads "No photo (initial reading)", its value line `Initial reading: {value}`, and `consumption` is the current reading minus it. The group still shows only when the current reading has a photo. An invoice with one utility line per meter gets one group per line. An `image_url` is only set when the photo file actually exists in storage. A reading whose upload row survives but whose file is gone counts as "no photo". When no utility item has a stored photo the block renders nothing. That includes its heading and any border, background, padding or min-height set on it, so on an ordinary invoice it leaves no trace. It has no `fields` list. Config: `heading_text` (default "Meter readings"; `""` hides it), `font_size`, `image_height_mm` (20–150, default 70), `show_reading_values`, `show_consumption`, `show_meter_details` (all default true). Place it wherever the images should appear, e.g. right after `invoice_items` or at the end of the document. Existing invoice templates were migrated to include it directly below their items table |
| `credit_note_items` | credit note | table, **flow** | `items.notes`, `.quantity`, `.amount`, `.tax`, `.total` |
| `lpo_items` | lpo | table, **flow** | `items.title`, `.notes`, `.quantity`, `.amount`, `.tax`, `.total` |
| `totals` | invoice, credit note, lpo | fields | `totals.amount`, `.tax`, `.total`, `.paid`, `.balance` — **no receipt**. Renders through the shared field-list, so every fields-styling key applies; registry defaults keep the classic look (`value_align: "right"`, `field_styles: { "totals.total": { bold: true } }`), both editable per template |
| `tax_summary` | invoice, credit note, lpo | table | `tax_summary.name`, `.rate`, `.taxable`, `.tax` |
| `payments` | invoice | table | `payments.type`, `.number`, `.date`, `.method`, `.reference`, `.amount` |
| `invoice_ageing` | invoice | table | `ageing.label`, `.amount`; `bucket_layout` (`columns` default \| `rows`) — `columns` transposes the table into the classic ageing analysis: one column per bucket, amount beneath its label |
| `mobile_money` | invoice | table | `mobile_money.paybill_number`, `.account_number`, `.bank_name`, `.component` — how to pay by M-Pesa paybill (see §2.1 for which paybill is chosen); same `display` option as `payment_details`; **hidden entirely** (no box) when the invoice has no paybill rows |
| `payment_details` | invoice | table | `bank_accounts.component`, `.bank_name`, `.branch`, `.account_name`, `.account_number`, `.paybill_number` — where to pay; `display` (`fields` default \| `table`) — `fields` renders each account as an inline label/value group (the tenant_details look), `table` keeps the column grid |
| `bank_account_details` | receipt | fields | `payment_account.bank_name`, `.branch`, `.account_name`, `.account_number` — where the payment landed |
| `payment_transactions` | receipt | table | `transactions.transaction_date`, `.transaction_number`, `.method`, `.amount` |
| `invoice_allocations` | credit note, receipt | table | `allocations.invoice_number`, `.invoice_date`, `.invoice_total`, `.allocated`, `.balance` |
| `component_allocations` | receipt | table | `component_allocations.component`, `.amount` — what the receipt settled per charge, VAT included as a final row. Config adds `show_total_row` (default true), `total_label` (default "Total"); `show_row_numbers` defaults to **false**. Draw the total as a footer row from `totals.allocated`, bold, spanning every column but the last |
| `signatories` | **lpo only** | fields | See §1.3 |
| `payee_details` | payment voucher | fields | `payee.name`, `.tax_pin`, `.address` — who the voucher pays |
| `voucher_details` | payment voucher | fields | `document.number`, `.issued_at` (the voucher's date), `.credit_account`, `.method`, `.reference`, `.paid_at`, `.status` |
| `voucher_paid_into` | payment voucher | fields | `paid_into.bank_name`, `.branch`, `.account_name`, `.account_number`: the payee's account the voucher pays into (its credit account). `heading_text` defaults to "Paid into" |
| `voucher_paid_from` | payment voucher | fields | `paid_from.bank_name`, `.branch`, `.account_name`, `.account_number`: the company's account it is paid from (its debit account). `heading_text` defaults to "Paid from". For both: a template with no `heading_text` prints the default; a cleared one (`""`, stored as `null`) prints none |
| `voucher_items` | payment voucher | table, **flow** | `items.transaction_date`, `.property`, `.memo`, `.total`, `.payable`, `.paid` + data-driven withholding columns and a total-paid footer — see §1.6 |
| `sign_off` | payment voucher, remittance | sign_off | Rows of labelled fill-in slots — see §1.5 |
| `remittance_details` | remittance | fields | `document.number`, `landlord.name`, `property.name`, `document.period`, `.memo`, `.issued_at`, `.status` |
| `remittance_summary` | remittance | fields | `summary.is_advance`, `.total_collections`, `.total_expenses`, `.advance_remittances`, `.total_withheld`, `.total_remitted` |
| `remittance_collections` | remittance | table, **flow** | `collections.receipt_number`, `.transaction_date`, `.credit_account`, `.method`, `.reference`, `.tenant`, `.amount` |
| `remittance_expenses` | remittance | table, **flow** | `expenses.bill_number`, `.transaction_date`, `.reference`, `.supplier`, `.service`, `.amount` |

Only the `is_flow: true` blocks paginate: the `*_items` tables (`invoice_items`,
`credit_note_items`, `lpo_items`, `voucher_items`), `remittance_collections`,
`remittance_expenses` and `meter_reading_images`. Every other table block is fixed-height (use
`min_rows` if you want it to look populated regardless — §4.3).

### 1.2 Resolving `presentation` → renderer component

Dispatch on `presentation`, never on the block `key` — the backend can add a
new block to any of these seven buckets without a frontend change as long as you
resolve this way:

| `presentation` | What it draws | Data it reads |
| --- | --- | --- |
| `fields` | A label/value list (vertical, or `label_position: "top"`), one row per entry in `config.fields`, in that order. An empty value keeps its row and draws a faded "Not Available" — see §4.4 | `data_get(payload, field.key)` for each of the block's `available_fields[]` |
| `table` | A header row (from `config.fields`) + one row per item in the payload array the block is bound to (`items`, `tax_summary`, `payments`, `ageing.buckets`, `bank_accounts`, `payment_account`-adjacent `transactions`, `allocations` — see §2.1 for which array each block reads) | The matching top-level payload array; `config.min_rows`/`min_row_height` pad blank trailing rows so a short table still looks ruled |
| `image` | `logo`: a single `<img>`. `meter_reading_images`: a captioned pair of photos per utility line; on a first bill the previous side is a "No photo (initial reading)" box over `Initial reading: {value}` (see §1.1) | `logo`: `payload.company.logo_url`, sized by `config.max_height_mm`/`min_height_mm`. `meter_reading_images`: `payload.items[]` readings, sized by `config.image_height_mm` |
| `qr` | A generated QR code + optional caption/CU-number lines (today only `fiscal_qr`) | `payload.document.verify_url` (+ `.cu_invoice_number`/`.cu_serial_number` when their `show_*` toggles are on) |
| `text` | Free-flowing text — `free_text`'s static `config.content`, `document_notes`'s `payload.document.notes`, or `document_title`'s big document name | Static config for `free_text`; a payload field for `document_notes` and `document_title` (see §1.4) |
| `sign_off` | Rows of labelled fill-in slots to sign by hand — one `<tr>` per `config.rows[]`, one cell per `cells[]`, each drawn as `Label: value` or `Label: ______` with the rule filling the rest of the cell | `data_get(payload, cell.source)` for bound cells; unbound cells draw a rule (see §1.5) |
| `divider` | A horizontal or vertical rule, no data binding | none — `config.orientation`/`line_color`/`line_width`/`margin_top`/`margin_bottom` only |

`signatories` is the one exception: it reports `presentation: "fields"` but has
no `available_fields`/`config.fields` at all — its N signature boxes are fully
computed server-side from `payload.approval_chain[]` (§1.3). Detect it by
`key === "signatories"`, not by presentation, and render it as its own
component.

### 1.3 `signatories` (LPO only)

Not a fields/table hybrid - it renders one signature box per entry of
`payload.approval_chain[]` (§2.1). Every entry is an approver whose step is
marked `signs_document_signature` (on the procurement request step template, or
the approval template step for a direct LPO); the creator is never in it. An
empty chain prints nothing.

| Config | Type | Default | Meaning |
| --- | --- | --- | --- |
| `signatory_count` | number, 1–8 | 3 | A cap: the **last** N entries print, in chain order |
| `show_date` | boolean | true | Show the date under each name |

Each box: the signature image (`entry.signature`, a PNG data URL) or a blank
signing line when it is null, the name in bold, `entry.role`, then the date.
Boxes are spread across the block: 1 → right; 2 → left and right; 3+ → first
left, last right, the rest centred. The Created/Reviewed/Approved labels and the
`align` option are gone.

### 1.4 `document_title` (all types)

The document's own name in large type — a master block alongside `logo` and
`company_header`. It reads `payload.document.title`, which every mapper supplies
as a constant per type (TAX INVOICE, RECEIPT, CREDIT NOTE, LOCAL PURCHASE ORDER,
PAYMENT VOUCHER, REMITTANCE ADVICE).

| Config | Type | Default | Meaning |
| --- | --- | --- | --- |
| `text` | string | `null` | Overrides `document.title` for this template; empty means use the payload |
| `uppercase` | boolean | `true` | Uppercase the rendered title |
| `font_size` | number, 8–48 | 18 | Point size |
| `align` | enum | `left` | Alignment |

### 1.5 `sign_off` (payment voucher, remittance)

Rows of labelled slots that get signed or filled in by hand. The same block is
used more than once per document — the voucher's default layout has one for
"Approval details" and one for "Recipient details" — so drive everything from
`config`, never from the block key.

```json
"config": {
    "heading_text": "Approval details",
    "rows": [
        {"cells": [
            {"label": "Prepared By", "source": "signoff.prepared_by"},
            {"label": "Sign",        "source": null},
            {"label": "Date",        "source": "signoff.prepared_at"}
        ]}
    ]
}
```

| Config | Type | Default | Meaning |
| --- | --- | --- | --- |
| `rows` | list | `[]` | The rows; see below |
| `heading_text` | string | `null` | Block heading |
| `font_size` | number, 6–24 | 9 | Point size |
| `row_height` | number, 4–40 | 10 | Row height in mm — the writing space |
| `align` | enum | `left` | Alignment |

The row editor needs: add/remove row, add/remove cell, a text input per cell
label, and a source picker per cell offering the block's `available_fields[]`
(`signoff.prepared_by`, `signoff.prepared_at`) plus a "leave blank" option.
Read the bounds from `config_schema.rows` (`max_rows`, `max_cells`, `sources`)
rather than hardcoding them — the server rejects anything past them, along with
a blank label, a label over 60 characters, or a `source` outside `sources`.

**Recommended "add row" default:** three blank cells labelled `Name`, `Sign`,
`Date`, matching the rows already in the seeded layout, so a user adding a row
gets something shaped like the ones above it.

A cell whose `source` is `null` — or whose bound value is missing from the
payload — renders as a ruled line to write on, not as an empty gap. The label
shrinks to its own text and the rule takes every remaining pixel of the cell, so
the lines in a row all end flush with their cell edges rather than being short
stubs of a fixed width.

### 1.6 `voucher_items` withholding columns

`voucher_items` is the one table whose column set is not fully described by
`config.fields`. Withholdings vary per bill, so the payload carries
`withholding_columns` (an ordered list of tax names) and each row carries a
`withholdings` map keyed by those names. Render one extra column per entry,
inserted directly after the `items.total` column — or appended last when that
column is not selected — printing an em dash where a row has no value for it.

| Config | Type | Default | Meaning |
| --- | --- | --- | --- |
| `withholding_columns` | enum `per_tax`/`total`/`none` | `per_tax` | One column per tax, one combined column (reading `items.withheld`), or none |
| `withholding_total_label` | string | `Withheld` | Header for the combined column |
| `show_total_row` | boolean | `true` | Show the footer total row |
| `total_label` | string | `Total Amount Paid` | Footer label; the value is `payload.totals.paid` |

The footer total is the voucher's own total, not a re-sum of the visible rows — so
do not recompute it client-side.

### 1.7 Payment voucher: number and date, and bank details

A voucher reads like an invoice or a receipt at the top. The voucher number and date sit directly
under the title in a `voucher_details` block with no heading and the fields `document.number` and
`document.issued_at`. `document.issued_at` is the voucher's own date. `document.paid_at` stays
blank until the voucher is paid.

Two blocks show the bank accounts in full (bank, branch, account name, account number):

- `voucher_paid_into`: the payee's account the money goes into.
- `voucher_paid_from`: the company's account it is paid from.

The stock voucher layout uses all of this. That layout only applies to companies set up from now
on. A company's saved voucher template is never changed for it: rearrange it in the designer by
adding the two bank blocks and a heading-less `voucher_details` (number and date) under the title.

---

## 2. Build the Data tab — `payload-schema`

```
GET …/settings/documents/templates/facility_invoice/payload-schema
```

```jsonc
{
  "data": {
    "document_type": "facility_invoice",
    "schema": {
      "company.name": "string",
      "company.logo_url": "image",
      "landlord.name": "string",
      "property.name": "string",
      "tenant.tax_pin": "string",
      "document.number": "string",
      "document.issued_at": "date",
      "items": "array",
      "items.notes": "string",
      "items.rate": "money",        // the monthly figure for everything under the component
      "items.tax_label": "string",  // the tax's name, e.g. "16% S"; items.tax is the money
      "items.amount": "money",      // rate x quantity, as billed
      "totals.total": "money",
      "tax_summary": "array",
      "payments": "array",
      "ageing.label": "string",
      "bank_accounts": "array",
      "mobile_money": "array",
      // … full dot-path map, see §2.1 for the shape per type
    },
    "sample": {
      "company": { "name": "Savanna Hardware Ltd", "tax_pin": "P051443821R", "logo_url": null },
      "landlord": { "name": "Kariuki Estates Ltd" },
      "property": { "name": "Westlands Court" },
      "tenant": { "name": "Wanjiku Traders", "tax_pin": "P051234567X" },
      "document": { "number": "INV0481", "issued_at": "10 Jun, 2026" },
      "items": [
        { "notes": "Rent — June 2026", "quantity": 1, "amount": "43,860.00", "total": "50,877.60" },
      ],
      "totals": { "amount": "43,860.00", "total": "50,877.60" },
      // …
    },
  },
}
```

- `schema` is a flat `dot-path → type` map. Build the Data tab tree by splitting
  on `.`. `items.*`/`tax_summary.*`/`payments.*`/etc. keys describe the per-row
  columns of their respective arrays.
- A field is **bound** when its key appears in some block's `config.fields` in the
  current layout — use that to render the "used / available" indicators.
- `sample` is the same fake payload the server uses for preview — when the
  template belongs to a company with real letterhead data, `sample.company`
  reflects it (name/PIN/address/logo), so the designer preview shows the user's
  own branding from the first render, not a placeholder.

Field `type` values: `string | money | date | datetime | image | number | array | badge`.

> **`badge` values are objects**, not strings: `{ value, label, color }`, where
> `color` is a semantic name (`success | warning | danger | primary | secondary | info`)
> taken from the status enum. Renderers draw them as colored pills — the shared
> field-list does this for `document.status` on every `*_details` block — and
> the Data tab shows the `label`.

### 2.1 Canonical payload shape (per top-level key)

```
company:        { name, tax_pin, address, phone, email, website, tagline, logo_url }
landlord:       { name, tax_pin, phone, email }
property:       { name, address, lr_number, city, country }
tenant:         { name, lease_id, tax_pin, phone, email, unit }        # invoice/cn/receipt
vendor:         { name, tax_pin, phone, email, address }               # lpo
document:       { number, raw_number, issued_at, due_at, status, notes, currency,
                   invoice_number, cu_invoice_number, cu_serial_number, verify_url, served_by }
                # status is a badge object { value, label, color }, not a string
items[]:        { description, notes, quantity, unit_price, amount, tax, tax_rate, total,
                   is_utility_bill,
                   previous_reading: { value, read_at, image_url, is_initial_reading },
                   current_reading:  { value, read_at, image_url },
                   meter: { name, number, initial_reading },  # null when the item has no reading
                   consumption }               # current − previous value, or null
                # utility lines: a first bill has no previous reading, so previous_reading is
                # the meter's initial_reading { value, read_at: null, image_url: null,
                # is_initial_reading: true } and consumption = current − initial_reading.
                # previous_reading is null only when the meter has no initial_reading
                # invoice/cn: lines with the same component, quantity and notes print as one
                # row with unit_price/amount/tax/total summed (tax_rate null if they differ).
                # The same component billed again with different notes keeps its own row.
                # Utility-bill lines are never merged
totals:         { amount, tax, total, paid, balance }
tax_summary[]:  { name, rate, taxable, tax }
payments[]:     { type, number, date, method, reference, amount }      # invoice
allocations[]:  { invoice_number, invoice_date, invoice_total, allocated, balance }  # cn/receipt
component_allocations[]: { component, amount }                        # receipt — one row per lease
                # component (net), then a final "VAT" row when tax > 0. Cancelled receipt
                # allocations are excluded. Grand total is totals.allocated
ageing:         { as_at, buckets: [ { label, amount } ] }              # invoice
bank_accounts[]:{ component, bank_name, branch, account_name, account_number }  # invoice —
                # filtered to THIS invoice: only accounts collecting a component that is on the
                # items (catch-all accounts always qualify, labeled "All charges"); each distinct
                # account appears once, `component` listing the invoiced components it collects;
                # also carries paybill_number (the bank's paybill, or null)
mobile_money[]: { component, bank_name, paybill_number, account_number }  # invoice —
                # the property has its own `facilities.paybill_number` → one row:
                # that paybill, account_number = `facilities.paybill_account_number`
                # when set, else the invoice number (INV0481),
                # component "All charges", bank_name null. Who holds the
                # collection account plays no part.
                # Otherwise → one row per bank_accounts[] row whose bank has a
                # paybill_number, account_number = that bank account's number,
                # except an account with `has_integration`: its account_number
                # is `<integration_account_number><delimiter><invoice id or
                # lease_id>` (e.g. 7770001#481); bank_accounts[] still shows the
                # real account number.
                # Empty array when no paybill is known (the block is then hidden)
payment_account:{ bank_name, branch, account_name, account_number }    # receipt
transactions[]: { transaction_date, transaction_number, method, amount }  # receipt
lpo:            { title }                                              # lpo
approval_chain[]: { name, role, date, signature }                     # lpo — signers only, see §1.3
signoff:        { prepared_by, prepared_at }                           # voucher, remittance
withholding_columns[]: [ "WHT Professional", … ]                       # voucher — see §1.6
summary:        { is_advance, total_collections, total_expenses,
                   advance_remittances, total_withheld, total_remitted }  # remittance
collections[]:  { receipt_number, transaction_date, credit_account, method,
                   reference, tenant, amount }                          # remittance
expenses[]:     { bill_number, transaction_date, reference, supplier, service, amount }  # remittance
```

`items[]` on a payment voucher is its own shape:
`{ transaction_date, property, memo, total, withheld, payable, paid, withholdings }`,
where `withholdings` is a map keyed by the names in `withholding_columns` (§1.6).

There is **no `customer` key and no `payment` key** — those were replaced by
`tenant`/`landlord` and `payment_account`/`payment_details`/`bank_account_details`
respectively. `document.number` is a formatted, zero-padded id
(`INV0001`/`CN0112`/`RCP0481`/`LPO0219`/`PV0193`/`REM0212`) computed at render
time — don't expect it to match any number you send elsewhere. `document.title`
is a constant per type, and is what `document_title` prints by default.

---

## 3. The layout JSON you produce

This is what you POST/PATCH as `layout`. The root node is a **section**.

### Section node

```jsonc
{
  "type": "section",
  "rows": 1, // integer ≥ 1
  "cols": 2, // integer ≥ 1
  "flow": false, // true only for a *_items flow section
  "style": {
    // all optional
    "spacing": 8, // number; grid gap AND section padding, in px
    "background_color": "#e7f3f3", // "#rrggbb" or "" (transparent); adds 6px radius
    "min_height": 25, // mm — forces the section to at least this tall (§4.3)
    "margin_top": 0, // px
    "margin_bottom": 0, // px
    "label": "Header", // designer-only, never rendered
    "vertical_dividers": [
      { "after_col": 1, "line_color": "#ced5de", "line_width": 1, "margin_left": 0, "margin_right": 0 }
    ],
    "horizontal_dividers": [
      { "after_row": 1, "line_color": "#ced5de", "line_width": 1 }
    ],
  },
  "cells": [
    {
      "row": 1,
      "col": 1, // 1-based, within the grid
      "row_span": 1,
      "col_span": 1,
      "valign": "top", // top | middle | bottom
      "manual_page_break_before": false, // force a page break before this cell
      "child": {
        /* block or nested section, or null for an empty cell */
      },
    },
  ],
}
```

### Block node

```jsonc
{
  "type": "block",
  "block": "tenant_details", // a key from the registry, allowed for this type
  "config": {
    "heading_text": "Billed to",
    "show_labels": true,
    "fields": ["tenant.name", "tenant.tax_pin"],
    "field_labels": { "tenant.tax_pin": "PIN Number" },
    // presentational extras (see §4.2) may be added to any block's config
    "text_spacing": 6,
    "background_color": "#ffffff",
  },
  "style": {
    // optional — box border and/or min-height, see §4.2/§4.3
    "border_enabled": true,
    "border_color": "#cbd5e1", // "#rrggbb"
    "border_width": 1, // px
    "border_sides": ["bottom"], // subset of top|right|bottom|left; empty/absent = all four
    "min_height": 20, // mm
  },
}
```

Rules the server enforces (so enforce them in the editor too):

- `rows`/`cols` ≥ 1; every cell's `row`/`col` within bounds; spans must not
  overflow the grid; **cells must not overlap**.
- `block` must exist in the registry **and be allowed for the document type**.
- Every key in `config.fields` (and every key of `config.field_labels`) must be
  one of that block's `available_fields[].key`.
- `config` may contain the keys in the block's `config_schema` **plus** the shared
  presentational keys (§4.2), each with the right value type. Any other key is a
  `422`.
- **Numeric config values are clamped into their spec's `min`/`max`, not
  rejected** — if your editor already clamps client-side, the two will agree; if
  you send an out-of-range number anyway, the server silently clamps it and the
  *saved* template reflects the clamped value (re-read the response, don't
  assume an echo of what you sent).
- `style` (on a section or a block) and `manual_page_break_before` (on a cell) are
  validated strictly — unknown keys / bad colors are rejected (not clamped).
  Colors are `#rgb`/`#rrggbb` (or `""` for "none"); divider `after_col`/`after_row`
  must be inside the grid.

Only blocks with `is_flow: true` (the three `*_items` blocks) paginate; put one
in a section you mark `"flow": true`. Other blocks stay on their page. Use a
cell's `manual_page_break_before: true` to force a hard page break before a
root-level section.

---

## 4. Rendering settings forms from `config_schema`

Map each `config_schema` entry to a control by its `type`:

| `type`       | Control                         | Notes                                                                      |
| ------------ | -------------------------------- | --------------------------------------------------------------------------- |
| `string`     | text input                      |                                                                            |
| `text`       | textarea                        | e.g. `free_text.content`                                                   |
| `boolean`    | toggle                          | `default` is a bool                                                        |
| `number`     | number input                    | honour `min`/`max` — the server clamps anyway, but match it client-side    |
| `enum`       | select / segmented              | choices in `options`                                                       |
| `field_list` | checkbox list                   | `options` = selectable field keys; value is the **ordered** subset to show |
| `label_map`  | per-field label override inputs | object `{ fieldKey: "Custom label" }`                                      |
| `color`      | color picker                    | value is `#rgb`/`#rrggbb`, or `""` for none                                |
| `url`        | text input                      | absolute `http(s)` URL, or `""` for unset; other schemes are rejected      |

The special keys you'll touch most:

- **`fields`** — which `available_fields` are shown, **in that order** (the
  renderer honours the list's order, so reordering in the designer reorders the
  PDF). Omit it to mean "all defaults"; an explicit `[]` means "show none". For
  table-presentation blocks these are the **columns**.
- **`field_labels`** — per-field label overrides (see §5).
- **`show_empty_fields`** — boolean, and the only key whose `default` is `null`.
  `null` means *auto*: a `fields`-presentation block draws empty values as a
  faded "Not Available" row when `config.fields` is an explicit list, and drops
  them when it is absent ("all defaults"). Set it to `true`/`false` to force
  either behaviour. See §4.4 for the canvas mirror.
- Common appearance keys present on most blocks: `heading_text`, `show_labels`,
  `label_position`, `font_size`, `align`, `show_empty_fields`.

Block-specific extras you'll see in `config_schema`:

- `logo`: `align`, `max_height_mm`, `min_height_mm`, `source_url` (absolute URL logo override)
- `fiscal_qr`: `size_mm`, `align`, `caption`, `show_cu_invoice_number`, `show_cu_serial_number`
- `divider_line`: `orientation` (`horizontal|vertical`), `line_color`, `line_width`, `margin_top`, `margin_bottom`
- `free_text`: `content`
- `signatories`: `signatory_count`, `show_date` (§1.3)
- `component_allocations`: `show_total_row` (default true), `total_label` (default "Total"), and `show_row_numbers` defaulting to **false** here
- **Every table-presentation block** (`invoice_items`, `credit_note_items`,
  `lpo_items`, `tax_summary`, `payments`, `invoice_ageing`, `payment_details`,
  `mobile_money`, `payment_transactions`, `invoice_allocations`, `component_allocations`): `min_rows`, `min_row_height`,
  `show_row_numbers`, `zebra`, `background_color` (header fill), `label_color`
  (header text), `table_borders` (`horizontal` default | `vertical` | `all` |
  `none` — which cell rules draw), `table_border_color` (recolors the drawn
  rules; empty = default greys), `corner_radius` (px, 0–24 clamped — rounds the
  table's corners; 0 = square), plus `bucket_layout` on `invoice_ageing` only
  (§1.1).
- `meter_reading_images`: `heading_text`, `font_size`, `image_height_mm`,
  `show_reading_values`, `show_consumption`, `show_meter_details` (§1.1).

Always read `default` from the schema to initialize a freshly-dropped block.

### 4.2 Shared presentational keys & styling

Beyond each block's own `config_schema`, the server accepts a **global set of
presentational keys** on any block's `config`, plus `style` objects on sections
and blocks. Don't hardcode these against a block — they're accepted everywhere and
rendered where they make sense.

**Presentational `config` keys (any block):**

| Key                   | Type     | Effect                                                            |
| --------------------- | -------- | ---------------------------------------------------------------- |
| `text_color`          | color    | Value text color                                                 |
| `label_color`         | color    | Label text color                                                 |
| `background_color`    | color    | Block background fill (`""` = transparent)                       |
| `text_spacing`        | number   | 0–16 → line-height `1.2 + clamp(x,0,16)/20`                       |
| `label_width_balance` | number   | −4…4, shifts the label/value column split (0 = balanced)         |
| `label_align`         | enum     | `left\|center\|right` — label alignment                          |
| `value_align` / `text_align` | enum | value alignment                                              |
| `padding`             | number   | 0–48 px (clamped); explicit inner padding, overriding the automatic 6px a fill/border adds — `0` removes it, and it applies even with no fill/border |
| `field_styles`        | map      | `{ fieldKey: { bold?: bool, color?: hex, font_size?: pt, separator?: bool, separator_width?: px } }` — per-field value emphasis and an optional horizontal rule under that field's row, rendered on fields-presentation blocks (payment_details' inline display included); `font_size` clamps to 6–24, `separator_width` to 1–8 (absent = 1), keys must be that block's fields, anything else is a `422` |

Legacy aliases still accepted: `label_size_balance` (→ `label_width_balance`),
`field_label_overrides` (→ `field_labels`).

When a block sets a `background_color` or a border (below), the renderer adds a
`6px` radius + `6px` padding to the block box automatically. Table-presentation
blocks paint their own header surface, so a block-level `background_color` only
tints the table header, not the whole box.

**Section `style`**: `spacing` (gap **and** padding), `background_color`,
`min_height` (mm), `margin_top`/`margin_bottom` (px), `label` (designer-only,
ignored at render), `vertical_dividers[]` (`after_col`, `line_color`,
`line_width`, `margin_left`, `margin_right` — the last two nudge the divider
sideways, they don't add flow spacing), `horizontal_dividers[]` (`after_row`,
`line_color`, `line_width`).

**Block `style`**: `border_enabled`, `border_color`, `border_width`,
`border_sides[]` (subset of `top|right|bottom|left`; empty/absent = all four),
`min_height` (mm — forces the block's box to exist and be at least this tall,
even with no border/background set).

**Cell `manual_page_break_before`**: `true` forces a page break before the cell.

### 4.3 Min-height & blank-row padding

Two independent mechanisms, both mm-based:

| What | Where | Effect |
| --- | --- | --- |
| A section or block looking too short | `style.min_height` | CSS `min-height` on the section/block box |
| A table looking sparse | `config.min_rows` + `config.min_row_height` | Pads blank rows up to `min_rows`, each `min_row_height` tall, so the table keeps a consistent ruled cadence regardless of row count |

Use both on a facility's first invoice — a 2-line invoice with `min_rows: 8` on
`invoice_items` and `min_height: 90` on its section prints with the same
visual weight as a full one.

### 4.4 Empty fields — "Not Available"

A `fields`-presentation block no longer silently skips a field whose value is
empty (`null`, `""` or `[]`). It keeps the row, draws the label as usual, and
puts a faded, italic "Not Available" where the value would be — so a reader can
tell the field is missing from the *data*, not from the *document*.

When this applies, in the renderer and on your canvas:

| `config.show_empty_fields` | `config.fields` | Empty rows |
| --- | --- | --- |
| absent / `null` (auto) | an explicit list | **shown** as "Not Available" |
| absent / `null` (auto) | absent ("all defaults") | dropped, as before |
| `true` | either | **shown** |
| `false` | either | dropped |

The reasoning: an explicit `config.fields` means someone put that field on the
document on purpose, so its absence is worth stating. A block still sitting on
"all defaults" was never curated, so it keeps the quieter old behaviour.

Two blocks are deliberately outside this: `mobile_money` repeats per paybill and
hides itself when it has no rows, and table blocks leave empty cells blank.

PDF styling to mirror: `color: #9aa5b1; font-style: italic; font-weight: 400`
(the value cell is otherwise 600).

---

## 5. Labels (how the label next to a value is chosen)

Resolution order, per field:

1. `config.field_labels[fieldKey]` — the per-template override the user types in
   the inspector.
2. otherwise the field's `default_label` from the registry.

So to show a label in the editor, use `field_labels[key] ?? default_label`. To
override, write into `config.field_labels`. (Localization of defaults is a
server-side extension point; you don't manage it.)

`show_labels: false` hides labels entirely; `label_position` places them
`left` of or `top`-aligned above the value.

---

## 6. Save (create / update)

```
POST  …/settings/documents/templates
PATCH …/settings/documents/templates/{id}
```

Request body:

```jsonc
{
  "name": "Counter Receipt — A4",
  "document_type": "facility_invoice", // POST only; immutable after create
  "facility_ids": null, // null = all facilities; or [10, 20]
  "is_default": false,
  "is_active": true,
  "page_setup": {
    "paper": "A4",
    "orientation": "portrait",
    "margins": { "top": 15, "right": 18, "bottom": 15, "left": 18 },
    "repeat_header": true,
  },
  "layout": {
    /* the section/block tree from §3 */
  },
}
```

- Do **not** send `company_id` or `created_by` — the server sets them.
- `document_type` is fixed once created; PATCH ignores it.

Success (single-item envelope):

```jsonc
{ "data": { "message": "Document template created successfully.", "document_template": { "id": 12, "name": "…", "layout": { … }, "is_default": false, "schema_version": 2, … } } }
```

**Read `layout` back from the response** — as noted in §3, out-of-range numeric
config values are clamped server-side, so the persisted layout can differ from
what you sent.

### Validation errors — `422`

Errors are keyed by **the exact path in your layout**, so you can jump the user
to the offending node:

```jsonc
{
  "message": "…",
  "errors": {
    "layout.cells[0].child.config.fields[0]": [
      "layout.cells[0].child.config.fields[0]: unknown field \"tenant.foo\" for block \"tenant_details\"",
    ],
    "layout.cells[2].row": [
      "layout.cells[2].row: Cell row 5 is outside the grid (1–1).",
    ],
  },
}
```

Parse the keys (`cells[i]`, `child`, `config`, `fields[j]`) to highlight the node
in the canvas.

---

## 7. List / pick / default / duplicate

```
GET    …/settings/documents/templates?filter[document_type]=facility_invoice
GET    …/settings/documents/templates?filter[facility_id]=10      // company-wide + facility 10's
POST   …/settings/documents/templates/{id}/set-default            // unsets the previous default
POST   …/settings/documents/templates/{id}/duplicate              // clones (never default)
DELETE …/settings/documents/templates/{id}                        // soft delete
```

- **Multiple templates per `document_type` are expected.** This is the settings
  list; a document's print menu uses its own list (§8.1). `is_default` marks the
  company's default.
- `filter[facility_id]=X` returns templates usable by that facility (company-wide
  `facility_ids: null` **plus** those whose array contains `X`).
- List is paginated: `{ data: [...], links, meta }`. Pass `?per_page=`.

Each list/show item (`DocumentTemplateResource`) includes:
`id, name, document_type, document_type_label, facility_ids,
applies_to_all_facilities, is_default, is_active, page_setup, layout,
schema_version, created_at, updated_at`.

---

## 8. Preview & print

One endpoint, used for both — preview and PDF go through the same renderer so
they can't drift.

```
POST …/document-templates/{id}/render
```

| Want                                          | Query / body                                             |
| --------------------------------------------- | ---------------------------------------------------------- |
| **PDF of a real document**                    | body `{ "resource_id": 481 }` → `application/pdf` stream |
| **Preview with sample data**                  | `?preview=1` (no `resource_id` needed) → PDF            |
| **Preview as HTML** (for an in-canvas iframe) | `?preview=1&format=html` → `text/html`                  |
| **Real document as HTML**                     | `?format=html` + `{ "resource_id": 481 }`               |

- `resource_id` is the id of the underlying document (invoice/receipt/lpo/credit
  note). The server authorizes that the template's company matches and that it's
  usable by the document's facility; a foreign/invalid id returns `422` with the
  error keyed on `resource_id` and a type-specific message (e.g. `Receipt not
  found for this company.`). The legacy `model_id` key is still accepted as a
  fallback.
- An invoice, receipt, credit note or LPO that is `pending` or `rejected` cannot be
  printed. A payment voucher prints at every status, `pending` included (only its
  advice waits for release; see §8.1). The render returns `422`
  keyed on `resource_id`, e.g. `Invoice #12 is rejected and cannot be printed.`
  Hide or disable the print action for those statuses. `?preview=1` is not affected.
- A `cancelled` document does print, as the cancelled copy that replaces one already
  handed out. Every page carries a red diagonal **CANCELLED** watermark. This holds
  for every template type (invoice, receipt, credit note, LPO, payment voucher,
  remittance, settlement), so keep the print action on cancelled documents.
- When a document is cancelled, its creator and approvers get an in-app
  `App\Notifications\PropertyManagement\DocumentCancelledNotification`: invoices,
  receipts, credit notes, payment vouchers (creator and releaser), remittances and
  LPOs. Whoever cancelled is not notified. `data` carries `document_type`,
  `document_id`, `reason` (null unless the cancel took one) and `cancelled_by`.
- **Images in the PDF.** The server puts the logo and meter photos inside the PDF
  itself, so printing never waits for them to download. A logo set by URL
  (`source_url`) on another site is fetched once and reused for up to an hour, so
  a new image saved at the same address can take that long to show on prints;
  saving it at a new address shows at once. An image the server can't read keeps
  its address and prints as it did before. The HTML view is unchanged: the browser
  loads its images itself.
- **Printing a document from its own page** uses §8.1, not this list: it lists
  only the templates that document can print on, and marks the one it prints on
  by default.
- For a live designer preview, save (or use a transient render of) the current
  layout, then hit `?preview=1&format=html` and drop the HTML into an iframe.
  The preview's `sample.company` reflects the current company's real letterhead
  (§2), so this is a faithful first look, not a generic placeholder.

### 8.1 Print a document from its own page

The print action on any document, its preview and template switcher, the print
menu on each row of a list, and bulk print all use these calls. The settings
picker in §7 is for the designer.

```
GET …/property-management/documents/{document_type}/{id}/templates
GET …/property-management/documents/{document_type}/templates?ids=12,13,14
GET …/property-management/documents/{document_type}/{id}/print[?template_id=]
```

`document_type` is one of the eight types in §1 (`facility_invoice`,
`facility_receipt`, `facility_lpo`, `facility_credit_note`,
`facility_payment_voucher`, `facility_remittance`, `customer_invoice`,
`facility_settlement`); `id` is the document's id. Any other type is a `404`.

#### The templates a document can print on

`GET …/templates` lists them for the print menu ("Print Invoice — Standard",
"— Reminder") and the switcher in the preview:

```json
{
  "data": {
    "templates": [
      { "id": 12, "name": "Standard", "is_default": true, "is_advice": false },
      { "id": 31, "name": "Arrears", "is_default": false, "is_advice": false },
      { "id": 27, "name": "Reminder", "is_default": false, "is_advice": false }
    ]
  }
}
```

- Only **active** templates of that type that the document's **property** may
  use: company-wide ones and those limited to its property. The server works out
  the property from the document, so two invoices on different properties can
  list different templates.
- `is_default` is `true` on exactly one row: the template `print` uses when no
  `template_id` is sent. That row comes first; the rest are by name.
- It is usually the company's default, but not always. When the default is limited
  to other properties, this document's default is the newest template its
  property may use, and that is the one marked.
- `is_advice` is `true` on the template a **payment voucher** or **remittance**
  is sent out on: the advice (the payee's or landlord's copy), labelled e.g.
  "Print Advice". It is the one the company's advice template setting names,
  else the default, so it can be the same row as `is_default`. It is `false` on
  every row of every other type. See "Payment and remittance advice" below.
- An empty list means no template is set up for this document; `print` answers
  `print_template_missing`.
- A document whose status cannot be printed (see §8) still lists its templates.
  Its `print` is what refuses, with `print_not_available`, so hide the print
  action by status as before.
- The list changes only when a template is saved, made default, switched off or
  deleted, so one fetch per document page is enough.

#### Many documents at once

`GET …/templates?ids=` gives the same lists for up to 500 documents of one type
in a single call, for the print menu on every row of a list and for bulk print.
Pass the ids of the rows on screen, comma-separated:

```json
{
  "data": {
    "templates": {
      "12": [{ "id": 12, "name": "Standard", "is_default": true, "is_advice": false }],
      "13": [
        { "id": 12, "name": "Standard", "is_default": true, "is_advice": false },
        { "id": 40, "name": "Westlands only", "is_default": false, "is_advice": false }
      ]
    }
  }
}
```

- `templates` is an object keyed by document id, in the order the ids were sent,
  each value exactly what that document's own `…/{id}/templates` gives. It is
  `{}` when none of the ids can be printed.
- A document that does not exist, or that the user cannot open, is **left out**;
  the rest still come back. Show no print menu on that row.
- A repeated id appears once.
- `422` `print_ids_invalid` when `ids` is missing or empty, holds anything but
  positive whole numbers, or has more than 500 ids.
- `403` `print_not_allowed` when the user lacks `view-document-template`.

#### Print

`GET …/print` returns the PDF. With `?template_id=` it prints on that template,
which must be one of the ids `…/templates` lists for this document. Without it
(or with it empty), it prints on the row marked `is_default`. Use the same call
for the preview, each switch of template in it, and Download.

Returns `200` `application/pdf`, shown inline, named after the document's
number: `INV0240.pdf`, `RCP0110.pdf`, `LPO0010.pdf`, `CN0029.pdf`, `PV0018.pdf`,
`REM0048.pdf`, `ST0003.pdf`, and a customer invoice's own number
(`CI0013.pdf`). Read the name from `Content-Disposition`. The PDF is exactly what
`render` gives for the same document on that template.

#### Who may print, and refusals

Anyone who can open the document (its view permission, and for staff, being on
its property) and holds `view-document-template` may list its templates and
print it on any of them, its advice included. There is no per-template permission.

Every refusal is JSON with a `code` to switch on:

| Status | `code` | When |
| ------ | ------ | ---- |
| `403` | `print_not_allowed` | The user cannot open the document, is not on its property, or lacks `view-document-template` (the list and print; the batch only for the permission) |
| `404` | `document_not_found` | No such document in this company (the list and print) |
| `422` | `print_ids_invalid` | The batch's `ids` is empty, not whole numbers, or more than 500 |
| `422` | `print_not_available` | Its status cannot be printed (pending or rejected; see §8), e.g. `Invoice #115 is pending and cannot be printed.` |
| `422` | `print_template_missing` | No `template_id` sent, and no active template of that type the property may use |
| `422` | `advice_not_available` | A pending payment voucher on its advice template (see "Payment and remittance advice") |
| `422` | `print_template_unavailable` | The `template_id` is not one listed for this document: another type or company, switched off, limited to other properties, or deleted since the list was fetched. Refetch the list |
| `500` | `print_failed` | The PDF could not be made; try again |

```json
{ "message": "This template cannot print this invoice. Choose one of the templates offered for it.", "code": "print_template_unavailable" }
```

#### Payment and remittance advice

There is no separate advice type. An advice template is an ordinary
`facility_payment_voucher` (or `facility_remittance`) template, and a company
setting (`payment_voucher_advice_template_id`, `remittance_advice_template_id`)
names the one that is sent out; when it is empty, the default is used. That
template is in the document's list with `is_advice: true`.

`documents/facility_payment_voucher/{id}/print?template_id={the is_advice row}`
prints exactly the PDF that `finance/payment-vouchers/{id}/print?template=advice`
prints, with the same permissions. That endpoint keeps working; the only
difference is the file name, `PV0018.pdf` here and `PV0018-advice.pdf` there.

A payment voucher prints at every status, `pending` included, on any of its
templates **except its advice**: the advice tells the payee they have been paid,
so on a pending voucher `print?template_id={the is_advice row}` answers `422`
`advice_not_available` ("A payment advice is available once the voucher is
released."), as `?template=advice` does there. The row is still listed with
`is_advice: true`, so show **Print Advice** disabled on a pending voucher. When
no advice template is set, or it is set to the default, the `is_advice` row is the
default itself: the internal voucher, which prints while pending.

**Bulk print:** read the selection's templates with one `…/templates?ids=` call
when offering a template, then call `print` once per selected document, a few at
a time (3 is fine), and join the PDFs in the order selected. Send no `template_id` unless the
user picked one; a template limited to some properties is refused for documents
on the others. Each document's pages are the
same as its single print. A refusal for one document should not stop the
others: list it with its message.

A payment voucher's **advice** (the payee's copy) still prints from
`GET …/finance/payment-vouchers/{id}/print?template=advice` (see the payment
voucher docs). This endpoint prints the internal voucher, the same as that
endpoint's `?template=voucher`.

---

## 9. Quick start checklist

1. On open: `GET registry?document_type=…` → build palette + default page setup.
2. `GET …/{type}/payload-schema` → build the Data tab tree + sample values.
3. User drags blocks into section cells → maintain the **layout tree** (§3).
4. Selecting a block → render its settings form from `config_schema` (§4); writes
   go into that node's `config`.
5. Labels: show `field_labels[key] ?? default_label`; edits go to
   `config.field_labels` (§5).
6. Save via POST/PATCH; on `422`, map error keys back onto nodes (§6); on
   success, re-read `layout` for any server-side clamping.
7. Preview with `POST render?preview=1&format=html`. A document prints from its
   own page through `…/documents/{type}/{id}/templates` and `…/print` (§8.1).
