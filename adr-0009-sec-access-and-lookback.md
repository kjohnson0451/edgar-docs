# ADR-0009: SEC Access Rules and a 4-Day Lookback

## Status
Accepted.

## Context
`edgar-fetcher` finds Form 4 filings by polling SEC's daily index files.
Until now it only checked the current day, using the UTC date.

SEC starts building each business day's index around 10:00 p.m. ET, and it
can take a few hours. By then it is already the next day in UTC, and it
may be past midnight in ET before the file is ready. A fetcher that only
checks the current day can miss an index even if it never goes down. The
missing file returns a 404, so this looks the same as a quiet day.

Checking only one day also means an outage or a failed filing can't be
recovered once the date changes.

SEC sets rules for automated access: a maximum request rate (10 requests
per second at the time of writing), a declared User-Agent, and a
`robots.txt` that disallows `/cgi-bin/browse-edgar`.

## Decision
**Lookback:**
- Each poll checks 4 calendar days: today and the 3 days before it.
- Dates are calculated in Eastern time (`America/New_York`), not UTC.
- Filings already in the seen set are skipped.
- A 404 for a date is logged and doesn't stop the other dates from being
  checked. Weekends, holidays, and files not published yet all return one.

**SEC access:**
- Filings are discovered through `/Archives/edgar/daily-index` only.
- `/cgi-bin/browse-edgar` is never polled.
- All requests to SEC share one rate limiter, set below SEC's maximum.
- Every request sends a User-Agent with a contact email.

## Alternatives considered
- **Current day only, in Eastern time.** Leaves about two hours between the
  start of the index build and midnight, and the build can take longer.
- **Previous day only.** Handles late files, but not outages or retries.
- **A longer window.** Cheap in requests, but republishes more filings
  after a restart while the seen set is in memory.

## Consequences
- Three extra index requests per poll.
- A restart can republish up to 4 days of filings. Idempotent writes make
  this safe (ADR-0003).
- Outages or failures that outlast the window need a manual backfill.
- The container image needs time zone data for `America/New_York`.
  Minimal images often leave it out. Go can embed it by importing
  `time/tzdata`.

## Revisit if
- The seen set becomes durable. Retries would no longer depend on the
  window, and a longer window would no longer republish filings.
- SEC changes its publishing schedule or access rules.
