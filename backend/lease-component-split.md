# Splitting a lease component into its own lease

A console command, with no endpoint. It moves one lease component (for example Water) off every lease
in a property and onto a new lease of its own, so each part can be billed and paid separately. It
was written for Richland Pointe (property 199). There, Service Charge is the home owner's and Water
is the occupant's, but both were on one lease. Payments and opening credits therefore crossed from
one component to the other.

```bash
php artisan leases:split-component 199 --component=7                    # report only
php artisan leases:split-component 199 --component=7 --lease=8531       # one lease, report only
php artisan leases:split-component 199 --component=7 --apply
```

| Option | Meaning |
|---|---|
| `facility` | The property whose leases are split. |
| `--component=` | The lease component to move to a new lease. Required. |
| `--lease=*` | Only these leases. Repeatable. Omit it to split every lease in the property. |
| `--apply` | Make the changes. Without it the command only reports. |

Each unit gets its own new lease. A lease that holds the component on more than one unit is refused,
because its invoices would have to be divided between several new leases. On property 199 every
lease covers exactly one unit.

Only `active` and `suspended` leases are considered. A lease is split only when it holds the
component **and** at least one other component. A lease that has already been split holds only one
of the two, so running the command again skips it.

## The new lease

- The original lease keeps its id and every other component.
- The new lease is a copy of the original: same tenant (`user_id`), property, term, billing cycle,
  `next_due_at`, currency, tax and `utility_billed_at`. Its description is the original's followed
  by ` - {component name}`.
- The new lease is inserted quietly. It does not start an approval and it notifies nobody.
- Each lease item that holds the component gets a twin on the new lease, for the same space. The
  component's `lease_item_components` row moves to the twin. It keeps its id, so the following
  rows, which all point at that id, follow it without being rewritten:
  - invoice lines;
  - receipt component splits;
  - lease collections.
- Space occupancy is driven by the rent and service-charge flags, so it stays with the original
  lease.

## What moves

| Row | Moves when |
|---|---|
| `facility_invoices` | Every line is the component. |
| `facility_credit_notes` | Every line is the component. |
| `lease_opening_balances` | `lease_component_id` is the component. |
| `lease_billings` | `lease_component_id` is the component. |
| `lease_escalations` | `lease_component_id` is the component. |
| `lease_collections` | `lease_item_component_id` is the moved component row. |
| `tenant_statements` invoice and credit note lines | The document moved. |
| `tenant_statements` receipt lines | Every direct (not carried) allocation of that receipt to this lease is on a moved invoice. |
| `lease_utility_meter` | The meter's `utility_id` is the component. |

Receipts stay where they are. A receipt names a property, not a lease, and its allocations follow
their invoices. Deposits, exit notices, bills, LOOs, uploads, approvals, notifications and the
activity log stay on the original lease.

### Mixed invoices

An invoice with lines of both kinds is split in place:
- A new invoice is created with the same header and dates. It gets its own public link and is not
  sent to anyone.
- The component's lines move to the new invoice, and both invoices' `amount`, `tax`, `total` and
  `balance` are recomputed.
- The invoice's `lease_billings` rows for the component move with those lines.
- Its statement line is split in two the same way.

This is allowed only on an invoice that is `unpaid` and has no receipt allocations, no credit note
applications and no ETR signature. Any other mixed invoice refuses its lease (see below).

### Mixed credit notes

An opening balance brought forward for both components at once gives one credit note with lines of
both kinds. On property 199 there are two, CN #213558 and #213620, each with 10,000 of SC and 200 of
water. Such a credit note is split in place too:
- a new credit note takes the component's lines, lease billings and opening balance rows, and its
  share of the statement line;
- what the original already spent is shared out. The new note takes over existing applications up
  to its own total: applications to invoices of the component first, oldest first, then any others.
  An application is cut in two where needed.
- each note's `paid`, `balance` and status are recomputed from the applications it then holds.

An application the new note took on an invoice of the other kind crosses, and is unapplied along
with the rest (below). This is allowed only on a processed credit note (`unapplied`,
`partially applied` or `applied`) with no ETR signature, whose statement is a single credit line.

## Untangling money that crossed components

Payments and credits on one lease were drawn across components oldest-first, so some money paid for
the other component. Each piece of money goes back to the component it came from. Then each lease
settles its own invoices again.

1. **Carried overpayment.** `ApplyLeaseOverpaymentAction` moves the overpaid part of an invoice's
   receipt allocation onto a later invoice of the lease. Some carries go from a component invoice to
   an invoice of the other kind, or the reverse. For each of those:
   - the carried allocation is cancelled and its amount is added back to the allocation it came
     from (as in `ReturnCarriedOverpaymentAction`);
   - the source invoice is overpaid again by that amount;
   - the invoice the money was carried to reopens by the same amount.

   A carry whose origin allocation or source invoice is missing, cancelled or rejected refuses the
   lease. So does an allocation that was carried on again from a crossing carry.
2. **Credit note applications.** A credit note of one kind applied to an invoice of the other kind
   is unapplied:
   - the credit note's `paid` and `balance` are restored (as in `ReturnInvoiceCreditAction`);
   - the application row is deleted;
   - the invoice reopens by that amount.

   A credit note links to the first invoice it paid (`invoice_id`). If that invoice is of the other
   kind, the link moves to the first invoice of its own kind it still pays, or is cleared. An
   invoice whose `reversal_credit_note_id` is the unapplied credit note loses that link. An
   application from a cancelled credit note refuses the lease.
3. **Rows move** to the new lease, as above.
4. **Place the returned money again.** Only money returned in steps 1 and 2 is placed again, and
   only on open invoices of its own lease, oldest first. Overpayment goes first, then credit, the
   same order `ProcessInvoiceAction` uses.
   - Each source invoice carries on no more than was returned to it, by the same allocation moves
     as `ApplyLeaseOverpaymentAction`.
   - Each credit note is drawn down by no more than was returned to it, as
     `ApplyLeaseCreditNotesAction` does.

   Whatever finds no open invoice stays on the lease as overpayment or credit. Overpayment or credit
   that was already waiting on the lease before the split is left alone. On property 199, 47 SC
   leases hold 1,040,000 of overpayment that was never carried to their open SC invoices. Those
   amounts stay as they are, and carry on as later invoices post.

Only balances and allocations change. No receipt, lease collection or statement line is written for
the unwinding, just as none is written when money is carried or credit is applied.

## Checks

Each lease is split in its own transaction. The whole lease is rolled back and reported if any of
these fails:

- **The total owed is unchanged.** The ledger balance of a lease is the sum of the `balance` of its
  invoices and credit notes that are not cancelled or rejected (credit note balances are negative).
  After the split, the two leases' ledger balances must add up to the original's, within 0.01.
- **No money crosses after the split.** No live allocation is carried between the two leases, and
  no credit note pays an invoice on the other lease.
- **Statements add up.** The two leases' statement balances must add up to the original's.

The report gives one row per lease: the new lease id, the number of rows moved, the mixed invoices
split, the carries returned, the credit unapplied, what each lease re-settled, and each lease's
ledger and statement balance afterwards. Leases that were refused are listed with the reason. Every
other lease is still split.

Run it without `--apply` first. That run makes every change inside a transaction and then rolls it
back, so the report shows the real figures for each lease without changing anything.
