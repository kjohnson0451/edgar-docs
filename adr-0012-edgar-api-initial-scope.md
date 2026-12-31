# ADR-0012: edgar-api Initial Scope

## Status
Accepted.

## Context
`edgar-api` is the only service meant to be called from outside the cluster.
It needs a small first version that proves the whole pipeline works, from an
SEC filing to a response a client can use.

It can only return what `edgar-parser` extracts, which is Form 4 issuers,
reporting owners, and non-derivative transactions (ADR-0006).

## Decision
**Endpoints:**

| Endpoint | Returns |
|---|---|
| `GET /api/v1/filings` | A page of filings, newest `filed_at` first, without transactions |
| `GET /api/v1/filings/{accession_number}` | One filing with its owners and transactions |
| `GET /healthz` | 200 if the process is up. Doesn't check `edgar-store`. |
| `GET /readyz` | 200 if `edgar-store` is reachable, otherwise 503 |

The list accepts these filters: `issuer_cik`, `trading_symbol`, `owner_cik`,
`filed_from`, and `filed_to`. It pages with `limit` and `offset`.

The filing endpoints require authentication (ADR-0013). The health endpoints
don't, because Kubernetes probes call them.

**Responses:**
- Shares and prices are JSON strings, not numbers, so clients don't round
  them (ADR-0006 keeps them as `Decimal`).
- A missing price is `null`, never 0.
- 400 for an invalid parameter, 401 for a missing or invalid API key, 404 for
  an unknown filing, and 503 when `edgar-store` is unavailable.

**Who does what:** `edgar-store` implements the filing endpoints, including
their filters and errors. `edgar-api` checks keys and forwards requests
(ADR-0011). An OpenAPI 3.1 file in the `edgar-store` repo describes them.

**Out of scope for now:**
- Anything that writes data.
- Raw XML, and filings that are `pending` or `rejected` (ADR-0010).
- Searching transactions across filings.
- Summaries from `edgar-summarizer`.

## Alternatives considered
- **Start with a transaction search**, such as recent purchases by symbol.
  More useful to a client, but it depends on choices about amendments and
  transaction codes that haven't been made (ADR-0006).
- **One endpoint that returns full filings.** Simpler, but list responses
  get large when filings have many transactions.
- **GraphQL.** Flexible, but more machinery than two read endpoints need.

## Consequences
- The filing endpoints can't return real data until `edgar-store` and
  Postgres exist. The health endpoints and authentication can be built first.
- While `edgar-store` is down, `edgar-api` pods leave the Service, so clients
  may get a connection error instead of a 503. The pods aren't restarted,
  because restarting them wouldn't help.
- `offset` paging can skip or repeat a filing if new ones arrive between
  requests.

## Revisit if
- Clients need to search transactions directly.
