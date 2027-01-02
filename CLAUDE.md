# edgar-docs

@project-context.md

## ADRs
- Discuss before drafting. Lay out the options, their tradeoffs, and your
  recommendation, then wait for my choice.
- Write new ADRs as Proposed. Only I decide when one is Accepted.
- One decision per ADR.
- Follow "Adding an ADR" in `README.md`, including both tables.
- Before drafting, check whether an existing ADR already covers it or
  conflicts with it.

## Checking docs against the code
- The service repos, `edgar-schemas`, and `edgar-pipeline` are readable from
  here. Use them to check "Decided but not built yet" in `project-context.md`.
  Edit them from here only when I ask, and never edit the manifests in
  `edgar-pipeline`.
- My local clones can be behind GitHub, so say which commit you checked.

## Writing
- Plain and concise. No em dashes.
- Wrap lines at about 80 characters, except in tables.
- Keep `project-context.md` short, because it loads in every repo's sessions.
- This repo is public. Don't add anything private.
