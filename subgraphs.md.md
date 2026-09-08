# Subgraphs

Subgraphs are indexed blockchain data exposed over GraphQL. See
<https://docs.goldsky.com/subgraphs/introduction> and
<https://docs.goldsky.com/subgraphs/deploying-subgraphs>.

## Methods

| Method | Operation | Docs |
| --- | --- | --- |
| `Subgraphs.List` | `GET /subgraphs` | [listSubgraphs](https://api.goldsky.com/api/v1/docs#tag/Subgraphs/operation/listSubgraphs) |
| `Subgraphs.Get` | `GET /subgraphs/{name}` | [getSubgraph](https://api.goldsky.com/api/v1/docs#tag/Subgraphs/operation/getSubgraph) |
| `Subgraphs.SupportedChains` | `GET /subgraphs/supported-chains` | [listSubgraphChains](https://api.goldsky.com/api/v1/docs#tag/Catalogs/operation/listSubgraphChains) |
| `Subgraphs.GetVersion` | `GET /subgraphs/{name}/{version}` | [getSubgraphVersion](https://api.goldsky.com/api/v1/docs#tag/Subgraphs/operation/getSubgraphVersion) |
| `Subgraphs.UpdateVersion` | `PATCH /subgraphs/{name}/{version}` | [updateSubgraphVersion](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Lifecycle/operation/updateSubgraphVersion) |
| `Subgraphs.Logs` | `GET /subgraphs/{name}/{version}/logs` | [getSubgraphLogs](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Logs/operation/getSubgraphLogs) |
| `Subgraphs.Pause` | `PUT /subgraphs/{name}/{version}/pause` | [pauseSubgraph](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Lifecycle/operation/pauseSubgraph) |
| `Subgraphs.Resume` | `PUT /subgraphs/{name}/{version}/resume` | [resumeSubgraph](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Lifecycle/operation/resumeSubgraph) |
| `Subgraphs.SetTag` | `PUT /subgraphs/{name}/tags/{version}` | [setSubgraphTag](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Tags/operation/setSubgraphTag) |
| `Subgraphs.DeleteTag` | `DELETE /subgraphs/{name}/tags/{version}` | [deleteSubgraphTag](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Tags/operation/deleteSubgraphTag) |
| `Subgraphs.DeleteDeployment` | `DELETE /subgraphs/{name}/deployments/{version}` | [deleteSubgraphDeployment](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Deployments/operation/deleteSubgraphDeployment) |
| `Subgraphs.Deploy` | `PUT /subgraphs/{name}/deployments/{version}` | [deploySubgraph](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Deployments/operation/deploySubgraph) |
| `Subgraphs.WebhookEntities` | `GET /subgraphs/{name}/{version}/entities` | [listWebhookEntities](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Webhooks/operation/listWebhookEntities) |

## Lifecycle rules

- **Pause/resume targets a deployed version, not a moving tag.** A tag points at
  a version; pausing the tag is not meaningful. Pause the version the tag
  currently resolves to.
- **Deleting a deployment fails with HTTP 422** while it is referenced by a tag,
  pipeline, or webhook. Delete or move the references first.

## Deploy

`Subgraphs.Deploy` streams a compiled subgraph bundle as `multipart/form-data`
without buffering the whole zip in memory. The server accepts a maximum 50 MB
compressed bundle and 100 MB extracted bundle. `overwrite=1` is rejected by the
server; to replace a version, delete it and deploy again, or move a tag to it.

```go
f, err := os.Open("build.zip")
if err != nil { log.Fatal(err) }
defer f.Close()
s, err := client.Subgraphs.Deploy(ctx, "my-sub", "v1", goldsky.DeploySubgraphOptions{
    Bundle: f, BundleFilename: "build.zip",
})
```

## Pagination

Use `Subgraphs.NewSubgraphPager` for full iteration. See
[errors-retries-pagination.md](errors-retries-pagination.md).
