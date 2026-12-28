# 总览

> Source: https://atptoken.ai/zh-cn/docs/overview/

ATP 用一个 API 提供多家 AI 模型，供应商出问题时会自动切换，账单也只有一张。

- [快速开始](https://atptoken.ai/zh-cn/docs/quickstart.md)
  六个步骤，从充值到在控制台查到第一次请求。
- [API 参考](https://atptoken.ai/zh-cn/docs/chat.md)
  端点、参数、响应与错误码。
- [SDK 与编程智能体](https://atptoken.ai/zh-cn/docs/agents.md)
  把 OpenAI、Anthropic、Google SDK，或 Claude Code、Codex 指向 Gateway，或加上 ATP 的 MCP 服务器（<https://mcp.atptoken.ai/mcp>）。
- [使用控制台](https://atptoken.ai/zh-cn/docs/console-setup.md)
  设置组织、项目和密钥，查看用量和账单。

## 发送第一个请求

把 `MODEL_ID` 换成 [GET /v1/models](https://atptoken.ai/zh-cn/docs/models.md) 返回的模型 ID（这份清单列的是 `/v1/chat/completions` 的文本模型），或从示例上方的模型菜单里选一个。先把项目 API 密钥放进 `$ATP_API_KEY`；[快速开始](https://atptoken.ai/zh-cn/docs/quickstart.md)里有完整步骤。`stream` 不传或传 `false`，会返回一个 JSON；要流式输出就传 `true`。

```curl
curl https://api.atptoken.ai/v1/chat/completions \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID",
    "stream": false,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

## 主要功能

- **一个 API，多种模型。** `GET /v1/project/models` 会列出你的项目（project）可用的全部模型，文本、媒体、向量、决策、提示词模型都在里面。见[查询 API 密钥能用哪些模型](https://atptoken.ai/zh-cn/docs/models.md)。
- **三种请求格式。** 官方 OpenAI、Anthropic、Google GenAI SDK 都可以直接用，换掉 base URL、密钥和模型 ID 即可。Claude 模型用 Anthropic 格式，Gemini 文本模型用 Gemini 格式，其他文本模型用 OpenAI 格式。文本模型请求了错误的端点时返回 `422`，报错信息会给出正确的端点。
- **自动故障切换。** 一个模型背后可以有多家供应商，某一家出问题时会切换到另一家，模型 ID 不用改。见[供应商路由与故障切换](https://atptoken.ai/zh-cn/docs/provider-routing.md)。
- **一张账单。** 所有模型和供应商的用量都用点数计费。见[点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md)。

## 三种接入方式

| 方式 | 适合 |
|---|---|
| API | 任何编程语言，自己控制每个请求字段，不用装依赖 |
| SDK | 已经在用 OpenAI、Anthropic 或 Google SDK，需要类型安全 |
| 编程智能体 | Claude Code、Codex 等支持上述格式的工具 |

## AI 成本与网关相关文章

- [大模型成本怎么降：企业可以做的 10 件事](https://atptoken.ai/zh-cn/blog/enterprise-ai-cost-management-guide/)
- [AI 网关怎么选](https://atptoken.ai/zh-cn/blog/ai-gateway-comparison-2026/)
- [大模型上线后账单为什么暴涨](https://atptoken.ai/zh-cn/blog/why-ai-bills-explode-after-go-live/)

## 下一步

- [快速开始](https://atptoken.ai/zh-cn/docs/quickstart.md) — 六个步骤，从创建项目密钥到发出第一次请求。
- [运作方式](https://atptoken.ai/zh-cn/docs/how-it-works.md) — 一次请求怎么经过验证、模型授权、路由和计费。
- [价格](https://atptoken.ai/zh-cn/docs/pricing-model.md) — 输入和输出 token 怎么换算成点数。没有月费。
