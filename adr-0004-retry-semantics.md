# ADR-0004: Retry Semantics Between Services

## Status
Accepted. Amended by ADR-0007.

## Context
`edgar-fetcher` treats any response status of 300 or above as a failure.
It leaves the filing unmarked and tries again on its next poll cycle.

`edgar-parser` will meet filings it can't handle: unsupported form types,
malformed XML, missing required elements. Resending those unchanged will
never succeed. Under the current fetcher behavior, any error response
would make the fetcher retry them forever.

The same question applies to the parser-to-store hop (ADR-0003), and the
answer should carry over to a queue later.

## Decision
Every service-to-service call follows standard HTTP semantics:

| Response | Meaning | Caller does |
|---|---|---|
| 2xx | Done | Marks the item done |
| 4xx | Permanent: the request will never succeed as sent | Logs the reason, marks done, does not retry |
| 5xx, network error, timeout | Transient: may succeed later | Retries later |

`edgar-parser` responds as follows:

| Case | Status |
|---|---|
| Parsed and handed to `edgar-store` | 200 |
| Unsupported form type, or XML the parser can't handle | 422, with the reason in the body |
| Envelope fails schema validation | 422 (FastAPI's default) |
| `edgar-store` unavailable | 503 |
| Unexpected exception | 500 |

The parser returns 422 only for conditions it has explicitly classified,
raised as a specific exception type. Any other exception is a 500. A
parser bug is therefore retried, not silently dropped: once the bug is
fixed, the backlog clears on its own.

When a queue replaces HTTP, 4xx maps to "send to a dead-letter queue" and
5xx maps to "requeue".

## Consequences
- `edgar-fetcher` needs a change to tell 4xx from 5xx (a separate PR).
- Filings dropped with 4xx are visible only in logs until a dead-letter
  queue exists.
- A condition wrongly classified as 422 drops filings permanently. The
  list of 422 conditions should stay narrow.
- Transient failures are retried once per fetcher poll cycle. That spacing
  acts as natural backoff, with no extra retry logic.

## Revisit if
- A queue is introduced. Its dead-letter and redelivery settings then take
  over this role.
- 4xx drops turn out to hide real data loss often enough to need
  something better than logs.
