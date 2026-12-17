# :streamGenerateContent 的事件串流

> Source: https://atptoken.ai/zh-cn/docs/sse-gemini/

`:streamGenerateContent` 一律以 Server-Sent Events（`Content-Type: text/event-stream`）回应，不论这次请求实际由哪家上游服务。

## 请求

把 `:generateContent` 换成 `:streamGenerateContent`。Gemini 没有 `stream` 栏位，路由本身就是开关。若是手写请求，照 Google 自己的 API 习惯加上 `?alt=sse`。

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

## 串流格式

没有 `event:` 名称。每则消息都是一行 `data:`，内容是完整的 `GenerateContentResponse` JSON，后面接一个空行。

```
data: {"candidates":[{"content":{"parts":[{"text":"Hello there"}],"role":"model"},"finishReason":null,"index":0}]}

data: {"candidates":[{"content":{"parts":[{"text":", friend!"}],"role":"model"},"finishReason":null,"index":0}]}

data: {"candidates":[{"content":{"parts":[{"text":""}],"role":"model"},"finishReason":"STOP","index":0}],"usageMetadata":{"candidatesTokenCount":5,"promptTokenCount":31,"totalTokenCount":36}}
```

| 栏位 | 何时出现 | 要读什么 |
| --- | --- | --- |
| `candidates[0].content.parts[].text` | 每个 chunk | 下一段文字，接在后面即可 |
| `candidates[0].finishReason` | 最后一个 chunk 之前是 `null` | 模型讲完时是 `STOP`。最后一个 chunk 的 `text` 可能是空字串 |
| `usageMetadata` | 只在最后一个 chunk | 最终的 `promptTokenCount`、`candidatesTokenCount`、`totalTokenCount` |

连线关闭就是串流结束，**没有** `data: [DONE]`。等这一行的用户端会一直卡住。用量请读最后一个 chunk 的 `usageMetadata`，不要读第一个。

## 工具呼叫

函式呼叫以 `functionCall` part 送出，`args` 已经是完整的 JSON 物件，不会拆成片段，不需要自己串接。执行工具后，用 `functionResponse` part 把结果送回，以**名称**对应。见[工具呼叫](https://atptoken.ai/zh-cn/docs/gemini/)。

思考型模型的 part 可能带 `thoughtSignature`，推理文字会以标了 `"thought": true` 的 part 送出。下一轮请把签章原样送回，否则模型无法接续推理。

## 计费与中途断线

依上游回报的输入与输出 token 计费。你的用户端中途断线时，闸道仍会把上游剩下的回答读完以取得用量，并对这部分计费。

## 错误

在开始串流之前就能判断的错误，会以一般 JSON 回应加 HTTP 状态码送回，不是事件串流。共用的错误清单在 [Gemini 端点页](https://atptoken.ai/zh-cn/docs/gemini/)，[错误码](https://atptoken.ai/zh-cn/docs/errors/)说明每个状态先查什么。

连线在出现 `finishReason` 非 `null` 的 chunk 之前就关闭，请把这次回答视为不完整。

## 下一步

- [/v1/models/{model}:generateContent](https://atptoken.ai/zh-cn/docs/gemini/) — Gemini 端点的请求栏位、工具与错误
- [OpenAI SSE](https://atptoken.ai/zh-cn/docs/sse-openai/) — /v1/chat/completions 的 chunk 格式
- [Anthropic SSE](https://atptoken.ai/zh-cn/docs/sse-anthropic/) — /v1/messages 的事件顺序
