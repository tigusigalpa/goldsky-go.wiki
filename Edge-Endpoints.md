Goldsky Edge endpoints are managed resources that provide RPC, Data, or Boost product access. The `Edge` service provisions and operates endpoints, while `RPC` uses an endpoint’s API key to make EVM JSON-RPC calls. Keep endpoint administration and data-plane calls separate in your code and secret handling.

## Discover available networks and sources

Use the catalog service rather than assuming a fixed network list.

```go
networks, err := client.Catalogs.EdgeNetworks(ctx)
if err != nil {
    return err
}
for _, network := range networks.Data {
    fmt.Printf("%s (%s), chain ID %v\n", network.Name, network.NetworkName, network.ChainID)
}

sources, err := client.Catalogs.EdgeSources(ctx)
if err != nil {
    return err
}
for _, source := range sources.Data {
    fmt.Printf("%s: %s\n", source.Name, source.Endpoint)
}
```

The live catalog is especially useful for installation tooling and multi-chain configuration screens. `EdgeNetworks` returns supported network names and IDs, while `EdgeSources` returns Edge Data source metadata.

## List and inspect endpoints

`List` returns a cursor page and can filter by product. The known product constants are `goldsky.EdgeProductRPC`, `goldsky.EdgeProductData`, and `goldsky.EdgeProductBoost`.

```go
page, err := client.Edge.List(ctx, goldsky.ListEdgeEndpointsOptions{
    Product:  string(goldsky.EdgeProductRPC),
    PageSize: 100,
})
if err != nil {
    return err
}

for _, endpoint := range page.Data {
    fmt.Printf("%s: %s\n", endpoint.Name, endpoint.Status)
}

endpoint, err := client.Edge.Get(ctx, "frontend-rpc")
if err != nil {
    return err
}
fmt.Println(endpoint.AllowedDomains)
```

For full iteration, use `client.Edge.NewEdgePager`. `EdgeEndpoint` includes product, lifecycle status, rate-limit budget, allowed domains, timestamps, and optional pause timestamp.

## Create an endpoint and protect its key

Creation returns an endpoint and its API key. The API key is a credential: store it immediately in your secret manager and never log it. The SDK does not log it or include it in error messages.

```go
budget := goldsky.EdgeTier60k500PerIP
created, err := client.Edge.Create(ctx, goldsky.CreateEdgeEndpointRequest{
    Name:            "frontend-rpc",
    Product:         ptr(goldsky.EdgeProductRPC),
    RateLimitBudget: &budget,
    AllowedDomains:  []string{"https://app.example.com"},
})
if err != nil {
    return err
}

if err := secretStore.Put("goldsky/frontend-rpc", created.Data.APIKey); err != nil {
    return err
}
fmt.Println("created endpoint", created.Data.Name)
```

A tiny generic helper can make optional request fields readable on Go versions that support generics:

```go
func ptr[T any](v T) *T { return &v }
```

Known rate-limit budget names are available as `goldsky.EdgeRateLimitBudget` constants. Goldsky may add values in the service; the returned model preserves server strings. Confirm the current pricing and policy details in Goldsky documentation before setting a budget.[1]

## Update endpoint configuration

`Update` changes allowed domains and/or the rate-limit budget. Goldsky applies domain changes before rate-limit changes, and the update is not transactional. When a workflow changes both, make it observable and reconcile the final result with `Get`.

```go
nextBudget := goldsky.EdgeTier180k500PerIP
updated, err := client.Edge.Update(ctx, "frontend-rpc", goldsky.UpdateEdgeEndpointRequest{
    RateLimitBudget: &nextBudget,
    AllowedDomains:  []string{"https://app.example.com", "https://staging.example.com"},
})
if err != nil {
    return err
}
fmt.Printf("%s: %v\n", updated.Name, updated.AllowedDomains)
```

## Pause, resume, and delete

| Method | Result | Suggested guardrail |
| --- | --- | --- |
| `Pause(ctx, name)` | Returns the paused endpoint. | Confirm no production caller depends on it, then check resulting status. |
| `Resume(ctx, name)` | Returns the active endpoint. | Verify client traffic and error metrics after resumption. |
| `Delete(ctx, name)` | Deletes the endpoint. | Treat as destructive; remove or update dependent application configuration first. |

```go
if _, err := client.Edge.Pause(ctx, "frontend-rpc"); err != nil {
    return err
}
if _, err := client.Edge.Resume(ctx, "frontend-rpc"); err != nil {
    return err
}
```

## Reveal an API key deliberately

`RevealKey` retrieves an endpoint’s Edge API key. This is useful for controlled rotation or recovery workflows, but the returned value must be handled as secret material.

```go
revealed, err := client.Edge.RevealKey(ctx, "frontend-rpc")
if err != nil {
    return err
}
if err := secretStore.Put("goldsky/frontend-rpc", revealed.Data.APIKey); err != nil {
    return err
}
```

Avoid printing the key, returning it in an HTTP response, or placing it in an unredacted configuration object. The actual RPC URL contains the key as a `?key=` query parameter, so do not log full RPC URLs either.

## Read endpoint metrics

Metrics return request and error series. Restrict the time window and use a bucket size appropriate to the visualization or alerting resolution.

```go
metrics, err := client.Edge.Metrics(ctx, "frontend-rpc", goldsky.EdgeMetricsOptions{
    From:       time.Now().Add(-24 * time.Hour),
    To:         time.Now(),
    BucketSize: "1h",
})
if err != nil {
    return err
}

for _, point := range metrics.Data.Errors {
    fmt.Printf("%s: %s errors\n", point.Time, point.Value)
}
```

Design monitoring around both request volume and errors. A falling request series can be as relevant as rising errors when it indicates a client-side outage.

## Connect the endpoint to RPC

Once the key is stored, supply it when constructing the SDK client or rotate it later.

```go
client, err := goldsky.NewClient(
    os.Getenv("GOLDSKY_API_KEY"),
    goldsky.WithEdgeAPIKey(os.Getenv("GOLDSKY_EDGE_API_KEY")),
)
```

Continue with [[Edge RPC]] to make single and batch JSON-RPC calls.

## References

[1]: https://docs.goldsky.com/edge-rpc/introduction "Goldsky Edge RPC introduction"
[2]: https://docs.goldsky.com/pricing/summary "Goldsky pricing, metering, and product costs"
[3]: https://api.goldsky.com/api/v1/docs "Goldsky interactive API reference"
