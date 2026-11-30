# Remittances API

Domain: `Property Management > Finance`

Base route:

`/api/v1/app/{company}/property-management/finance/remittances`

## Endpoints

- `GET /remittances`
- `GET /remittances/create` (preview options/calculation before create)
- `GET /remittances/create-bulk` (bulk preview by period; optional landlord filter)
- `POST /remittances/create-bulk` (bulk create remittances, regular or advance)
- `POST /remittances`
- `GET /remittances/{remittance}`
- `DELETE /remittances/{remittance}`
- `PATCH /remittances/{remittance}/cancel`

Notes:

- `PUT/PATCH /remittances/{remittance}` route exists but is currently not implemented in controller.
- **`PATCH /remittances/{remittance}/approve` has been removed.** Remittances are approved
  through the shared approval chain now - see [Approval](#approval) below.

## List Remittances

`GET /api/v1/app/{company}/property-management/finance/remittances`

Supported query params:

- Filters:
  - `filter[search]` (Scout-backed search; supports CSV IDs)
  - `filter[facility_id]`, `filter[landlord_id]`, `filter[status]`
  - `filter[is_advance]`: `1` for advance remittances, `0` for the regular (Monthly) ones
  - `filter[created_at]`, `filter[period_from]`, `filter[period_to]`

**Ids, `status`, `type` and `is_advance` match exactly.** They were partial until 2026-09-29, so
`filter[status]=paid` also returned `unpaid` and `partially-paid`, and `filter[facility_id]=6`
returned rows for facility 60. Send the whole value. Date filters are still partial, so
`filter[created_at]=2026-09` means that month.
Every date filter also takes a range, `filter[created_between]=2026-09-01,2026-09-30`; see
[List filters](../../../list-filters.md) for each one's name.
- Sort:
  - `sort=id,period_from,period_to,total_income,total_expenses,remittable_amount,created_at,updated_at`
- Include:
  - `include=receipts,expenses`
- Pagination:
  - `per_page`, `page`

Enum filter options:

- `filter[status]`: `pending`, `unpaid`, `paid`, `cancelled`, `rejected` (from `RemittanceStatus` enum)

`pending` now means "waiting on an approver". A company with no approval template for
remittances never produces one - see [Approval](#approval).

Sample list response (`FacilityRemittanceResource`):

```json
{
  "data": [
    {
      "id": 910,
      "public_url": "https://api.example.com/remittances/Yx3...40 random chars",
      "notes": "May landlord remittance",
      "period_from": {
        "raw": "2026-05-01T00:00:00.000000Z",
        "formatted": "01 May, 2026",
        "diff": "1 week ago"
      },
      "period_to": {
        "raw": "2026-05-07T23:59:59.000000Z",
        "formatted": "07 May, 2026",
        "diff": "2 days ago"
      },
      "is_advance": false,
      "total_income": "120000.00",
      "total_expenses": "15000.00",
      "remittable_amount": "105000.00",
      "landlord": { "id": 30, "name": "Jane Landlord" },
      "facility": { "id": 22, "name": "Riverside Plaza" },
      "currency": { "id": 1, "code": "KES" },
      "status": { "value": "unpaid", "color": "warning" },
      "created": {
        "raw": "2026-05-09T10:18:00.000000Z",
        "formatted": "09 May, 2026",
        "diff": "moments ago"
      },
      "updated": {
        "raw": "2026-05-09T10:18:00.000000Z",
        "formatted": "09 May, 2026",
        "diff": "moments ago"
      }
    }
  ]
}
```

`public_url` is the remittance advice page the landlord opens without signing in - see
[Public Remittance Page](#public-remittance-page).

## Create/preview payload

| Field | Required | Type |
|---|---|---|
| `facility_id` | Yes | integer (`facilities.id`) |
| `period_from` | Yes | date |
| `period_to` | Yes | date |

### Expenses and the management fee

An expense is deducted from the landlord's remittance only when its category is one of the
management contract's `deductible_expenses` (an empty list deducts every category). Expenses in
any other category are not deducted, not attached to the remittance, and not listed on its advice.

**The management fee is an expense like any other** (since 2026-11-04). Its category is the
contract's `management_fee_expense_category_id`, falling back to the category of the management
fee expense type when the contract leaves it blank. The fee is always billed, but it is deducted
from the remittance only when that category is deductible. It used to be deducted, and attached,
whatever its category.

The preview (`GET /remittances/create`, and each row of the bulk preview) carries:

| Field | Type | Meaning |
|---|---|---|
| `management_fee_pretax` | number | The fee before VAT |
| `management_fee` | number | The fee with VAT: what is billed for the period |
| `management_fee_expense_category_id` | integer\|null | The category the fee bill and its expense are raised in |
| `management_fee_deductible` | boolean | `true` when the fee comes off `remittable_amount` |
| `total_expenses` | number | The other deductible expenses in the period; the fee is not in it |
| `remittable_amount` | number | Remittable collections − the fee (only when `management_fee_deductible`) − `total_expenses` − approved advances |

Show the management fee as a deduction only when `management_fee_deductible` is `true`.
Otherwise it is still billed, but paid out of money that is not remitted (for example service charge).

**The fee is posted on the last day of the remittance period** (since 2026-11-04): the bill's
invoice date, its posting date and its expense's `transaction_at` are all `period_to`, so the fee
reports in the period it was charged for, not the day the remittance was raised. The landlord's
customer invoice is still dated the day it is raised. Cancelling or rejecting the remittance
removes an unpaid fee outright, whatever month it is cancelled in; see
[What a rejection releases](#what-a-rejection-releases).

On the created remittance, `total_expenses` is the deductible expenses **plus the fee when it is
deductible**, and `expenses` lists the fee's expense only in that case. The fee bill records the
remittance that raised it (`billable_type`/`billable_id`), so cancelling or rejecting the remittance
cancels the fee either way.

A remittance is refused (`422` on `period_from`) while an expense older than the period is still
unremitted. Only deductible expenses count toward that check. A non-deductible expense, including
a non-deductible management fee, is never remitted, so it no longer blocks the next period.

### Period bounds

`period_from` and `period_to` are whole days. A remittance takes the collections and expenses from
the start of `period_from` to the **end** of `period_to` (23:59:59). Until 2026-11-30 it stopped at
midnight at the start of `period_to`. A receipt or bill posted later that day was left out of that
period's remittance and then blocked the next period as "older than the selected period".

### Preview notes

`notes` (on the single preview and on each bulk row) explains the figures. The notes about a
landlord-held collection account appear only on an advance preview (`is_advance`):

- "Cannot create advance remittance because the collection account is held by the landlord."
- "Remittance will always be 0 because the collection account is held by the landlord."

A regular preview of such a property simply shows `remittable_amount` 0. Until 2026-11-30 every one
of them carried both notes, even with the advance toggle off.

### Temporary carry-in of earlier periods

**In force from 2026-11-30 for the November 2026 remittances, and to be withdrawn afterwards.**

A regular remittance (single or bulk) is no longer refused for collections or deductible expenses
from before `period_from` that were never remitted. It takes them in instead: everything unremitted
up to the end of `period_to` counts, whatever its date. That covers the management fee too, which is
worked out on every collection taken in. The preview says so with a note:

- "Includes unremitted collections from before the selected period."
- "Includes unremitted expenses from before the selected period."

They replace the "older than the selected period" notes and the `422` on `period_from` for a regular
remittance. **Advances keep the guard.** An advance preview or create is still refused, and a bulk
advance row still has `can_advance: false`, while an earlier period has unremitted collections or
expenses.

When it is withdrawn, an earlier unremitted collection or expense blocks the next period again, as
described above.

## Bulk Remittance Preview

`GET /api/v1/app/{company}/property-management/finance/remittances/create-bulk`

Query params:

| Field | Required | Type | Notes |
|---|---|---|---|
| `period_from` | Yes | date | Start of remittance period |
| `period_to` | Yes | date | End of remittance period. Must be `>= period_from` |
| `landlord_id` | No | integer | Optional filter (`users.id`) |
| `is_advance` | No | boolean | Preview advance remittances. See [Bulk advance remittance](#bulk-advance-remittance) |

Response shape (`DataResource`):

- Returns only summary values per facility.
- Does not include detailed collections or expense line items.
- Amounts are rounded to the cent (they used to carry float error, e.g. `19399.999999999996`).
- Each row carries `has_management_contract`. A property with no management contract is listed
  with zero amounts and the note "No management contract is set for this property." It used to
  fail the whole preview. Disable it for selection: creating a remittance for it is still
  refused (`422` on `facility_id`).

Sample response:

```json
{
  "data": {
    "message": "Bulk remittance preview generated successfully.",
    "facilities": [
      {
        "landlord": { "id": 30, "name": "Jane Landlord" },
        "facility": { "id": 22, "name": "Riverside Plaza" },
        "total_collections": 120000,
        "management_fee_pretax": 10000,
        "management_fee": 11600,
        "management_fee_expense_category_id": 1,
        "management_fee_deductible": true,
        "total_expenses": 15000,
        "remittable_amount": 93400
      }
    ]
  }
}
```

## Bulk Remittance Create

`POST /api/v1/app/{company}/property-management/finance/remittances/create-bulk`

Route name: `property-management.finance.remittances.store-bulk`

Payload:

| Field | Required | Type | Notes |
|---|---|---|---|
| `facility_ids` | Yes | array[int] | Must be non-empty, distinct, and all ids must exist in `facilities.id` |
| `period_from` | Yes | date | Start of remittance period |
| `period_to` | Yes | date | End of remittance period. Must be `>= period_from` |

Sample payload:

```json
{
  "facility_ids": [22, 23, 24],
  "period_from": "2026-05-01",
  "period_to": "2026-05-31"
}
```

Sample response:

```json
{
  "data": {
    "message": "Bulk remittances created successfully.",
    "remittances": {
      "data": [
        {
          "id": 910,
          "notes": "FacilityRemittance for Riverside Plaza for Period 2026-05-01 - 2026-05-31",
          "total_income": "120000.00",
          "total_expenses": "26600.00",
          "remittable_amount": "93400.00",
          "status": { "value": "pending", "color": "secondary" },
          "landlord": { "id": 30, "name": "Jane Landlord" },
          "facility": { "id": 22, "name": "Riverside Plaza" }
        }
      ]
    }
  }
}
```

Bulk create raises a chain per remittance, exactly as the single create does. The `pending`
above is what a company with an approval template sees; without one each remittance comes back
`unpaid`. See [Approval](#approval).

## Bulk advance remittance

The bulk flow can raise advance remittances. The rules are the single advance's, applied per
property, and the amount input works like the bulk bill payment's.

**Preview:** `GET /remittances/create-bulk?period_from=…&period_to=…&is_advance=1`. Each row also
carries:

| Field | Type | Notes |
|---|---|---|
| `remittable_amount` | number | The most this property can be advanced, to the cent. Prefill the row's **To remit** input with it; that exact amount is accepted. |
| `can_advance` | boolean | `false` when the property can't be advanced. Show the row disabled. |
| `advance_refusal` | string or `null` | Why not: no management contract, the landlord holds the collection account, collections or expenses from an earlier period are not remitted yet, an advance is already open (pending or unpaid), or there is nothing available for the period. |

Properties that already have a regular remittance for the period are left out, as in the regular
preview, because their collections are already remitted.

**Create:** `POST /remittances/create-bulk` with `is_advance: true` and one row per property:

| Field | Required | Type | Notes |
|---|---|---|---|
| `is_advance` | Yes | boolean | `true` |
| `items` | Yes | array | At least one row |
| `items[].facility_id` | Yes | integer | Distinct |
| `items[].to_remit` | Yes | number | `> 0` and not above the property's `remittable_amount` |
| `period_from`, `period_to` | Yes | date | As above |

```json
{
  "is_advance": true,
  "period_from": "2026-05-01",
  "period_to": "2026-05-31",
  "items": [
    { "facility_id": 22, "to_remit": 50000 },
    { "facility_id": 23, "to_remit": 12500.5 }
  ]
}
```

The user can lower an amount but not raise it above the maximum. Drop rows at `0` before
submitting. `facility_ids` is ignored in advance mode.

It is **all or nothing**. If any row is refused, nothing is created, and the `422` names the row:
`errors["items.1.to_remit"] = ["Beta House: Amount to advance cannot exceed the calculated remittable amount."]`.
Show it against that row.

Each advance is created like a single one: no management fee bill, and an approval chain when the
company has a template for remittances. Success says "Bulk advance remittances created
successfully.". Without `is_advance` the endpoint works exactly as before.

## Approval

`FacilityRemittance` is a registered approvable model (`config('approvals.models')`) and is
driven by the shared approval framework, not by an endpoint of its own. Act on a remittance's
chain through `POST /access-management/approval-steps/{approvalStep}` - see
[Approval Steps](../../access-management/approvals.md). Configure the chain itself under
[Approval Templates](../../access-management/approval-templates.md).

The chain is started once, by `POST /remittances` (and by the bulk create), after the receipts
and expenses the remittance covers have been attached - a step's conditions are written against
those figures, so they have to be there before the chain is shaped.

### Where the chain shows up

Every remittance show response (lists only with `?with_approval_steps=1`) carries an `approval_steps` array in the same shape as every other
approvable resource: `step_order`, `role`, `actors`, `status`, `comment`, `is_current`,
`can_act`, `allowed_to_edit`, `can_edit`, `attempt`. An empty array means no chain was raised.
The landlord-portal remittance endpoints do **not** include it - a landlord does not see the
company's internal approvers.

### Condition facts

Fields a template step's `conditions` may be written against. Operators and the rule shape are
documented once in
[Approval Templates → Step conditions](../../access-management/approval-templates.md#step-conditions).

| Fact | Meaning |
|---|---|
| `remittable_amount` | What the landlord is owed - the usual threshold to escalate on |
| `total_income` | Collections in the period |
| `total_expenses` | Expenses deducted in the period |
| `is_advance` | `true` for an advance remittance, paid ahead of collection |
| `facility_id` | The property being remitted for |
| `landlord_id` | Who is being remitted |
| `currency_id` | The remittance currency |

### Status transitions

| Action | The remittance |
|---|---|
| Created, company has no active template | `unpaid` immediately, no chain |
| Created, all steps fall away on conditions | `unpaid` immediately, no chain |
| Created by a holder of a bypass role | `unpaid` immediately, no chain |
| Created, a chain applies | `pending`, chain raised, first step prompted |
| `approve`, not the last step | stays `pending`, next step prompted |
| `approve`, the last step | `unpaid`, `FacilityRemittanceApprovedEvent` fires |
| `review` | stays `pending`, the previous step is reopened |
| `reject` | `rejected`, and everything it held is released (below) |
| Payment voucher raised against it | `paid` |
| Payment voucher cancelled | back to `unpaid` |

`unpaid` is what "approved" means for a remittance: it is due for payment, and a payment
voucher is what settles it.

### What a rejection releases

A rejection does not only set the status. The remittance lets go of everything it had claimed,
so the next remittance for that period can pick it up:

- the management fee it raised, whether or not it was deducted, is **removed as if it had never
  been raised** (since 2026-11-04). The fee bill, its expense, any reversal written against it,
  its vendor statement lines and their pending tasks are deleted, and no reversal is written. A
  reversal only exists because the fee was remitted, and the remittance is what is being undone.

  The landlord's customer invoice is cancelled whole, as when any bill on it is cancelled (see
  [Customer Invoices → When a bill on it is cancelled](customer-invoices.md#when-a-bill-on-it-is-cancelled)):
  it is voided in QuickBooks, or credited by a credit note when it was signed, and its other bills
  are invoiced again. It is deleted too when it billed this fee alone and was never signed.

  A fee that has been paid, or is on a live payment voucher, cannot simply be removed. It is
  cancelled the ordinary way instead, and reversed where it has to be;
- every receipt it covered is unlinked from it;
- every expense it deducted is unlinked from it.

Cancelling a remittance by hand does exactly the same - both run the one release step, so the
two cannot drift apart.

An advance remittance that is cancelled, rejected or still pending is never deducted from the
regular remittance for its period, nor printed as a deduction on that remittance's advice. Only
an approved advance (`unpaid` or `paid`) is deducted. A cancelled advance was never paid, so
deducting it would underpay the landlord.

### Cancelling while a chain is open

`PATCH /remittances/{remittance}/cancel` is refused with **403** while the remittance is still
waiting on an approver. A remittance under approval is stopped by rejecting it, which records
who refused it and why; cancelling would go around the people holding it. Once the chain has
finished - or where there was never one - cancelling an `unpaid` remittance works as before.

The endpoint is authorized against `cancel-facility-remittance` (it previously checked
`update-facility-remittance`).

### Re-submission

Rejecting terminates the chain and moves the remittance to `rejected`, which is final. A
rejected remittance can be viewed and deleted, nothing else: it is not edited, re-submitted,
cancelled or paid, and every `permissions` flag but `view`/`delete` is `false`. Deleting it
removes it outright - the rejection already released what it held.

Raise a new one for the period instead, which opens its own chain. A rejected remittance does
not occupy its period, and the receipts and expenses it held are free again, so the new one
sees them.

## Public Remittance Page

Every remittance has a public link that anyone holding it can open without signing in, for
example from the message sent to the landlord with a payout. Remittance responses carry it as
`public_url`:

```json
{
  "id": 910,
  "public_url": "https://api.example.com/remittances/Yx3...40 random chars"
}
```

The link ends in a random 40-character token, not the remittance id, so remittance numbers
cannot be guessed. The token is issued when the remittance is created; remittances that existed
before this feature were given one by the migration.

These are web pages served by the backend, not JSON endpoints:

| Route | Returns |
|---|---|
| `GET /remittances/{token}` | HTML page. The left column shows the remittance number, status, period, month, issue date, whether it is an advance remittance and the currency; the landlord (KRA PIN, phone, email) and the property (address, LR number); a summary of total collections, less expenses, less advance remittances, less withheld and the total remitted; the collections (receipts) and the expenses deducted in the period; who prepared it; and its notes. The right column shows the amount remitted and a **Download** button |
| `GET /remittances/{token}/pdf` | The remittance advice as a PDF (`inline`, `REM0910.pdf`), printed with the template chosen in the `remittance_advice_template_id` setting (see [Settings](../settings.md)) |

The figures are the same ones the remittance advice PDF prints, so the page and the printout
never disagree.

Rules:

- An unknown token returns `404`. So does a `pending` remittance, which is still waiting on an
  approver, and a `rejected` one, which will never be paid out.
- `unpaid`, `paid` and `cancelled` remittances are shown, with their status badge.
- **Download** is hidden, and `/pdf` returns `404`, when the company has no active remittance
  template the remittance's property can use.
- The PDF template is the one named by the company's `remittance_advice_template_id` setting when
  it is active and usable by the property; otherwise the property's default remittance template;
  otherwise the newest active remittance template.
- Both routes are limited to 60 requests a minute per IP, and are marked `noindex`.
