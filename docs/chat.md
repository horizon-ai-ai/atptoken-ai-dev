# /v1/chat/completions

> Source: https://atptoken.ai/docs/chat/

`POST /v1/chat/completions`

Use this endpoint with the official `openai` SDK (Python or Node). Only the base URL changes. The request body follows OpenAI's chat completions schema. The `model` must be one this endpoint serves; pick it from [GET /v1/models](https://atptoken.ai/docs/models.md).

> **stream decides the response format**
>
> With `stream: true` you get SSE ending in `data: [DONE]`. With `stream: false`, or no `stream` at all, you get one JSON object. The examples below send `false`.

## Request

Replace `MODEL_ID` with a model id from [GET /v1/models](https://atptoken.ai/docs/models.md).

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

Save a Node.js example as an `.mjs` file, such as `chat.mjs`, and run it with `node chat.mjs`.

## Parameters

Only `model` and `messages` are required. The table lists the common optional fields of OpenAI's chat completions schema. Support depends on the model: one model may accept a field that another rejects.

| Field | Type | Description |
|---|---|---|
| model | string · required | A model id from GET /v1/models. |
| messages | array · required | Chat messages, each { role, content }. `role` is one of `system, developer, user, assistant, tool`. `content` is a string or an array of parts (`text`, `image_url`, `input_audio`). |
| max_completion_tokens | integer | Max output tokens. `max_tokens` is the older name and still works. Reasoning models spend their thinking inside this budget, so if you set it too low you get a `200` with empty content (see [Error codes](https://atptoken.ai/docs/errors.md)). |
| stream | boolean | `true` returns SSE. `false`, or leaving it out, returns one JSON object. |
| stream_options | object | Send `{"include_usage": true}` to get usage at the end of the stream. See [OpenAI SSE](https://atptoken.ai/docs/sse-openai.md). |
| temperature / top_p | number | Sampling. `temperature` is 0–2. Some models accept a narrower range and return `400` outside it. |
| stop | string or array | Stop sequences. |
| n | integer | How many candidates to generate. |
| seed | integer | Best-effort reproducibility. |
| tools / tool_choice | array / object | Tool definitions (`tools[].function.parameters`, a JSON Schema) and how the model may use them. |
| parallel_tool_calls | boolean | Allow several tool calls at once. |
| response_format | object | JSON mode or JSON schema. Some models ignore a schema here; see "JSON output that follows a schema" below. |
| reasoning_effort | string | How hard the model thinks. |
| logprobs / top_logprobs | boolean / integer | Token probabilities. |
| frequency_penalty / presence_penalty | number | Repetition penalties, -2.0 to 2.0. |
| logit_bias | object | Per-token bias. |
| metadata / user | object / string | Your own labels. |
| audio / modalities | object / array | Audio output. |
| prompt_cache_key | string | Cache grouping hint. Every model accepts it, but on most it has no effect, and no response field tells you whether it worked. |

> **Some models ignore a field without an error**
>
> These fields can return `200` and have no effect:
>
> - `stop`
> - `n`
> - `logprobs`
> - `reasoning_effort`
> - `response_format` with a JSON schema
>
> Check the result on your model before you rely on one. On GPT models, set reasoning effort or a JSON schema through `/v1/responses` instead.

## Images and files

Image and file support is set per model. A model that can't read them may return `400`, or return `200` without having seen them. Test your model once with content it can't guess.

Send an image as an `image_url` part. `url` takes a base64 data URI, as here, or a public `https://` URL:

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

To send a PDF, use a `file` part with base64 `file_data`. [Files](https://atptoken.ai/docs/files.md) has the full example.

## Tool calls

The Gateway does not run your tools. A tool round has three steps:

1. You send `messages` and `tools`; the model answers with `tool_calls`.
2. You run the tool in your own code.
3. You send the result back as a `role: "tool"` message, matched by `tool_call_id`.

This example defines one tool and repeats the round until the model answers without calling it:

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

By step 3, `messages` looks like this:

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

`arguments` is a JSON **string**, not an object, so parse it before you use it.

## Response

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

- `finish_reason` is `stop` for a complete answer. If the output limit cut it short, it is `length` or `max_output_tokens`, depending on the model, so check for both.
- `prompt_tokens` counts a few more tokens than your own text.
- Some models return their reasoning in `message.reasoning_content`.

## /v1/responses

`POST /v1/responses` is the OpenAI Responses API. You call it with the same SDK, and it isn't a separate model family. The body differs from chat completions:

- `input` instead of `messages`.
- `instructions` for the system prompt.
- `max_output_tokens` for the output limit.
- Flat function tools: `{type:"function", name, parameters}`.
- `previous_response_id` continues the conversation from an earlier response, so you send only the new `input`.
- `store` is `true` if you leave it out. A response created with `store: false` can't be continued: using its id returns `400 Previous response with id … not found`.

A later request isn't guaranteed to find the earlier response. For predictable results, send the full `input` every turn.

`stream` works the same way here: leave it out or send `false` for one JSON object, or send `true` to stream.

## JSON output that follows a schema

Send the schema to `/v1/responses` in `text.format`:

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

The answer is a JSON string. The SDKs return it in `output_text`; in the raw response it is the message `text` inside `output[]`.

If `max_output_tokens` cuts the answer short, the JSON is incomplete, so check that `status` is `completed` before you parse it.

On `/v1/chat/completions`, the same schema goes in `response_format`, but some models, including `gpt-5.4`, return `200` with field names of their own. Validate the result in your code.

## Errors you will see first

A request is checked in this order before any output starts: the model is not on your project's allowed list → `403`; your balance is used up → `402`; no capacity right now → `429`.

- 403 — The model is not on your project's allowed list. Not a key or balance problem.
- 402 — `insufficient_quota`: your balance is used up. Do not retry; add credits first.
- 422 — This model is not served on this endpoint. The message names the endpoint that serves it.
- 429 — Rate limited, or no capacity for this model right now. Follow `Retry-After`.
- 503 — `no providers configured for this model`: this endpoint can't run the model, for example a media or embedding model. Do not retry; use the endpoint that serves it.

A `200` doesn't prove the model saw everything you sent: a request that's missing a message is still valid and still returns `200`. To confirm content arrived, put a value the model cannot guess in the message and ask for it back.

## Next steps

- [OpenAI SSE](https://atptoken.ai/docs/sse-openai.md) — Stream this endpoint's response with `stream: true`.
- [OpenAI SDK](https://atptoken.ai/docs/sdk-openai.md) — Call this endpoint from the official OpenAI SDK.
- [Error codes](https://atptoken.ai/docs/errors.md) — What each status code means, including a `200` with empty content.
