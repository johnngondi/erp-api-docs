# Payment Voucher Release Date, Bulk Release and Backdate

A payment voucher can be released on a chosen date, several vouchers can be released in one request,
and a released voucher can be moved to another date.

Base prefix: `/api/v1/app/{company}`

| Method | URI | Name |
|---|---|---|
| `PATCH` | `.../property-management/finance/payment-vouchers/{paymentVoucher}/release` | `app.property-management.finance.payment-vouchers.` (existing) |
| `PATCH` | `.../property-management/finance/payment-vouchers/bulk-release` | `app.property-management.finance.payment-vouchers.bulk-release` |
| `PATCH` | `.../property-management/finance/payment-vouchers/{paymentVoucher}/backdate` | `app.property-management.finance.payment-vouchers.backdate` |

`bulk-release` is registered before the `{paymentVoucher}` routes, or it would be bound as a voucher id.

## Release with a date

Permission: `release-facility-payment-voucher` (`release` policy ability).

```json
{ "release_date": "2026-12-01" }
```

| Field | Required | Type | Rules |
|---|---|---|---|
| `release_date` | No | date (`Y-m-d`) | Any date. Defaults to today. |

The date sets `released_at`, `paid_at`, the cashbook credit (`transaction_at` and `created_at`) and the
vendor statement lines. The time of day is the current time.

## Bulk release

```json
{ "voucher_ids": [12, 13, 14], "release_date": "2026-12-01" }
```

| Field | Required | Type | Rules |
|---|---|---|---|
| `voucher_ids` | Yes | int[] | At least one. Duplicates are ignored. |
| `release_date` | No | date (`Y-m-d`) | Same as a single release. |

All or none, in one transaction: a voucher that cannot be released (for example one that is not
`pending`) answers `422` and nothing is released. Ids that do not exist answer `422` on `voucher_ids`.
`release-facility-payment-voucher` is checked for every voucher (`403`).

Response: `{ message, released, payment_vouchers[] }`.

## Backdate

Permission: `backdate-facility-payment-voucher` (`FacilityPaymentVoucherPolicy::backdate`), exposed on
each record as `permissions.backdate`. Run `NewPermissionsSeeder` on existing installs.

```json
{ "new_release_date": "2026-11-20" }
```

| Field | Required | Type | Rules |
|---|---|---|---|
| `new_release_date` | Yes | date (`Y-m-d`) | |

| Rule | Result |
|---|---|
| Voucher is pending, a bank transfer's voucher, or the user lacks the permission | `403` |
| Any cashbook row of the voucher is matched in bank reconciliation | `422` on `status` |

The time of day is kept. What moves: `released_at`, `paid_at`, the cashbook rows (`transaction_at`,
`created_at`), the vendor statement lines and the liability-bill withholding settlement lines.

Response: `{ message, payment_voucher }`.
