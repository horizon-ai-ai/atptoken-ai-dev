# 控制台 API

> Source: https://atptoken.ai/zh-cn/docs/console-api/

ATP Token 控制台里能看到的数据，都能用 REST API 查询，地址是 `https://admin.atptoken.ai/api`。可以查实时余额、每月各模型用量、计费活动、模型目录，以及组织、工作区、项目（project）的结构，用来出报表、对账，或在登录期间监控余额、切换模型。

完整规格见在线 Swagger：[admin.atptoken.ai/api/docs](https://admin.atptoken.ai/api/docs)，始终与线上实现一致，下面各页的每个端点都能在那里直接调试。另有一份静态版本 [/openapi.json](https://atptoken.ai/openapi.json)，含 operation ID 和类型化参数，方便智能体读取。

## 验证

> **两种凭证，不要混用**
>
> **`atp-` API 密钥**只用于数据面（`api.atptoken.ai` 的 chat、媒体与 embeddings）。控制台 API 用的是**真人登录后获取的 session token**。用 `atp-` 密钥请求控制台 API，任何端点都返回 `401`。

### 需要真人登录

`POST /api/users/login` 的请求体必须带人机验证的结果，而这个结果只能在浏览器里生成。控制台 API 没有 API 密钥和服务账号，也没有供机器登录的端点。这几页里的每次调用，用的都是真人在 [atptoken.ai](https://atptoken.ai) 登录后拿到的 session token。

用登录页的 Google 或 GitHub 按钮登录时，不需要这道验证；第一次把 Google 或 GitHub 关联到账号时则需要验证。

在浏览器登录后，控制台会把 session token 存在 `localStorage` 的 `atp_token` 里，也就是下面示例中的 `$TOKEN`。这是 Bearer token，有效期约 **2 小时**，调用 `POST /api/users/logout` 可以提前让它失效。

### 哪些事做不了

token 过期后，需要有人重新登录，脚本不能自动续期。控制台 API 适合在登录期间完成的工作，例如出报表、对账、排查一次失败的请求，不适合长期无人值守的服务。

如果需要完全不依赖 session 的消费上限，请用点数分配，不要靠监控余额：项目从分到的点数里扣款，用完后 Gateway 会拒绝新的请求。见[创建带预算上限的团队](https://atptoken.ai/zh-cn/docs/cb-budget-caps.md)。

## 轮询余额、切换模型

最常见的用法：监控项目的实时余额，低于阈值就换成单价较低的模型。程序只能运行到 session token 过期为止。

```bash
# $TOKEN is one signed-in person's session token (see Authentication)

# 1) Real-time project balance (Redis-backed, reflects every request instantly)
curl -sS "https://admin.atptoken.ai/api/quota/balance?org_id=<org>&workspace_id=<ws>&project_id=<proj>" \
  -H "Authorization: Bearer $TOKEN"

# 2) Current-month usage per model
curl -sS "https://admin.atptoken.ai/api/billing/summary?org_id=<org>" \
  -H "Authorization: Bearer $TOKEN"
```

## 查自己的 ID

多数端点需要 `org_id`、`workspace_id`、`project_id` 查询参数，用下面的端点可以查到：

```bash
curl -sS "https://admin.atptoken.ai/api/orgs" -H "Authorization: Bearer $TOKEN"
curl -sS "https://admin.atptoken.ai/api/workspaces?org=<org_id>" -H "Authorization: Bearer $TOKEN"
curl -sS "https://admin.atptoken.ai/api/projects?workspace=<workspace_id>" -H "Authorization: Bearer $TOKEN"
```

## 端点分组

- [用量与余额](https://atptoken.ai/zh-cn/docs/console-api-usage.md)：实时余额、每月用量、各密钥用量、趋势、钱包
- [账务与充值](https://atptoken.ai/zh-cn/docs/console-api-billing.md)：计费活动、充值记录、结账链接、点数调整历史
- [模型目录](https://atptoken.ai/zh-cn/docs/console-api-models.md)：平台上各模态的模型清单（chat、image、video、audio、embedding、decision、prompt）
- [资源与成员](https://atptoken.ai/zh-cn/docs/console-api-resources.md)：组织、工作区、项目、成员、我的账号
- [请求记录](https://atptoken.ai/zh-cn/docs/console-api-logs.md)：每次请求的记录（保留 7 天）

## 错误

- 400 — 缺少参数或格式错误（多数端点必须传 `org_id`）。
- 400 — `POST /api/users/login` 返回 `captcha_required` 或 `captcha_invalid`：人机验证没有通过。脚本无法通过，请在浏览器登录。
- 401 — 没带 session token 或 token 已过期，或误用了 `atp-` API 密钥。
- 403 — 登录有效，但没有这个范围的访问权限。
- 404 — 在你有权限的范围内找不到该资源。

## 下一步

- [用量与余额](https://atptoken.ai/zh-cn/docs/console-api-usage.md) — 读取项目实时余额与每月用量。
- [资源与成员](https://atptoken.ai/zh-cn/docs/console-api-resources.md) — 查出多数端点需要的组织、工作区与项目 ID。
- [请求记录](https://atptoken.ai/zh-cn/docs/console-api-logs.md) — 按状态码或 request ID 查找失败的请求。
