# 请求记录

> Source: https://atptoken.ai/zh-cn/docs/console-api-logs/

`GET /api/request-logs`

Gateway 会记录你的密钥发出的每一次请求，包括端点、模型、HTTP 状态、供应商结果、token 数与计费状态，**保留 7 天**。日志用来排查问题，对账请看[账务与充值](https://atptoken.ai/zh-cn/docs/console-api-billing.md)。

## 请求

```bash
curl -sS "https://admin.atptoken.ai/api/request-logs?org_id=<org>&limit=50&min_status=400" \
  -H "Authorization: Bearer $TOKEN"
```

`$TOKEN` 是登录控制台后拿到的 session token，有效期约 2 小时；换成 `atp-` API 密钥会返回 `401`。获取方式见[控制台 API](https://atptoken.ai/zh-cn/docs/console-api.md) 的“验证”。

## 参数

| 字段 | 类型 | 说明 |
|---|---|---|
| org_id | string · 必填 | 组织 id。 |
| workspace_id / project_id | string | 缩小范围。 |
| from / to | string | 时间范围。 |
| request_id | string | 查询某一次请求，填响应头 `x-request-id` 的值。 |
| unified_model_name / endpoint_url | string | 按模型或 API 路径筛选。 |
| min_status / max_status | integer | 例如 `min_status=400` 表示只看失败的请求。 |
| provider_id / provider_status / has_provider_error | — | 按供应商信息筛选。 |
| limit / cursor / sort_by | — | 分页与排序。 |

> **用请求 ID 排查问题**
>
> Gateway 的每个响应都带 `x-request-id` 响应头。`/v1/chat/completions` 和 `/v1/messages` 响应体里的 `id` 也是同一个值，其他端点不是。反馈问题时附上响应头里的值，技术支持就能直接找到对应的记录。

## 下一步

- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 失败请求的状态码代表什么、怎么处理。
- [账务与充值](https://atptoken.ai/zh-cn/docs/console-api-billing.md) — 计费活动，对账以它为准。
- [用量与记录](https://atptoken.ai/zh-cn/docs/monitoring.md) — 在控制台查看请求记录、用量与活动。
