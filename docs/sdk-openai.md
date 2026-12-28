# OpenAI SDK

> Source: https://atptoken.ai/docs/sdk-openai/

The official OpenAI SDK works as is. Set the base URL to the Gateway, pass a project API key, and pick a model from [GET /v1/models](https://atptoken.ai/docs/models.md). That is OpenAI's list endpoint: it shows the chat models on `/v1/chat/completions` and `/v1/responses`.

## Configure the client

| Setting | Value |
|---|---|
| Base URL | `https://api.atptoken.ai/v1` |
| Auth | `Authorization: Bearer atp-…` (SDK default) |
| Model | an id from GET /v1/models |

Your project may also allow models that aren't on that list and are served on other endpoints. `claude-*` models use the [Anthropic SDK](https://atptoken.ai/docs/sdk-anthropic.md), and Gemini models use the [Google GenAI SDK](https://atptoken.ai/docs/sdk-google.md). `GET /v1/project/models` lists them all. If you call one here, you get a `422` that names the right endpoint.

Replace `MODEL_ID` with an id from the list. The key comes from the `ATP_API_KEY` environment variable.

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

Save the Node.js example as an `.mjs` file, such as `chat.mjs`, and run it with `node chat.mjs`.

Keep `/v1` at the end of the base URL. Without it you get a `403` with an HTML page instead of a JSON error.

## Streaming and differences from OpenAI

Set `stream=True` for SSE streaming (see [OpenAI SSE](https://atptoken.ai/docs/sse-openai.md)). Request and response bodies use OpenAI's format, so your parsing code stays the same.

Compared with calling OpenAI directly, the base URL is different, the key starts with `atp-`, and a model that isn't enabled for your project returns `403` (not billed). Some models also ignore certain fields, such as `stop` or a JSON schema, without an error; [/v1/chat/completions](https://atptoken.ai/docs/chat.md) lists them.

Leave `stream` out or send `False` to get one JSON object. Send `stream=True` to stream.

## Next steps

- [/v1/chat/completions](https://atptoken.ai/docs/chat.md) — Parameters and response shape for this endpoint.
- [OpenAI SSE](https://atptoken.ai/docs/sse-openai.md) — The streaming format you get with `stream=True`.
- [Migrate from OpenAI](https://atptoken.ai/docs/cb-migrate-openai.md) — Move an existing OpenAI integration to the Gateway.
