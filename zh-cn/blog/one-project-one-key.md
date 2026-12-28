# 大模型 API 密钥怎么管：一个项目一把密钥

> 来源: https://atptoken.ai/zh-cn/blog/one-project-one-key/
> 发表于: 2026-08-07 · 作者: Hung Chien (技术商务经理)

一个项目用一把 API 密钥，轮换、撤销、查花费都只影响一个服务；多个服务共用一把，撤销一次就全部停摆。附各环境的密钥存放位置和 30 天迁移步骤。

## 重点摘要

- 每个服务都有自己的项目和密钥，撤销、轮换或查花费都只涉及这一个服务。
- OpenAI 建议每位成员使用各自的 API 密钥，并且不要把密钥放在客户端代码里；生产服务要用自己专属的密钥，这样有人离职时服务才不会中断。
- 从共用密钥迁移出来大约需要 30 天：盘点调用方、创建项目、先切换非生产环境，再逐个切换生产服务，最后撤销旧密钥。

管理大模型 API 的密钥，要先定好几件事：谁能拿到密钥、每把密钥能用什么、存在哪里、怎么轮换和撤销。在生产环境里，稳妥的做法是一个项目一把密钥：每个服务有自己的项目，密钥沿用项目的模型清单和预算。

## 共用密钥出问题的三种情况

### 已离职的外包工程师

一位外包工程师用公司唯一的 API 密钥做 RAG 原型，密钥放在本地的 `.env` 文件里，周五离职。客服机器人、每晚的摘要任务和内部的 Slack 助手，用的也是这把密钥。当天下午撤销它，三个服务一起挂；不撤销，等于一位已离职的外包手里还有一把能用的密钥。多数团队会说“下个 sprint 再轮换”，而下个 sprint 总是排满。

如果一个项目一把密钥，这位外包拿到的就只是自己沙箱项目的密钥，撤销它不影响其他服务。

### 被推到公开仓库的密钥

有人把带密钥的配置文件提交到了公开仓库。拿到密钥的人发出的请求，都算在你的账单上；而且所有服务用的是同一把密钥，在用量数据里，对方的请求和你的看起来完全一样。处理方式和外包的情况相同，也同样要停一次服务。

### 没人说得清的花费暴涨

月度账单翻了一倍。从供应商的仪表盘能看出哪个模型用量上升，但所有请求用的都是同一把密钥，没人能说清是哪个产品造成的。财务要求按产品拆分费用，工程师只好花两天比对各个服务日志的时间戳。

## 各家厂商的建议

