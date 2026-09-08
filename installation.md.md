# Installation

Requires Go 1.22 or later.

```bash
go get github.com/tigusigalpa/goldsky-go
```

```go
import goldsky "github.com/tigusigalpa/goldsky-go"
```

The package has zero third-party runtime dependencies; it uses only the Go
standard library. See [configuration.md](configuration.md) for client setup and
[rest-api.md](rest-api.md) for the REST control plane.

## Go compatibility

The module declares `go 1.22`. It does not depend on unreleased language
features. See the root `go.mod` for the exact directive.
