# Anthropic SDK

> Source: https://atptoken.ai/zh-tw/docs/sdk-anthropic/

官方 Anthropic SDK 可以直接用。把 base URL 設成 Gateway（不用加 `/v1`，SDK 會自己補上 `/v1/messages`），帶一把專案（project）API 金鑰，再呼叫專案允許、支援 `/v1/messages` 的模型。

## 設定客戶端

| 設定 | 值 |
|---|---|
| Base URL | `https://api.atptoken.ai` |
| 驗證 | `x-api-key: atp-…`（SDK 預設；`Authorization: Bearer` 也可以） |
| 模型 | 專案允許、支援 `/v1/messages` 的模型（從 GET /v1/project/models 找） |

不要去 `GET /v1/models` 找 Claude 模型：那是 OpenAI 的清單端點，上面沒有 `claude-*`。SDK 的 `models.list()` 呼叫的也是 `/v1/models`，所以不會報錯，只是清單上看不到這些模型。Gateway 沒有另外提供 Anthropic 格式的清單端點；完整清單請用 `GET /v1/project/models`。

文字模型不支援 `/v1/messages` 時會回 `422`，訊息會寫出正確的端點。

## 送出第一個請求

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

## 串流與 system prompt

用這個端點時要注意：

- `max_tokens` 是必填（OpenAI 那邊不是）。
- 要帶 `anthropic-version` header；SDK 會自動幫你送，自己發請求的寫法見 [/v1/messages](https://atptoken.ai/zh-tw/docs/messages.md)。
- `stream` 不送或送 `false`，會收到一個 JSON；要串流就送 `true`，見 [Anthropic SSE](https://atptoken.ai/zh-tw/docs/sse-anthropic.md)。

最上層 `system` 欄位可以是字串，也可以是文字區塊陣列。

要用工具，直接複製[工具呼叫](https://atptoken.ai/zh-tw/docs/messages.md#工具呼叫)裡兩個請求的完整範例。

## 下一步

- [/v1/messages](https://atptoken.ai/zh-tw/docs/messages.md) — 完整端點規格
- [Anthropic SSE](https://atptoken.ai/zh-tw/docs/sse-anthropic.md) — 串流時要讀的事件序列
- [在 ATP 上跑 Claude Code](https://atptoken.ai/zh-tw/docs/cb-claude-code.md) — 把 Claude Code 指向 Gateway
