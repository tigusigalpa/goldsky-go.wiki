`goldsky-go` 1.0.0 is the initial public release and is built against Goldsky REST API v1.2.0. This page explains how to update an application safely and how maintainers should respond when Goldsky changes the REST contract.

## Application upgrade checklist

Before upgrading a production integration, review the release notes and change log, then run your existing tests against the candidate version.

| Step | Why it matters |
| --- | --- |
| Read `CHANGELOG.md` and release notes. | Identifies behavior, model, or compatibility changes. |
| Run `go get github.com/tigusigalpa/goldsky-go@<version>`. | Updates the module deliberately. |
| Run `go mod tidy` and `go test ./...`. | Confirms compile and dependency consistency. |
| Test against a non-production Goldsky project. | Detects changes in live resource behavior safely. |
| Recheck credential loading, retry policy, and request deadlines. | Prevents an upgrade from changing operational assumptions. |
| Deploy gradually and watch error classes and latency. | Makes rollback and diagnosis easier. |

Use a fixed version for services where reproducibility matters. Let a dependency-management process, not an unreviewed `@latest` update, decide when production consumes a new release.

## Semantic-versioning expectations

The SDK follows semantic versioning.

| Change class | Versioning expectation |
| --- | --- |
| Public method signature or exported struct-field breaking change | Major version bump. |
| New method, option, or model field | Non-breaking minor release. |
| Documentation, test, or internal implementation fix without public API break | Patch release. |

Adding model fields can be non-breaking in Go, but application code should still be resilient to unknown server enum values and newly populated fields.

## Why some models are intentionally flexible

Goldsky’s pipeline definition is not a static SDK-owned schema. Sources, transforms, and sinks are exposed as `map[string]any`, and pipeline state is returned as `json.RawMessage`. This means an additive nested Goldsky field does not require a library release merely to preserve it.

Likewise, lifecycle enum types are strings. The SDK gives constants for known values while retaining unknown wire values instead of failing to decode. Write switches with a deliberate default branch:

```go
switch pipeline.Status {
case goldsky.PipelineStatusRunning:
    // expected operational state
case goldsky.PipelineStatusFailed:
    // alert or remediate
case goldsky.PipelineStatusPaused:
    // intentional or unexpected pause
case goldsky.PipelineStatusUnknown:
    // known explicit unknown state
default:
    // Future server value: record and handle safely.
    log.Printf("unrecognized pipeline status %q", pipeline.Status)
}
```

## Responding to a Goldsky OpenAPI change

For maintainers, the live OpenAPI specification is authoritative. The repository keeps a snapshot and a full coverage manifest in `docs/api-coverage.md`.

1. Download the current specification.

   ```bash
   curl -sSL https://api.goldsky.com/api/v1/docs/openapi.json \
     -o testdata/openapi/openapi.json
   ```

2. Record the new `info.version` and fetch date in the coverage map.
3. Compare every path, HTTP verb, operation ID, parameter, request body, and response shape to the existing manifest.
4. Implement changed or new operations and update models while preserving documented backward compatibility.
5. Update contract tests, targeted behavior tests, the coverage map, and this wiki where user behavior changed.
6. Run `go test ./...` and inspect the diff before releasing.

A change in an external OpenAPI specification is not automatically a library patch. It may affect retry safety, resource semantics, credential handling, or public model behavior. Review it as an API design change.

## Upgrade-safe application patterns

| Pattern | Benefit |
| --- | --- |
| Branch on `ProblemDetails.Type` or status helpers, not response prose. | Human-readable details may change. |
| Handle unknown enum values in a default branch. | Additive server states do not cause an application panic. |
| Decode raw state into an application-owned struct only where needed. | Limits coupling to an open schema. |
| Use tags for consumer GraphQL URLs. | New subgraph versions can be promoted without editing consumers. |
| Reconcile mutations after ambiguous transport failures. | Avoids duplicate effects during retry or rollback. |
| Keep Edge keys and project tokens in different secret references. | Enables least-privilege rotation and containment. |

## Moving a subgraph consumer between versions

A safe release sequence is usually: deploy a new version, wait for health and synchronization, test it through a version endpoint, move a stable tag, then observe production queries. If a rollback is needed, move the tag back to the prior healthy version. See [[Subgraphs]] and [[GraphQL]].

## References

[1]: https://github.com/tigusigalpa/goldsky-go/blob/main/CHANGELOG.md "goldsky-go changelog"
[2]: https://github.com/tigusigalpa/goldsky-go/blob/main/docs/upgrading.md "goldsky-go upstream upgrade guidance"
[3]: https://api.goldsky.com/api/v1/docs/openapi.json "Goldsky API OpenAPI specification"