OpenAI 的 [API 密钥安全最佳实践](https://help.openai.com/en/articles/5112595-best-practices-for-api-key-safety)建议每位团队成员使用各自的 API 密钥，定期轮换并设置过期时间，不要把密钥放在客户端代码里。OpenAI 还建议把 staging 与生产环境分成不同项目，各自设置上限（[生产环境最佳实践](https://developers.openai.com/api/docs/guides/production-best-practices)）。Anthropic 可以把 API 密钥限定在单个 Console [工作区](https://platform.claude.com/docs/en/manage-claude/workspaces)。Vercel AI Gateway 的密钥可以同时设置预算与过期时间，适合发给有明确结束日期的外包人员（[Vercel 预算](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets)）。

个人密钥解决的是人员离职的问题。生产服务不应该用某个人的密钥，否则移除这个人，服务也会跟着停。实际可行的分法是：个人沙箱用个人密钥，每个已部署的服务各用一把项目密钥。

## 密钥怎么发放

1. **每个服务、每个环境各建一个项目。** `support-bot-prod` 与 `support-bot-staging` 是两个独立项目，各有各的密钥。
2. 服务使用项目密钥，一个项目一个。要做实验的人用自己的沙箱项目。
3. 密钥按“服务、环境、签发月份”命名，例如 `support-bot-prod-2026-10`，在日志或仓库里发现时能直接对应到负责人。
4. 密钥从控制台直接存进密钥管理工具（secret manager），不要贴到聊天、工单或文档里。
5. 轮换时让新旧密钥并存一段时间：在同一个项目里创建新密钥、部署、确认流量已经切过去，再撤销旧的。

## 各环境的密钥放在哪里

| 环境 | 项目 | 密钥存放位置 | 谁能读取 |
|---|---|---|---|
| 生产服务 | `support-bot-prod` | 云端 secret manager，部署时注入为环境变量 | 该服务的运行身份 |
| Staging | `support-bot-staging` | 同一个 secret manager，不同的 secret 路径 | Staging 部署角色 |
| CI 评测 | `ci-evals` | CI 的 secret 存储（例如 GitHub Actions secrets） | 只有 pipeline |
| 本地开发 | `dev-<name>` 沙箱 | 列入 `.gitignore` 的 `.env` 文件 | 该开发者 |
| 编程智能体 | `agent-<name>` 沙箱 | shell 中的 `ANTHROPIC_AUTH_TOKEN`，或 `~/.claude/settings.json` 的 `env` 字段（[在 ATP 上运行 Claude Code](https://atptoken.ai/zh-cn/docs/cb-claude-code)） | 该开发者 |
| 浏览器或移动 App | 无 | 不存放。App 调用你的后端，由后端持有密钥 | 只有后端 |

## 密钥在 ATP Token 里归谁管、怎么撤销

ATP Token 分四层：组织、工作区、项目、密钥（[设置组织](https://atptoken.ai/zh-cn/docs/console-setup)）。一把密钥只属于一个项目，并继承该项目的可用模型与点数余额。模型权限设在项目上，不设在密钥上，所以同一个项目里的两把密钥，能调用的模型总是相同。

创建密钥时，向导会让你填写名称、选择工作区与项目，也可以顺便分配一些初始点数。密钥以 `atp-` 开头，共 92 个字符，完整密钥只在创建时显示一次，之后只能看到前缀（[管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys)）。API 密钥页面列出组织内所有工作区与项目的每一把密钥，可按名称或前缀搜索。密钥撤销后立即失效，并保留在列表中供审计。

查花费时，用量页面按模型和密钥显示点数与 token，请求记录则记录每次调用的模型、状态、token 数与请求 ID（[用量与记录](https://atptoken.ai/zh-cn/docs/monitoring)）。请求记录只保留 7 天，出事后要尽快检查可疑的密钥。网关在转发请求前会去掉你的 `atp-` 密钥，上游供应商看不到它（[运作方式](https://atptoken.ai/zh-cn/docs/how-it-works)）。

谁能做什么由角色决定：管理员（Admin）管理成员、资源、密钥与点数分配，成员（Member）只能使用自己有权限的内容（[团队与角色](https://atptoken.ai/zh-cn/docs/team)）。

## 迁移流程：从共用密钥换成项目密钥

| 时间 | 步骤 | 完成标准 |
|---|---|---|
| 第 1 天 | 在代码仓库、CI secrets 和 secret manager 中搜索共用密钥的前缀，列出每个调用方并指定负责人。 | 每个调用方旁边都有一个名字 |
| 第 2–3 天 | 每个调用方建一个项目，选定可用模型、分配小额预算、发密钥。 | 每个项目的密钥都已放进 secret manager |
| 第 4–10 天 | 先迁非生产环境：staging、CI、沙箱。在 ATP 上要改的是 base URL、`atp-` 密钥和模型 ID（[从 OpenAI 迁移](https://atptoken.ai/zh-cn/docs/cb-migrate-openai)）。 | 非生产环境流量出现在新密钥下 |
| 第 11–20 天 | 生产服务一次迁一个，选低流量时段，每迁完一个就检查该密钥的用量。 | 每个服务的用量都出现在自己的密钥下 |
| 第 21–27 天 | 观察共用密钥。还有流量就说明有漏掉的调用方，找出来迁走。 | 共用密钥连续 7 天没有流量 |
| 第 28 天 | 撤销共用密钥。 | 已撤销，并记录原因与时间 |
| 第 30 天 | 写下泄露处理流程：撤销、在同一项目发新密钥、重新部署、检查该密钥的用量。 | 流程已放进值班手册 |

最好同时给每个项目设置预算，这样密钥泄露或程序陷入循环时，花费也有上限。见[大模型 API 消费上限对比](https://atptoken.ai/zh-cn/blog/ai-spending-caps-that-work)。

## 延伸阅读

- [模型目录里有的模型，为什么调用还是返回 403](https://atptoken.ai/zh-cn/blog/model-catalog-vs-access-control)
- [影子 AI（Shadow AI）是什么](https://atptoken.ai/zh-cn/blog/shadow-ai-governed-control-plane)
- [AI 治理清单](https://atptoken.ai/zh-cn/blog/ai-governance-checklist)

## 常见问题

### 什么是大模型 API 密钥管理？

就是一套规则：谁能拿到 API 密钥、每把密钥能访问什么、存放在哪里、怎么轮换和撤销。对大模型 API 来说，它还决定了你能不能看出钱是哪个服务花的。

### 每位开发者都应该有自己的 OpenAI API 密钥吗？

OpenAI Help Center 建议每位团队成员使用各自的 API 密钥。个人密钥只用在个人沙箱里，生产服务要有自己的项目密钥，这样开发者离职时线上服务才不会跟着停。

### 大模型 API 密钥泄露了怎么办？

先撤销，再在同一个项目里创建新密钥，重新部署用到它的服务，并检查泄露的密钥有没有不是你发出的请求。如果一个项目只用一把密钥，受影响的就只有那一个服务。

### 一把 ATP Token 密钥可以访问多个项目吗？

不可以。ATP Token 密钥只属于一个项目，并继承该项目的可用模型与点数余额。要使用另一个项目，就在那个项目里另建一把密钥。

---

Tags: API 密钥管理, API 密钥, 大模型 API 安全, ATP
