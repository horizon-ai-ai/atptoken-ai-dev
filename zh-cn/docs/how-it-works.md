# Gateway 运作方式：一次请求经过的四个阶段

> Source: https://atptoken.ai/zh-cn/docs/how-it-works/

Gateway 位于你的程序和上游模型供应商之间。不论用哪种 SDK 格式，每次请求都会依次经过验证、模型授权、路由和计费四个阶段。

## 请求经过的路径

你的程序带着 `atp-…` 密钥，用 OpenAI、Anthropic 或 Gemini 格式发出请求。Gateway 依次走完下面四个阶段，再由选中的供应商运行模型。

**一个请求经过 Gateway**

1. 验证 — 密钥检查 — 没带密钥、已停用或已过期时返回 `401 token_revoked`
2. 授权模型 — 模型权限 — 没有权限返回 `403`，请求了错误的端点返回 `422`
3. 路由到供应商 — 自动切换 — 供应商报错或超时就换另一家
4. 计费 — 点数 — 余额用完返回 `402`

## 1. 验证

Gateway 先验证项目（project）API 密钥，转发给上游前会把它移除，所以供应商看不到你的 ATP 密钥。密钥可以放在 `Authorization: Bearer` 或 `x-api-key`。没带密钥、密钥被停用或已过期，都会返回 `401 token_revoked`，先检查请求头是否真的发出去了。见[验证方式](https://atptoken.ai/zh-cn/docs/auth.md)。

## 2. 授权模型

项目必须有所请求模型的权限。没有权限时，请求还没发到供应商就会返回 `403`，不收费。模型权限在项目上设置，不在密钥上设置。另外，每个模型只能通过对应格式的端点调用：OpenAI 格式是 `/v1/chat/completions` 或 `/v1/responses`，Anthropic 格式是 `/v1/messages`，Gemini 格式是 `/v1beta/models/{model}:generateContent`。请求了错误的端点会返回 `422`，报错信息会给出正确的端点。见[查询 API 密钥能用哪些模型](https://atptoken.ai/zh-cn/docs/models.md)。

## 3. 路由到供应商

Gateway 从提供这个模型的供应商里选一家，供应商报错或超时就切换到另一家。所以不论由哪一家提供服务，你调用的都是同一个模型 ID。见[供应商路由与故障切换](https://atptoken.ai/zh-cn/docs/provider-routing.md)。

## 4. 计费

输入和输出 token 换算成点数，从项目余额扣款。按请求计费，不按尝试次数计费：一次请求在记录里可能有好几条，不要相加。余额用完后，请求会返回 `402`。见[点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md)。

## Gateway 处理什么、不改什么

你用哪种 SDK 格式发请求，就收到同一种格式的响应。Gateway 不会把一种格式转成另一种，但会在请求里加上少量内容。

| 项目 | Gateway 怎么处理 |
|---|---|
| 密钥验证与供应商验证 | 由 Gateway 处理 |
| 模型权限检查 | 由 Gateway 处理 |
| 供应商选择与故障切换（fallback） | 由 Gateway 处理 |
| 计费与点数扣款 | 由 Gateway 处理 |
| 请求格式 | 保持 SDK 的格式 |
| 请求内容 | 你没设缓存时，可能补上缓存设置 |
| 响应格式 | 保持 SDK 的格式 |
| 流式事件 | 保持 SDK 的事件格式 |
| 模型输出 | 不改内容 |

`usage` 里的输入 token 可能比你自己的文本多几个。缓存设置见[提示词缓存](https://atptoken.ai/zh-cn/docs/messages.md#提示词缓存)。

### 迁移现有集成

迁移现有的 OpenAI、Anthropic 或 Gemini 集成，只要改三处：base URL、密钥和模型 ID。前提是要调用的模型支持对应 SDK 的格式。另外注意两点：

- `stream` 不传或传 `false`，会返回一个 JSON；要流式输出就传 `true`。
- HTTP `200` 不代表模型用到了你传的每个字段。有些模型会直接忽略不支持的字段，关键字段请先测试。

每个 API 响应都带 `x-request-id`，反馈问题时请附上。

## 各阶段详细说明

- [验证方式](https://atptoken.ai/zh-cn/docs/auth.md)
  密钥可以放在哪些位置，以及 `401` 代表什么。
- [查询 API 密钥能用哪些模型](https://atptoken.ai/zh-cn/docs/models.md)
  把模型 ID 写进代码之前，先列出这把项目密钥能调用哪些模型。
- [供应商路由与故障切换](https://atptoken.ai/zh-cn/docs/provider-routing.md)
  Gateway 什么时候切换到另一家供应商，以及你会看到哪些状态码。
- [点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md)
  哪些用量会计费，以及项目余额用完后会怎样。

## 下一步

- [快速开始](https://atptoken.ai/zh-cn/docs/quickstart.md) — 通过 Gateway 发送第一个请求。
- [直接用 OpenAI API，还是接 OpenAI 兼容网关](https://atptoken.ai/zh-cn/blog/openai-api-vs-enterprise-ai-gateway/) — 直接调用供应商和经过网关有什么区别。
- [AI 网关怎么选](https://atptoken.ai/zh-cn/blog/ai-gateway-comparison-2026/) — 各家 AI 网关的比较。
