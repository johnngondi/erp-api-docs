# Letters API (Frontend)

Formal letters (Reminder, Demand, Distress Notice) written from approved templates and sent to a tenant.
Each letter carries a reference number, a QR code that opens a public verification page, an approval chain
and an emailed PDF.

Base prefix: `/api/v1/app/{company}/property-management`

Templates (the reusable text) are documented in `settings/letter-templates.md`.

## Concepts

- **One lease, its tenant.** A letter has exactly one `lease_id`. The recipient (`recipient_user_id`) is that
  lease's tenant and the property (`facility_id`) is that lease's property; both are stored on the letter. The
  form picks a property first, then one of its leases (`GET leases?filter[facility_id]=`).
- **The sender is the initiator.** `sender_id` is the user who created the letter. The `{{sender_*}}` tags
  and the signature are theirs. Approvers never sign a letter.
- **Letter types live in code.** `reminder`, `demand`, `distress_notice`. Each has a label, a target group
  (`tenant` for all three today) and the tag groups it offers. Read them from `GET letters/types`.
- **Statuses:** `draft` -> `pending_approval` -> `issued` -> `withdrawn`, or `rejected`. Rejection is final
  (view only; write a new letter).
- **Only a draft is deleted.** An issued letter is never deleted: it is **withdrawn**
  (`POST letters/{id}/withdraw`). A withdrawn letter keeps its reference (the serial is never reused), its
  frozen values and its PDF (which then prints a WITHDRAWN watermark), and its public page reads
  "Withdrawn". It cannot be sent.
- **The reference is assigned on issue**, never on a draft. `reference` is `null` until then; show "Assigned on
  issue". Issue happens when the approval chain completes, or immediately on Submit when no approval step
  applies (a bypass role, or a type with no lawyer step).
- **Tag values are frozen on issue.** At issue the resolved tags are stored (`tag_values`) so balances never
  drift. The PDF of an issued letter always prints that snapshot.
- **Rows carry `permissions`** (`update`, `delete`, `withdraw`, `submit`, `send`, `export`, `view`). Gate buttons on
  these, never on status alone.

## Permissions

| Slug | Grants |
|---|---|
| `view-letter-template` | list/show templates, `letters/types`, preview a template |
| `create-letter-template` | create templates |
| `update-letter-template` | edit templates, set Active, submit a template |
| `delete-letter-template` | delete templates |
| `view-letter` | list/show letters, preview |
| `create-letter` | create letters |
| `update-letter` | edit a draft letter, submit it |
| `delete-letter` | delete a draft letter |
| `withdraw-letter` | `POST letters/{id}/withdraw` (issued letters) |
| `send-letter` | `POST letters/{id}/send` |
| `export-letter` | `GET letters/{id}/pdf`, `POST letters/preview/pdf` |

Seeded with tag "Property Management". Letters are property-allocation bound like LOOs: a user only sees
letters of properties they are allocated to.

## Endpoints

| Method | Path | Permission |
|---|---|---|
| `GET` | `letters/types` | `view-letter` or `view-letter-template` |
| `POST` | `letters/preview` | `view-letter` or `view-letter-template` |
| `POST` | `letters/preview/pdf` | `export-letter` or `view-letter-template` |
| `GET` | `letters` | `view-letter` |
| `POST` | `letters` | `create-letter` |
| `GET` | `letters/{letter}` | `view-letter` |
| `PATCH`/`PUT` | `letters/{letter}` | `update-letter` (draft only) |
| `DELETE` | `letters/{letter}` | `delete-letter` (draft only) |
| `POST` | `letters/{letter}/withdraw` | `withdraw-letter` (issued only) |
| `POST` | `letters/{letter}/submit` | `update-letter` (draft only) |
| `GET` | `letters/{letter}/pdf` | `export-letter` |
| `POST` | `letters/{letter}/send` | `send-letter` (issued only) |

Responses use the usual envelope: a single record is `{ "data": { "message"?, "letter": {...} } }`, a list is
`{ "data": [...], "links": {...}, "meta": {...} }`.

### GET `letters/types`

Letter types with their tag definitions, grouped. Fixed catalogue, not paginated; cache it per session.

