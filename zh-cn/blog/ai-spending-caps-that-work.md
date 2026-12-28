# 大模型 API 消费上限对比：OpenAI、Anthropic、OpenRouter、Vercel 与 ATP Token

> 来源: https://atptoken.ai/zh-cn/blog/ai-spending-caps-that-work/
> 发表于: 2026-08-12 · 作者: Hung Chien (技术商务经理)

超过消费上限时，OpenAI 返回 429、Anthropic 返回 400，Vercel 和 OpenRouter 的密钥上限返回 402。五个平台的上限设在哪一层、多久重置，以及每月 2,000 美元怎么分给各项目。

## 重点摘要

- 同样叫消费上限，行为各不相同：OpenAI 硬上限返回 429，Anthropic 工作区上限返回 400，Vercel 与 OpenRouter 密钥上限返回 402，OpenRouter guardrail 返回 403。
- 重置周期也不同：OpenAI 与 Anthropic 按月重置，OpenRouter 与 Vercel 可选每日、每周或每月，ATP Token 分配给项目的点数不会重置，用完要再分配。
- 按工作负载拆预算：每月 2,000 美元等于 200,000 点，分给生产环境客服机器人、staging 项目、编程智能体沙箱，并保留一笔未分配的备用额度。

大模型 API 消费上限，是给密钥、项目、工作区或组织设的额度：模型花费到了这个数，平台就不再处理它的请求。上限设在哪一层，和金额本身一样重要：下面五个平台的适用范围、重置周期，以及达到上限时返回的 HTTP 状态码都不一样。各平台的行为以官方文档为准，除非另外注明，都是 2026 年 10 月的内容。文章后半部分把每月 2,000 美元的预算换成 ATP Token 点数，分给各个项目，算式都列出来。

## 大模型 API 消费上限一览

