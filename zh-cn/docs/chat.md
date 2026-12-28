# /v1/chat/completions

> Source: https://atptoken.ai/zh-cn/docs/chat/

`POST /v1/chat/completions`

用官方 `openai` SDK（Python 或 Node）调用这个端点，只要换 base URL。请求体沿用 OpenAI 的 chat completions schema。`model` 必须是这个端点支持的模型，请从 [GET /v1/models](https://atptoken.ai/zh-cn/docs/models.md) 里选。

> **响应格式由 stream 决定**
>
> 传 `stream: true` 会收到以 `data: [DONE]` 结尾的 SSE；传 `stream: false` 或不传 `stream`，返回一个 JSON。下面的示例都传 `false`。

## 请求

把 `MODEL_ID` 换成 [GET /v1/models](https://atptoken.ai/zh-cn/docs/models.md) 返回的模型 ID。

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

Node.js 示例请保存为 `.mjs` 文件，例如 `chat.mjs`，再运行 `node chat.mjs`。

## 参数

必填只有 `model` 和 `messages`。下表是 OpenAI chat completions schema 常用的选填字段。支持哪些字段取决于模型：同一个字段，有的模型接受，有的会拒绝。

| 字段 | 类型 | 说明 |
|---|---|---|
| model | string · 必填 | 来自 GET /v1/models 的模型 ID。 |
| messages | array · 必填 | 对话消息，每条为 { role, content }。`role` 可用 `system, developer, user, assistant, tool`。`content` 可以是字符串，或 part 数组（`text`、`image_url`、`input_audio`）。 |
| max_completion_tokens | integer | 最大输出 token 数。`max_tokens` 是旧名，仍可用。推理模型的思考也算在这个额度里，设得太低会返回内容为空的 `200`（见[错误码](https://atptoken.ai/zh-cn/docs/errors.md)）。 |
| stream | boolean | `true` 返回 SSE；`false` 或不传，都返回一个 JSON。 |
| stream_options | object | 传 `{"include_usage": true}`，流的末尾就会返回 usage。见 [OpenAI SSE](https://atptoken.ai/zh-cn/docs/sse-openai.md)。 |
| temperature / top_p | number | 采样参数。`temperature` 范围 0–2。部分模型的范围更小，超出会返回 `400`。 |
| stop | string or array | 停止序列。 |
| n | integer | 生成几个候选结果。 |
| seed | integer | 尽量让结果可复现。 |
| tools / tool_choice | array / object | 工具定义（`tools[].function.parameters`，JSON Schema），以及模型如何选用工具。 |
| parallel_tool_calls | boolean | 允许一次调用多个工具。 |
| response_format | object | JSON mode 或 JSON schema。部分模型在这里会忽略 schema，见下文“让 JSON 输出符合 schema”。 |
| reasoning_effort | string | 思考强度。 |
| logprobs / top_logprobs | boolean / integer | 输出 token 概率。 |
| frequency_penalty / presence_penalty | number | 重复惩罚，-2.0 到 2.0。 |
| logit_bias | object | 按 token 设置偏置。 |
| metadata / user | object / string | 自定义标记。 |
| audio / modalities | object / array | 语音输出。 |
| prompt_cache_key | string | 缓存的分组标识。每个模型都接受这个字段，但多数不生效，响应里也没有字段说明是否生效。 |

> **部分模型会忽略字段，而且不报错**
>
> 这些字段可能返回 `200` 却不生效：
>
> - `stop`
> - `n`
> - `logprobs`
> - `reasoning_effort`
> - 带 JSON schema 的 `response_format`
>
> 要依赖其中任何一个，先在所用的模型上确认结果。GPT 模型的思考强度和 JSON schema，请改用 `/v1/responses` 设置。

## 图片与文件

能否读取图片和文件，由各模型决定。不支持的模型可能返回 `400`，也可能返回 `200`，但根本没看到内容。先用一份模型不可能事先知道内容的文件试一次。

图片放在 `image_url` part 里。`url` 可以是 base64 data URI（如下），也可以是公开的 `https://` URL：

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

要传 PDF，用 `file` part 加 base64 的 `file_data`，完整示例见[文件](https://atptoken.ai/zh-cn/docs/files.md)。

## 工具调用

Gateway 不会替你执行工具。一轮工具调用分三步：

1. 你发送 `messages` 和 `tools`，模型返回 `tool_calls`。
2. 你在自己的程序里执行工具。
3. 用 `role: "tool"` 的消息把结果回传给模型，用 `tool_call_id` 对应。

下面的示例定义一个工具，循环执行这三步，直到模型不再调用工具、直接作答：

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

到第 3 步时，`messages` 是这样的：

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

`arguments` 是 JSON **字符串**，不是对象，使用前要先解析。

## 响应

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

- 回答完整时，`finish_reason` 是 `stop`。被输出上限截断时，不同模型会返回 `length` 或 `max_output_tokens`，两个都要判断。
- `prompt_tokens` 会比你自己的文本多几个 token。
- 部分模型会把推理内容放在 `message.reasoning_content` 里。

## /v1/responses

`POST /v1/responses` 是 OpenAI Responses API，用同一个 SDK 调用，不是另一种模型。请求体和 chat completions 不同：

- 用 `input` 代替 `messages`。
- 系统提示词放在 `instructions` 里。
- 输出上限是 `max_output_tokens`。
- function tool 是扁平结构：`{type:"function", name, parameters}`。
- `previous_response_id` 会接着之前那次响应的对话往下走，只需要传新的 `input`。
- 不传 `store` 等于 `true`。用 `store: false` 生成的响应不能接续，传它的 id 会返回 `400 Previous response with id … not found`。

之后的请求不保证能找到之前那次响应。想要结果稳定，每一轮都传完整的 `input`。

`stream` 的用法也一样：不传或传 `false` 会返回一个 JSON，要流式输出就传 `true`。

## 让 JSON 输出符合 schema

把 schema 放在 `text.format` 里，发给 `/v1/responses`：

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

答案是一个 JSON 字符串。SDK 会放在 `output_text` 里；原始响应里，它是 `output[]` 内那条消息的 `text`。

答案被 `max_output_tokens` 截断时，JSON 不完整，所以解析前先确认 `status` 是 `completed`。

在 `/v1/chat/completions`，同一份 schema 要放在 `response_format` 里，但部分模型（包括 `gpt-5.4`）会返回 `200`，字段名却是模型自己起的。请在代码里校验结果。

## 常见错误

开始输出前，Gateway 会依次检查：项目没有启用该模型 → `403`；余额用完 → `402`；当前没有可用容量 → `429`。

- 403 — 项目没有启用该模型。不是密钥或余额的问题。
- 402 — `insufficient_quota`：余额用完。不要重试，先充值。
- 422 — 这个端点不支持该模型。报错信息会给出正确的端点。
- 429 — 触发限流，或该模型当前没有可用容量。按 `Retry-After` 的时间等待。
- 503 — `no providers configured for this model`：这个端点无法运行该模型，例如媒体或向量模型。不要重试，改用支持它的端点。

返回 `200` 不代表模型看到了你发送的全部内容：少一条消息的请求依然合法，同样返回 `200`。要确认内容确实送达，可以在消息里放一个模型猜不到的值，再让它回答出来。

## 下一步

- [OpenAI SSE](https://atptoken.ai/zh-cn/docs/sse-openai.md) — 用 `stream: true` 流式返回这个端点的响应。
- [OpenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-openai.md) — 从官方 OpenAI SDK 调用这个端点。
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 每个状态码代表什么，包括内容为空的 `200`。
