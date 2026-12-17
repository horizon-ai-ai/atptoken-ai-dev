# :streamGenerateContent 的事件串流

> Source: https://atptoken.ai/zh-tw/docs/sse-gemini/

`:streamGenerateContent` 一律以 Server-Sent Events（`Content-Type: text/event-stream`）回應，不論這次請求實際由哪家上游服務。

## 請求

把 `:generateContent` 換成 `:streamGenerateContent`。Gemini 沒有 `stream` 欄位，路由本身就是開關。若是手寫請求，照 Google 自己的 API 習慣加上 `?alt=sse`。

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

```
data: {"candidates":[{"content":{"parts":[{"text":"Hello there"}],"role":"model"},"finishReason":null,"index":0}]}

data: {"candidates":[{"content":{"parts":[{"text":", friend!"}],"role":"model"},"finishReason":null,"index":0}]}

data: {"candidates":[{"content":{"parts":[{"text":""}],"role":"model"},"finishReason":"STOP","index":0}],"usageMetadata":{"candidatesTokenCount":5,"promptTokenCount":31,"totalTokenCount":36}}
```

| 欄位 | 何時出現 | 要讀什麼 |
| --- | --- | --- |
| `candidates[0].content.parts[].text` | 每個 chunk | 下一段文字，接在後面即可 |
| `candidates[0].finishReason` | 最後一個 chunk 之前是 `null` | 模型講完時是 `STOP`。最後一個 chunk 的 `text` 可能是空字串 |
| `usageMetadata` | 只在最後一個 chunk | 最終的 `promptTokenCount`、`candidatesTokenCount`、`totalTokenCount` |

連線關閉就是串流結束，**沒有** `data: [DONE]`。等這一行的用戶端會一直卡住。用量請讀最後一個 chunk 的 `usageMetadata`，不要讀第一個。

## 工具呼叫

函式呼叫以 `functionCall` part 送出，`args` 已經是完整的 JSON 物件，不會拆成片段，不需要自己串接。執行工具後，用 `functionResponse` part 把結果送回，以**名稱**對應。見[工具呼叫](https://atptoken.ai/zh-tw/docs/gemini/)。

思考型模型的 part 可能帶 `thoughtSignature`，推理文字會以標了 `"thought": true` 的 part 送出。下一輪請把簽章原樣送回，否則模型無法接續推理。

## 計費與中途斷線

依上游回報的輸入與輸出 token 計費。你的用戶端中途斷線時，閘道仍會把上游剩下的回答讀完以取得用量，並對這部分計費。

## 錯誤

在開始串流之前就能判斷的錯誤，會以一般 JSON 回應加 HTTP 狀態碼送回，不是事件串流。共用的錯誤清單在 [Gemini 端點頁](https://atptoken.ai/zh-tw/docs/gemini/)，[錯誤碼](https://atptoken.ai/zh-tw/docs/errors/)說明每個狀態先查什麼。

連線在出現 `finishReason` 非 `null` 的 chunk 之前就關閉，請把這次回答視為不完整。

## 下一步

- [/v1/models/{model}:generateContent](https://atptoken.ai/zh-tw/docs/gemini/) — Gemini 端點的請求欄位、工具與錯誤
- [OpenAI SSE](https://atptoken.ai/zh-tw/docs/sse-openai/) — /v1/chat/completions 的 chunk 格式
- [Anthropic SSE](https://atptoken.ai/zh-tw/docs/sse-anthropic/) — /v1/messages 的事件順序
