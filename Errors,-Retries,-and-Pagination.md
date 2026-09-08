Reliable integrations distinguish four kinds of outcomes: a successful response, an API contract failure, a transport failure, and a data-plane application error. `goldsky-go` preserves those distinctions so that the caller can decide whether to fix input, wait, retry, alert, or continue.

## Error taxonomy

| Situation | SDK representation | How to inspect it | Recommended response |
| --- | --- | --- | --- |
| REST, GraphQL HTTP, or RPC HTTP response outside 2xx | `*goldsky.ProblemDetails` | `goldsky.AsProblem(err)` | Branch on status or stable `Type`; use `RetryAfter` for 429. |
| Network, cancellation, timeout, response parsing, or malformed successful JSON | `*goldsky.TransportError` | `goldsky.AsTransport(err)` or `errors.As` | Inspect and propagate the wrapped cause; retry only when your workflow allows it. |
| HTTP 2xx GraphQL response with GraphQL errors | `GraphQLResponse.Errors` | `response.HasErrors()` | Treat as a query/application failure; inspect each message and raw error object. |
| JSON-RPC method failure | `*goldsky.RPCError` for `Call`; per `RPCResponse.Error` for `Batch` | `errors.As` or response field | Handle by JSON-RPC code and method semantics. |

Do not parse human-readable error text. Goldsky REST failures use RFC 9457 problem details, where `Type` is the stable machine identifier and `Title` and `Detail` are descriptive prose.[1]

## REST problem details

A REST failure has fields such as `Type`, `Status`, `Detail`, a validation `Errors` list, response headers, and raw body. `ProblemDetails` provides status helpers for the most useful broad classes.

```go
page, err := client.Pipelines.List(ctx, goldsky.ListPipelinesOptions{})
if err == nil {
    return page, nil
}

problem := goldsky.AsProblem(err)
if problem == nil {
    return goldsky.Page[goldsky.Pipeline]{}, err
}

switch {
case problem.IsAuthentication():
    return goldsky.Page[goldsky.Pipeline]{}, fmt.Errorf("check the project API token: %w", err)
case problem.IsPermission():
    return goldsky.Page[goldsky.Pipeline]{}, fmt.Errorf("check the project role or resource limits: %w", err)
case problem.IsRateLimited():
    if seconds, ok := problem.RetryAfter(); ok {
        return goldsky.Page[goldsky.Pipeline]{}, fmt.Errorf("rate limited; retry after %d seconds: %w", seconds, err)
    }
    return goldsky.Page[goldsky.Pipeline]{}, err
case problem.IsServerError():
    return goldsky.Page[goldsky.Pipeline]{}, err
case problem.IsValidation():
    for _, field := range problem.Errors {
        log.Printf("invalid %s: %s", field.Field, field.Message)
    }
    return goldsky.Page[goldsky.Pipeline]{}, err
default:
    return goldsky.Page[goldsky.Pipeline]{}, err
}
```

| Helper | HTTP status | Typical action |
| --- | --- | --- |
| `IsValidation()` | 400 | Correct the request; inspect `Errors`. |
| `IsAuthentication()` | 401 | Supply or rotate the project API token. |
| `IsSubscription()` | 402 | Consult the Goldsky account context; do not blindly retry. |
| `IsPermission()` | 403 | Check project membership, role, or relevant service limit. |
| `IsNotFound()` | 404 | Reconcile the resource name, version, or project. |
| `IsConflict()` | 409 | Re-read state and resolve the conflict intentionally. |
| `IsUnprocessable()` | 422 | Satisfy resource dependencies before retrying. |
| `IsRateLimited()` | 429 | Respect `Retry-After`; slow down or use a queue. |
| `IsServerError()` | 5xx | Retry a safe operation within a bounded policy, then alert. |

## Transport failures

`TransportError` means the SDK could not complete or decode a request according to the expected contract. Its `Err` field is the underlying cause, so standard Go error inspection still works.

```go
_, err := client.Edge.Get(ctx, "frontend-rpc")
if err != nil {
    var transport *goldsky.TransportError
    if errors.As(err, &transport) {
        if errors.Is(transport.Err, context.DeadlineExceeded) {
            return fmt.Errorf("Goldsky request exceeded its deadline: %w", err)
        }
        return fmt.Errorf("temporary transport failure in %s: %w", transport.Op, err)
    }
    return err
}
```

