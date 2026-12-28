# OpenAI API or an OpenAI-compatible gateway: when to switch and what changes in your code

> Source: https://atptoken.ai/blog/openai-api-vs-enterprise-ai-gateway/
> Published: 2026-08-19 · By: Hung Chien (Technical Partnerships Manager)

If you only use OpenAI models, the OpenAI API is enough. Add a gateway when you use a second vendor or want one budget across vendors. OpenAI SDK code only needs a new base URL, key and model id.

## TL;DR

- An OpenAI-compatible API accepts OpenAI's request and response format, so the official OpenAI SDK works after you change the base URL and key.
- OpenAI's own platform already gives you projects, per-project spend limits and model restrictions. Those controls only cover OpenAI's models. A gateway is worth it once you add a second vendor or need one budget across vendors.
- On ATP Token, OpenAI SDK code needs a new base URL, an atp- project key and a model id from GET /v1/models. Claude and Gemini models are called with their own SDKs, using the same key.

An OpenAI-compatible API accepts the same requests and returns the same responses as OpenAI's API, so the official OpenAI SDK can call it after you change the base URL and the key. Whether to switch depends on how many vendors' models you use and whether they should share a budget.

## Short answer

Stay on the OpenAI API if one team uses only OpenAI models and OpenAI's project limits cover your budget rules.

Add an OpenAI-compatible gateway when one of these happens:

- You add a second vendor, for example Claude for coding or Gemini Flash for high-volume classification, and finance wants one bill and one set of limits.
- Several teams share one AI budget and each needs its own spending limit and model list across vendors.
- You want to compare several vendors' models on your own prompts without opening an account with each one.

## What OpenAI's platform already gives you

OpenAI has added most of the controls that used to justify a gateway for a single vendor:

