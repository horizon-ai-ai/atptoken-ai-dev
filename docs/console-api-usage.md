# Usage & balance

> Source: https://atptoken.ai/docs/console-api-usage/

`GET /api/quota/balance`

Credits are allocated from the account to organizations, workspaces and projects. **Only the project balance changes with each request**: the Gateway charges it when the request finishes. Organization and workspace balances are allocation pools that change only when you allocate or refund.

## Read balances

> **Which endpoint should I poll?**
>
> To watch a balance or switch models while you're signed in, poll **`/api/quota/balance`** with all three ids. It is the only value updated on every request. `billing/summary` totals settle within minutes. Use them for reporting, not for deciding whether to let a request through.

### GET /api/quota/balance

Use this endpoint for the live balance. `proj_balance` is the project's live balance, charged as each request finishes; `proj_inflight` is the amount reserved by requests still running.

| Param | Type | Description |
|---|---|---|
| org_id | string · required | Organization id. |
| workspace_id | string | Adds workspace scope. |
| project_id | string | Requires workspace_id; returns the real-time project balance. |

#### Request

```bash
curl -sS "https://admin.atptoken.ai/api/quota/balance?org_id=<org>&workspace_id=<ws>&project_id=<proj>" \
  -H "Authorization: Bearer $TOKEN"
```

`$TOKEN` is the session token of a person signed in to the console. It lasts about 2 hours, and an `atp-` API key in its place returns `401`. See [Authentication](https://atptoken.ai/docs/console-api.md) for how to get it.

#### Response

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

Returns the same balances for all three levels, one block per level. Only the remaining balance is included: the credit model stores no "initial quota", so there is no usage-percentage field.

### GET /api/billing/wallet

Account-level plan and credit balance for the calling account.

## Read usage

### GET /api/billing/summary

Monthly usage and billing rollup: per-model token totals, request counts, metered quantities and credits for the chosen `period` (`YYYY-MM`, defaults to the current UTC month). It covers every key in the chosen org, workspace or project.

| Param | Type | Description |
|---|---|---|
| org_id | string · required | Organization id. |
| period | string | `YYYY-MM` (UTC). Defaults to current month. |
| workspace_id / project_id | string | Narrow the scope. |

### GET /api/billing/usage-by-key

Monthly usage per API key. **Returns only keys created by the calling user**, so it is a personal view. For an org-wide report, use `billing/summary`.

### GET /api/billing/usage-series

Daily usage trend for one month (UTC buckets), with `interval` and `group_by` options. Personal view, same as usage-by-key.

### GET /api/quota/monthly

Month-end snapshots, taken when each month closes, plus a generated `is_current: true` entry for the month still in progress. `months` 1–24 (default 6) or a single `period`.

### GET /api/quota/history

Raw token-usage ledger records with `since`/`until`/`cursor` paging.

## Next steps

- [Billing & top-ups](https://atptoken.ai/docs/console-api-billing.md) — Line-item billing events and top-up records.
- [Request logs](https://atptoken.ai/docs/console-api-logs.md) — Per-request records for debugging.
- [Set up a team with budget caps](https://atptoken.ai/docs/cb-budget-caps.md) — Set budget caps for a team.
