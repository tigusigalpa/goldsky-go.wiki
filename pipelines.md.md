# Pipelines

Turbo Pipelines are Goldsky's current-generation pipeline product. See
<https://docs.goldsky.com/turbo-pipelines/introduction>.

## Methods

| Method | Operation | Docs |
| --- | --- | --- |
| `Pipelines.List` | `GET /pipelines` | [listPipelines](https://api.goldsky.com/api/v1/docs#tag/Pipelines/operation/listPipelines) |
| `Pipelines.Create` | `POST /pipelines` | [createPipeline](https://api.goldsky.com/api/v1/docs#tag/Pipelines/operation/createPipeline) |
| `Pipelines.Get` | `GET /pipelines/{name}` | [getPipeline](https://api.goldsky.com/api/v1/docs#tag/Pipelines/operation/getPipeline) |
| `Pipelines.Delete` | `DELETE /pipelines/{name}` | [deletePipeline](https://api.goldsky.com/api/v1/docs#tag/Pipelines/operation/deletePipeline) |
| `Pipelines.Validate` | `POST /pipelines/validate` | [validatePipeline](https://api.goldsky.com/api/v1/docs#tag/Pipeline%20Authoring/operation/validatePipeline) |
| `Pipelines.Preview` | `POST /pipelines/preview` | [previewPipeline](https://api.goldsky.com/api/v1/docs#tag/Pipeline%20Authoring/operation/previewPipeline) |
| `Pipelines.Pause` | `PUT /pipelines/{name}/pause` | [pausePipeline](https://api.goldsky.com/api/v1/docs#tag/Pipeline%20Lifecycle/operation/pausePipeline) |
| `Pipelines.Resume` | `PUT /pipelines/{name}/resume` | [resumePipeline](https://api.goldsky.com/api/v1/docs#tag/Pipeline%20Lifecycle/operation/resumePipeline) |
| `Pipelines.Restart` | `PUT /pipelines/{name}/restart` | [restartPipeline](https://api.goldsky.com/api/v1/docs#tag/Pipeline%20Lifecycle/operation/restartPipeline) |
| `Pipelines.Logs` | `GET /pipelines/{name}/logs` | [getPipelineLogs](https://api.goldsky.com/api/v1/docs#tag/Pipeline%20Logs/operation/getPipelineLogs) |
| `Pipelines.ErrorCount` | `GET /pipelines/{name}/logs/error-count` | [getPipelineErrorCount](https://api.goldsky.com/api/v1/docs#tag/Pipeline%20Logs/operation/getPipelineErrorCount) |
| `Pipelines.Status` | `GET /pipelines/{name}/status` | [getPipelineStatus](https://api.goldsky.com/api/v1/docs#tag/Pipeline%20Status/operation/getPipelineStatus) |
| `Pipelines.State` | `GET /pipelines/{name}/state` | [getPipelineState](https://api.goldsky.com/api/v1/docs#tag/Pipeline%20Status/operation/getPipelineState) |

## Definition is intentionally open

`PipelineDefinition.Sources`, `Transforms`, and `Sinks` are `map[string]any`
because the OpenAPI contract leaves them open. Pass the documented fields
directly; the SDK does not impose a closed schema.

## Validation

`Pipelines.Validate` returns `valid`, `errors`, and `warnings` without creating
a pipeline. Pipeline names must match `^[a-z0-9-]{1,50}$`; the SDK validates
this convenience locally, but server validation is authoritative.

## Pagination

Use `Pipelines.NewPipelinePager` for full iteration. See
[errors-retries-pagination.md](errors-retries-pagination.md).
