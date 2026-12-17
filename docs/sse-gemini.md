# Event stream for :streamGenerateContent

> Source: https://atptoken.ai/docs/sse-gemini/

`:streamGenerateContent` always answers with Server-Sent Events (`Content-Type: text/event-stream`), whichever upstream provider served the request.

## Request

Call `:streamGenerateContent` instead of `:generateContent`. Gemini has no `stream` field. The route is the switch. Add `?alt=sse` if you build the request by hand, as Google's own API does.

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

```
data: {"candidates":[{"content":{"parts":[{"text":"Hello there"}],"role":"model"},"finishReason":null,"index":0}]}

data: {"candidates":[{"content":{"parts":[{"text":", friend!"}],"role":"model"},"finishReason":null,"index":0}]}

data: {"candidates":[{"content":{"parts":[{"text":""}],"role":"model"},"finishReason":"STOP","index":0}],"usageMetadata":{"candidatesTokenCount":5,"promptTokenCount":31,"totalTokenCount":36}}
```

| Field | When | What to read |
| --- | --- | --- |
| `candidates[0].content.parts[].text` | every chunk | the next piece of text. Append it |
| `candidates[0].finishReason` | `null` until the last chunk | `STOP` when the model finished. The last chunk may carry an empty `text` |
| `usageMetadata` | last chunk only | final `promptTokenCount`, `candidatesTokenCount` and `totalTokenCount` |

The stream ends when the connection closes. There is **no** `data: [DONE]` line. A client that waits for it hangs. Read `usageMetadata` from the last chunk, not from the first.

## Tool calls

A function call arrives as a `functionCall` part with its `args` already a JSON object. It is not split into fragments, so there is nothing to concatenate. Run the tool, then send the result back as a `functionResponse` part, matched by **name**. See [Tool calls](https://atptoken.ai/docs/gemini/).

On a thinking model, a part can carry `thoughtSignature`, and reasoning text arrives as parts marked `"thought": true`. Send the signature back unchanged on the next turn, or the model cannot continue its reasoning.

## Billing and disconnects

Billing uses the input and output tokens the upstream reports. If your client disconnects midway, the Gateway still reads the rest of the answer from the upstream to get the usage, and bills that part.

## Errors

Errors found before streaming starts come back as a normal JSON response with an HTTP status and no event stream. The shared list is on the [Gemini endpoint page](https://atptoken.ai/docs/gemini/), and [Error codes](https://atptoken.ai/docs/errors/) says what to check first.

If the connection closes before a chunk with a non-null `finishReason`, treat the answer as incomplete.

## Next steps

- [/v1/models/{model}:generateContent](https://atptoken.ai/docs/gemini/) — request fields, tools and errors for the Gemini endpoint
- [OpenAI SSE](https://atptoken.ai/docs/sse-openai/) — the chunk format on /v1/chat/completions
- [Anthropic SSE](https://atptoken.ai/docs/sse-anthropic/) — the event sequence on /v1/messages
