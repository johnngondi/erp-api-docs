# Settings API

Domain: `Property Management`

Base prefix:

`/api/v1/app/{company}/property-management/settings`


## Procurement Settings

### General

UI placement:

- `SettingsPage > Group Tab (Procurement) > General Tab`

Endpoints:

- `GET /general`
- `PATCH /general/{setting}`

How to fetch procurement general settings:

- Use `filter[group]=procurement`
- Example: `GET /general?filter[group]=procurement`

List query support:

- Filters:
  - `filter[key]`, `filter[name]`, `filter[description]`, `filter[value]`, `filter[group]`
- Sort:
  - `sort=id,key,name,created_at,updated_at`
- Pagination:
  - `per_page` (defaults to `config('app.query.default_per_page')`)

Frontend metadata fields returned by `SettingResource`:

- `type`: frontend input type hint (examples: `select`, `number`, `date`, `text`, )
- `options`: input options source or static options
- `dependency_key`: setting key this field depends on
- `dependency_value`: value required on `dependency_key` for this setting to be active/visible

Frontend behavior for `options`:

- If `options` is `null`, no selectable options are required.
- If `options` is a key-value object (example: `{ "yes": "Yes", "no": "No" }`), render those as static select options.
- If `options` is an array with exactly one element and that element is a link/URI, treat it as a remote options endpoint.
- For remote options endpoint behavior:
  - Send an authenticated request to that URI using the currently authenticated user's API key/token (same `Authorization` context as the logged-in user).
  - You may add a new endpoint inside src\api\endpoints\portals\app\property-management\settings.api.js which will be receiving the endpoint and then transforming the response to proper data consumable by options renderer use searchable select for all options
  - Use the returned payload to populate selectable options in the UI.
  - Do not call the URI anonymously.

Dependency behavior:

- If both `dependency_key` and `dependency_value` are set, only show that setting when the setting identified by `dependency_key` currently equals `dependency_value`.
- If both are `null`, the setting is always available.

Update payload (`PATCH /general/{setting}`):

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `value` | Yes (present) | scalar or null | Only this field is updated |

Seeded Procurement General settings:

