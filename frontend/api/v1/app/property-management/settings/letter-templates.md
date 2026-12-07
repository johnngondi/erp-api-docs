# Letter templates API (Frontend)

The reusable text letters are written from. Company-wide. Every template goes through approval before it can
be used. See `../letters.md` for letter types, tags, preview and the letters themselves.

Base prefix: `/api/v1/app/{company}/property-management/settings/letter-templates`

## Lifecycle

`draft` -> (Submit) `pending_approval` -> `approved`, or `rejected`.

- Only an **approved** template can be switched **Active** (`is_active`), and only an approved + active
  template can be picked when creating a letter.
- Editing an approved template's `name`, `letter_type` or `content` sends it **back to `draft`** and sets
  `is_active` to `false`; it must be submitted and approved again. Toggling `is_active` alone does not.
- `rejected` is final: view or delete it, write a new one.
- Lawyer approval is configured through an approval template on model `App\Models\LetterTemplate`.

## Endpoints

| Method | Path | Permission |
|---|---|---|
| `GET` | `` (list) | `view-letter-template` |
| `POST` | `` | `create-letter-template` |
| `GET` | `{letterTemplate}` | `view-letter-template` |
| `PATCH`/`PUT` | `{letterTemplate}` | `update-letter-template` |
| `DELETE` | `{letterTemplate}` | `delete-letter-template` |
| `POST` | `{letterTemplate}/submit` | `update-letter-template` |

Envelope: single `{ "data": { "message"?, "letter_template": {...} } }`, list `{ "data": [...], "links", "meta" }`.

### GET (list)

Filters: `filter[search]` (name), `filter[letter_type]`, `filter[status]`, `filter[is_active]` (`1`/`0`).
Sorts: `name`, `letter_type`, `status`, `is_active`, `created_at`, `updated_at` (default `-id`).
Pagination `per_page`, `page`. List rows omit `content` and `approval_steps`.

```json
{ "data": [ {
  "id": 7,
  "name": "Standard Demand Letter",
  "letter_type": { "value": "demand", "label": "Demand", "target_group": "tenant" },
  "status": { "value": "approved", "label": "Approved", "color": "success" },
  "is_active": true,
  "created_by": { "id": 5, "name": "James Njoroge" },
  "approved_at": { "raw": "2026-12-01T10:00:00+03:00", "formatted": "01 Dec, 2026", "diff": "6 days ago" },
  "created_at": { "raw": "...", "formatted": "28 Nov, 2026", "diff": "..." },
  "updated_at": { "raw": "...", "formatted": "01 Dec, 2026", "diff": "..." },
  "permissions": { "view": true, "update": true, "delete": true, "submit": false, "activate": true }
} ], "links": {}, "meta": {} }
```

Row `permissions`: `submit` is true for a `draft` template; `activate` is true only when the template is
`approved` and the user may update it (use it to enable the Active toggle).

### POST

```json
{
  "name": "Standard Demand Letter",
  "letter_type": "demand",
  "content": "<p>Ref: {{reference_number}}</p><p>Dear {{tenant_name}},</p><p>...</p>{{sender_signature}}",
  "is_active": false
}
```

| Field | Required | Notes |
|---|---|---|
| `name` | yes | max 255, unique per company among live templates |
| `letter_type` | yes | `reminder`, `demand`, `distress_notice` or `other`. An `other` template has `target_group: "any"`: it can be used for any recipient group, chosen on the letter |
| `content` | yes | HTML from the LOO document editor with `{{tokens}}`. Stored as authored, except that script/embed elements, inline event handlers and `javascript:` links are stripped. Tokens the type does not offer are `422 errors.content` |
| `is_active` | no | Rejected with `422 errors.is_active` unless the template is approved, so on create it must be absent/false |

Creates a `draft`. Returns `{ message: "Letter template created successfully.", letter_template }`.

### GET `{letterTemplate}`

```json
{ "data": { "letter_template": {
  "id": 7,
  "name": "Standard Demand Letter",
  "letter_type": { "value": "demand", "label": "Demand", "target_group": "tenant" },
  "content": "<p>Ref: {{reference_number}}</p>...",
  "status": { "value": "pending_approval", "label": "Pending approval", "color": "warning" },
  "is_active": false,
  "created_by": { "id": 5, "name": "James Njoroge" },
  "approved_at": null,
  "created_at": { "raw": "...", "formatted": "28 Nov, 2026", "diff": "..." },
  "updated_at": { "raw": "...", "formatted": "28 Nov, 2026", "diff": "..." },
  "approval_steps": [ { "...": "same shape as LOO approval_steps" } ],
  "permissions": { "view": true, "update": false, "delete": false, "submit": false, "activate": false }
} } }
```

### PATCH `{letterTemplate}`

Any of `name`, `letter_type`, `content`, `is_active`. Allowed while `draft` or `approved`; a
`pending_approval` or `rejected` template is refused (`403`). Changing `name`, `letter_type` or `content` of an
approved template returns it to `draft` with `is_active: false` (the response shows the new state, and
`message` says "Template returned to draft; submit it for approval again."). `is_active` can be set to `true`
only while `approved` (`422 errors.is_active` otherwise).

### DELETE

Not allowed while `pending_approval`. Soft delete; letters already written from the template keep their own
copy of the text. Returns `{ message }`.

### POST `{letterTemplate}/submit`

No body. Starts the approval chain (model `App\Models\LetterTemplate`). Result `{ message, letter_template }`:

- `pending_approval` when a step applies.
- `approved` straight away when none applies (a bypass role, or an empty chain). It is not Active yet.

`422`: `code: "no_approval_template"` when the company has no active approval template for letter templates;
`errors.content` when empty. A template that is not a draft is refused with `403` (the `submit` row permission is false).

## Template preview (mockup 04)

Use `POST letters/preview` with `{ "letter_template_id": 7 }` (or `{ "content": "...", "letter_type": "demand" }`
for unsaved edits) for filled/unresolved HTML, and `POST letters/preview/pdf` for the PDF on the company
letterhead with the DRAFT watermark. With no recipient the tags stay as literal `{{tokens}}`.

## Approvals and pending tasks

- Approvable model `App\Models\LetterTemplate`, label "Letter Template". Approving or rejecting uses the shared
  `approval-steps` endpoints. There is nothing to issue: approval simply sets `status: approved` and
  `approved_at`.
- Pending tasks / notifications link by model `App\Models\LetterTemplate` (`resource-routes.js` key
  `lettertemplate`); API URL route `app.property-management.settings.letter-templates.show`.
