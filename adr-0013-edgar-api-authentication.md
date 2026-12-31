# ADR-0013: API Keys for edgar-api

## Status
Accepted.

## Context
`edgar-api` is reachable from outside the cluster, so it should know who is
calling. The filing data is public, so the goal is to control and trace who
uses the API, not to keep the data secret. Its clients are scripts and other
programs, not people logging in.

## Decision
- Every `/api/v1` request must send an API key as
  `Authorization: Bearer <key>`.
- A missing or unknown key gets 401. The response doesn't say which it was.
- Each client has its own named key, so one can be revoked without affecting
  the others.
- Keys are random, with at least 32 bytes from a secure generator.
- `edgar-api` is given only the SHA-256 hash of each key, from a Kubernetes
  Secret, and compares hashes in constant time.
- `edgar-api` refuses to start if no keys are configured.
- Logs record the client's name, never the key.
- Every valid key can read everything. There are no roles.

## Alternatives considered
- **Signed tokens (JWTs) from an identity provider.** The usual choice when
  people log in, but it means running or paying for an identity provider.
- **Authentication in a gateway in front of the API.** Common in production,
  but the cluster has no gateway yet.
- **HTTP basic auth.** Just as simple, but built around usernames and
  passwords, not programs.

## Consequences
- Adding or revoking a key means updating the Secret and restarting
  `edgar-api`.
- A lost key can't be recovered, only replaced, because only its hash is
  kept.
- Without TLS, anyone who can see the traffic can read the key. This is
  acceptable only while the API is used from the same machine.
- `edgar-store` doesn't check who calls it. Any pod in the cluster can.

## Revisit if
- The API is reachable from other machines. It needs TLS first, and rate
  limiting if it's on the internet.
- People need to log in, or clients need different permissions.
- The cluster gets a gateway that can handle authentication.
