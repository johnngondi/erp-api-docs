# Lease opening balances: catch up with EPMAS

Two console commands that bring lease opening balances back in line with EPMAS's closing balance at
the cutover. They have no endpoint. The production server cannot reach the EPMAS database, so the
work is split:

1. **Export**, on a machine that has the EPMAS database: work out what each lease is missing and
   write it to a CSV.
2. **Apply**, on the server: read the CSV and raise the documents. It reports only, unless `--apply`
   is passed.

```bash
# where EPMAS is reachable
php artisan lease-opening-balances:export-epmas --all --output=storage/app/epmas-adjustments.csv
php artisan lease-opening-balances:export-epmas 5937 5955 6570

scp storage/app/epmas-adjustments.csv forge@server:/home/forge/erp/storage/app/

# on the server
php artisan lease-opening-balances:apply-epmas storage/app/epmas-adjustments.csv
php artisan lease-opening-balances:apply-epmas storage/app/epmas-adjustments.csv --apply
```

## Why balances drifted

The import ran early on 1 Oct 2026. It set each lease's opening balance to EPMAS's ledger at
30 Sep 2026, charge by charge: billed less collected, with collections that nobody allocated taken
off rent. After that, EPMAS kept changing for September:

- **Late receipts.** Payments dated in September were entered on 5 Oct. There were 161 of them,
  worth 25.87m in total. Lease 6570, for example, has 246,384 dated 25 Sep.
- **Edited payments.** Old payments were edited on 19 Nov to carry `unallocated` money, which
  lowers the balance. On lease 5937, a March 2025 payment gained 333,074.43.

The ERP's opening balance is therefore higher than EPMAS's closing balance by those amounts. None of
those September payments was receipted in the ERP.

## Export

`lease-opening-balances:export-epmas {leases?*} {--all} {--as-at=2026-09-30} {--imported-at=2026-10-01 06:00:00} {--include-unexplained} {--include-reallocations} {--output=}`

Only leases the import brought across (`leases.old_system_id = Tenant:{id}`) are considered. A lease
created in the ERP has no EPMAS ledger, and any id passed that is not imported is listed and left
out. For each lease (a lease's id is its EPMAS tenant id), it works out:

- **EPMAS position** at the end of `--as-at`, per charge, exactly as the import did. That is
  `tenant_billings − tenant_collections` per column, with `unallocated` taken off rent. The single
  `vat` figure is shared over the vatable charges (Rent, Service Charge, Parking, Signage, Promotion
  Fee, Excess Service Charge, Electricity) in proportion to their balances, rounded to the cent, with
  the remainder on the largest. When there is no vatable balance, VAT rides as a tax-only Rent line.
  Deposit, Water and Service never take VAT.
- **ERP position**: the lease's live (not deleted) `lease_opening_balances` rows, per component, net
  `amount` and tax (`billed_amount − amount`).

Every component where the two differ by a cent or more becomes one CSV row, holding the net and tax
difference.

VAT is shared again whenever one charge moves, so a charge that did not move can show a VAT-only
difference against the others. On lease 5937, rent dropped 333,074.43, and 606.21 of VAT would
otherwise shift from rent to service charge. Such a VAT-only difference is carried on the lease's
largest moving line instead. The lease's VAT still adds up, and the lease gets one document rather
than a small VAT invoice beside its credit note.

Each lease is tagged with why it moved:

| Reason | Meaning |
|---|---|
| `reallocated` | the lease's total moved by less than 1.00, and only money between charges moved. Old collections were re-entered in EPMAS under other columns (leases 6339, 6340 and 6364 on 18–19 Nov). Applying it would raise an invoice and a credit note of the same size (8.0m each on 6340). These are left out unless `--include-reallocations` is passed |
| `late receipt` | a collection dated on or before `--as-at` was created after `--imported-at` |
| `late billing` | a billing dated on or before `--as-at` was created after `--imported-at` |
| `edited payment` | a collection created before `--imported-at` was updated after it |
| `edited billing` | the same, for a billing |
| `unexplained` | none of the above. The ERP side was usually changed by hand after the import (for example leases 6392, 6459 and 8107). These rows are left out unless `--include-unexplained` is passed |

The command prints one line per lease (EPMAS, ERP, difference and reasons) and a total. Without
`--output`, the CSV goes to `storage/app/epmas-opening-balance-adjustments-{timestamp}.csv`.

Read the file before copying it to the server. Delete the rows of any lease you do not want changed.
A lease's rows must be kept or removed together.

### CSV columns

| Column | Meaning |
|---|---|
| `lease_id` | lease id (EPMAS tenant id) |
| `lease_component_id` | the component to adjust |
| `component` | the component's name, for reading |
| `amount` | net difference. Negative is a credit |
| `tax` | VAT difference |
| `as_at` | the date the documents carry (`opening_balance_at`) |
| `reasons` | the reasons above, separated by `;` |
| `epmas_balance` | the lease's EPMAS position, gross. The same on every row of the lease |
| `erp_balance` | the lease's live opening balances (`sum(billed_amount)`) when exported. The same on every row of the lease |
| `refs` | late or edited EPMAS collections as `ref=amount`, separated by `;` |

## Apply

`lease-opening-balances:apply-epmas {file} {--apply}`

It reads the CSV and groups it by lease. A lease is **skipped**, and listed with the reason, when:

- the lease does not exist
- its live opening balances on the server no longer add up to `erp_balance`. Someone changed them
  after the export, or the export ran against an older copy of the data
- it already carries an adjustment from this command (rows stamped
  `old_system_id = EpmasAdjustment:{lease}-{component}`), so running the file twice changes nothing
- a component has no matching lease item component on the lease
- one of its `refs` is already a receipt in the ERP: same facility, same transaction number and same
  amount, not cancelled. That payment would then be counted twice

For every other lease, in its own transaction:

1. The rows are saved as new opening balances through `CreateLeaseOpeningBalanceAction::executeMany()`,
   dated `as_at`. Rows in credit go on **one credit note**, and any rows owed go on one invoice. Both
   are titled `Opening balance adjustment as at 30 Sep 2026 – Rent, Service Charge` (the components
   on them).
2. The lease's open credit is applied to its open invoices, oldest first
   (`leases:apply-open-credit-notes --lease=`). Credit beyond what is owed stays on the lease.

A pending lease saves the rows only and bills them on approval, as any opening balance does.

The report shows each lease's live opening balance before and after, and a count of leases applied
and skipped.

## Afterwards

The lease's live opening balances add up to EPMAS's closing balance at 30 Sep 2026, and its
statement at the end of 30 Sep shows the same figure. Running `export-epmas` again for those leases
writes no rows. A lease whose VAT difference was carried on its largest line now shows as
`reallocated`: its total matches EPMAS, but VAT sits on different charges.

Rehearsed on a copy of the data on 29 Nov 2026, with EPMAS as of 19 Nov:

- 117 leases applied, with 117 credit notes totalling −13,297,667.44 and no invoices.
- Every lease's opening balances and its 30 Sep statement equal EPMAS.
- Open invoice balances on those leases dropped by 12.74m. The rest stayed on the leases as credit.
- A second run skipped all 117.
