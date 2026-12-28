# 直接用 OpenAI API，还是接 OpenAI 兼容网关

> 来源: https://atptoken.ai/zh-cn/blog/openai-api-vs-enterprise-ai-gateway/
> 发表于: 2026-08-19 · 作者: Hung Chien (技术商务经理)

只用 OpenAI 的模型，直接接 OpenAI API 就够了。要加第二家供应商，或让多家共用一笔预算，再换成网关；用 OpenAI SDK 的代码只改 base URL、密钥和模型 ID。

## 重点摘要

- OpenAI 兼容 API 的请求和响应格式与 OpenAI 相同，官方 OpenAI SDK 只要更换 base URL 和密钥就能使用。
- OpenAI 平台本身已有项目、项目级消费上限和模型限制，但只管 OpenAI 的模型。要用第二家供应商，或让多家供应商共用一笔预算时，才值得加网关。
- 在 ATP Token 上，用 OpenAI SDK 的代码要改的是 base URL、密钥（换成 atp- 开头的项目密钥）和模型 ID（从 GET /v1/models 获取）。Claude 和 Gemini 模型用各自的 SDK 调用，密钥是同一个。

OpenAI 兼容 API 的请求和响应格式跟 OpenAI API 一样，官方 OpenAI SDK 换掉 base URL 和密钥就能调用。该不该换过去，要看你用几家供应商的模型，以及预算要不要放在一起管。

## 什么时候直接用，什么时候加网关

只有一个团队、只用 OpenAI 的模型，而且用 OpenAI 的项目上限就能管住预算，那就直接用 OpenAI API。

出现下列任一情况，就该加一层 OpenAI 兼容网关：

- 开始用第二家供应商，例如写代码用 Claude、大批量分类用 Gemini Flash，而财务希望只有一张账单、一套上限。
- 多个团队共用一笔 AI 预算，每个团队都要有自己的上限和模型清单，而且对所有供应商都有效。
- 想用自己的提示词对比几家供应商的模型，又不想每家都开一个账号。

## OpenAI 平台已经提供的管控

如果只用 OpenAI 一家，过去要靠网关才能实现的管控，OpenAI 平台大多已经自带：

