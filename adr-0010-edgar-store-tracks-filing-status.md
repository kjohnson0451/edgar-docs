# ADR-0010: edgar-store Tracks Filing Status

## Status
Accepted. Amends ADR-0003 (adds status tracking to `edgar-store`). Not built
yet: it needs Postgres and `edgar-store` first.

## Context
`edgar-fetcher` keeps the set of filings it has seen in memory. That has
three problems:
- A restart clears it, so filings are published again.
- Failed filings are only retried while their index date is inside the
  lookback window (ADR-0009).
- Filings rejected with 422 are visible only in logs (ADR-0004).

A database table fixes all three. The question is who owns it, since
`edgar-store` is the only component that writes to Postgres (ADR-0003).

## Decision
`edgar-store` owns a table with one row per filing:

| Column | Purpose |
|---|---|
| `accession_number` | Primary key |
| `index_date` | The daily index the filing was found in |
| `path` | The filing's path from the index, so it can be downloaded again |
| `status` | `pending`, `stored`, or `rejected` |
| `reason` | Why the filing was rejected |
| `updated_at` | When the row last changed |

Each `edgar-fetcher` poll does two jobs:
1. **Discover.** Read the index files in the lookback window and send the
   filings found to `edgar-store`, which adds new ones as `pending` and
   ignores ones it already has.
2. **Deliver.** Ask `edgar-store` for `pending` filings, download each one,
   and send it to `edgar-parser`.

Status changes:
- **`stored`:** set by `edgar-store` in the same transaction that saves the
  parsed filing.
- **`rejected`:** set when `edgar-parser` returns 422 and `edgar-fetcher`
  reports it to `edgar-store` with the reason.
- **Any other failure:** the filing stays `pending` and is retried on the
  next poll (ADR-0007).

If `edgar-store` can't be reached, `edgar-fetcher` skips the poll and tries
again next time.

The payloads between `edgar-fetcher` and `edgar-store` are schemas in
`edgar-schemas` (ADR-0002).

## Alternatives considered
- **`edgar-fetcher` gets its own database.** It could find filings while
  `edgar-store` is down, but couldn't deliver them, since `edgar-parser`
  returns 503 in that case. It would also add a second set of credentials
  and migrations, and the two databases could disagree after a crash.
- **Keep the seen set in memory.** No extra work, but all three problems
  above remain.

## Consequences
- `edgar-store` has two jobs: storing filings and tracking their progress.
- `edgar-fetcher` now depends on `edgar-store` directly, not only through
  `edgar-parser`.
- Retries no longer depend on the lookback window. The window still covers
  late index files and `edgar-fetcher` downtime.
- Rejected filings can be queried and retried when the parser's scope
  widens (ADR-0006).
- A filing that always fails without a 422 stays `pending` and is retried
  every poll. Old `pending` rows are the sign to look for.
- The single-replica cap stays (ADR-0008). The rate limiter is still in
  memory, and two replicas could pick up the same `pending` filing.

## Revisit if
- A queue is introduced. It could take over delivery and retries, leaving
  this table as a record of status.
