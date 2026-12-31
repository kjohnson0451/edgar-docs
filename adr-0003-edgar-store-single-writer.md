# ADR-0003: edgar-store as the Single Postgres Writer

## Status
Accepted. Amends ADR-0001 (adds a fifth tier). Amended by ADR-0010 and
ADR-0011.

## Context
`edgar-parser` turns raw Form 4 XML into structured data, and that data
needs to land in Postgres. Two options were considered:

- **The parser writes to Postgres directly.** Fewest moving parts, but the
  parser then holds database credentials and owns the table schema, and
  any later writer has to coordinate with it.
- **A separate storage service.** One more deployment and network hop, but
  the database gets exactly one owner.

## Decision
- Add a fifth tier, `edgar-store`, written in Go. It accepts parsed
  filings over HTTP from `edgar-parser` and writes them to Postgres.
- `edgar-store` is the only component that writes to Postgres. It owns the
  table schema and migrations.
- `edgar-parser` holds no database credentials. It sends parsed filings
  through a small store interface, an HTTP client today and a queue
  publisher later, in line with ADR-0001's transport separation.
- The parser-to-store payload is a schema in `edgar-schemas` (ADR-0002).
- Writes are idempotent, keyed on `accession_number`. Receiving a filing
  again replaces that filing's rows in one transaction. This matters
  because the fetcher's dedupe state is in memory and resets on restart,
  and queues typically deliver at least once.

**Why Go:** by ADR-0001's problem-shape rule, HTTP in and SQL out is an
I/O-shaped service, not a data-shaping one. It also matches `edgar-api`,
which will read from the same database. Python would have let the store
reuse the parser's Pydantic models, but the shared schema (ADR-0002)
removes most of that advantage, since both sides generate types from it.

## Consequences
- One more repo, image, Deployment, Service, and CI setup to maintain.
- One more network hop on the write path.
- `edgar-store` availability now affects `edgar-parser` responses. A store
  outage surfaces as a 503 from the parser (ADR-0004).
- Not decided here:
  - How Postgres itself is deployed (for example, a StatefulSet).
  - How `edgar-api` and `edgar-summarizer` read the data, whether directly
    from Postgres or through `edgar-store`.

## Revisit if
- `edgar-store` stays a thin pass-through with no logic of its own, and
  the extra hop isn't paying for itself.
