# 账务与充值

> Source: https://atptoken.ai/zh-cn/docs/console-api-billing/

`GET /api/billing/events`

读取计费活动与充值记录、轮询结账状态、获取付款链接，以及查询人工点数调整历史。

## 计费活动

### GET /api/billing/events

逐条列出计费活动，对应控制台里 90 天的账本（ledger）视图。可按时间范围、模态、模型、计费状态、密钥或 request id 筛选，用 `cursor` 分页。

| 字段 | 类型 | 说明 |
|---|---|---|
| org_id | string · 必填 | 组织 id。 |
| from / to | string | 时间范围（ISO 8601）。 |
| modality / unified_model_name | string | 按模态或模型筛选。 |
| billing_status | string | 例如 billed、pending、unbilled。 |
| api_key_doc_id / request_id | string | 只看某把密钥或某次请求。 |
| limit / cursor | — | 分页。 |

## 充值与结账

### GET /api/billing/topups

调用者账号的充值记录（账本数据加上实时付款状态）。

### GET /api/billing/topup-status

用 `session_id` 轮询单笔充值的到账状态。

### GET /api/billing/checkout-url

按 `sku` 返回付款链接 URL，和控制台的充值按钮作用相同。

## 人工点数调整

### GET /api/me/manual-credit-history

自己账号的人工点数调整历史（发放、更正），支持按 `action` 和时间范围筛选，用 offset 分页。

## 下一步

- [用量与余额](https://atptoken.ai/zh-cn/docs/console-api-usage.md) — 实时余额与每月用量。
- [充值与钱包](https://atptoken.ai/zh-cn/docs/topup.md) — 在账单页给按量付费（PAYG）钱包充值。
- [点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md) — 一个点数值多少钱，以及点数怎么分配到项目。
