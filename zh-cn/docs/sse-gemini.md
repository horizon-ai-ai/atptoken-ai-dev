# :streamGenerateContent 的事件流

> Source: https://atptoken.ai/zh-cn/docs/sse-gemini/

`:streamGenerateContent` 始终以 SSE（Server-Sent Events，`Content-Type: text/event-stream`）返回，不管这次请求由哪家上游供应商处理。

## 请求

把 `:generateContent` 换成 `:streamGenerateContent`。Gemini 没有 `stream` 字段，是否流式输出由路由决定。自己拼请求时，按 Google API 的惯例加上 `?alt=sse`。

```curl
curl -N "https://api.atptoken.ai/v1beta/models/gemini-3-5-flash-lite:streamGenerateContent?alt=sse" \
  -H "x-goog-api-key: atp-..." \
  -H "Content-Type: application/json" \
  -d '{ "contents": [{ "role": "user", "parts": [{ "text": "Say hi in 3 words" }] }] }'
```

```Python
from google import genai

client = genai.Client(
    api_key="atp-...",
    http_options={"base_url": "https://api.atptoken.ai", "api_version": "v1beta"},
)

usage = None
for chunk in client.models.generate_content_stream(
    model="gemini-3-5-flash-lite",
    contents="Say hi in 3 words",
):
    print(chunk.text or "", end="", flush=True)
    usage = chunk.usage_metadata or usage
print("\n", usage)
```

```Node.js
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({
  apiKey: "atp-...",
  httpOptions: { baseUrl: "https://api.atptoken.ai", apiVersion: "v1beta" },
});

const stream = await ai.models.generateContentStream({
  model: "gemini-3-5-flash-lite",
  contents: "Say hi in 3 words",
});
let usage;
for await (const chunk of stream) {
  process.stdout.write(chunk.text ?? "");
  usage = chunk.usageMetadata ?? usage;
}
console.log("\n", usage);
```

## 流式格式

没有 `event:` 名称。每条消息都是一行 `data:`，内容是完整的 `GenerateContentResponse` JSON，后面接一个空行。

```text
data: {"candidates":[{"content":{"parts":[{"text":"Hello there"}],"role":"model"}}],"usageMetadata":{}}

data: {"candidates":[{"content":{"parts":[{"text":", friend!"}],"role":"model"}}],"usageMetadata":{}}

data: {"candidates":[{"content":{"parts":[{"text":""}],"role":"model"},"finishReason":"STOP"}],"usageMetadata":{"candidatesTokenCount":5,"promptTokenCount":31,"totalTokenCount":36}}
```

| 字段 | 何时出现 | 要读什么 |
| --- | --- | --- |
| `candidates[0].content.parts[].text` | 每个 chunk | 下一段文本，拼接到前文后面 |
| `candidates[0].finishReason` | 最后一个 chunk 之前不出现，或为 `null` | 模型正常结束时是 `STOP`。最后一个 chunk 的 `text` 可能是空字符串 |
| `usageMetadata` | 最后一个 chunk；之前是空的 | 最终的 `promptTokenCount`、`candidatesTokenCount`、`totalTokenCount` |

连接关闭就是流结束，**没有** `data: [DONE]`。如果客户端等这一行，就会一直卡住。用量以最后一个 chunk 的 `usageMetadata` 为准，不要读第一个。

## 工具调用

可能调用工具的请求不要用流式输出。流式返回的 `functionCall` part 可能不带 `thoughtSignature`，`args` 也可能不完整，回传结果的那个请求就会返回 `400`。这类请求请改用 `:generateContent`，只返回文本的请求再用流式输出。完整示例见[工具调用](https://atptoken.ai/zh-cn/docs/gemini.md#工具调用)。

思考模型的推理内容放在标了 `"thought": true` 的 part 里。只要答案的话，忽略这些 part 即可。

## 计费与中途断开

按供应商返回的输入和输出 token 计费。客户端中途断开时，Gateway 仍会读完供应商剩余的输出，用来统计用量，这部分也会计费。

## 错误

流式输出开始之前的错误，会返回普通 JSON 响应和 HTTP 状态码，不返回事件流。错误列表见 [Gemini 端点页](https://atptoken.ai/zh-cn/docs/gemini.md)，每个状态码先检查什么见[错误码](https://atptoken.ai/zh-cn/docs/errors.md)。

如果还没收到 `finishReason` 非 `null` 的 chunk，连接就关闭了，说明这次回答不完整。

## 下一步

- [/v1/models/{model}:generateContent](https://atptoken.ai/zh-cn/docs/gemini.md) — Gemini 端点的请求字段、工具与错误
- [OpenAI SSE](https://atptoken.ai/zh-cn/docs/sse-openai.md) — /v1/chat/completions 的 chunk 格式
- [Anthropic SSE](https://atptoken.ai/zh-cn/docs/sse-anthropic.md) — /v1/messages 的事件顺序
