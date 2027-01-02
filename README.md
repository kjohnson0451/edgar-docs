# edgar-docs

Architecture decision records (ADRs) for Edgar Pipeline, plus the shared
context that Claude Code loads in the other repos.

## Which ADR to read

| Working on | Read |
|---|---|
| `edgar-fetcher` polling or SEC requests | 0009, 0008, 0010 |
| `edgar-fetcher` retries and errors | 0007, then 0004 |
| `edgar-parser` | 0006, then 0007 and 0004 |
| `edgar-store` or Postgres | 0003, 0005, 0010, 0011, 0012, then 0007 and 0004 |
| `edgar-api` | 0012, then 0011 and 0013 |
| Schemas and generated types | 0002, 0011 |
| A new service, or Go vs. Python | 0001, 0003 |

## All ADRs

| ADR | Decision | Amended by |
|---|---|---|
| [0001](adr-0001-language-choice.md) | Go for I/O-shaped services, Python for data-shaped ones | 0002, 0003 |
| [0002](adr-0002-shared-wire-contracts.md) | JSON Schema contracts in `edgar-schemas`, with generated types | 0011 |
| [0003](adr-0003-edgar-store-single-writer.md) | `edgar-store` is the only Postgres writer | 0010, 0011 |
| [0004](adr-0004-retry-semantics.md) | HTTP status codes decide whether a call is retried | 0007 |
| [0005](adr-0005-retain-raw-filing-xml.md) | Keep raw filing XML in its own table | |
| [0006](adr-0006-edgar-parser-initial-scope.md) | `edgar-parser` starts with Form 4 non-derivative transactions | |
| [0007](adr-0007-only-422-is-permanent.md) | Only 422 is a permanent failure | |
| [0008](adr-0008-single-replica-fetcher.md) | `edgar-fetcher` runs one replica with the Recreate strategy | |
| [0009](adr-0009-sec-access-and-lookback.md) | SEC access rules and a 4-day lookback | |
| [0010](adr-0010-edgar-store-tracks-filing-status.md) | `edgar-store` tracks the status of each filing | |
| [0011](adr-0011-edgar-api-reads-through-edgar-store.md) | `edgar-api` forwards reads to `edgar-store` and passes responses through | |
| [0012](adr-0012-edgar-api-initial-scope.md) | `edgar-api` starts with two read-only filing endpoints | |
| [0013](adr-0013-edgar-api-authentication.md) | Clients send an API key to use `edgar-api` | |

Accepted means decided, not built. See `project-context.md` for what isn't
built yet.

## Adding an ADR

1. Copy `adr-template.md` to `adr-NNNN-short-title.md`, using the next number.
2. If it changes an earlier decision, say so in its Status section. In the
   earlier ADR, change only the Status section to point to the new one.
3. Add it to both tables above.
4. If it isn't built yet, add it to `project-context.md`.

## Other files

- `project-context.md`: shared rules, imported by the `CLAUDE.md` in the service
  repos and `edgar-pipeline`. Keep it short, because it loads in every session.
- `adr-template.md`: the starting point for a new ADR.
