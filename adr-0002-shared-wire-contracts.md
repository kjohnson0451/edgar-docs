# ADR-0002: Shared Wire Contracts via edgar-schemas
 
## Status
Accepted. Amends ADR-0001 (replaces its "JSON contract lives twice" consequence).
Amended by ADR-0011.
 
## Context
ADR-0001 noted that the `FilingEnvelope` contract between `edgar-fetcher`
(Go) and `edgar-parser` (Python) would be defined twice, once per language,
with nothing enforcing that the two stay in sync. It deferred a shared
schema until that friction was actually felt.
 
Two things made it worth doing now:
- `edgar-parser` is being built, so the Python side of the contract is
  about to exist for real.
- More contracts are coming. The parser-to-store payload (ADR-0003) is a
  second one, and the `FilingEnvelope` is meant to become the queue message
  format later, not just an HTTP body.
 
## Decision
- Wire contracts are JSON Schema (draft 2020-12) documents in a standalone
  repo, `edgar-schemas`, under `schemas/`.
- Schemas set `additionalProperties: false`, so unknown fields are rejected
  instead of silently ignored.
- Releases are semver git tags. Each consumer pins one tag.
- Each consumer fetches the schema at its pinned tag at build time
  (`make fetch-schema`, a curl from raw.githubusercontent.com) and generates
  native types from it:
  - Go: `go-jsonschema`
  - Python: `datamodel-code-generator`, producing Pydantic v2 models
- Generator versions are pinned, so the same schema always produces the
  same output.
- The generated file is committed, marked `linguist-generated`, and never
  edited by hand.
- A drift check regenerates the file and diffs it against the committed
  copy. It runs as a pre-commit hook and as a CI workflow.
 
## Alternatives considered
- **Hand-written types in each language, documented in each README.** The
  ADR-0001 status quo. Cheap, but drift is only caught at runtime.
- **OpenAPI.** Mainstream for describing HTTP APIs, but the envelope also
  has to serve as a queue message, which OpenAPI doesn't describe. JSON
  Schema covers both, and OpenAPI 3.1 can reference it later if an API
  spec is wanted.
- **Protocol Buffers.** Strong codegen and versioning, but adds a binary
  format and a new toolchain for what is plain JSON over HTTP today.
 
## Consequences
- **Changing a contract is a release.** Change the schema, tag it, then
  bump the pin in each consumer. Breaking changes need a major version and
  a coordinated rollout, since consumers can sit on different tags for a
  while.
- **The drift check has a limit.** It proves each consumer's generated code
  matches the tag that consumer pins. It does not prove that producer and
  consumer pin the same tag.
- **Pin bumps are manual for now.** Renovate could automate them later.
- **Codegen tooling is per language.** Each consumer carries a Makefile
  target, a generator pin, a check script, and a CI workflow.
 
## Revisit if
- The number of schemas or consumers grows enough that per-repo fetch and
  check plumbing becomes repetitive.
- A queue with a schema registry (for example, Kafka with Schema Registry)
  is introduced. The registry could then replace tag pinning.
