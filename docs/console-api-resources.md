# Resources & members

> Source: https://atptoken.ai/docs/console-api-resources/

`GET /api/orgs`

List your organizations, workspaces, projects, and members, and get the `org_id` / `workspace_id` / `project_id` values that every usage endpoint needs.

## Find your org, workspace and project IDs

```bash
curl -sS "https://admin.atptoken.ai/api/orgs" -H "Authorization: Bearer $TOKEN"
curl -sS "https://admin.atptoken.ai/api/workspaces?org=<org_id>" -H "Authorization: Bearer $TOKEN"
curl -sS "https://admin.atptoken.ai/api/projects?workspace=<workspace_id>" -H "Authorization: Bearer $TOKEN"
```

`$TOKEN` is the session token of a person signed in to the console. It lasts about 2 hours, and an `atp-` API key in its place returns `401`. See [Authentication](https://atptoken.ai/docs/console-api.md) for how to get it.

## Resource and member endpoints

| Endpoint | Returns |
|---|---|
| `GET /api/accounts/me` | Your account, plan and role flags. |
| `GET /api/orgs` · `GET /api/orgs/{id}` | Visible organizations (filter by name/type). |
| `GET /api/workspaces` · `GET /api/workspaces/{id}` | Workspaces, filterable by `org`. |
| `GET /api/projects` · `GET /api/projects/{id}` | Projects, filterable by `org` / `workspace`. The detail view includes the project's allowed-model list and credit. |
| `GET /api/org-members` | Members of an org (`orgId`). |
| `GET /api/workspace-members` | Members of a workspace (`workspaceId`). |
| `GET /api/project-members` | Members of a project (`projectId`). |

List endpoints use `limit` / `page` paging (`limit` capped at 100).

## Next steps

- [Usage & balance](https://atptoken.ai/docs/console-api-usage.md) — Pass these IDs to read balances and usage.
- [Workspaces & projects](https://atptoken.ai/docs/resources.md) — Create workspaces and projects and move credits between them.
- [Team & roles](https://atptoken.ai/docs/team.md) — Add people and assign them roles at the workspace or project level.
