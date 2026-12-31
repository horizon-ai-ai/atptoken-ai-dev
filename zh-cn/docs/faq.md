# 常见问题

> Source: https://atptoken.ai/zh-cn/docs/faq/

ATP Token 常见问题：怎么连接 Gateway、能调用哪些模型、用量怎么计费。

## 连接 Gateway

### 有 MCP 服务器吗？

有。名称是 `atptoken-api-docs`，URL 是 `https://mcp.atptoken.ai/mcp`。Claude Code、Codex 等智能体可以用它查 API 文档、实时查询模型，并在发送视频任务前先检查。添加它不需要密钥，只有“实时查询模型”要带你的密钥。各工具的设置方式见[添加 ATP MCP 服务器](https://atptoken.ai/zh-cn/docs/mcp.md)。

### 需要专门的 SDK 吗？

不需要。官方的 OpenAI、Anthropic 和 Google GenAI（`google-genai`）SDK 都可以直接用。把 base URL 指向 Gateway，再填项目（project）API 密钥即可。旧的 `google-generativeai` 已弃用。每个模型只支持一种 SDK 格式；请求了错误的端点会返回 `422`，报错信息会给出正确的端点。见[把编程智能体接入 ATP](https://atptoken.ai/zh-cn/docs/agents.md)。

### base URL 填什么？

Anthropic 与 Gemini 格式填 `https://api.atptoken.ai`（Gemini 还要设置 `apiVersion: "v1beta"`），OpenAI 格式填 `https://api.atptoken.ai/v1`。具体写法见各 SDK 页。

可用的路径以 `/v1`、`/v1beta`、`/omni`、`/typesafe` 或 `/upload` 开头。

请求其他路径，或 OpenAI 格式的 base URL 少了 `/v1`，会返回 `403` 和一个 HTML 页面。

### 支持流式输出吗？

支持，把 `stream` 设为 `true`。传 `false` 或不带这个字段，会返回一个 JSON。

Gemini 没有 `stream` 字段，流式输出要改用 `:streamGenerateContent` 端点。见 [Gemini SSE](https://atptoken.ai/zh-cn/docs/sse-gemini.md)。

## 模型与可用性

### 我的密钥能调用哪些模型？

只能调用所属项目的可用模型。用同一把密钥请求 `GET /v1/project/models` 可以拿到完整清单，文本、媒体、向量、决策、提示词模型都在里面。

`GET /v1/models` 只是 OpenAI 格式的清单：只列 `/v1/chat/completions` 与 `/v1/responses` 支持的对话模型，所以 `claude-*`（用 `/v1/messages`）、Gemini（在 `/v1beta/models`）、媒体与向量模型都不在里面。

`GET /v1/models` 里没有，不代表不能用。以 `GET /v1/project/models` 为准：那里也没有，才是项目没有启用，请求会返回 `403`，不收费。见[查询 API 密钥能用哪些模型](https://atptoken.ai/zh-cn/docs/models.md)。

### 某个供应商出故障会怎样？

一个模型可以有多家供应商，其中一家出问题时，Gateway 会自动切换到另一家。如果某个模型的所有供应商都不可用，你会收到带 `Retry-After` 的 `503`。见[供应商路由与故障切换](https://atptoken.ai/zh-cn/docs/provider-routing.md)。

### 为什么推理模型返回 200，但内容是空的？

因为 `max_tokens` 设得太低。推理模型（extended thinking）的思考也占用这个额度，还没生成可见输出就用完时，会返回空的 `200`；在 `/v1/chat/completions`，`finish_reason` 是 `length` 或 `max_output_tokens`，取决于模型。

把 `max_tokens` 调到足够覆盖“思考 + 预期输出”即可。见[错误码](https://atptoken.ai/zh-cn/docs/errors.md)。

### ATP Token 只有文本模型吗？

不是。目录里还有图像、视频、语音（TTS）和向量模型。媒体模型只支持异步调用：创建任务、轮询，24 小时内用预签名 URL 下载。各模态的用途与计费方式见[媒体模型](https://atptoken.ai/zh-cn/docs/media.md)。

## 计费与用量

### 怎么计费？点数可以退款吗？

文本模型按输入和输出 token 计费，其他类型的模型各有自己的计费单位。用量用点数支付（1 点 = 0.01 美元）。充值和点数都不支持退款。见[点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md)与[充值与钱包](https://atptoken.ai/zh-cn/docs/topup.md)。

### 怎么查看花了多少？

用量页按模型和密钥汇总点数与 token；请求记录里能查到每一次请求。按请求计费，不按尝试次数计费：一次请求在记录里可能有好几条，不要相加。见[用量与记录](https://atptoken.ai/zh-cn/docs/monitoring.md)与[追踪消耗](https://atptoken.ai/zh-cn/docs/spend.md)。

## 下一步

- [快速开始](https://atptoken.ai/zh-cn/docs/quickstart.md) — 创建一把项目密钥，发送第一个请求。
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 每个状态码代表什么、先检查什么。
- [点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md) — 用量怎么换算成点数、点数花在哪里。
