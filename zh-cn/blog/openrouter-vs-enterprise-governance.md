# OpenRouter 替代方案怎么选：LiteLLM、Vercel AI Gateway 与 ATP Token 对比

> 来源: https://atptoken.ai/zh-cn/blog/openrouter-vs-enterprise-governance/
> 发表于: 2026-08-26 · 作者: Hung Chien (技术商务经理)

必须自建，选 LiteLLM；应用部署在 Vercel，选 Vercel AI Gateway；要按项目预付预算，选 ATP Token。OpenRouter 本身也有工作区预算和模型权限，本文说明团队为什么还会换。

## 重点摘要

- 截至 2026 年 10 月，OpenRouter 的模型 token 按供应商原价计费，平台费在购买点数时收：按量付费方案用银行卡支付收 5.5%（最低 0.80 美元），Business 方案收 8%。
- OpenRouter 已经有组织功能和工作区预算（各套餐都能用），还能用 guardrails 给成员或密钥设置预算和可用模型。团队换掉它，通常是因为必须自建、计费方式不合适、需要按项目预付预算，或者对 SDK 格式和模型有特定要求。
- 必须自建选 LiteLLM，已经部署在 Vercel 选 Vercel AI Gateway；如果希望每个项目单独设置预付点数额度和可用模型，并且文本、图像和视频模型都能用，选 ATP Token。

OpenRouter 用一个 API 就能调用多家模型，也有组织、工作区预算和模型权限管理。团队找替代方案，通常是因为必须自建、计费方式不符合公司的采购流程，或者需要按项目预付预算。下面的收费和功能除非另外注明，都是 2026 年 10 月的数据。

## 快速对比

