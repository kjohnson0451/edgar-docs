# ADR-0005: Retain Raw Filing XML
 
## Status
Accepted.
 
## Context
`edgar-parser` starts deliberately narrow: Form 4 non-derivative
transactions only. Derivative transactions, footnotes, and 4/A handling
come later.
 
Without the raw XML, each of those additions would mean re-fetching every
past filing from SEC under its fair-access rate limit. Having the source
document on hand also makes it easy to check parsed output against it.
 
## Decision
- `edgar-parser` forwards `raw_xml` unchanged alongside the parsed data,
  in the parser-to-store payload.
- `edgar-store` keeps raw XML in its own table, keyed by
  `accession_number`, along with `form_type`, `filed_at`, and
  `fetched_at`. Raw XML stays out of the parsed tables, so normal queries
  don't read large text columns.
- Re-parsing means reading raw rows, running the newer parser, and
  rewriting the parsed rows. That's safe because writes are idempotent
  (ADR-0003). This ADR doesn't decide what runs a re-parse.
 
## Consequences
- Storage grows with every filing. Form 4 XML is small, so this is cheap
  for now.
- Only filings that reach `edgar-store` are kept. Filings the parser
  rejects with 422 (ADR-0004) are not retained and would need re-fetching.
 
## Revisit if
- 422 rejections become common enough that losing their raw XML matters.
- Larger filing types (for example, 10-Q bodies) make Postgres the wrong
  place for raw documents. Object storage with a pointer in Postgres is
  the usual next step.