| 设置位置 | 范围 | 重置 | 达到上限时 | 状态码 |
|---|---|---|---|---|
| [OpenAI API](https://developers.openai.com/api/docs/guides/rate-limits) | 组织或项目 | 每月 | 花费提醒：只通知，不影响请求。硬上限：受影响的请求失败 | 429 |
| [Anthropic Console](https://platform.claude.com/docs/en/api/rate-limits) | 组织或工作区（工作区上限不能超过组织上限） | 每月 | 请求被拒，直到调高上限或当月结束 | 自定义上限 400；等级上限 429 |
| [OpenRouter guardrails](https://openrouter.ai/docs/guides/features/guardrails) | 每位成员或每把密钥 | 每日、每周或每月 | 请求被拒 | 403 |
| [OpenRouter 密钥点数上限](https://openrouter.ai/docs/api_reference/limits) | 每把密钥 | 每日、每周、每月或不重置 | 请求被拒 | 402 |
| [Vercel AI Gateway 预算](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets) | 团队、项目、密钥或团队成员 | 每日、每周、每月或不重置 | 软上限：超过上限的那次请求会完成，之后的请求被拒 | 402 |
| [ATP Token](https://atptoken.ai/zh-cn/docs/credits) | 项目，点数从组织、工作区逐级分配 | 不重置；点数一直保留，直到用完或被调走 | 项目余额用尽后请求被拒 | 402 |

工程师最容易忽略的是状态码这一列，而它决定了客户端接下来怎么做。429 看起来像普通的速率限制，多数 SDK 会自动重试。Anthropic 文档特别说明，花费等级上限的 429 不带 `retry-after` 头，在恢复之前重试都会失败。402 或 400 重试也不会成功。客户端应该读取错误内容，然后停下来。

## 各平台如何执行消费上限

### OpenAI：项目消费上限

OpenAI 建议把 staging 与生产环境分成不同项目，并且可以[为每个项目设置自定义的速率与消费上限](https://developers.openai.com/api/docs/guides/production-best-practices)。在项目的 Limits 设置中，可以设置每月消费上限、通知阈值，以及该项目能用哪些模型（[OpenAI Help Center](https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform)）。

花费提醒会发通知，不影响请求。硬性消费上限会让受影响的请求返回 429。两者之上还有用量等级：Free 每月 100 美元，付费等级 Build、Launch、Grow 分别是每月 500、5,000、200,000 美元。速率限制和消费上限返回同一个状态码。重试循环如果不检查错误内容，就会一直调用一个预算已经用完的项目。

### Anthropic Console：工作区消费上限

Claude Console 的[工作区](https://platform.claude.com/docs/en/manage-claude/workspaces)各自有每月消费上限，以及每个模型的速率上限，都不能高于组织的上限。API 密钥可以限定在单个工作区。Default Workspace 的上限管不到其中部分用量（Console playground、Managed Agents 会话，以及用 Console 账号登录的 Claude Code 或 Claude Desktop）。要限制花费的密钥，应该放在另外创建的工作区里。

达到你自己设置的上限时，请求返回 HTTP 400（`invalid_request_error`），错误信息里会写明何时恢复。等级上限（Start 每月 500 美元、Build 1,000 美元、Scale 200,000 美元）则返回 429，用量暂停到下个月 1 日 00:00 UTC。只有 Console 自动创建的 Claude Code 工作区，可以给每位用户单独设每月消费上限。

### OpenRouter：guardrails 与单个密钥点数上限

OpenRouter 有两套机制。Guardrails 由组织管理员针对成员或密钥设置，可以设一个按日、按周或按月重置的消费上限，以美元计；超出的请求收到 403。Guardrail 也可以限定能用的模型和供应商，多个 guardrail 同时适用时，以最严格的规则为准。

单个密钥点数上限所有套餐都能用。每把密钥有 `limit` 与 `limit_reset`（每日、每周、每月或不重置），在 UTC 午夜重置。额度用完的密钥返回 402。工作区预算也是所有套餐都能用（[OpenRouter 文档](https://openrouter.ai/docs/guides/features/workspaces/workspace-budgets)，2026 年 12 月 22 日查阅）。

### Vercel AI Gateway：叠加的预算

Vercel 的预算有四种范围（团队、项目、API 密钥、团队成员），并且会叠加：一次请求要同时满足每一层预算。重置周期可选每日、每周、每月或不重置，均以 UTC 计。超出预算返回 402 与 `quota_for_entity_exceeded`，错误信息会写明是哪一层的预算用完了。

Vercel 把这种预算称为软上限：每次请求开始时才检查，所以超过上限的那次请求仍会完成。可选的邮件提醒在 50%、75%、100% 触发。有两个细节容易踩坑。第一，API 密钥要在创建时用 REST API 的 `projectId` 绑定到项目，花费才会计入该项目的预算，否则项目预算只统计该项目部署的 OIDC token。第二，BYOK 的花费不计入任何预算。

### ATP Token：每个项目的预付额度

ATP Token 用预付点数控制花费。点数（1 点 = 0.01 美元）由组织分配到工作区，再分配到项目，项目里的密钥都从这个项目的余额扣点。余额用完后，网关会在计费这一步返回 402，拒绝请求（[运作方式](https://atptoken.ai/zh-cn/docs/how-it-works)）。扣款在请求完成后才结算，所以项目可能超出分配额度；超出后项目会标记为“已超支”（In debt），并拒绝请求，直到再次分配点数。

项目分到的点数没有重置周期：按量付费的点数不会过期，没用完的会留到下个月。要按月控制预算，就每月分配一次，或使用项目自动充值：按量付费的项目余额低于阈值时会自动补点，受单次扣款上限和每月扣款上限限制。开启自动充值后，一个月最多补多少点，由每月扣款上限决定。

## 设置上限的五个原则

1. **每个工作负载分开设上限。** 每个生产服务一个项目，staging 一个，每个沙箱一个。组织级别的总上限一触发，所有产品会一起停，包括正常运行的那些。密钥部分见[一个项目一把密钥](https://atptoken.ai/zh-cn/blog/one-project-one-key)。
2. 客户端代码遇到预算错误就停止。402、Anthropic 的 400 上限错误、消费上限导致的 429，都按“停止并通知负责人”处理，不要做指数退避重试。
3. 每个上限都从单位成本推算。用每次请求的 token 数乘以模型费率，再乘以预估的请求量，算出来的数字能向财务解释，流量变了也好调整。
4. 在组织层留一笔不分配的备用额度。生产环境的点数如果 27 号就用完，管理员几分钟内就能把备用额度补进去，不必动 staging 的额度。
5. 每周对照一次已分配和已用的点数。ATP Token 的用量页（见[追踪消耗](https://atptoken.ai/zh-cn/docs/spend)）在每一层都同时显示两者。想要自动告警，可以用 Console API 的[用量与余额](https://atptoken.ai/zh-cn/docs/console-api-usage)接口轮询项目的实时余额，再推送到自己的通知渠道。

## 算一遍：每月 2,000 美元的 AI 预算换成点数

2,000 美元等于 200,000 点。下面是一种分法：三个工作负载，加一笔备用额度。

| 项目 | 工作区 | 可用模型 | 分配 | 可以支撑 |
|---|---|---|---|---|
| support-bot-prod | Production | [claude-haiku-4-5](https://atptoken.ai/zh-cn/models/claude-haiku-4-5/) | 140,000 点（1,400 美元） | 约 400,000 条回复 |
| support-bot-staging | Pre-production | claude-haiku-4-5 | 10,000 点（100 美元） | 约 28,500 次测试调用 |
| coding-agent-sandbox | Engineering | [claude-sonnet-4-6](https://atptoken.ai/zh-cn/models/claude-sonnet-4-6/) | 30,000 点（300 美元） | 约 23 个开发者工作日 |
| 未分配备用额度 | 组织 | 无 | 20,000 点（200 美元） | 紧急补点 |

客服机器人。claude-haiku-4-5 的 ATP 价格是每百万输入 token 1 美元、每百万输出 token 5 美元。假设一条回复用 2,000 个输入 token、300 个输出 token，成本就是 2,000 × 1 / 1,000,000 + 300 × 5 / 1,000,000 = 0.0035 美元，也就是 0.35 点。140,000 点 ÷ 0.35 = 每月 400,000 条回复，约每天 13,300 条。

整个周末都在跑的 staging 任务。假设一个重试 bug 每秒发 5 次请求，每次同样 0.35 点，相当于每秒烧掉 1.75 点。分给 staging 的 10,000 点大约能撑 10,000 ÷ 1.75 ≈ 5,700 秒，约 95 分钟。之后 staging 收到 402，生产环境照常回复客户。如果和生产环境共用一笔预算，同一个循环从周五 18:00 跑到周一 09:00（63 小时，226,800 秒），会花掉 226,800 × 1.75 = 396,900 点，几乎是整月预算的两倍。

编程智能体。Anthropic 公布的 Claude Code 平均成本是[每位开发者每个使用日约 13 美元](https://code.claude.com/docs/en/costs)。按这个平均值，300 美元约可支撑 23 个开发者工作日，大约够一位开发者用一个月。沙箱在下午收到 402 时，先看那个会话在做什么，再决定要不要补点。智能体完成一项任务为什么比单次调用贵，见[什么是智能体税](https://atptoken.ai/zh-cn/blog/what-is-the-agent-tax)。

到了下个月 1 日，点数不会重置。如果客服机器人用掉 120,000 点，它还剩 20,000 点；再分配 120,000 点就回到 140,000。

## 按上表建项目、分点数

1. 创建团队组织，再到“资源”页面创建工作区（Production、Pre-production、Engineering）（[设置组织](https://atptoken.ai/zh-cn/docs/console-setup)）。
2. 创建每个项目并选择可用模型，每个项目至少一个（[工作区与项目](https://atptoken.ai/zh-cn/docs/resources)）。
3. 逐层分配点数：组织、工作区、项目（[创建带预算上限的团队](https://atptoken.ai/zh-cn/docs/cb-budget-caps)）。备用额度留在组织层，不要分出去。
4. 每个项目发一把密钥，密钥继承该项目的模型与余额（[管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys)）。
5. 在客户端把 402 视为“预算用尽”，并通知项目负责人（[错误码](https://atptoken.ai/zh-cn/docs/errors)）。

## 延伸阅读

- [大模型上线后账单为什么暴涨](https://atptoken.ai/zh-cn/blog/why-ai-bills-explode-after-go-live)
- [一个项目一把密钥](https://atptoken.ai/zh-cn/blog/one-project-one-key)
- [Claude Code 团队费用](https://atptoken.ai/zh-cn/blog/coding-agents-cost-control-checklist)

## 常见问题

### OpenAI 的用量限制有哪些？

有两种。用量等级（usage tier）为组织设定每月上限，Free 为每月 100 美元，付费等级 Build、Launch、Grow 最高到 200,000 美元。你也可以为组织或单个项目设置自己的消费上限。花费提醒只发通知，不影响请求；硬性消费上限会让受影响的请求返回 429。

### Claude API 可以设置消费上限吗？

可以。在 Claude Console 可为组织和每个工作区设置每月消费上限，工作区上限不能高于组织上限。Default Workspace 的上限管不到部分用量，例如 Console playground 与 Managed Agents 会话。达到自己设置的上限时，请求返回 HTTP 400（invalid_request_error），直到调高上限或进入下个月。

### AI API 密钥达到消费上限时会怎样？

取决于平台。OpenAI 硬上限返回 429，Anthropic 自定义上限返回 400，Vercel AI Gateway 预算与 OpenRouter 单个密钥点数上限返回 402。OpenRouter guardrail 预算返回 403，ATP Token 在项目余额用尽时返回 402。遇到这些状态码，重试都应该停下来。

### ATP Token 的消费上限会每月重置吗？

不会。请求从项目分到的额度扣点，按量付费的点数不会过期，没用完的留到下个月。要做月度预算，就每月重新分配一次，或开启项目自动充值并设置每月扣款上限。

### staging 和实验应该和生产环境共用 AI 预算吗？

不应该。给 staging 和沙箱各开一个项目或工作区，上限设低一点。staging 的重试循环失控时，会先碰到自己的上限停下来，生产环境不受影响。

---

Tags: 大模型 API 消费上限, OpenAI 用量限制, AI 预算, ATP
