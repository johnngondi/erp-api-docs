# Expense and bill company backfill

A console command that gives a company to bills and expenses saved without one (`company_id`
NULL). The app lists bills and expenses only for the company in the URL, so a row without a company
is invisible. It is never shown, never paid through the app, and never deducted from a landlord's
remittance.

The rows came from posting a bill to the expense ledger. The expense took its company from the
`{company}` segment of the request URL only, not from the bill. A bill posted from anywhere else got
an expense with no company. That happened to the letting-fee bills posted on 22 Oct 2026 (`LF-…`),
and to the reversal of one of them, which copies the company of the expense it reverses. Since
2026-11-30 an expense posted from a bill (`PostBillToExpensesAction`) or from a bill credit note
(`CreateBillCreditNoteAction`) takes the bill's company.

It has no endpoint. Run it by hand on the server. It only reports unless `--apply` is passed.

```bash
php artisan finance:backfill-company
php artisan finance:backfill-company --apply
```

## Where the company comes from

| Table | Company taken from, in order |
|---|---|
| `facility_bills` | The bill's property (`facilities.company_id`) |
| `facility_expenses` | Its bill, then the expense it reverses, then its property |

A row none of these resolve is listed as unresolved and left as it is. Soft-deleted rows are
included, so a restored row is not hidden again.

Only `company_id` is written, and only on rows where it is still NULL. Running the command again
changes nothing.

## After running it

The expenses show up in the app straight away. A deductible one dated in a period that has already
been remitted now counts as an unremitted expense older than the next period, so the next
remittance has to account for it. On 2026-11-30 that was 9 unpaid letting fees on Jumuia Place,
HH Towers (Rent and Service Charge), Bandari Apartments Phase 2 and Bandari Plaza, all dated
22 Oct 2026.
