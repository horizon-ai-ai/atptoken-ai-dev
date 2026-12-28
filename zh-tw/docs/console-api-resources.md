# 資源與成員

> Source: https://atptoken.ai/zh-tw/docs/console-api-resources/

`GET /api/orgs`

讀取組織、工作區和專案的資源樹。用量端點需要的 `org_id`／`workspace_id`／`project_id` 都從這裡取得。

## 查組織、工作區與專案 ID

```bash
curl -sS "https://admin.atptoken.ai/api/orgs" -H "Authorization: Bearer $TOKEN"
curl -sS "https://admin.atptoken.ai/api/workspaces?org=<org_id>" -H "Authorization: Bearer $TOKEN"
curl -sS "https://admin.atptoken.ai/api/projects?workspace=<workspace_id>" -H "Authorization: Bearer $TOKEN"
```

`$TOKEN` 是登入主控台後拿到的 session token，有效約 2 小時；換成 `atp-` API 金鑰會回 `401`。取得方式見[主控台 API](https://atptoken.ai/zh-tw/docs/console-api.md) 的「驗證」。

## 資源與成員端點

| 端點 | 回傳 |
|---|---|
| `GET /api/accounts/me` | 你的帳號、方案與角色旗標。 |
| `GET /api/orgs` · `GET /api/orgs/{id}` | 可見的組織（可依名稱／類型過濾）。 |
| `GET /api/workspaces` · `GET /api/workspaces/{id}` | 工作區，可依 `org` 過濾。 |
| `GET /api/projects` · `GET /api/projects/{id}` | 專案，可依 `org`／`workspace` 過濾；明細裡有專案允許的模型與點數。 |
| `GET /api/org-members` | 組織成員（`orgId`）。 |
| `GET /api/workspace-members` | 工作區成員（`workspaceId`）。 |
| `GET /api/project-members` | 專案成員（`projectId`）。 |

列表端點以 `limit`／`page` 分頁（`limit` 上限 100）。

## 下一步

- [用量與餘額](https://atptoken.ai/zh-tw/docs/console-api-usage.md) — 帶入這些 ID 查詢餘額與用量。
- [工作區與專案](https://atptoken.ai/zh-tw/docs/resources.md) — 建立工作區與專案，並調動兩者之間的點數。
- [團隊與角色](https://atptoken.ai/zh-tw/docs/team.md) — 加入成員，並在工作區或專案層級指派角色。