```json
{ "data": [
  {
    "value": "demand",
    "label": "Demand",
    "target_group": "tenant",
    "tag_groups": ["company", "letter", "sender", "tenant", "lease", "balance", "demand"],
    "tags": [
      {
        "category": "company", "category_label": "Company", "icon": "building",
        "key": "company_name", "token": "{{company_name}}", "label": "Company name",
        "default_format": "raw"
      },
      {
        "category": "letter", "category_label": "Letter", "icon": "file-text",
        "key": "letter_date", "token": "{{letter_date}}", "label": "Letter date",
        "default_format": "date", "formats": ["date", "raw"]
      },
      {
        "category": "sender", "category_label": "Sender", "icon": "pen-line",
        "key": "sender_signature", "token": "{{sender_signature}}", "label": "Sender signature",
        "default_format": "html"
      },
      {
        "category": "balance", "category_label": "Balance", "icon": "scale",
        "key": "unpaid_invoices_table", "token": "{{unpaid_invoices_table}}", "label": "Unpaid invoices table",
        "default_format": "html"
      },
      {
        "category": "demand", "category_label": "Demand", "icon": "gavel",
        "key": "payment_deadline_days", "token": "{{payment_deadline_days}}", "label": "Days to pay",
        "default_format": "raw", "input": true, "input_type": "number", "required": true
      }
    ]
  },
  { "value": "reminder", "label": "Reminder", "target_group": "tenant", "tag_groups": ["..."], "tags": ["..."] },
  { "value": "distress_notice", "label": "Distress Notice", "target_group": "tenant", "tag_groups": ["..."], "tags": ["..."] }
] }
```

Tag shape is the LOO tag shape (`category`, `category_label`, `icon`, `label`, `key`, `token`,
`default_format`, optional `formats`). Typed-in tags add `input: true`, `input_type` (`number` | `text`) and
`required` (bool). The letter form renders one field per `input` tag of the chosen type and sends the values
in `input_values`.

`default_format` values: `raw` (escaped text), `date` (`d F Y`), `currency` (`1,234.00`), `html` (trusted
markup the server built; insert as HTML, as with LOO tags).

#### Tag catalogue

| Group | Tags | Offered by |
|---|---|---|
| `company` | `company_name`, `company_address`, `company_phone`, `company_email`, `company_kra_pin` | all |
| `letter` | `reference_number`, `letter_date`, `letter_type` | all |
| `sender` | `sender_name`, `sender_title` (role), `sender_email`, `sender_phone`, `sender_signature` (html) | all |
| `tenant` | `tenant_name`, `tenant_code`, `tenant_email`, `tenant_phone`, `tenant_postal_address`, `tenant_id_number`, `tenant_kra_pin` | all |
| `lease` | `lease_number`, `property_name`, `property_address`, `unit_names`, `lease_start_date`, `lease_end_date`, `monthly_rent`, `billing_frequency`, `landlord_name` | all |
| `balance` | `balance_as_of`, `total_balance`, `overdue_balance`, `oldest_unpaid_date`, `days_overdue`, `aging_0_30`, `aging_31_60`, `aging_61_90`, `aging_90_plus`, `last_payment_date`, `last_payment_amount`, `unpaid_invoices_table` (html) | reminder, demand, distress_notice |
| `demand` | `payment_deadline_days` (input, number, required), `payment_deadline_date` (letter date + days), `payment_bank_details` | demand |
| `distress` | `distress_amount` (input, number, optional; blank = overdue balance), `auctioneer_name` (input, text), `auctioneer_firm` (input, text), `auctioneer_licence_no` (input, text), `notice_period_days` (input, number, required), `distress_date` (letter date + notice days) | distress_notice |

Money tags (`total_balance`, `overdue_balance`, `aging_*`, `last_payment_amount`, `monthly_rent`,
`distress_amount`) are formatted with the lease currency code, e.g. `KES 197,200.00`.
`sender_signature` is the sender's own saved signature as an `<img>`; when the sender has none it resolves to
an empty string and is listed in `unresolved_tags`.

### POST `letters/preview`

Fills the tags for a template or free content, for the editor's Preview and the letter form's live preview.
Nothing is saved.

```json
{
  "letter_template_id": 7,
  "content": null,
  "letter_type": null,
  "recipient_user_id": 41,
  "lease_id": 88,
  "input_values": { "payment_deadline_days": 14 }
}
```

- `letter_template_id` may be any template of the company (a draft template can be previewed; only an approved, active one can be used to create a letter). It and `content` are alternatives. If `content` is sent it wins (the letter form's edited
  copy). If only the template is sent, its content is used. When neither a template nor `letter_type` is
  given, 422.
- `letter_type` is required when no template is sent (it decides which tags exist).
- `recipient_user_id` / `lease_id` / `input_values` are all optional. Without a tenant and lease, the tags
  that need them are left as literal tokens (`{{tenant_name}}`) in `html` and listed in `unresolved_tags`, so
  a template can be previewed on the letterhead with no recipient.
