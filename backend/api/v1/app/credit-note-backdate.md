# Credit Note Backdate (Change Date)

This moves an issued credit note to a different date. Its own `created_at` and `transaction_at`
move, along with the date of its statement line and of its lease billings. The amount, the items
and `due_at` stay as they were. It works the same way as the
[invoice backdate](invoice-backdate.md), except that a credit note signed on the ETR cannot move.

Base prefix: `/api/v1/app/{company}`

| Method | URI | Name |
|---|---|---|
| `PATCH` | `.../property-management/lease-management/credit-notes/{creditNote}/backdate` | `app.property-management.lease-management.credit-notes.backdate` |

Permission: `backdate-facility-credit-note` (`FacilityCreditNotePolicy::backdate`). Each record
also exposes the ability as `permissions.backdate` on `FacilityCreditNoteResource`.

## Request

```json
{
  "new_credit_note_date": "2026-08-15"
}
```

| Field | Required | Type | Rules |
|---|---|---|---|
| `new_credit_note_date` | Yes | date (`Y-m-d`) | Must be a valid date on or before today. |

The credit note and its statement line keep their original time of day.

## Rules

| Rule | Where | Result |
|---|---|---|
| Credit note is `pending`, `cancelled` or `rejected` | Policy | `403` |
| Credit note is signed on the ETR (`cu_invoice_number` set) | Policy | `403` with the message "A credit note signed on the ETR cannot be backdated." KRA holds the signed document with its date |

An ETR attempt that failed (`etr_error` set) leaves the credit note unsigned, so it can still move.
Credit notes are not part of landlord remittances, so no remittance blocks the move.

## What moves

| Artifact | Field | Effect |
|---|---|---|
| `TenantStatement` (the credit note's lines) | `transaction_at`, `created_at` | Set to the new date, keeping the line's time of day. |
| `LeaseBilling` (rows with this `credit_note_id`) | `transaction_date` | Set to the new date at midnight. Reports select billings with `whereBetween` on day boundaries, so a time of day would drop the last day of a period. |
| `LeaseBilling` | `created_at` | Set to the new date, keeping the statement's time of day. |
| `FacilityCreditNote` | `created_at`, `transaction_at` | Set to the new date, keeping the time of day. `updated_at` is left alone. The credit note list, the view page and the PDF show the new date. |
| `FacilityCreditNote` | `due_at` | **Not** changed. |

Applications of the credit note to invoices are not touched.

## Response

`200`

```json
{
  "data": {
    "message": "Credit note date changed successfully",
    "credit_note": { "id": 42, "...": "..." }
  }
}
```

## Implementation

| Concern | Class |
|---|---|
| Controller | `App\Http\Controllers\Api\V1\App\PropertyManagement\LeaseManagement\Billing\BackdateCreditNoteController` |
| Request data | `App\Data\BackdateCreditNoteData` |
| Action | `App\Actions\PropertyManagement\LeaseManagement\CreditNote\BackdateCreditNoteAction` |
| Policy | `App\Policies\FacilityCreditNotePolicy::backdate` |
