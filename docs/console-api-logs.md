# Request logs

> Source: https://atptoken.ai/docs/console-api-logs/

`GET /api/request-logs`

For every request made with your keys, the Gateway logs the endpoint, model, HTTP status, provider result, token counts and billing status. **Logs are kept for 7 days** and are meant for debugging. To reconcile bills, use [billing events](https://atptoken.ai/docs/console-api-billing.md).

## Request

```bash
curl -sS "https://admin.atptoken.ai/api/request-logs?org_id=<org>&limit=50&min_status=400" \
  -H "Authorization: Bearer $TOKEN"
```

`$TOKEN` is the session token of a person signed in to the console. It lasts about 2 hours, and an `atp-` API key in its place returns `401`. See [Authentication](https://atptoken.ai/docs/console-api.md) for how to get it.

## Parameters

| Param | Type | Description |
|---|---|---|
| org_id | string · required | Organization id. |
| workspace_id / project_id | string | Narrow the scope. |
| from / to | string | Time range. |
| request_id | string | Look up one request by the `x-request-id` value of its response. |
| unified_model_name / endpoint_url | string | Filter by model or API path. |
| min_status / max_status | integer | e.g. `min_status=400` for failures only. |
| provider_id / provider_status / has_provider_error | — | Filter by provider, provider status, or provider errors. |
| limit / cursor / sort_by | — | Paging and ordering. |

> **Tracing an error**
>
> Every gateway response carries an `x-request-id` header. On `/v1/chat/completions` and `/v1/messages` the `id` in the body is the same value; on other endpoints it is not. Include the header value when you report an issue so support can find the exact log entry.

## Next steps

- [Error codes](https://atptoken.ai/docs/errors.md) — What a failed request's status code means and how to fix it.
- [Billing & top-ups](https://atptoken.ai/docs/console-api-billing.md) — Billing events, the source of truth for charges.
- [Usage & logs](https://atptoken.ai/docs/monitoring.md) — Request logs, usage and activity in the Console.