- Preview never reserves a reference: `reference_number` resolves to `Assigned on issue`.

```json
{ "data": {
  "html": "<p>Ref: Assigned on issue</p><p>Dear Wanjiru Kamau,</p><p>... arrears of KES 197,200.00 ...</p>",
  "tags_content": [
    { "tag_key": "tenant_name", "resolved_value": "Wanjiru Kamau", "default_format": "raw" },
    { "tag_key": "total_balance", "resolved_value": "KES 197,200.00", "default_format": "currency" },
    { "tag_key": "unpaid_invoices_table", "resolved_value": "<table>...</table>", "default_format": "html" }
  ],
  "unresolved_tags": {
    "sender_signature": "The sender has no saved signature.",
    "payment_deadline_days": "Enter the number of days to pay."
  }
} }
```

`html` is the merged body fragment (tag values are escaped; html tags go through the sanitiser). Show it on the page canvas; for the letterhead look use
`letters/preview/pdf`.

### POST `letters/preview/pdf`

Same body as `letters/preview`. Returns `application/pdf` (binary; use `responseType: 'blob'`): the company
letterhead, the filled body and a DRAFT watermark, no QR code. Permission `export-letter` or
`view-letter-template`.

### GET `letters`

Filters: `filter[search]` (reference or tenant name/email), `filter[letter_type]`, `filter[status]`,
`filter[recipient_user_id]`, `filter[issued_between]` (`Y-m-d,Y-m-d` on `issued_at`, the end day inclusive;
see `list-filters.md`), `filter[facility_id]`, `filter[lease_id]`. Sorts: `id`, `reference`, `status`, `letter_type`, `issued_at`, `created_at` (default
`-id`). Pagination: `per_page`, `page`. Rows omit `approval_steps` unless `?with_approval_steps=1`, and omit
`content`.

### POST `letters`

```json
{
  "letter_template_id": 7,
  "facility_id": 12,
  "lease_id": 88,
  "content": null,
  "input_values": { "payment_deadline_days": 14 }
}
```

| Field | Required | Notes |
|---|---|---|
| `letter_template_id` | yes | Must be `approved` **and** `is_active`. `letter_type` is taken from it |
| `facility_id` | no | The property picked on the form. When sent, the lease must be one of its leases (`422 errors.lease_id`) |
| `lease_id` | yes | A lease with a tenant. Its tenant becomes `recipient_user_id` and its property `facility_id` |
| `recipient_user_id` | no | Optional. When sent, it must be the lease's tenant (`422 errors.lease_id`) |
| `content` | no | The editable copy of the body. Omitted/null = a copy of the template's content |
| `input_values` | no | Values for the type's `input` tags, keyed by tag key. `required` ones are enforced on **Submit**, not on save, so a draft can be saved half-filled |

Creates a `draft`. Response: `{ "data": { "message": "Letter created successfully.", "letter": {...} } }`.
Validation errors are keyed by field (`letter_template_id`, `lease_id`, ...).

### GET `letters/{letter}`

```json
{ "data": { "letter": {
  "id": 15,
  "reference": "TRM/WG/JN/1226/001",
  "status": { "value": "issued", "label": "Issued", "color": "success" },
  "letter_type": { "value": "demand", "label": "Demand", "target_group": "tenant" },
  "letter_template_id": 7,
  "template_name": "Standard Demand Letter",
  "recipient_user_id": 41,
  "tenant": { "id": 41, "name": "Wanjiru Kamau", "email": "wanjiru@example.com" },
  "lease_id": 88,
  "lease": { "id": 88, "label": "#88 - Shop B2-01", "unit_names": "Shop B2-01", "property_name": "Willow Gardens" },
  "facility_id": 12,
  "facility_name": "Willow Gardens",
  "sender_id": 5,
  "sender_name": "James Njoroge",
  "created_by": { "id": 5, "name": "James Njoroge" },
  "content": "<p>Ref: {{reference_number}}</p>...",
  "input_values": { "payment_deadline_days": 14 },
  "issued_at": { "raw": "2026-12-03T15:42:10+03:00", "formatted": "03 Dec, 2026", "diff": "4 days ago" },
  "withdrawn_at": null,
  "withdrawn_by": null,
  "withdrawal_reason": null,
  "created_at": { "raw": "...", "formatted": "03 Dec, 2026", "diff": "..." },
  "updated_at": { "raw": "...", "formatted": "03 Dec, 2026", "diff": "..." },
  "public_url": "https://app.example.com/letters/Wq8...40chars...",
  "dispatches": [
    {
      "id": 2, "sent_at": { "raw": "...", "formatted": "04 Dec, 2026", "diff": "..." },
      "to_email": "accounts@example.com", "subject": "Demand for rent arrears",
      "message": "Please find our letter attached.",
      "sent_by": { "id": 5, "name": "James Njoroge" }
    }
  ],
  "approval_steps": [ { "...": "same shape as LOO approval_steps (ApprovalTimeline)" } ],
  "permissions": { "view": true, "update": false, "delete": false, "withdraw": true, "submit": false, "send": true, "export": true }
} } }
```

