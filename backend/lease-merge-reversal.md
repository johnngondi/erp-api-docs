# Reversing a completed lease merge

Two console commands that undo completed lease merges (PROP-317). They have no endpoint. The app
can only reject a merge while it waits for approval; once it completes, the merged leases are
deleted and everything on them has been moved onto the host. These commands bring the merged leases
back under their old ids and move their rows back.

A completed merge does not record where each row came from, so the reversal needs the database as it
was **before** the merge: a dump taken before it ran. Production cannot read that dump, so the work
is split:

1. **Export**, on a machine with the pre-merge dump loaded into its own database next to a copy of
   production taken after the merge: work out which lease every moved row belonged to, and write a
   JSON manifest.
2. **Apply**, on the server: read the manifest, check every row is still where the merge left it,
   and put it all back. It reports only, unless `--apply` is passed.

```bash
# locally: the post-merge production copy is the app's database; the pre-merge dump is loaded into
# its own database, with its CREATE DATABASE and USE lines removed so it cannot overwrite the copy
mysql -e 'CREATE DATABASE propx_premerge'
sed -e '/^CREATE DATABASE /d' -e '/^USE `/d' forge-before-merge.sql | mysql propx_premerge

php artisan leases:export-merge-reversal 1 2 --premerge-database=propx_premerge \
    --output=storage/app/lease-merge-reversal.json

scp storage/app/lease-merge-reversal.json forge@server:/home/forge/erp/storage/app/

# on the server (the migration adds the `reversed` status)
php artisan migrate --force
php artisan leases:reverse-merge storage/app/lease-merge-reversal.json
php artisan leases:reverse-merge storage/app/lease-merge-reversal.json --apply
```

## What a merge changed

`CompleteLeaseMergeAction`, for each merged lease:

- moved every row naming it onto the host: `lease_id` on `lease_items`, `facility_invoices`,
  `facility_credit_notes`, `facility_bills`, `lease_billings`, `lease_collections`,
  `lease_deposits`, `lease_opening_balances`, `tenant_statements`, `tenant_exit_notices`,
  `tenant_exit_notice_items` and `lease_applications`; `loos.promoted_lease_id` and a lease
  `loo_preparation`; lease `uploads`; the two `facility_spaces` occupancy columns; lease
  `message_deliveries` and `notifications` (whose `data` was rewritten to the host's id and link);
  and `lease_utility_meter`, **deleting** the pivot row of a meter the host already read;
- **deleted** its escalations;
- **deleted** the lease itself (a hard delete);
- set the host's `utility_billed_at` (kept only when every lease was billed that month).

The moves are raw updates, so the activity log has no record of them. The lease and escalation
deletions went through Eloquent, so the log holds each one's last values.

## Export

`leases:export-merge-reversal {merges*} {--premerge-database=propx_premerge} {--output=}`

The merges must share one host and be `completed`. Reverse every completed merge into a host
together: a later merge's sources were moved onto a host that already held the earlier ones.

The pre-merge database is read through a connection built at runtime from the app's own (same host
and credentials, `--premerge-database` as the schema). Its newest `activity_log` row is taken as the
moment the dump was made.

**Which lease a row belonged to**, for every row the host holds now in each of the places listed
above, in this order:

1. the row's column as the activity log last recorded it between the dump and the first merge
   (a row created or moved by Eloquent after the dump, such as the month's invoices);
2. otherwise the column in the pre-merge database;
3. otherwise **unresolved**: listed in the manifest and left on the host.

A row whose owner was one of the merged leases is moved back to it. A row the host already had stays.
A row created on the host after the first merge started was never moved and is not looked at.

**The leases** are rebuilt from the pre-merge row, overlaid with the values the activity log
recorded when the lease was deleted, which are its last values. A lease created after the dump has
only the log. The log stores dates in UTC ISO form; they are written back in the app's timezone.
**Escalations** are rebuilt the same way from their deletion records. **Meter pivot rows** the merge
deleted are taken from the pre-merge database. A moved **notification** gets its pre-merge `data`
back.

The **host** gets back the term and billing it had before the first merge (that merge's
`host_snapshot`) and its `utility_billed_at` as the log or the pre-merge database last had it. A
pre-merge stamp from a month before the merge counts as cleared: `leases:reset-utility-billing`
clears every stamp on the 1st with a raw update the log never sees.

The manifest's `unresolved` rows are worth reading before applying. For the 2 Dec 2026 merges into
lease 8527 there was one: the meter link of a water meter (2525) created on 8527 while the first
merge waited for approval. It was never on a merged lease, so it rightly stays.

The command prints, per table, how many rows go back to which lease and how many stay, then the
unresolved rows. Without `--output`, the manifest goes to
`storage/app/lease-merge-reversal-{host}-{timestamp}.json`.

## Apply

`leases:reverse-merge {manifest} {--apply}`

Checks, and refuses to apply when any fails:

- every merge in the manifest exists, belongs to the manifest's host and is still `completed`;
- no lease to restore exists already (the ids are free);
- every row to move back still names the host, in the column the manifest gives. A row someone has
  moved since is a conflict.

The report lists the leases to restore, the rows to move back per table, the conflicts, the
unresolved rows (they stay on the host) and the host's fields that change.

With `--apply`, in one transaction: the leases, escalations and meter pivot rows are inserted with
their old ids, the rows are moved back, the host's fields are restored, and each merge is marked
`reversed` with `reversed_at`. The leases are inserted directly, so no lease created or approval
events fire and nobody is notified. After the commit, each restored lease's spaces and the host's are
re-synced (`SyncFacilitySpaceStatusAction`). Running it again refuses: the merges are no longer
`completed`.

The merged leases' activity log, approval chains, pending tasks and alerts were never moved, so they
belong to the restored leases again as soon as the ids exist.

## What is not put back

- A notification's wording, which was left as sent.
- Anything done on the host after the merge that concerns a merged lease's space or money, such as a
  receipt allocated to a moved invoice: the invoice goes back with its allocations, but a new
  invoice raised on the host for a merged lease's space stays on the host. Read the host's ledger
  after the reversal.
- Meters billed on the host after the merge: the readings stay billed, and their utility invoice
  stays on the host.

## Status

`lease_merges.status` gains `reversed`, and `lease_merges.reversed_at` records when. A host's lease
page leaves reversed merges out of `merge`.
