# ADR-0007: Only 422 Is Permanent

## Status
Accepted. Amends ADR-0004 (narrows which responses are permanent).

## Context
ADR-0004 treats every 4xx response as permanent: the caller marks the
filing done and never retries it. It also returns 422 when an envelope
fails schema validation.

That combines badly with ADR-0002, where schemas reject unknown fields and
each consumer pins its own tag. If `edgar-fetcher` moves to a newer tag
before `edgar-parser` does, every envelope can fail validation. Every
filing would then be dropped, even though the filings are fine and the
deployment is what's wrong.

Two other cases have the same problem or were left open:
- Other 4xx codes, such as 404 from a bad route, 408, or 429, say nothing
  about whether the filing can be parsed.
- ADR-0004 covers `edgar-store` being unavailable, but not `edgar-store`
  rejecting a payload.

## Decision
422 from `edgar-parser` means one thing: this filing can't be parsed. It is
the only permanent response.

| Response from `edgar-parser` | Meaning | `edgar-fetcher` does |
|---|---|---|
| 2xx | Done | Marks the filing done |
| 422 | Permanent | Logs the reason, marks done, does not retry |
| Anything else, network error, timeout | Not the filing's fault, or unknown | Logs it, retries later |

`edgar-parser` responses that change or are added:

| Case | Status |
|---|---|
| Envelope fails schema validation | 500 (was 422) |
| `edgar-store` rejects the payload | 500 (was undefined) |

The other `edgar-parser` responses in ADR-0004 are unchanged.

When a queue replaces HTTP, 422 maps to "send to a dead-letter queue" and
everything else maps to "requeue".

## Alternatives considered
- **Keep all 4xx permanent (ADR-0004).** Matches general HTTP convention,
  but a version mismatch or bad route silently drops good filings.
- **List the retryable 4xx codes.** Any code left off the list would still
  drop filings. Naming the one permanent code fails safe.

## Consequences
- FastAPI returns 422 for validation failures by default, so `edgar-parser`
  must override that handler.
- `edgar-fetcher` must check for 422 specifically, not for any 4xx.
- A real contract bug retries every poll cycle until someone notices.
  Noisy retries are preferred over silent data loss.
- Retries only last as long as `edgar-fetcher` keeps polling the day the
  filing belongs to.

## Revisit if
- A queue is introduced. A maximum delivery count could then move messages
  that keep failing to a dead-letter queue.