Notes:

- `reference`, `issued_at` and `public_url` are `null`/absent until the letter is issued.
- `status.color` is one of `secondary` (draft), `warning` (pending_approval), `success` (issued),
  `danger` (rejected, withdrawn).
- `withdrawn_at`, `withdrawn_by` (`{ id, name }`, show only) and `withdrawal_reason` are set once the letter is
  withdrawn; `public_url` stays.
- `approval_steps` is on show responses (and lists with `?with_approval_steps=1`). The timeline's
  "Submitted" and "Issued" rows come from `created_by`/`status` and `issued_at`/`reference`; the review rows
  come from `approval_steps`.
- `dispatches` is newest first, on show and after a send. Lists omit it.
- `content` keeps the `{{tokens}}` literal. For an **issued** letter, view it with `GET letters/{id}/pdf`
  (which prints the frozen snapshot), not by re-previewing.

### PATCH `letters/{letter}`

Draft only (else `403`; check `permissions.update`). Accepts any of `letter_template_id`, `facility_id`, `lease_id`, `recipient_user_id`, `content`,
`input_values`. Same rules as create. Returns `{ message, letter }`.

### DELETE `letters/{letter}`

Drafts only (else `403`; check `permissions.delete`). Returns `{ message }`.

### POST `letters/{letter}/withdraw`

Issued letters only (else `403`; check `permissions.withdraw`).

```json
{ "reason": "Sent to the wrong tenant." }
```

`reason` is optional (max 1000). Sets `status` to `withdrawn` with `withdrawn_at`, `withdrawn_by` and
`withdrawal_reason`. Returns `{ message, letter }`.

### POST `letters/{letter}/submit`

No body. Validates, then starts the approval chain. Possible results (all `200`, with `{ message, letter }`):

- `status.value = "pending_approval"`: a chain is open. Reminder letters usually have no lawyer step; Demand and
  Distress Notice route to the Lawyer step through the `letter_type` condition.
- `status.value = "issued"`: no approval step applied (or the submitter may bypass), so the reference was
  assigned at once. `reference` and `issued_at` are set.

Refusals are `422`:

1. **Missing reference initials.** The company or the property has no `reference_initials`. Both are checked,
   company first:

```json
{
  "message": "The property \"Willow Gardens\" has no reference initials. Set them before submitting a letter.",
  "code": "missing_reference_initials",
  "errors": { "reference_initials": ["The property \"Willow Gardens\" has no reference initials. Set them before submitting a letter."] },
  "missing": { "type": "facility", "id": 12, "name": "Willow Gardens" }
}
```

`missing.type` is `company` or `facility`; `id`/`name` identify the record so the UI can link to its edit
page (Company information, or the property edit form).

2. **Required input missing**: `errors.input_values.<key>` (e.g. `input_values.payment_deadline_days`).
3. **No active approval template for letters**: `code: "no_approval_template"`. An administrator must create
   one under access-management approval templates (model `App\Models\Letter`).
4. Not a draft (already submitted, issued or rejected): `403`, since the `submit` row permission is false. Check `permissions.submit` before offering the button.
5. The sender has no name to take initials from, found at issue: `errors.sender_id`.

### GET `letters/{letter}/pdf`

`application/pdf` (use `responseType: 'blob'`), permission `export-letter`.

- Issued: QR code top-right of page 1, company header image, the body, the footer image at the bottom of page 1.
  Pages 2 and on carry only the company logo, small, top-right.
- Withdrawn: as issued (the frozen snapshot and the QR code), with a WITHDRAWN watermark.
- Draft / pending: no QR code, a DRAFT watermark, and tags re-resolved live.
- A rejected letter is final and cannot be exported (`403`).

Filename is `Letter-{reference with / as -}.pdf` (or `Letter-draft-{id}.pdf`).

### POST `letters/{letter}/send`

Issued letters only (else `403`; check `permissions.send`). `422 errors.status` is returned only if the status check is reached some other way.

```json
{ "email": "accounts@example.com", "subject": "Demand for rent arrears", "message": "Please find our letter attached." }
```

