This page describes a practical development workflow for `goldsky-go`. The repository is a small Go module with no third-party runtime dependencies, a test suite, contract coverage against an OpenAPI snapshot, and runnable examples that compile in continuous integration.

## Prerequisites

| Requirement | Purpose |
| --- | --- |
| Go 1.22 or later | Build and test the module. |
| Git | Clone, branch, and inspect changes. |
| A Goldsky project token | Only for manually running network examples or integration checks. |
| An Edge API key | Only for the Edge RPC example. |

Clone the repository and run the normal test suite before making a change.

```bash
git clone https://github.com/tigusigalpa/goldsky-go.git
cd goldsky-go
go test ./...
```

Use `go vet ./...` as an additional local sanity check when changing code.

## Repository map

| Location | Role |
| --- | --- |
| `client.go`, `options.go`, `request.go` | Client construction, options, HTTP behavior, authentication, retries, and redaction. |
| `pipelines.go` | Turbo Pipeline resources and lifecycle. |
| `subgraphs.go`, `webhooks.go`, `webhook.go` | Subgraph management, webhook configuration, and webhook verification. |
| `edge.go`, `catalogs.go`, `rpc.go` | Edge endpoint management, discovery, and JSON-RPC. |
| `graphql.go` | Public/private Subgraph GraphQL client. |
| `error.go`, `pagination.go` | Typed error model and cursor pager. |
| `examples/` | Standalone, compiled usage examples. |
| `docs/api-coverage.md` | REST operation manifest, mapping, and snapshot procedure. |
| `testdata/openapi/` | Checked-in OpenAPI fixture for contract testing. |

## Make a focused change

1. Identify the Goldsky API operation or behavior from the live reference and OpenAPI specification.
2. Update the relevant model, service method, or transport behavior with documentation comments.
3. Add or adjust unit and contract tests in the same conceptual change.
4. Update `docs/api-coverage.md` if REST operation coverage, request shape, or response mapping changed.
5. Run formatting and checks before opening a pull request.

```bash
gofmt -w .
go test ./...
go vet ./...
```

Avoid mixing API behavior changes, large refactors, and documentation rewrites in one pull request. Small, reviewable changes are easier to verify against a live API contract.

## Working with the OpenAPI contract

The Goldsky REST OpenAPI document is the source of truth for the REST control plane. The repository snapshot currently records version 1.2.0 and 40 documented operations. When the upstream specification changes, refresh the fixture deliberately.

```bash
curl -sSL https://api.goldsky.com/api/v1/docs/openapi.json \
  -o testdata/openapi/openapi.json
```

Then compare paths, verbs, operation IDs, request bodies, and response envelopes to the SDK. Update the coverage map and contract tests together with implementation. The package deliberately preserves unknown enum strings and flexible nested pipeline payloads to reduce breakage from additive changes, but an upstream change still needs human review.

## Test without live credentials

Unit and contract tests should use `httptest.Server` and `WithBaseURL` / `WithEdgeBaseURL`. This makes expected paths, headers, query values, retry behavior, and decode logic deterministic without requiring a real Goldsky project.

```go
server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
    if got := r.Header.Get("Authorization"); got != "Bearer test-token" {
        t.Fatalf("authorization = %q", got)
    }
    w.Header().Set("Content-Type", "application/json")
    _, _ = w.Write([]byte(`{"data": [], "pagination": {"next_page_token": null, "page_size": 50}}`))
}))
defer server.Close()

client, err := goldsky.NewClient("test-token", goldsky.WithBaseURL(server.URL))
if err != nil {
    t.Fatal(err)
}
```

Never place production credentials in test fixtures. Network examples are not executed against Goldsky in CI; they are compiled only.

## Running examples safely

Set only the variables required by the example.

```bash
export GOLDSKY_API_KEY="your_project_api_token"
go run ./examples/02-paginate-subgraphs
```

`04-create-pipeline` is a real mutation and is guarded by `GOLDSKY_RUN_MUTATIONS=1`. Use a non-production project while learning. The webhook example starts a local server and does not make an API call.

## Documentation expectations

Every exported type and method should have a Go doc comment. For wiki pages, prefer a task-oriented explanation that states:

- the relevant Goldsky concept and prerequisites;
- the concrete SDK method and request/result types;
- a complete, compilable or clearly scoped code fragment;
- error, retry, pagination, and secret implications; and
- a link to authoritative Goldsky documentation for service-specific behavior.

The wiki is a guide; package documentation and the live OpenAPI reference remain the exact code and wire-contract references.

## Reporting bugs and security concerns

A good bug report identifies the SDK version, Go version, minimal reproducer, expected behavior, actual behavior, and any sanitized response details. Do not include API tokens, Edge keys, webhook secrets, full Edge URLs, or customer data.

For suspected security vulnerabilities, avoid a public issue. Use a responsible private reporting route so that maintainers can assess and coordinate a fix before disclosure.

## References

[1]: https://github.com/tigusigalpa/goldsky-go "goldsky-go repository"
[2]: https://api.goldsky.com/api/v1/docs/openapi.json "Goldsky API OpenAPI specification"
[3]: https://go.dev/doc/tutorial/add-a-test "Go testing tutorial"
