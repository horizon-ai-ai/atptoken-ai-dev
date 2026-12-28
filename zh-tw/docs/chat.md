# /v1/chat/completions

> Source: https://atptoken.ai/zh-tw/docs/chat/

`POST /v1/chat/completions`

用官方 `openai` SDK（Python 或 Node）呼叫這個端點，只要換 base URL。Request body 沿用 OpenAI 的 chat completions schema。`model` 必須是這個端點支援的模型，請從 [GET /v1/models](https://atptoken.ai/zh-tw/docs/models.md) 挑。

> **回應格式由 stream 決定**
>
> 送 `stream: true` 會收到以 `data: [DONE]` 結尾的 SSE；送 `stream: false` 或沒寫 `stream`，會收到一個 JSON。下面的範例都送 `false`。

## 請求

把 `MODEL_ID` 換成 [GET /v1/models](https://atptoken.ai/zh-tw/docs/models.md) 回傳的模型 ID。

```curl
curl https://api.atptoken.ai/v1/chat/completions \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID",
    "stream": false,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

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

## 參數

必填只有 `model` 和 `messages`。下表是 OpenAI chat completions schema 常用的選填欄位。支援哪些欄位由模型決定：同一個欄位，有的模型接受，有的會拒絕。

| 欄位 | 型別 | 說明 |
|---|---|---|
| model | string · 必填 | 來自 GET /v1/models 的模型 ID。 |
| messages | array · 必填 | 對話訊息，每則為 { role, content }。`role` 可用 `system, developer, user, assistant, tool`。`content` 可以是字串，或 part 陣列（`text`、`image_url`、`input_audio`）。 |
| max_completion_tokens | integer | 最大輸出 token 數。`max_tokens` 是舊名，仍可用。推理模型的思考也算在這個額度裡，設太低會拿到內容為空的 `200`（見[錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md)）。 |
| stream | boolean | `true` 回 SSE；`false` 或沒寫，都回一個 JSON。 |
| stream_options | object | 送 `{"include_usage": true}`，串流結尾就會帶 usage，詳見 [OpenAI SSE](https://atptoken.ai/zh-tw/docs/sse-openai.md)。 |
| temperature / top_p | number | 取樣。`temperature` 範圍 0–2。有些模型的範圍更小，超出會回 `400`。 |
| stop | string or array | 停止序列。 |
| n | integer | 產生幾個候選。 |
| seed | integer | 盡量重現同樣結果。 |
| tools / tool_choice | array / object | 工具定義（`tools[].function.parameters`，JSON Schema）與模型怎麼使用它們。 |
| parallel_tool_calls | boolean | 允許一次呼叫多個工具。 |
| response_format | object | JSON mode 或 JSON schema。有些模型在這裡會忽略 schema，見下方「讓 JSON 輸出符合 schema」。 |
| reasoning_effort | string | 思考強度。 |
| logprobs / top_logprobs | boolean / integer | 輸出 token 機率。 |
| frequency_penalty / presence_penalty | number | 重複懲罰，-2.0 到 2.0。 |
| logit_bias | object | 調整個別 token 出現的機率。 |
| metadata / user | object / string | 你自己的標記。 |
| audio / modalities | object / array | 語音輸出。 |
| prompt_cache_key | string | 用來替快取分組的 key。每個模型都接受，但多數不生效，也沒有回應欄位能告訴你有沒有生效。 |

> **有些模型會忽略欄位，而且不報錯**
>
> 這些欄位可能回 `200` 卻沒有作用：
>
> - `stop`
> - `n`
> - `logprobs`
> - `reasoning_effort`
> - 帶 JSON schema 的 `response_format`
>
> 要依賴其中任何一個，先在你用的模型上確認結果。GPT 模型的思考強度和 JSON schema，請改用 `/v1/responses` 設定。

## 圖片與檔案

能不能讀圖片和檔案，由各模型決定。讀不了的模型可能回 `400`，也可能回 `200` 卻根本沒看到內容。先用一份模型不可能事先知道內容的檔案試一次。

圖片放在 `image_url` part。`url` 可以是 base64 data URI（如下），也可以是公開的 `https://` URL：

```Python
import base64
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])
with open("photo.png", "rb") as f:
    image = base64.b64encode(f.read()).decode()

r = client.chat.completions.create(
    model="gpt-5.4",
    stream=False,
    messages=[{"role": "user", "content": [
        {"type": "text", "text": "What is in this image?"},
        {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{image}"}},
    ]}],
)
print(r.choices[0].message.content)
```

```Node.js
import { readFile } from "node:fs/promises";
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });
const image = await readFile("photo.png", "base64");

const r = await client.chat.completions.create({
  model: "gpt-5.4",
  stream: false,
  messages: [{ role: "user", content: [
    { type: "text", text: "What is in this image?" },
    { type: "image_url", image_url: { url: `data:image/png;base64,${image}` } },
  ] }],
});
console.log(r.choices[0].message.content);
```

要傳 PDF，用 `file` part 加上 base64 的 `file_data`，完整範例見[檔案](https://atptoken.ai/zh-tw/docs/files.md)。

## 工具呼叫

Gateway 不會替你執行工具。一輪工具呼叫分三步：

1. 你送 `messages` 和 `tools`，模型回 `tool_calls`。
2. 你在自己的程式裡執行工具。
3. 用 `role: "tool"` 的訊息把結果送回去，以 `tool_call_id` 對應。

下面的範例定義一個工具，重複這三步，直到模型不再呼叫工具、直接回答：

```Python
import json
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])

def get_weather(city):
    return {"city": city, "temp_c": 28, "sky": "clear"}

tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get the current weather for a city.",
        "parameters": {
            "type": "object",
            "properties": {"city": {"type": "string"}},
            "required": ["city"],
        },
    },
}]
messages = [{"role": "user", "content": "What is the weather in Taipei?"}]

while True:
    r = client.chat.completions.create(
        model="gpt-5.4", stream=False, messages=messages, tools=tools
    )
    message = r.choices[0].message
    messages.append(message)
    if not message.tool_calls:
        break
    for call in message.tool_calls:
        args = json.loads(call.function.arguments)
        messages.append({
            "role": "tool",
            "tool_call_id": call.id,
            "content": json.dumps(get_weather(**args)),
        })
print(message.content)
```

```Node.js
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });

const getWeather = ({ city }) => ({ city, temp_c: 28, sky: "clear" });

const tools = [{
  type: "function",
  function: {
    name: "get_weather",
    description: "Get the current weather for a city.",
    parameters: {
      type: "object",
      properties: { city: { type: "string" } },
      required: ["city"],
    },
  },
}];
const messages = [{ role: "user", content: "What is the weather in Taipei?" }];

let message;
while (true) {
  const r = await client.chat.completions.create({
    model: "gpt-5.4", stream: false, messages, tools,
  });
  message = r.choices[0].message;
  messages.push(message);
  if (!message.tool_calls?.length) break;
  for (const call of message.tool_calls) {
    const args = JSON.parse(call.function.arguments);
    messages.push({
      role: "tool",
      tool_call_id: call.id,
      content: JSON.stringify(getWeather(args)),
    });
  }
}
console.log(message.content);
```

到第 3 步時，`messages` 長這樣：

```json
"messages": [
  {"role": "user", "content": "What is the weather in Taipei?"},
  {"role": "assistant", "tool_calls": [
    {"id": "call_1", "type": "function",
     "function": {"name": "get_weather", "arguments": "{\"city\":\"Taipei\"}"}}
  ]},
  {"role": "tool", "tool_call_id": "call_1",
   "content": "{\"city\":\"Taipei\",\"temp_c\":28,\"sky\":\"clear\"}"}
]
```

`arguments` 是 JSON **字串**，不是物件，使用前要先解析。

## 回應

```json
{
  "id": "01J...",
  "object": "chat.completion",
  "model": "<model>",
  "choices": [
    {
      "index": 0,
      "message": { "role": "assistant", "content": "..." },
      "finish_reason": "stop"
    }
  ],
  "usage": { "prompt_tokens": 30, "completion_tokens": 12, "total_tokens": 42 }
}
```

- 回答完整時，`finish_reason` 是 `stop`。被輸出上限截斷時，依模型不同會是 `length` 或 `max_output_tokens`，兩個都要判斷。
- `prompt_tokens` 會比你自己的文字多幾個 token。
- 有些模型會把推理內容放在 `message.reasoning_content`。

## /v1/responses

`POST /v1/responses` 是 OpenAI Responses API，用同一個 SDK 呼叫，不是另一種模型。body 和 chat completions 不同：

- 用 `input` 取代 `messages`。
- 系統提示放 `instructions`。
- 輸出上限是 `max_output_tokens`。
- function tool 是扁平結構：`{type:"function", name, parameters}`。
- `previous_response_id` 會接續先前那次回應的對話，只要送新的 `input`。
- 沒寫 `store` 等於 `true`。用 `store: false` 產生的回應不能接續，拿它的 id 來用會回 `400 Previous response with id … not found`。

之後的請求不保證找得到先前那次回應。想要結果穩定，每一輪都送完整的 `input`。

`stream` 的用法也一樣：不送或送 `false` 會收到一個 JSON，要串流就送 `true`。

## 讓 JSON 輸出符合 schema

把 schema 放在 `text.format`，送到 `/v1/responses`：

```curl
curl https://api.atptoken.ai/v1/responses \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-5.4",
    "stream": false,
    "input": "Extract the order: 3 boxes of green tea for Mei.",
    "text": {
      "format": {
        "type": "json_schema",
        "name": "order",
        "strict": true,
        "schema": {
          "type": "object",
          "properties": {
            "customer": {"type": "string"},
            "item": {"type": "string"},
            "quantity": {"type": "integer"}
          },
          "required": ["customer", "item", "quantity"],
          "additionalProperties": false
        }
      }
    }
  }'
```

```Python
import json
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])
schema = {
    "type": "object",
    "properties": {
        "customer": {"type": "string"},
        "item": {"type": "string"},
        "quantity": {"type": "integer"},
    },
    "required": ["customer", "item", "quantity"],
    "additionalProperties": False,
}
r = client.responses.create(
    model="gpt-5.4",
    stream=False,
    input="Extract the order: 3 boxes of green tea for Mei.",
    text={"format": {
        "type": "json_schema", "name": "order", "strict": True, "schema": schema
    }},
)
order = json.loads(r.output_text)
print(order["customer"], order["item"], order["quantity"])
```

```Node.js
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });
const schema = {
  type: "object",
  properties: {
    customer: { type: "string" },
    item: { type: "string" },
    quantity: { type: "integer" },
  },
  required: ["customer", "item", "quantity"],
  additionalProperties: false,
};
const r = await client.responses.create({
  model: "gpt-5.4",
  stream: false,
  input: "Extract the order: 3 boxes of green tea for Mei.",
  text: { format: { type: "json_schema", name: "order", strict: true, schema } },
});
const order = JSON.parse(r.output_text);
console.log(order.customer, order.item, order.quantity);
```

答案是一個 JSON 字串。SDK 會放在 `output_text`；原始回應裡，它是 `output[]` 內那則訊息的 `text`。

答案被 `max_output_tokens` 截斷時，JSON 會不完整，所以解析前先確認 `status` 是 `completed`。

在 `/v1/chat/completions`，同一份 schema 要放在 `response_format`，但有些模型（包括 `gpt-5.4`）會回 `200`，欄位名稱卻是模型自己取的。請在程式裡驗證結果。

## 最先會遇到的錯誤

開始輸出前，請求依序檢查：模型不在專案允許清單 → `403`；餘額用完 → `402`；此刻沒有可用容量 → `429`。

- 403 — 模型不在專案的允許清單內。不是金鑰或餘額的問題。
- 402 — `insufficient_quota`：餘額用完。不要重試，先儲值。
- 422 — 這個端點不支援這個模型。訊息會指名正確的端點。
- 429 — 限流，或這個模型此刻沒有可用容量。依 `Retry-After` 等待。
- 503 — `no providers configured for this model`：這個端點跑不了這個模型，例如媒體或嵌入模型。不要重試，改用支援它的端點。

拿到 `200` 不代表模型看到了你送的全部內容：少一則訊息的請求依然合法、依然 `200`。要確認內容真的送到，在訊息裡放一個模型猜不到的值，再請它回答出來。

## 下一步

- [OpenAI SSE](https://atptoken.ai/zh-tw/docs/sse-openai.md) — 用 `stream: true` 串流這個端點的回應。
- [OpenAI SDK](https://atptoken.ai/zh-tw/docs/sdk-openai.md) — 從官方 OpenAI SDK 呼叫這個端點。
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — 每個狀態碼代表什麼，包括內容為空的 `200`。
