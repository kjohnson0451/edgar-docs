# ADR-0011: edgar-api Reads Through edgar-store

## Status
Accepted. Amends ADR-0002 (read responses are described with OpenAPI, not in
`edgar-schemas`) and ADR-0003 (`edgar-store` also serves reads).

## Context
`edgar-api` serves filing data to clients outside the cluster. ADR-0003 made
`edgar-store` the only component that writes to Postgres, but didn't decide
whether `edgar-api` reads from Postgres or through `edgar-store`.

If `edgar-api` parsed and rebuilt each response from `edgar-store`, a new
filter or field would mean changing three repos.

## Decision
- `edgar-api` gets all its data from `edgar-store` over HTTP. It has no
  Postgres credentials and never connects to it.
- `edgar-store` serves the public filing endpoints (ADR-0012). It validates
  parameters, runs the queries, and decides the response format. It is
  reachable only inside the cluster.
- `edgar-api` checks the API key (ADR-0013), forwards the request, and returns
  the response unchanged. It doesn't parse filing data.
- `edgar-api` forwards only `GET` requests, and only to the paths it lists. A
  client can never reach an endpoint that writes.
- `edgar-api` removes the API key before forwarding.
- If `edgar-store` can't be reached, `edgar-api` returns 503.
- An OpenAPI file in the `edgar-store` repo describes the responses. They
  aren't in `edgar-schemas`, because no other service of ours parses them.

## Alternatives considered
- **Parse and rebuild responses in `edgar-api`.** The public format could
  differ from the internal one, but nothing needs that yet, and every new
  filter or field would touch three repos.
- **Read Postgres directly with a read-only role.** Fewer network hops, and
  reads would survive an `edgar-store` outage. But two services would depend
  on the table layout, and the service exposed outside the cluster would hold
  database credentials.

## Consequences
- Only `edgar-store` knows the table layout, so it can change tables without
  breaking `edgar-api`.
- An `edgar-store` outage stops reads as well as writes.
- A new filter or response field changes only `edgar-store`. A new endpoint
  also needs its path added to `edgar-api`.
- `edgar-store`'s read responses are a public contract. Renaming or removing
  a field breaks clients.
- How `edgar-summarizer` reads data is still not decided.

## Revisit if
- The public format needs to differ from what `edgar-store` returns.
- The cluster gets a gateway that can check keys and forward requests. It
  could replace `edgar-api`.
- Read traffic slows down writes in `edgar-store`.