| Key | Default Value | Type | Options | Dependency | Description |
|---|---|---|---|---|---|
| `rfq_default_deadline_days` | `3` | `number` | `null` | none | Working days (Mon-Fri, no holiday calendar) from now to the quote deadline, at 17:00. Used when the procurement step opens a request without a deadline, for every round after a rebase and for each "request more quotes" extension. Whole number, at least 1, else **422**. |
| `min_quotes_for_evaluation` | `3` | `number` | `null` | none | Quotes a work request needs by its deadline before they open for evaluation. With fewer, the request is held and the procurement officer chooses to request more quotes or evaluate anyway. Whole number, at least 1, else **422**. |
| `rfq_vendor_batch_size` | `10` | `number` | `null` | none | Suppliers asked per round (first round, after a rebase, and per "request more quotes"), in round-robin order: the supplier asked the fewest times goes first. Whole number, at least 1, else **422**. |
| `emergency_rfq_auto_send_enabled` | `no` | `select` | static: `yes/no` | none | Whether emergency RFQs should be auto-sent when default vendor does not respond. |
| `emergency_rfq_send_after_hours` | `24` | `number` | `null` | `emergency_rfq_auto_send_enabled=yes` | Hours to wait before sending emergency RFQs when default vendor has not submitted a bid. |
| `rfq_prioritize_default_vendor` | `yes` | `select` | static: `yes/no` | none | With `yes`, a non-emergency work request whose sub-category has a default supplier goes to that supplier alone first when the procurement step approves it (the preliminary stage; see [Procurement → Default supplier first](procurement.md#default-supplier-first)). With `no`, the request goes straight to the round-robin batch. `yes` or `no`, else **422**. |
| `rfq_default_vendor_exclusive_window_hours` | `24` | `number` | `null` | `rfq_prioritize_default_vendor=yes` | Hours the default supplier has the request to themselves. The request's `preliminary_until` and `deadline` are set to now plus this. When it passes without a quote, the hourly `procurement:release-preliminary-rfqs` sends the request to the next suppliers in rotation. Whole number, at least 1, else **422**. |
| `rfq_locked_vendor_deadline_days` | `10` | `number` | `null` | none | Working days (Mon-Fri, no holiday calendar) to the quote deadline, at 17:00, of a request locked to one supplier: an emergency's default supplier or a preferred supplier (see [Procurement → Locked supplier](procurement.md#locked-supplier-emergency-and-preferred)). Used on every round of such a request and for each "Extend Deadline". Their quote still opens the quotes at once. Whole number, at least 1, else **422**. |
| `rfq_default_vendor_auto_accept_max_amount` | `50000` | `number` | `null` | `rfq_prioritize_default_vendor=yes` | A default supplier's quote whose `amount` (before discount and tax) is at or under this opens the quotes at once: the request and the procurement step move to `quotes-review` with that quote recommended. A quote above it sends the request to the next suppliers in rotation. A number of 0 or more (decimals allowed), else **422**. |

### Request Step Template Groups

Endpoints:

- `GET /procurement/request-steps-template-groups`
- `POST /procurement/request-steps-template-groups`
- `GET /procurement/request-steps-template-groups/{request_steps_template_group}`
- `PUT/PATCH /procurement/request-steps-template-groups/{request_steps_template_group}`
- `DELETE /procurement/request-steps-template-groups/{request_steps_template_group}`

List query support:

- Filters:
  - `filter[description]`, `filter[title]`, `filter[created_at]`, `filter[is_default]`, `filter[facilities]`
- Sort: not documented
- Include: not documented
- Fields: not documented

Create/Update payload (`ProcurementRequestStepTemplateGroupData`):

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `title` | Yes | string | Must be unique |
| `description` | No | string | Optional |
| `is_default` | No | boolean | Default `false` |
| `facilities` | No | array | Optional facility bindings |

### Request Step Templates (inside a group)

Endpoints:

- `POST /procurement/request-steps-template-groups/{group}/templates`
- `GET /procurement/request-steps-template-groups/{group}/templates/{template}`
- `PUT/PATCH /procurement/request-steps-template-groups/{group}/templates/{template}`
- `DELETE /procurement/request-steps-template-groups/{group}/templates/{template}`

Notes:

- Nested template `index` route exists but is currently not implemented in the controller.

Create/Update payload (`ProcurementRequestStepTemplateData`):

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `title` | Yes | string | Must be unique |
| `role_id` | Yes | integer | Role id used for step actor |
| `description` | No | string | Optional |
| `select_preferred_vendor` | No | boolean | Default `false` |
| `handle_procurement` | No | boolean | Default `false` |
| `signs_document_signature` | No | boolean | Default `false`. This step's approver signs the LPO raised from the request (its `signatories` block and public page) |

Only the marked steps sign the LPO, in chain order, and the request's creator never does; with no
marked step the LPO prints no signatories. The flag is copied onto each request step when the
request's chain is attached, and is returned on the request's steps as `signs_document_signature`.
`php artisan approvals:stamp-signing-steps` copies the current templates' flags onto requests
already raised (see [Document signatures](../access-management/approval-templates.md#document-signatures)).

## Lease Management Settings

### Property/Facility Types

UI placement:

- `SettingsPage > Lease Management > Property/Facility Types`

Endpoints:

- `GET /api/v1/app/{company}/property-management/facility-types`
- `POST /api/v1/app/{company}/property-management/facility-types`
- `GET /api/v1/app/{company}/property-management/facility-types/{facility_type}`
- `PUT/PATCH /api/v1/app/{company}/property-management/facility-types/{facility_type}`
- `DELETE /api/v1/app/{company}/property-management/facility-types/{facility_type}`

List query support:

- Filters:
  - `filter[search]` — free text over title and division type (comma-separated values match any; a multi-word value must match every word)
  - `filter[id]`, `filter[title]`, `filter[has_tax]`, `filter[division_type]`, `filter[created_at]`
- Sort:
  - `sort=id,title,has_tax,division_type,created_at`
- Pagination:
  - `per_page` (defaults to `config('app.query.default_per_page')`)

Create/Update payload (`FacilityTypeData`):

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `title` | Yes | string | Facility type display name |
| `has_tax` | No | boolean | Defaults to `false` |
| `division_type` | No | string | `size`, `unit`, `both` (defaults to `both`) |

Response item shape (`FacilityTypeResource`):

| Field | Type | Notes |
|---|---|---|
| `id` | integer | Record id |
| `name` | string | Mirrors model field `title` |
| `has_tax` | boolean | Tax applicability flag |
| `division_type` | string | One of `size`, `unit`, `both` |

Authorization:

- `GET`: `view-facility-type`
- `POST`: `create-facility-type`
- `PUT/PATCH`: `update-facility-type`
- `DELETE`: `delete-facility-type`


### Lease Components

Endpoints (these are **common** routes - no `/app/{company}` segment):

- `GET|POST /api/v1/settings/lease-management/lease-components`
- `GET|PUT|PATCH|DELETE /api/v1/settings/lease-management/lease-components/{leaseComponent}`
- `PATCH /api/v1/settings/lease-management/lease-components/{leaseComponent}/activate`
- `PATCH /api/v1/settings/lease-management/lease-components/{leaseComponent}/deactivate`

List query support:

- Filters:
  - `filter[search]` — free text over name, HS code, tax name and expense category name (comma-separated values match any; a multi-word value must match every word)
  - `filter[tax_id]`, `filter[hs_code]`, `filter[name]`, `filter[status]`
  - `filter[is_autobilled]`, `filter[is_a_charge]`, `filter[is_land_fee_charge]`, `filter[is_utility_charge]`
  - `filter[is_legal_fees_deposit]`, `filter[is_deposit]`
  - `filter[is_activation_fee]` — **exact**: `1`/`true` or `0`/`false`
- Sort:
  - `sort=tax_id,hs_code,name,status,sort_order,id`
  - Default: `sort_order`, then `id` - the order every component list is offered in
- Pagination:
  - `per_page` (defaults to `config('app.query.default_per_page')`)

Create/Update payload (`LeaseComponentData`):

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `name` | Yes | string | Component display name |
| `tax_id` | Yes | integer | Must exist in `taxes.id` |
| `hs_code` | Yes | string | Tax authority item code |
| `status` | No | string | `active`, `inactive` (defaults to `active`) |
| `is_autobilled` | No | boolean | Defaults to `true` |
| `is_legal_fees_deposit` | No | boolean | Marks the component legal fees are billed against. Omit it and the stored value is left alone. |
| `is_deposit` | No | boolean | Marks the component as a deposit. Omit it and the stored value is left alone. |
| `is_activation_fee` | No | boolean | Billable on an activation lease. Activation leases offer and accept only these components. Omit it and the stored value is left alone. |
| `sort_order` | No | integer | Position in component lists, minimum `1`. Omitted on create, the component goes last; omitted on update, the stored value is left alone. |

Response item shape (`LeaseComponentResource`):

| Field | Type | Notes |
|---|---|---|
| `id` | integer | Record id |
| `name` | string | Component display name |
| `tax` | object | `TaxResource`, when the relation is loaded |
| `hs_code` | string | Tax authority item code |
| `is_autobilled` | boolean | Included in the recurring billing run |
| `is_rent` | boolean | Type flag |
| `is_service_charge` | boolean | Type flag |
| `is_parking_fee` | boolean | Type flag |
| `is_signage_fee` | boolean | Type flag |
| `is_legal_fees_deposit` | boolean | Type flag - see below |
| `is_deposit` | boolean | Type flag - see below |
| `is_a_charge` | boolean | Billed as a charge rather than a rate |
| `is_land_fee_charge` | boolean | Land rate / land rent |
| `is_utility_charge` | boolean | Metered utility |
| `is_activation_fee` | boolean | Billable on an activation lease (the only components an activation lease offers) |
| `sort_order` | integer | Position in component lists |
| `status` | object | `{ value, color }` |

#### `is_legal_fees_deposit` and `is_deposit`

Both default to `false`, are settable through the create and update payloads above, and are
returned by the resource.

- **`is_legal_fees_deposit`** marks the one component legal fees are billed against. The
  **Legal Fee Collection** report (`reports/tenants/collections-reports/legal-fee-collection`)
  selects its billings and collections **through this flag**, never through the component's name
  or id - so the component can be renamed here and the report is unaffected. A `Legal Fees`
  component ships with the flag set; only one component should carry it at a time, so clear it on
  the old component before setting it on another.
- **`is_deposit`** marks a component as a deposit. The **Tenant Deposits** report resolves a
  `lease_deposits` row's type through `lease_item_component_id` -> `lease_components`, and reads
  this flag to decide which components are deposit types. Every existing component whose name
  contains "deposit" is flagged by migration, so a settings screen only needs to set it on
  components added later.

The settings screen should expose both as checkboxes alongside the existing type flags.

#### `sort_order`

The order components are offered in: this list by default, and the manual invoice component
dropdown (`leases/{lease}/invoice-components`). Ties fall back to `id`. Existing components were
numbered by migration in the order the old system listed them (Rent, Service Charge, Promotion
Fee, Deposit, Parking, Signage, Water, Electricity, Excess Service Charge), then every other
component by id.
There is no reorder screen yet; send `sort_order` on update to move a component.

### Lease Component Payment Priorities

Endpoints:

- `GET /lease-management/payment-priorities`
- `POST /lease-management/payment-priorities`
- `GET /lease-management/payment-priorities/{payment_priority}`
- `PUT/PATCH /lease-management/payment-priorities/{payment_priority}`
- `DELETE /lease-management/payment-priorities/{payment_priority}`

List query support:

- Filters:
  - `filter[lease_component_id]`, `filter[facility_id]`
- Sort:
  - `sort=lease_component_id,facility_id`

Create/Update payload (`LeaseComponentsPaymentPriorityData`):

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `facility_id` | Yes | integer | Must exist in `facilities.id` |
| `lease_component_id` | Yes | integer | Must exist in `lease_components.id` |
| `priority` | Yes | integer | Numeric order/weight |

## Finance Settings

### General Settings

UI placement:

- `SettingsPage > Group Tab (e.g. Finance) > General Tab`

Endpoints:

- `GET /general`
- `PATCH /general/{setting}`

Notes:

- `GET /general` is always scoped to Property Management settings only.
- Backend applies a default module constraint of `module contains "pm"`.
- `module` is not exposed in the API response.
- This section is intended to grow over time as more PM general settings are added.

List query support:

- Filters:
  - `filter[key]`, `filter[name]`, `filter[description]`, `filter[value]`
  - `filter[group]` (single or CSV, e.g. `filter[group]=finance,tax`)
- Sort:
  - `sort=id,key,name,created_at,updated_at`
- Pagination:
  - `per_page` (defaults to `config('app.query.default_per_page')`)

Examples:

- `GET /general`
- `GET /general?filter[group]=finance`
- `GET /general?filter[group]=finance,tax&sort=-updated_at`

`GET /general` response item shape:

| Field | Type | Notes |
|---|---|---|
| `id` | integer | Setting id |
| `key` | string | Setting key |
| `name` | string|null | Display name |
| `description` | string|null | Help text |
| `value` | string|null | Current value |
| `group` | array|string|null | Group used for SettingsPage grouping |
| `type` | string|null | Frontend input type hint (`select`, `number`, etc.) |
| `options` | array|object|string|null | Static options or remote options URI container |
| `dependency_key` | string|null | Key of controlling setting |
| `dependency_value` | string|null | Required controlling value to show this setting |
| `created_at` | object | `{ raw, formatted, diff }` |
| `updated_at` | object | `{ raw, formatted, diff }` |

`options` handling rule (applies to all general settings groups):

- When `options` is an array containing only one URI/link value, the frontend must call that URI to fetch option values.
- That request must use the authenticated user's API key/token (`Authorization` header), not an anonymous request.

Update payload (`PATCH /general/{setting}`):

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `value` | Yes (present) | scalar or null | Only this field is updated |

Update response:

- Wrapped in `DataResource`:
  - `message`: `Setting updated successfully.`
  - `setting`: updated setting resource item

PM seeded general settings starter catalog:

| Key | Group | Type | Options | Dependency | Description |
|---|---|---|---|---|---|
| `default_tax` | `finance`, `tax` | `select` | remote URI array (taxes endpoint) | none | Default tax for PM financial transactions |
| `default_management_fee_expense_type` | `finance` | `select` | remote URI array (facility expense types endpoint) | none | Default expense type for management fees |
| `default_letting_fee_expense_type` | `finance` | `select` | remote URI array (facility expense types endpoint) | none | Default expense type for letting/reletting fees |
| `paybill_number` | `finance` | `text` | `null` | none | Company M-Pesa paybill. Printed on invoices (`mobile_money` block) when the property's management contract has `collection_account_holder = agent`, with the invoice number (e.g. `INV0481`) as the account number. Empty (default) = invoices fall back to each pay-to account's bank paybill |
| `invoice_reminder_template_id` | `finance` | `select` | remote URI array (document templates endpoint, `filter[document_type]=facility_invoice&filter[is_active]=1`) | none | The invoice document template used by the **Reprint** button on the public invoice page. Payment reminders are per lease and attach no PDF. Empty (default) = the company's default invoice template for the invoice's property |
| `invoice_reminders_enabled` | `finance` | `select` | `{"yes":"Yes","no":"No"}` | none | Whether tenants are emailed a payment reminder for the total outstanding balance on each lease with an overdue invoice, on the 10th and 25th of each month. Default `no`: imported data holds many old unpaid invoices |
| `invoice_reminder_minimum_arrears` | `finance` | `number` | `null` | none | The least a tenant must owe on a lease before the lease is reminded. Owed is the lease's whole balance (as on the statement) less pending receipts and pending credit notes, in the lease currency. A tenant owing at least this amount is reminded. Default `0`: anything above zero |
| `invoice_reminder_recent_payment_days` | `finance` | `number` | `null` | none | No reminder goes for a lease for this many days after the tenant paid: a pending or confirmed receipt allocated to the lease, by when it was created, any amount. Default `2`; `0` turns it off |
| `invoice_reminder_breakdown_threshold` | `finance` | `number` | `null` | none | When a tenant owes at least this much on a lease, the payment reminder adds a breakdown of the outstanding balance by charge (Rent, Service Charge, Water, …). In the lease currency. Default `50000` |
| `bill_leases_after_end` | `finance` | `select` | `{"yes":"Yes","no":"No"}` | none | Whether an `active` lease past its end date keeps being invoiced every cycle at its last rate, with no escalations, until it is terminated or its end is moved (holdover). Default `no`: billing stops at the end. Only `yes` or `no` is accepted. Turning it to `yes` starts every active lease that ended before this month at the start of this month (`next_due_at`), so it is not billed for every period since its old end; `php artisan leases:reset-holdover` previews the same reset |
| `payment_voucher_advice_template_id` | `finance` | `select` | remote URI array (document templates endpoint, `filter[document_type]=facility_payment_voucher&filter[is_active]=1`) | none | The payment voucher template used by the public payment voucher page download and when a voucher is sent to the payee: a payment advice layout rather than the internal voucher. Empty (default) = the company's default payment voucher template. A voucher has no property, so only company-wide templates apply |
| `lease_application_reviewer_role_id` | `lease_management` | `select` | remote URI array (roles endpoint, `filter[enforce_on_facility]=1`) | none | The property role that reviews lease applications. See [who is asked to act](lease-management/lease-applications.md#who-is-asked-to-act) |
| `loo_generation_role_id` | `lease_management` | `select` | remote URI array (roles endpoint, `filter[user_group_id]={app group}`) | none | The staff role that prepares the Letter of Offer once an application is approved. Default **Agency** |
| `internal_counsel_role_id` | `lease_management` | `select` | remote URI array (roles endpoint, `filter[user_group_id]={app group}`) | none | The staff role whose holders act as the company lawyer: [Submit to Lawyer](lease-management/loo/loo.md#submit-to-lawyer) hands an offer to the least loaded holder, who records the [legal fee note](lease-management/loo/loo.md#legal-fee-note). Default **Internal Counsel**. Must be an app staff role of the company (or a global one), else `422` on `value` (`Select a staff role.`) |
| `legal_fees_lease_component_id` | `lease_management` | `select` | remote URI array (`/api/v1/settings/lease-management/lease-components?filter[status]=active`) | none | The lease component a Letter of Offer's legal fees are invoiced under once the lease raised from it is active (one invoice, no tax). Default: the component flagged `is_legal_fees_deposit`, else the one named "Legal Fees". Empty = the same fallbacks at billing time. Must be an **active** lease component, else `422` on `value` (`Select an active lease component.`) |
| `legal_fee_collection_account_id` | `lease_management` | `select` | remote URI array (`/api/v1/app/{company}/property-management/settings/finance/banks/accounts?filter[status]=active`; rows carry `account_name`, `account_number`, `bank_branch.bank.name`) | none | The company's own bank account legal fees are paid into when a property's management contract leaves the collection account with the landlord (`collection_account_holder = landlord`): the Letter of Offer's `{{collection_accounts}}` and `{{money_computations}}` then name it for the legal fees. Default empty = legal fees are collected with the rent. Must be an **active** bank account of the company, else `422` on `value` (`Select an active bank account of the company.`). Backfilled blank for existing companies |
| `remittance_advice_template_id` | `finance` | `select` | remote URI array (document templates endpoint, `filter[document_type]=facility_remittance&filter[is_active]=1`) | none | The remittance template used by the public remittance page download and when a remittance is sent to the landlord. Empty (default) = the default remittance template for the remittance's property |
| `quickbooks_item_management_fee`, `quickbooks_item_letting_fee`, `quickbooks_item_re_letting_fee` | `finance`, `quickbooks` | `select` | remote URI array (`/finance/quickbooks/items`) | none | QuickBooks items customer invoice lines are sent as. See [QuickBooks Online](finance/quickbooks.md#settings) |
| `quickbooks_tax_code_vat`, `quickbooks_tax_code_zero` | `finance`, `quickbooks` | `select` | remote URI array (`/finance/quickbooks/tax-codes`) | none | QuickBooks tax codes for lines with and without VAT |
| `quickbooks_cu_custom_field` | `finance`, `quickbooks` | `text` | `null` | none | QuickBooks invoice custom field the ETR CU number is written to. Default `Cu Invoice Number` |
| `quickbooks_invoice_terms_days` | `finance`, `quickbooks` | `number` | `null` | none | Days from invoice date to due date. Default `30` |
| `frc_flag_notifiable_staff` | `finance` | `select` | remote URI array (company users endpoint) | none | The staff member notified in-app of new FRC sanctions matches and of new FRC notices awaiting review. Value is a company-user id, like Default Receivables Staff. See [FRC sanctions list](frc-sanctions.md#who-is-notified) |

Template setting validation on `PATCH /general/{setting}`: each of the three template settings must hold
the id of an **active** template of its own document type belonging to the company, or `null` to clear it.
Anything else returns `422` on `value`:

| Key | Document type | Message |
|---|---|---|
| `invoice_reminder_template_id` | `facility_invoice` | `Select an active invoice template.` |
| `payment_voucher_advice_template_id` | `facility_payment_voucher` | `Select an active payment voucher template.` |
| `remittance_advice_template_id` | `facility_remittance` | `Select an active remittance advice template.` |

Which template a document prints with follows the same order for all three settings (a payment voucher
has no property, so for it only company-wide templates count). For one invoice:

1. The template in `invoice_reminder_template_id`, when it is still active and usable by the invoice's
   property (company-wide, or its `facility_ids` include the property).
2. Otherwise the company's default invoice template usable by the property.
3. Otherwise the newest active invoice template usable by the property.
4. Otherwise none: the public page hides **Reprint**, and the PDF link returns `404`.

### Bank Accounts

Endpoints (prefixed with `/api/v1/app/{company}/property-management/settings`):

- `GET /finance/banks/accounts`
- `POST /finance/banks/accounts`
- `GET /finance/banks/accounts/{account}`
- `PUT/PATCH /finance/banks/accounts/{account}`
- `DELETE /finance/banks/accounts/{account}`
- `POST /finance/banks/accounts/{account}/set-default`

Account approval and the integration fields are described under [Status and approval](#bank-account-status-and-approval) and [Integration fields](#bank-account-integration-fields) below.

On the staff app these pages live under the **Accounting** menu (Bank Accounts, Bank Transfers,
Customer Invoices), no longer under Settings → Finance. The endpoints did not move.

List query support:

- Filters:
  - `filter[search]` (matches account name and account number; comma-separated values are accepted)
  - `filter[type]`, `filter[user_group_id]`, `filter[user_id]`, `filter[bank_branch_id]` — exact match
  - `filter[status]` — one status or a comma list (`active,inactive`); values are `pending`, `active`, `inactive`, `rejected`
  - `filter[has_integration]` — `1` for accounts with a payment integration
  - `filter[is_default]` — `true` or `false`
  - `filter[created_at]` — matches the creation date (`YYYY-MM-DD`), ignoring the time
- Sort:
  - `sort=id,account_name,status`
- Include:
  - `include=userGroup,user,bankBranch`
  - `bankBranch` (with `bank`), `currency`, and `payment_methods` are eager-loaded on the index response by default

Create/Update payload (`BankAccountData`):

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `bank_branch_id` | Yes | integer | Must exist in `bank_branches.id` |
| `currency_id` | No | integer | Nullable; must exist in `currencies.id`. Left out of an update, it stays as it is; send `null` to clear it |
| `account_name` | Yes | string | - |
| `account_number` | Yes | string | - |
| `account_number_confirmation` | Yes | string | - |
| `type` | No | string | `system`, `user` (defaults to `system`) |
| `user_group_id` | If `type` is 'user' | integer | Must exist in `user_groups.id` |
| `user_id` | If `type` is 'user' | integer | Must exist in `users.id` |
| `alias` | No | string | Optional. Left out of an update, it stays as it is; send `null` to clear it |
| `status` | No | string | `active`, `inactive`. New accounts are `active` when it is left out (or `pending` when the company has an approval template, see below); left out of an update, the account keeps its status. Ignored while the account is `pending` |
| `has_integration` | No | boolean | The account takes payments through an integration (paybill). `false` clears the three fields below |
| `integration_account_number` | When `has_integration` is true | string | Up to 64 characters. The number payers are given |
| `narration_delimiter` | No | string | Up to 5 characters, no digits. Defaults to `#` |
| `narration_field` | When `has_integration` is true | string | `id` (invoice number) or `lease_id` |
| `payment_methods` | No | array | Allowed payment methods for this account. Omit to leave existing links untouched on update; send `[]` to clear them. |
| `payment_methods[].payment_method_id` | Yes (per item) | integer | Must exist in `payment_methods.id` |
| `payment_methods[].cancellation_fee` | No | decimal | Required if selected payment method `has_cancellation_fee` is true |
| `payment_methods[].notes` | No | string | Nullable |

#### Bank account status and approval

`status` is `pending | active | inactive | rejected`. It is still returned as `{ value, color, label }`:
`pending` is `warning`, `active` is `success`, `inactive` and `rejected` are `danger`.

- When the company has an **active approval template for `App\Models\BankAccount`** (document type
  **Bank Account** in the approval templates), a new account is `pending` until its chain approves
  it. With no template it is `active`, as before. Vendor and landlord onboarding also create bank
  accounts, so those enter approval when a template exists.
- A `status` sent while the account is `pending` is ignored for that field.
- A **rejected** account is final: it can only be viewed or deleted.
- Setting a pending account as the default answers **422**; a rejected account answers **403**
  (see [Default bank account](#default-bank-account-is_default)).

Show-only extras on the resource: `approval_steps`. Both index and show carry `created_by` (the user,
when loaded).

#### Bank account integration fields

An account that collects payments through a paybill carries four fields, all optional on `POST` and
`PUT/PATCH`:

| Field | Rule |
|---|---|
| `has_integration` | boolean |
| `integration_account_number` | string, up to 64; **required** when `has_integration` is true |
| `narration_delimiter` | up to 5 characters, no digits; defaults to `#` |
| `narration_field` | `id` or `lease_id`; **required** when `has_integration` is true |

Sending `has_integration=false` nulls the other three. Validation errors are keyed by field (`422`).
The resource adds `has_integration`, `integration_account_number`, `narration_delimiter`,
`narration_field` and `narration_field_label` (`"Invoice Number"` or `"Lease ID"`).

For a collection account with `has_integration`, the invoice's `mobile_money` row prints
`<integration_account_number><narration_delimiter><invoice id or lease_id>` (for example
`7770001#481`) as the account number, and incoming [bank payments](finance/bank-payments.md) are
matched on that reference.

#### Editing the account number and owner

On `PUT/PATCH`, `account_number` and the owner (`type`, `user_group_id`, `user_id`) can be changed
(`update-bank-account`). **On update, only what is sent changes:** leave a field out and it stays
as it is. That holds for `currency_id`, `alias` and `status` too, which until 2026-11-18 were
cleared (currency, alias) or reset to `active` (status) by an edit that left them out. Leaving `type`
out keeps a landlord's or supplier's account theirs; it does not fall back to `system`.

| Field | Rule on update |
|---|---|
| `account_number` | A **new** number needs `account_number_confirmation` with the same value, and must not belong to another account. Sending the number the account already has changes nothing and needs no confirmation |
| `type` | `system` (the company's own) or `user` (a landlord's or supplier's) |
| `user_id`, `user_group_id` | Required when `type` is `user`. On an account that is already `user`, sending them alone hands it to another owner |

Moving an account to `system` clears `user_id` and puts it in the staff group. The account keeps
its cashbook, transfers and vouchers whoever owns it; vouchers already raised keep the payee they
were raised to. Every change is in the account's audit trail.

422 messages: `account_number` ("Type the new account number again to confirm it." or "Another bank
account already has this account number."), `user_id` ("Select who owns this bank account."),
`user_group_id` ("Select whether the owner is a landlord or a supplier.").

On the edit form:

- **Account number:** when it is changed, ask for it a second time, as on create, and **block
  pasting** into the confirmation field.
- **Submit:** ask the user to confirm they want to edit the bank account before sending.

#### Default bank account (`is_default`)

Every account carries `is_default` (boolean). There is at most one default per **owner and user
group**:

| Account | Its default scope |
|---|---|
| A landlord's or supplier's (`type: "user"`) | The same `user_id` **and** `user_group_id`. A user who is both a landlord and a supplier has one default as landlord and another as supplier |
| The company's own (`type: "system"`) | The company's own accounts |

`POST /finance/banks/accounts/{account}/set-default` (no body, `update-bank-account` or the
account's creator) makes the account the default of its scope and unsets the one that was. It
returns `{ "message": "Default bank account set successfully.", "bank_account": {…} }`. Setting the
account that is already the default changes nothing. **422** on `account` when the account is not
active ("Only an active bank account can be the default."), which covers a `pending` account; a
`rejected` account answers **403**.

The default also moves on its own:

- **Create:** a new active account is the default when its scope has none yet.
- **Deactivate or delete the default:** it stops being the default, and the oldest remaining active
  account of the scope takes over (none if there is none).
- **Owner change:** an account moved to a scope that already has a default stops being the default;
  the scope it left gets its oldest active account as the default.

Reading a user's default for a group (`BankAccount::defaultFor($userId, $userGroupId)`): the user's
default in that group, else whichever account is the user's default in any group, else none. So a
landlord who is also a supplier but holds one account gets it as both.

Existing installs: the `2026_12_01_120000_add_is_default_to_bank_accounts` migration marks the
oldest active account of every scope as its default.

On the bank accounts list, show a **Default** badge on default rows and a **Set as default** row
action on active, non-default rows (hidden without `permissions.update`); the account page shows the
same badge and action.

The response embeds the selected `currency` (`id`, `name`, `code`) and the linked methods under `payment_methods`. Each `payment_methods` item has:

| Field | Type | Notes |
|---|---|---|
| `id` | integer | The link (pivot) row id in `bank_account_payment_methods` |
| `payment_method_id` | integer | The payment method id |
| `payment_method` | object | `{ id, name, code, has_cancellation_fee }` |
| `cancellation_fee` | decimal\|null | Per-account cancellation fee for this method |
| `notes` | string\|null | Per-account notes for this method |

### Expense Categories

Expense categories endpoints:

- `GET /finance/expense-categories`
- `POST /finance/expense-categories`
- `GET /finance/expense-categories/{category}`
- `PUT/PATCH /finance/expense-categories/{category}`
- `DELETE /finance/expense-categories/{category}`

Expense categories list query support:

- Filters:
  - `filter[search]` — free text over name and description (comma-separated values match any; a multi-word value must match every word)
  - `filter[id]`, `filter[name]`, `filter[description]`, `filter[created_at]`
- Sort:
  - `sort=id,name,created_at`
- Include:
  - `include=expenseTypes`

Expense category create/update payload:

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `name` | Yes | string | Expense category name |
| `description` | No | string/null | Optional |

Response envelope for create/update/delete:

- Wrapped in `DataResource`.
- Payload key: `category`

### Expense Types and Sub-Types

Expense types endpoints:

- `GET /finance/expense-types`
- `POST /finance/expense-types`
- `GET /finance/expense-types/{type}`
- `PUT/PATCH /finance/expense-types/{type}`
- `DELETE /finance/expense-types/{type}`

Expense sub-types endpoints:

- `GET /finance/expense-types/{type}/sub-types`
- `POST /finance/expense-types/{type}/sub-types`
- `GET /finance/expense-types/{type}/sub-types/{subType}`
- `PUT/PATCH /finance/expense-types/{type}/sub-types/{subType}`
- `DELETE /finance/expense-types/{type}/sub-types/{subType}`

Notes:

- Expense sub-type routes are nested under an expense type.
- A sub-type must belong to the provided `{type}`; otherwise API returns `404`.

Expense types list query support:

- Filters:
  - `filter[search]` — free text over name, description and expense category name (comma-separated values match any; a multi-word value must match every word)
  - `filter[id]`, `filter[name]`, `filter[description]`, `filter[expense_category_id]`
  - `filter[is_procurable]`, `filter[can_have_default_vendor]`, `filter[can_have_preferred_vendor]`, `filter[created_at]`
- Include:
  - `include=expenseSubTypes`

Expense sub-types list (`GET /finance/expense-types/{type}/sub-types`) accepts the same filters except `filter[expense_category_id]`; its `filter[search]` matches name, description and the parent expense type name.

Expense type create/update payload:

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `name` | Yes | string | Expense type name |
| `description` | No | string/null | Optional |
| `expense_category_id` | Yes | integer | Must exist in `expense_categories.id`. |
| `is_procurable` | No | boolean | Optional |
| `can_have_default_vendor` | No | boolean | Optional |
| `can_have_preferred_vendor` | No | boolean | Optional |

Expense sub-type create/update payload:

| Field | Required | Type | Allowed Values / Notes |
|---|---|---|---|
| `name` | Yes | string | Expense sub-type name |
| `description` | No | string/null | Optional |
| `is_procurable` | No | boolean | Optional. If omitted on create, DB default applies (`true`). |
| `can_have_default_vendor` | No | boolean | Optional. If omitted on create, DB default applies (`true`). |
| `can_have_preferred_vendor` | No | boolean | Optional. If omitted on create, DB default applies (`true`). |
| `default_vendor_id` | No | integer/null | The sub-category's company-wide default supplier. Must be a user in the vendor group who is not terminated, else **422**. `null` clears it; leaving the field out keeps the current one. Used only while `can_have_default_vendor` is `true`; a property's own default (the supplier's prequalification with `is_default_in_facility_id`) wins over it, and an inactive supplier is skipped when a request is sent out. |
| `default_vendor_excluded_facility_ids` | No | array of integers/null | Properties where the company-wide default supplier does not apply: a work request there skips the preliminary stage unless the property has its own default. Each id must be a property of the company that is not deleted, with no repeats, else **422**. `null` or `[]` clears the list; leaving the field out keeps the current one. |

Expense sub-type responses carry `default_vendor_id`, `defaultVendor` (a user: `id`, `name`, `email`, or `null` when none is set) and `default_vendor_excluded_facility_ids` (sorted property ids, `[]` when none). The list, show, create and update responses always load it; `include=defaultVendor` is accepted on the list as well. The list also accepts `filter[default_vendor_id]` (exact) and `include=expenseType`.

Bulk default suppliers: `php artisan procurement:set-default-vendors 244=12,13,14 251=type:18 [--except=152 ...] [--dry-run]`
gives each listed vendor (left of `=`) as the default supplier of the listed sub types (right of `=`),
setting `default_vendor_id` and `can_have_default_vendor=true` on each. An item written
`type:<expense_type_id>` stands for every live sub type of that expense type. `--except=<facility_id>`
(repeatable) names the properties where the default does not apply and replaces
`default_vendor_excluded_facility_ids` on every sub type written in the run; without it the lists are
left as they are. The vendor must exist, be active and be in the vendor group; every sub type and
expense type must exist (an expense type must have live sub types); every excluded property must
exist and belong to the company of all the sub types in the run; otherwise nothing is changed. A sub
type given to two vendors is refused. It warns, and still sets the default, when the vendor is not
prequalified on any sub type of the sub type's company. The run is one transaction, prints a table
of what changed (the Except column shows the resulting list), and changes nothing when run again
with the same arguments; `--dry-run` only reports.

Example: one supplier as the default for every Repairs & Maintenance sub type on every property but
one: `php artisan procurement:set-default-vendors 224=type:18 --except=152`.

Response envelope for create/update/delete:

- Wrapped in `DataResource`.
- Expense type key: `type`
- Expense sub-type key: `sub_type`

## Budget Settings

UI placement:

- `SettingsPage > Finance > Budget Tab`

These are standard PM general settings (group `budget`). They share the same controller, routes and `SettingResource` as every other general setting — there is no dedicated budget settings endpoint. Read and persist them exactly like the Finance/Procurement general settings above.

> **These are company-wide defaults.** Each property can override any of these eight
> keys for itself; a property with no override inherits the value set here. The
> per-property equivalents live at
> [Property Budget Settings](facilities/budget-settings.md), and reuse this exact
> layout, `type`/`options` metadata and dependency rules.

Endpoints (shared):

- `GET /general`
- `PATCH /general/{setting}`

How to fetch budget settings:

- Use `filter[group]=budget`
- Example: `GET /general?filter[group]=budget`

Saving:

- One `PATCH /general/{setting}` per changed setting, body `{ "value": <scalar|null> }`.
- The "Save" button on the sketch should issue a PATCH for each field the user changed (there is no bulk-save endpoint).
- `value` is always stored/returned as a string (e.g. `"annually"`, `"90"`, `"10"`).

Seeded Budget settings:

| Key | Default | Type | Options | Dependency | Description |
|---|---|---|---|---|---|
| `facility_budget_cycle` | `annually` | `select` | static: `monthly`, `quarterly`, `semi_annually`, `annually` | none | How often a budget is prepared and the period each budget covers. |
| `residential_units_income_estimate` | `90` | `number` | `null` | none | Assumed % occupancy for residential units; multiplied by indicative rents to project budgeted income. |
| `commercial_units_income_estimate` | `85` | `number` | `null` | none | Assumed % occupancy for commercial units; multiplied by indicative rents to project budgeted income. |
| `expenditure_budget_derivative` | `same_as_last_cycle` | `select` | static: `same_as_last_cycle`, `add_or_less`, `average` | none | How budgeted expenditure is derived from historical spend. |
| `expenditure_budget_derivative_operation` | `add` | `select` | static: `add`, `less` | `expenditure_budget_derivative=add_or_less` | Whether the adjustment % is added to or subtracted from the last cycle. |
| `expenditure_budget_derivative_operation_amount` | `10` | `number` | `null` | `expenditure_budget_derivative=add_or_less` | The adjustment percentage applied to the last cycle's expenditure. |
| `expenditure_budget_derivative_average_periods` | `5` | `number` | `null` | `expenditure_budget_derivative=average` | Number of previous cycles to average when deriving the budget. |
| `budget_at_risk_threshold_percent` | `10` | `number` | `null` | none | Tolerance band (%) before a budget is flagged "at risk"; applies to both over-spend on expenses and under-collection on income, measured against the period-prorated budget. |

UI mapping (matches the layout sketch):

- **Budgeting Cycle** → `facility_budget_cycle` (dropdown).
- **Income Budget Estimate at** (two `% occupancy` inputs):
  - Commercial Units → `commercial_units_income_estimate`
  - Residential Units → `residential_units_income_estimate`
- **Expenditure Budget** (single-choice radio group bound to `expenditure_budget_derivative`):
  - `same_as_last_cycle` — "Same as last period". No extra inputs.
  - `add_or_less` — "Add / less X% from last period". Reveals the operation dropdown (`expenditure_budget_derivative_operation`) and the percentage input (`expenditure_budget_derivative_operation_amount`).
  - `average` — "Average last periods". Reveals the periods input (`expenditure_budget_derivative_average_periods`), labelled in years/cycles.
- **At-Risk Threshold (%)** → `budget_at_risk_threshold_percent` (number). The allowed variance before the `budgets:monitor` job flags a budget as at-risk.

Dependency behavior (same rule as all general settings):

- Only show/enable a dependent field when its `dependency_key` setting currently equals its `dependency_value`. The three `expenditure_budget_derivative_*` fields are mutually exclusive in this way, driven by the radio selection.
- When the user switches the radio choice, hide the now-irrelevant dependent inputs. Persist them only when their controlling option is selected.

Per-property overrides:

- The same eight fields can be set on an individual property under
  `Property > Budget Settings`. See
  [Property Budget Settings](facilities/budget-settings.md) — it uses a single
  `PUT` with a partial payload rather than one `PATCH` per field, and each field
  can be cleared back to the company default by sending `null`.

## Ticket Settings

UI placement:

- `SettingsPage > Group Tab (Tickets) > Categories Tab`

Categories are created, edited, activated and deactivated at
`/settings/tickets/categories`. See
[Ticket Categories Settings API](settings/ticket-categories.md) - a category in use is
**deactivated**, never deleted, and the pickers drop a deactivated one on their own.

## Errors

Use shared behavior in `docs/frontend/app/README.md`:

- Render `4xx` messages and validation details.
- Show generic fallback for `5xx`.
