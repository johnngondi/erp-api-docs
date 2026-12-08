# Lease Exit Notices API

Domain: `Property Management > Lease Management`

Base route:

`/api/v1/app/{company}/property-management/lease-management/exit-notices`

These endpoints allow staff users to manage all lease exit notices across leases.

## Endpoints

- `GET /exit-notices`
- `GET /exit-notices/quote` - a tenant's leases on a property, with their figures (row 148)
- `POST /exit-notices`
- `GET /exit-notices/{tenantExitNotice}`
- `PUT/PATCH /exit-notices/{tenantExitNotice}`
- `DELETE /exit-notices/{tenantExitNotice}`

## List Exit Notices

`GET /api/v1/app/{company}/property-management/lease-management/exit-notices`

Supported query params:

- Filters:
  - `filter[search]`
  - `filter[id]`
  - `filter[lease_id]` (any lease the notice covers, not only its first - row 148)
  - `filter[initiated_by_id]`
  - `filter[exit_date]`
  - `filter[status]`
  - `filter[type]` (`termination` or `deposit_refund`)
  - `filter[created_at]`
  - `filter[tenant_id]` (mapped to `lease.user_id`)
  - `filter[facility_id]` (mapped to `lease.facility_id`)
  - `filter[lease.user_id]`
  - `filter[lease.facility_id]`
- Sort:
  - `sort=id,lease_id,exit_date,created_at,updated_at,deposit_held,arrears,repair_damages_cost`
- Pagination:
  - `per_page`
  - `page`

Examples:

- `GET /api/v1/app/12/property-management/lease-management/exit-notices?filter[lease.user_id]=77`
- `GET /api/v1/app/12/property-management/lease-management/exit-notices?filter[search]=vacating&sort=-created_at`

## Termination and deposit refund notices

An exit notice has a `type`:

| `type` | Meaning |
|---|---|
| `termination` | Ends the lease. The default (color `danger`) |
| `deposit_refund` | Refunds the deposit of a lease that is **already terminated**, or that has a termination notice. It never ends the lease (color `info`) |

Fields:

- `type` (request, optional, default `termination`; response `{ value, label, color }`). **Not editable
  after creation.**
- `refund_deposit` (boolean; default `true` when staff create). On a termination it also refunds the
  deposit on approval. A deposit refund notice always refunds: the value is ignored and returned as
  `true`. On a pending notice it can be changed with `PUT/PATCH` (ignored on a deposit refund); the
  deposit, arrears and repair figures are then recomputed, or cleared when it is switched off.
- **`auto_credit_arrears` is removed** (2026-12-08) from requests and responses; it is ignored if sent.
  Approval never credits arrears: the **whole deposit** is refunded. `arrears_cleared` is removed
  from the quote, the items and `overall` too.

**Approval behaviour**

- `termination`: terminates the lease; with `refund_deposit=true` it also raises the deposit refund
  bill and marks the deposits refunded.
- `deposit_refund`: the refund steps only; the lease status is untouched.
- A pending deposit refund does not put spaces "on notice" and does not block lease merges.
- Approval conditions can use the facts `type` and `refund_deposit`.

## One notice per tenant (row 148)

A notice is raised for **a tenant on a property** and covers the lease picked, or all their leases
there. Each lease is an **item** with its own reason, damages and documents; the notice has one exit
date, one `type` / `refund_deposit` choice and **one approval** - rejecting it rejects all its
leases. On approval each lease is closed (terminated, its deposit refund bill raised and its deposits
marked refunded, per the notice's [type and `refund_deposit`](#termination-and-deposit-refund-notices)).
The whole deposit is refunded; arrears are no longer credited from it.

The screen: pick the property, then the tenant (`GET /users/tenants?filter[facility_id]=…`), the exit
date and optionally one lease; then an **Overall** tab and one tab per lease.

### Quote: the tenant's leases and their figures

`GET /exit-notices/quote?facility_id=…&tenant_id=…[&lease_id=…][&type=termination|deposit_refund][&refund_deposit=0|1]`

Writes nothing. Lists the tenant's active, suspended and terminated leases on the property (or the
one `lease_id`), leaving out any lease an approved (`completed`) notice has already closed. A lease
terminated without a notice can still be given one, to settle its deposit and arrears; approving it
skips the termination and does the rest as usual.

