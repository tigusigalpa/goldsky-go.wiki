# Getting Started

This guide creates a client, verifies access with a read-only request, and shows where to go next. It assumes **Go 1.22 or later** and a Goldsky project to which the API token belongs.

## 1. Install the module

Add the package to your Go module.

```bash
go get github.com/tigusigalpa/goldsky-go
```

Import it with an explicit package alias if your local naming style prefers clarity.

```go
import goldsky "github.com/tigusigalpa/goldsky-go"
```

The SDK has no third-party runtime dependencies. A standard Go HTTP client is used underneath.

## 2. Create the right credential

The client uses two different Goldsky credentials. A third secret can be returned when a webhook is created. They have distinct scopes and must not be substituted for each other.

| Credential | Required for | Where it is supplied | How to obtain it |
| --- | --- | --- | --- |
| **Project API token** | REST operations and private GraphQL | `goldsky.NewClient(token)` | Goldsky Project Settings. |
| **Edge endpoint API key** | Edge JSON-RPC calls | `goldsky.WithEdgeAPIKey(key)` or `client.SetEdgeAPIKey(key)` | The one-time Edge endpoint creation response or `Edge.RevealKey`. |
| **Webhook secret** | Authenticating incoming webhook deliveries | Your HTTP handler’s verification function | The one-time webhook creation response, or a secret you supplied. |

Create a project API token in Goldsky’s Project Settings and keep it outside source control. The token is project-scoped, and it is sent by the SDK as `Authorization: Bearer <token>` for REST requests and private GraphQL requests.[1]

For local development, export the values instead of putting them in a Go source file.

```bash
export GOLDSKY_API_KEY="your_project_api_token"
# Only needed for Edge RPC:
export GOLDSKY_EDGE_API_KEY="your_edge_endpoint_api_key"
```

In PowerShell:

```powershell
$env:GOLDSKY_API_KEY = "your_project_api_token"
$env:GOLDSKY_EDGE_API_KEY = "your_edge_endpoint_api_key"
```

> Never use an Edge API key as a REST bearer token. An Edge key is part of a URL query string when used for RPC and has a different purpose and scope.

## 3. Construct one client

Create a client during application initialization and share it with the code that needs it. `NewClient` trims the token, validates the supplied options, and does **not** call the network.

```go
package main

import (
    "log"
    "os"
    "time"

    goldsky "github.com/tigusigalpa/goldsky-go"
)

func newGoldskyClient() *goldsky.Client {
    client, err := goldsky.NewClient(
        os.Getenv("GOLDSKY_API_KEY"),
        goldsky.WithTimeout(30*time.Second),
        goldsky.WithUserAgent("orders-service/1.0"),
    )
    if err != nil {
        log.Fatal(err)
    }
    return client
}
```

The client contains service fields rather than separate constructors: `Pipelines`, `Subgraphs`, `Webhooks`, `Edge`, `Catalogs`, `GraphQL`, and `RPC`. See [[Client Configuration]] for the available options.

## 4. Make a first read-only request

Use a scoped context. This example lists up to 25 pipelines and prints their names and current statuses.

```go
ctx, cancel := context.WithTimeout(context.Background(), 20*time.Second)
defer cancel()

page, err := client.Pipelines.List(ctx, goldsky.ListPipelinesOptions{PageSize: 25})
if err != nil {
    log.Fatal(err)
}

for _, pipeline := range page.Data {
    fmt.Printf("%-30s %s\n", pipeline.Name, pipeline.Status)
}
```

A successful empty list is still a successful authentication check. A `401` response normally indicates that the project token is absent, invalid, or no longer accepted. See [[Errors, Retries, and Pagination]] for typed error handling.

## 5. Select the next guide

| Goal | Next page | First method to inspect |
| --- | --- | --- |
| List or operate a pipeline | [[Pipelines]] | `client.Pipelines.List` |
| Deploy or manage a subgraph | [[Subgraphs]] | `client.Subgraphs.Deploy` |
| Query indexed entities | [[GraphQL]] | `client.GraphQL.QueryPrivate` |
| Use an EVM RPC endpoint | [[Edge RPC]] | `client.RPC.Call` |
| Provision an Edge endpoint | [[Edge Endpoints]] | `client.Edge.Create` |
| Receive entity change events | [[Webhooks]] | `client.Webhooks.Create` |

## Minimal application pattern

A production application usually separates construction, request lifetime, and domain operations. The following small pattern shows the separation without introducing a framework.

```go
type App struct {
    goldsky *goldsky.Client
}

func (a *App) ListPipelineNames(ctx context.Context) ([]string, error) {
    page, err := a.goldsky.Pipelines.List(ctx, goldsky.ListPipelinesOptions{PageSize: 100})
    if err != nil {
        return nil, err
    }

    names := make([]string, 0, len(page.Data))
    for _, pipeline := range page.Data {
        names = append(names, pipeline.Name)
    }
    return names, nil
}
```

Pass an inbound HTTP request’s context, a job’s context, or a context created with a specific deadline into the SDK. Avoid `context.Background()` deep inside reusable application code, because it prevents callers from cancelling slow work.

## Verify the installation with repository examples

If you have cloned the repository, run one of its self-contained examples from the repository root.

```bash
export GOLDSKY_API_KEY="your_project_api_token"
go run ./examples/01-list-pipelines
```

Examples make real Goldsky calls where stated, so use a non-production project or read-only operation when learning. The pipeline creation example is intentionally guarded with `GOLDSKY_RUN_MUTATIONS=1`.

## References

[1]: https://docs.goldsky.com/api-reference/overview "Goldsky API Reference overview"
[2]: https://github.com/tigusigalpa/goldsky-go/tree/main/examples "goldsky-go runnable examples"
[3]: https://docs.goldsky.com/rbac "Goldsky role-based access control"