A transport failure does not prove that a mutation did not reach the server. For a create, deploy, pause, resume, or delete operation, reconcile the resource state before manually retrying.

## Default REST retry policy

The SDK applies automatic retries only to safe REST methods (`GET`, `HEAD`, and `OPTIONS`) by default. The policy is intentionally conservative.

| Setting | Default |
| --- | --- |
| Total attempts | 3, including the first request |
| Initial backoff | 500 milliseconds |
| Maximum backoff | 30 seconds |
| Backoff algorithm | Capped exponential backoff with full jitter |
| Retryable outcomes | Transport failures and HTTP 429, 500, 502, 503, 504 |
| `Retry-After` | Honored when it asks for a longer delay |
| REST mutations | Not retried by default |
| Multipart subgraph deployment | Never retried automatically |

Disable automatic retries with `goldsky.WithRetryMaxAttempts(1)`. Configure a policy with `goldsky.WithRetryPolicy`. Enable mutation retry only with an explicit `goldsky.WithRetryMutations()` opt-in and only after assessing duplicate-effect risk.

```go
client, err := goldsky.NewClient(
    os.Getenv("GOLDSKY_API_KEY"),
    goldsky.WithRetryPolicy(goldsky.RetryPolicy{
        MaxAttempts:    4,
        InitialBackoff: 250 * time.Millisecond,
        MaxBackoff:     5 * time.Second,
    }),
)
```

GraphQL and RPC requests do not receive the REST retry loop. Apply a small, application-specific policy around idempotent data-plane reads if needed, while preserving context cancellation and service rate limits.

## GraphQL and RPC application errors

A GraphQL response can be HTTP 200 and still contain errors. Always examine `HasErrors()` before treating `Data` as complete.

```go
response, err := client.GraphQL.QueryPrivate(ctx, projectID, "trades", "prod", goldsky.GraphQLRequest{
    Query: `query { trades(first: 5) { id } }`,
})
if err != nil {
    return err // HTTP or transport failure
}
if response.HasErrors() {
    return fmt.Errorf("GraphQL query rejected: %s", response.Errors[0].Message)
}
```

A single RPC call returns `*goldsky.RPCError` when the RPC server returns a JSON-RPC error. A batch returns successfully when the HTTP envelope was valid, and exposes each individual JSON-RPC error in the aligned `RPCResponse` values.

## Cursor pagination

`Pipelines.List`, `Subgraphs.List`, and `Edge.List` return `goldsky.Page[T]` with this shape:

```go
type Page[T any] struct {
    Data       []T
    Pagination goldsky.Pagination
}
```

The only reliable terminal indicator is `page.HasMore()`, which reflects a non-empty `next_page_token`. Do not infer completion from `len(page.Data) < requestedPageSize`.

### Prefer the typed pager for complete iteration

```go
pager := client.Subgraphs.NewSubgraphPager(goldsky.ListSubgraphsOptions{PageSize: 100})

for {
    page, err := pager.NextPage(ctx)
    if err != nil {
        return err
    }
    for _, subgraph := range page.Data {
        process(subgraph)
    }
    if !page.HasMore() {
        break
    }
}
```

The pager is cancellation-aware, preserves the cursor internally, and rejects a non-advancing cursor rather than spinning forever. It returns an empty, terminal page after completion without issuing another request.

### Use one-page listing for user interfaces

For a UI or API endpoint that displays one page, pass the caller’s `PageToken` directly to `List` and return `page.Pagination.NextPageToken` to the caller.

```go
page, err := client.Pipelines.List(ctx, goldsky.ListPipelinesOptions{
    Type:      "turbo",
    PageSize:  50,
    PageToken: nextTokenFromPreviousPage,
})
```

Keep tokens opaque. Store and replay them exactly as provided by Goldsky.

## References

[1]: https://www.rfc-editor.org/rfc/rfc9457 "RFC 9457 Problem Details for HTTP APIs"
[2]: https://api.goldsky.com/api/errors "Goldsky API error catalogue"
[3]: https://docs.goldsky.com/api-reference/overview "Goldsky API Reference overview"
