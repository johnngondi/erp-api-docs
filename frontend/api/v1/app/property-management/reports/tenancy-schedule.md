# Tenancy Schedule Report API

Domain: `Property Management > Reports > Tenants > Tenancy Reports`

Base route:

`/api/v1/app/{company}/property-management/reports`

The Tenancy Schedule report is a **point-in-time occupancy schedule**. For each property it lays out
the physical hierarchy **Block › Wing › Floor › Space** and, for every space, shows its name,
category, type, size, status, the tenant (when leased), the tenant's lease start/end, billing
cycle and escalation, and the per-month billable amounts (Rent, Service Charge, Parking, Signage — any
autobilled component), each beside the rate captured on the lease (per SqFt, per bay, per sign). It is
**read-only** and computed on the fly.

Occupancy is reconstructed **as of the selected period** (`period_from` … `period_to`, defaulting to
the current month): the report shows who held each space *then*, not just now — see
[Historical occupancy](#historical-occupancy).

> **Read [the shared reports contract](./README.md) first.** This page documents only what is specific
> to this report. The response envelope (`header` + a `report` array of buckets + `summary`), the
> bucket keys, the field keys, the per-cell `{ value, color }` shape, and the colour vocabulary all
> live in the README.

## The one place this report departs from the contract

Every other report's `items` is a **flat** list of rows. **This report's `items` is a nested tree.**
Group nodes (block / wing / floor) carry a `label` and a `children` array; only the **Space leaves**
carry the field-keyed cells that the `fields` describe. Render it with a tree-aware variant of the
report template (indent by `depth`); the envelope, bucket keys and cell shape are otherwise unchanged.

## Endpoints

- `GET /reports/tenants/tenancy-reports/tenancy-schedule` — requires `view-tenancy-schedule-report`
- `GET /reports/tenants/tenancy-reports/tenancy-schedule/export` — requires
  `export-tenancy-schedule-report`. Takes a required `format` (`excel` | `pdf`) plus the same
  filters as the report (below) and downloads the generated file — see
  [the shared contract](./README.md#permissions--export).

> **Deprecated paths.** This report used to sit directly under tenants.
> `GET /reports/tenants/tenancy-schedule` and `GET /reports/tenants/tenancy-schedule/export` still
> answer — same controllers, same permissions, same payload — but are **deprecated aliases**:
> migrate to the paths above, which are the only ones
> [`GET /reports`](./README.md#discovering-reports--get-reports) lists. The permission names did
> not change.
- Listed by [`GET /reports`](./README.md#discovering-reports--get-reports) — the discovery
  endpoint describes the report URL, permissions, filter descriptors, buckets and columns,
  summary keys and export formats, so none of it needs hardcoding.

## Filters (query params)

All filters are **optional** and flat (not nested under `filter[...]`). The
[global filters](./README.md#global-filters) apply, plus the block / wing / floor lists every tenant
report takes:

| Param | Type | Meaning when omitted |
|---|---|---|
| `landlord_ids` | list of `users.id` | All landlords (global) |
| `facility_ids` | list of `facilities.id` | All properties (global) |
| `facility_type_id` | `facility_types.id` | All property types (global) |
| `properties_status` | enum `App\Enums\Status` | Any property status (global) |
| `period_from` / `period_to` | date `Y-m-d` | Current month (global) — a schedule is a current snapshot, so the period is echoed but does not change occupancy |
| `buckets` | list of this report's bucket ids | Every bucket (global) — see [Selecting buckets](./README.md#selecting-buckets--buckets) |
| `landlord_id` / `facility_id` | single id — **deprecated** aliases, merged into the lists | (global) |
| `facility_block_ids` | list of `facility_blocks.id` | The whole property tree |
| `facility_wing_ids` | list of `facility_wings.id` | The whole property tree |
| `facility_floor_ids` | list of `facility_floors.id` | The whole property tree |
| `facility_block_id` / `facility_wing_id` | single id — **deprecated** aliases of `facility_block_ids` / `facility_wing_ids`, merged into them | The whole property tree |

### Rooting the tree at blocks, wings and floors

- The block / wing / floor lists (and their deprecated aliases) are accepted only when **exactly one
  property is selected**. Otherwise the `422` is on `facility_ids`: `"Select exactly one property to
  filter by block, wing or floor."` — this includes a block or wing sent **without** a property,
  which used to fail with a "property required" error. Each node must belong to that property
  (`422` on the list, or on the alias key when the alias was sent), and the property must be one the
  caller is allocated to. See
  [Splitting by block / wing / floor](./README.md#splitting-by-block--wing--floor).
- **One** node selected: its **own** row is omitted and the tree **starts at its children** (a
  block's wings/floors, a wing's floors, a floor's spaces), which become the top-level `items` at
  `depth: 0` — as before.
- **Several** nodes selected: each selected block / wing / floor is a **root node** of its own —
  a group node at `depth: 0` with `row_kind` `block`, `wing` or `floor` — with its subtree beneath.
  The bucket therefore has several top-level groups, in tree order.
- A selection inside a selected node refines it: Block A plus a floor inside Block A roots the
  tree at that floor, not at Block A.
- This report splits **per space**, while the other tenant reports split **per lease** by its
  primary space. A lease holding a shop in Block A (with the Rent) and a parking bay in Block B
  shows the parking bay under Block B here, but all of its money under Block A in every other
  report.
- The pickers are filled from
  [`GET …/reports/filter-options/structure`](./README.md#picking-blocks-wings-and-floors).

## Buckets

**Default tabs:** none — all buckets (no bucket is declared `default: true`, so the Tabs filter starts empty; see [Default tabs](./README.md#default-tabs)).

- **Exactly one property selected** → exactly **one** `property_{id}` bucket (optionally rooted at
  the selected blocks / wings / floors).
- **Otherwise** (none or several selected) → **one `property_{id}` bucket per property** in scope,
  ordered by name.
  **There is no `overview` bucket** — every bucket is a property.

Each bucket's `header` carries `label` (the property name), `property { id, name }`, and `currency`
(the property's reporting currency, for reference — see the currency note below).

**Every bucket is `sortable: false`.** The tree's order (block → wing → floor → space) is the
schedule, so every field carries `sortable: false`, no bucket has a `header.sort`, and a
`sort[property_{id}]` entry is accepted but its keys are dropped. See
[Buckets that are never sorted](./README.md#buckets-that-are-never-sorted).
[`columns`](./README.md#choosing-columns--columns) still applies, and the export prints only the
visible columns.

## Columns (`fields`)

The leaf/space columns, in order: `name` (Space), `category`, `type`, `size`, `status`, `tenant`,
`lease_id` (Lease), `landlord_identifier` (Landlord ID, `togglable: true`), `lease_start`, `lease_end`,
`billing_cycle`, `escalation_rate` (Escalation, `togglable: true`), then, **per autobilled component
present in the property**, two columns: its monthly **amount** and, immediately after it, its
**rate**, then `total` (Total/M, `type: grosstotal`).

| Key | Label | Format | Notes |
|---|---|---|---|
| `escalation_rate` | Escalation | `string`, left | e.g. `"5% every 12 months"`; static, `togglable: true` |
| `component_{id}` | `{component}/M`, e.g. `Rent/M`, `Parking/M` | `money`, right | dynamic, carries `component_id`, `togglable: true` |
| `component_{id}_rate` | `{component}/SqFt` (area-priced), `{component}/Bay` (the parking-fee component), `{component}/Sign` (the signage-fee component), e.g. `Rent/SqFt`, `Service Charge/SqFt`, `Parking/Bay` | `money`, right | dynamic, right after its amount column, carries the same `component_id`, `togglable: true` |

So a property with Rent, Service Charge and Parking ends its columns
`… billing_cycle, escalation_rate, component_1, component_1_rate, component_2, component_2_rate,
component_8, component_8_rate, total`.

The text columns use `format: string`; `component_{id}`, `component_{id}_rate` and `total` use
`format: money` and carry **bare numbers** (`120000.0`, 2dp) — the currency is named once on the
bucket, not repeated in every cell. A space that does not carry one of the property's component
columns has `value: null` in both its amount and its rate column. **Rates are never summed into
`total`** and have no entry in the `summary`.

### Derivations

- **category** — the space's *effective facility type* title: `FacilityType(space.type_id).title`, or,
  when the space has no `type_id`, the parent **property's** facility type title.
- **type** — Parking (`is_parking`, prefixed with the parking type, e.g. `Closed Parking`), Signage
  (`is_signage`), the residential-unit title when the space is a dwelling (`Studio` for a 0-bedroom
  unit), else `Leasable Space` / `Common Area` / `Landlord Space` by `space_type`.
- **size** — `facility_spaces.size` with the space unit, e.g. `"40 SqFt"`.
- **status** — **period-derived** (not the live stored status): computed from the leases that held the
  space during the selected period. Parking/signage are single-slot (`Unavailable` when held, else
  `Available`); other spaces follow the rent/SC split (`Unavailable` / `Only Service Charge Available`
  / `Only Rent Available` / `Available`), with `Under Consideration` for a free space that has an open
  application. The cell carries the status `color`.
- **tenant**, **lease_id**, **landlord_identifier**, **lease_start** / **lease_end** (`Y-m-d`), **billing_cycle**, and
  **amounts** — from the space's **primary holding lease for the period** (rent holder → SC holder →
  parking → signage → the latest overlapping lease). `lease_id` names that primary lease, so a space
  held by two leases — rent on one, service charge on another — shows only the primary one, exactly
  as the Tenant column already does. `landlord_identifier` is what the landlord calls the tenant in
  their own system (`leases.landlord_identifier`) on that same primary lease; `null` when the lease
  has none or the space is vacant. Group nodes (block / wing / floor) carry no field cells at all,
  so the column is blank on them. Monthly amount per component is `SUM(lease_item_components.cost_per_month)`
  over autobilled components. Parking and signage occupancy is resolved through the lease's
  `is_parking_fee` / `is_signage_fee` components (there is no dedicated occupancy column for them).
- **component_{id}_rate** — the rate captured on the tenancy schedule for that component on the
  space: `lease_item_components.cost_per_sqft` for an area-priced component (`/SqFt`); for the
  parking-fee (`/Bay`) and signage-fee (`/Sign`) components, where one bay or sign is one space, the
  space's own `lease_item_components.cost_per_month`. When several leases overlap the space the
  amount sums them, but the rate is taken from **one** lease: the space's primary lease (the one the
  tenant and lease columns show) when it carries the component, otherwise the latest overlapping
  lease that does. `null` on a vacant space or a space without that component; group nodes carry no
  cells.
- **escalation_rate** — the primary lease's escalation from `lease_escalations`, preferring the one
  on its **Rent** component (`lease_components.is_rent`) and falling back to an escalation on any
  other component when Rent has none. Among those, the one whose window covers today (`start_at` ≤
  today, `end_at` open or ≥ today) wins, else the latest by `start_at`. Shown as
  `"{rate}% every {period} {cycle}"` — the rate without trailing zeros (`5`, `7.5`), the cycle
  singular for a period of one (`"3% every 1 year"`). The cell also carries the numeric rate as
  `sort_value` (stripped from the HTTP payload, see the
  [shared contract](./README.md)). `null` when the space is vacant or the lease has no escalation.

### Currency

Amounts are `lease_item_components.cost_per_month` **as stored, in each lease's own currency** —
nothing is converted. The currency is stated once, on the bucket, as `header.currency`
`{ code, name }`; exports append it to the bucket title (`Riverside Plaza (KES)`) and the cover names
it in full.

Because nothing is converted, the bucket can only name a currency while its leases agree on one:

| The property's occupied spaces | `header.currency` |
|---|---|
| all on leases in one currency | that currency |
| **on leases in two or more currencies** | **`null`** — the export prints the bucket title bare rather than stamping one code over rows in another |
| none (no occupancy in the period) | the property's reporting currency |

## Historical occupancy

The report answers "who occupied this space during `period_from … period_to`?" — pick a past month and
you see the tenant, lease dates, amounts, and status as they were **then**.

A lease holds a space while its **occupancy window overlaps the selected period**. The window is
`[start_at … terminated_at]`:

- A lease **ends only when it is terminated** (completing a tenant exit notice terminates the lease,
  which stamps `terminated_at`). It does **not** end at `end_at` — `end_at` is merely the legal expiry;
  a lease past its `end_at` but not yet terminated is still active and still holding its spaces. `end_at`
  is shown only as the `lease_end` column.
- A never-terminated lease is **open-ended** and overlaps every period from its `start_at` onward.
- All lease statuses are considered when reconstructing a period (a lease terminated since then must
  still appear for a period it covered).

This applies uniformly to rent, service charge, parking, and signage — each resolved via its lease
component flag — so a parking bay or signage panel correctly shows its historical tenant, not a blank.

## Item node shapes

```jsonc
// Group node (block / wing / floor)
{ "row_kind": "block", "depth": 0, "label": "Block A", "children": [ /* … */ ] }

// Space leaf (a 40 SqFt shop: Rent 3,000/SqFt, Service Charge 750/SqFt; component 8 is Parking)
{
  "row_kind": "space", "depth": 3,
  "name":        { "value": "Shop G1" },
  "category":    { "value": "Commercial" },
  "type":        { "value": "Leasable Space" },
  "size":        { "value": "40 SqFt" },
  "status":      { "value": "Unavailable", "color": "danger" },
  "tenant":      { "value": "Java House Ltd" },
  "lease_id":    { "value": 41 },
  "landlord_identifier": { "value": "JAVA-01" },
  "lease_start": { "value": "2026-01-01" },
  "lease_end":   { "value": "2028-12-31" },
  "billing_cycle": { "value": "monthly" },
  "escalation_rate": { "value": "5% every 12 months" },
  "component_1": { "value": 120000.0 },
  "component_1_rate": { "value": 3000.0 },
  "component_2": { "value": 30000.0 },
  "component_2_rate": { "value": 750.0 },
  "component_8": { "value": null },
  "component_8_rate": { "value": null },
  "total":       { "value": 150000.0 }
}
```

`depth` is always relative to the bucket root, so the frontend indents purely by `depth` and never has
to know which levels a given property uses. Shallow properties simply produce shallower trees:

- only floors → `floor` (depth 0) → `space` (depth 1)
- only blocks → `block` (0) → `floor` (1) → `space` (2)
- only wings → `wing` (0) → `floor` (1) → `space` (2)

## Summary

Both the bucket `summary` and the report-level `summary` are **segmented by space class**:

```jsonc
"summary": {
  "commercial":  { "total_space": "500 SqFt", "occupied": "400 SqFt", "available": "100 SqFt", "rate": 0.80 },
  "parking":     { "total_spaces": 20, "occupied": 14, "available": 6, "rate": 0.70 },
  "signage":     { "total_spaces": 4,  "occupied": 4,  "available": 0, "rate": 1.00 },
  "residential": {
    "total_units": 30, "occupied": 22, "available": 8, "rate": 0.733,
    "by_type": [
      { "type": "Studio",    "total_units": 18, "occupied": 15, "available": 3, "rate": 0.833 },
      { "type": "2 Bedroom", "total_units": 12, "occupied": 7,  "available": 5, "rate": 0.583 }
    ]
  }
}
```

- **Commercial** is measured by **leasable area**, not space count: `total_space` is the property's
  `leasable_space` (or, when the tree is rooted at selected nodes, the **sum** of the selected roots'
  `leasable_space`) and `occupied` is the
  summed **size** of its leased spaces. `available` = `total_space − occupied`; `rate` =
  occupied / total_space. The three area figures are preformatted `"<n> SqFt"` strings; `rate` stays a
  number.
- **Parking / Signage** are counted **by space**: `occupied` = the space is leased in the period;
  `available` = not; `rate` = occupied / total.
- **Residential** is rolled up **per residential-unit type** using each unit's `quantity` /
  `allocated` (`available` = `quantity − allocated`), so units shared by several spaces are not
  double-counted; `by_type` breaks it down per unit title.

There is no pagination, sort, or include — a report is returned whole for the resolved period, in
tree order ([never sorted](./README.md#buckets-that-are-never-sorted)).
