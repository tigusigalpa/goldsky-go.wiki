# Edge endpoints

Edge endpoints expose blockchain data over HTTPS. See
<https://docs.goldsky.com/edge-rpc/introduction>.

## REST methods

| Method | Operation | Docs |
| --- | --- | --- |
| `Edge.List` | `GET /edge` | [listEdgeEndpoints](https://api.goldsky.com/api/v1/docs#tag/Edge%20Endpoints/operation/listEdgeEndpoints) |
| `Edge.Create` | `POST /edge` | [createEdgeEndpoint](https://api.goldsky.com/api/v1/docs#tag/Edge%20Endpoints/operation/createEdgeEndpoint) |
| `Edge.Get` | `GET /edge/{name}` | [getEdgeEndpoint](https://api.goldsky.com/api/v1/docs#tag/Edge%20Endpoints/operation/getEdgeEndpoint) |
| `Edge.Update` | `PATCH /edge/{name}` | [updateEdgeEndpoint](https://api.goldsky.com/api/v1/docs#tag/Edge%20Endpoints/operation/updateEdgeEndpoint) |
| `Edge.Delete` | `DELETE /edge/{name}` | [deleteEdgeEndpoint](https://api.goldsky.com/api/v1/docs#tag/Edge%20Endpoints/operation/deleteEdgeEndpoint) |
| `Edge.Pause` | `PUT /edge/{name}/pause` | [pauseEdgeEndpoint](https://api.goldsky.com/api/v1/docs#tag/Edge%20Lifecycle/operation/pauseEdgeEndpoint) |
| `Edge.Resume` | `PUT /edge/{name}/resume` | [resumeEdgeEndpoint](https://api.goldsky.com/api/v1/docs#tag/Edge%20Lifecycle/operation/resumeEdgeEndpoint) |
| `Edge.RevealKey` | `GET /edge/{name}/api-key` | [revealEdgeEndpointKey](https://api.goldsky.com/api/v1/docs#tag/Edge%20API%20Keys/operation/revealEdgeEndpointKey) |
| `Edge.Metrics` | `GET /edge/{name}/metrics` | [getEdgeEndpointMetrics](https://api.goldsky.com/api/v1/docs#tag/Edge%20Metrics/operation/getEdgeEndpointMetrics) |
| `Catalogs.EdgeNetworks` | `GET /edge/networks` | [listEdgeNetworks](https://api.goldsky.com/api/v1/docs#tag/Catalogs/operation/listEdgeNetworks) |
| `Catalogs.EdgeSources` | `GET /edge/sources` | [listEdgeSources](https://api.goldsky.com/api/v1/docs#tag/Catalogs/operation/listEdgeSources) |

## Update is not transactional

`Edge.Update` applies `allowed_domains` before `rate_limit_budget` and is not
transactional: a domain change can succeed while a rate-limit change fails.
Inspect the returned `EdgeEndpoint` and any warnings.

## One-time API key

`Edge.Create` returns `api_key` once (also available via `Edge.RevealKey`). It is
a separate secret from the REST project token and is carried in the Edge RPC
query string. See [security.md](security.md).

## Pagination

`Edge.List` pages with `page_size`/`page_token`. Use `Edge.NewEdgePager`.

## Edge RPC

The Edge RPC data plane is HTTPS JSON-RPC 2.0 only — no WebSockets or
subscriptions. See [graphql.md](graphql.md) for the GraphQL data plane and the
`RPC` service below.

```go
var block string
err := client.RPC.Call(ctx, 1, "eth_blockNumber", nil, &block)
```

The Edge URL is `https://edge.goldsky.com/standard/evm/{chainId}?key={edgeAPIKey}`.
See <https://docs.goldsky.com/edge-rpc/quickstart> and
<https://docs.goldsky.com/edge-rpc/platform/security>.
