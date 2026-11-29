# Credit Notes API

Domain: `Property Management > Lease Management`

Base route:

`/api/v1/app/{company}/property-management/lease-management/credit-notes`

## Endpoints

- `GET /credit-notes`
- `POST /credit-notes`
- `GET /credit-notes/{creditNote}`
- `PUT/PATCH /credit-notes/{creditNote}`
- `PATCH /credit-notes/{creditNote}/cancel`
- `PATCH /credit-notes/{creditNote}/backdate`: change the credit note's ledger date. See [Change Credit Note Date (Backdate)](#change-credit-note-date-backdate)
- `POST /credit-notes/{creditNote}/sign`
- `POST /credit-notes/{creditNote}/dispute`
- `DELETE /credit-notes/{creditNote}/dispute`
- `DELETE /credit-notes/{creditNote}`

## List Credit Notes

`GET /api/v1/app/{company}/property-management/lease-management/credit-notes`

Supported query params:

- Filters:
  - `filter[search]` — free text
  - **Exact** (`=`): `filter[lease_id]`, `filter[status]`, `filter[facility_id]` (through the lease)
  - **Fiscal**: `filter[etr_status]`, `filter[cu_validation_status]` — see below
  - **Partial** (`LIKE`): `filter[due_at]`, `filter[created_at]`
  - `filter[reversed]=true|false`: only full reversals, or only everything else
- Sort:
  - `sort=id,due_at,created_at,amount,tax,total,paid,balance`
- Include: not supported
> **Exact versus partial matters here.** `lease_id` and `status` are exact. They were declared as
> bare strings, which Spatie turns into a *partial* match — so `filter[lease_id]=6` returned leases
> 6, 16, 26, 60-69 and anything else whose id contains a 6, putting another tenant's billing on a
> lease's page. `filter[status]=applied` also matched `unapplied` and `partially applied`.
>
> Dates stay partial on purpose, so `filter[created_at]=2026-09` means "that month".

- Select fields: not supported
- Pagination: `per_page`, `page`

Example:

`GET /api/v1/app/12/property-management/lease-management/credit-notes?filter[lease_id]=101&sort=-due_at`

**`requested_at` and `created_at`.** `requested_at` is when the credit note was entered. `created_at` is
when it was processed, which is the day of its final approval when it needs one. Filter on entry
with `filter[requested_between]=Y-m-d,Y-m-d`. See [Document dates](../document-dates.md).

## CU number validation

Every invoice, credit note and bill carries a verdict on whether its CU number is one KRA actually
has. Two fields, the same shape as the bill's invoice-document check:

| Field | Type |
|---|---|
| `cu_validation_status` | `{ "value": "pending", "color": "warning" }` |
| `cu_validation_failure_reason` | string \| null — set only on `failed` |

| Status | Colour | Means |
|---|---|---|
| `pending` | `warning` | Not checked yet. **The default on every document.** |
| `passed` | `success` | KRA knows the number and agrees with our figures |
| `failed` | `danger` | KRA does not know it, or the figures disagree — `cu_validation_failure_reason` says which |
| `skipped` | `secondary` | No CU number on the document to check |

Filter the listings with `filter[cu_validation_status]=failed` to find the ones worth a look.

### When it runs

On its own, after the fact. A document is signed to the fiscal device and issued first; the check
is queued and the verdict lands afterwards. **Nothing is ever blocked by it** — KRA's checker is a
portal we do not control, and a reading from it is not authoritative enough to refuse a document
over. Treat `failed` as "someone should look", not "this is wrong".

That also means a document sits at `pending` until the queue gets to it, and stays `pending` — not
`failed` — for as long as KRA cannot be reached. Do not read `pending` as a problem.

**An hourly sweep picks up anything left behind.** A document on `pending` or `skipped` that
now carries a CU number is queued for the check again every hour, so a number added after the
fact, or a check lost to a queue outage or a long KRA outage, still gets a verdict without anyone
asking. Nothing is needed from the frontend; the status simply moves on its own.

### What `failed` can say

