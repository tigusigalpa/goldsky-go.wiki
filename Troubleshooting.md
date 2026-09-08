Use this page to turn an SDK failure into a targeted next action. Start by identifying the protocol surface: REST control plane, GraphQL, Edge JSON-RPC, or incoming webhook. Then classify whether the outcome is an API problem, a transport problem, or an application-level response error.

## Fast diagnostic sequence

1. Confirm which credential type the operation needs.
2. Confirm the Goldsky project, resource name, version/tag, and chain ID.
3. Set a context deadline and capture the safe error class.
4. For REST errors, inspect `goldsky.AsProblem(err)`.
5. For transport errors, inspect `goldsky.AsTransport(err)` and its wrapped cause.
6. For GraphQL, check `response.HasErrors()` even after HTTP 200.
7. For RPC batches, inspect each `RPCResponse.Error`.
8. Never paste tokens, Edge keys, webhook secrets, or full Edge URLs into logs or tickets.

## Credential and authorization problems

| Symptom | Likely cause | Check and fix |
| --- | --- | --- |
| `goldsky: API token is required` at startup | Empty `GOLDSKY_API_KEY` | Confirm environment injection and whitespace handling. |
| REST or private GraphQL HTTP 401 | Invalid, revoked, expired, or wrong project API token | Create or rotate a correct project token and use the matching project. |
| REST HTTP 403 | Insufficient role, resource limit, or project access | Check Goldsky RBAC and service limits. |
| `goldsky rpc: Edge API key is required` | Edge key was not configured | Supply `WithEdgeAPIKey` or call `SetEdgeAPIKey`. |
| RPC succeeds nowhere after a key rotation | Wrong or stale endpoint key | Retrieve/rotate the specific endpoint key and update the secret store. |
| Webhook receiver rejects every request | Stored secret mismatch | Reconcile the create-time secret and header verification path. |

Project tokens and Edge keys are not interchangeable. Review [[Security]] and [[Client Configuration]].

## REST API problems

```go
if p := goldsky.AsProblem(err); p != nil {
    log.Printf("status=%d type=%s detail=%s", p.Status, p.Type, p.Detail)
}
```

Use this only in protected internal logs. Do not surface raw server details to untrusted callers without review.

| Status helper | Common interpretation | Next action |
| --- | --- | --- |
| `IsValidation()` | Request contents are invalid. | Inspect `p.Errors`, request field names, and live OpenAPI docs. |
| `IsNotFound()` | Name, version/tag, or project context is wrong; resource may be absent. | Re-list resources and reconcile expected state. |
| `IsConflict()` | Current resource state conflicts with operation. | Re-read resource and make an intentional state transition. |
| `IsUnprocessable()` | Dependency blocks an otherwise valid action. | For deployment deletion, remove tags, pipelines, or webhooks that reference it. |
| `IsRateLimited()` | Too much request volume. | Respect `RetryAfter`, reduce concurrency, and queue work. |
| `IsServerError()` | Temporary service-side failure. | Let safe-read retry policy work, then use bounded application retries or alert. |

## Pipeline problems

| Symptom | Investigation |
| --- | --- |
| Local invalid pipeline name error | Use lowercase letters, digits, and hyphens only; length must be 1–50. |
| Validation response `Valid == false` | Print all `Errors` and check current Goldsky source/transform/sink authoring documentation. |
| Pipeline is `FAILED` | Call `Pipelines.Status`, then filter `Pipelines.Logs` for `ERROR` and the relevant component. |
| Unexpected duplicate creation | Do not blindly retry mutations; `Get` by deterministic name before issuing another create. |
| State shape is unexpected | `Pipelines.State` intentionally returns raw JSON; inspect it before decoding into an app type. |

## Subgraph problems

| Symptom | Investigation |
| --- | --- |
| Deployment call failed after upload began | Query the version before retrying; multipart uploads are not automatically replayed. |
| New version is not query-ready | Check `Status`, `Health`, `Synced`, `FatalError`, `NonFatalErrors`, indexing progress, and logs. |
| Cannot delete a deployment (422) | Move/delete referenced tags and remove dependent pipeline or webhook references. |
| Query works against version but not tag | Check tag target and endpoint exposure for the tag. |
| Private query returns 401/403 | Confirm private endpoint is enabled and the token belongs to the same project. |

## GraphQL problems

| Symptom | Likely cause | Response |
| --- | --- | --- |
| HTTP 200 with no expected data | GraphQL execution errors or incorrect schema/query | Check `response.HasErrors()` and validate fields against the deployed schema. |
| HTTP 429 or apparent CORS issue from browser | Public endpoint rate limit | Reduce traffic, cache/proxy safely, or contact Goldsky per their guidance. |
| Private endpoint fails in browser | Token should not be exposed client-side | Move the query to a backend proxy or use a designed auth layer. |
| Partial data plus errors | GraphQL can return both | Decide explicitly whether partial data is safe for the operation. |

## Edge RPC problems

| Symptom | Likely cause | Response |
| --- | --- | --- |
| Positive chain-ID validation error | Caller passed zero or negative chain ID | Use a supported numeric chain ID from `Catalogs.EdgeNetworks`. |
| JSON-RPC method error | Invalid params or method unavailable for context | Inspect `*RPCError.Code`, `Message`, and `Data`; correct request. |
| Batch partly fails | One or more methods returned JSON-RPC errors | Iterate every returned `RPCResponse.Error`. |
| WebSocket or subscription does not work | Edge RPC is HTTPS-only | Use filter polling or a streaming Goldsky product. |
| Secret appears in logs | Full RPC URL was logged | Redact `key` immediately, rotate if exposed, and fix telemetry. |

## Webhook problems

| Symptom | Investigation |
| --- | --- |
| Signature/secret mismatch | Verify exact `goldsky-webhook-secret` header retrieval and stored secret. The SDK comparison is literal and constant-time. |
| Duplicate event processing | Persist an idempotency key before returning 2xx. |
| Missing expected event or unexpected sequence | Account for entity versioning, reorg-related updates, and no ordering guarantee for related atomic events. |
| Repeated retries | Ensure the receiver returns 2xx only after durable acceptance; inspect body limits, worker queue, and downstream timeouts. |

## Network and timeout problems

`TransportError` covers failures below the API contract, including a canceled context, deadline exceeded, DNS/TLS/connection errors, and malformed response decoding.

```go
if t := goldsky.AsTransport(err); t != nil {
    log.Printf("operation=%s cause=%v", t.Op, t.Err)
}
```

Check proxy settings, custom transport TLS configuration, DNS, egress rules, and global versus per-operation timeouts. A failed mutation might have succeeded remotely; reconcile resource state before retrying.

## Escalation information

When contacting a maintainer or Goldsky support, supply the SDK version, Go version, sanitized operation name, response status/problem `Type`, approximate timestamp, project/resource identifiers that are safe to share, and a minimal reproducer. Omit all secrets and full Edge RPC URLs.

## References

[1]: https://api.goldsky.com/api/errors "Goldsky API error catalogue"
[2]: https://docs.goldsky.com/api-reference/overview "Goldsky API Reference overview"
[3]: https://docs.goldsky.com/subgraphs/graphql-endpoints "Goldsky GraphQL endpoints"
[4]: https://docs.goldsky.com/edge-rpc/introduction "Goldsky Edge RPC introduction"
