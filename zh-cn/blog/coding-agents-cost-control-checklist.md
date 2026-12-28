# Claude Code 团队费用：每位开发者一天约 13 美元，怎么控制在预算内

> 来源: https://atptoken.ai/zh-cn/blog/coding-agents-cost-control-checklist/
> 发表于: 2026-08-14 · 作者: Hung Chien (技术商务经理)

Anthropic 公布的平均值是每位开发者每个使用日约 13 美元，25 人团队一个月约 6,500 美元；其中 5 人用量翻倍，就变成 7,800 美元。附 10 项可以照着做的设置。

## 重点摘要

- Anthropic 公布的 Claude Code 平均费用约为每位开发者每个使用日 13 美元、每月 150–250 美元，90% 用户每个使用日低于 30 美元。
- 25 位开发者、每月 20 个使用日，基准是每月 6,500 美元；其中 5 位重度用户用量翻倍，就变成 7,800 美元。
- 十项做法：单独建项目、每人一把密钥、用分配额度当上限、项目只启用 Sonnet、固定默认模型、及时清理会话、给无人值守的运行设预算、agent teams 改为申请制、每周查请求记录、离职时撤销密钥。

Claude Code 平均每位开发者每个使用日约 13 美元，这是 Anthropic 公布的数字。25 人的团队按 token 计费，一个月约 6,500 美元；如果有几位重度用户，费用还会更高。

| 问题 | 简答 |
|---|---|
| 每位开发者平均费用 | 每个使用日约 13 美元，每月 150–250 美元 |
| 大多数人的费用 | 90% 用户每个使用日低于 30 美元 |
| 25 位开发者、20 个使用日 | 每月基准 6,500 美元 |
| 同一团队、5 位重度用户用量翻倍 | 每月 7,800 美元 |
| 最容易省下的花费 | 没清理的长会话、默认用 Opus、agent teams |

## Claude Code 怎么计费