```json
{
  "data": {
    "leases": [
      { "lease_id": 91, "spaces": ["A-3-07"], "status": { "value": "active", "color": "success" },
        "deposit_held": 30000, "arrears": 5000, "open_exit_notice_id": null }
    ],
    "type": { "value": "termination", "label": "Termination", "color": "danger" },
    "refund_deposit": true,
    "overall": { "leases_count": 1, "deposit_held": 30000, "arrears": 5000 }
  }
}
```

- New params: `type` (default `termination`) and `refund_deposit` (default `true`). The response echoes
  both.

- `open_exit_notice_id` is set when the lease is already on a notice **of the same type** awaiting
  approval: it cannot go on another, so show it disabled.
- For `type=deposit_refund`, leases that cannot take one (not terminated and no termination notice, or
  deposits already refunded) are **omitted**.
- With `refund_deposit=false`, `deposit_held` and `arrears` are `null`.
- `arrears_cleared` is removed from the quote.
- **What the tenant gets** on a lease: `deposit_held - arrears - repair_damages_cost`, never below 0.
  Work it out on the form as damages are entered; the notice returns it once saved.

### Initiate for a tenant

`POST /exit-notices` with `leases`:

| Field | Required | Type | Notes |
|---|---|---|---|
| `facility_id` | Yes | integer | The property |
| `tenant_id` | Yes | integer | The tenant (`users.id`) |
| `exit_date` | Yes | date | One exit date for the notice |
| `type` | No | string | `termination` (default) or `deposit_refund` |
| `refund_deposit` | No | boolean | Default `true`. Whether a termination also refunds the deposit; ignored on a deposit refund |
| `leases` | Yes | array | The lease picked, or all the tenant's leases on the property; at least one |
| `leases.*.lease_id` | Yes | integer | Each once; the tenant's, on this property, active, suspended or terminated, not closed by a completed notice, not on another open notice |
| `leases.*.reason_for_exit` | Yes | string | |
| `leases.*.repair_damages_cost` | No | number | Min 0 |
| `leases.*.supporting_upload_id` | No | integer | |
| `leases.*.repairs_cost_quote_upload_id` | No | integer | |

