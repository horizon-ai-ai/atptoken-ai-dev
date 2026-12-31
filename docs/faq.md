# Frequently asked questions

> Source: https://atptoken.ai/docs/faq/

Short answers to common questions about connecting to the Gateway, which models you can call, and how usage is billed.

## Connecting to the Gateway

### Is there an MCP server?

Yes: `atptoken-api-docs` at `https://mcp.atptoken.ai/mcp`. It gives Claude Code, Codex and other agents the API guide, a live model check, and a video-request checker. You don't need a key to add it; only the live model check asks for one. [Add the ATP MCP server](https://atptoken.ai/docs/mcp.md) has setup steps for each tool.

### Do I need a special SDK?

No. The official OpenAI, Anthropic, and Google GenAI (`google-genai`) SDKs work unchanged. Point them at the Gateway base URL and use a project API key. The older `google-generativeai` package is deprecated. Each model is served in one SDK format; call the wrong endpoint and you get a `422` that names the right one. See [Connect any coding agent](https://atptoken.ai/docs/agents.md).

### What is the base URL?

`https://api.atptoken.ai` for the Anthropic and Gemini formats (Gemini also needs `apiVersion: "v1beta"`), and `https://api.atptoken.ai/v1` for the OpenAI format. Each SDK page shows the exact value.

Valid paths start with `/v1`, `/v1beta`, `/omni`, `/typesafe`, or `/upload`.

Any other path, or a base URL without `/v1` in the OpenAI format, returns a `403` HTML page.

### Can I stream responses?

Yes. Set `stream` to `true`. With `false`, or without the field, you get one JSON reply.

Gemini has no `stream` field, so switch to the `:streamGenerateContent` endpoint. See [Gemini SSE](https://atptoken.ai/docs/sse-gemini.md).

## Models and availability

### Which models can my key call?

Only the models on its project's allowed list. `GET /v1/project/models` with the same key returns that full list: chat, media, embedding, decision and prompt models together.

`GET /v1/models` is only the OpenAI-format list: it shows the chat models served on `/v1/chat/completions` and `/v1/responses`, so `claude-*` models (on `/v1/messages`), Gemini models (on `/v1beta/models`), and media and embedding models are not on it.

Not being on `GET /v1/models` doesn't mean a model is unavailable. Check `GET /v1/project/models`: if it isn't there either, the project hasn't enabled it, and the request returns `403` without a charge. See [List the models your key can use](https://atptoken.ai/docs/models.md).

### What happens if a provider is down?

A model can have more than one provider. When one fails, the Gateway switches to another automatically. If every provider for a model is unavailable you get a `503` with `Retry-After`. See [Provider routing](https://atptoken.ai/docs/provider-routing.md).

### Why did a reasoning model return 200 with an empty message?

`max_tokens` was too low. Reasoning (extended-thinking) models spend their thinking inside that budget; when it runs out before any visible output, you get an empty `200`. On `/v1/chat/completions`, `finish_reason` is `length` or `max_output_tokens`, depending on the model.

Raise `max_tokens` to cover thinking plus your expected output. See [Error codes](https://atptoken.ai/docs/errors.md).

### Does ATP Token have image, video, and audio models?

Yes. The catalog includes image, video, audio (TTS), and embedding models alongside text. Media is asynchronous only: create a task, poll it, then download from a signed URL within 24 hours. See [Media models](https://atptoken.ai/docs/media.md) for what each modality does and how it is billed.

## Billing and usage

### How am I billed, and are credits refundable?

Text models are billed on input and output tokens, and every other kind of model has its own unit. You pay in credits (1 credit = USD 0.01). Top-ups and credits are non-refundable. See [How credits work](https://atptoken.ai/docs/credits.md) and [Top up & wallet](https://atptoken.ai/docs/topup.md).

### How do I see what I spent?

The Usage page summarizes credits and tokens by model and by key; request logs give a per-request audit trail. Billing is per request, not per attempt: one request can show up as several rows in your records, so don't add them up. See [Usage & logs](https://atptoken.ai/docs/monitoring.md) and [Tracking spend](https://atptoken.ai/docs/spend.md).

## Next steps

- [Quickstart](https://atptoken.ai/docs/quickstart.md) — Create a project key and send your first request.
- [Error codes](https://atptoken.ai/docs/errors.md) — What each status code means and what to check first.
- [How credits work](https://atptoken.ai/docs/credits.md) — How usage turns into credits and where they are spent.
