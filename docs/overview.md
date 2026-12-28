# Overview

> Source: https://atptoken.ai/docs/overview/

ATP gives you many AI models through one API, with automatic provider fallback and a single bill.

- [Quickstart](https://atptoken.ai/docs/quickstart.md)
  Six steps from adding credits to finding your first request in the Console.
- [API reference](https://atptoken.ai/docs/chat.md)
  Endpoints, parameters, responses, and error codes.
- [SDKs and coding agents](https://atptoken.ai/docs/agents.md)
  Point the OpenAI, Anthropic, or Google SDK at the Gateway, set up Claude Code or Codex, or add the ATP MCP server (https://mcp.atptoken.ai/mcp).
- [Use the Console](https://atptoken.ai/docs/console-setup.md)
  Set up organizations, projects, and keys, then track usage and billing.

## Send your first request

Replace `MODEL_ID` with a model id from [GET /v1/models](https://atptoken.ai/docs/models.md), which lists the text models for `/v1/chat/completions`, or pick one from the model menu above the example. You need a project API key in `$ATP_API_KEY` first; the [Quickstart](https://atptoken.ai/docs/quickstart.md) walks through it. Leave `stream` out or send `false` to get one JSON object; send `true` to stream.

```curl
curl https://api.atptoken.ai/v1/chat/completions \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID",
    "stream": false,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

## What you get

- **One API, many models.** `GET /v1/project/models` lists every model your project allows: chat, media, embedding, decision and prompt models. See [List the models your key can use](https://atptoken.ai/docs/models.md).
- **Three wire formats.** The official OpenAI, Anthropic, and Google GenAI SDKs work as is; you change the base URL, the key and the model id. Claude models use the Anthropic format, Gemini text models use the Gemini format, and other text models use the OpenAI format. Call a text model in the wrong one and you get a `422` that names the right one.
- **Automatic fallback.** A model can have several providers behind it, so the same model id keeps working when one provider has trouble. See [Provider routing](https://atptoken.ai/docs/provider-routing.md).
- **One bill.** Usage across every model and provider is metered in credits. See [How credits work](https://atptoken.ai/docs/credits.md).

## Three ways to integrate

| Approach | Best for |
|---|---|
| API | Full control, any language, no dependencies |
| SDKs | Type-safe calls with your existing OpenAI / Anthropic / Google SDK |
| Coding agents | Claude Code, Codex, and other agents that speak the wire format |

## Articles on AI cost and gateways

- [LLM cost optimization: 10 ways to lower enterprise AI spend](https://atptoken.ai/blog/enterprise-ai-cost-management-guide/)
- [LLM gateway comparison 2026](https://atptoken.ai/blog/ai-gateway-comparison-2026/)
- [Why LLM costs jump after launch](https://atptoken.ai/blog/why-ai-bills-explode-after-go-live/)

## Next steps

- [Quickstart](https://atptoken.ai/docs/quickstart.md) — Create a project key and send your first request in six steps.
- [How it works](https://atptoken.ai/docs/how-it-works.md) — Follow one request through auth, model access, routing, and metering.
- [Pricing](https://atptoken.ai/docs/pricing-model.md) — See how input and output tokens turn into credits, with no monthly fee.
