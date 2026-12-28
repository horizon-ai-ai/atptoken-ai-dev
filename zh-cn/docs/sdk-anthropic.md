# Anthropic SDK

> Source: https://atptoken.ai/zh-cn/docs/sdk-anthropic/

官方 Anthropic SDK 可以直接用。把 base URL 设成 Gateway（不用加 `/v1`，SDK 会自动补上 `/v1/messages`），填上项目（project）的 API 密钥，就能调用项目已启用、支持 `/v1/messages` 的模型。

## 设置客户端

| 设置 | 值 |
|---|---|
| Base URL | `https://api.atptoken.ai` |
| 验证 | `x-api-key: atp-…`（SDK 默认；`Authorization: Bearer` 也可以） |
| 模型 | 项目已启用、支持 `/v1/messages` 的模型（用 GET /v1/project/models 查） |

不要用 `GET /v1/models` 查 Claude 模型：那是 OpenAI 的清单端点，里面没有 `claude-*`。SDK 的 `models.list()` 请求的也是 `/v1/models`，所以不会报错，但看不到这些模型。Gateway 没有另外提供 Anthropic 格式的清单端点；完整清单请用 `GET /v1/project/models`。

文本模型不支持 `/v1/messages` 时返回 `422`，报错信息会给出正确的端点。

## 发送第一个请求

```Python
from anthropic import Anthropic

client = Anthropic(base_url="https://api.atptoken.ai", api_key="atp-...")
msg = client.messages.create(
    model="<model from GET /v1/project/models>",
    max_tokens=256,
    stream=False,
    messages=[{"role": "user", "content": "hi"}],
)
print(msg.content[0].text)
```

```Node.js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({ baseURL: "https://api.atptoken.ai", apiKey: "atp-..." });
const msg = await client.messages.create({
  model: "<model from GET /v1/project/models>",
  max_tokens: 256,
  stream: false,
  messages: [{ role: "user", content: "hi" }],
});
console.log(msg.content[0].text);
```

## 流式输出和系统提示词

调用这个端点要注意三点：

- `max_tokens` 是必填（OpenAI 格式不是）。
- 请求头要带 `anthropic-version`；SDK 会自动带上，自己发请求的写法见 [/v1/messages](https://atptoken.ai/zh-cn/docs/messages.md)。
- `stream` 不传或传 `false`，会返回一个 JSON；要流式输出就传 `true`，见 [Anthropic SSE](https://atptoken.ai/zh-cn/docs/sse-anthropic.md)。

顶层的 `system` 字段可以是字符串，也可以是文本块数组。

要用工具，直接复制[工具调用](https://atptoken.ai/zh-cn/docs/messages.md#工具调用)里两个请求的完整示例。

## 下一步

- [/v1/messages](https://atptoken.ai/zh-cn/docs/messages.md) — 端点的全部参数
- [Anthropic SSE](https://atptoken.ai/zh-cn/docs/sse-anthropic.md) — 流式输出时要读的事件序列
- [在 ATP 上运行 Claude Code](https://atptoken.ai/zh-cn/docs/cb-claude-code.md) — 把 Claude Code 指向 Gateway
