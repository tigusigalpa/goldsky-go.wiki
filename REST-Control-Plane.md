The REST control plane manages Goldsky resources. Use it to create, deploy, inspect, pause, resume, update, or delete Pipelines, Subgraphs, Webhooks, and Edge endpoints. Goldsky publishes the live contract as an interactive API reference and OpenAPI document; the SDK provides typed Go methods for every operation in the REST v1.2.0 manifest.[1]

The default base URL is:

```text
https://api.goldsky.com/api/v1
```

The SDK adds the project API token as a Bearer credential and builds paths and query values safely. You normally call a service method rather than constructing an HTTP request yourself.

## Service map

| Service field | Responsibility | Representative calls |
| --- | --- | --- |
| `client.Pipelines` | Turbo Pipeline authoring, lifecycle, status, logs, and state | `List`, `Validate`, `Create`, `Pause`, `Logs` |
| `client.Subgraphs` | Subgraph versions, deployments, tags, endpoint settings, logs, and webhook entities | `List`, `Deploy`, `SetTag`, `UpdateVersion` |
| `client.Webhooks` | Project-level entity webhook management | `Create`, `List`, `Delete` |
| `client.Edge` | Edge endpoint lifecycle, keys, and metrics | `Create`, `Update`, `RevealKey`, `Metrics` |
| `client.Catalogs` | Discover supported deployment chains, Edge networks, and Edge Data sources | `SupportedSubgraphChains`, `EdgeNetworks`, `EdgeSources` |

Data-plane operations are deliberately separate. Use `client.GraphQL` for Subgraph GraphQL queries and `client.RPC` for Edge JSON-RPC. See [[GraphQL]] and [[Edge RPC]].

## Authentication and authorization

Every REST control-plane request receives:

```http
Authorization: Bearer <project-api-token>
Accept: application/json, application/problem+json
User-Agent: goldsky-go/1.0.0
```

Project API tokens are scoped to a Goldsky project. Goldsky role-based access control governs what a token can do: read-only work requires Viewer access, while write operations require Editor access.[2] The client constructor requires a project token even if the immediate work is Edge RPC, because the client represents the project-level control-plane context.

## Common call shape

Every public service method accepts a `context.Context` as its first parameter. Most write operations accept a request struct. Typed results follow the method’s natural resource shape.

```go
ctx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
defer cancel()

endpoint, err := client.Edge.Get(ctx, "frontend-rpc")
if err != nil {
    return err
}
fmt.Println(endpoint.Name, endpoint.Status)
```

For mutations, check the desired effect before calling a method and record enough application-level context to reconcile a timeout. A request that timed out at the client can still have succeeded at the service.

## Resource naming and local validation

Pipeline names must match `^[a-z0-9-]{1,50}$`. The SDK validates that pattern locally for methods that operate on pipelines. It also validates list page sizes from 1 through 200, preview TTL values from 1 through 600 seconds, and a few webhook-specific numeric limits before sending a request.

Local validation improves feedback but does not replace the server contract. Goldsky remains authoritative for all request validation and resource state transitions.

## Read resources and paginate deliberately

Pipelines, Subgraphs, and Edge endpoint lists return `goldsky.Page[T]`. A list can have fewer values than the requested page size and still have a next cursor. Use the `NextPageToken`, or the provided pager, as the completion signal.

```go
pager := client.Edge.NewEdgePager(goldsky.ListEdgeEndpointsOptions{
    Product:  string(goldsky.EdgeProductRPC),
    PageSize: 100,
})

for {
    page, err := pager.NextPage(ctx)
    if err != nil {
        return err
    }
    for _, endpoint := range page.Data {
        fmt.Println(endpoint.Name)
    }
    if !page.HasMore() {
        break
    }
}
```

The pager does not accumulate an unbounded list in memory. After the terminal page, subsequent `NextPage` calls return an empty page without making another HTTP request. See [[Errors, Retries, and Pagination]].

## Error contract

REST failures are represented as `*goldsky.ProblemDetails`, based on RFC 9457 `application/problem+json`. Branch on the stable problem `Type` URI when an exact condition matters, or use status helpers such as `IsNotFound()` and `IsRateLimited()` for broad handling.

```go
pipeline, err := client.Pipelines.Get(ctx, "missing-pipeline")
if problem := goldsky.AsProblem(err); problem != nil && problem.IsNotFound() {
    // Apply an idempotent "absent is acceptable" policy here.
    _ = pipeline
    return nil
}
if err != nil {
    return err
}
```

Transport errors, malformed responses, cancellation, and network failures are wrapped in `*goldsky.TransportError`. The full handling model and retry policy are documented in [[Errors, Retries, and Pagination]].

## Safely working with destructive operations

`Delete` methods do not add an SDK confirmation layer. Applications should make their own policy explicit, particularly around deletion of active resources and credentials.

| Operation | Important consideration |
| --- | --- |
| `Pipelines.Delete` | Verify that no critical workload depends on the named pipeline. |
| `Subgraphs.DeleteDeployment` | The server rejects deletion with HTTP 422 while a tag, pipeline, or webhook still references the deployment. |
| `Subgraphs.DeleteTag` | Removing a tag changes endpoint availability and can affect consumers. |
| `Webhooks.Delete` | Stops future event deliveries for that webhook. |
| `Edge.Delete` | Removes the managed endpoint; downstream clients may fail. |

Read the resource-specific guides before putting destructive lifecycle calls in an automated worker.

## References

[1]: https://docs.goldsky.com/api-reference/overview "Goldsky API Reference overview"
[2]: https://docs.goldsky.com/rbac "Goldsky role-based access control"
[3]: https://api.goldsky.com/api/v1/docs/openapi.json "Goldsky API OpenAPI specification"
[4]: https://www.rfc-editor.org/rfc/rfc9457 "RFC 9457 Problem Details for HTTP APIs"
