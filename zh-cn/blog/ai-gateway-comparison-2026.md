# AI 网关怎么选：OpenRouter、LiteLLM 等 6 款对比（2026）

> 来源: https://atptoken.ai/zh-cn/blog/ai-gateway-comparison-2026/
> 发表于: 2026-08-21 · 作者: Hung Chien (技术商务经理)

AI 网关怎么选，先看三件事：能不能自建、怎么收费、上限设在哪一层。本文对比 OpenRouter、LiteLLM 等六款，数据来自各家 2026 年 10 月至 12 月的官方文档。

## 重点摘要

- AI 网关让应用通过一个 API 调用多家模型，并负责密钥、供应商路由与故障切换、请求记录和消费上限。
- 到 2026 年，大多数网关都有预算和日志。区别在于部署在哪里、怎么付费、预算设在哪一层，以及是硬上限还是软上限。
- 按自己的条件选。必须自建，选 LiteLLM、Portkey 或 Helicone 开源版。要最大的模型目录，选 OpenRouter。应用部署在 Vercel，选 Vercel AI Gateway。要给每个项目预付预算、单独限定可用模型，选 ATP Token。

AI 网关架在应用和模型供应商之间：代码只接一个 API 就能调用多家模型，密钥、路由与故障切换、请求记录和消费上限都由网关处理。下面六款是 2026 年团队选型时常考虑的，价格和功能以各家官方文档为准，除非另外注明，都是 2026 年 10 月的数据。

## AI 网关做哪些事

按请求经过的顺序，一共五件事：

1. 一个 API 调用多家模型。代码只请求一个 base URL，沿用熟悉的格式（通常是 OpenAI 格式）。只要模型走同一种格式，切换时改 `model` 字段就行。
2. 鉴权和密钥。网关签发自己的密钥，供应商凭证不必放进应用。
3. 访问规则。决定这把密钥能不能调用这个模型。
4. 路由与故障切换。为模型选择供应商，失败时改发到其他供应商。
5. 计费、日志和上限。逐条记录 token 和费用，预算用完就拒绝请求。

