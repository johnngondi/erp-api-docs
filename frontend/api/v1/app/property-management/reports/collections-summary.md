# Collections Summary Report API

Domain: `Property Management > Reports > Tenants > Collections Reports`

Base route:

`/api/v1/app/{company}/property-management/reports`

Collections Summary reads confirmed collections **across time**, in three buckets (by lease
component, by property, and once per landlord), each a matrix with a money column per period of the
chosen cycle. It answers **when** the money came in. Its sibling
[Property Collections](./property-collections.md) lists the same money receipt by receipt. It is
**read-only** and computed on the fly.

> **Read [the shared reports contract](./README.md) first.** This page documents what is specific to
> this report. The response envelope, the bucket keys, the field keys, the per-cell `{ value, color }`
> shape and the colour vocabulary live in the README and apply here unchanged.

## Endpoints

- `GET /reports/tenants/collections-reports/collections-summary` — requires
  `view-collections-summary-report`
- `GET /reports/tenants/collections-reports/collections-summary/export` — requires
  `export-collections-summary-report`. Takes a required `format` (`excel` | `pdf`); any other value,
  or none, returns `422` with a `format` error.
- Listed by [`GET /reports`](./README.md#discovering-reports--get-reports).

The two permissions are **independent**, and neither is shared with
[Property Collections](./property-collections.md) or
[Legal Fee Collection](./legal-fee-collection.md).

## Collections only

There is **no billed figure anywhere in this report**. Billed against collected is what
[Billings & Collections](./billings-and-collections.md) is for; a matrix of what came in has no room
for it.

This report and [Property Collections](./property-collections.md) (one row per receipt) read one
shared source, so **`summary.total_collected` here equals Property Collections'
`summary.total_collected`** for the same window — and it does not change when you change
`report_cycle`, because the cycle only decides how the money is spread across columns, never how much
of it there is. That equality is the quickest way to tell the two reports are in sync.

As there, collected means `lease_collections` with status `confirmed`; a `cancelled` collection never
appears.

## Filters

The [global filters](./README.md#global-filters) plus one:

| Param | Type | Meaning when omitted |
|---|---|---|
| [global filters](./README.md#global-filters) — `landlord_ids`, `facility_ids`, `facility_type_id`, `properties_status`, period | see the shared contract | all / current month |
| `buckets` | list of this report's bucket ids | Every bucket — see [Selecting buckets](./README.md#selecting-buckets--buckets) |
| `report_cycle` | `weekly` \| `monthly` \| `quarterly` \| `annually` | **`monthly`** |
| `facility_block_ids` / `facility_wing_ids` / `facility_floor_ids` | lists of `facility_blocks.id` / `facility_wings.id` / `facility_floors.id` | The whole property — only with exactly one property selected; see [below](#blocks-wings-and-floors) |

`header.filters` echoes every filter, `null` included — including `report_cycle`, which is `null` when
the default was used.

```
GET …/reports/tenants/collections-reports/collections-summary?period_from=2026-05-01&period_to=2026-07-31&report_cycle=monthly
```

Money is shown as stored, in each property's reporting currency — nothing is converted.

### Blocks, wings and floors

With exactly one property selected, `facility_block_ids`, `facility_wing_ids` and
`facility_floor_ids` narrow the report to part of it (several nodes are a union). Each lease counts
**whole** under the node of its **primary space** — the space of the item holding Rent, else
Service Charge, else the lowest-id spaced item. A lease with no space is in the property run
and out of every block / wing / floor run, so the block runs plus those leases add up to the property run.
A receipt follows the lease of the invoice on its first allocation.
Rules, `422`s and the add-up guarantee:
[Splitting by block / wing / floor](./README.md#splitting-by-block--wing--floor). The pickers
are filled from [`GET …/reports/filter-options/structure`](./README.md#picking-blocks-wings-and-floors).

## Buckets

**Default tabs:** `all-properties` (the screen opens on it; the API without `buckets` still returns every bucket — see [Default tabs](./README.md#default-tabs)).

Three levels, always in this order:

| `bucket` | `header.label` | Rows |
|---|---|---|
| `lease-components` | `By Lease Component` | one row per lease component collected anywhere in scope, ordered by component name, then a `Total` `subtotal` row |
| `all-properties` | `All Properties` | one row per property in scope, ordered by property name, then a `Total` `subtotal` row |
| `landlord-{id}` | the landlord's name, or `Unassigned` | one per landlord, by landlord name with `Unassigned` last: that landlord's properties only, ordered by property name, then its own `Total` row |

Landlord buckets carry `header.landlord` `{ id, name }`, `null` where the properties have no landlord
(the bucket id is then `landlord-0`). A property that collected nothing still gets a row, all zeros.

### Bucket and row order

- The **landlord buckets** are ordered by landlord **name**, case-insensitively, with
  **`Unassigned`** (`landlord-0`) **last**. Every property whose landlord cannot be resolved joins
  that one `landlord-0` bucket. This order is fixed: `sort` re-orders rows, never buckets.
- Default row order in each bucket (`header.sort.default`):

  | `bucket` | Default order |
  |---|---|
  | `lease-components` | component name: `["component"]` |
  | `all-properties` | property name: `["property"]`. Rows are **no longer grouped by landlord**; the landlord buckets do that |
  | `landlord-{id}` | property name: `["property"]` |

Re-sort any bucket with [`sort`](./README.md#sorting-rows--sort), for example
`sort[landlord-{id}]=-total` (or a period column such as `-period_0`), and the `Total` row stays last.
A key naming a period column this window does not produce is dropped.
[`columns`](./README.md#choosing-columns--columns) picks the columns shown and exported.

## Columns — generated at runtime

**Never hardcode the columns. Read `fields`.** The window is sliced into the cycle's calendar
periods, and each one contributes a money column:

| `key` | `label` | `format` | `togglable` | Notes |
|---|---|---|---|---|
| `component` / `property` | `Component` / `Property` | `string` | `false` | The leading label column |
| `period_0` … `period_n` | e.g. `May 2026` | `money` | **`true`** | One per period, in order; carries `period_from` and `period_to` |
| `total` | `Total` | `money` | `false` | `type: grosstotal` — the row's periods summed |

Every period column is **togglable**, so a long window stays readable; `total` is not.

Each period field carries its own bounds, so you never parse the key:

```jsonc
{ "label": "May 2026", "key": "period_0", "format": "money", "type": "normal",
  "weight": "font-normal", "background_color": "none", "alignment": "right",
  "visible": true, "togglable": true,
  "period_from": "2026-05-01", "period_to": "2026-05-31" }
```

> **Key naming.** Columns are keyed `period_0`, `period_1`, … — positional, not named after the dates
> they cover. This is the same convention the Income & Expenditure and
> [SC vs Expenses Summary](./sc-vs-expenses-summary.md) matrices use. The dates are on
> `period_from` / `period_to`; the `label` is what to print in the header.

## Periods are calendar-anchored

A period column is a whole week / month / quarter / year, **clamped** to the requested window. So a
column at either edge of the window may be a partial period, and it only ever counts money inside
`[period_from, period_to]`.

This means **the column count follows the calendar, not the length of the window**:

| Window | `report_cycle` | Columns |
|---|---|---|
| 2026-05-01 → 2026-07-31 | `monthly` | 3 — `May 2026`, `Jun 2026`, `Jul 2026` |
| 2026-05-01 → 2026-07-31 | `quarterly` | **2** — `Q2 2026` (May–Jun) and `Q3 2026` (Jul), because the window straddles the quarter boundary |
| 2026-04-01 → 2026-06-30 | `quarterly` | 1 — `Q2 2026` |
| 2026-07-01 → 2026-07-31 | `weekly` | 5 — ISO weeks, the first and last partial |

`summary.period_count` always tells you how many there are. Drive the table off `fields`, not off
your own date arithmetic.

## Summary

Both bucket-level and report-level `summary`:

| Key | Meaning |
|---|---|
| `total_collected` | Confirmed collections in the period. Equal to Property Collections' figure, and identical across every `report_cycle` |
| `period_count` | Period columns the cycle produced |

## Example response — the `all-properties` bucket

```jsonc
{
  "bucket": "all-properties",
  "header": { "label": "All Properties" },
  "fields": [
    { "label": "Property", "key": "property", "format": "string", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "left", "visible": true, "togglable": false },
    { "label": "May 2026", "key": "period_0", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": true, "period_from": "2026-05-01", "period_to": "2026-05-31" },
    { "label": "Jun 2026", "key": "period_1", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": true, "period_from": "2026-06-01", "period_to": "2026-06-30" },
    { "label": "Jul 2026", "key": "period_2", "format": "money", "type": "normal", "weight": "font-normal", "background_color": "none", "alignment": "right", "visible": true, "togglable": true, "period_from": "2026-07-01", "period_to": "2026-07-31" },
    { "label": "Total", "key": "total", "format": "money", "type": "grosstotal", "weight": "font-bold", "background_color": "none", "alignment": "right", "visible": true, "togglable": false }
  ],
  "items": [
    { "type": "normal", "property": { "value": "KAHAWA HOUSE" },
      "period_0": { "value": 2768333.33 }, "period_1": { "value": 2808333.33 },
      "period_2": { "value": 2768333.34 }, "total": { "value": 8345000.00 } },
    { "type": "subtotal", "background_color": "secondary", "property": { "value": "Total" },
      "period_0": { "value": 2798333.33 }, "period_1": { "value": 3108333.33 },
      "period_2": { "value": 2768333.34 }, "total": { "value": 8675000.00 } }
  ],
  "summary": { "total_collected": 8675000.00, "period_count": 3 }
}
```

No cell in this report carries a `color` — there is no rate to band here.

## Export

`…/collections-summary/export?format=excel|pdf`, taking every filter the view endpoint takes,
`report_cycle` included — so the export has exactly the columns on screen. The frontend exports the
current view by replaying the query string with `format` appended.
