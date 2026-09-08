# Security

See `docs/security.md` in the repository for the canonical version. Summary:

## Two distinct secrets

- **REST project API token** — sent as `Authorization: Bearer <token>`, scoped
  to one project, never in a REST path.
- **Edge endpoint API key** — sent in the Edge RPC query string, per-endpoint.

Never confuse them. See [configuration.md](configuration.md).

## What is never logged

The REST token and Edge key never appear in error messages, `Error()` strings,
problem details, or logs. The Edge RPC URL (which carries the key in the query)
is never logged.

## One-time secrets

- Webhook delivery secret: returned once by `Webhooks.Create`.
- Edge API key: returned by `Edge.Create` and re-revealable via `Edge.RevealKey`.

Store one-time secrets immediately.

## Webhook verification

Goldsky sends the literal `goldsky-webhook-secret` header. Verify with
`VerifyWebhookSecret` / `VerifyWebhookRequest` using constant-time comparison.
No HMAC format is documented. An empty expected secret is always rejected.

## Retry safety

Mutations are not retried by default (no documented idempotency keys). Opt in
with `WithRetryMutations()` only when you understand the risk.

## RBAC

Reads need Viewer; writes need Editor. See <https://docs.goldsky.com/rbac>.