A lease that fails a check answers `422` on `leases.{i}.lease_id` (`lease_id` on the single-lease form)
with the reason (not this tenant's lease on this property; any other status; already closed by exit
notice #N, so its deposit is not refunded twice; already on exit notice #N awaiting approval).
Further rules:

- A lease takes at most **one open or completed `termination`** and **one `deposit_refund`** notice.
- A `deposit_refund` needs the lease to be `terminated`, or to have a pending or completed termination
  notice. It is refused when the lease's deposits are already refunded, or an open deposit refund
  notice exists.
- Allowed lease statuses are unchanged: active, suspended and terminated.
- **When the refund does not apply** (a termination with `refund_deposit=false`) no deposit, arrears
  or repair figures are computed: repair fields sent are dropped and the figures come back `null`.

### The notice's figures

Every notice response carries:

- `type` (`{ value, label, color }`) and `refund_deposit` (boolean).
- `items[]`: one per lease - `lease_id`, `lease`, `deposit_held`, `arrears`,
  `repair_damages_cost`, `tenant_gets`, `reason_for_exit`, `supporting_upload(_id)`,
  `repairs_cost_quote_upload(_id)`. Each upload is the full upload object (`file_name`, `type`,
  `extension`, `size`, `created`, `source_url`, ...), the same shape as the notice's own, on create,
  show, update and the list. `id` is `null` on a notice raised before row 148, which reads as
  one item made from the notice itself.
- `overall`: `leases_count`, `deposit_held`, `arrears`, `repair_damages_cost`,
  `tenant_gets` - the Overall tab.
- When the refund does not apply, the notice's `deposit_held`, `arrears` and `repair_damages_cost`,
  and `deposit_held`, `arrears`, `repair_damages_cost` and `tenant_gets` on each item and on
  `overall`, are `null`. `arrears_cleared` is removed and so is `auto_credit_arrears`.

The notice's own `deposit_held`, `arrears`, `repair_damages_cost` and `reason_for_exit` are its items'
totals (reasons joined); `lease` is its first lease. A notice with one lease still carries that lease's
documents on itself, as before.

## Initiate Exit Notice (one lease)

The single-lease form below still works and makes a notice with one item.

`POST /api/v1/app/{company}/property-management/lease-management/exit-notices`

Request body:

| Field | Required | Type | Notes |
|---|---|---|---|
| `lease_id` | Yes | integer | Must exist in `leases.id` |
| `exit_date` | Yes | date string | Format: `YYYY-MM-DD` |
| `reason_for_exit` | Yes | string | Exit reason |
| `supporting_upload_id` | No | integer | Must exist in `uploads.id` |
| `type` | No | string | `termination` (default) or `deposit_refund` |
| `refund_deposit` | No | boolean | Default `true` |
| `repair_damages_cost` | No | number | Min `0`. Repair or damage cost deducted from the refund |
| `repairs_cost_quote_upload_id` | No | integer | Must exist in `uploads.id`. The quote backing the repair cost |

Notes:

- `deposit_held` and `arrears` are computed automatically. They are the lease's
  `total_deposit_amount` and `current_arrears` at the moment of initiation, so a form can preview
  them from `GET leases/{lease}` before submitting.
- The app shows amount to refund as `deposit_held` - `arrears` - `repair_damages_cost`, floored
  at `0`. That is the tenant's share, which management pays out manually (by cheque). Processing
  posts the whole deposit to landlord expenses as one deposit refund bill (arrears are no longer
  credited from it). Repairs are part
  of that expense, so `repair_damages_cost` is not deducted from the bill.
- The tenant portal does not accept the repair fields on create. Staff set them.
- Anyone who can view the lease can initiate its exit notice: the `view-lease` permission plus an
  allocation to the lease's property. `update-lease` is not required. A lease on a property the
  user is not allocated to returns `403` with `You are not assigned to this property.`

## Update Exit Notice

`PUT/PATCH /api/v1/app/{company}/property-management/lease-management/exit-notices/{tenantExitNotice}`

Request body may include:

- `exit_date`
- `reason_for_exit`
- `supporting_upload_id`
- `repair_damages_cost`
- `repairs_cost_quote_upload_id`
- `refund_deposit` (while the notice is pending; ignored on a deposit refund. `type` cannot be changed)

`repair_damages_cost` and `repairs_cost_quote_upload_id` are intended for staff-side evaluation updates.

**Per lease (row 148):** send a lease's reason, damages and documents under `leases`:

```json
{ "exit_date": "2026-11-30", "leases": [ { "lease_id": 92, "repair_damages_cost": 2500, "reason_for_exit": "Updated" } ] }
```

Each `leases.*.lease_id` must be on the notice (`422` otherwise). The top-level `reason_for_exit`,
`supporting_upload_id`, `repair_damages_cost` and `repairs_cost_quote_upload_id` still work on a notice
with one lease; on a notice with several they answer `422` on `leases` - send them per lease. A
notice raised before row 148 (its `items.0.id` is `null`) takes them both ways too: under `leases`
with its one `lease_id`, or at the top level. Every
edit re-reads each lease's deposit held and arrears exactly as create does: deposit held is the lease's
full deposit, whether or not its deposit invoice is paid (an unpaid deposit invoice shows in the
arrears, so it cancels out), and arrears are the lease's balance (billed less collected).

## Delete Exit Notice

`DELETE /api/v1/app/{company}/property-management/lease-management/exit-notices/{tenantExitNotice}`

Deletes the notice, its items and associated approval artifacts, and releases every lease it covered.
