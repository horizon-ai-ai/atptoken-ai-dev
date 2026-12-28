---
name: atptoken-anthropic
description: Call the Atptoken LLM Gateway using the Anthropic SDK or Anthropic-compatible HTTP API — the Messages API, streaming, and count_tokens. Use when the user has Anthropic/Claude-format code and wants it to run against Atptoken (api.atptoken.ai) with an atp- API key. See atptoken-gateway for base URL, auth, models, and errors.
---

# Atptoken via the Anthropic surface

Point the official `anthropic` SDK at the gateway and pass your `atp-` key as `api_key`. Only models served on `/v1/messages` work here; a model served on another entry point returns **422** naming the right one.

- **Base URL:** `https://api.atptoken.ai` (the SDK appends `/v1/messages`)
- **Auth:** `x-api-key: atp-...` (what the SDK sends with `api_key=`) or `Authorization: Bearer atp-...`
- **Header:** `anthropic-version: 2023-06-01` (the SDK sets it)
- **Model:** an `id` from `GET /v1/project/models`. `claude-*` models are **not** in `GET /v1/models` (that is OpenAI's list), and there is no Anthropic list endpoint — so the SDK's `models.list()` silently returns a short list.
- **`max_tokens`:** required.
- **`stream`:** leave it out or send `false` for one JSON reply; send `true` for SSE.

## Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /v1/messages` | Anthropic Messages (chat). |
| `POST /v1/messages/count_tokens` | Token estimate. Leave `model` out. |

## Python (official `anthropic` SDK)

```python
from anthropic import Anthropic

client = Anthropic(
    base_url="https://api.atptoken.ai",  # SDK appends /v1/messages
    api_key="atp-...",                   # sent as x-api-key, which the gateway accepts
)

msg = client.messages.create(
    model="claude-sonnet-4-6",  # an id from /v1/project/models
    max_tokens=256,
    stream=False,
    messages=[{"role": "user", "content": "Explain a gateway in one sentence."}],
)
print(msg.content[0].text)
```

## curl

```bash
curl https://api.atptoken.ai/v1/messages \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-4-6",
    "max_tokens": 256,
    "stream": false,
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

Send the `anthropic-version` header; the SDK sets it for you.

## Streaming

Set `"stream": true`. The gateway emits the standard Anthropic event sequence:

```
event: message_start        → { ...message envelope... }
event: content_block_start  → { index, content_block }
event: content_block_delta  → { delta: { type: "text_delta", text } }   (repeated)
event: content_block_stop
event: message_delta        → { delta: { stop_reason }, usage }
event: message_stop
```

`stop_reason` maps from the underlying provider (e.g. `end_turn`, `max_tokens`). Read token usage from `message_delta`, not `message_start`.

## Tool use (complete two-request loop)

```python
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

Send `tools` again on every request, and return one `tool_result` per `tool_use` block, all in the same `user` message.

## Important format note

- `system` is a top-level field (not inside `messages`): a string, or an array of text blocks that may carry `cache_control`.
- Tools use `input_schema` (not `function.parameters`). Tool results go back in a **`user`** message as a `tool_result` block matched by `tool_use_id` — not `role: "tool"`.
- Prompt caching: put `cache_control: {"type": "ephemeral"}` (optionally `"ttl": "1h"`) on the last block of the stable prefix, or at the top level of the body. Not allowed on blocks inside `tool_result.content` — put it on the `tool_result` itself. If a request has no `cache_control` at all and the prompt is long (an estimated 1,024 tokens or more), the gateway adds cache points for you; set one yourself to turn that off.
- Read cache use in `usage`: `cache_read_input_tokens` (read), `cache_creation_input_tokens` (written), `input_tokens` (the rest). Full input length is the sum of the three.
- Some models accept only the default `temperature` and return `400` for any other value. Leave it out unless you need it.
- A wrong-format message (e.g. OpenAI `role: "tool"`) gets a `400` from some models and a `200` that ignores it from others — use this endpoint's own format.
- `POST /v1/messages/count_tokens` takes `messages`, `system` and `tools` (no `model`) and returns `{"input_tokens": n}`: an estimate, not billed. The SDK's `count_tokens()` always sends `model`, so use plain HTTP. For the real count, read `usage` in the `/v1/messages` response.
- Errors use the Anthropic error shape (`{"type": "error", "error": {...}}`), except a **401**, whose body is `{"message": "...", "error": "token_revoked"}`. See `atptoken-gateway/references/errors.md`.
