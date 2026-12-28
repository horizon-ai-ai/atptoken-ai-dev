# Migrate from OpenAI

> Source: https://atptoken.ai/docs/cb-migrate-openai/

Moving an existing OpenAI integration to ATP means changing three values: the base URL becomes the Gateway's, the API key becomes a project key, and the model ID becomes one from ATP. Request and response formats stay the same.

## 1. Get a project key

Create a project API key in the console. It starts with `atp-` and inherits its project's allowed models and credits. See [Managing API keys](https://atptoken.ai/docs/console-keys.md).

## 2. Swap the base URL and key

Point the OpenAI SDK at the Gateway and use the `atp-` key, stored in the `ATP_API_KEY` environment variable. Messages and tools are unchanged.

Leave `stream` out or send `false` to get one JSON object. Send `true` to stream.

```Python
import os
from openai import OpenAI

# Before: client = OpenAI(api_key="sk-...")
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

// Before: const client = new OpenAI({ apiKey: "sk-..." });
const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });

const r = await client.chat.completions.create({
  model: "MODEL_ID",
  stream: false,
  messages: [{ role: "user", content: "hi" }],
});
console.log(r.choices[0].message.content);
```

Replace `MODEL_ID` in the next step. Save the Node.js example as an `.mjs` file, such as `chat.mjs`, and run it with `node chat.mjs`. Keep `/v1` at the end of the base URL; without it you get a `403` with an HTML page.

## 3. Map your model ids

Model ids on ATP come from [GET /v1/models](https://atptoken.ai/docs/models.md), not OpenAI's catalog. That list shows the chat models on the OpenAI-format endpoints; update the `model` field to one of them. A model that isn't enabled for your project returns `403` (not billed). If the model you want isn't on it, check `GET /v1/project/models`, the project's complete list: it may be served on another endpoint, such as `/v1/messages` for `claude-*` models, and calling it through the OpenAI SDK returns `422` naming that endpoint.

## 4. Test and confirm

Send a request and check the console: it appears in Request logs with input / output tokens, and the credits it used show on the Usage page. See [Usage & logs](https://atptoken.ai/docs/monitoring.md).

If your app relies on `stop`, `n`, `logprobs`, `reasoning_effort` or a JSON schema, test those requests too. Some models return `200` and ignore the field. For reasoning effort and JSON schemas on GPT models, use `/v1/responses`; see [/v1/chat/completions](https://atptoken.ai/docs/chat.md).

If your code checks `finish_reason` for a cut-off answer, accept `max_output_tokens` as well as `length`.

> **Same response format, billed in credits**
>
> Responses keep the OpenAI format, so response parsing in your app stays the same once it handles the `finish_reason` values in step 4. Usage across every model is now metered in credits. See [How credits work](https://atptoken.ai/docs/credits.md).

## Next steps

- [OpenAI SDK](https://atptoken.ai/docs/sdk-openai.md) — Full OpenAI SDK setup against the Gateway.
- [/v1/chat/completions](https://atptoken.ai/docs/chat.md) — The endpoint your migrated calls hit.
- [How credits work](https://atptoken.ai/docs/credits.md) — How usage is metered in credits.
