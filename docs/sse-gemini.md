# Event stream for :streamGenerateContent

> Source: https://atptoken.ai/docs/sse-gemini/

`:streamGenerateContent` always answers with Server-Sent Events (`Content-Type: text/event-stream`), whichever upstream provider served the request.

## Request

Call `:streamGenerateContent` instead of `:generateContent`. Gemini has no `stream` field; the route you call decides whether the response streams. Add `?alt=sse` if you build the request by hand, as Google's own API does.

```curl
curl -N "https://api.atptoken.ai/v1beta/models/gemini-3-5-flash-lite:streamGenerateContent?alt=sse" \
  -H "x-goog-api-key: atp-..." \
  -H "Content-Type: application/json" \
  -d '{ "contents": [{ "role": "user", "parts": [{ "text": "Say hi in 3 words" }] }] }'
```

```Python
from google import genai

client = genai.Client(
    api_key="atp-...",
    http_options={"base_url": "https://api.atptoken.ai", "api_version": "v1beta"},
)

usage = None
for chunk in client.models.generate_content_stream(
    model="gemini-3-5-flash-lite",
    contents="Say hi in 3 words",
):
    print(chunk.text or "", end="", flush=True)
    usage = chunk.usage_metadata or usage
print("\n", usage)
```

```Node.js
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({
  apiKey: "atp-...",
  httpOptions: { baseUrl: "https://api.atptoken.ai", apiVersion: "v1beta" },
});

const stream = await ai.models.generateContentStream({
  model: "gemini-3-5-flash-lite",
  contents: "Say hi in 3 words",
});
let usage;
for await (const chunk of stream) {
  process.stdout.write(chunk.text ?? "");
  usage = chunk.usageMetadata ?? usage;
}
console.log("\n", usage);
```

## Stream shape

There are no `event:` names. Every message is one `data:` line holding a complete `GenerateContentResponse` JSON object, followed by a blank line.

```text
data: {"candidates":[{"content":{"parts":[{"text":"Hello there"}],"role":"model"}}],"usageMetadata":{}}

data: {"candidates":[{"content":{"parts":[{"text":", friend!"}],"role":"model"}}],"usageMetadata":{}}

data: {"candidates":[{"content":{"parts":[{"text":""}],"role":"model"},"finishReason":"STOP"}],"usageMetadata":{"candidatesTokenCount":5,"promptTokenCount":31,"totalTokenCount":36}}
```

| Field | When | What to read |
| --- | --- | --- |
| `candidates[0].content.parts[].text` | every chunk | the next piece of text. Append it |
| `candidates[0].finishReason` | missing or `null` until the last chunk | `STOP` when the model finished. The last chunk may carry an empty `text` |
| `usageMetadata` | last chunk; empty before that | final `promptTokenCount`, `candidatesTokenCount` and `totalTokenCount` |

The stream ends when the connection closes. There is **no** `data: [DONE]` line, so a client that waits for one hangs. Read `usageMetadata` from the last chunk, not from the first.

## Tool calls

Don't stream a turn that may call a tool. A streamed `functionCall` part can arrive without its `thoughtSignature` or with incomplete `args`, and the request that returns the result then fails with `400`. Send that turn to `:generateContent`, and stream the turns that only return text. [Tool calls](https://atptoken.ai/docs/gemini.md#tool-calls) has a complete example.

On a thinking model, reasoning text arrives as parts marked `"thought": true`. Skip them if you only want the answer.

## Billing and disconnects

Billing uses the input and output tokens the provider reports. If your client disconnects midway, the Gateway still reads the rest of the answer from the provider to get the usage, and bills that part.

## Errors

Errors found before streaming starts come back as a normal JSON response with an HTTP status and no event stream. The shared list is on the [Gemini endpoint page](https://atptoken.ai/docs/gemini.md), and [Error codes](https://atptoken.ai/docs/errors.md) says what to check first.

If the connection closes before a chunk with a non-null `finishReason`, treat the answer as incomplete.

## Next steps

- [/v1/models/{model}:generateContent](https://atptoken.ai/docs/gemini.md) — request fields, tools and errors for the Gemini endpoint
- [OpenAI SSE](https://atptoken.ai/docs/sse-openai.md) — the chunk format on /v1/chat/completions
- [Anthropic SSE](https://atptoken.ai/docs/sse-anthropic.md) — the event sequence on /v1/messages
