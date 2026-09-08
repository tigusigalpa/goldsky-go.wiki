# Errors, retries, and pagination

## Errors (RFC 9457)

REST failures are `application/problem+json` per RFC 9457. Branch on the stable
`type` URI, not on `title` or `detail`. See <https://api.goldsky.com/api/errors>.

```go
_, err := client.Subgraphs.GetVersion(ctx, "my-sub", "v1")
if p := goldsky.AsProblem(err); p != nil {
    switch {
    case p.IsNotFound():       // 404
    case p.IsValidation():      // 400, p.Errors has field errors
    case p.IsRateLimited():     // 429, see p.RetryAfter()
    case p.IsUnprocessable():   // 422, e.g. deployment still referenced
    case p.IsServerError():     // 5xx
    }
    fmt.Println(p.Type) // stable URI for any other case
}
```

Validation failures (400) include an `errors` array naming each offending field.
Transport-level failures (network, malformed JSON) are `*TransportError`.

## Retries

By default only safe reads (`GET`, `HEAD`, `OPTIONS`) are retried on transport
errors and 429/500/502/503/504, with capped exponential backoff plus jitter,
honouring `Retry-After`. Mutations are **not** retried automatically because
Goldsky does not document idempotency keys.

Opt in to mutation retry with `WithRetryMutations()` only when you understand the
risk. Backoff and sleeping are injectable via `WithSleeper` / `WithClock` for
deterministic tests.

## Pagination

`Pipelines.List`, `Subgraphs.List`, and `Edge.List` page with `page_size` and
`page_token`. A page can hold fewer than `page_size` items and still have a next
page, so completion is inferred from `pagination.next_page_token == nil` alone.

```go
pager := client.Pipelines.NewPipelinePager(goldsky.ListPipelinesOptions{PageSize: 100})
for {
    page, err := pager.NextPage(ctx)
    if err != nil { return err }
    for _, p := range page.Data { /* ... */ }
    if !page.HasMore() { break }
}
```

## Logs

Pipeline and subgraph logs use cursor-oriented parameters (`cursor`, `after`,
`direction`, `search`, log-level filters). The SDK exposes them as typed
options; follow cursor semantics only when the response includes a cursor.