在 ATP Token 上，这些环节出错时各有对应的状态码，可以自己测试。密钥错误返回 401，项目没有启用该模型返回 403，供应商出错返回 502 或 503，项目点数用完返回 402（[运作方式](https://atptoken.ai/zh-cn/docs/how-it-works)、[错误码](https://atptoken.ai/zh-cn/docs/errors)）。

## 六款网关一览

| | 部署在哪里 | 费用构成 | 预算设在 | 达到上限时 | 可用模型 | API 格式 |
|---|---|---|---|---|---|---|
| [OpenRouter](https://openrouter.ai/pricing) | 托管 | 供应商价格，另加充值手续费：银行卡 5.5%（Standard） | API 密钥、成员、工作区 | 拒绝 | 对成员或密钥设置 guardrails | OpenAI 兼容、Anthropic Messages |
| [Vercel AI Gateway](https://vercel.com/docs/ai-gateway/pricing) | 托管 | 供应商标价，token 不加价；可能有支付手续费 | 团队、项目、密钥、成员 | 402，软上限 | 全团队限制模型或供应商，要另外付费；单次请求筛选供应商，免费 | AI SDK、OpenAI Chat 与 Responses、Anthropic Messages |
| [LiteLLM](https://docs.litellm.ai/docs/proxy/budgets) | 自建（开源） | 自己的供应商账单和服务器；可选 Enterprise 许可 | 密钥、用户、团队、客户 | 拒绝 | 按密钥或团队设置 access group | OpenAI Chat 与 Responses、Anthropic Messages、Google generateContent |
| [Portkey](https://portkey.ai/docs/introduction/what-is-portkey) | 托管；另有开源和 VPC 选项 | 套餐按每月请求数计，从免费的 Dev 到定制的 Enterprise；另付自己的供应商账单 | API 密钥、工作区（Enterprise 和部分 Pro） | 密钥达到上限即失效 | 按工作区开关模型 | OpenAI Chat 与 Responses、Anthropic Messages |
| [Helicone](https://docs.helicone.ai/gateway/overview) | 开源或托管 | 见厂商说明 | 文档未写明 | 文档未写明 | 文档未写明 | OpenAI 兼容 |
| [ATP Token](https://atptoken.ai/zh-cn/docs/how-it-works) | 托管 | 预付点数，公开价格表，不收平台费；5 美元起 | 项目，额度从组织、工作区逐级分配 | 余额用完返回 402 | 按项目设置，请求发给供应商前检查，不符返回 403 | OpenAI、Anthropic、Gemini |

“文档未写明”表示我们在厂商的公开文档里没有找到这一项，采用前请向厂商确认。

逐项对比与出处：[ATP Token vs OpenRouter](https://atptoken.ai/zh-cn/compare/atp-token-vs-openrouter/)、[ATP Token vs LiteLLM](https://atptoken.ai/zh-cn/compare/atp-token-vs-litellm/)、[ATP Token vs Vercel AI Gateway](https://atptoken.ai/zh-cn/compare/atp-token-vs-vercel-ai-gateway/)、[ATP Token vs Portkey](https://atptoken.ai/zh-cn/compare/atp-token-vs-portkey/)。

## 怎么选：六个问题

### 1. 网关必须部署在哪里？

如果流量不能经过第三方，就只能自建：LiteLLM proxy、Helicone 开源网关，或 Portkey 的开源版和 VPC 部署。其余几个都是托管服务。

### 2. 想怎么付费？

有三种模式：

- 供应商价格加充值手续费。OpenRouter：Standard 银行卡 5.5%（最低 0.80 美元）、Business 8%（[FAQ](https://openrouter.ai/docs/faq)）。
- 按供应商标价、token 不加价。Vercel AI Gateway，可能有支付手续费（[定价](https://vercel.com/docs/ai-gateway/pricing)）。
- 预付点数，公开价格表，不收平台费。ATP Token：1 点 = 0.01 美元，按量付费点数不会过期，充值 5 美元起（[点数如何运作](https://atptoken.ai/zh-cn/docs/credits)）。各模型费率见[模型价格表](https://atptoken.ai/zh-cn/models/?view=table)。

自建网关没有平台费，成本在供应商账单和工程时间上。

### 3. 预算设在哪一层？是硬上限吗？

这是各网关差异最大的地方。

- OpenRouter：guardrails 里的预算设在成员或密钥上，按天、周、月重置（[guardrails](https://openrouter.ai/docs/guides/features/guardrails)）；工作区预算的重置周期从每日到不重置都能选，各套餐都能用（[工作区预算](https://openrouter.ai/docs/guides/features/workspaces/workspace-budgets)，2026 年 12 月 22 日核实）。
- Vercel：团队、项目、密钥、成员四种预算。Vercel 称之为软上限：超过上限的那次请求仍会完成，之后的请求返回 402（[预算](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets)）。
- LiteLLM：按密钥、用户、团队或客户设置预算，重置周期如 `30d`。
- ATP Token：点数按组织 → 工作区 → 项目逐级分配，请求从项目余额扣点。没有重置周期，余额用完就返回 402，直到再次分配点数（[创建带预算上限的团队](https://atptoken.ai/zh-cn/docs/cb-budget-caps)）。

按周期重置的预算适合“这把密钥每月不超过 500 美元”；预付额度适合“这条产品线这个季度有 5,000 美元”。

### 4. 应用现在用哪些 SDK 格式？

大多数网关支持 OpenAI 格式。如果有服务用 Anthropic SDK（Claude Code 就是）或 Google GenAI SDK，要确认是否原生支持。OpenRouter、Vercel、LiteLLM 和 Portkey 的文档都写明支持 Anthropic Messages，LiteLLM 还支持 Google 的 generateContent。ATP Token 可以直接使用 OpenAI、Anthropic、Google GenAI 三种官方 SDK，其中 Claude 用 Anthropic SDK 调用，Gemini 文本模型用 Google GenAI SDK 调用（[OpenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-openai)、[Anthropic SDK](https://atptoken.ai/zh-cn/docs/sdk-anthropic)、[Google GenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-google)）。

### 5. 需要哪些模型和模态？

截至 2026 年 12 月，OpenRouter 定价页列出 100 多家供应商、700 多个模型。ATP Token 的[模型目录](https://atptoken.ai/zh-cn/models/)里有 138 个模型，包括 [Seedance 2.0](https://atptoken.ai/zh-cn/models/seedance-2-0/)、[Kling V3 Pro](https://atptoken.ai/zh-cn/models/kling-v3-pro/) 等视频模型，以及 [Nano Banana Pro](https://atptoken.ai/zh-cn/models/nano-banana-pro/) 等图像模型（[媒体模型](https://atptoken.ai/zh-cn/docs/media)）。如果只用得到几个前沿大模型，目录大小就没那么重要，先看其他几个问题。

### 6. 日志保留什么、保留多久？

ATP Token 的请求记录保留 7 天，用来排查问题，对账以账务事件为准（[请求记录 API](https://atptoken.ai/zh-cn/docs/console-api-logs)）。如果每月才复盘一次消费，请每周先导出或汇总一次。

## 逐个细看

### OpenRouter

- 适合：需要最大的托管模型目录，或想快速评估模型的团队。
- 管控：组织、工作区、ZDR 规则，以及可以设置预算、限定模型和供应商的 guardrails；所有套餐都能给单个密钥设置点数上限。
- 需要注意：购买点数要付手续费，点数可能在一年后失效，用 invoice 或采购单付款只列在 Enterprise 套餐里。完整说明见 [OpenRouter 替代方案怎么选](https://atptoken.ai/zh-cn/blog/openrouter-vs-enterprise-governance)。

### Vercel AI Gateway

- 适合：应用部署在 Vercel，或想用托管网关、按供应商标价付费的团队。
- 管控：四种预算范围、50/75/100% 消费提醒、请求记录、供应商与模型故障切换。
- 需要注意：预算是软上限；使用自带供应商密钥的消费不计入预算；部分管控功能要另外付费。

### LiteLLM

- 适合：希望网关完全由自己掌控、本来就在运维基础设施的平台团队。
- 管控：虚拟密钥、多层预算、用 access group 管理模型。
- 需要注意：要自己运维；给单个用户或密钥按模型设置预算，需要 Enterprise 许可。

### Portkey

- 适合：希望网关、监控和 guardrails 在同一个产品里的团队。
- 管控：预算可按 API 密钥和工作区设置，以金额或 token 计，可定期重置，适用于 Enterprise 和部分 Pro 套餐（[预算上限](https://portkey.ai/docs/product/ai-gateway/virtual-keys/budget-limits)）。
- 需要注意：Portkey 现在以 Prisma AIRS AI Gateway 的名义销售（[Portkey 文档](https://portkey.ai/docs/introduction/what-is-portkey)）。定价页会跳转到 Palo Alto Networks 的销售页面。日志在 Dev 套餐保留 3 天、Pro 30 天，Enterprise 可自定义（2026 年 12 月 22 日核实）。

### Helicone

- 适合：以监控为主的团队；网关开源。
- 管控：记录每个请求的 token 和费用，支持 100 多个模型的路由、故障切换和缓存。
- 需要注意：Mintlify 在 2026 年 3 月宣布收购 Helicone，Helicone 将转入维护模式，仍会提供安全更新、错误修复和新模型（[Mintlify](https://www.mintlify.com/blog/mintlify-acquires-helicone)）。网关概览文档里没有提到预算和访问控制功能，有需要请向厂商确认。

### ATP Token

- 适合：多个团队共用一笔 AI 预算，又要给每个项目单独分配额度、只启用审核过的模型的公司。
- 管控：组织 → 工作区 → 项目的层级、绑定项目的密钥、按项目设置可用模型、用点数额度做上限、逐条请求记录，以及 Owner、Admin、Member 三种角色（[团队与角色](https://atptoken.ai/zh-cn/docs/team)）。
- 需要注意：模型目录比 OpenRouter 小；点数不支持退款；请求记录保留 7 天。

## 同时用两个网关

有些团队会用两个网关：一个模型多，用来做研究和评估；一个管控严，用来跑生产环境。这样用要注意两点：生产环境的密钥不放在研究账号里，每个生产服务都有自己的密钥和预算。做法见[一个项目一把密钥](https://atptoken.ai/zh-cn/blog/one-project-one-key)。

## 用同一组提示词自己跑一遍

上面的表只能帮你缩小范围，最后还是要看模型对自己业务的效果。还没有 ATP 账号的话，先按[快速开始](https://atptoken.ai/zh-cn/docs/quickstart)注册并充值，再做下面四步。

1. 创建一个项目，启用两三个想对比的模型，例如 [claude-sonnet-4-6](https://atptoken.ai/zh-cn/models/claude-sonnet-4-6/)、[gemini-3-5-flash](https://atptoken.ai/zh-cn/models/gemini-3-5-flash/) 和 [deepseek-v4-flash](https://atptoken.ai/zh-cn/models/deepseek-v4-flash/)。
2. 分配少量点数，作为这次测试的上限，例如 500 点（5 美元）。
3. 用同一组提示词把每个模型都跑一遍，各用对应的 SDK：Claude 用 Anthropic SDK，Gemini 用 Google GenAI SDK，DeepSeek 用 OpenAI SDK，三套都用同一把项目密钥。
4. 在请求记录里对比每个请求的 token 和点数（[用量与记录](https://atptoken.ai/zh-cn/docs/monitoring)）。想看模型并排对比，见 [Gemini vs GPT](https://atptoken.ai/zh-cn/compare/gemini-vs-gpt/)。

## 延伸阅读

- [ATP Token vs Cloudflare AI Gateway](https://atptoken.ai/zh-cn/compare/atp-token-vs-cloudflare-ai-gateway/)
- [ATP Token vs Kong AI Gateway](https://atptoken.ai/zh-cn/compare/atp-token-vs-kong-ai-gateway/)
- [OpenRouter 替代方案怎么选](https://atptoken.ai/zh-cn/blog/openrouter-vs-enterprise-governance)
- [直接用 OpenAI API，还是接 OpenAI 兼容网关](https://atptoken.ai/zh-cn/blog/openai-api-vs-enterprise-ai-gateway)
- [大模型 API 消费上限对比](https://atptoken.ai/zh-cn/blog/ai-spending-caps-that-work)

## 常见问题

### 什么是 AI 网关？

AI 网关（也叫大模型网关、LLM 网关）架在应用和模型供应商之间，应用只接一个 API，就能调用多家模型。不同产品还会负责鉴权、供应商路由与故障切换、请求记录、消费上限和模型权限。

### AI 网关哪个好？

看你的条件。必须自建，选 LiteLLM、Portkey 或 Helicone 开源版。要最大的托管模型目录，选 OpenRouter。应用部署在 Vercel，选 Vercel AI Gateway。想给每个项目预付预算、单独限定可用模型，选 ATP Token。

### AI 网关和 LLM proxy 一样吗？

基本一样。proxy 把请求转发给供应商，对外的 API 保持不变；网关的范围更广，还要管密钥、预算、模型权限和日志。

### LiteLLM 免费吗？

LiteLLM proxy 是开源的，自建不收费，你要付的是供应商费用和服务器成本。部分功能需要 Enterprise 许可，例如给单个用户或密钥按模型设置预算。

### 用了网关还需要供应商账号吗？

自建网关需要，因为它用你的密钥调用供应商。OpenRouter、Vercel AI Gateway、ATP Token 这类托管网关可以直接向你收取模型用量的费用，部分也支持自带供应商密钥。

---

Tags: AI 网关, 大模型网关, ATP