| | OpenRouter | LiteLLM | Vercel AI Gateway | ATP Token |
|---|---|---|---|---|
| 部署方式 | 托管 | 自建、开源 | 托管 | 托管 |
| 费用构成 | 供应商价格，加上购买点数的手续费 | 自己的供应商账单，加上服务器成本 | 供应商标价，可能另有支付手续费 | 预付点数；公开价格表，不收平台费 |
| 预算设在哪一层 | API 密钥、成员、工作区 | 密钥、用户、团队、客户 | 团队、项目、密钥、成员 | 组织 → 工作区之下的项目额度 |
| 达到上限时 | 拒绝请求 | 拒绝请求 | HTTP 402（软上限） | 项目余额用完返回 HTTP 402 |
| 模型权限 | 对成员或密钥设置 guardrails | 按密钥或团队设置 access group | 限制整个团队可用的模型或供应商（另外收费） | 按项目设置，请求发往供应商之前检查（403） |
| API 格式 | OpenAI 兼容、Anthropic Messages | OpenAI Chat 与 Responses、Anthropic Messages、Google generateContent | AI SDK、OpenAI Chat 与 Responses、Anthropic | OpenAI、Anthropic、Gemini |
| 模型目录 | 700 多个模型、100 多家供应商 | 你配置的任何供应商 | 文本、图像、视频、语音、向量 | [模型目录](https://atptoken.ai/zh-cn/models/)里有 138 个模型，涵盖文本、图像、视频、语音和向量 |

资料来源：[OpenRouter 定价](https://openrouter.ai/pricing)、[OpenRouter guardrails](https://openrouter.ai/docs/guides/features/guardrails)、[LiteLLM 预算](https://docs.litellm.ai/docs/proxy/budgets)、[Vercel AI Gateway 预算](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets)、[ATP 运作方式](https://atptoken.ai/zh-cn/docs/how-it-works)。

逐项对比与出处：[ATP Token vs OpenRouter](https://atptoken.ai/zh-cn/compare/atp-token-vs-openrouter/)、[ATP Token vs LiteLLM](https://atptoken.ai/zh-cn/compare/atp-token-vs-litellm/)、[ATP Token vs Vercel AI Gateway](https://atptoken.ai/zh-cn/compare/atp-token-vs-vercel-ai-gateway/)。

## OpenRouter 怎么收费（截至 2026 年 10 月）

OpenRouter 不在 token 价格上加价，官方的说法是按供应商的价格收取，平台费在购买点数时收（[FAQ](https://openrouter.ai/docs/faq)）：

- Standard（按量付费）：银行卡 5.5%，最低 0.80 美元；加密货币 5%。
- Business：8%。Enterprise：另议。
- 自带供应商密钥（BYOK）：Standard 和 Business 每月按供应商定价计算的前 25,000 美元用量免费，超出部分收 5%。

举两个例子。在 Standard 方案用银行卡买 1,000 美元点数，实付 1,055 美元。买 10 美元点数时，按 5.5% 算不到 0.80 美元，所以按最低收费计，实付 10.80 美元。

有两条条款财务要留意：点数买了一年后仍未使用，OpenRouter 有权让它失效；未使用点数的退款必须在 24 小时内申请。购买后可以获取 invoice，也能加上[税号](https://openrouter.ai/docs/cookbook/administration/tax-id)；用 invoice 或采购单付款只列在 Enterprise 方案里（2026 年 12 月 22 日核实）。

## OpenRouter 已有的团队管控功能

有些对比文章（包括本文旧版）把 OpenRouter 说成没有团队管控的开发者钱包，这个说法已经过时了。

- 组织共用一个点数池，只有管理员能购买点数、修改账务、供应商和隐私设置。
- [工作区](https://openrouter.ai/docs/guides/features/workspaces)可以把 API 密钥、默认路由、guardrails 和监控分开，例如分成测试和生产环境。每个工作区可以设置每日、每周、每月预算和不重置的总预算，各套餐都能用（[工作区预算](https://openrouter.ai/docs/guides/features/workspaces/workspace-budgets)，2026 年 12 月 22 日核实）。
- [Guardrails](https://openrouter.ai/docs/guides/features/guardrails) 可以设在成员或密钥上，包含按天、周或月重置的美元预算、可用模型、可用供应商、零数据保留规则，以及提示词注入或个人信息过滤。多条同时生效时，以最严格的为准。
- 每把 API 密钥都能设置自己的点数上限，所有方案都支持。
- 所有方案都有活动日志和导出，可以按模型、密钥或成员分组。
- Claude Code 可以接入 OpenRouter 的 Anthropic 兼容端点（[配置说明](https://openrouter.ai/docs/cookbook/coding-agents/claude-code-integration)）。

如果这些管控已经够用，手续费也能接受，继续用 OpenRouter 即可。

## 团队为什么找替代方案

常见原因有四个，都能在文档里查到依据：

1. 网关必须部署在公司网络内，或者流量只能发往公司自己持有的供应商账号。
2. 财务希望提前把预算分给各产品线或成本中心。OpenRouter 的工作区在各套餐都能设置预算，但它限制的是能从组织共用的点数里花掉多少，不会先把点数划出来。
3. 财务希望预付点数不会过期。OpenRouter 则有权让购买满一年仍未使用的点数失效。
4. 部分应用用的是 Google GenAI SDK，团队希望网关直接支持这个格式，不必改写。

## 逐个看替代方案

### LiteLLM：自建网关

- 适合：网关必须放在自己的云或 VPC 里，并且已经有供应商账号的团队。
- 费用：开源版免费；你直接支付供应商账单，加上运维成本。部分功能（例如用户和密钥级别的“按模型”预算）需要 Enterprise 许可。
- 管控：可以按密钥、用户、团队和客户设置预算，重置周期如 `30d`；模型权限用 access group 管理。
- 需要注意：可用性、数据库、升级和安全审查都由你负责。Anthropic 的 Claude Code 文档提到有企业用 LiteLLM 按密钥追踪消费，同时注明它与 Anthropic 无关、未经其审计（[来源](https://code.claude.com/docs/en/costs)）。

### Vercel AI Gateway：托管，按供应商标价

- 适合：已经部署在 Vercel 的团队，或想要托管网关、又不想在 token 上付平台费的团队。
- 费用：token 不加价、不收平台费；可能有支付手续费；Enterprise 可用 invoice 付款（[定价](https://vercel.com/docs/ai-gateway/pricing)）。
- 管控：可以对团队、项目、API 密钥或成员设置预算，按天、周、月重置，也可以不重置；超出后返回 HTTP 402；用到 50%、75%、100% 时发邮件提醒。
- 需要注意：Vercel 官方说明预算是软上限，超过上限的那一次请求仍会完成。使用自带供应商密钥的消费不计入预算。团队级模型或供应商限制每 1,000 次计费请求收 0.10 美元；单次请求的供应商筛选免费。

### ATP Token：每个项目单独设置预付额度和可用模型

- 适合：多个团队共用一笔 AI 预算，财务希望先给每个项目分配额度，并且只能调用审核过的模型。
- 费用：按公开价格表上各模型的价格，对输入和输出 token 计费，从点数里扣除，不收平台费。1 点 = 0.01 美元，充值 5 美元起，按量付费的点数不会过期（[点数如何运作](https://atptoken.ai/zh-cn/docs/credits)、[充值与钱包](https://atptoken.ai/zh-cn/docs/topup)、[定价](https://atptoken.ai/zh-cn/pricing)）。
- 管控：点数从组织分配到工作区，再分配到项目；每次请求都从项目分到的额度里扣点，用完后返回 402。每个项目单独设置可用模型，调用其他模型会直接返回 403，不会发给供应商（[运作方式](https://atptoken.ai/zh-cn/docs/how-it-works)）。
- 格式：OpenAI、Anthropic、Google GenAI 官方 SDK 都能直接使用，只需更换 base URL、密钥和模型 ID。Claude 用 Anthropic SDK 调用，Gemini 文本模型用 Google GenAI SDK 调用（[OpenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-openai)、[Anthropic SDK](https://atptoken.ai/zh-cn/docs/sdk-anthropic)、[Google GenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-google)）。
- 需要注意：模型目录比 OpenRouter 小（ATP 的[模型目录](https://atptoken.ai/zh-cn/models/)里有 138 个模型，OpenRouter 有 700 多个）。点数不支持退款。请求记录保留 7 天，月度复盘需要的数据请提前导出。

“OpenRouter 替代方案”这类清单里也常见到 Portkey 和 Helicone，这两家的对比见 [AI 网关怎么选](https://atptoken.ai/zh-cn/blog/ai-gateway-comparison-2026)。

## OpenRouter 和 LiteLLM 对比

区别在于网关由谁运维。

| | OpenRouter | LiteLLM |
|---|---|---|
| 谁来运维 | OpenRouter | 你自己 |
| 供应商账号 | OpenRouter 的，或通过 BYOK 使用你的 | 你的 |
| token 之外的成本 | 购买点数的手续费；BYOK 每月超过 2.5 万美元的部分收 5% | 服务器和维护人力 |
| 发出第一个请求要多久 | 几分钟 | 几小时到几天，取决于内部基础设施审查 |

五个人的小团队想试用各种模型，通常从 OpenRouter 开始；银行如果规定流量不能经过第三方网关，最后通常会选 LiteLLM。

## 怎么选

| 场景 | 合理的选择 |
|---|---|
| 一位工程师这周要对比 30 个模型 | OpenRouter |
| 网关必须部署在自己的 VPC | LiteLLM |
| 应用部署在 Vercel，想按 Vercel 项目设置预算 | Vercel AI Gateway |
| 四个产品团队共用一笔预算，财务要求先给每个团队分配预算，余额用完即停 | ATP Token |
| 应用分散在 OpenAI、Anthropic、Google GenAI 三种 SDK，希望各自不改 | ATP Token |
| 做研究要用冷门模型，生产环境只启用固定几个模型 | 研究用 OpenRouter，生产环境用能按项目限制模型的网关 |

## 从 OpenRouter 迁移到 ATP Token

如果你的代码用 OpenAI SDK 调用 OpenRouter，迁移时只需更换 base URL、密钥和模型 ID。原来用它调用 Claude 或 Gemini 的部分还要换 SDK：在 ATP Token 上，Claude 用 [Anthropic SDK](https://atptoken.ai/zh-cn/docs/sdk-anthropic) 调用，Gemini 文本模型用 [Google GenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-google) 调用，项目密钥是同一个。

1. 在控制台创建项目（还没有账号，先按[快速开始](https://atptoken.ai/zh-cn/docs/quickstart)注册），启用要用的模型，例如 [gpt-5.4](https://atptoken.ai/zh-cn/models/gpt-5.4/) 和 [deepseek-v4-flash](https://atptoken.ai/zh-cn/models/deepseek-v4-flash/)（[工作区与项目](https://atptoken.ai/zh-cn/docs/resources)）。
2. 给项目分配点数。每次请求都从这笔额度里扣点，用完后请求会被拒绝（[创建带预算上限的团队](https://atptoken.ai/zh-cn/docs/cb-budget-caps)）。
3. 为项目创建密钥，以 `atp-` 开头，只显示一次（[管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys)）。
4. 修改客户端配置和模型 ID。OpenRouter 的 ID 带供应商前缀（`vendor/model`）；用 OpenAI SDK 时，ATP 的 ID 从 `GET /v1/models` 获取。`stream` 要明确写 `true` 或 `false`。

```
import os

from openai import OpenAI

# 原来：OpenAI(base_url="https://openrouter.ai/api/v1", api_key="sk-or-...")
client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])

r = client.chat.completions.create(
    model="gpt-5.4",
    stream=False,
    messages=[{"role": "user", "content": "用两行总结这张工单。"}],
)
print(r.choices[0].message.content)
```

5. 发一个测试请求，确认它出现在请求记录里，并带有输入和输出 token（[用量与记录](https://atptoken.ai/zh-cn/docs/monitoring)）。

Claude Code 也是同样的做法，设置四个环境变量即可（[在 ATP 上运行 Claude Code](https://atptoken.ai/zh-cn/docs/cb-claude-code)）。

## 延伸阅读

- [AI 网关怎么选](https://atptoken.ai/zh-cn/blog/ai-gateway-comparison-2026)
- [大模型 API 消费上限对比](https://atptoken.ai/zh-cn/blog/ai-spending-caps-that-work)
- [直接用 OpenAI API，还是接 OpenAI 兼容网关](https://atptoken.ai/zh-cn/blog/openai-api-vs-enterprise-ai-gateway)

## 常见问题

### 最好的 OpenRouter 替代方案是哪个？

网关必须部署在自己的基础设施里，通常选 LiteLLM；应用已经部署在 Vercel，选 Vercel AI Gateway；财务希望先给每个项目分配预付点数，并分别限定可用的模型，选 ATP Token。

### OpenRouter 怎么收费？

截至 2026 年 10 月，OpenRouter 的 token 按供应商原价计费，平台费在购买点数时收。按量付费的 Standard 方案用银行卡支付收 5.5%（最低 0.80 美元），Business 方案 8%，加密货币 5%。自带供应商密钥（BYOK）每月按供应商定价计算的前 25,000 美元用量免费，超出部分收 5%。

### OpenRouter 能设置消费上限吗？

能。每把 API 密钥都可以设置点数上限，按天、周或月重置；组织管理员还可以用 guardrails 对成员或密钥设置预算、可用模型和可用供应商。工作区预算各套餐都能用（2026 年 12 月 22 日核实）。

### OpenRouter 和 LiteLLM 有什么区别？

OpenRouter 是托管服务，你向它购买点数；LiteLLM 是开源网关，需要自己部署并接入自己的供应商账号。用 LiteLLM 没有平台费，但服务器、升级和安全审查都要自己负责。

### OpenRouter 和 ATP Token 可以一起用吗？

可以。常见的分工是用 OpenRouter 做模型评估，因为它的模型目录更大；生产流量放在 ATP Token 的项目上，每个服务都有自己的密钥、可用模型和点数额度。

---

Tags: OpenRouter 替代方案, AI 网关, ATP
