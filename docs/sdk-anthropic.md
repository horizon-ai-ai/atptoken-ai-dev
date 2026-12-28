# Anthropic SDK

> Source: https://atptoken.ai/docs/sdk-anthropic/

The official Anthropic SDK works as is. Set the base URL to the Gateway without `/v1` (the SDK appends `/v1/messages` itself), pass a project API key, and call any model your project allows on `/v1/messages`.

## Configure the client

| Setting | Value |
|---|---|
| Base URL | `https://api.atptoken.ai` |
| Auth | `x-api-key: atp-…` (SDK default; `Authorization: Bearer` also works) |
| Model | a model your project allows on `/v1/messages` (find it in GET /v1/project/models) |

Don't look for Claude models in `GET /v1/models`: that is OpenAI's list endpoint, and it has no `claude-*` models. The SDK's `models.list()` also calls `/v1/models`, so the call succeeds but doesn't show them. The Gateway has no separate list endpoint for the Anthropic format; for the complete list, call `GET /v1/project/models`.

If you call a text model that isn't served on `/v1/messages`, you get a `422` that names the right endpoint.

## Send your first request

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

## Streaming and the system prompt

On this endpoint:

- `max_tokens` is required (it isn't on the OpenAI side).
- The `anthropic-version` header is required; the SDK sends it for you. For raw requests, see [/v1/messages](https://atptoken.ai/docs/messages.md).
- Leave `stream` out or send `false` to get one JSON object. Send `true` to stream; see [Anthropic SSE](https://atptoken.ai/docs/sse-anthropic.md).

The top-level `system` field accepts a string or an array of text blocks.

For tools, copy the complete two-request example in [Tool calls](https://atptoken.ai/docs/messages.md#tool-calls).

## Next steps

- [/v1/messages](https://atptoken.ai/docs/messages.md) — full endpoint reference
- [Anthropic SSE](https://atptoken.ai/docs/sse-anthropic.md) — the event sequence you read when streaming
- [Run Claude Code on ATP](https://atptoken.ai/docs/cb-claude-code.md) — point Claude Code at the Gateway
