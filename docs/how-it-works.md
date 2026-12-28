# How the Gateway works: the four stages of a request

> Source: https://atptoken.ai/docs/how-it-works/

The Gateway sits between your client and the upstream model providers. Every request goes through the same four stages, whichever SDK format you use: authentication, model access, routing, and billing.

## The request path

Your client sends a request with its `atp-…` key, in OpenAI, Anthropic or Gemini format. The Gateway takes it through these four stages, and the provider it picks runs the model.

**One request through the Gateway**

1. Authenticate — key check — `401 token_revoked` if missing, disabled or expired
2. Authorize the model — project allowed list — `403` if the model isn't on it, `422` on the wrong endpoint
3. Route to a provider — failover — on a provider error or timeout
4. Meter and bill — credits — `402` when the balance is exhausted

## 1. Authenticate

The project API key is validated and then stripped before anything is forwarded upstream, so providers never see your ATP key. The key can go in `Authorization: Bearer` or `x-api-key`. Missing, disabled, or expired keys are rejected with `401 token_revoked`, so first check that the header was sent. See [Authentication](https://atptoken.ai/docs/auth.md).

## 2. Authorize the model

The requested model must be on the project's allowed list. If it isn't, the request is rejected with `403` before reaching any provider and is not billed. Model access is enforced per project, not per key. In addition, each model is served only on the endpoints for its format (`/v1/chat/completions` or `/v1/responses`, `/v1/messages`, or `/v1beta/models/{model}:generateContent`); call the wrong one and you get `422` naming the right one. See [List the models your key can use](https://atptoken.ai/docs/models.md).

## 3. Route to a provider

The Gateway picks one of the providers that serve that model and fails over to another on a provider error or timeout, so the model id you send stays the same whichever provider handles the request. See [Provider routing & fallbacks](https://atptoken.ai/docs/provider-routing.md).

## 4. Meter and bill

Input and output tokens are metered and charged in credits against the project's balance. Billing is per request, not per attempt: one request may show several rows in your records, so don't add them up. If the balance is exhausted the request is rejected with `402`. See [How credits work](https://atptoken.ai/docs/credits.md).

## What the Gateway changes and what it doesn't

You send your SDK's format and get the same format back. The Gateway doesn't convert one format into another, but it does add a little to each request.

| Part of the request | What the Gateway does |
|---|---|
| Key validation and provider auth | Handles it for you |
| Model access checks | Handles it for you |
| Provider selection and fallback | Handles it for you |
| Metering and credit deduction | Handles it for you |
| Request format | Keeps your SDK's format |
| Request content | May add cache settings if you set none |
| Response format | Keeps your SDK's format |
| Streaming events | Keeps your SDK's event format |
| Model output | Doesn't edit it |

`usage` may show a few more input tokens than your own text has. For the cache settings, see [Prompt caching](https://atptoken.ai/docs/messages.md#prompt-caching).

### Move an existing integration

To move an existing OpenAI, Anthropic, or Gemini integration, change three things: the base URL, the key, and the model ID. This works when the model you call is served in that SDK's format. Two things to watch:

- Leave `stream` out or send `false` to get one JSON object. Send `true` to stream.
- An HTTP `200` doesn't prove that the model used every field you sent. Some models ignore a field they don't support, so test the ones you depend on.

Every API response carries an `x-request-id`. Include it when you report a problem.

## Go deeper on each stage

- [Authentication](https://atptoken.ai/docs/auth.md)
  Where your key can go, and what a `401` actually means.
- [List the models your key can use](https://atptoken.ai/docs/models.md)
  List what a project key may call before you hard-code a model id.
- [Provider routing](https://atptoken.ai/docs/provider-routing.md)
  When the Gateway switches to another provider, and which status codes you may see.
- [How credits work](https://atptoken.ai/docs/credits.md)
  What gets metered, and what happens when a project balance runs out.

## Next steps

- [Quickstart](https://atptoken.ai/docs/quickstart.md) — Send a first request through the Gateway.
- [OpenAI API or an OpenAI-compatible gateway](https://atptoken.ai/blog/openai-api-vs-enterprise-ai-gateway/) — Calling a provider directly compared with going through a gateway.
- [LLM gateway comparison 2026](https://atptoken.ai/blog/ai-gateway-comparison-2026/) — How AI gateways compare.
