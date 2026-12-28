# 用量与余额

> Source: https://atptoken.ai/zh-cn/docs/console-api-usage/

`GET /api/quota/balance`

点数从账户分配到组织，再到工作区和项目（project）。**只有项目的余额会随请求变动**，每次请求完成后扣一次。组织与工作区的余额用来往下分配，只在分配或退回点数时变动。

## 查询余额

> **要轮询哪一个？**
>
> 要在登录期间监控余额、切换模型，请轮询 **`/api/quota/balance`**（三个 id 都要传），只有这个值会随每次请求更新。`billing/summary` 的汇总数据在几分钟内更新，适合报表，不适合实时决策。

### GET /api/quota/balance

查实时余额用这个端点。`proj_balance` 是项目的实时余额，每次请求完成后就会扣减；`proj_inflight` 是为进行中的请求预留的额度。

| 字段 | 类型 | 说明 |
|---|---|---|
| org_id | string · 必填 | 组织 id。 |
| workspace_id | string | 限定到某个工作区。 |
| project_id | string | 必须同时传 workspace_id；返回项目实时余额。 |

#### 请求

```bash
curl -sS "https://admin.atptoken.ai/api/quota/balance?org_id=<org>&workspace_id=<ws>&project_id=<proj>" \
  -H "Authorization: Bearer $TOKEN"
```

`$TOKEN` 是登录控制台后拿到的 session token，有效期约 2 小时；换成 `atp-` API 密钥会返回 `401`。获取方式见[控制台 API](https://atptoken.ai/zh-cn/docs/console-api.md) 的“验证”。

#### 响应

```json
{
  "org_id": "<org>",
  "workspace_id": "<ws>",
  "project_id": "<proj>",
  "proj_balance": 1250.5,
  "proj_inflight": 3.2
}
```

### GET /api/quota/status

同样返回三层余额，每层一块，但只有剩余点数。系统不记录最初分配了多少，所以没有使用率字段。

### GET /api/billing/wallet

调用者账号的套餐与点数余额。

## 查询用量

### GET /api/billing/summary

每月用量与计费汇总：指定 `period`（`YYYY-MM`，默认当前 UTC 月份）内各模型的 token 总量、请求数、计费用量与点数。涵盖该组织、工作区或项目下的**所有密钥**。

| 字段 | 类型 | 说明 |
|---|---|---|
| org_id | string · 必填 | 组织 id。 |
| period | string | `YYYY-MM`（UTC），默认当月。 |
| workspace_id / project_id | string | 缩小范围。 |

### GET /api/billing/usage-by-key

每月各 API 密钥用量。**只返回调用者本人创建的密钥**的用量；要看整个组织的用量，请用 `billing/summary`。

### GET /api/billing/usage-series

某个月的每日用量趋势（按 UTC 日期划分），支持 `interval` 与 `group_by`。和 usage-by-key 一样，只统计调用者本人创建的密钥。

### GET /api/quota/monthly

历史月结快照，月底生成。当月还没有月结，会额外附上一条 `is_current: true` 的临时数据。`months` 可传 1–24（默认 6），也可以用 `period` 查询某个月。

### GET /api/quota/history

原始 token 使用记录（ledger），支持用 `since` 和 `until` 限定时间，用 `cursor` 分页。

## 下一步

- [账务与充值](https://atptoken.ai/zh-cn/docs/console-api-billing.md) — 按次计费活动与充值记录。
- [请求记录](https://atptoken.ai/zh-cn/docs/console-api-logs.md) — 用来排查问题的逐条请求记录。
- [创建带预算上限的团队](https://atptoken.ai/zh-cn/docs/cb-budget-caps.md) — 给团队设置预算上限。
