# /v1/messages

> Source: https://atptoken.ai/docs/messages/

`POST /v1/messages`

`POST /v1/messages` takes Anthropic Messages requests. Use the official `anthropic` SDK (Python or Node) unchanged: set `base_url` to `https://api.atptoken.ai` and pass your ATP key as `api_key`. The SDK sends it as `x-api-key`, which the Gateway accepts.

> **Two things to get right on this endpoint**
>
> 1. `max_tokens` is **required** here, unlike on `/v1/chat/completions`. It is the field most often missed when moving from the OpenAI SDK.
> 2. Send the `anthropic-version` header with the value shown in the curl example. The SDK sets it for you.

## Request

Use a model id your project allows. All `claude-*` models are called here and are **not** in `GET /v1/models`; get the full list from [GET /v1/project/models](https://atptoken.ai/docs/models.md).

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

The Anthropic SDK's `models.list()` calls `/v1/models`. The shape is compatible, so the call succeeds, but the list has no `claude-*` models in it. Use `GET /v1/project/models` instead.

## Parameters

Required: `model`, `max_tokens`, `messages`. Models differ in what they accept: one may take an optional field that another rejects.

| Field | Type | Description |
|---|---|---|
| model | string · required | A model id your project allows (see GET /v1/project/models). |
| max_tokens | integer · required | Max output tokens. With extended thinking, the thinking budget counts against it, so a value that is too low returns a `200` with empty content (see [Error codes](https://atptoken.ai/docs/errors.md)). |
| messages | array · required | Conversation turns, each { role, content }. `content` is a string or an array of content blocks (`text`, `image`, …). |
| system | string or array | System prompt, as a string or an array of text blocks. Goes at the top level, not inside `messages`. |
| stream | boolean | `true` returns SSE. `false`, or no field, returns one JSON object. |
| temperature / top_p / top_k | number | Sampling. `temperature` is 0–1. Some models accept only the default and return `400` for any other value, so leave it out unless you need it. |
| stop_sequences | array of strings | Stop sequences. |
| tools / tool_choice | array / object | Tool definitions use `input_schema`, not OpenAI's `function.parameters`. |
| thinking | object | Extended thinking. |
| output_config | object | For example `{"effort": "high"}`. |
| cache_control | object | Top-level form: lands on the last cacheable block automatically. |
| metadata | object | Your own labels. |
| container | object | Execution environment (code execution / Skills). |
| diagnostics | object | Cache diagnostics. |
| inference_geo | string | Inference region. |
| service_tier | string | `auto` or `standard_only`. |

## Tool calls

A tool call takes two requests. In the first, you send your tool definitions in `tools`, and the model replies with `stop_reason: "tool_use"`. You run the tool. In the second, you send the model's whole reply back together with the result, and the model writes its answer.

The Python and Node.js examples run the whole loop. The curl example is the second request on its own.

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

- Put results in a **`user`** message as `tool_result` blocks, not as `role: "tool"`. Match each one to its call with `tool_use_id`.
- One reply can hold several `tool_use` blocks. Return a `tool_result` for each of them in the same `user` message.
- `tool_use.input` is an object, not a string.
- Send `tools` again with every request in the loop.

OpenAI's `role: "tool"` doesn't work here. Some models return `400`, and others return `200` but ignore the message.

## Prompt caching

A long prompt that you send again and again can be cached, so the repeated part is read from the cache instead of processed as new input.

### Set the cache point yourself

Put `cache_control: {"type": "ephemeral"}` on the **last block** of the stable prefix, or put `cache_control` at the top level of the body and it lands on the last cacheable block. For a 1-hour TTL use `{"type": "ephemeral", "ttl": "1h"}`.

Caching matches the prefix in the order `tools` → `system` → `messages`; any byte that changes in the prefix invalidates everything after it. Keep stable content first and per-request values (timestamps, request ids) after the last `cache_control`.

`cache_control` is not allowed on blocks inside `tool_result.content`. Put it on the `tool_result` itself, or the request is rejected.

### When you don't set cache_control

If a request has no `cache_control` anywhere and the prompt is long (the Gateway estimates about 1,024 tokens or more), the Gateway adds cache points for you. You may then see cache writes you didn't ask for. To decide for yourself what is cached, set `cache_control` on any block; the Gateway then adds none.

Each model also has its own minimum length. A prompt below it isn't cached, with or without `cache_control`.

### Check whether the cache was used

| Field in `usage` | What it counts |
|---|---|
| `cache_read_input_tokens` | Input read from the cache. Above 0 means a cache hit. |
| `cache_creation_input_tokens` | Input this request wrote to the cache. |
| `input_tokens` | The rest of the input, neither read from nor written to the cache. |

Add the three together to get the full length of the input. Cache reads and cache writes each have their own price, shown on the model's page in the [model catalog](https://atptoken.ai/models/).

## Count tokens

`POST /v1/messages/count_tokens` estimates how long a prompt is before you send it. Send `messages`, plus `system` and `tools` if you use them, and leave `model` out. It is not billed and does not stream.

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

The result is an estimate. For the real count, read `usage` in the `/v1/messages` response: `input_tokens` plus the two cache fields. The SDK's `count_tokens()` always sends `model`, so call this endpoint over plain HTTP.

## Next steps

- [Anthropic SSE](https://atptoken.ai/docs/sse-anthropic.md) — the event sequence you get with `stream: true`
- [Anthropic SDK](https://atptoken.ai/docs/sdk-anthropic.md) — call this endpoint from the official SDK
- [Error codes](https://atptoken.ai/docs/errors.md) — what to check first for each status code
