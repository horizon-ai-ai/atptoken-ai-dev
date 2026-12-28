# :streamGenerateContent 的事件串流

> Source: https://atptoken.ai/zh-tw/docs/sse-gemini/

`:streamGenerateContent` 一律以 Server-Sent Events（`Content-Type: text/event-stream`）回應，不管實際由哪一家供應商處理。

## 請求

把 `:generateContent` 換成 `:streamGenerateContent`。Gemini 沒有 `stream` 欄位，用這個路由就是串流。自己組請求的話，照 Google API 的慣例加上 `?alt=sse`。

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

沒有 `event:` 名稱。每則訊息都是一行 `data:`，內容是完整的 `GenerateContentResponse` JSON，後面接一個空行。

```text
data: {"candidates":[{"content":{"parts":[{"text":"Hello there"}],"role":"model"}}],"usageMetadata":{}}

data: {"candidates":[{"content":{"parts":[{"text":", friend!"}],"role":"model"}}],"usageMetadata":{}}

data: {"candidates":[{"content":{"parts":[{"text":""}],"role":"model"},"finishReason":"STOP"}],"usageMetadata":{"candidatesTokenCount":5,"promptTokenCount":31,"totalTokenCount":36}}
```

| 欄位 | 何時出現 | 要讀什麼 |
| --- | --- | --- |
| `candidates[0].content.parts[].text` | 每個 chunk | 下一段文字，接在後面即可 |
| `candidates[0].finishReason` | 最後一個 chunk 之前不會出現，或是 `null` | 模型講完時是 `STOP`。最後一個 chunk 的 `text` 可能是空字串 |
| `usageMetadata` | 最後一個 chunk；之前是空的 | 最終的 `promptTokenCount`、`candidatesTokenCount`、`totalTokenCount` |

連線關閉就是串流結束，**沒有** `data: [DONE]`。等這一行的客戶端會一直卡住。用量請讀最後一個 chunk 的 `usageMetadata`，不要讀第一個。

## 工具呼叫

可能呼叫工具的回合不要用串流。串流送來的 `functionCall` part 可能沒有 `thoughtSignature`，`args` 也可能不完整，送回結果的那個請求就會回 `400`。這種回合請改用 `:generateContent`，只回文字的回合再用串流。完整範例見[工具呼叫](https://atptoken.ai/zh-tw/docs/gemini.md#工具呼叫)。

思考型模型的推理文字，會以標了 `"thought": true` 的 part 送出。只要答案的話，略過這些 part 即可。

## 計費與中途斷線

依供應商回報的輸入與輸出 token 計費。你的客戶端中途斷線時，Gateway 仍會把供應商剩下的回答讀完以取得用量，並對這部分計費。

## 錯誤

在開始串流之前就能判斷的錯誤，會以一般 JSON 回應加 HTTP 狀態碼送回，不是事件串流。共用的錯誤清單在 [Gemini 端點頁](https://atptoken.ai/zh-tw/docs/gemini.md)，[錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md)說明每個狀態先查什麼。

如果還沒收到 `finishReason` 非 `null` 的 chunk，連線就關閉了，請把這次回答視為不完整。

## 下一步

- [/v1/models/{model}:generateContent](https://atptoken.ai/zh-tw/docs/gemini.md) — Gemini 端點的請求欄位、工具與錯誤
- [OpenAI SSE](https://atptoken.ai/zh-tw/docs/sse-openai.md) — /v1/chat/completions 的 chunk 格式
- [Anthropic SSE](https://atptoken.ai/zh-tw/docs/sse-anthropic.md) — /v1/messages 的事件順序
