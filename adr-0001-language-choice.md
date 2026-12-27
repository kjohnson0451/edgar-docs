# ADR-0001: Polyglot Language Split (Go + Python)
 
## Status
Accepted. Amended by ADR-0002 and ADR-0003.
 
## Context
Edgar Pipeline has four service tiers with different problem shapes: an
ingestion tier that polls SEC EDGAR and discovers new filings, a logic tier
that parses raw filing XML into structured data, a presentation tier that
serves data externally, and an AI-summarization tier that calls an external
AI API and will later host anomaly-detection/language-diff work.
 
The project serves a dual purpose: a genuine Kubernetes learning vehicle
(paired with a CKA certification course) and a portfolio piece for
infrastructure/platform/DevOps/SRE roles in NYC fintech. The language
decision needed to account for both — not just "what's fastest to write."
 
Three options were considered:
- **All Go** — maximum infra-portfolio signal, but a steeper combined
  learning curve stacked on top of deliberately-being-learned Kubernetes
  internals, and a weaker fit for the eventual ML/summarization layer.
- **All Python** — leverages prior domain familiarity with SEC EDGAR data
  and fits the future AI/ML layer naturally, but is a less direct signal
  for the specific infra/platform roles being targeted.
- **Polyglot** — different languages per tier, matched to each tier's
  actual problem shape.
 
## Decision
Split by tier, matched to problem shape:
 
- **Go** — `edgar-fetcher` (ingestion/discovery) and `edgar-api`
  (presentation). Both are network/concurrency-shaped problems: polling
  external endpoints under a rate limit, serving HTTP requests. This is
  also the language the target job market's own tooling is written in
  (Kubernetes, Docker, Prometheus, Terraform), making it the more direct
  portfolio signal for infra/platform/DevOps/SRE roles.
- **Python** — `edgar-parser` (structured data extraction from filing XML)
  and `edgar-summarizer` (calls an external AI API today; will host
  future anomaly-detection and language-change-detection work). Both are
  data-shaping problems, and Python is the natural home for the AI/ML
  layer this project is explicitly designed to grow into.
 
## Cross-cutting design constraint
Regardless of language, every service separates *transport* from *business
logic*, so a message queue can be introduced later (see the fetcher→parser
handoff design) without rewriting core logic in either language:
 
- In Go, callers depend on a small `FilingPublisher` interface rather than
  calling `net/http` directly — an `HTTPPublisher` today, a `QueuePublisher`
  later, same call site.
- In Python, HTTP route handlers stay thin wrappers around plain functions
  (e.g. `parse_filing()`) that have no awareness of HTTP at all — a future
  queue consumer calls the same function a route handler calls today.
 
This means the polyglot decision and the queue-readiness decision are
independent: neither language choice makes the other harder to honor.
 
## Consequences
- **Two toolchains to maintain** — separate dependency management
  (`go.mod` vs. Python's dependency file), separate Dockerfile patterns,
  separate linting/pre-commit configuration per language.
- **The JSON contract between tiers lives twice** — the `FilingEnvelope`
  shape is defined once as a Go struct and once as whatever `edgar-parser`
  expects in Python, with nothing automatically enforcing the two stay in
  sync. Mitigated for now by documenting the schema clearly in each
  service's README; would only warrant a shared schema (JSON Schema/OpenAPI)
  if this friction is actually felt in practice.
- **The split is itself part of the portfolio narrative** — matching
  language to problem shape, rather than defaulting to one language
  everywhere, is a deliberate engineering judgment worth being able to
  explain, not just an artifact of convenience.
 
## Revisit if
- The maintenance overhead of two toolchains genuinely outweighs the
  benefit (unlikely at four services, worth watching past ~6-8).
- A tier's actual workload turns out to be a poor fit for its assigned
  language once real implementation experience accumulates.