```json
{
  "cu_validation_status": { "value": "failed", "color": "danger" },
  "cu_validation_failure_reason": "Total on the document is 2234.93 but KRA has 2500.00."
}
```

Three kinds of reason, all rendered as plain sentences you can show directly:

- **KRA does not recognise the number** — *"Please enter valid Middleware Invoice Number"*, KRA's
  own wording.
- **The figures disagree** — total, amount or tax, named and quoted both ways. Differences of a
  single cent are forgiven, since KRA's figures are read back off a fiscal receipt.
- **Wrong kind of document** — *"KRA has this number registered as a credit note, not an
  invoice."* KRA records each number as a `Tax Invoice` or a `Credit Note`, so a credit note
  carrying an invoice's number is caught here and nowhere else.

## Create Credit Note

`POST /api/v1/app/{company}/property-management/lease-management/credit-notes`

Request body:

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `lease_id` | Yes | integer | - |
| `due_at` | Yes | date (`YYYY-MM-DD`) | - |
| `notes` | Yes | string | - |
| `items` | Yes | array | At least one item |
| `invoice_id` | Yes | integer | The invoice this credit note corrects. Required when staff raise one: `422` `errors.invoice_id: ["Pick the invoice this credit note corrects. To credit a paid invoice, reallocate its payments to another invoice first."]`. See [One invoice per credit note](#one-invoice-per-credit-note) |
| `cu_reference_number` | No | string | Optional. The CU number of the invoice being credited. Signing uses the linked invoice's CU number when it has one and falls back to this (e.g. on an opening balance invoice, which is never signed itself) |
| `is_credit` | No | boolean | Defaults to `true` |
| `paid` | No | number | Defaults to `0` |
| `cu_invoice_number` | No | string | Optional |
| `cu_serial_number` | No | string | Optional |
| `cu_credit_note_verify_url` | No | string | Optional |
| `supporting_upload_id` | Yes | integer | One upload id (`uploads.id`): the document the credit note is raised on. See [Supporting document](#supporting-document) |
| `supporting_context` | No | string | Why the credit note is being issued, for whoever reviews it. Up to 2,000 characters. Never printed, never shown to the tenant. See [Supporting context](#supporting-context) |

`items[]` fields:

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `lease_item_component_id` | Yes | integer | Must belong to supplied lease |
| `notes` | Yes | string | - |
| `quantity` | Yes | integer | Minimum `1` |
| `amount` | Yes | number | Minimum `0` |
| `tax_id` | Yes | integer | Must exist in `taxes.id` |

Notes:

- `lease_item_component_id` must be unique within the same request.
- Response exposes `cu_invoice_verify_url` in resource output.

Example request:

```json
{
  "lease_id": 101,
  "due_at": "2026-03-01",
  "notes": "Overcharge adjustment",
  "items": [
    {
      "lease_item_component_id": 455,
      "notes": "Base rent correction",
      "quantity": 1,
      "amount": 120,
      "tax_id": 1
    }
  ]
}
```

Example response:

```json
{
  "message": "Credit note created successfully.",
  "credit_note": {
    "id": 410,
    "public_url": "https://api.example.com/credit-notes/Yx3...40 random chars",
    "total": 139.2,
    "status": { "value": "pending", "color": "secondary" }
  }
}
```

### Validation (`422`) on `invoice_id`

| Condition | Message |
|---|---|
| Invoice does not exist | Invoice not found |
| Invoice has no balance left | Invoice is already paid for fully |
| Invoice is cancelled / rejected | Invoice is already cancelled / Invoice was rejected |
| Total is more than the invoice's available balance while documents awaiting approval hold part of it | Invoice #9001 has 400.00 available; 600.00 is held by documents awaiting approval (receipt #2500 RCPT-1004). |
| Items total more than the invoice balance, beyond a cent per line of rounding room (a note that mirrors an invoice stored at five decimals can land a fraction of a cent above it; within that room it settles the balance to zero) | Credit note total exceeds invoice balance |

The held-balance rule is described under
[Invoices → Amounts held](./invoices.md#amounts-held-by-documents-awaiting-approval). Use the
invoice's `available_balance` as the limit whenever its `held_amount` is above zero. A credit note
raised here and awaiting approval is itself a hold on the invoice until it is approved, rejected
or cancelled. The rule applies to credit notes raised through this endpoint. Credits the system
raises itself (invoice reversal, opening balances, exit notices) are not held up by it.

Receipts are not held to that limit (see
[Receipts → Overpaying an invoice](./receipts.md#overpaying-an-invoice)), so an invoice can be
paid in full while a credit note on it is still awaiting approval. Approval then applies the
whole credit note anyway: its lease billing and statement credit are for the full amount, and
the invoice goes below zero. The overpaid part carries forward to the lease's next invoice like
any overpayment. Approval is never refused because the invoice has since been paid.

## One invoice per credit note

Every credit note reverses exactly one invoice, and `invoice_id` is the only record of which one.

- **Raised against an invoice** (`invoice_id`, required when staff raise one): it is applied to
  that invoice when it is processed. Its total cannot exceed the invoice's balance.
  - **A fully paid invoice** cannot be credited as it stands (`permissions.issueCreditNote` is
    `false`): [reallocate its payments](./receipts.md#reallocate-receipt) to another invoice first,
    which reopens it, then credit it.
  - **A partially paid invoice:** credit up to its balance, or reallocate its payments first and
    credit the whole amount.
  - **A refund is a negative receipt** (cancel the receipt), never a credit note.
- **Raised open** (no `invoice_id`): only the system does this - a negative opening balance, an
  exit-notice settlement. Such a credit note comes to rest `unapplied`. When the next invoice is
  raised on the lease it is applied automatically and **that invoice becomes its `invoice_id`**. If
  the credit is larger than the invoice, the rest stays `partially applied` and is drawn down by
  later invoices, but `invoice_id` keeps pointing at the first one.
- **Signing needs the invoice.** An open credit note cannot be signed on the ETR: the device needs
  the CU number of the invoice it reverses. See [Sign Credit Note](#sign-credit-note-etr).

### Applications: which invoices a credit note paid

`invoice_id` names one invoice, but a credit note can be spent on several. Every time credit is
spent on an invoice, an **application** records it: the credit note, the invoice and the amount.
This happens in these cases:

- the credit note is approved against its own invoice;
- an open or partly applied credit note is drawn down by a newly processed invoice;
- a signed credit note is cancelled and its unspent part goes onto the re-issued invoice;
- the `leases:apply-open-credit-notes` or `receipts:apply-unallocated` command draws it down.

`GET /credit-notes/{creditNote}` carries them:

```json
{
  "id": 77,
  "total": "-8000.00000",
  "paid": "-8000.00000",
  "balance": "0.00000",
  "applications": [
    {
      "id": 501,
      "amount": "5000.00000",
      "applied_at": { "raw": "2026-10-01T00:00:00Z", "formatted": "01 Oct, 2026", "diff": "3 weeks ago" },
      "invoice": { "id": 9001, "total": "5000.00000", "balance": "0.00000", "status": { "value": "paid", "color": "success" } }
    },
    {
      "id": 502,
      "amount": "3000.00000",
      "applied_at": { "raw": "2026-11-01T00:00:00Z", "formatted": "01 Nov, 2026", "diff": "now" },
      "invoice": { "id": 9010, "total": "5000.00000", "balance": "2000.00000", "status": { "value": "partially paid", "color": "warning" } }
    }
  ]
}
```

- `amount` is positive and in the invoice (lease) currency. The amounts add up to the absolute
  `paid` of the credit note.
- Credit applied before applications were recorded (before 2026-10-21) has one application
  against `invoice_id` for the whole `paid` amount, with `applied_at: null`. It cannot be told
  apart further, so show it as "recorded before tracking began".
- Cancelling an unsigned credit note reverses each application on its own invoice and removes
  it. A signed credit note keeps its applications (it stands, see below).
- Cancelling or reversing an **invoice** gives back each application on that invoice: the amount
  returns to the credit note's `balance`, and the credit note goes back to `unapplied` or
  `partially applied` for the lease's next invoice to draw on. A cancelled credit note is left as
  it is. See [Cancel Invoice](./invoices.md#credit-that-paid-the-invoice).

### Signs

A credit note's `amount`, `tax`, `total`, `paid` and `balance` are all stored and returned
**negative** (or zero). `balance` is the credit still available to the tenant: an `unapplied`
credit note of 8,000 has `paid: 0, balance: -8000`; after 3,000 of it is drawn down it has
`paid: -3000, balance: -5000`. Show the absolute value where the screen reads "available credit".

### Full reversal or partial credit

A credit note is a **reversal** only when it covers the invoice's full total. A partial credit
still carries `invoice_id`, but it is not a reversal.

| | Full reversal | Partial credit |
|---|---|---|
| Invoice `reversal_credit_note_id` | this credit note's id | unchanged |
| Credit note `reversed_invoice_id` | the invoice id | `null` |
| `filter[reversed]=true` (on either list) | included | excluded |

A reversed invoice's balance drops to zero, so its status reads `paid` even though nothing was
paid. Use `reversal_credit_note_id` / `filter[reversed]` to tell the two apart (see the invoices
doc).

## Update Credit Note

`PUT/PATCH /api/v1/app/{company}/property-management/lease-management/credit-notes/{creditNote}`

**Only the header is saved**: `due_at`, `notes`, `cu_reference_number`, `cu_invoice_number`,
`cu_serial_number`, `cu_credit_note_verify_url` and `supporting_upload_id`. Send just those you
show (row 138):

- **A field left out keeps its value**; sending `null` clears it (where it may be cleared). So
  `{ "notes": "…" }` alone is a valid edit.
- **`lease_id`, `invoice_id` and `items` are not needed** - the lease, the invoice and the lines never
  change through this edit. Show the lines read-only and leave `items` out.
- The response carries the credit note under `data.invoice` (a long-standing name, kept so nothing
  breaks).

The credit note resource now returns `notes`, `lease_id` and `invoice_id`, so the form can show and
keep them.

**Only a `pending` credit note is edited** (row 138). Once approved (or cancelled, rejected) the edit is
refused with `403` `"Only a pending credit note can be edited."`, whatever the caller's permissions, and `permissions.update` is `false`.
Hide the Edit action unless it is `true`. A credit note returned for changes is still `pending`, so its creator
can answer it, and the edit sends it round its chain again. Who may edit a pending one: the update
permission, the creator, whoever it was returned to, and an approver whose current step lends editing
rights (limited to the step's fields when the step names them).

An approver whose step names fields (for example the CU reference number) saves them through
`PATCH credit-notes/{creditNote}/step-fields` - see
[approvals](../../access-management/approvals.md#saving-only-the-steps-fields-step-fields-row-138).

`supporting_upload_id` on update: leave the key out to keep the document attached, or send an id
to replace it. It cannot be removed. See [Supporting document](#supporting-document).

## Supporting document

The document a credit note is raised on (the tenant's letter, the agreed adjustment), attached the
way a receipt carries its proof of payment (`pop_upload_id` / `pop_upload`).

- **One file, required on create.** Upload it first through the file-management uploads endpoint and
  send its id as `supporting_upload_id`. Without it the create answers `422`:
  `errors.supporting_upload_id: ["Attach the supporting document for this credit note."]`.
- **Replaced, never removed.** On an edit of a pending credit note (one sent back for changes stays
  `pending`) send another id to replace it. Sending `null` answers `422`:
  `errors.supporting_upload_id: ["A credit note needs its supporting document. Replace it rather than removing it."]`.
  A credit note raised before the document was required has none; it still edits normally, and one
  can be attached while it is pending.
- **Fixed once approved.** An approved (`unapplied`, `partially applied`, `applied`) or closed
  (`cancelled`, `rejected`) credit note is not edited at all (row 138), so the document cannot change
  either: both the edit and the document endpoint answer `403`
  `"Only a pending credit note can be edited."`.
- **Credit notes the system raises itself** (invoice reversals, negative opening balances, exit-notice
  settlements) never carry one.
- **Tenants see it** on their own credit note (`GET /api/v1/tenant/billing/credit-notes/{creditNote}`
  and the list).

### Replacing just the document

`PUT/PATCH /api/v1/app/{company}/property-management/lease-management/credit-notes/{creditNote}/supporting-document`

Body: `{ "supporting_upload_id": 123 }`, `{ "supporting_context": "..." }`, or both - nothing else.
Whichever is left out is kept; at least one must be sent. Use this for a picker that swaps the document,
not the credit note's edit: the edit validates the whole credit note (lease, due date, notes,
items), and resending those "unchanged" is fragile - item costs come back negative and are refused,
and the due date's `raw` is a UTC timestamp that saves a day early.

- Same rules as above: required (replace, not remove), and only while the credit note is `pending`
  (`403` once approved).
- **Only a file the caller uploaded** can be attached - here and on create:
  `errors.supporting_upload_id: ["Attach a document you uploaded yourself."]`.
- **A credit note sent back for changes is resubmitted** when this saves: the reviewer is asked
  again and the initiator's "Changes requested" task clears. Attaching the document the reviewer
  asked for is the answer to them; there is no separate resubmit step.
- Response: `{ "message": "...", "credit_note": { ... supporting_upload_id, supporting_upload ... } }`.

Returned on list, show, and the create/update responses:

| Field | Type | Notes |
|---|---|---|
| `supporting_upload_id` | integer\|null | - |
| `supporting_upload` | object\|null | The upload: `{ id, title, description, source_url, thumbnail_url, file_name, type, extension, size, created }`. Open `source_url` to view the file |
| `supporting_context` | string\|null | Staff only: see below |

### Supporting context

Next to the document, a credit note can carry a few lines of **context** (row 171): why it is being
issued, for the person reviewing it. Show it beside the supporting document on the credit note and in
the approval screen. It is **optional**, up to 2,000 characters.

- **Not `notes`.** `notes` prints on the credit note and the tenant sees it; `supporting_context` is
  **staff only**: not printed, not on the public credit note page, not in the email, not in the tenant
  portal.
- **Create:** send `supporting_context` with `POST /credit-notes`.
- **Edit while pending:** in `PUT /credit-notes/{creditNote}` or the document endpoint above. Left
  out keeps it, text changes it, `null` clears it. Saving through the document endpoint resubmits a
  credit note sent back for changes.
- **Once approved it is fixed,** like the document (`403`).

## Cancel Credit Note

`PATCH /api/v1/app/{company}/property-management/lease-management/credit-notes/{creditNote}/cancel`

No request body required.

What happens depends on whether the credit note has been signed on the ETR (`etr_signed_at` /
`cu_invoice_number` is set).

**Not signed.** The credit note is withdrawn:

- its lease billing entries are removed
- each [application](#applications-which-invoices-a-credit-note-paid) goes back onto the balance of
  the invoice it paid, and is removed. If this credit note was the invoice's reversal,
  `reversal_credit_note_id` is cleared and the invoice is open again
- the tenant statement gets a `Cancelled Credit Note # {id} - {notes}` debit line

A queued signing job for the credit note does nothing once it has been cancelled.

**Signed.** KRA already holds the credit note, so it cannot be withdrawn. The credit is **re-billed
with a new invoice** instead:

- a new invoice is raised for **the same amount as the credit note**. It copies the credit note's
  lines (component, quantity, cost, tax), is posted straight away without approval, and is queued
  for ETR signing
- the new invoice's `reissued_from_credit_note_id` is set to this credit note's id. Its notes, and
  its tenant statement line, read
  `INV#{id} - Re-issued for cancelled ETR signed CN#{creditNoteId} - {credit note notes}`
- the credit note's own billing entries and statement credit stay, and so does the original
  invoice's `reversal_credit_note_id`. On the statement, the tenant sees the credit and then the
  new invoice's debit
- the credit note still counts as a negative line in Output VAT, because KRA has it
- the response's credit note carries `reissued_invoice_id`

Possible status values returned by API resource:

- `pending` (`secondary`)
- `unapplied` (`info`)
- `partially applied` (`warning`)
- `applied` (`success`)
- `cancelled` (`danger`)
- `rejected` (`danger`) — the approval chain was rejected. The credit note was never applied, so
  it touches no invoice, statement or VAT report. It can only be viewed or deleted (delete removes
  it outright, with no reversal); every other `permissions` flag is `false` and the endpoints
  refuse it

`cancelled` is only ever set by this endpoint now; a rejection never produces it.

## Change Credit Note Date (Backdate)

`PATCH /api/v1/app/{company}/property-management/lease-management/credit-notes/{creditNote}/backdate`

This moves an issued credit note to a different date in the tenant's ledger, as
[Change Invoice Date](invoices.md#change-invoice-date-backdate) does for invoices. Show a **Change
Date** item in the credit notes list row actions and in the view page header actions, but only when
`creditNote.permissions.backdate === true`. That flag is already `false` for credit notes that are
pending, cancelled, rejected, or **signed on the ETR**.

Request body:

| Field | Required | Type | Notes |
|---|---|---|---|
| `new_credit_note_date` | Yes | string (`YYYY-MM-DD`) | Today or earlier. Cap the date picker at today. |

```json
{ "new_credit_note_date": "2026-08-15" }
```

Behaviour:

- The credit note's tenant statement lines (`transaction_at`, `created_at`) and its lease billings
  (`transaction_date`, `created_at`) move to the new date. Statement lines keep their time of day.
- The credit note's own `created_at` and `transaction_at` move too, so the list's date column, the
  view page and the PDF all show the new date. `due_at` never changes.

Success (`200`) returns `{ data: { message, credit_note } }`. Upsert the credit note with it.

Errors:

- `422` `errors.new_credit_note_date`: the date is missing, invalid, or in the future. Show the
  message under the date picker.
- `403`: the user lacks `backdate-facility-credit-note`, or the credit note is no longer eligible.
  For a credit note signed on the ETR, `message` reads "A credit note signed on the ETR cannot be
  backdated."

Backend reference: `docs/backend/api/v1/app/credit-note-backdate.md`.

## Sign Credit Note (ETR)

`POST /api/v1/app/{company}/property-management/lease-management/credit-notes/{creditNote}/sign`

Signs the credit note on the property's ETR (KRA fiscal) device and stores the CU details on the credit note. No request body.

The device comes from the property's `esd_type` / `esd_config` (see Facilities). A property with no device set uses the system default (Incotex). The seller PIN sent to the device is always the **landlord's KRA PIN**, and the buyer PIN is the tenant's.

When to show the action: `permissions.sign` on the credit note resource is `true`. It is `false` when:

- the user lacks the `sign-facility-credit-note` permission
- the credit note is `pending` (awaiting approval), `cancelled` or `rejected`
- the credit note is already signed (`cu_invoice_number` is set)
- there is no CU number to reference: its invoice is not signed (or it has none yet) **and** `cu_reference_number` is blank. The linked invoice's CU number is used when it has one; otherwise `cu_reference_number` is sent. That covers credit notes on an opening balance invoice, which rolls up invoices signed separately and is never signed itself

Signing runs as a queued job. On a synchronous queue (the default locally) the request returns after the device answers; on a real queue it returns straight away and the CU fields fill in once the job runs. Refetch the credit note (or poll `GET /credit-notes/{creditNote}`) until `etr_signed_at` or `etr_error` is set.

Success response (`200`):

```json
{
  "message": "Credit note signed successfully",
  "credit_note": {
    "id": 9001,
    "cu_invoice_number": "0010000042",
    "cu_serial_number": "KRAMW017202209000001",
    "cu_credit_note_verify_url": "https://itax.kra.go.ke/KRA-Portal/invoiceChk.htm?actionCode=loadPage&invoiceNo=0010000042",
    "etr_signed_at": {
      "raw": "2026-09-22T10:15:00.000000Z",
      "formatted": "22 Sep, 2026 10:15",
      "diff": "1 second ago"
    },
    "etr_error": null,
    "permissions": { "sign": false }
  }
}
```

When the job is queued rather than run inline, `message` is `"Credit note queued for ETR signing"` and the CU fields are still `null`.

Errors:

| Status | When | Body |
|---|---|---|
| `403` | `permissions.sign` is `false` | standard forbidden response |
| `422` | The device refused the credit note, could not be reached, or the credit note cannot be signed as it stands | `{ "message": "...", "errors": { "etr": ["<reason>"] } }` |

Typical `errors.etr` reasons:

- `The landlord of this property has no KRA PIN.`: add the PIN on the landlord, then sign again.
- `No URL is configured for the incotex ETR device.`: set the property's `esd_config.url` (or ask for the default device to be configured).
- `The incotex ETR device rejected the document (HTTP 4xx): ...`: the device's own message follows.
- `The Incotex ETR device could not be reached. Please contact your administrator.`: the device did not answer (it is off, offline or blocked). Retryable; the queued job tries again on its own. The device's address and the connection error are only in the server log, never in the message.
- `The credit note has no signed invoice to reference.`: sign the original invoice first, or set `cu_reference_number` to the CU number of the invoice being credited.

The last failure is also saved on the credit note as `etr_error`, so show it next to the Sign button. Signing again clears it.

ETR fields on the credit note resource:

| Field | Type | Notes |
|---|---|---|
| `cu_invoice_number` | string\|null | CU invoice number from the device |
| `cu_serial_number` | string\|null | CU serial number |
| `cu_credit_note_verify_url` | string\|null | KRA verification URL (render as a QR code) |
| `etr_signed_at` | object\|null | `{ raw, formatted, diff }` when the system signed it |
| `etr_error` | string\|null | Reason the last signing attempt failed |

Reversal fields on the credit note resource:

| Field | Type | Notes |
|---|---|---|
| `reversed_invoice_id` | integer\|null | The invoice id when this credit note fully reverses it, otherwise `null`. See [Full reversal or partial credit](#full-reversal-or-partial-credit) |
| `reissued_invoice_id` | integer\|null | The invoice raised when this signed credit note was cancelled |

Public link field on the credit note resource:

| Field | Type | Notes |
|---|---|---|
| `public_url` | string | The page a tenant opens without signing in. See [Public Credit Note Page](#public-credit-note-page) |

## Delete Credit Note

`DELETE /api/v1/app/{company}/property-management/lease-management/credit-notes/{creditNote}`

A live credit note is cancelled first (see [Cancel Credit Note](#cancel-credit-note)). It is then removed **along
with its tenant statement entries**: its credit line and the `Cancelled Credit Note #` debit line both go,
as they do for a deleted invoice. A deleted credit note leaves nothing on the statement. To keep the
record of a withdrawn credit, cancel it and do not delete it.

A credit note signed on the ETR cannot be deleted, because KRA has it. Cancel it instead, which
re-bills the credit with a new invoice. Deleting a signed one returns `422` with
`errors.status: ["A credit note signed on the ETR cannot be deleted. Cancel it instead."]`.

## Dispute Credit Note

`POST /api/v1/app/{company}/property-management/lease-management/credit-notes/{creditNote}/dispute`

**`permissions.dispute` says whether this credit note can be disputed at all**, and it follows the
credit note's status. Read it per record.

| Status | `permissions.dispute` |
| --- | --- |
| `unapplied`, `partially applied`, `applied` | `true` |
| `pending`, `cancelled`, `rejected` | `false` |

The endpoint enforces the same rule, so a `false` flag and a `422` keyed `credit_note` are the same
decision reached twice. The flag previously said `true` on cancelled and rejected credit notes while
the endpoint refused them.

Request body:

| Field | Required | Type | Notes |
|---|---|---|---|
| `details` | Yes | string | Dispute description |
| `ticket_upload_id` | No | integer | Optional attachment upload id (`uploads.id`) |

**Disputing again.** Only an open dispute holds the next one back: `disputed_at` is set, or the
linked ticket (`dispute_ticket_id`) is not `closed`. Until then the endpoint answers `422` keyed
`credit_note`, "This credit note has already been disputed. See ticket#{id}", naming that ticket,
with `open_ticket: { "id": … }` beside `errors` for a link to it. Once the ticket is closed, the
credit note can be disputed again: a new ticket is raised and `dispute_ticket_id` points at it. The
closed ticket stays in the tickets list with its resolution, as the history of the first dispute.
`permissions.dispute` does not look at an open dispute, so keep the button and show the `422`
message.

The list and the credit note itself carry `dispute_ticket` (`id`, `title`, `status`) whenever one is
linked, open or closed. The credit note is disputed while `disputed_at.raw` is set or
`dispute_ticket.status.value` is not `closed`; otherwise a linked ticket is the settled history of
the last dispute. `disputed_at` is always sent, as `raw: null` when nothing is open.

## Withdraw Credit Note Dispute

`DELETE /api/v1/app/{company}/property-management/lease-management/credit-notes/{creditNote}/dispute`

## Public Credit Note Page

Every credit note has a public link that anyone holding it can open without signing in, for
example from an SMS or email to the tenant. Credit note responses carry it as `public_url`:

```json
{
  "id": 410,
  "public_url": "https://api.example.com/credit-notes/Yx3...40 random chars"
}
```

The link ends in a random 40-character token, not the credit note id, so credit note numbers
cannot be guessed. The token is issued when the credit note is created; credit notes that existed
before this feature were given one by the migration.

These are web pages served by the backend, not JSON endpoints:

| Route | Returns |
|---|---|
| `GET /credit-notes/{token}` | HTML page. The left column shows the credit note number, date, currency, lease, the invoice it was raised against and its status; the tenant, landlord and property; the ETR (CU invoice number, CU serial number, KRA verify link and QR); the credit lines; the invoice the credit was allocated to (its number, date, total, the amount allocated and the invoice balance); the notes; and a footer with Amount, Tax, Total, Applied and Unapplied. The right column shows the credit total and a **Download** button |
| `GET /credit-notes/{token}/pdf` | The credit note as a PDF (`inline`, `CN0410.pdf`), printed with the company's default credit note template the credit note's property can use, else its newest active one |

Rules:

- An unknown token returns `404`. So does a `pending` credit note, since it has not been approved
  yet, and a `rejected` one, which never will be.
- A `cancelled` credit note is still shown, with its `Cancelled` badge.
- **Download** is hidden, and `/pdf` returns `404`, when the company has no active credit note
  template the credit note's property can use.
- Both routes are limited to 60 requests a minute per IP, and are marked `noindex`.

## Frontend Error Handling

Apply shared rules in `docs/frontend/app/README.md`.

### Fiscal status: signed and validated

Two different questions, each with its own filter.

`filter[etr_status]` — has our control unit stamped the document?

| Value | Colour | Meaning |
| --- | --- | --- |
| `signed` | `success` | It carries a CU invoice number. |
| `failed` | `danger` | It has no CU number, and the last signing attempt failed (`etr_error` is set). |
| `not signed` | `secondary` | It has no CU number and no recorded failure. |

Returned on each record as `etr_status`, the usual `{ value, color }` pair. Note the space in
`not signed`; URL-encode it in the filter. Every document has exactly one of the three, so the
three counts add up to the unfiltered total, and an unrecognised value returns an empty list rather
than an error.

A CU number outranks an error: a document signed after an earlier failed attempt is `signed`.
Signing again clears `etr_error`, so a retried document leaves `failed` as soon as the attempt
starts.

A document counts as signed once it carries a CU invoice number, whether our own signer wrote it or
it came across from another system. `etr_signed_at` sits beside it but is not the test: it records
that we ran the step, while the number is the evidence KRA holds the document. Read `etr_status`
rather than deriving the state from the timestamp.

`filter[cu_validation_status]` — has KRA accepted that number? `pending | passed | failed |
skipped`, with `cu_validation_failure_reason` carrying the text when it is `failed`.

**These are sequential, not interchangeable.** Signing is where a CU number comes from; validating
it is queued immediately afterwards. So a freshly issued document is normally `signed` with
`cu_validation_status` still `pending`, and stays that way until KRA answers. A single combined
"fiscal status" badge will misreport every new document for that whole window.
