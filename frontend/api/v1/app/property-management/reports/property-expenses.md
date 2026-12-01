# Property Expenses Report API

Domain: `Property Management > Reports > Suppliers > Expenditure Reports`

Base route:

`/api/v1/app/{company}/property-management/reports`

The Property Expenses report is a per-property **expense register** with three cross-property
summaries — by expense **category**, by expense **type** broken down into **sub-types**, and an
**all-properties** matrix of properties against expense categories. It is **read-only** and computed
on the fly.

> **Read [the shared reports contract](./README.md) first.** This page only documents what is specific
> to this report — its extra filters, its buckets, its per-bucket currency, and its presentation. The
> response envelope (`header` + a `report` array of buckets + `summary`), the bucket keys
> (`bucket`/`header`/`fields`/`items`/`summary`), the field keys, the per-cell `{ value, color }`
> shape, and the colour/format vocabulary all live in the README and apply here unchanged.

## Endpoints

- `GET /reports/suppliers/expenditure-reports/property-expenses` — requires
  `view-property-expenses-report`
- `GET /reports/suppliers/expenditure-reports/property-expenses/export` — requires
  `export-property-expenses-report`. Takes a required `format` (`excel` | `pdf`) plus the same
  filters as the report (below) and downloads the generated file — see
  [the shared contract](./README.md#permissions--export).

> **Deprecated paths.** This report used to live under landlords. `GET /reports/landlords/property-expenses`
> and `GET /reports/landlords/property-expenses/export` still answer — same controllers, same
> permissions, same payload — but are **deprecated aliases**: migrate to the paths above, which
> are the only ones [`GET /reports`](./README.md#discovering-reports--get-reports) lists. The
> permission names did not change.
- Listed by [`GET /reports`](./README.md#discovering-reports--get-reports) — the discovery
  endpoint describes the report URL, permissions, filter descriptors, buckets and columns,
  summary keys and export formats, so none of it needs hardcoding.

## What makes this report different

- **Fixed summary buckets + data-driven property buckets.** Three summaries always come first
  (`summary_by_category`, `summary_by_type`, `all-properties`), then one `property_{id}` bucket per
  property in scope (only the selected ones when `facility_ids` is given), then the
  [`graphs`](#the-graphs-bucket) bucket last. There is **no `overall`** transaction bucket — the
  summaries carry the roll-up.
- **Default tabs.** The screen opens on `summary_by_category` and `graphs` (the buckets declared
  `default: true` in [`GET /reports`](./README.md#default-tabs)), plus any `property_{id}` tab for a
  selected property. A request without `buckets` still returns every bucket.
- **`all-properties` has runtime columns.** One column per expense category in scope, so read its
  columns from `fields` — see [the all-properties bucket](#the-all-properties-bucket).
- **The type summary is two-level.** In `summary_by_type` each expense type is a full-width **banner
  row**, with one row per **sub-type** beneath it, closed by a per-type **subtotal** row. Expenses
  with no sub-type roll up under an **"Other {type name}"** row (e.g. "Other Electricity").
- **Per-bucket currency.** Property buckets are shown in each property's own reporting currency, while
  the summaries are in one target currency — so different buckets in the same response may use
  **different currencies**. Each bucket declares its own `header.currency`.

## Get the report

`GET /api/v1/app/{company}/property-management/reports/suppliers/expenditure-reports/property-expenses`

### Filters (query params)

All filters are **optional** and flat (not nested under `filter[...]`). The
[global filters](./README.md#global-filters) apply; this report adds:

| Param | Type | Meaning when omitted |
|---|---|---|
| `landlord_ids` | list of `users.id` | All landlords (global) |
| `facility_ids` | list of `facilities.id` | All properties (global) — drives which property buckets appear |
| `facility_type_id` | `facility_types.id` | All property types (global; still accepted, but the screen no longer offers it) |
| `properties_status` | enum `App\Enums\Status` | Any property status (global) |
| `period_from` | date `Y-m-d` | Start of the current month (global) |
| `period_to` | date `Y-m-d` | End of the current month (global) |
| `buckets` | list of this report's bucket ids | Every bucket (global) — see [Selecting buckets](./README.md#selecting-buckets--buckets) |
| `landlord_id` / `facility_id` | single id — **deprecated** aliases, merged into the lists | (global) |
| `expense_category_id` | `expense_categories.id` | All categories |
| `expense_type_id` | `facility_expense_types.id` | All types |
| `supplier_id` | `users.id` — the **Supplier** | All suppliers |
| `currency_id` | `currencies.id` | **Required unless exactly one property is selected** (see currency below) |

- **`expense_category_id` / `expense_type_id`** narrow every bucket to that category / type
  (`facility_expenses.expense_category_id` / `facility_expenses.expense_type_id`).
- **`supplier_id`** narrows every bucket to the expenses billed by that supplier
  (`facility_expenses.vendor_id`). Pick it from the suppliers endpoint; an unknown id is a `422`.
  Like the taxonomy filters it applies before anything is summed, so the summaries, the
  properties × categories matrix and each property register all show that supplier's expenses only,
  and a property with none of them still gets its (empty) bucket.
- **`currency_id`** is **required unless exactly one property is selected** (one `facility_ids`
  entry, or the `facility_id` alias). Requesting a multi-property roll-up without it returns `422`
  with a `currency_id` error.
- **Cancelled and pending expenses are excluded** — they are not yet realised costs.

Example:

```
GET …/reports/suppliers/expenditure-reports/property-expenses?facility_ids[]=1&period_from=2026-01-01&period_to=2026-01-31
GET …/reports/suppliers/expenditure-reports/property-expenses?landlord_ids[]=7&period_from=2026-01-01&period_to=2026-01-31&currency_id=1
GET …/reports/suppliers/expenditure-reports/property-expenses?facility_ids[]=1&supplier_id=42&period_from=2026-01-01&period_to=2026-01-31
```

### Currency

Each expense carries its own `currency_id`. Every amount is first converted to **its facility's
reporting currency** (`facilities.reporting_currency_id`) — that is what the `property_{id}` buckets
display. The summaries then convert those figures to a **target currency**:

- **Single property** (exactly one selected): the target is that property's reporting currency; `currency_id`
  is ignored. `header.property.currency` holds it.
- **Multiple properties** (none or several selected): the target is the requested `currency_id`, surfaced at
  `header.currency`. Each `property_{id}` bucket still reports in **its own** reporting currency.

Because buckets can be in different currencies, **every bucket's `header.currency` (`{ code, name }`)
states the currency its own money is in** — format each bucket's `money` cells with that, not the
top-level `header.currency`.

## Header additions

Beyond the shared header fields, this report adds:

- `landlord` — `{ id, name }` when exactly one landlord is selected, otherwise `null`. The full
  selection is in `landlords` / `properties` (see the [shared `header`](./README.md#header)).

## Buckets

| `bucket` | When present | `header.label` | One row per… | Columns |
|---|---|---|---|---|
| `summary_by_category` | always | `Summary by Category` | expense category (+ a totals row) | `label`, `amount`, `tax`, `total` |
| `summary_by_type` | always | `Summary by Type` | a banner per type, then a row per sub-type, then a per-type subtotal row (+ a final totals row) | `label`, `amount`, `tax`, `total` |
| `all-properties` | always | `All Properties` | property in scope (+ a `Total` subtotal row) | `property`, one `category_{id}` per category in scope, `tax`, `total` |
| `property_{id}` | one per property in scope | the property's name | expense (+ a totals row) | `invoice_number`, `date`, `notes`, `vendor`, `category`, `expense_type`, `amount`, `tax`, `total`, `invoice` |
| `graphs` | always, last | `Graphs` | — (no rows) | none — a [charts bucket](./README.md#the-charts-bucket-kind-charts), shown on screen, in Excel and in PDF; see [the graphs bucket](#the-graphs-bucket) |

Every table bucket starts with the reserved `serial` column (label `#`) and numbers its rows; the
column lists above leave it out. See [Serial numbers](./README.md#serial-numbers--the--column).
`summary_by_type` numbers its **sub-type rows continuously** across the type banners (1, 2, 3… with no
restart per type); banners, per-type subtotals and the final totals row get no `serial` cell.

Order: the three summaries first (`summary_by_category`, `summary_by_type`, `all-properties`), then
one `property_{id}` bucket per property **sorted by property name**, then `graphs`.

Default row order per bucket (`header.sort.default`). Re-sort any of them with
[`sort`](./README.md#sorting-rows--sort):

| `bucket` | Default order |
|---|---|
| `summary_by_category` | **total, descending**: `["-total"]` |
| `summary_by_type` | **total, descending**: `["-total"]`, **within each expense type**. The types themselves are ordered by total descending, and that order is fixed. The type banners and per-type subtotals are anchors, so a sort reorders the sub-types under their own type and never moves a sub-type to another type ([how rows are ordered](./README.md#how-rows-are-ordered)) |
| `all-properties` | property name: `["property"]` |
| `property_{id}` | vendor, then date **newest first**: `["vendor", "-date"]`. Ties fall back to the order the report builds, newest date then highest id first. The `invoice` column is `sortable: false` |
| `graphs` | not sorted (`sortable: false`, no `header.sort`) |

`serial` is `sortable: false` in every bucket.

Every bucket's closing totals row stays last. A sort key naming a `category_{id}` column the window
does not produce is dropped. [`columns`](./README.md#choosing-columns--columns) picks the columns
shown and exported.

Bucket `header` additions beyond the standard `label`:

- `currency` — `{ code, name }` on **every** bucket: the currency that bucket's money is expressed in.
- `property` — `{ id, name }` on each `property_{id}` bucket (identifies the property — don't parse the
  `bucket` id).

Each bucket's `summary` holds that bucket's own KPI scalars (same keys as the report-level `summary`;
`all-properties` adds `property_count`).

### The graphs bucket

`graphs` is always produced, always **last**, and is a [charts bucket](./README.md#the-charts-bucket-kind-charts):
`header.kind` is `charts`, `fields`, `items` and `summary` are empty, and the data is in
`header.charts`. It shows **everywhere**: a Graphs tab with two pies on screen, a "Graphs" sheet in
Excel (a data table per chart plus a native pie chart) and one landscape page in the PDF. It is `sortable: false` (no
`header.sort`, no `serial`).

| Chart `key` | `label` | Slices |
|---|---|---|
| `expenses_by_category` | Expenses by Category | one slice per expense category, the same figures as the `total` column of `summary_by_category` |
| `expenses_by_type` | Expenses by Type | one slice per expense type, the same figures as the per-type subtotals of `summary_by_type` |

Values are the `total` (**including tax**), in the summary buckets' target currency, which
`header.currency` of the `graphs` bucket states, like the other summaries. Slice rules (zero and
negative values dropped, ordered by value, top 9 plus `Other` past 10) are in
[the shared contract](./README.md#the-charts-bucket-kind-charts).

```json
{
  "bucket": "graphs",
  "header": {
    "label": "Graphs",
    "kind": "charts",
    "currency": { "code": "KES", "name": "Kenya Shilling" },
    "charts": [
      {
        "key": "expenses_by_category", "label": "Expenses by Category", "total": 2515.0,
        "slices": [
          { "key": "category_2", "label": "Utilities", "value": 1480.0 },
          { "key": "category_4", "label": "Repairs", "value": 1035.0 }
        ]
      },
      {
        "key": "expenses_by_type", "label": "Expenses by Type", "total": 2515.0,
        "slices": [
          { "key": "type_1", "label": "Electricity", "value": 1480.0 },
          { "key": "type_2", "label": "Plumbing", "value": 1035.0 }
        ]
      }
    ]
  },
  "fields": [],
  "items": [],
  "summary": {}
}
```

### The all-properties bucket

A matrix of every property in scope against every expense category in scope, in the **target
currency** (like the other two summaries).

| Column | `key` | `format` | Notes |
|---|---|---|---|
| # | `serial` | integer | reserved row number, not on the `Total` row |
| Property | `property` | string | |
| *(per category)* the category's name | `category_{id}` | money | pre-tax amount; `togglable: true`; carries `expense_category_id` |
| Tax | `tax` | money | |
| Total | `total` | money, `grosstotal` | **always the row's category cells + `tax`** |

- **Category columns are generated at runtime**: one per expense category that carries an expense in
  the window (after the `expense_category_id` / `expense_type_id` filters), ordered by name, inserted
  between `property` and `tax`. Uncategorised expenses get a `category_none` column with
  `expense_category_id: null`. Read the columns from `fields`; never assume how many there are.
- **Missing values are omitted, not zero.** A property with nothing in a category **leaves that
  `category_{id}` key out** of its row — render an absent key as an empty cell. `tax` and `total` are
  always present.
- **Every property in scope gets a row**, even one with no expenses (then only `property`, `tax: 0`
  and `total: 0`).
- The closing row is a **`Total`** row with `type: subtotal`, `background_color: secondary`, summing
  every property per category.

### Column notes

- **`summary_by_type` banner rows** are a single `label` cell with `col_span: 4` (covering all four
  columns); the amount cells are omitted. They carry `type: subtotal`, `background_color: primary`.
- **`property_{id}` totals row** is a `Total` label with `col_span: 6` (covering the six leading text
  columns), then the `amount` / `tax` / `total` sums; `invoice` is omitted.
- **`invoice` is on screen only.** The field carries `exportable: false`: the Excel and PDF exports
  print the other columns of `property_{id}` and leave Invoice out, heading and values, with no
  empty column, even when `columns` names it.
- **`invoice`** cell value is one of two shapes, or `null`. Tell them apart by `export_url`:
  - **The customer invoice** `{ id, number, status, export_url }`, on an expense that posted from a
    bill the company invoiced the landlord for: a **management fee** (raised by a remittance) or a
    **letting / re-letting fee**. The company's own invoice is that expense's invoice, so it takes
    the place of an upload, even when one is attached. It applies while that customer invoice
    stands; a cancelled or deleted one falls back to the upload.
  - **The upload** `{ file_name, source_url }`, otherwise.
  - `null` when there is neither (no upload attached, or the attached upload has been deleted).
- **Upload** — `source_url` is the upload's full preview URL
  (`…/api/v1/settings/file-management/uploads/{uuid}/preview`), the same one every other screen
  opens an upload with. Use it as the link as it is: it needs no token, and opens the PDF or image
  in the browser. Show `file_name` as the link text.
- **Customer invoice** — `number` is the invoice's `CI0012` number and `status` its
  `CustomerInvoiceStatus` (`unverified` | `verified` | `sent` | `signed`). `export_url` is the
  full URL of
  [`GET …/finance/customer-invoices/{id}/export?format=pdf`](../finance/customer-invoices.md),
  the same download the customer invoices screen uses. Unlike an upload's `source_url` it is an
  **authenticated app API route**: fetch it with the user's bearer token (`responseType: 'blob'`)
  and save the response as `{number}.pdf`, rather than opening it as a plain link. It needs
  `view-customer-invoice` on a property the user is allocated to; a user without it gets a `403`,
  so hide or disable the download when the user lacks that permission. Show `number` as the
  download text. Exports (Excel / PDF) print the `number`.
- The expense-type column key is **`expense_type`** (not `type`) — `type` is reserved for row metadata.

### This report's presentation choices

- Type banner rows → `type: subtotal`, `background_color: primary`.
- Per-type subtotal rows (in `summary_by_type`) → `type: subtotal`, `background_color: secondary`.
- Every bucket's final totals row → `type: grosstotal`, `background_color: secondary`.
- The `total` column → `type: grosstotal`, `font-bold`.

## `summary`

Report-level and per-bucket, with the same shape: `total_amount`, `total_tax`, `total`,
`expense_count` (`all-properties` adds `property_count`). The report-level and the three summary
buckets are in the target currency; each `property_{id}` bucket's summary is in that facility's
reporting currency.

## Sample response

Trimmed to the `header`, the two summary buckets, one property bucket, and the `summary`
(single-property request, so all buckets share one currency). The `all-properties` bucket is shown
separately [below](#sample-all-properties-bucket).

```json
{
  "data": {
    "header": {
      "property": {
        "id": 1,
        "name": "ACK Gardens",
        "currency": { "code": "KES", "name": "Kenya Shilling" }
      },
      "landlord": null,
      "period": { "from": "2026-01-01", "to": "2026-01-31" },
      "filters": {
        "landlord_id": null,
        "facility_id": 1,
        "facility_type_id": null,
        "properties_status": null,
        "expense_category_id": null,
        "expense_type_id": null,
        "supplier_id": null,
        "currency_id": null
      },
      "generated_at": "2026-07-18T14:52:57+03:00"
    },
    "report": [
      {
        "bucket": "summary_by_category",
        "header": { "label": "Summary by Category", "currency": { "code": "KES", "name": "Kenya Shilling" } },
        "fields": [
          { "label": "#", "key": "serial", "format": "integer", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": true, "sortable": false },
          { "label": "Category", "key": "label", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Amount", "key": "amount", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
          { "label": "Tax", "key": "tax", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
          { "label": "Total", "key": "total", "format": "money", "type": "grosstotal", "weight": "font-bold", "background_color": "none", "alignment": "right", "visible": true, "togglable": false }
        ],
        "items": [
          { "serial": { "value": 1 }, "label": { "value": "Utilities" }, "amount": { "value": 1300 }, "tax": { "value": 180 }, "total": { "value": 1480 }, "type": "normal" },
          { "serial": { "value": 2 }, "label": { "value": "Repairs" }, "amount": { "value": 900 }, "tax": { "value": 135 }, "total": { "value": 1035 }, "type": "normal" },
          { "label": { "value": "Total" }, "amount": { "value": 2200 }, "tax": { "value": 315 }, "total": { "value": 2515 }, "type": "grosstotal", "background_color": "secondary" }
        ],
        "summary": { "total_amount": 2200, "total_tax": 315, "total": 2515, "expense_count": 4 }
      },
      {
        "bucket": "summary_by_type",
        "header": { "label": "Summary by Type", "currency": { "code": "KES", "name": "Kenya Shilling" } },
        "fields": [
          { "label": "#", "key": "serial", "format": "integer", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": true, "sortable": false },
          { "label": "Type / Sub-type", "key": "label", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Amount", "key": "amount", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
          { "label": "Tax", "key": "tax", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
          { "label": "Total", "key": "total", "format": "money", "type": "grosstotal", "weight": "font-bold", "background_color": "none", "alignment": "right", "visible": true, "togglable": false }
        ],
        "items": [
          { "label": { "value": "Electricity", "col_span": 4 }, "type": "subtotal", "background_color": "primary" },
          { "serial": { "value": 1 }, "label": { "value": "Metered" }, "amount": { "value": 800 }, "tax": { "value": 120 }, "total": { "value": 920 }, "type": "normal" },
          { "serial": { "value": 2 }, "label": { "value": "Standing" }, "amount": { "value": 400 }, "tax": { "value": 60 }, "total": { "value": 460 }, "type": "normal" },
          { "serial": { "value": 3 }, "label": { "value": "Other Electricity" }, "amount": { "value": 100 }, "tax": { "value": 0 }, "total": { "value": 100 }, "type": "normal" },
          { "label": { "value": "Electricity Subtotal" }, "amount": { "value": 1300 }, "tax": { "value": 180 }, "total": { "value": 1480 }, "type": "subtotal", "background_color": "secondary" },
          { "label": { "value": "Plumbing", "col_span": 4 }, "type": "subtotal", "background_color": "primary" },
          { "serial": { "value": 4 }, "label": { "value": "Pipes" }, "amount": { "value": 900 }, "tax": { "value": 135 }, "total": { "value": 1035 }, "type": "normal" },
          { "label": { "value": "Plumbing Subtotal" }, "amount": { "value": 900 }, "tax": { "value": 135 }, "total": { "value": 1035 }, "type": "subtotal", "background_color": "secondary" },
          { "label": { "value": "Total" }, "amount": { "value": 2200 }, "tax": { "value": 315 }, "total": { "value": 2515 }, "type": "grosstotal", "background_color": "secondary" }
        ],
        "summary": { "total_amount": 2200, "total_tax": 315, "total": 2515, "expense_count": 4 }
      },
      {
        "bucket": "property_1",
        "header": {
          "label": "ACK Gardens",
          "property": { "id": 1, "name": "ACK Gardens" },
          "currency": { "code": "KES", "name": "Kenya Shilling" }
        },
        "fields": [
          { "label": "#", "key": "serial", "format": "integer", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": true, "sortable": false },
          { "label": "Invoice #", "key": "invoice_number", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Date", "key": "date", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Notes", "key": "notes", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Vendor", "key": "vendor", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Category", "key": "category", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Type", "key": "expense_type", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Amount", "key": "amount", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
          { "label": "Tax", "key": "tax", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
          { "label": "Total", "key": "total", "format": "money", "type": "grosstotal", "weight": "font-bold", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
          { "label": "Invoice", "key": "invoice", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false }
        ],
        "items": [
          { "serial": { "value": 1 }, "invoice_number": { "value": "INV-014" }, "date": { "value": "16 Jan, 2026" }, "notes": { "value": "Meter top-up" }, "vendor": { "value": "Kenya Power" }, "category": { "value": "Utilities" }, "expense_type": { "value": "Electricity" }, "amount": { "value": 800 }, "tax": { "value": 120 }, "total": { "value": 920 }, "invoice": { "value": { "file_name": "kplc-jan.pdf", "source_url": "https://…/api/v1/settings/file-management/uploads/0d9aab83-1355-44cc-bb3a-b1f821adb060/preview" } }, "type": "normal" },
          { "serial": { "value": 2 }, "invoice_number": { "value": "INV-021" }, "date": { "value": "16 Jan, 2026" }, "notes": { "value": "Pipe repair" }, "vendor": { "value": "AquaFix" }, "category": { "value": "Repairs" }, "expense_type": { "value": "Plumbing" }, "amount": { "value": 900 }, "tax": { "value": 135 }, "total": { "value": 1035 }, "invoice": { "value": null }, "type": "normal" },
          { "serial": { "value": 3 }, "invoice_number": { "value": "MF-2026-01" }, "date": { "value": "31 Jan, 2026" }, "notes": { "value": "Management fee Jan 2026" }, "vendor": { "value": "Propx Ltd" }, "category": { "value": "Management" }, "expense_type": { "value": "Management Fee" }, "amount": { "value": 500 }, "tax": { "value": 60 }, "total": { "value": 560 }, "invoice": { "value": { "id": 12, "number": "CI0012", "status": "verified", "export_url": "https://…/api/v1/app/1/property-management/finance/customer-invoices/12/export?format=pdf" } }, "type": "normal" },
          { "invoice_number": { "value": "Total", "col_span": 6 }, "amount": { "value": 2200 }, "tax": { "value": 315 }, "total": { "value": 2515 }, "type": "grosstotal", "background_color": "secondary" }
        ],
        "summary": { "total_amount": 2200, "total_tax": 315, "total": 2515, "expense_count": 4 }
      }
    ],
    "summary": { "total_amount": 2200, "total_tax": 315, "total": 2515, "expense_count": 4 }
  }
}
```

### Sample all-properties bucket

A multi-property request (`landlord_ids[]=7&currency_id=1`): Beta House spent nothing on Repairs, so its
row has no `category_4` key.

```json
{
  "bucket": "all-properties",
  "header": { "label": "All Properties", "currency": { "code": "KES", "name": "Kenya Shilling" } },
  "fields": [
    { "label": "#", "key": "serial", "format": "integer", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": true, "sortable": false },
    { "label": "Property", "key": "property", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
    { "label": "Repairs", "key": "category_4", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": true, "expense_category_id": 4 },
    { "label": "Utilities", "key": "category_2", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": true, "expense_category_id": 2 },
    { "label": "Tax", "key": "tax", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
    { "label": "Total", "key": "total", "format": "money", "type": "grosstotal", "weight": "font-bold", "background_color": "none", "alignment": "right", "visible": true, "togglable": false }
  ],
  "items": [
    { "serial": { "value": 1 }, "property": { "value": "ACK Gardens" }, "category_4": { "value": 900 }, "category_2": { "value": 800 }, "tax": { "value": 255 }, "total": { "value": 1955 }, "type": "normal" },
    { "serial": { "value": 2 }, "property": { "value": "Beta House" }, "category_2": { "value": 100 }, "tax": { "value": 16 }, "total": { "value": 116 }, "type": "normal" },
    { "property": { "value": "Total" }, "category_4": { "value": 900 }, "category_2": { "value": 900 }, "tax": { "value": 271 }, "total": { "value": 2071 }, "type": "subtotal", "background_color": "secondary" }
  ],
  "summary": { "total_amount": 1800, "total_tax": 271, "total": 2071, "expense_count": 3, "property_count": 2 }
}
```

For how to render any of this generically (columns from `fields`, cell `value`/`color`, row and
column tints, subtotal/grosstotal emphasis), see the
[render guide in the contract](./README.md#how-to-render-report-template).
