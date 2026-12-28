# 模型目录里有的模型，为什么调用还是返回 403

> 来源: https://atptoken.ai/zh-cn/blog/model-catalog-vs-access-control/
> 发表于: 2026-08-28 · 作者: Hung Chien (技术商务经理)

返回 403，是因为密钥所属的项目没有启用这个模型。模型目录列的是平台有哪些模型，项目设置才决定密钥能调用哪些。附请求示例，以及 OpenAI 和 OpenRouter 的做法。

## 重点摘要

- 模型目录列的是平台有哪些模型。在 ATP Token 上，密钥能调用哪些模型，由项目启用了哪些模型决定；调用没启用的模型会直接返回 403，请求不会发给供应商。
- OpenAI 用每个项目的 Model usage 限定模型，OpenRouter 在 guardrail 里限定，作用相同。
- 可用模型按用途来定，写明模型和价格，例如客服机器人只启用 claude-haiku-4-5 与 gemini-3-5-flash。

模型目录列出平台有哪些模型，模型访问控制决定某把密钥能调用其中哪几个，两件事分开管。在 ATP Token 上，每次收到请求，网关都会检查项目有没有启用这个模型，没启用就返回 403，请求不会发给任何供应商。

## 能不能调用，要看四个问题

| 问题 | ATP Token 检查什么 | 不通过时 |
|---|---|---|
| 这把密钥有效吗？ | 认证 | 401 |
| 平台上有这个模型吗？ | [模型目录](https://atptoken.ai/zh-cn/models) | 目录里找不到这个模型 |
| 这把密钥的项目可以调用它吗？ | 项目的可用模型 | 403，请求不会发给供应商 |
| 项目余额够不够？ | 项目的点数余额 | 402 |

这些检查有先后顺序。网关先验证密钥，再核对项目的可用模型，然后把请求转给供应商，最后按 token 计费、从项目余额里扣点（[运作方式](https://atptoken.ai/zh-cn/docs/how-it-works)）。所以模型可能通过第二项检查，却卡在第三项。

## GET /v1/models 返回什么

请求使用你的项目密钥和 OpenAI 格式的 base URL：

```
curl https://api.atptoken.ai/v1/models \
  -H "Authorization: Bearer $ATP_API_KEY"
```

响应是 OpenAI 风格的列表。每个 `id` 就是请求中 `model` 字段要填的字符串：

```
{
  "object": "list",
  "data": [
    { "id": "deepseek-v4-flash", "object": "model", "created": 1700000000, "owned_by": "llm-gateway" },
    { "id": "gpt-5.4", "object": "model", "created": 1700000000, "owned_by": "llm-gateway" }
  ]
}
```

这份列表只有能在 OpenAI 格式端点调用的对话模型（见[查询 API 密钥能用哪些模型](https://atptoken.ai/zh-cn/docs/models)）。项目的全部可用模型，请用 `GET /v1/project/models` 查。最新的模型 ID 从这两份列表里取，不要从供应商后台或博客文章里抄。

## 403 意味着什么

ATP Token 返回 403，表示密钥有效、模型 ID 也存在，但密钥所属的项目没有启用这个模型（见[错误码](https://atptoken.ai/zh-cn/docs/errors)）。请求在授权这一步就停下，不会发给任何供应商。和 ATP 的其他响应一样，它带有 `x-request-id` 响应头。

例如，一位开发者在目录里看到 `claude-opus-4-8`，就在功能分支里把客服机器人换成了它。客服机器人的项目只启用了 claude-haiku-4-5 与 gemini-3-5-flash，所以在 staging 环境发第一个请求就返回 403。限定可用模型，拦的就是这种改动。以 2,000 token 的提示词加 300 token 的回复为例。按 ATP 价格，在 [claude-opus-4-8](https://atptoken.ai/zh-cn/models/claude-opus-4-8/)（每百万 token 输入 5 美元、输出 25 美元）上需要 1.75 点，在 [claude-haiku-4-5](https://atptoken.ai/zh-cn/models/claude-haiku-4-5/)（1 美元和 5 美元）上只需 0.35 点，每条回复相差五倍。

客户端代码要注意两点。第一，不要重试 403，重试多少次结果都一样。第二，把错误连同请求 ID 记录下来，交给项目负责人，由负责人修改代码里的模型，或请管理员（Admin）给项目启用这个模型。

## OpenAI 与 OpenRouter 怎么限制模型

| 平台 | 模型规则放在哪里 | 生效范围 |
|---|---|---|
| OpenAI API | 项目设置的 Limits 中的 Model usage（[Help Center](https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform)） | 每个项目 |
| OpenRouter | Guardrail 中的可用模型设置（[guardrails](https://openrouter.ai/docs/guides/features/guardrails)） | 每位成员或每把密钥；多个 guardrail 同时适用时，只有所有 guardrail 都允许的模型可用 |
| ATP Token | 项目的可用模型（[工作区与项目](https://atptoken.ai/zh-cn/docs/resources)） | 每个项目，不按密钥设置；至少启用一个模型 |

OpenAI 把 Model usage 设置和项目的每月消费上限、通知阈值放在一起。OpenRouter 的同一个 guardrail 里还可以设置消费上限与可用供应商，多条规则同时适用时，以最严格的为准。ATP Token 的可用模型和点数额度都设在项目上，项目里的每把密钥都继承这两项。

## 可用模型怎么定：四个项目模板

| 项目 | 可用模型 | ATP 价格，每百万 token（输入 / 输出） | 分配建议 |
|---|---|---|---|
| support-bot-prod | [claude-haiku-4-5](https://atptoken.ai/zh-cn/models/claude-haiku-4-5/)、[gemini-3-5-flash](https://atptoken.ai/zh-cn/models/gemini-3-5-flash/) | 1 / 5 美元；1.5 / 9 美元 | 按回复量推算 |
| coding-agent | [claude-sonnet-4-6](https://atptoken.ai/zh-cn/models/claude-sonnet-4-6/)、[gpt-5.4](https://atptoken.ai/zh-cn/models/gpt-5.4/) | 3 / 15 美元；2.5 / 15 美元 | 按团队分配，每周复核 |
| batch-classification | [deepseek-v4-flash](https://atptoken.ai/zh-cn/models/deepseek-v4-flash/)、qwen-3-7-flash | 0.2 / 0.4 美元；0.03 / 0.13 美元（提示词 32K 以内） | 按任务推算 |
| research-sandbox | claude-opus-4-8、[gpt-5.5](https://atptoken.ai/zh-cn/models/gpt-5.5/) | 5 / 25 美元；5 / 30 美元 | 小额、固定 |

1. **先用通过评测、单价最低的模型**，再加一个其他厂商的模型备用。同一个模型 ID 在不同供应商之间的故障切换，由网关自动处理（[供应商路由与故障切换](https://atptoken.ai/zh-cn/docs/provider-routing)）；第二个模型是留给你在代码里换模型时用的。Gemini 与 GPT 怎么选，见 [Gemini vs GPT](https://atptoken.ai/zh-cn/compare/gemini-vs-gpt/)。
2. 前沿模型单独放一个项目，额度给小一点。这样研究团队能用 Opus 与 GPT-5.5，客服机器人也不会因为改了一行配置就切过去。
3. 给项目加模型，要走变更申请。管理资源需要管理员（Admin）权限，活动记录里会留下资源更新（[用量与记录](https://atptoken.ai/zh-cn/docs/monitoring)）。
4. 限定模型的同时，也要设预算。只限制模型、不限制余额，账单一样可能失控（[大模型 API 消费上限对比](https://atptoken.ai/zh-cn/blog/ai-spending-caps-that-work)）。

## 设好可用模型，再逐个测一遍

1. 在“资源”页面创建项目，并选择可用模型（[工作区与项目](https://atptoken.ai/zh-cn/docs/resources)）。
2. 给项目分配点数，再在项目里创建密钥（[管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys)）。
3. 调用 `GET /v1/project/models`，把完整的模型 ID 复制到配置文件。
4. 在 staging 环境，用配置里的每个模型各发一个测试请求。200 表示有权限；403 表示项目没有启用这个模型；422 表示这个模型走别的入口，错误信息会写明是哪一个。
5. 部署后在请求记录中按状态筛选，找出 403。

## 延伸阅读

- [一个项目一把密钥](https://atptoken.ai/zh-cn/blog/one-project-one-key)
- [大模型 API 消费上限对比](https://atptoken.ai/zh-cn/blog/ai-spending-caps-that-work)
- [AI 网关怎么选](https://atptoken.ai/zh-cn/blog/ai-gateway-comparison-2026)

## 常见问题

### GET /v1/models 会列出我的密钥能用的所有模型吗？

不会。它只列能在 OpenAI 格式端点调用的对话模型。要看项目的全部可用模型，请调用 GET /v1/project/models。

### 为什么目录里有的模型，调用时却返回 403？

平台上有这个模型，但你的密钥所属的项目没有启用它。ATP Token 验证密钥后会检查项目启用了哪些模型，没启用就返回 403，请求不会发给供应商。可以改用已启用的模型，或请项目管理员（Admin）启用它。

### 什么是模型访问控制？

模型访问控制规定某个项目、密钥或成员可以调用哪些模型 ID。请求范围以外的模型，不管应用代码怎么写，平台都会拒绝。

### 可以限制 OpenAI 项目能用哪些模型吗？

可以。在 OpenAI API 平台，项目的 Limits 设置里有 Model usage 一项，可以选择该项目能用哪些模型，每月消费上限与通知阈值也在同一处设置。

### ATP Token 的模型权限是按密钥还是按项目设置？

按项目。同一个项目里的每把密钥，能调用的模型都一样；每个项目至少要启用一个模型。

---

Tags: 可用模型, 模型访问控制, AI 网关, ATP
