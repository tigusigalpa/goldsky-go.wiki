Goldsky Subgraphs provide indexed blockchain data with GraphQL endpoints. The SDK’s `Subgraphs` service manages the control-plane lifecycle: discovering chains, listing versions, deploying a compiled bundle, moving tags, setting endpoint exposure, inspecting logs, and pausing or resuming versions.

Subgraph **versions** are deployments such as `1.0.0`; **tags** are movable names such as `prod` that point to a target version. Lifecycle actions such as pause and resume operate on a deployed version, not a moving tag.

## Discover supported chains and resources

Before building a deployment workflow, discover the current supported subgraph chains from the API rather than hard-coding a stale list.

```go
chains, err := client.Subgraphs.SupportedChains(ctx)
if err != nil {
    return err
}
for _, chain := range chains.Data.SupportedChains {
    fmt.Println(chain)
}
```

The equivalent catalog call is `client.Catalogs.SupportedSubgraphChains(ctx)`. To enumerate what exists in the project, list a page or use the cancellation-aware pager.

```go
pager := client.Subgraphs.NewSubgraphPager(goldsky.ListSubgraphsOptions{PageSize: 100})
for {
    page, err := pager.NextPage(ctx)
    if err != nil {
        return err
    }
    for _, subgraph := range page.Data {
        fmt.Printf("%s/%s: %s (%s)\n", subgraph.Name, subgraph.Version, subgraph.Status, subgraph.Health)
    }
    if !page.HasMore() {
        break
    }
}
```

`Get(ctx, name)` retrieves versions and tags for a named subgraph, while `GetVersion(ctx, name, versionOrTag)` retrieves a particular deployment or tag view. Both return `Page[Subgraph]` because a name can have multiple relevant versions.

## Read health and synchronization status

A `Subgraph` has both lifecycle and indexing dimensions.

| Field | Meaning |
| --- | --- |
| `Status` | Lifecycle state: known values are `ACTIVE` and `PAUSED`. |
| `Health` | Indexing health: known values are `HEALTHY`, `UNHEALTHY`, `FAILED`, or `UNKNOWN`. |
| `Synced` | Whether indexing has caught up. |
| `Deployments` | Deployment details, including fatal and non-fatal errors. |
| `IndexingProgress` | Per-network progress and block positions when present. |
| `GraphQLEndpoint` / `PrivateGraphQLEndpoint` | Endpoint URLs reported by Goldsky. |

A subgraph may be active but not yet synchronized. Build readiness checks around the fields that match your workload, for example `Status == ACTIVE`, `Health == HEALTHY`, and `Synced == true`.

## Deploy a compiled bundle

`Deploy` streams a zip bundle using `multipart/form-data`. It does not buffer the whole archive in memory. Goldsky accepts a maximum **50 MB compressed** bundle and **100 MB extracted** bundle. The SDK requires a non-nil bundle reader and file name.

```go
bundle, err := os.Open("build.zip")
if err != nil {
    return err
}
defer bundle.Close()

subgraph, err := client.Subgraphs.Deploy(ctx, "dex-analytics", "1.2.0", goldsky.DeploySubgraphOptions{
    Bundle:         bundle,
    BundleFilename: "build.zip",
    Description:    "DEX analytics subgraph release 1.2.0",
})
if err != nil {
    return err
}
fmt.Printf("deployed %s/%s\n", subgraph.Name, subgraph.Version)
```

`overwrite=1` is rejected by Goldsky and the SDK fails it locally. To replace a version, delete an unreferenced deployment and deploy again, or deploy a new version and move a tag. Optional deployment fields support grafting, starting at a specific block, descriptions, and advanced shard selection. Confirm the product semantics before using graft options.[1]

> **Streaming safety:** deployment readers cannot be replayed safely. The SDK never automatically retries a multipart deployment. If the call fails after the request may have reached Goldsky, first query the version to determine whether it was accepted. Reopen the bundle before any manual retry.

## Manage tags for stable consumer endpoints

A tag lets clients use a stable name while deployments evolve. Set or move a tag by passing the target version.

```go
updated, err := client.Subgraphs.SetTag(ctx, "dex-analytics", "prod", goldsky.SetSubgraphTagRequest{
    TargetVersion: "1.2.0",
})
if err != nil {
    return err
}
fmt.Printf("tag now points to %s\n", updated.Tag.TargetVersion)
```

A tag is appropriate for a production GraphQL endpoint because it decouples clients from the release number. Treat tag movement as a production release: verify health and synchronization first, then observe query behavior after the cutover.

## Control public and private endpoint exposure

Goldsky supports public and private GraphQL endpoints for subgraph versions and tags. New subgraphs default to public enabled and private disabled. The SDK changes exposure with `UpdateVersion`; use pointer fields so that omitted properties remain unchanged.

```go
publicEnabled := false
privateEnabled := true
updated, err := client.Subgraphs.UpdateVersion(ctx, "dex-analytics", "prod", goldsky.UpdateSubgraphVersionRequest{
    PublicEndpointEnabled:  &publicEnabled,
    PrivateEndpointEnabled: &privateEnabled,
})
if err != nil {
    return err
}
fmt.Println(updated.PublicEndpointEnabled, updated.PrivateEndpointEnabled)
```

Private endpoints require a project Bearer token. Public endpoints are openly queryable and have a documented default limit of 50 requests per 10 seconds. Use a tag, enable only the intended endpoint type, and follow [[GraphQL]] for secure consumer access.[2]

## Logs and lifecycle

Fetch indexing logs with cursor, time, text, direction, and level filters.

```go
logs, err := client.Subgraphs.Logs(ctx, "dex-analytics", "1.2.0", goldsky.SubgraphLogsOptions{
    LogLevels: "ERROR,WARN",
    Direction: "desc",
    Search:    "mapping",
})
if err != nil {
    return err
}
for _, record := range logs.Data.Results {
    fmt.Printf("%s [%s] %s\n", record.Timestamp, record.Level, record.Text)
}
```

Pause and resume target a **version**.

```go
if err := client.Subgraphs.Pause(ctx, "dex-analytics", "1.2.0"); err != nil {
    return err
}
if err := client.Subgraphs.Resume(ctx, "dex-analytics", "1.2.0"); err != nil {
    return err
}
```

## Delete with dependency awareness

`DeleteTag` removes a tag. `DeleteDeployment` removes a deployment. Goldsky returns HTTP 422 when a deployment is still referenced by a tag, pipeline, or webhook. Remove or move dependencies first, and handle 422 as a dependency-resolution workflow rather than a reason for blind retry.

## Discover webhook-able entities

Before creating a Subgraph entity webhook, ask the version what entity tables and columns it exposes.

```go
entities, err := client.Subgraphs.WebhookEntities(ctx, "dex-analytics", "prod")
if err != nil {
    return err
}
for _, entity := range entities.Data.Entities {
    fmt.Println(entity.Name, entity.Rows)
}
```

Continue with [[Webhooks]] for delivery configuration and receiver design.

## References

[1]: https://docs.goldsky.com/subgraphs/deploying-subgraphs "Goldsky deploying subgraphs guide"
[2]: https://docs.goldsky.com/subgraphs/graphql-endpoints "Goldsky GraphQL endpoints"
[3]: https://docs.goldsky.com/subgraphs/tags "Goldsky subgraph tags"
[4]: https://api.goldsky.com/api/v1/docs "Goldsky interactive API reference"
