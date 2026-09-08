# API coverage

All 40 Goldsky REST operations are implemented. The canonical, machine-readable
coverage map lives at `docs/api-coverage.md` in the repository, mapping every
operation to its Go method, request struct, response model, test, and exact
documentation URL.

See:

- [`docs/api-coverage.md`](../docs/api-coverage.md) — full coverage table.
- [rest-api.md](rest-api.md) — service grouping.
- [pipelines.md](pipelines.md), [subgraphs.md](subgraphs.md),
  [webhooks.md](webhooks.md), [edge.md](edge.md) — per-resource guides.

## OpenAPI snapshot

| Field | Value |
| --- | --- |
| Source | <https://api.goldsky.com/api/v1/docs/openapi.json> |
| `info.version` | `1.2.0` |
| Operations | 40 |
| Snapshot date | 2026-09-08 |
| Local fixture | `testdata/openapi/openapi.json` |

At build time the live spec matched the manifest exactly; no delta was found.
