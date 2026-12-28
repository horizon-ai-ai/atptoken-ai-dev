# /v1/chat/completions 的流式输出（SSE）

> Source: https://atptoken.ai/zh-cn/docs/sse-openai/

在 /v1/chat/completions 设置 `stream: true`，Gateway 就会以 OpenAI 格式的 SSE chunk 流式返回结果。

## 请求

加上 `"stream": true`，`/v1/chat/completions` 和 `/v1/responses` 都一样。不加会返回一个 JSON。curl 要加 `-N`，否则输出会被缓冲。

```curl
curl -N https://api.atptoken.ai/v1/chat/completions \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID",
    "messages": [{"role": "user", "content": "hi"}],
    "stream": true,
    "stream_options": {"include_usage": true}
  }'
```

```Python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])
stream = client.chat.completions.create(
    model="MODEL_ID",
    messages=[{"role": "user", "content": "hi"}],
    stream=True,
    stream_options={"include_usage": True},
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
    if chunk.usage:
        print("\n", chunk.usage)
```

```Node.js
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });
const stream = await client.chat.completions.create({
  model: "MODEL_ID",
  messages: [{ role: "user", content: "hi" }],
  stream: true,
  stream_options: { include_usage: true },
});
for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
  if (chunk.usage) console.log("\n", chunk.usage);
}
```

Node.js 示例请保存为 `.mjs` 文件，例如 `stream.mjs`，再运行 `node stream.mjs`。

## 用量与流结束

每个 chunk 只带增量内容 `delta`。流以 `data: [DONE]` 结束，收到这一行才算完整。

要拿到 token 数，请像示例那样传 `"stream_options": {"include_usage": true}`。`data: [DONE]` 之前就会多一个 chunk，`choices` 是空数组，并带有 `usage`。不传的话，任何 chunk 都不会有 `usage`。

```text
data: {"choices":[{"delta":{"content":"Hel"}}],…}
data: {"choices":[{"delta":{"content":"lo"}}],…}
data: {"choices":[],"usage":{…},…}
data: [DONE]
```

## 流开始前的错误

返回第一个 chunk 之前，会依次检查：项目没有启用模型 → `403`；余额用完 → `402`；当前没有可用容量 → `429`。这些错误返回普通 JSON 和 HTTP 状态码，不返回流，所以读 chunk 前要先检查状态码。见[错误码](https://atptoken.ai/zh-cn/docs/errors.md)。

## /v1/responses 的流式格式不同

`/v1/responses` 用带名称的事件（`event: <type>` 加 `data: {...}`），每个事件带递增的 `sequence_number`，末尾没有 `data: [DONE]`。

```bash
curl -N https://api.atptoken.ai/v1/responses \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID",
    "input": "hi",
    "stream": true
  }'
```

```text
event: response.output_text.delta
data: {"type":"response.output_text.delta","delta":"Hel","sequence_number":4,…}

event: response.completed
data: {"type":"response.completed","response":{"status":"completed",…},…}
```

- 文本在 `response.output_text.delta` 事件里。
- 回答完整时，流以 `response.completed` 结束。
- 回答被 `max_output_tokens` 截断时，改以 `response.incomplete` 结束，`status` 是 `"incomplete"`。这时不会收到 `response.completed`，所以两种都要处理。
- 这两个结束事件都带完整的 `output[]` 和 `usage`，不需要传 `stream_options`。

## 计费与中途断开

按供应商返回的输入和输出 token 计费。客户端中途断开时，Gateway 仍会读完剩余的输出来统计用量，这部分也会计费。`/v1/chat/completions` 和 `/v1/responses` 都是如此。

## 下一步

- [/v1/chat/completions](https://atptoken.ai/zh-cn/docs/chat.md) — 对应的端点和请求字段
- [Anthropic SSE](https://atptoken.ai/zh-cn/docs/sse-anthropic.md) — /v1/messages 的事件序列
- [Gemini SSE](https://atptoken.ai/zh-cn/docs/sse-gemini.md) — :streamGenerateContent 的 chunk 格式
- [OpenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-openai.md) — 用官方 SDK 流式输出
