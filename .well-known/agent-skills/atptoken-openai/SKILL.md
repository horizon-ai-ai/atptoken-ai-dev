---
name: atptoken-openai
description: Call the Atptoken LLM Gateway using the OpenAI SDK or OpenAI-compatible HTTP API — chat completions, the Responses API, streaming, tool calls, image and PDF input, JSON schema output, and embeddings. Use when the user has OpenAI-format code/tools and wants them to run against Atptoken (api.atptoken.ai) with an atp- API key. See atptoken-gateway for base URL, auth, models, and errors.
---

# Atptoken via the OpenAI surface

Point any OpenAI-compatible client at the gateway base URL and use your `atp-` key as the API key. No code changes beyond `base_url` + key.

- **Base URL:** `https://api.atptoken.ai/v1`
- **Auth:** `Authorization: Bearer atp-...` (or `x-api-key: atp-...`)
- **Model:** an `id` from `GET /v1/models`, which lists the chat models for `/v1/chat/completions` and `/v1/responses`
- **`stream`:** leave it out or send `false` for one JSON reply; send `true` for SSE.
- Keep `/v1` in the base URL. Without it the gateway returns `403` with an HTML page.

## Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /v1/chat/completions` | Standard chat completions (most common). |
| `POST /v1/responses` | OpenAI Responses API (e.g. tools that default to `wire_api="responses"`). |
| `POST /v1/embeddings` | Text embeddings (OpenAI Embeddings-compatible). |
| `GET /v1/models` | Models your project may call on `/v1/chat/completions` and `/v1/responses` only. |
| `GET /v1/project/models` | Every model your project may call, on any entry point (`{"data":[{"id":…}]}`). |

> Video, image generation, and text-to-speech are on a separate media surface (`/omni/media/v1/...`) — see the **atptoken-video** / **atptoken-image** / **atptoken-audio** skills.

## Python (official `openai` SDK)

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.atptoken.ai/v1",
    api_key=os.environ["ATP_API_KEY"],  # atp-...
)

resp = client.chat.completions.create(
    model="gpt-5.4",  # an id from /v1/models
    stream=False,
    messages=[{"role": "user", "content": "Explain a gateway in one sentence."}],
)
print(resp.choices[0].message.content)
```

## Node / TypeScript

Save the file as `.mjs` (or set `"type": "module"` in `package.json`); the example uses `import` and top-level `await`.

```ts
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.atptoken.ai/v1",
  apiKey: process.env.ATP_API_KEY, // atp-...
});

const resp = await client.chat.completions.create({
  model: "gpt-5.4",
  stream: false,
  messages: [{ role: "user", content: "Explain a gateway in one sentence." }],
});
console.log(resp.choices[0].message.content);
```

## Streaming

Set `stream: true`. To get token counts, also send `stream_options: {"include_usage": true}`: one extra chunk with an empty `choices` array and `usage` then arrives right before `data: [DONE]`. Without it, no chunk carries `usage`.

```python
stream = client.chat.completions.create(
    model="gpt-5.4",
    messages=[{"role": "user", "content": "Count to five."}],
    stream=True,
    stream_options={"include_usage": True},
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
    if chunk.usage:
        print("\n", chunk.usage)
```

The response is standard OpenAI SSE (`data: {...}` lines ending with `data: [DONE]`).

`/v1/responses` streams named events instead and has no `[DONE]` line. It ends with `response.completed`, or with `response.incomplete` when `max_output_tokens` cut the answer short. Handle both; each carries the full `output[]` and `usage`.

If the client disconnects midway, the gateway still reads the rest of the answer and bills it.

## Tool calls

The gateway does not run tools. Define them, run them in your code, and send the results back until the model answers without a tool call. `client` is the one from the Python section:

```python
import json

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

## Images and PDFs

Support is set per model. A model that can't read them may return `400`, or return `200` without having seen the content. Test once with content the model can't guess.

```python
import base64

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

For a PDF, replace the `image_url` part with `{"type": "file", "file": {"filename": "input.pdf", "file_data": "data:application/pdf;base64,…"}}`. GPT models can't use a `/v1/files` id: it returns `404`. See `atptoken-gateway/references/files.md`.

## JSON output that follows a schema

Use `/v1/responses` with `text.format`. On `/v1/chat/completions`, some models (including `gpt-5.4`) return `200` but ignore a JSON schema in `response_format`. Check that `status` is `completed` before you parse, and validate the result.

```python
import json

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

## curl

```bash
curl https://api.atptoken.ai/v1/chat/completions \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-5.4",
    "messages": [{"role": "user", "content": "Hello"}],
    "stream": false
  }'
```

## Embeddings

`POST /v1/embeddings`, OpenAI Embeddings-compatible. `input` is a string or an array of strings.

```python
emb = client.embeddings.create(
    model="text-embedding-3-small",  # embedding models are not in /v1/models; see /v1/project/models
    input=["hello world", "second text"],
)
print(len(emb.data), len(emb.data[0].embedding))
```

```bash
curl https://api.atptoken.ai/v1/embeddings \
  -H "Authorization: Bearer $ATP_API_KEY" -H "Content-Type: application/json" \
  -d '{ "model": "text-embedding-3-small", "input": "hello world" }'
```

Response is the standard OpenAI shape (`{"object":"list","data":[{"embedding":[...]}],"model":...,"usage":{...}}`). A model that isn't an embedding model returns **422** `embedding_error`.

## Notes

- Each model is served on **one** entry point; the name does not tell you which. `GET /v1/models` lists only this surface's chat models — `claude-*` models are on `/v1/messages` (see **atptoken-anthropic**), Gemini-only ones on `/v1beta/models/{model}:generateContent`, media and embeddings elsewhere. Calling a model on the wrong entry point returns **422** with a message naming the right one.
- A model missing from `GET /v1/models` may still be available; `GET /v1/project/models` decides. A model your project does not allow returns **403** `permission_denied` at create time and is not billed.
- On `/v1/responses`, `previous_response_id` continues an earlier conversation and `store` is `true` if you leave it out. A response created with `store: false` can't be continued (`400`). A later request isn't guaranteed to find the earlier response, so for predictable results send the full `input` every turn.
- Some models return `200` and ignore a field on `/v1/chat/completions`: `stop`, `n`, `logprobs`, `reasoning_effort`, and `response_format` with a JSON schema. Check the result. On GPT models, set reasoning effort (`reasoning.effort`) and JSON schemas through `/v1/responses`.
- When the output limit cuts an answer short, `finish_reason` is `length` or `max_output_tokens`, depending on the model. Check for both.
- HTTP 200 does not prove the model saw everything you sent. Put a value the model can't guess in the message and ask for it back.
- Errors use the OpenAI error shape (`{"error": {...}}`). See `atptoken-gateway/references/errors.md` for status codes and retry guidance.
