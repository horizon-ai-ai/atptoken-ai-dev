# Google GenAI SDK

> Source: https://atptoken.ai/docs/sdk-google/

The Google GenAI SDK works as is: `google-genai` in Python (`from google import genai`), `@google/genai` in Node. The older `google-generativeai` package is deprecated.

Set the base URL to the Gateway with `apiVersion` `v1beta`, authenticate with `x-goog-api-key` (the SDK default), and call a model served in the Gemini format.

## Configure the client

| Setting | Value |
|---|---|
| Base URL | `https://api.atptoken.ai` |
| API version | `v1beta` |
| Auth | `x-goog-api-key: atp-…` (SDK default) |
| Model | any id from GET /v1beta/models |

`GET /v1beta/models` is Gemini's own list endpoint and shows only the models callable on `:generateContent` / `:streamGenerateContent`. `GET /v1/models` is OpenAI's list, not this one. For every model your project allows, in any format, call `GET /v1/project/models`. If you call a text model that isn't served here, you get a `422` that names the right endpoint.

```Python
from google import genai

client = genai.Client(
    api_key="atp-...",
    http_options={"base_url": "https://api.atptoken.ai", "api_version": "v1beta"},
)
r = client.models.generate_content(
    model="<model from GET /v1beta/models>",
    contents="hi",
)
print(r.text)
```

```Node.js
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({
  apiKey: "atp-...",
  httpOptions: { baseUrl: "https://api.atptoken.ai", apiVersion: "v1beta" },
});
const r = await ai.models.generateContent({
  model: "<model from GET /v1beta/models>",
  contents: "hi",
});
console.log(r.text);
```

## Antigravity SDK

The Antigravity SDK, `google-antigravity`, runs an agent on your machine and calls the model through the Gateway. It needs Python 3.10 or later: `pip install google-antigravity`.

```Python
import asyncio

from google.antigravity import Agent, CapabilitiesConfig, GeminiAPIEndpoint, LocalAgentConfig, ModelTarget
from google.antigravity.types import BuiltinTools

KEY = "atp-..."
config = LocalAgentConfig(
    api_key=KEY,
    capabilities=CapabilitiesConfig(disabled_tools=[BuiltinTools.GENERATE_IMAGE]),
    model=ModelTarget(
        name="<model from GET /v1beta/models>",
        endpoint=GeminiAPIEndpoint(api_key=KEY, base_url="https://api.atptoken.ai"),
    ),
)


async def main():
    async with Agent(config) as agent:
        response = await agent.chat("hi")
        print(await response.text())


asyncio.run(main())
```

- Set `base_url` to the host only. The SDK adds `/v1beta` itself.
- Pass the key twice, to `LocalAgentConfig` and to `GeminiAPIEndpoint`. With the key on the endpoint alone, the agent does not start.
- The agent has its own tools and can read files in the folder you run it from.
- Keep the image tool disabled, as in the example. It calls `gemini-3.1-flash-lite-image`, which the Gateway does not serve, so it returns `403`. To generate images, use the [Image API](https://atptoken.ai/docs/media-image.md).

For the `agy` command line tool, see [Antigravity CLI](https://atptoken.ai/docs/agents.md#antigravity-cli).

## Supported routes

The `generateContent` and `streamGenerateContent` routes work under both `/v1` and `/v1beta`. The model goes in the URL, not the body. There is no `stream` field: to stream, call `:streamGenerateContent`. Full endpoint reference: [/v1/models/{model}:generateContent](https://atptoken.ai/docs/gemini.md).

Files uploaded through the Gemini upload protocol (`/upload/v1beta/files`) don't work with models in the Gemini format, and referencing one returns `404`. Send images, audio and documents inline (`inlineData`) instead.

If you upload with this SDK for use on another endpoint, give the file a name. Without one, the upload returns `503`. See [Files](https://atptoken.ai/docs/files.md).

```Python
client.files.upload(
    file="input.pdf",
    config={"display_name": "input.pdf"},
)
```

For tools, copy the complete two-request example in [Tool calls](https://atptoken.ai/docs/gemini.md#tool-calls).

## Next steps

- [/v1/models/{model}:generateContent](https://atptoken.ai/docs/gemini.md) — Parameters and response shape for this endpoint.
- [Model discovery](https://atptoken.ai/docs/models.md) — Get the model IDs to pass as `model`.
- [Gemini SSE](https://atptoken.ai/docs/sse-gemini.md) — What `:streamGenerateContent` sends back, chunk by chunk.
- [Authentication](https://atptoken.ai/docs/auth.md) — Where your key can go, including `x-goog-api-key`.
