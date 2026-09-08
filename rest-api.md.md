# REST API overview

The Goldsky REST control plane lives at `https://api.goldsky.com/api/v1`. Every
request carries `Authorization: Bearer <token>`; the project id is never part of
a REST path because the token is project-scoped. Reads need the Viewer role;
writes need Editor. See <https://docs.goldsky.com/api-reference/overview>.

## Service grouping

The `Client` exposes grouped services:

```go
client.Pipelines   // Turbo Pipelines
client.Subgraphs   // Subgraphs, versions, tags, deployments, webhook entities
client.Webhooks    // Subgraph entity webhooks
client.Edge        // Edge endpoints and lifecycle
client.Catalogs    // Supported chains, networks, Edge Data sources
client.GraphQL     // Subgraph GraphQL data plane
client.RPC         // Edge HTTPS JSON-RPC data plane
```

## Errors

Failures are RFC 9457 `application/problem+json`. Branch on the stable `type`
URI, not on prose. See [errors-retries-pagination.md](errors-retries-pagination.md).

```go
_, err := client.Pipelines.Get(ctx, "my-pipe")
if p := goldsky.AsProblem(err); p != nil {
    if p.IsNotFound() { /* ... */ }
    fmt.Println(p.Type) // stable URI
}
```

## Pagination

Pipelines, subgraphs, and Edge endpoints page with `page_size` and
`page_token`, following `pagination.next_page_token` until it is `null`. See
[errors-retries-pagination.md](errors-retries-pagination.md).

## Coverage

All 40 REST operations are implemented. See [api-coverage.md](api-coverage.md)
for the full operation-to-method map, and `docs/api-coverage.md` in the repo for
the machine-readable coverage table.
