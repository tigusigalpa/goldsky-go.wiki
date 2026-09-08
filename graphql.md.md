# GraphQL

Subgraphs expose a separate GraphQL data plane. See
<https://docs.goldsky.com/subgraphs/graphql-endpoints>.

## Endpoints

- Public: `https://api.goldsky.com/api/public/{project_id}/subgraphs/{subgraph_name}/{version_or_tag}/gn`
- Private: `https://api.goldsky.com/api/private/{project_id}/subgraphs/{subgraph_name}/{version_or_tag}/gn`

The private endpoint requires the project Bearer token. The SDK sends it when
you call `GraphQL.QueryPrivate`.

```go
resp, err := client.GraphQL.QueryPrivate(ctx, projectID, "my-sub", "v1", goldsky.GraphQLRequest{
    Query: "{ _meta { block { number } } }",
})
if resp.HasErrors() {
    for _, e := range resp.Errors {
        fmt.Println(e.Message)
    }
}
```

## Rate limits

Public endpoints have a documented default rate limit of 50 requests per 10
seconds. The SDK does not perform aggressive hidden retries against GraphQL
endpoints; respect the limit in your application.

## Errors

GraphQL errors arrive in the `errors` array of a 2xx response, distinct from
REST `application/problem+json`. A non-2xx status from the GraphQL endpoint is
returned as a `*ProblemDetails`. See
[errors-retries-pagination.md](errors-retries-pagination.md).

## Credentials

The private GraphQL endpoint uses the same REST project Bearer token. The Edge
RPC key is a different secret; see [edge.md](edge.md) and [security.md](security.md).
