# Why a model in the catalog can still return 403

> Source: https://atptoken.ai/blog/model-catalog-vs-access-control/
> Published: 2026-08-28 · By: Hung Chien (Technical Partnerships Manager)

On ATP Token, a 403 means the model isn't on your project's allowlist, even though the platform offers it. See how to check access, design allowlists, and do the same on OpenAI and OpenRouter.

## TL;DR

- The catalog lists what the platform serves. On ATP Token, the project's allowed-model list decides what a key may call, and a model outside it gets 403 before any provider is contacted.
- On OpenAI, the equivalent is a per-project Model usage setting. On OpenRouter, it's a model allowlist inside a guardrail.
- Design allowlists per workload with named models and their prices, for example a support bot limited to claude-haiku-4-5 and gemini-3-5-flash.

A model catalog is the list of model ids a platform can serve, and model access control is the rule that decides which of those ids a given key may call. On ATP Token, the project's allowed-model list is checked on every request, and a model outside it gets a 403 before any provider is contacted.

## Four questions and where each one is answered

| Question | Where ATP Token answers it | When the answer is no |
|---|---|---|
| Is this key valid? | Authentication | 401 |
| Does this model exist on the platform? | [Model catalog](https://atptoken.ai/models) | The model isn't in the catalog |
| May this key's project call it? | The project's allowed models | 403, before any provider |
| Can the project pay for it? | The project's credit balance | 402 |

The order matters. The gateway authenticates the key, checks the model against the project's allowed list, routes to a provider, then meters tokens against the project balance ([how it works](https://atptoken.ai/docs/how-it-works)). A model can pass the second row and still fail the third.

## What GET /v1/models returns

The request uses your project key and the OpenAI-format base URL:

```
curl https://api.atptoken.ai/v1/models \
  -H "Authorization: Bearer $ATP_API_KEY"
```

The response is an OpenAI-style list. Each `id` is the exact string to put in the `model` field of a request:

```
{
  "object": "list",
  "data": [
    { "id": "deepseek-v4-flash", "object": "model", "created": 1700000000, "owned_by": "llm-gateway" },
    { "id": "gpt-5.4", "object": "model", "created": 1700000000, "owned_by": "llm-gateway" }
  ]
}
```

This list holds only the chat models served on the OpenAI endpoints ([model discovery docs](https://atptoken.ai/docs/models)). For every model your project allows, call `GET /v1/project/models`. Take ids from these two lists instead of copying names from a provider dashboard or a blog post.

## What a 403 means

A 403 from ATP Token means the key is valid and the model id is real, but the model isn't enabled for the key's project ([error codes](https://atptoken.ai/docs/errors)). The request stops at the authorization step and never reaches a provider. Like every response from ATP Token, it carries an `x-request-id` header.

A typical case: a developer sees `claude-opus-4-8` in the catalog and switches the support bot to it in a feature branch. The support bot's project allows only claude-haiku-4-5 and gemini-3-5-flash, so staging returns 403 on the first request. That's what the allowlist is for. At ATP prices, a 2,000-token prompt with a 300-token reply costs 1.75 credits on [claude-opus-4-8](https://atptoken.ai/models/claude-opus-4-8/) ($5 input and $25 output per million tokens). On [claude-haiku-4-5](https://atptoken.ai/models/claude-haiku-4-5/) ($1 and $5) it costs 0.35 credits, one-fifth as much.

Don't retry a 403, because it will fail the same way every time. Log it with the request ID and route it to the project owner, who either changes the model in code or asks an Admin to widen the list.

## How OpenAI and OpenRouter restrict models

| Platform | Where the model rule lives | Granularity |
|---|---|---|
| OpenAI API | Project settings, Limits, Model usage ([Help Center](https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform)) | Per project |
| OpenRouter | Model allowlist inside a guardrail ([guardrails](https://openrouter.ai/docs/guides/features/guardrails)) | Per member or per API key; when several guardrails apply, only models allowed by all of them are available |
| ATP Token | Allowed models on the project ([workspaces and projects](https://atptoken.ai/docs/resources)) | Per project, never per key; at least one model per project |

On OpenAI, the Model usage setting sits next to the project's monthly spend limit and notification threshold. On OpenRouter, the same guardrail can also hold a spending cap and a provider allowlist, and the strictest applicable rule wins. On ATP Token, the allowed list sits next to the project's credit allocation, and every key in the project inherits both.

## Designing allowlists: four project templates

| Project | Allowed models | ATP price per 1M tokens (input / output) | Allocation guidance |
|---|---|---|---|
| support-bot-prod | [claude-haiku-4-5](https://atptoken.ai/models/claude-haiku-4-5/), [gemini-3-5-flash](https://atptoken.ai/models/gemini-3-5-flash/) | $1 / $5; $1.5 / $9 | Sized from reply volume |
| coding-agent | [claude-sonnet-4-6](https://atptoken.ai/models/claude-sonnet-4-6/), [gpt-5.4](https://atptoken.ai/models/gpt-5.4/) | $3 / $15; $2.5 / $15 | Per team, reviewed weekly |
| batch-classification | [deepseek-v4-flash](https://atptoken.ai/models/deepseek-v4-flash/), qwen-3-7-flash | $0.2 / $0.4; $0.03 / $0.13 (prompts up to 32K) | Sized per job |
| research-sandbox | claude-opus-4-8, [gpt-5.5](https://atptoken.ai/models/gpt-5.5/) | $5 / $25; $5 / $30 | Small, fixed |

1. **Start with the lowest-priced model that passes your evaluation**, then add one alternative from a second vendor. The gateway already fails over between providers for the same model id ([provider routing](https://atptoken.ai/docs/provider-routing)); the second model is for when you want to switch models in code. For the Gemini or GPT choice, see [Gemini vs GPT](https://atptoken.ai/compare/gemini-vs-gpt/).
2. Give frontier models their own project with a small allocation. Research gets Opus and GPT-5.5 without the support bot being one config change away from them.
3. Treat widening a list as a change request. Managing resources is an Admin permission, and the Activity log records resource updates ([usage and logs](https://atptoken.ai/docs/monitoring)).
4. Pair every allowlist with a budget. An allowed model with an unlimited balance is still a surprise bill ([AI API spending limits compared](https://atptoken.ai/blog/ai-spending-caps-that-work)).

## Set an allowlist and check that it works

1. On the Resources page, create the project and choose its allowed models ([workspaces and projects](https://atptoken.ai/docs/resources)).
2. Allocate credits to the project, then issue a key from it ([managing API keys](https://atptoken.ai/docs/console-keys)).
3. Call `GET /v1/project/models` to copy exact ids into your configuration.
4. Send one test request per configured model from staging. A 200 confirms access; a 403 means the model is missing from the project's list; a 422 means the model is served on another endpoint, which the message names.
5. In request logs, filter by status to find any 403s after a deploy.

[Quickstart: list models and send a first request](https://atptoken.ai/docs/quickstart)

## Related reading

- [One project, one key](https://atptoken.ai/blog/one-project-one-key)
- [AI API spending limits compared](https://atptoken.ai/blog/ai-spending-caps-that-work)
- [LLM gateway comparison 2026](https://atptoken.ai/blog/ai-gateway-comparison-2026)

## FAQ

### Does GET /v1/models show every model my key can use?

No. It lists only the chat models served on the OpenAI endpoints. For every model the project allows, call GET /v1/project/models.

### Why do I get a 403 for a model that is in the catalog?

The model exists on the platform but isn't enabled for your key's project. ATP Token checks the project's allowed list after authenticating the key and rejects the request with 403 before contacting a provider. Use an allowed model, or ask a project Admin to add it.

### What is a model allowlist?

A model allowlist is the list of model ids a project, key or member is permitted to call. Requests for any other model are rejected by the platform, whatever the application code asks for.

### Can I restrict which models an OpenAI project can use?

Yes. In the OpenAI API platform, a project's Limits settings include Model usage, where you choose which models the project can use, next to the monthly spend limit and notification threshold.

### Is model access set per key or per project on ATP Token?

Per project. Every key in a project inherits the same allowed models, and each project must allow at least one model.

---

Tags: Model allowlist, LLM access control, AI gateway, ATP
