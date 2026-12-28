# 资源与成员

> Source: https://atptoken.ai/zh-cn/docs/console-api-resources/

`GET /api/orgs`

读取组织、工作区和项目的资源树。用量端点需要的 `org_id`、`workspace_id` 与 `project_id` 都从这里获取。

## 查组织、工作区与项目 ID

```bash
curl -sS "https://admin.atptoken.ai/api/orgs" -H "Authorization: Bearer $TOKEN"
curl -sS "https://admin.atptoken.ai/api/workspaces?org=<org_id>" -H "Authorization: Bearer $TOKEN"
curl -sS "https://admin.atptoken.ai/api/projects?workspace=<workspace_id>" -H "Authorization: Bearer $TOKEN"
```

`$TOKEN` 是登录控制台后拿到的 session token，有效期约 2 小时；换成 `atp-` API 密钥会返回 `401`。获取方式见[控制台 API](https://atptoken.ai/zh-cn/docs/console-api.md) 的“验证”。

## 资源与成员端点

| 端点 | 返回 |
|---|---|
| `GET /api/accounts/me` | 你的账号、套餐与角色标识。 |
| `GET /api/orgs` · `GET /api/orgs/{id}` | 你能看到的组织，可按名称或类型筛选。 |
| `GET /api/workspaces` · `GET /api/workspaces/{id}` | 工作区，可按 `org` 筛选。 |
| `GET /api/projects` · `GET /api/projects/{id}` | 项目，可按 `org` 或 `workspace` 筛选；详情里有项目的可用模型与点数。 |
| `GET /api/org-members` | 组织成员（`orgId`）。 |
| `GET /api/workspace-members` | 工作区成员（`workspaceId`）。 |
| `GET /api/project-members` | 项目成员（`projectId`）。 |

列表端点用 `limit` 和 `page` 分页（`limit` 最大 100）。

## 下一步

- [用量与余额](https://atptoken.ai/zh-cn/docs/console-api-usage.md) — 用这些 ID 查询余额与用量。
- [工作区与项目](https://atptoken.ai/zh-cn/docs/resources.md) — 创建工作区与项目，并在它们之间转移点数。
- [团队与角色](https://atptoken.ai/zh-cn/docs/team.md) — 添加成员，并在工作区或项目层级分配角色。
