# OpenAI SDK

> Source: https://atptoken.ai/zh-tw/docs/sdk-openai/

官方 OpenAI SDK 可以直接用。把 base URL 設成 Gateway，帶一把專案（project）API 金鑰，再從 [GET /v1/models](https://atptoken.ai/zh-tw/docs/models.md) 挑一個模型。這是 OpenAI 格式的清單端點，列的是 `/v1/chat/completions` 與 `/v1/responses` 的對話模型。

## 設定 client

| 設定 | 值 |
|---|---|
| Base URL | `https://api.atptoken.ai/v1` |
| 驗證 | `Authorization: Bearer atp-…`（SDK 預設） |
| 模型 | 從 GET /v1/models 挑一個 id |

不在這份清單上的模型，你的專案可能還是能用，只是要用別的端點：`claude-*` 用 [Anthropic SDK](https://atptoken.ai/zh-tw/docs/sdk-anthropic.md)，Gemini 用 [Google GenAI SDK](https://atptoken.ai/zh-tw/docs/sdk-google.md)。`GET /v1/project/models` 會全部列出。從這裡呼叫它們會回 `422`，訊息會寫出正確的端點。

把 `MODEL_ID` 換成清單上的模型 ID。金鑰從環境變數 `ATP_API_KEY` 讀取。

```Python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])
r = client.chat.completions.create(
    model="MODEL_ID",
    stream=False,
    messages=[{"role": "user", "content": "hi"}],
)
print(r.choices[0].message.content)
```

```Node.js
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });
const r = await client.chat.completions.create({
  model: "MODEL_ID",
  stream: false,
  messages: [{ role: "user", content: "hi" }],
});
console.log(r.choices[0].message.content);
```

Node.js 範例請存成 `.mjs` 檔，例如 `chat.mjs`，再執行 `node chat.mjs`。

base URL 結尾要保留 `/v1`。少了它會回 `403` 和一個 HTML 頁面，不是 JSON 錯誤。

## 串流，以及與 OpenAI 的差異

設 `stream=True` 就會以 SSE 串流，見 [OpenAI SSE](https://atptoken.ai/zh-tw/docs/sse-openai.md)。request 與 response body 都是 OpenAI 格式，解析回應的程式不用改。

跟直接呼叫 OpenAI 的差別在 base URL 和 `atp-` 金鑰，還有專案沒啟用的模型會回 `403`（不收費）。有些模型還會忽略 `stop`、JSON schema 這類欄位，而且不報錯，有哪些欄位見 [/v1/chat/completions](https://atptoken.ai/zh-tw/docs/chat.md)。

`stream` 不送或送 `False`，會收到一個 JSON；要串流就送 `stream=True`。

## 下一步

- [/v1/chat/completions](https://atptoken.ai/zh-tw/docs/chat.md) — 這個端點的參數與回應格式。
- [OpenAI SSE](https://atptoken.ai/zh-tw/docs/sse-openai.md) — 設 `stream=True` 時拿到的串流格式。
- [從 OpenAI 遷移](https://atptoken.ai/zh-tw/docs/cb-migrate-openai.md) — 把既有的 OpenAI 整合搬到 Gateway。
