# /v1/models/{model}:generateContent

> Source: https://atptoken.ai/docs/gemini/

`POST /v1/models/{model}:generateContent`

Gemini REST-style `generateContent`, `streamGenerateContent` and `countTokens` routes are supported under both `/v1` and `/v1beta`.

Use the `google-genai` SDK (Python or Node), not the deprecated `google-generativeai`. Point its base URL at `https://api.atptoken.ai` and set `apiVersion` to `"v1beta"`.

A client pinned to `apiVersion: "v1"` works too: `/v1/models` carries the Gemini `models` list next to OpenAI's `data`, and `/v1/models/{model}:generateContent` is a Gemini route like the `/v1beta` one.

## Routes

| Method | Path | Notes |
| --- | --- | --- |
| POST | `/v1beta/models/{model}:generateContent` | one response; the SDK default prefix |
| POST | `/v1beta/models/{model}:streamGenerateContent` | Server-Sent Events |
| POST | `/v1/models/{model}:generateContent` | same as `/v1beta` |
| POST | `/v1/models/{model}:streamGenerateContent` | same as `/v1beta` |
| POST | `/v1beta/models/{model}:countTokens` | counts input tokens; not billed |
| POST | `/v1/models/{model}:countTokens` | same as `/v1beta` |

The model goes in the **URL**, not in the body. `{model}` is an id from `GET /v1beta/models`, which lists what these routes accept, for example `gemini-3-5-flash-lite`. The full list for your project is [GET /v1/project/models](https://atptoken.ai/docs/models.md).

Call Gemini text models on these routes. If you send one to `/v1/chat/completions`, you normally get a `422` that names the right endpoint.

## Authentication

All of these work; use whichever your client sends. See [Authentication](https://atptoken.ai/docs/auth.md).

| Form | Example |
| --- | --- |
| `x-goog-api-key` header | `x-goog-api-key: atp-...` (the Google GenAI SDK default) |
| `key` query parameter | `…:generateContent?key=atp-...` (scrubbed from logs, but prefer a header) |
| Bearer header | `Authorization: Bearer atp-...` |
| `x-api-key` header | `x-api-key: atp-...` |

## Request

```curl
curl "https://api.atptoken.ai/v1/models/<model>:generateContent" \
  -H "x-goog-api-key: atp-..." \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [{ "parts": [{ "text": "hi" }] }]
  }'
```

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

`contents`, `systemInstruction` and `generationConfig` (for example `maxOutputTokens`, `temperature`) use the Gemini field names.

Other top-level fields include tools (`tools`, `toolConfig`), safety settings, cached content and labels. Models differ in what they accept: one may take a field that another rejects.

### Files

- Send images, audio and documents inline as `inlineData` (base64).
- Or send `fileData` with a `fileUri` the model can read: a URI in your own bucket or a Gemini File API URI.
- A file uploaded to the Gateway (`an_<ulid>`) **cannot** be used on this endpoint: referencing it returns a `404` that says the file is not available for this model. Embed the bytes with `inlineData` instead.

### Tool calls

Declare tools in `tools[].functionDeclarations`. The model replies with a `functionCall` part. Run the tool, then return the result as a `functionResponse` part in a `user` turn. This is what the model's turn looks like:

```json
{
  "role": "model",
  "parts": [
    {
      "functionCall": {
        "id": "call_2524389052017736123",
        "name": "get_weather",
        "args": { "city": "Paris" }
      },
      "thoughtSignature": "AY89a18rS3x+8ApT6BrN..."
    }
  ]
}
```

Send that turn back **whole, exactly as you received it**, including `thoughtSignature`. If you rebuild the `functionCall` part from only its name and args, the next request returns `400`.

```Python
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

```Node.js
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({
  apiKey: process.env.ATP_API_KEY,
  httpOptions: { baseUrl: "https://api.atptoken.ai", apiVersion: "v1beta" },
});

const config = {
  tools: [{
    functionDeclarations: [{
      name: "get_weather",
      description: "Get the current weather for a city",
      parameters: {
        type: "OBJECT",
        properties: { city: { type: "STRING" } },
        required: ["city"],
      },
    }],
  }],
};

const getWeather = ({ city }) => ({ city, weather: "22°C and sunny" });

const contents = [{ role: "user", parts: [{ text: "What's the weather in Paris?" }] }];

let r;
while (true) {
  r = await ai.models.generateContent({ model: "gemini-3-5-flash-lite", contents, config });
  if (!r.functionCalls?.length) break;
  // Append the model's turn as it is: its parts carry thoughtSignature.
  contents.push(r.candidates[0].content);
  contents.push({
    role: "user",
    parts: r.functionCalls.map((call) => ({
      functionResponse: { id: call.id, name: call.name, response: getWeather(call.args) },
    })),
  });
}

console.log(r.text);
```

- Match results to calls by **name**. If a call has an `id`, send the same `id` back.
- One reply can hold several `functionCall` parts. Return one `functionResponse` for each, all in the same `user` turn.
- The assistant role on this endpoint is `model`, not `assistant`.

> **Don't stream turns that may call a tool**
>
> Use `:generateContent` for them. On `:streamGenerateContent`, a `functionCall` part can arrive without its `thoughtSignature`, and the next request then returns `400`.

## Response

#### Response

```json
{
  "candidates": [
    {
      "content": {
        "parts": [{ "text": "Hello there, friend!" }],
        "role": "model"
      },
      "finishReason": "STOP"
    }
  ],
  "createTime": "2026-10-07T08:32:26.357216Z",
  "modelVersion": "gemini-3-5-flash-lite",
  "responseId": "01M3F7W9CNBGWDEBPB0NBDS0AD",
  "usageMetadata": {
    "candidatesTokenCount": 5,
    "promptTokenCount": 31,
    "totalTokenCount": 36
  }
}
```

Token counts are in `usageMetadata`, and `responseId` is a Gateway id, not a Google one.

## Streaming

`streamGenerateContent` always answers with Server-Sent Events (`Content-Type: text/event-stream`), whether or not you add `?alt=sse`. This differs from Google's own API, which returns a single JSON array when `alt=sse` is missing. A client that expects that array has to handle SSE instead, as it would with `?alt=sse`. The Google GenAI SDK already requests SSE and works unchanged.

#### Request

```bash
curl -N "https://api.atptoken.ai/v1beta/models/gemini-3-5-flash-lite:streamGenerateContent?alt=sse" \
  -H "x-goog-api-key: atp-..." \
  -H "Content-Type: application/json" \
  -d '{ "contents": [{ "role": "user", "parts": [{ "text": "Say hi in 3 words" }] }] }'
```

#### Response

```text
data: {"candidates":[{"content":{"parts":[{"text":"Hello there"}],"role":"model"}}],"usageMetadata":{}}

data: {"candidates":[{"content":{"parts":[{"text":", friend!"}],"role":"model"}}],"usageMetadata":{}}

data: {"candidates":[{"content":{"parts":[{"text":""}],"role":"model"},"finishReason":"STOP"}],"usageMetadata":{"candidatesTokenCount":5,"promptTokenCount":31,"totalTokenCount":36}}
```

Each `data:` event is a complete `GenerateContentResponse` JSON object, not an OpenAI-style delta. [Gemini SSE](https://atptoken.ai/docs/sse-gemini.md) covers the full event shape, tool calls, and billing.

Before the last chunk, `finishReason` is missing or `null`, and `usageMetadata` is empty. The last chunk carries both. There is no `[DONE]` line. The stream ends when the connection closes. Code that waits for `data: [DONE]` will hang here.

## Differences from Google's API

| Feature | Google's API | The Gateway |
| --- | --- | --- |
| `streamGenerateContent` without `?alt=sse` | one JSON array | Server-Sent Events |

## Errors

- 401 — `token_revoked`: missing or invalid key. Sending no key also returns this.
- 402 — `insufficient_quota`: your balance is used up. Do not retry; add credits first.
- 403 — the model is not enabled for this project or does not exist. Not billed.
- 404 — you referenced a file uploaded to the Gateway (`an_<ulid>`), which this model can't read. Use `inlineData`.
- 422 — the model isn't served on this endpoint. The message names the right one.
- 429 — rate limited, or no capacity for this model right now. Follow `Retry-After`.

See [Error codes](https://atptoken.ai/docs/errors.md) for every status and what to check first.

## Next steps

- [Google GenAI SDK](https://atptoken.ai/docs/sdk-google.md) — point the SDK at the Gateway and call it unchanged
- [Authentication](https://atptoken.ai/docs/auth.md) — every place your key can go, and what a `401` means
- [Error codes](https://atptoken.ai/docs/errors.md) — what to check first for each status code