- 项目可以把测试和生产环境分开，各自有密钥、速率上限和消费上限（[生产环境最佳实践](https://developers.openai.com/api/docs/guides/production-best-practices)）。
- 两种消费管控：消费提醒只发通知，请求照常处理；硬性消费上限会让受影响的请求返回 429（[速率限制说明](https://developers.openai.com/api/docs/guides/rate-limits)）。
- 项目级的“Model usage”设置，限制项目可以调用哪些模型（[管理项目](https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform)）。
- 用量等级（usage tier）：累计付款达到一定金额之前，每月消费有上限，从 Free 的每月 100 美元到 Grow 的每月 200,000 美元。

如果只调用 OpenAI 的模型，先把这些功能用好。

## 直接接入的局限

上面这些上限只管 OpenAI 的模型。团队一接入 Claude，Anthropic 控制台里又有另一套工作区、消费上限和密钥（[Anthropic 工作区](https://platform.claude.com/docs/en/manage-claude/workspaces)）。再加上 Gemini，就是第三个控制台。结果就是：

- 密钥有三套：签发要在三个地方做，有人离职时撤销也要在三个地方做。
- 预算有三套，互相看不到，“客服机器人每月跨所有供应商最多花 3,000 美元”这样的规则在哪个控制台都设不了。
- 月底收到三张格式不同的账单。

加上网关后，密钥、上限和日志都只有一套，对所有供应商都有效。

## 代码要改哪里

GPT、DeepSeek、GLM 这类走 OpenAI 格式端点的模型，在 ATP Token 上照常用 OpenAI SDK 调用，只改三个值（[OpenAI SDK 说明](https://atptoken.ai/zh-cn/docs/sdk-openai)、[从 OpenAI 迁移](https://atptoken.ai/zh-cn/docs/cb-migrate-openai)）：

```
import os

from openai import OpenAI

# 原来：client = OpenAI(api_key="sk-...")
client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])

for model in ["gpt-5.4", "deepseek-v4-flash", "glm-5-2"]:
    r = client.chat.completions.create(
        model=model,
        stream=False,
        messages=[{"role": "user", "content": "请给这张工单分类：“退款十天还没到账”"}],
    )
    print(model, r.choices[0].message.content, r.usage.total_tokens)
```

不变的部分：Chat Completions 的请求内容、响应内容、`stream=True` 的流式输出（[OpenAI SSE](https://atptoken.ai/zh-cn/docs/sse-openai)），以及工具定义。

会变的部分：

- 每次调用都明确传 `stream`，写 `true` 或 `false`，不要依赖默认值。
- 用 OpenAI SDK 时，模型 ID 从 `GET /v1/models` 获取。`GET /v1/project/models` 列的是项目可以调用的所有模型，包括走其他格式的（[查询 API 密钥能用哪些模型](https://atptoken.ai/zh-cn/docs/models)）。OpenAI 模型沿用 `gpt-5.4` 这类熟悉的名称；其他模型用 `deepseek-v4-flash` 这类 ID。
- 调用项目未启用的模型，会直接返回 403，不会发给任何供应商。
- 项目点数用完时，请求返回 402（[错误码](https://atptoken.ai/zh-cn/docs/errors)）。
- ATP 的 OpenAI 格式端点有下面五个。代码如果调用其他 OpenAI 端点，迁移前先查 API 参考，例如 [/v1/chat/completions](https://atptoken.ai/zh-cn/docs/chat)。
  - `/v1/chat/completions`
  - `/v1/responses`
  - `/v1/embeddings`
  - `/v1/files`
  - `/v1/models`

Claude 和 Gemini 模型用各自的 SDK：Claude 用 [Anthropic SDK](https://atptoken.ai/zh-cn/docs/sdk-anthropic)（`/v1/messages`），Gemini 文本模型用 [Google GenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-google)（`generateContent`）。两套的 base URL 都填 `https://api.atptoken.ai`，密钥用同一把项目密钥。模型发错端点会返回 422，例如把 Claude 发到 `/v1/chat/completions`；错误信息会写明正确的端点。

## 同样的用量，六个模型各要花多少

假设一个分类服务每月处理 100 万个请求，每个请求输入 1,000 个 token、输出 300 个 token。一个月就是 10 亿个输入 token、3 亿个输出 token，按各模型页的价格计算：

| 模型 | 输入/输出（每 100 万 token） | 每月输入 | 每月输出 | 每月合计 |
|---|---|---|---|---|
| [gpt-5.5](https://atptoken.ai/zh-cn/models/gpt-5.5/) | $5 / $30 | $5,000 | $9,000 | $14,000 |
| [claude-sonnet-4-6](https://atptoken.ai/zh-cn/models/claude-sonnet-4-6/) | $3 / $15 | $3,000 | $4,500 | $7,500 |
| [gpt-5.4](https://atptoken.ai/zh-cn/models/gpt-5.4/) | $2.5 / $15 | $2,500 | $4,500 | $7,000 |
| [gemini-3-5-flash](https://atptoken.ai/zh-cn/models/gemini-3-5-flash/) | $1.5 / $9 | $1,500 | $2,700 | $4,200 |
| [claude-haiku-4-5](https://atptoken.ai/zh-cn/models/claude-haiku-4-5/) | $1 / $5 | $1,000 | $1,500 | $2,500 |
| [deepseek-v4-flash](https://atptoken.ai/zh-cn/models/deepseek-v4-flash/) | $0.2 / $0.4 | $200 | $120 | $320 |

价格只是一方面。换模型之前，先从质量达标的模型里挑两三个单价最低的，用几百张真实工单各跑一遍。可以从 [DeepSeek 与 Claude](https://atptoken.ai/zh-cn/compare/deepseek-vs-claude/)、[Gemini 与 GPT](https://atptoken.ai/zh-cn/compare/gemini-vs-gpt/) 的对比页开始。

## 迁移清单

1. 列出代码里每个创建 OpenAI 客户端的地方，以及各自调用的端点。
2. 在 ATP 为每个服务创建一个项目，只启用该服务需要的模型（[工作区与项目](https://atptoken.ai/zh-cn/docs/resources)）。
3. 给每个项目分配点数。每次请求都从这笔额度里扣点，用完后请求会被拒绝（[创建带预算上限的团队](https://atptoken.ai/zh-cn/docs/cb-budget-caps)）。
4. 每个项目签发一把密钥，存进密钥管理工具（[管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys)）。
5. 先在测试环境修改 base URL、密钥和模型 ID，每次调用都传 `stream`，再对比输出结果，并在请求记录里核对 token 数（[用量与记录](https://atptoken.ai/zh-cn/docs/monitoring)）。
6. 生产环境一次迁移一个服务，最后撤销不再使用的 OpenAI 密钥。

第 2 到第 5 步在控制台里点哪里、代码怎么写，[快速开始](https://atptoken.ai/zh-cn/docs/quickstart)有逐步说明。

## 延伸阅读

- [AI 网关怎么选](https://atptoken.ai/zh-cn/blog/ai-gateway-comparison-2026)
- [大模型 token 费用怎么算](https://atptoken.ai/zh-cn/blog/how-to-read-your-ai-bill)
- [OpenRouter 替代方案怎么选](https://atptoken.ai/zh-cn/blog/openrouter-vs-enterprise-governance)

## 常见问题

### 什么是 OpenAI 兼容 API？

指请求和响应格式与 OpenAI 相同的 API，通常是 Chat Completions 端点。官方 OpenAI SDK 更换 base URL 和 API 密钥后就能直接调用。

### 可以用 OpenAI SDK 调用 Claude 或 Gemini 吗？

要看网关。在 ATP Token 上，Claude 用 Anthropic SDK 调用，Gemini 文本模型用 Google GenAI SDK 调用，base URL 都是 https://api.atptoken.ai，用同一把项目密钥。OpenAI SDK 能调用的是 GET /v1/models 列出的模型，发错端点会返回 422。

### OpenAI 能为每个项目设置消费上限吗？

能。OpenAI 项目可以设置消费提醒（只通知，请求照常处理）和硬性消费上限（受影响的请求返回 429），也能限制项目可以使用哪些模型。

### OpenAI API 有哪些替代方案？

如果是想换模型，常见的选择有 Anthropic 的 Claude、Google 的 Gemini，以及 DeepSeek、Qwen 等开放权重模型。想同时使用多家，又只想管一套密钥、上限和日志，可以通过网关调用。

### 改用 OpenAI 兼容网关需要重写代码吗？

如果用的是 Chat Completions，通常不需要，更换 base URL、密钥和模型 ID 即可。代码如果还用到其他 OpenAI 端点，先查一下网关的 API 参考。

---

Tags: OpenAI 兼容 API, OpenAI API, ATP