截至 2026 年 10 月，Anthropic 的 [Claude Code 费用说明页](https://code.claude.com/docs/en/costs)指出，在企业部署中，平均费用约为每位开发者每个使用日 13 美元、每月 150–250 美元，90% 的用户每个使用日低于 30 美元。Anthropic 建议先找一个小团队试点，摸清自己的基准，再扩大范围。

费用怎么算，取决于开发者用什么方式登录。Pro、Max 与 Ultra 订阅已包含用量。Team 套餐每个席位都有自己的额度，按滚动 5 小时和每周两个窗口重置，并与 Claude 对话共用。只有管理员开启 usage credits 后，成员才能超出额度继续使用。Claude Enterprise 收席位费，用量再按 API 单价计算。通过 Claude Console、云服务商，或 ATP Token 这类网关使用时，Claude Code 按 token 向组织计费。

以下只谈按 token 计费的情况。这种方式下，只有你自己设的上限能让会话停下来。

## 25 人团队的 Claude Code 费用测算

假设 25 位开发者每月 20 个工作日都使用 Claude Code，按 Anthropic 的平均 13 美元计算：

25 位开发者 × 20 个使用日 × 13 美元 = **每月 6,500 美元**

折合每人 260 美元，略高于 Anthropic 公布的每月 150–250 美元，因为 20 个使用日等于假设每个人每个工作日都在用。

平均值看不出重度用户的影响。假设其中 5 位开发者经常开长会话或同时运行多个实例，费用是平均的 2 倍（每个使用日 26 美元）：

| 场景 | 算式 | 每月费用 | ATP 点数 |
|---|---|---|---|
| 基准 | 25 × 20 × 13 美元 | 6,500 美元 | 650,000 |
| 5 位重度用户 2 倍 | (20 × 20 × 13) + (5 × 20 × 26) = 5,200 + 2,600 美元 | 7,800 美元 | 780,000 |
| 再加一周 agent team | 7,800 美元 + 5 天 × (91 − 13 美元) | 8,190 美元 | 819,000 |

最后一行假设一位普通用量的开发者连续 5 天使用 agent team。Anthropic 表示，成员智能体以 plan 模式运行时，agent teams 的 token 用量约为普通会话的 7 倍，因此每天从 13 美元变成 7 × 13 = 91 美元。ATP Token 以点数计费，1 点 = 0.01 美元。

## 管控 Claude Code 花费的 10 项做法

### 1. 给编程智能体独立的项目

单独创建一个项目给 Claude Code（以及其他编程智能体）用，和生产服务的项目分开。同一个项目里的密钥都从这个项目的余额扣费，所以智能体就算整晚陷在循环里，也不会把对外服务的预算用光。做法见[一个项目一把密钥](https://atptoken.ai/zh-cn/blog/one-project-one-key)。

### 2. 项目内每位开发者一把密钥

密钥只属于一个项目，并继承该项目的可用模型与余额。每人一把密钥，用量页就能按密钥显示点数与 token，不用另外接工具就看得到每个人的花费。密钥以 `atp-` 开头，完整密钥只显示一次（[管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys)）。

### 3. 把分配额度当作每月上限

把上表中含重度用户的数字，也就是 780,000 点，分配给这个项目。请求从项目分到的额度扣点；余额用完后，请求会返回 `402`，直到管理员再次分配。如果开启了项目自动充值，也要设置每月上限，否则分配额度就限制不住花费。设置步骤见[创建带预算上限的团队](https://atptoken.ai/zh-cn/docs/cb-budget-caps)。

### 4. 项目只启用 claude-sonnet-4-6，Opus 放到另一个项目

主要的编程项目只启用 [claude-sonnet-4-6](https://atptoken.ai/zh-cn/models/claude-sonnet-4-6/)。按 ATP 价格，它是每百万 token 输入 3 美元、输出 15 美元。[claude-opus-4-8](https://atptoken.ai/zh-cn/models/claude-opus-4-8/) 则是 5 美元和 25 美元，每个 token 的价格约是前者的 1.67 倍。如果有人切换到项目没有启用的模型，网关会直接返回 `403`，请求不会发给供应商。需要用 Opus 做架构设计的开发者，可以另开一个项目，额度给小一点，例如 50,000 点。

### 5. 固定 ANTHROPIC_MODEL

在每位开发者的环境变量，或 `~/.claude/settings.json` 的 `env` 字段中设置 `ANTHROPIC_MODEL="claude-sonnet-4-6"`。`--model` 参数会在单个会话中覆盖 `ANTHROPIC_MODEL`，所以这里固定的只是默认值，要限制模型，还得靠第 4 项的项目设置。

### 6. 养成用 /usage 和 /clear 的习惯

`/usage` 的 Session 部分会显示 token 用量，以及 Claude Code 在本地按公开价格估算的金额；项目实际扣了多少，以 ATP 用量页为准。Anthropic 建议的省钱习惯：

- 切换到不相关的工作时执行 `/clear`。旧的上下文会随每条消息重发，而 `/clear` 本身不花钱。
- 简单任务用 `/effort` 调低思考强度。思考 token 按输出 token 计费。
- 让 `CLAUDE.md` 保持精简，把专门的指令移到按需加载的 skills。

### 7. 无人值守的运行用 --max-budget-usd 与 --max-turns 设限

针对 CI 和脚本，Claude Code 的 [CLI 参考文档](https://code.claude.com/docs/en/cli-reference)列出两个 print 模式参数：`--max-budget-usd` 会在估算花费（含子智能体）达到设定金额时停止；`--max-turns` 跑满设定的轮数就退出。

```
claude -p --max-budget-usd 5.00 --max-turns 30 "fix the failing tests in src/auth"
```

这两个参数只在客户端限制单次运行。如果某个任务整晚都在重试一个时好时坏的测试，还要靠项目的分配额度在服务端拦下来。

### 8. Agent teams 改为申请制

Agent teams 默认关闭，用 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 开启。在 plan 模式下 token 用量约为普通会话的 7 倍，一位开发者跑 agent team 的花费，约等于七位开发者的普通用量。把它放到另一个项目，单独给额度；成员智能体用 Sonnet，任务完成就关掉。

### 9. 每周从请求记录检查花费

每周一打开用量页，按密钥和模型排序，再看同一周的请求记录。每一行显示时间、范围、模型、状态、请求 ID 以及输入、输出 token。请求记录只保留 7 天，检查间隔超过一周就会漏掉一部分；要保存历史记录，可以用[请求记录 API](https://atptoken.ai/zh-cn/docs/console-api-logs) 导出。重点看用量超过团队中位数 2 倍的密钥、计划外的模型，以及连续出现的 `4xx` 或 `5xx`。

### 10. 离职时撤销密钥

外包人员离开时，在 API 密钥页撤销他的密钥。被撤销的密钥立即失效，并保留在列表中供审计；因为每人一把密钥，其他人的会话不受影响。

第 6 到第 8 项背后的成本结构，见[什么是智能体税](https://atptoken.ai/zh-cn/blog/what-is-the-agent-tax)；哪类工作该开哪个模型，见[写代码用哪个大模型好](https://atptoken.ai/zh-cn/guides/best-llm-for-coding/)。

## 让 Claude Code 改用项目密钥

### 步骤 1：创建项目并分配额度

在控制台创建工作区和项目，项目用团队名称命名（例如 `claude-code-platform`），只启用 `claude-sonnet-4-6`，再分配每月点数。

### 步骤 2：给每位开发者发一把密钥

在项目里为每个人创建一把密钥，通过密码管理工具交给本人。完整密钥只会显示一次。

### 步骤 3：把 Claude Code 指向网关

Base URL 不加 `/v1`，因为 Claude Code 会自己补上 `/v1/messages`。把 `ANTHROPIC_API_KEY` 清空，避免它优先生效。

```
export ANTHROPIC_BASE_URL="https://api.atptoken.ai"
export ANTHROPIC_AUTH_TOKEN="atp-..."
export ANTHROPIC_API_KEY=""
export ANTHROPIC_MODEL="claude-sonnet-4-6"   # 从 GET /v1/project/models 选一个模型
claude
```

同样的值也可以写在 `~/.claude/settings.json` 的 `env` 字段里。

### 步骤 4：验证

先发一条提示词，再打开控制台：请求记录里会出现这次请求，用量页会显示花掉的点数。完整步骤见[在 ATP 上运行 Claude Code](https://atptoken.ai/zh-cn/docs/cb-claude-code)。

## 延伸阅读

- [什么是智能体税](https://atptoken.ai/zh-cn/blog/what-is-the-agent-tax)
- [大模型 API 消费上限对比](https://atptoken.ai/zh-cn/blog/ai-spending-caps-that-work)
- [一个项目一把密钥](https://atptoken.ai/zh-cn/blog/one-project-one-key)

## 常见问题

### Claude Code 每位开发者要花多少钱？

Anthropic 表示，在企业部署中平均约为每位开发者每个使用日 13 美元、每月 150–250 美元，90% 用户每个使用日低于 30 美元。实际数字主要取决于模型选择，以及每个人同时开几个会话。

### Claude Code 是按订阅收费，还是按 API 用量收费？

两种都有。Pro、Max 与 Ultra 订阅已包含用量；Team 套餐每个席位都有自己的额度，按滚动 5 小时和每周两个窗口重置。Claude Enterprise 收席位费，用量再按 API 单价计算。通过 Claude Console、云服务商或网关使用时，按 token 计费。

### 怎么给 Claude Code 设消费上限？

把 Claude Code 的流量放进独立项目，并分配固定点数；余额用完后请求会返回 402。扣款在请求完成后才结算，所以最后几次请求可能让项目超出额度。用脚本运行时，可以再加上 Claude Code 在 print 模式下的 --max-budget-usd 参数，限制单次运行的花费。

### Claude Code 可以用 API 密钥代替订阅吗？

可以。把 ANTHROPIC_BASE_URL 指向网关，项目密钥放进 ANTHROPIC_AUTH_TOKEN。ANTHROPIC_API_KEY 要设为空字符串，否则会优先生效。最后把 ANTHROPIC_MODEL 固定为项目启用的模型。

### 为什么 Claude Code 的账单比预期高？

Anthropic 的说明提到，API 花费比预期高，通常是因为长会话一直没清理，或默认模型一直是 Opus。Agent teams 也很费 token：成员智能体以 plan 模式运行时，用量约为普通会话的 7 倍。

---

Tags: Claude Code, 编程智能体, ATP
