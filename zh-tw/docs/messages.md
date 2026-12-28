# /v1/messages

> Source: https://atptoken.ai/zh-tw/docs/messages/

`POST /v1/messages`

`POST /v1/messages` 接受 Anthropic Messages 請求。官方 `anthropic` SDK（Python 或 Node）不用改：把 `base_url` 設成 `https://api.atptoken.ai`，`api_key` 直接填 ATP 金鑰。SDK 會用 `x-api-key` 送出，Gateway 接受這個 header。

> **這個端點容易寫錯的兩個地方**
>
> 1. `max_tokens` 在這裡是**必填**，`/v1/chat/completions` 不是。從 OpenAI SDK 搬過來最常漏這個。
> 2. 要帶 `anthropic-version` header，值照下面 curl 範例。用 SDK 會自動帶。

## 請求

用專案開放的模型 ID。`claude-*` 模型都從這裡呼叫，**不在** `GET /v1/models` 裡；完整清單請用 [GET /v1/project/models](https://atptoken.ai/zh-tw/docs/models.md)。

```curl
curl https://api.atptoken.ai/v1/messages \
  -H "x-api-key: $ATP_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<model from GET /v1/project/models>",
    "max_tokens": 256,
    "stream": false,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

```Python
import os
from anthropic import Anthropic

client = Anthropic(base_url="https://api.atptoken.ai", api_key=os.environ["ATP_API_KEY"])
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

const client = new Anthropic({ baseURL: "https://api.atptoken.ai", apiKey: process.env.ATP_API_KEY });
const msg = await client.messages.create({
  model: "<model from GET /v1/project/models>",
  max_tokens: 256,
  stream: false,
  messages: [{ role: "user", content: "hi" }],
});
console.log(msg.content[0].text);
```

Anthropic SDK 的 `models.list()` 呼叫的是 `/v1/models`。格式相容，所以不會報錯，只是裡面沒有 `claude-*` 模型。請改用 `GET /v1/project/models`。

## 參數

必填：`model`、`max_tokens`、`messages`。選填欄位要看模型：同一個欄位，有的模型收，有的會拒絕。

| 欄位 | 型別 | 說明 |
|---|---|---|
| model | string · 必填 | 專案開放的模型 ID（見 GET /v1/project/models）。 |
| max_tokens | integer · 必填 | 最大輸出 token 數。開 extended thinking 時，思考預算也算在內，設太低會拿到內容為空的 `200`（見[錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md)）。 |
| messages | array · 必填 | 對話訊息，每則是 { role, content }。`content` 可以是字串，或內容區塊陣列（`text`、`image` 等）。 |
| system | string or array | 系統提示詞，字串或文字區塊陣列都可以。放在最上層，不放在 `messages` 裡。 |
| stream | boolean | `true` 回 SSE；`false` 或不送，回一個 JSON。 |
| temperature / top_p / top_k | number | 取樣。`temperature` 範圍 0–1。有些模型只收預設值，送其他值會回 `400`，沒有需要就不要送。 |
| stop_sequences | array of strings | 停止序列。 |
| tools / tool_choice | array / object | 工具定義用 `input_schema`，不是 OpenAI 的 `function.parameters`。 |
| thinking | object | 延伸思考（extended thinking）。 |
| output_config | object | 例如 `{"effort": "high"}`。 |
| cache_control | object | 放在最上層時，會自動套用到最後一個可快取的區塊。 |
| metadata | object | 你自己的標記。 |
| container | object | 執行環境（程式碼執行 / Skills）。 |
| diagnostics | object | 快取診斷。 |
| inference_geo | string | 指定推論地區。 |
| service_tier | string | `auto` 或 `standard_only`。 |

## 工具呼叫

呼叫一次工具要送兩個請求。第一個請求在 `tools` 帶上工具定義，模型會回 `stop_reason: "tool_use"`。你執行工具後，第二個請求把模型的整則回覆連同執行結果一起送回，模型才會寫出答案。

Python 與 Node.js 範例會跑完整個流程，curl 範例只示範第二個請求。

```curl
curl https://api.atptoken.ai/v1/messages \
  -H "x-api-key: $ATP_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-haiku-4-5",
    "max_tokens": 1024,
    "stream": false,
    "tools": [{
      "name": "get_weather",
      "description": "Get the current weather for a city",
      "input_schema": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"]
      }
    }],
    "messages": [
      {"role": "user", "content": "What is the weather in Paris?"},
      {"role": "assistant", "content": [
        {"type": "tool_use", "id": "toolu_abc", "name": "get_weather", "input": {"city": "Paris"}}
      ]},
      {"role": "user", "content": [
        {"type": "tool_result", "tool_use_id": "toolu_abc", "content": "22°C and sunny"}
      ]}
    ]
  }'
```

```Python
import os
from anthropic import Anthropic

client = Anthropic(base_url="https://api.atptoken.ai", api_key=os.environ["ATP_API_KEY"])

tools = [{
    "name": "get_weather",
    "description": "Get the current weather for a city",
    "input_schema": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
    },
}]

def get_weather(city):
    return f"{city}: 22°C and sunny"

messages = [{"role": "user", "content": "What's the weather in Paris?"}]

