# Configuration

Create one client and reuse it for the lifetime of your application. The
constructor performs no network calls.

```go
client, err := goldsky.NewClient(
    os.Getenv("GOLDSKY_API_KEY"),
    goldsky.WithTimeout(30*time.Second),
)
```

## Options

| Option | Default | Description |
| --- | --- | --- |
| `WithBaseURL(url)` | `https://api.goldsky.com/api/v1` | REST control-plane base URL. |
| `WithHTTPClient(h)` | 60 s timeout | Custom `*http.Client` (transport, proxy, timeouts). |
| `WithTimeout(d)` | 60 s | Timeout on the default client (ignored if `WithHTTPClient` is also used). |
| `WithUserAgent(ua)` | `goldsky-go/1.0.0` | User-Agent header. |
| `WithRetryPolicy(p)` | 3 attempts, 500 ms–30 s | Full retry policy. |
| `WithRetryMaxAttempts(n)` | 3 | Convenience: retry attempt count. |
| `WithRetryMutations()` | off | Opt in to retrying non-idempotent mutations. Unsafe. |
| `WithLogger(l)` | discard | Redacted diagnostic logger. |
| `WithEdgeAPIKey(key)` | — | Default Edge endpoint API key for `RPC`. Separate secret. |
| `WithEdgeBaseURL(url)` | `https://edge.goldsky.com/standard/evm` | Edge RPC base URL. |

## Two credentials

The REST project API token and the Edge endpoint API key are distinct secrets.
The REST token is sent as `Authorization: Bearer <token>`; the Edge key is sent
in the Edge RPC query string. See [security.md](security.md).

## Environment variables

The SDK does not read environment variables directly; configuration receives
resolved values once. A typical application reads them at startup:

```go
client, err := goldsky.NewClient(
    os.Getenv("GOLDSKY_API_KEY"),
    goldsky.WithEdgeAPIKey(os.Getenv("GOLDSKY_EDGE_API_KEY")),
)
```
