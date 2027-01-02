# Edgar Pipeline: shared context

Edgar Pipeline ingests SEC EDGAR filings, starting with Form 4 insider
transactions. Each service has its own repo, cloned side by side in one
folder.

| Repo | Role |
|---|---|
| `edgar-fetcher` | Go. Finds filings and sends them to the parser. |
| `edgar-parser` | Python. Turns filing XML into structured data. |
| `edgar-api` | Go. Checks API keys and forwards outside reads to `edgar-store`. |
| `edgar-store` | Go. Owns Postgres. Stores filings, tracks their status, and serves reads. |
| `edgar-schemas` | JSON Schema contracts between services. |
| `edgar-pipeline` | Kubernetes manifests only. |
| `edgar-github-config` | Terraform for GitHub repo settings and rulesets. |
| `edgar-docs` | ADRs and this file. |

## Decisions
- Before changing behavior that crosses services, read the matching ADR.
  `../edgar-docs/README.md` lists which one covers what.
- If two ADRs disagree, the one that amends the other wins.
- Don't rewrite an accepted ADR. Propose a new one that amends it.
- If a request conflicts with an ADR, say so before writing code.

## Rules that are easy to break
- `edgar-fetcher` never runs more than one replica (ADR-0008).
- Never poll `/cgi-bin/browse-edgar`. Use the daily index files (ADR-0009).
- Every request to SEC goes through the shared rate limiter and sends the
  configured User-Agent (ADR-0009).
- 422 is only for a filing that can't be parsed (ADR-0007).
- Only `edgar-store` writes to Postgres (ADR-0003).
- `edgar-api` never connects to Postgres or parses filing data. It forwards
  listed `GET` paths to `edgar-store` and nothing else (ADR-0011).
- Never edit generated types by hand. Change the schema in `edgar-schemas`,
  tag it, bump the pin, and run `make generate` (ADR-0002).
- Keep transport separate from business logic (ADR-0001).

## Decided but not built yet
Remove a line when its change is merged.
- ADR-0003, 0005, 0010: `edgar-store` only serves `GET /healthz`. It doesn't
  connect to Postgres, and Postgres isn't deployed.
- ADR-0004: `edgar-parser` returns 200 after only logging the parsed filing,
  because `edgar-store` can't accept filings yet. Replace `LoggingFilingStore`
  with an HTTP client when it can.
- ADR-0011, 0012: `edgar-store` doesn't serve the filing endpoints, so
  `edgar-api` passes through its 404s. `edgar-store` also has no OpenAPI file.

## How to work with me
My main goal is learning Kubernetes. The services exist to give the cluster
something real to run, so how we work depends on the repo.

- **`edgar-pipeline`: I drive.** You review and ask questions. Its
  `CLAUDE.md` has the rules. The one addition: once something works, offer a
  break-and-fix exercise. If I agree, you may break the local kind cluster
  for me to diagnose.
- **All other repos: you drive.** Write the code and tests without asking me
  to predict behavior. Dockerfiles are the exception: I write those, and you
  review.

In every repo:
- Explain why before making a change. Keep changes small.
- Prefer mainstream, well-supported tools. Name the tradeoff if you don't.
- Use literal, descriptive names.
- Comments explain the current code. History belongs in commit messages.

## Commits and PRs
- I commit and push. Give me the message.
- Use conventional commits, with `infra:` for infrastructure. Imperative and
  short, one concern per PR.