while True:
    msg = client.messages.create(
        model="claude-haiku-4-5",
        max_tokens=1024,
        stream=False,
        tools=tools,
        messages=messages,
    )
    if msg.stop_reason != "tool_use":
        break
    # Send the whole reply back, then one tool_result per tool_use block.
    messages.append({"role": "assistant", "content": msg.content})
    messages.append({"role": "user", "content": [
        {"type": "tool_result", "tool_use_id": b.id, "content": get_weather(**b.input)}
        for b in msg.content if b.type == "tool_use"
    ]})

print("".join(b.text for b in msg.content if b.type == "text"))
```

```Node.js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({ baseURL: "https://api.atptoken.ai", apiKey: process.env.ATP_API_KEY });

const tools = [{
  name: "get_weather",
  description: "Get the current weather for a city",
  input_schema: {
    type: "object",
    properties: { city: { type: "string" } },
    required: ["city"],
  },
}];

const getWeather = ({ city }) => `${city}: 22°C and sunny`;

const messages = [{ role: "user", content: "What's the weather in Paris?" }];

let msg;
while (true) {
  msg = await client.messages.create({
    model: "claude-haiku-4-5",
    max_tokens: 1024,
    stream: false,
    tools,
    messages,
  });
  if (msg.stop_reason !== "tool_use") break;
  // Send the whole reply back, then one tool_result per tool_use block.
  messages.push({ role: "assistant", content: msg.content });
  messages.push({
    role: "user",
    content: msg.content
      .filter((b) => b.type === "tool_use")
      .map((b) => ({ type: "tool_result", tool_use_id: b.id, content: getWeather(b.input) })),
  });
}

console.log(msg.content.filter((b) => b.type === "text").map((b) => b.text).join(""));
```

- 結果放在 **`user`** 訊息裡，用 `tool_result` 區塊送回，不是 `role: "tool"`。每一筆都用 `tool_use_id` 對應到那次呼叫。
- 一則回覆可能有好幾個 `tool_use` 區塊。每一個都要回一筆 `tool_result`，放在同一則 `user` 訊息裡。
- `tool_use.input` 是物件，不是字串。
- 流程中的每個請求都要再帶一次 `tools`。

這裡不能用 OpenAI 的 `role: "tool"`。有的模型會回 `400`，有的回 `200` 卻當作沒收到。

## 提示快取

很長、又會重複送出的提示可以放進快取，重複的部分會從快取讀取，不必每次當成新的輸入處理。

### 自己指定快取點

把 `cache_control: {"type": "ephemeral"}` 放在穩定前綴的**最後一個區塊**上；或把 `cache_control` 放在 body 最上層，就會自動套用到最後一個可快取的區塊。要 1 小時 TTL 就用 `{"type": "ephemeral", "ttl": "1h"}`。

快取比對的是前綴，順序是 `tools` → `system` → `messages`；前綴裡任何一個 byte 變了，後面全部失效。穩定的內容放前面，每次都變的（時間戳、每個請求各自的 id）放在最後一個 `cache_control` 之後。

`cache_control` 不能放在 `tool_result.content` 裡的區塊上，要放就放在 `tool_result` 本身，否則請求會被拒絕。

### 沒設 cache_control 時

如果整個請求都沒有 `cache_control`，而且提示很長（Gateway 估計約 1,024 個 token 以上），Gateway 會替你加上快取點。所以你沒要求快取，也可能看到快取寫入。想自己決定要快取哪些內容，就在任何一個區塊設 `cache_control`，Gateway 便不會再加。

每個模型另外有自己的最低長度。提示短於這個長度時，不論有沒有設 `cache_control` 都不會快取。

### 確認有沒有用到快取

| `usage` 的欄位 | 計算什麼 |
|---|---|
| `cache_read_input_tokens` | 從快取讀取的輸入。大於 0 就是命中。 |
| `cache_creation_input_tokens` | 這次請求寫入快取的輸入。 |
| `input_tokens` | 其餘的輸入，沒有讀取也沒有寫入快取。 |

三個欄位相加，才是輸入的完整長度。快取讀取與寫入各有單價，列在[模型目錄](https://atptoken.ai/zh-tw/models/)裡該模型的頁面。

## 計算 token

`POST /v1/messages/count_tokens` 讓你在送出前先估算提示有多長。帶 `messages`，有用到 `system`、`tools` 就一起帶，不要帶 `model`。不計費，也不串流。

```curl
curl https://api.atptoken.ai/v1/messages/count_tokens \
  -H "x-api-key: $ATP_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "system": "Be brief.",
    "messages": [{"role": "user", "content": "hi"}]
  }'
# → {"input_tokens": 6}
```

回傳的是估計值。實際數量請看 `/v1/messages` 回應的 `usage`：`input_tokens` 加上兩個快取欄位。SDK 的 `count_tokens()` 一定會帶 `model`，所以請直接用 HTTP 呼叫這個端點。

## 下一步

- [Anthropic SSE](https://atptoken.ai/zh-tw/docs/sse-anthropic.md) — 帶 `stream: true` 時收到的事件序列
- [Anthropic SDK](https://atptoken.ai/zh-tw/docs/sdk-anthropic.md) — 用官方 SDK 呼叫這個端點
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — 每種狀態碼該先檢查什麼
