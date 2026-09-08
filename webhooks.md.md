# Webhooks

Subgraph webhooks POST row-change events to your URL. See
<https://docs.goldsky.com/subgraphs/webhooks>.

## Methods

| Method | Operation | Docs |
| --- | --- | --- |
| `Webhooks.List` | `GET /subgraphs/webhooks` | [listWebhooks](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Webhooks/operation/listWebhooks) |
| `Webhooks.Create` | `POST /subgraphs/webhooks` | [createWebhook](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Webhooks/operation/createWebhook) |
| `Webhooks.Delete` | `DELETE /subgraphs/webhooks/{name}` | [deleteWebhook](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Webhooks/operation/deleteWebhook) |
| `Subgraphs.WebhookEntities` | `GET /subgraphs/{name}/{version}/entities` | [listWebhookEntities](https://api.goldsky.com/api/v1/docs#tag/Subgraph%20Webhooks/operation/listWebhookEntities) |

## One-time secret

`Webhooks.Create` returns `webhook_secret` **once**. It is not available from
any other endpoint. Store it immediately. The secret is sent back to you on
every delivery as the `goldsky-webhook-secret` header.

## Verifying deliveries

Verify the header in constant time. Goldsky does not document an HMAC signature
format, so the SDK performs a direct constant-time comparison only.

```go
if !goldsky.VerifyWebhookRequest(r, storedSecret) {
    http.Error(w, "invalid secret", http.StatusUnauthorized)
    return
}
```

See [security.md](security.md) and [edge.md](edge.md) for the Edge API key, a
separate secret.

## Retry bounds

`num_retries` is 0-10; `retry_interval_seconds` and `retry_timeout_seconds` are
>= 1. The SDK validates these conveniences locally; server validation is
authoritative.
