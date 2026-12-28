# /v1/chat/completions 的 SSE 串流格式

> Source: https://atptoken.ai/zh-tw/docs/sse-openai/

在 /v1/chat/completions 設定 `stream: true`，回應會以 OpenAI 格式的 SSE 逐個 chunk 送回。

## 請求

加上 `"stream": true`，`/v1/chat/completions` 和 `/v1/responses` 都一樣。不加會收到一個 JSON。curl 要加 `-N`，輸出才不會被緩衝。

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

Node.js 範例請存成 `.mjs` 檔，例如 `stream.mjs`，再執行 `node stream.mjs`。

## 用量與串流結束

每個 chunk 的 `delta` 只帶這次新增的部分。串流以 `data: [DONE]` 結束，請等這一行。

要拿到 token 數，請像範例那樣送 `"stream_options": {"include_usage": true}`。`data: [DONE]` 之前就會多一個 chunk，`choices` 是空陣列，並帶有 `usage`。沒送的話，任何 chunk 都不會有 `usage`。

```text
data: {"choices":[{"delta":{"content":"Hel"}}],…}
data: {"choices":[{"delta":{"content":"lo"}}],…}
data: {"choices":[],"usage":{…},…}
data: [DONE]
```

## 串流開始前的錯誤

送出任何 chunk 之前，請求會先依序檢查：模型不在專案允許清單 → `403`；餘額用完 → `402`；此刻沒有可用容量 → `429`。這些會以一般 JSON 錯誤加上 HTTP 狀態碼回傳，不會有串流，所以讀 chunk 前先檢查狀態碼。詳見[錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md)。

## /v1/responses 的串流格式不同

`/v1/responses` 用具名事件（`event: <type>` 加 `data: {...}`），每個事件帶遞增的 `sequence_number`，結尾沒有 `data: [DONE]`。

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

- 文字在 `response.output_text.delta` 事件裡。
- 回答完整時，串流以 `response.completed` 結束。
- 回答被 `max_output_tokens` 截斷時，改以 `response.incomplete` 結束，`status` 是 `"incomplete"`。這時不會收到 `response.completed`，所以兩種都要處理。
- 這兩個結束事件都帶完整的 `output[]` 和 `usage`，不需要送 `stream_options`。

## 計費與中途斷線

依供應商回報的輸入與輸出 token 計費。你的客戶端中途斷線時，Gateway 仍會把剩下的回答讀完以取得用量，並對這部分計費。`/v1/chat/completions` 和 `/v1/responses` 都是這樣。

## 下一步

- [/v1/chat/completions](https://atptoken.ai/zh-tw/docs/chat.md) — 產生這個串流的端點與請求欄位
- [Anthropic SSE](https://atptoken.ai/zh-tw/docs/sse-anthropic.md) — /v1/messages 的事件序列
- [Gemini SSE](https://atptoken.ai/zh-tw/docs/sse-gemini.md) — :streamGenerateContent 的 chunk 格式
- [OpenAI SDK](https://atptoken.ai/zh-tw/docs/sdk-openai.md) — 用官方 SDK 串流
