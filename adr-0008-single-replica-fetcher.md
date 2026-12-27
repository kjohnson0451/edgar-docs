# ADR-0008: edgar-fetcher Runs as a Single Replica

## Status
Accepted.

## Context
`edgar-fetcher` finds work by polling. It isn't handed work by a caller, so
adding replicas doesn't split the load. Each replica would poll the same
index and publish the same filings.

Two pieces of state live in the memory of each process:
- the set of filings already seen
- the rate limiter that keeps requests to SEC under its limit

A second replica would therefore duplicate every filing, and the combined
request rate could exceed SEC's limit even though each replica stays
under it.

## Decision
- `edgar-fetcher` runs with `replicas: 1`. This is a hard cap, not a
  starting point.
- It has no HorizontalPodAutoscaler.
- Its Deployment sets `strategy.type: Recreate`. The default rolling update
  starts the new pod before stopping the old one, which briefly runs two.

## Alternatives considered
- **Multiple replicas with leader election.** Gives faster failover, but
  only one replica would do any work, and it adds coordination code.
- **A CronJob.** Fits periodic polling, but every run would start with an
  empty seen set until dedupe state is durable.

## Consequences
- Polling pauses during a rollout, a crash, or a node failure.
- A restart clears the seen set, so filings can be published again.
  Idempotent writes make this safe (ADR-0003).
- The cap isn't enforced. Anyone can still raise the replica count.

## Revisit if
- Dedupe state becomes durable. A CronJob is then a reasonable option.
- Discovery and downloading are split by a queue. Download workers could
  then scale out, as long as they share one rate limit.
