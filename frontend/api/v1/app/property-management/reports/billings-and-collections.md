# Billings & Collections Report API

Domain: `Property Management > Reports > Tenants`

Base route:

`/api/v1/app/{company}/property-management/reports`

The Billings & Collections report aggregates, per lease, everything a tenant was **billed** and
everything they **paid** for a period, with the opening (brought-forward) and closing
(carried-forward) balances. It is **read-only** and computed on the fly.

> **Read [the shared reports contract](./README.md) first.** This page only documents what is
> specific to this report — its extra filters, its buckets, and its balance conventions. The
> response envelope (`header` + a `report` array of buckets + `summary`), the bucket keys
> (`bucket`/`header`/`fields`/`items`/`summary`), the field keys (`format`, `type`, `weight`,
> `background_color`, …), the per-cell `{ value, color }` shape, the row `type` values, and the
> colour/format vocabulary all live in the README and apply here unchanged.

## Endpoints

- `GET /reports/tenants/billings-and-collections` — requires `view-billings-and-collections-report`
- `GET /reports/tenants/billings-and-collections/export` — requires
  `export-billings-and-collections-report`. Takes a required `format` (`excel` | `pdf`) plus the same
  filters as the report (below) and downloads the generated file — see
  [the shared contract](./README.md#permissions--export).
- Listed by [`GET /reports`](./README.md#discovering-reports--get-reports) — the discovery
  endpoint describes the report URL, permissions, filter descriptors, buckets and columns,
  summary keys and export formats, so none of it needs hardcoding.

## Get the report

`GET /api/v1/app/{company}/property-management/reports/tenants/billings-and-collections`

Returns a `header`, a `report` array of five or six buckets (the last is the
[`graphs`](#the-graphs-bucket) bucket), and a report-level `summary`.

**Default tabs.** The screen opens on `overall_b_c_by_tenant` and `graphs` (the buckets declared
`default: true` in [`GET /reports`](./README.md#default-tabs)), plus the `buckets` the user adds. The
API itself is unchanged: a request without `buckets` returns every bucket.

### Filters (query params)

All filters are **optional** and flat (not nested under `filter[...]`). The
[global filters](./README.md#global-filters) and the tenant reports' block / wing / floor lists
apply; this report adds three more:

| Param | Type | Meaning when omitted |
|---|---|---|
| `landlord_ids` | list of `users.id` | All landlords (global) |
| `facility_ids` | list of `facilities.id` | All properties (global) |
| `facility_type_id` | `facility_types.id` | All property types (global; still accepted, but the screen no longer offers it) |
| `properties_status` | enum `App\Enums\Status` | Any property status (global) |
| `period_from` | date `Y-m-d` | Start of the current month (global) |
| `period_to` | date `Y-m-d` | End of the current month (global) |
| `buckets` | list of this report's bucket ids | Every bucket (global) — see [Selecting buckets](./README.md#selecting-buckets--buckets) |
| `landlord_id` / `facility_id` | single id — **deprecated** aliases, merged into the lists | (global) |
| `leases_status` | enum `App\Enums\LeaseStatus` (`active`, `suspended`, `terminated`) | Any lease status |
| `expense_category_id` | `expense_categories.id` — the **Account** | All accounts |
| `lease_component_id` | `lease_components.id` — the **Component** | All components |
| `facility_block_ids` | list of `facility_blocks.id` | The whole property — only with exactly one property selected; see [below](#blocks-wings-and-floors) |
| `facility_wing_ids` | list of `facility_wings.id` | The whole property — likewise |
| `facility_floor_ids` | list of `facility_floors.id` | The whole property — likewise |

`landlord_ids`, `facility_type_id` and `properties_status` are resolved through the lease's property
(a lease has no landlord of its own). `expense_category_id` / `lease_component_id` narrow which
billing/collection lines are counted across **all** buckets.

**Lease rows are limited to the properties the caller is allocated to**, in every bucket. Before
this, only `summary_by_property` was: the lease buckets — and so `overview`'s Total row and
`data.summary` — could include leases of properties outside the caller's allocation. A user
allocated to only some properties may therefore see lower totals than before; those are the
correct ones.

Example:

```
GET …/reports/tenants/billings-and-collections?facility_ids[]=1&period_from=2026-07-01&period_to=2026-07-31
GET …/reports/tenants/billings-and-collections?facility_ids[]=1&facility_block_ids[]=11&buckets[]=overview
```

There is no pagination or include — a report is returned whole for the resolved period. Rows can be
re-sorted per bucket with [`sort`](./README.md#sorting-rows--sort) and columns chosen with
[`columns`](./README.md#choosing-columns--columns); see [Row order](#row-order) for this report's
defaults.

### Blocks, wings and floors

With exactly one property selected, `facility_block_ids`, `facility_wing_ids` and
`facility_floor_ids` narrow the report to part of it (several nodes are a union). Each lease counts
**whole** under the node of its **primary space** — the space of the item holding Rent, else
Service Charge, else the lowest-id spaced item. A lease with no space is in the property run
and out of every block / wing / floor run, so the block runs plus those leases add up to the property run.
Billings, collections and the opening balance all follow the lease, so a lease's
row is never split between nodes. `summary_by_property` is absent, as on any single-property run.
Rules, `422`s and the add-up guarantee:
[Splitting by block / wing / floor](./README.md#splitting-by-block--wing--floor). The pickers
are filled from [`GET …/reports/filter-options/structure`](./README.md#picking-blocks-wings-and-floors).

### Activation leases

An activation lease (`lease_type` `activation`: no spaces, billed only by invoices raised by hand;
see [Activation leases](../lease-management/leases.md#activation-leases)) is a row **only for a
period it moved in**: it was billed something in the period, collected something in it, or closes
the period with a balance (owing or in credit). When all three are zero it is left out of every
bucket, of `summary.lease_count` and every total, and of the export, so the tables, totals and file
always agree. A standard lease is listed as before, zero row or not.

It has no space, so it is out of every block / wing / floor run, like any lease with no space.

---

## The buckets

They always come back in this order, with `graphs` last. Six of them are fixed; `summary_by_property` is the one
bucket that varies with the filters — it leads the list **unless exactly one property is selected**, and
is dropped when exactly one property is selected (it would just restate the `overview` Total row).
Read the order from the `bucket` keys rather than assuming an index.

| `bucket` | `header.label` | One row per… | Columns |
|---|---|---|---|
| `summary_by_property` | Summary by Property | property — **unless exactly one property is selected** | `facility_id`, `name`, `balance_bf`, per-component `component_{id}_billings` (before `total_billings`), `total_billings`, `total_expected`, per-component `component_{id}_collections` (before `total_collections`), `total_collections`, `balance_cf` |
| `overview` | Summary | lease | `lease_id`, `landlord_identifier`, `name`, `property`, `total_sqft`*, `invoice_numbers`, `balance_bf`, `total_billings`, `total_collections`, `balance_cf` |
| `overall_b_c_by_tenant` | Billings and Collections by Tenant | lease | `lease_id`, `landlord_identifier`, `name`, `space` (in place of `property`), `total_sqft`*, `invoice_numbers`, `balance_bf`, per-component `component_{id}_billings` (before `billings_tax`), `billings_tax`, `total_billings`, `total_expected`, per-component `component_{id}_collections` (before `collections_tax`), `collections_tax`, `total_collections`, `balance_cf` |
| `summary_by_account` | Summary by Account | lease | overview columns **plus** per-account `account_{id}_billings` (before `total_billings`) and `account_{id}_collections` (before `total_collections`) |
| `billings` | Billings | lease | `lease_id`, `landlord_identifier`, `name`, `property`, `total_sqft`*, `invoice_numbers`, `balance_bf`, per-component `component_{id}` (before `total_amount`), `total_amount`, `total_tax`, `gross_total`, `balance_cf` |
| `collections` | Collections | lease | same shape as `billings`, for money received — without `invoice_numbers` |
| `graphs` | Graphs | — (no rows) | a [charts bucket](./README.md#the-charts-bucket-kind-charts): two pies in `header.charts`, shown on screen, in Excel and in PDF — see [The graphs bucket](#the-graphs-bucket) |

Every bucket except `graphs` starts with the reserved **`serial`** column (label `#`) and gives each
lease or property row a `serial` cell — see [Serial numbers](./README.md#serial-numbers--the--column).
The column lists above and below leave it out; it always comes first.

Every lease bucket carries **`landlord_identifier`** (label `Landlord ID`, `format: string`,
`togglable: true`) immediately after `lease_id`: what the landlord calls the tenant in their own
system (`leases.landlord_identifier`). It is `null` when the lease has none, and `null` on every
Total row, which names no lease. **It ships `visible: false` in every bucket** (still togglable), so
it no longer prints in the PDF or Excel unless the user turns it on and the export carries
[`columns[…]`](./README.md#choosing-columns--columns). Turning it on shows it as before; when no lease
in the bucket has a value it is also [`empty: true`](./README.md#empty-columns-start-hidden).

Every lease bucket but `overall_b_c_by_tenant` also carries **`property`** (label `Property`,
`format: string`, fixed: `togglable: false`) immediately after the tenant's `name`: the name of the
lease's property (`facilities.name`). On a multi-property run it tells apart two leases of the same
tenant, and it is the second key of the default order (below). It is `null` on the Total row.

**`overall_b_c_by_tenant`** carries **`space`** (label `Space`, `format: string`, fixed:
`togglable: false`) in that place instead: what the lease holds, read from the lettable spaces on its
lease items (parking bays and signage excluded, deleted spaces left out, a space held under two lease
items counted once). Each space is read by its **effective division type**: the property's facility
type `division_type`, or — on a `both` property — the `division_type` of the space's own type
(`facility_spaces.type_id`), with a space whose type is unset or `both` read like `unit`.

| The lease's spaces are… | `space` |
|---|---|
| all `unit` (residential) | the space names, comma-separated, in natural name order: `"A1, A2"` |
| all `size` (commercial) | the summed `size`, an integer: `1200` |
| some of each (`both` property) | the `unit` names, then the `size` spaces' summed size with its unit: `"Shop 3, 450 sq ft"` |
| none | `null` |

The Total row's `space` is `null`; on a `size` property the summed area is in `total_sqft`.

\* Every lease bucket also carries **`total_sqft`** (label `Total SqFt`, `format: integer`,
`togglable: true`) immediately after `property` (`space` on `overall_b_c_by_tenant`), **only when a property let by area is in scope**
— one whose facility type has `division_type: size`. It is the summed `size` of the lettable spaces
the lease holds (parking bays and signage excluded; a space held under two lease items counts
once). A lease on a `size` property with no spaces is `0`; a lease on any other property is
`null`. The Total row sums the leases, and the bucket `summary` leads with the same
`total_sqft`. When no lease in scope sits on a `size` property, the field, the cells and the
summary key are all left out.

Every bucket that shows billings — `overview`, `overall_b_c_by_tenant`, `summary_by_account` and
`billings`, but not `collections` or `summary_by_property` — carries **`invoice_numbers`** (label
`Invoices`, `format: string`, `togglable: true`) right before `balance_bf`: the invoices the lease's
billings **in the period** were posted from, as one comma-separated list (`"9911, 9915"`). A tenant
invoice has no number of its own, so the invoice **id** is the number, as on the other tenant reports;
a credit note behind a billing is listed after the invoices as `CN {id}` (`"9911, CN 412"`). Each
kind is in ascending id order, and the list honours the `expense_category_id` /
`lease_component_id` filters, so it names exactly the documents whose lines make up the row's
`total_billings`. A lease with no billing in the period has `null`, as does every Total row. **It
ships `visible: false` in every bucket that carries it** (still togglable), like `landlord_identifier`
above; when no lease in the bucket has one it is also
[`empty: true`](./README.md#empty-columns-start-hidden). It is not a sum: the same invoice can
appear on several leases' rows only when it carries billings for each.

Each bucket's `header` carries only the standard `label` — this report's buckets are sections of one
scope, not separate entities. Each bucket's `summary` holds that bucket's column totals (the same
numbers as its Total row).

**`summary_by_property`** lists **every property the filters match**, so a property with no leases —
or no activity in the period — still comes back as a zero row. By default its rows are ordered by
property name ([Row order](#row-order)). Its `Total` row reconciles with the `overview` bucket's `Total` row on `balance_bf`,
`total_billings`, `total_collections` and `balance_cf`. Its per-component columns are the first in
this API to ship `visible: false` alongside `togglable: true` — the breakdown is there for whoever
opens the column picker, not for the default view. Because both sides share one row, those keys
carry a side suffix (`component_{id}_billings` / `component_{id}_collections`) rather than the bare
`component_{id}` the `billings` / `collections` buckets use.

**`overall_b_c_by_tenant`** puts each lease's billings and collections side by side. Its
per-component cells hold the amount **net of tax**, and each side's tax gets its own column
(`billings_tax` / `collections_tax`, labelled VAT), so on each side the component cells plus the
VAT cell add up to the side's total (`total_billings` = Billed, `total_collections` = Paid).
`total_expected` (Total Due) is `balance_bf + total_billings`. Its component columns are visible by
default and, like `summary_by_property`, carry the side suffix.

**Accounts vs components:** an *account* is an expense category; a *component* is a lease component
(each component belongs to one account). `summary_by_account` rolls up to accounts; `billings` /
`collections` break down to individual components. The per-account and per-component columns are the
[dynamic columns](./README.md#fields--column-definitions) described in the contract —
`togglable: true`, each carrying its `account_id` / `component_id`.

### The graphs bucket

`graphs` is always produced, always **last**, and is a [charts bucket](./README.md#the-charts-bucket-kind-charts):
`header.kind` is `charts`, `fields`, `items` and `summary` are empty, and the data is in
`header.charts`. It shows **everywhere**: a Graphs tab with two pies on screen, a "Graphs" sheet in
Excel (a data table per chart plus a native pie chart) and one landscape page in the PDF. It is `sortable: false`, so it
has no `header.sort` and no `serial`.

| Chart `key` | `label` | Slices |
|---|---|---|
| `billings_by_component` | Billings by Component | the period's billings **net of tax**, one slice per lease component (`component_{id}`), plus one `vat` slice (label `VAT`) |
| `collections_by_component` | Collections by Component | the period's collections **net of tax**, one slice per component, plus one `vat` slice |

Both use the same figures as the `Total` row of `overall_b_c_by_tenant`, so each chart's `total`
reconciles with that row's `total_billings` / `total_collections`. Amounts are in the report currency
(`header.currency`). The `expense_category_id` / `lease_component_id` filters narrow the charts as they
narrow the tables. Slice rules (zero and negative values dropped, ordered by value, top 9 plus `Other`)
are in [the shared contract](./README.md#the-charts-bucket-kind-charts).

```json
{
  "bucket": "graphs",
  "header": {
    "label": "Graphs",
    "kind": "charts",
    "currency": { "code": "KES", "name": "Kenya Shilling" },
    "charts": [
      {
        "key": "billings_by_component", "label": "Billings by Component", "total": 1250000.0,
        "slices": [
          { "key": "component_4", "label": "Rent", "value": 1000000.0 },
          { "key": "component_7", "label": "Service Charge", "value": 90000.0 },
          { "key": "vat", "label": "VAT", "value": 160000.0 }
        ]
      },
      {
        "key": "collections_by_component", "label": "Collections by Component", "total": 900000.0,
        "slices": [
          { "key": "component_4", "label": "Rent", "value": 720000.0 },
          { "key": "component_7", "label": "Service Charge", "value": 60000.0 },
          { "key": "vat", "label": "VAT", "value": 120000.0 }
        ]
      }
    ]
  },
  "fields": [],
  "items": [],
  "summary": {}
}
```

### Row order

Each bucket comes back in this default order unless the request sorts it with
[`sort[{bucket}]`](./README.md#sorting-rows--sort). Blank values go last, ties keep the order the
report built, and every bucket's **Total** row stays last whatever the sort.

| `bucket` | Default order (`header.sort.default`) |
|---|---|
| `summary_by_property` | property name, then property id: `["name", "facility_id"]` |
| `overview`, `summary_by_account`, `billings`, `collections` | tenant, then property, then lease: `["name", "property", "lease_id"]` |
| `overall_b_c_by_tenant` | tenant: `["name"]`. It has no `property` column to sort on, but its rows are built in property, tenant, lease order and ties keep that order, so it lists like the other lease buckets |
| `graphs` | not sorted (`sortable: false`, no `header.sort`) |

The `serial` column is the exception to "every column": it is `sortable: false`. Numbers are assigned
after sorting, so they always read 1, 2, 3… down the screen.

Every table bucket is sortable on every column but `serial`, the dynamic `component_{id}…` / `account_{id}…` columns
included. A sort key naming a component or account that is absent from a run is dropped, not
rejected.

### Balance convention

- `balance_bf` (brought forward) — activity strictly **before** `period_from`.
  - `summary` / `summary_by_account` / `summary_by_property`: prior billings **−** prior collections.
  - `billings` bucket: prior **billings** only. `collections` bucket: prior **collections** only.
- `total_expected` (`summary_by_property` and `overall_b_c_by_tenant`) — `balance_bf + total_billings`:
  everything owed in the period, arrears included.
- `balance_cf` (carried forward):
  - `summary` / `summary_by_account`: `balance_bf + total_billings − total_collections`.
  - `summary_by_property` / `overall_b_c_by_tenant`: `total_expected − total_collections` (the
    same arithmetic).
  - `billings` / `collections`: `balance_bf + gross_total`.
- In the billings/collections buckets, the per-component cells sum to `gross_total`, and
  `total_amount + total_tax = gross_total`.
- Only **confirmed** collections are counted; cancelled collections are excluded.

### This report's presentation choices

Following the shared vocabulary, this report sets:

- `total_billings` / `total_collections` / `total_amount` / `total_tax` columns → `type: subtotal`,
  `weight: font-medium`.
- `gross_total` / `balance_cf` columns → `type: grosstotal`, `weight: font-bold`.
- Column tints (`background_color`), so billings and collections read as two blocks:
  - Billing columns (per-account `account_{id}_billings`, per-component `component_{id}_billings`,
    `billings_tax`, and the `billings` bucket's `component_{id}` / `total_amount` / `total_tax`) →
    `info`.
  - Collection columns (per-account `account_{id}_collections`, per-component
    `component_{id}_collections`, `collections_tax`, and the `collections` bucket's `component_{id}` / `total_amount` /
    `total_tax`) → `success`.
  - Totals (`total_billings`, `total_collections`, `gross_total`) → `danger`.
  - `balance_bf`, `total_expected` and `balance_cf` → `none`.
- Each bucket's **Total** row → `type: subtotal`, `background_color: secondary`.
- A negative `balance_bf` / `balance_cf` **cell** → `color: danger` (arrears); otherwise `none`.

---

## Sample response

Trimmed to the `header`, one full bucket, and the `summary`. The other buckets follow the same
five-key shape (see the bucket table above for their columns) and the same cell shape. This call
passed `facility_ids[]=1`, so `summary_by_property` is absent and `overview` leads the array.
`landlord_identifier` and `invoice_numbers` come back `visible: false`, and the Total row has no
`serial` cell. The `graphs` bucket is shown in full [above](#the-graphs-bucket).

```json
{
  "data": {
    "header": {
      "property": {
        "id": 1,
        "name": "Riverside Mixed-Use Plaza",
        "currency": { "code": "KES", "name": "Kenya Shilling" }
      },
      "properties": [{ "id": 1, "name": "Riverside Mixed-Use Plaza" }],
      "landlord": null,
      "landlords": [],
      "blocks": [],
      "wings": [],
      "floors": [],
      "period": { "from": "2026-07-01", "to": "2026-07-31" },
      "filters": {
        "landlord_id": null,
        "facility_id": null,
        "facility_type_id": null,
        "properties_status": null,
        "leases_status": null,
        "expense_category_id": null,
        "lease_component_id": null,
        "landlord_ids": [],
        "facility_ids": [1],
        "facility_block_ids": [],
        "facility_wing_ids": [],
        "facility_floor_ids": [],
        "buckets": []
      },
      "generated_at": "2026-07-15T14:52:57+03:00"
    },
    "report": [
      {
        "bucket": "overview",
        "header": {
          "label": "Summary",
          "sort": { "applied": ["name", "property", "lease_id"], "default": ["name", "property", "lease_id"], "source": "default" }
        },
        "fields": [
          { "label": "#", "key": "serial", "format": "integer", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": true, "sortable": false },
          { "label": "Lease", "key": "lease_id", "format": "id", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false, "sortable": true },
          { "label": "Landlord ID", "key": "landlord_identifier", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": false, "togglable": true, "sortable": true },
          { "label": "Tenant", "key": "name", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false, "sortable": true },
          { "label": "Property", "key": "property", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false, "sortable": true },
          { "label": "Invoices", "key": "invoice_numbers", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": false, "togglable": true, "sortable": true },
          { "label": "Balance B/F", "key": "balance_bf", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": true, "sortable": true },
          { "label": "Billings", "key": "total_billings", "format": "money", "type": "subtotal", "weight": "font-medium", "background_color": "danger", "alignment": "right", "visible": true, "togglable": false, "sortable": true },
          { "label": "Collections", "key": "total_collections", "format": "money", "type": "subtotal", "weight": "font-medium", "background_color": "danger", "alignment": "right", "visible": true, "togglable": false, "sortable": true },
          { "label": "Balance C/F", "key": "balance_cf", "format": "money", "type": "grosstotal", "weight": "font-bold", "background_color": "none", "alignment": "right", "visible": true, "togglable": false, "sortable": true }
        ],
        "items": [
          {
            "serial": { "value": 1 },
            "lease_id": { "value": 1 },
            "landlord_identifier": { "value": "LL-0042" },
            "name": { "value": "Super Admin" },
            "property": { "value": "Riverside Mixed-Use Plaza" },
            "invoice_numbers": { "value": "9911, 9915" },
            "balance_bf": { "value": 0 },
            "total_billings": { "value": 34800 },
            "total_collections": { "value": 30000 },
            "balance_cf": { "value": 4800 },
            "type": "normal"
          },
          {
            "lease_id": { "value": null },
            "landlord_identifier": { "value": null },
            "name": { "value": "Total" },
            "property": { "value": null },
            "invoice_numbers": { "value": null },
            "balance_bf": { "value": 0 },
            "total_billings": { "value": 34800 },
            "total_collections": { "value": 30000 },
            "balance_cf": { "value": 4800 },
            "type": "subtotal",
            "background_color": "secondary"
          }
        ],
        "summary": {
          "balance_bf": 0,
          "total_billings": 34800,
          "total_collections": 30000,
          "balance_cf": 4800
        }
      },
      { "bucket": "summary_by_account", "header": { "label": "Summary by Account" }, "fields": [ "…" ], "items": [ "…" ], "summary": { "…": "…" } },
      { "bucket": "billings",           "header": { "label": "Billings" },           "fields": [ "…" ], "items": [ "…" ], "summary": { "…": "…" } },
      { "bucket": "collections",        "header": { "label": "Collections" },        "fields": [ "…" ], "items": [ "…" ], "summary": { "…": "…" } },
      { "bucket": "graphs",             "header": { "label": "Graphs", "kind": "charts", "charts": [ "…" ] }, "fields": [], "items": [], "summary": {} }
    ],
    "summary": {
      "lease_count": 1,
      "total_balance_bf": 0,
      "total_billings": 34800,
      "total_collections": 30000,
      "total_balance_cf": 4800
    }
  }
}
```

Example of the dynamic-column buckets (from the same call) — note the injected `account_2_billings` /
`component_2` columns come back `togglable: true` and carry their entity ref:

```jsonc
// A per-account column in the `summary_by_account` bucket's fields — carries account_id
{ "label": "Rent Billings", "key": "account_1_billings", "format": "money", "type": "normal",
  "weight": "font-normal", "background_color": "info", "alignment": "right", "togglable": true,
  "visible": true, "account_id": 1 }

// A per-component column in the `billings` bucket's fields — carries component_id
{ "label": "Rent", "key": "component_1", "format": "money", "type": "normal",
  "weight": "font-normal", "background_color": "info", "alignment": "right", "togglable": true,
  "visible": true, "component_id": 1 }

// The same idea in `summary_by_property`, but hidden by default — don't render it until the
// user turns it on in the column picker
{ "label": "Rent Billings", "key": "component_1_billings", "format": "money", "type": "normal",
  "weight": "font-normal", "background_color": "info", "alignment": "right", "togglable": true,
  "visible": false, "component_id": 1 }
```

Column order (keys) for the dynamic buckets, for reference. Every list starts with `serial`, which is
left out below:

```jsonc
// the `summary_by_property` bucket's fields (omitted entirely when exactly one property is selected)
[ "facility_id", "name", "balance_bf",
  "component_{id}_billings",    // ← per-component, injected before total_billings, visible: false
  "total_billings", "total_expected",
  "component_{id}_collections", // ← per-component, injected before total_collections, visible: false
  "total_collections", "balance_cf" ]

// the `overall_b_c_by_tenant` bucket's fields (`space` in place of `property`)
[ "lease_id", "landlord_identifier", "name", "space", "total_sqft", "invoice_numbers", "balance_bf",
  "component_{id}_billings",    // ← per-component (net of tax), injected before billings_tax
  "billings_tax", "total_billings", "total_expected",
  "component_{id}_collections", // ← per-component (net of tax), injected before collections_tax
  "collections_tax", "total_collections", "balance_cf" ]

// the `summary_by_account` bucket's fields
[ "lease_id", "landlord_identifier", "name", "property", "total_sqft", "invoice_numbers", "balance_bf",
  "account_{id}_billings",   // ← per-account, injected before total_billings
  "total_billings",
  "account_{id}_collections",// ← per-account, injected before total_collections
  "total_collections", "balance_cf" ]

// the `billings` / `collections` buckets' fields (`invoice_numbers` on `billings` only)
[ "lease_id", "landlord_identifier", "name", "property", "total_sqft", "invoice_numbers", "balance_bf",
  "component_{id}",          // ← per-component, injected before total_amount
  "total_amount", "total_tax", "gross_total", "balance_cf" ]
```

For how to render any of this generically (columns from `fields`, cell `value`/`color`, row and
column tints, subtotal/grosstotal emphasis), see the
[render guide in the contract](./README.md#how-to-render-report-template).
