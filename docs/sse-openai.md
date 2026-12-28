# OpenAI-format streaming (SSE)

> Source: https://atptoken.ai/docs/sse-openai/

When you set `stream: true` on /v1/chat/completions, the Gateway streams the upstream provider response as OpenAI-format SSE chunks.

## Request

Add `"stream": true`, on `/v1/chat/completions` and `/v1/responses` alike. If you leave it out, you get one JSON object. With curl, pass `-N` so the output isn't buffered.

```curl
curl -N https://api.atptoken.ai/v1/chat/completions \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID",
    "messages": [{"role": "user", "content": "hi"}],
    "stream": true,
    "stream_options": {"include_usage": true}
  }'
```

```Python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])
stream = client.chat.completions.create(
    model="MODEL_ID",
    messages=[{"role": "user", "content": "hi"}],
    stream=True,
    stream_options={"include_usage": True},
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
    if chunk.usage:
        print("\n", chunk.usage)
```

```Node.js
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });
const stream = await client.chat.completions.create({
  model: "MODEL_ID",
  messages: [{ role: "user", content: "hi" }],
  stream: true,
  stream_options: { include_usage: true },
});
for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
  if (chunk.usage) console.log("\n", chunk.usage);
}
```

Save the Node.js example as an `.mjs` file, such as `stream.mjs`, and run it with `node stream.mjs`.

## Usage and the end of the stream

Chunks carry incremental `delta`s. The stream ends with `data: [DONE]`, so wait for that line.

To get token counts, send `"stream_options": {"include_usage": true}`, as the examples do. One extra chunk with an empty `choices` array and a `usage` object then arrives right before `data: [DONE]`. Without it, no chunk carries `usage`.

```text
data: {"choices":[{"delta":{"content":"Hel"}}],…}
data: {"choices":[{"delta":{"content":"lo"}}],…}
data: {"choices":[],"usage":{…},…}
data: [DONE]
```

## Errors before the stream starts

A request is checked before any chunk is sent: the model is not on your project's allowed list → `403`; your balance is used up → `402`; no capacity right now → `429`. These come back as a normal JSON error with an HTTP status and no stream, so check the status before you read chunks. See [Error codes](https://atptoken.ai/docs/errors.md).

## /v1/responses streams differently

`/v1/responses` uses named events (`event: <type>` plus `data: {...}`), each with an increasing `sequence_number`. It has no `data: [DONE]` line.

```bash
curl -N https://api.atptoken.ai/v1/responses \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID",
    "input": "hi",
    "stream": true
  }'
```

```text
event: response.output_text.delta
data: {"type":"response.output_text.delta","delta":"Hel","sequence_number":4,…}

event: response.completed
data: {"type":"response.completed","response":{"status":"completed",…},…}
```

- Text arrives in `response.output_text.delta` events.
- A complete answer ends with `response.completed`.
- If `max_output_tokens` cut the answer short, the stream ends with `response.incomplete` instead, with `status: "incomplete"`. `response.completed` never arrives, so handle both.
- Both final events carry the full `output[]` and `usage`. You don't need `stream_options` here.

## Billing and disconnects

Billing uses the input and output tokens the provider reports. If your client disconnects midway, the Gateway still reads the rest of the answer to get the usage, and bills that part. This applies to `/v1/chat/completions` and `/v1/responses`.

## Next steps

- [/v1/chat/completions](https://atptoken.ai/docs/chat.md) — request fields for the endpoint that produces this stream
- [Anthropic SSE](https://atptoken.ai/docs/sse-anthropic.md) — the event sequence on /v1/messages
- [Gemini SSE](https://atptoken.ai/docs/sse-gemini.md) — the chunk format on :streamGenerateContent
- [OpenAI SDK](https://atptoken.ai/docs/sdk-openai.md) — stream with the official SDK