- Projects to separate, for example, staging and production, with their own keys, rate limits and spend limits ([production best practices](https://developers.openai.com/api/docs/guides/production-best-practices)).
- Two kinds of spend control. Spend alerts send a notification and traffic continues. Hard spend limits make affected requests return 429 ([rate limits guide](https://developers.openai.com/api/docs/guides/rate-limits)).
- A per-project "Model usage" setting that restricts which models a project can call ([managing projects](https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform)).
- Usage tiers that cap monthly spend until you have paid enough, from $100 a month on Free to $200,000 on Grow.

If all your traffic is OpenAI, use these first.

## What OpenAI's controls don't cover

The limits above apply to OpenAI models only. Once a team adds Claude, it also has Anthropic's Console to manage, with its own workspaces, spend limits and keys ([Anthropic workspaces](https://platform.claude.com/docs/en/manage-claude/workspaces)). Add Gemini and there's a third console. You end up with:

- Three sets of keys to issue and revoke when someone leaves.
- Three budgets that can't see each other, so "the support bot may spend $3,000 a month across all vendors" can't be enforced anywhere.
- Three invoices in different formats at the end of the month.

A gateway puts one set of keys, limits and logs in front of all of them.

## The code change

For models served on ATP Token's OpenAI-format endpoints, such as GPT, DeepSeek and GLM, you keep the OpenAI SDK and change three values ([OpenAI SDK guide](https://atptoken.ai/docs/sdk-openai), [migrate from OpenAI](https://atptoken.ai/docs/cb-migrate-openai)):

```
import os

from openai import OpenAI

# Before: client = OpenAI(api_key="sk-...")
client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])

for model in ["gpt-5.4", "deepseek-v4-flash", "glm-5-2"]:
    r = client.chat.completions.create(
        model=model,
        stream=False,
        messages=[{"role": "user", "content": "Classify this ticket: 'Refund not received after 10 days'"}],
    )
    print(model, r.choices[0].message.content, r.usage.total_tokens)
```

What stays the same: the Chat Completions request body, the response body, streaming with `stream=True` ([OpenAI SSE](https://atptoken.ai/docs/sse-openai)) and tool definitions.

What changes:

- Send `stream` explicitly on every call, as `true` or `false`, instead of relying on the default.
- Model ids for the OpenAI SDK come from `GET /v1/models`. `GET /v1/project/models` lists every model the project may call, including those served in other formats ([model discovery](https://atptoken.ai/docs/models)). OpenAI models keep familiar names such as `gpt-5.4`; others use ids like `deepseek-v4-flash`.
- A model that isn't on the project's allowed list returns 403 before it reaches any provider.
- When the project's credits run out, requests return 402 ([errors](https://atptoken.ai/docs/errors)).
- ATP has five OpenAI-format endpoints. If your code calls other OpenAI endpoints, check the [API reference](https://atptoken.ai/docs/chat) before moving those calls.
  - `/v1/chat/completions`
  - `/v1/responses`
  - `/v1/embeddings`
  - `/v1/files`
  - `/v1/models`

Claude and Gemini models keep their own SDKs. Call Claude with the [Anthropic SDK](https://atptoken.ai/docs/sdk-anthropic) (`/v1/messages`) and Gemini text models with the [Google GenAI SDK](https://atptoken.ai/docs/sdk-google) (`generateContent`). Both use the base URL `https://api.atptoken.ai` and the same project key. A model sent to an endpoint that doesn't serve it, such as a Claude model on `/v1/chat/completions`, returns 422, and the message names the right endpoint.

## What one workload costs on six models

Take a classification service that handles 1 million requests a month, each with 1,000 input tokens and 300 output tokens. That's 1 billion input tokens and 300 million output tokens. At the prices on each model's page:

| Model | Input / output per 1M tokens | Monthly input | Monthly output | Monthly total |
|---|---|---|---|---|
| [gpt-5.5](https://atptoken.ai/models/gpt-5.5/) | $5 / $30 | $5,000 | $9,000 | $14,000 |
| [claude-sonnet-4-6](https://atptoken.ai/models/claude-sonnet-4-6/) | $3 / $15 | $3,000 | $4,500 | $7,500 |
| [gpt-5.4](https://atptoken.ai/models/gpt-5.4/) | $2.5 / $15 | $2,500 | $4,500 | $7,000 |
| [gemini-3-5-flash](https://atptoken.ai/models/gemini-3-5-flash/) | $1.5 / $9 | $1,500 | $2,700 | $4,200 |
| [claude-haiku-4-5](https://atptoken.ai/models/claude-haiku-4-5/) | $1 / $5 | $1,000 | $1,500 | $2,500 |
| [deepseek-v4-flash](https://atptoken.ai/models/deepseek-v4-flash/) | $0.2 / $0.4 | $200 | $120 | $320 |

Check quality before you switch on price: run a few hundred of your real tickets through the two or three lowest-priced candidates and see which ones pass. The side-by-side pages for [DeepSeek vs Claude](https://atptoken.ai/compare/deepseek-vs-claude/) and [Gemini vs GPT](https://atptoken.ai/compare/gemini-vs-gpt/) are a starting point.

## Migration checklist

1. List every place your code creates an OpenAI client and which endpoints it calls.
2. Create one ATP project per service and enable only the models that service needs ([workspaces and projects](https://atptoken.ai/docs/resources)).
3. Allocate credits to each project; it spends from that allocation and refuses requests once it is used up ([budget caps](https://atptoken.ai/docs/cb-budget-caps)).
4. Issue one key per project and store it in your secret manager ([managing keys](https://atptoken.ai/docs/console-keys)).
5. In staging, change the base URL, key and model id, and set `stream` on every call. Compare outputs and token counts in Request logs ([usage and logs](https://atptoken.ai/docs/monitoring)).
6. Move production one service at a time, then revoke the old OpenAI keys you no longer use.

If you don't have an ATP Token account yet, the [quickstart](https://atptoken.ai/docs/quickstart) covers signup, credits, and your first key.

## Related reading

- [LLM gateway comparison 2026](https://atptoken.ai/blog/ai-gateway-comparison-2026)
- [How to calculate LLM token cost](https://atptoken.ai/blog/how-to-read-your-ai-bill)
- [OpenRouter alternatives for teams](https://atptoken.ai/blog/openrouter-vs-enterprise-governance)

## FAQ

### What is an OpenAI-compatible API?

It is an API that accepts the same request and response format as OpenAI's, usually the Chat Completions endpoint. The official OpenAI SDK works against it once you change the base URL and API key.

### Can I call Claude or Gemini with the OpenAI SDK?

It depends on the gateway. On ATP Token, call Claude with the Anthropic SDK and Gemini text models with the Google GenAI SDK, both at https://api.atptoken.ai with the same project key. The OpenAI SDK works for the models listed by GET /v1/models. A model sent to an endpoint that doesn't serve it returns 422.

### Does OpenAI let me limit spend per project?

Yes. OpenAI projects can have spend alerts, which notify but let traffic continue, and hard spend limits, which make affected requests return 429. Projects can also restrict which models they use.

### What is the best OpenAI API alternative?

The usual alternatives are Anthropic's Claude, Google's Gemini and open-weight models such as DeepSeek or Qwen. To use several with one set of keys, limits and logs, call them through a gateway.

### Do I have to rewrite my code to use an OpenAI-compatible gateway?

Usually not for Chat Completions. You change the base URL, the key and the model id. Check any other OpenAI endpoints your code uses against the gateway's API reference first.

---

Tags: OpenAI-compatible API, OpenAI API, ATP
