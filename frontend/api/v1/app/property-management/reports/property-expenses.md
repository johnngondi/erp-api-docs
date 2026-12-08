# Property Expenses Report API

Domain: `Property Management > Reports > Suppliers > Expenditure Reports`

Base route:

`/api/v1/app/{company}/property-management/reports`

The Property Expenses report is a per-property **expense register** with two cross-property
summaries — by expense **category** and by expense **type** — and, when more than one property is in
scope, an **all-expenses** register that lists every expense across those properties in one currency.
It is **read-only** and computed on the fly.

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
  summary keys and export formats, so none of it needs hardcoding. Its buckets are
  `summary_by_category`, `summary_by_type`, `all_expenses`, `property_{id}`, `graphs` with defaults
  `false`, `true`, `true`, `false`, `true`; its summary keys are `total_amount`, `total_tax`, `total`,
  `expense_count`.

## What makes this report different

- **Fixed summary buckets + data-driven property buckets.** Two summaries always come first
  (`summary_by_category`, `summary_by_type`), then `all_expenses` (only when no single property is
  selected), then one `property_{id}` bucket per property in scope (only the selected ones when
  `facility_ids` is given), then the [`graphs`](#the-graphs-bucket) bucket last. There is **no
  `overall`** transaction bucket — the summaries carry the roll-up.
- **Default tabs.** The screen opens on `summary_by_type`, `all_expenses` and `graphs` (the buckets
  declared `default: true` in [`GET /reports`](./README.md#default-tabs)), plus any `property_{id}`
  tab for a selected property. A request without `buckets` still returns every bucket.
- **`all_expenses` is a flat register.** One row per expense across every property in scope, all in
  the one target currency — see [the all-expenses bucket](#the-all_expenses-bucket). The old
  `all-properties` matrix is **removed** (2026-12-08).
- **The type summary is flat.** `summary_by_type` has one row per expense **type** (sub-types are
  summed into their type; expenses with no type roll up under **"Untyped"**), ordered by total
  descending, then the grand total. There are no banner, sub-type or subtotal rows.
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
  all-expenses register and each property register all show that supplier's expenses only,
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
| `summary_by_type` | always | `Summary by Type` | expense type, sub-types summed (+ a final totals row) | `label`, `amount`, `tax`, `total` |
| `all_expenses` | only when no single property is selected (the same condition under which `currency_id` is required) | `All Properties Expenses` | expense across every property in scope (+ a totals row) | the [shared transaction columns](#transaction-columns) |
| `property_{id}` | one per property in scope | the property's name | expense (+ a totals row) | the [shared transaction columns](#transaction-columns) |
| `graphs` | always, last | `Graphs` | — (no rows) | none — a [charts bucket](./README.md#the-charts-bucket-kind-charts), shown on screen, in Excel and in PDF; see [the graphs bucket](#the-graphs-bucket) |

> **Removed 2026-12-08.** The `all-properties` bucket (and its `category_{id}` matrix columns) is gone,
> and so is the `property_count` summary key (from the bucket summaries, the report config and the
> discovery `summary` list). Use `all_expenses` for the cross-property view.

Every table bucket starts with the reserved `serial` column (label `#`) and numbers its rows; the
column lists above leave it out. See [Serial numbers](./README.md#serial-numbers--the--column).
The final totals row of each bucket gets no `serial` cell.

Order: the two summaries first (`summary_by_category`, `summary_by_type`), then `all_expenses` (when
present), then one `property_{id}` bucket per property **sorted by property name**, then `graphs`.

Default row order per bucket (`header.sort.default`). Re-sort any of them with
[`sort`](./README.md#sorting-rows--sort):

| `bucket` | Default order |
|---|---|
| `summary_by_category` | **total, descending**: `["-total"]` |
| `summary_by_type` | **total, descending**: `["-total"]` |
| `all_expenses` | date, **newest first**: `["-date"]`. The `invoice` column is `sortable: false` |
| `property_{id}` | vendor, then date **newest first**: `["vendor", "-date"]`. Ties fall back to the order the report builds, newest date then highest id first. The `invoice` column is `sortable: false` |
| `graphs` | not sorted (`sortable: false`, no `header.sort`) |

`serial` is `sortable: false` in every bucket.

Every bucket's closing totals row stays last. [`columns`](./README.md#choosing-columns--columns) picks the columns
shown and exported.

Bucket `header` additions beyond the standard `label`:

- `currency` — `{ code, name }` on **every** bucket: the currency that bucket's money is expressed in.
- `property` — `{ id, name }` on each `property_{id}` bucket (identifies the property — don't parse the
  `bucket` id).

Each bucket's `summary` holds that bucket's own KPI scalars (same keys as the report-level `summary`).

### The graphs bucket

`graphs` is always produced, always **last**, and is a [charts bucket](./README.md#the-charts-bucket-kind-charts):
`header.kind` is `charts`, `fields`, `items` and `summary` are empty, and the data is in
`header.charts`. It shows **everywhere**: a Graphs tab with two pies on screen, a "Graphs" sheet in
Excel (a data table per chart plus a native pie chart) and one landscape page in the PDF. It is `sortable: false` (no
`header.sort`, no `serial`).

| Chart `key` | `label` | Slices |
|---|---|---|
| `expenses_by_category` | Expenses by Category | one slice per expense category, the same figures as the `total` column of `summary_by_category` |
| `expenses_by_type` | Expenses by Type | one slice per expense type, the same figures as the per-type rows of `summary_by_type` |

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

### Transaction columns

Every `property_{id}` bucket and `all_expenses` share one `transactions` field list, in this order
(Excel and PDF follow the same order and labels):

| Column | `key` | `format` | Notes |
|---|---|---|---|
| # | `serial` | integer | reserved row number, not on the totals row |
| Date | `date` | string | |
| Invoice # | `invoice_number` | string | |
| Supplier | `vendor` | string | |
| Category | `category` | string | |
| Service | `expense_type` | string | the expense type |
| Description | `notes` | string | |
| Subtotal | `amount` | money | pre-tax amount |
| VAT | `tax` | money | |
| Total | `total` | money, `grosstotal` | |
| Invoice | `invoice` | string | `sortable: false`, `exportable: false`; see [Column notes](#column-notes) |

The closing row is a `Total` row with `type: grosstotal`: `{ date: { value: "Total", col_span: 6 }, amount, tax, total }`.

### The all_expenses bucket

A flat register of **every expense across all properties in scope**, converted to the **target
currency** (`currency_id`), one row per expense, sorted `["-date"]`, closed by the `grosstotal` row.
The bucket uses the [transaction columns](#transaction-columns) above.

- `header` is `{ label: "All Properties Expenses", currency: { code, name } }` — the target currency
  from `currency_id`.
- Bucket `summary`: `total_amount`, `total_tax`, `total`, `expense_count`.
- **Absent when exactly one property is selected** (the single property's own `property_{id}` bucket
  already is the register). It is `default: true` in discovery.

### Column notes

- **Totals row** (`property_{id}` and `all_expenses`) is a `Total` label in the `date` cell with
  `col_span: 6` (covering the six leading text columns), then the `amount` / `tax` / `total` sums;
  `invoice` is omitted.
- **`invoice` is on screen only.** The field carries `exportable: false`: the Excel and PDF exports
  print the other columns of `property_{id}` and `all_expenses` and leave Invoice out, heading and values, with no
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

- Every bucket's final totals row → `type: grosstotal`, `background_color: secondary`.
- The `total` column → `type: grosstotal`, `font-bold`.

## `summary`

Report-level and per-bucket, with the same shape: `total_amount`, `total_tax`, `total`,
`expense_count`. The report-level and the three summary buckets
(`summary_by_category`, `summary_by_type`, `all_expenses`) are in the target currency; each `property_{id}` bucket's summary is in that facility's
reporting currency.

## Sample response

Trimmed to the `header`, the two summary buckets, one property bucket, and the `summary`
(single-property request, so all buckets share one currency and there is no `all_expenses` bucket).
The `all_expenses` bucket is shown separately [below](#sample-all_expenses-bucket).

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
          { "label": "Type", "key": "label", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Amount", "key": "amount", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
          { "label": "Tax", "key": "tax", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
          { "label": "Total", "key": "total", "format": "money", "type": "grosstotal", "weight": "font-bold", "background_color": "none", "alignment": "right", "visible": true, "togglable": false }
        ],
        "items": [
          { "serial": { "value": 1 }, "label": { "value": "Electricity" }, "amount": { "value": 1300 }, "tax": { "value": 180 }, "total": { "value": 1480 }, "type": "normal" },
          { "serial": { "value": 2 }, "label": { "value": "Plumbing" }, "amount": { "value": 900 }, "tax": { "value": 135 }, "total": { "value": 1035 }, "type": "normal" },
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
          { "label": "Date", "key": "date", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Invoice #", "key": "invoice_number", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Supplier", "key": "vendor", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Category", "key": "category", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Service", "key": "expense_type", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Description", "key": "notes", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
          { "label": "Subtotal", "key": "amount", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
          { "label": "VAT", "key": "tax", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
          { "label": "Total", "key": "total", "format": "money", "type": "grosstotal", "weight": "font-bold", "background_color": "none", "alignment": "right", "visible": true, "togglable": false },
          { "label": "Invoice", "key": "invoice", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false, "sortable": false, "exportable": false }
        ],
        "items": [
          { "serial": { "value": 1 }, "date": { "value": "16 Jan, 2026" }, "invoice_number": { "value": "INV-014" }, "vendor": { "value": "Kenya Power" }, "category": { "value": "Utilities" }, "expense_type": { "value": "Electricity" }, "notes": { "value": "Meter top-up" }, "amount": { "value": 800 }, "tax": { "value": 120 }, "total": { "value": 920 }, "invoice": { "value": { "file_name": "kplc-jan.pdf", "source_url": "https://…/api/v1/settings/file-management/uploads/0d9aab83-1355-44cc-bb3a-b1f821adb060/preview" } }, "type": "normal" },
          { "serial": { "value": 2 }, "date": { "value": "16 Jan, 2026" }, "invoice_number": { "value": "INV-021" }, "vendor": { "value": "AquaFix" }, "category": { "value": "Repairs" }, "expense_type": { "value": "Plumbing" }, "notes": { "value": "Pipe repair" }, "amount": { "value": 900 }, "tax": { "value": 135 }, "total": { "value": 1035 }, "invoice": { "value": null }, "type": "normal" },
          { "serial": { "value": 3 }, "date": { "value": "31 Jan, 2026" }, "invoice_number": { "value": "MF-2026-01" }, "vendor": { "value": "Propx Ltd" }, "category": { "value": "Management" }, "expense_type": { "value": "Management Fee" }, "notes": { "value": "Management fee Jan 2026" }, "amount": { "value": 500 }, "tax": { "value": 60 }, "total": { "value": 560 }, "invoice": { "value": { "id": 12, "number": "CI0012", "status": "verified", "export_url": "https://…/api/v1/app/1/property-management/finance/customer-invoices/12/export?format=pdf" } }, "type": "normal" },
          { "date": { "value": "Total", "col_span": 6 }, "amount": { "value": 2200 }, "tax": { "value": 315 }, "total": { "value": 2515 }, "type": "grosstotal", "background_color": "secondary" }
        ],
        "summary": { "total_amount": 2200, "total_tax": 315, "total": 2515, "expense_count": 4 }
      }
    ],
    "summary": { "total_amount": 2200, "total_tax": 315, "total": 2515, "expense_count": 4 }
  }
}
```

### Sample all_expenses bucket

A multi-property request (`landlord_ids[]=7&currency_id=1`): one row per expense across ACK Gardens and
Beta House, newest first, in the target currency. Fields are the [transaction columns](#transaction-columns)
(shown here without `invoice` for brevity).

```json
{
  "bucket": "all_expenses",
  "header": { "label": "All Properties Expenses", "currency": { "code": "KES", "name": "Kenya Shilling" } },
  "fields": [ "… the transaction columns …" ],
  "items": [
    { "serial": { "value": 1 }, "date": { "value": "31 Jan, 2026" }, "invoice_number": { "value": "MF-2026-01" }, "vendor": { "value": "Propx Ltd" }, "category": { "value": "Management" }, "expense_type": { "value": "Management Fee" }, "notes": { "value": "Management fee Jan 2026" }, "amount": { "value": 500 }, "tax": { "value": 60 }, "total": { "value": 560 }, "type": "normal" },
    { "serial": { "value": 2 }, "date": { "value": "16 Jan, 2026" }, "invoice_number": { "value": "INV-014" }, "vendor": { "value": "Kenya Power" }, "category": { "value": "Utilities" }, "expense_type": { "value": "Electricity" }, "notes": { "value": "Meter top-up" }, "amount": { "value": 800 }, "tax": { "value": 120 }, "total": { "value": 920 }, "type": "normal" },
    { "date": { "value": "Total", "col_span": 6 }, "amount": { "value": 1300 }, "tax": { "value": 180 }, "total": { "value": 1480 }, "type": "grosstotal", "background_color": "secondary" }
  ],
  "summary": { "total_amount": 1300, "total_tax": 180, "total": 1480, "expense_count": 2 }
}
```

For how to render any of this generically (columns from `fields`, cell `value`/`color`, row and
column tints, subtotal/grosstotal emphasis), see the
[render guide in the contract](./README.md#how-to-render-report-template).