| Field | Required | Notes |
|---|---|---|
| `email` | no | Override address. Default is the tenant's email. If neither exists, `422 errors.email` |
| `subject` | yes | max 255 |
| `message` | no | Shown in the email body |

Queues an email with the PDF attached and logs a `letter_dispatches` row. Returns `{ message, letter }` with
`dispatches` refreshed. Sending again is allowed (a re-send); each send is a row.

## Reference format

`{company.reference_initials}/{property.reference_initials}/{sender initials}/{MMYY}/{serial}`

Example: `TRM/WG/JN/1226/001`.

- Company and property initials are typed in by hand (see "Company and property fields"). The sender initials
  are derived from the sender's name (James Njoroge -> `JN`).
- `MMYY` is the month of issue. The serial is per **sender, per month**, counted across all properties,
  starting at `001` and restarting every month.
- Assigned only on issue. Two senders sharing initials at one property can in rare cases print the same
  reference; the reference itself is not unique, the (company, sender, month, serial) is.

## Public verification page

Opened by scanning the QR code. `public_url` on an issued letter is
`{APP_URL}/letters/{token}` (40 character token), and stays once the letter is withdrawn. No sign-in, no PDF route: it shows **metadata only**
(reference, letter type, sender name and company, recipient name, issued date) and a badge: **Verified**,
or **Withdrawn** once the letter is withdrawn. Drafts, pending and rejected letters return `404`. It is a
server-rendered HTML page, not an API; the SPA does not render it.

## Company and property fields

### Company (Company information)

Accepted by the company create and update endpoints, returned by the company resource.

| Field | Type | Notes |
|---|---|---|
| `reference_initials` | string, null | Max 10, uppercase `A-Z0-9` (lowercase input is uppercased). Prefix of every letter reference. `null` blocks letter submit |
| `letterhead_header_upload_id` | int, null | Upload `id` (jpg/jpeg/png) printed at the top of page 1 of every letter. `null` clears it |
| `letterhead_footer_upload_id` | int, null | Upload `id` printed at the bottom of page 1 of every letter |

Response additions: `reference_initials`, `letterhead_header_upload_id`, `letterhead_header_url`,
`letterhead_footer_upload_id`, `letterhead_footer_url` (the upload preview URL, or `null`). Upload with the
existing file-management uploads endpoint, then send the returned `id`, exactly like the company logo.
Pages 2 and on print the company logo (`profile_photo_path`), small and top-right. Images are not type-checked server-side beyond the upload existing: send jpg/jpeg/png. The same fields are accepted by the settings company endpoint (`common/settings/companies`). `reference_initials` is trimmed and uppercased before validation on both company endpoints and on the property endpoint; a blank string clears it.

```json
PATCH /api/v1/app/{company}/access-management/companies/{id}
{ "reference_initials": "TRM", "letterhead_header_upload_id": 301, "letterhead_footer_upload_id": null }
```

### Property (facility)

Accepted by the property create and update endpoints, returned by the property resource.

| Field | Type | Notes |
|---|---|---|
| `reference_initials` | string, null | Max 10, uppercase `A-Z0-9`. Third segment of the reference, e.g. `WG`. `null` blocks letter submit |

The UI can show `initials()`-style suggestions as a placeholder only; the value is never auto-filled.

## Approvals

- Approval templates use model `App\Models\Letter` (letters) and `App\Models\LetterTemplate` (templates), listed
  by `GET .../access-management/approvals/models` with labels `Letter` and `Letter Template`.
- The Lawyer step is gated with a condition on `letter_type`: `letter_type` `in` `["demand","distress_notice"]`,
  mode `require`. The condition facts for a letter are its scalar columns (`letter_type`, `status`,
  `facility_id`, `recipient_user_id`, ...), so `letter_type` is offered as a condition field for
  `App\Models\Letter`, with options `reminder`, `demand`, `distress_notice`.
- Editable fields offered to a step (`editable_fields`) for a letter: `content`, `input_values`,
  `letter_template_id`.
- On the final approval the letter is issued (reference + frozen tags). The review UI is the shared
  `approval-steps` endpoints, as for LOOs.

### Pending tasks and notifications

Pending tasks and notifications for letters point at the model types `App\Models\Letter` and
`App\Models\LetterTemplate`. Their `resource` link names (the `resource-routes.js` keys) are `letter` and
`lettertemplate`; the API URL resolved for them is
`app.property-management.letters.show` / `app.property-management.settings.letter-templates.show`.
The pending task summary reads `kind` "Letter" / "Letter template", `reference` = the letter's reference (or
`#id` until issued) / the template name, and `party` = the tenant.
