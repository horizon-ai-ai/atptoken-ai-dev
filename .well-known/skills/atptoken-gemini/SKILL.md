---
name: atptoken-gemini
description: Call the Atptoken LLM Gateway using the Google Gemini SDK or Gemini-compatible HTTP API — generateContent and streamGenerateContent. Use when the user has Google GenAI / Gemini-format code and wants it to run against Atptoken (api.atptoken.ai) with an atp- API key. See atptoken-gateway for base URL, auth, models, and errors.
---

# Atptoken via the Gemini surface

Point the `google-genai` SDK (Python `from google import genai`, Node `@google/genai` — not the deprecated `google-generativeai`) at the gateway and use your `atp-` key in place of a Google API key. Only models served on the Gemini entry point work here; a model served elsewhere returns **422** naming the right entry point.

- **Base URL:** `https://api.atptoken.ai`, with **`apiVersion: "v1beta"`**. A client pinned to `v1` also works: `/v1/models` carries the Gemini `models` list next to OpenAI's `data`.
- **Auth:** `x-goog-api-key: atp-...`, `?key=atp-...`, `Authorization: Bearer atp-...` or `x-api-key: atp-...`
- **Model:** take the id from `GET /v1beta/models`, which lists what this entry point accepts (use the part after `models/`). `GET /v1/project/models` lists everything your project may call. The model goes in the **URL**, not the body.

## Endpoints

| Endpoint | Purpose |
|----------|---------|
| `POST /v1beta/models/{model}:generateContent` | Single (non-streaming) generation. |
| `POST /v1beta/models/{model}:streamGenerateContent` | Streaming generation. |
| `POST /v1beta/models/{model}:countTokens` | Count input tokens; not billed. |

(The `/v1/models/{model}:generateContent` form is also accepted.)

## Python (`google-genai` SDK)

```python
from google import genai
from google.genai import types

client = genai.Client(
    api_key="atp-...",  # your Atptoken key, sent as x-goog-api-key
    http_options=types.HttpOptions(base_url="https://api.atptoken.ai", api_version="v1beta"),
)

resp = client.models.generate_content(
    model="gemini-3-5-flash-lite",  # an id from /v1beta/models
    contents="Explain a gateway in one sentence.",
)
print(resp.text)
```

## curl

Header form:

```bash
curl "https://api.atptoken.ai/v1beta/models/gemini-3-5-flash-lite:generateContent" \
  -H "x-goog-api-key: $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [{ "parts": [{ "text": "Hello" }] }]
  }'
```

Query-parameter form (handy for quick tests):

```bash
curl "https://api.atptoken.ai/v1beta/models/gemini-3-5-flash-lite:generateContent?key=$ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "contents": [{ "parts": [{ "text": "Hello" }] }] }'
```

## Streaming

Streaming is a different endpoint, `:streamGenerateContent` (there is no `stream` field); the SDK's `generate_content_stream` does this for you. Each `data:` event is a complete `GenerateContentResponse` object; the last one carries `finishReason` and `usageMetadata`. There is **no `[DONE]` sentinel** — the stream ends when the connection closes.

```python
for chunk in client.models.generate_content_stream(
    model="gemini-3-5-flash-lite",
    contents="Count to five.",
):
    print(chunk.text or "", end="")
```

Don't stream a turn that may call a tool: a streamed `functionCall` part can arrive without its `thoughtSignature`, and the next request then returns `400`. Use `:generateContent` for those turns.

## Tool use (complete two-request loop)

```python
import os
from google import genai
from google.genai import types

client = genai.Client(
    api_key=os.environ["ATP_API_KEY"],
    http_options={"base_url": "https://api.atptoken.ai", "api_version": "v1beta"},
)

config = types.GenerateContentConfig(tools=[{"function_declarations": [{
    "name": "get_weather",
    "description": "Get the current weather for a city",
    "parameters": {
        "type": "OBJECT",
        "properties": {"city": {"type": "STRING"}},
        "required": ["city"],
    },
}]}])

def get_weather(city):
    return {"city": city, "weather": "22°C and sunny"}

contents = [types.Content(role="user", parts=[types.Part(text="What's the weather in Paris?")])]

while True:
    r = client.models.generate_content(
        model="gemini-3-5-flash-lite", contents=contents, config=config
    )
    if not r.function_calls:
        break
    # Append the model's turn as it is: its parts carry thoughtSignature.
    contents.append(r.candidates[0].content)
    contents.append(types.Content(role="user", parts=[
        types.Part(function_response=types.FunctionResponse(
            id=call.id, name=call.name, response=get_weather(**call.args)
        ))
        for call in r.function_calls
    ]))

print(r.text)
```

Put the model's whole turn back exactly as received. If you rebuild the `functionCall` from its name and args, its `thoughtSignature` is lost and the next request returns `400`.

## Notes

- A model your project does not allow returns **403** at create time and is not billed. A model missing from `GET /v1beta/models` or `GET /v1/models` may still be available on another entry point; `GET /v1/project/models` decides.
- Files: send bytes inline with `inlineData`, or `fileData.fileUri` pointing at your own bucket / Gemini File API URI. A gateway-uploaded file id (`an_<ulid>`) does **not** work on this entry point (`404`). Uploading with the SDK for another endpoint needs a file name: `client.files.upload(file="input.pdf", config={"display_name": "input.pdf"})`; without one it returns `503`.
- Tools: `tools[].functionDeclarations`; return results as `functionResponse` parts matched by name, one per `functionCall`, and send the call's `id` back if it has one. The assistant role is `model`.
- For status codes and retry guidance see `atptoken-gateway/references/errors.md`.
