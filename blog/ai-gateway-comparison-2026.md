# LLM gateway comparison 2026: OpenRouter, Vercel AI Gateway, LiteLLM, Portkey, Helicone and ATP Token

> Source: https://atptoken.ai/blog/ai-gateway-comparison-2026/
> Published: 2026-08-21 · By: Hung Chien (Technical Partnerships Manager)

Six LLM gateways compared by hosting, pricing model, and how spending limits work. Checked against vendor docs, October to December 2026.

## TL;DR

- An LLM gateway gives your applications one API for many models and handles keys, provider routing and failover, request logs and spend limits.
- As of 2026, most gateways have budgets and logs. They differ in where they run, how you pay, what a budget applies to, and whether the limit is hard or soft.
- Pick by constraint: self-hosting (LiteLLM, Portkey or Helicone open source), largest catalog (OpenRouter), Vercel-native (Vercel AI Gateway), prepaid per-project budgets with per-project model allowlists (ATP Token).

An LLM gateway sits between your application and model providers. Your code talks to one API for many models, and the gateway handles keys, routing and failover, request logs and spend limits. Most gateways now have budgets and logs, so compare where the gateway runs, how you pay, and what a budget applies to. Prices and features below come from each vendor's own documentation, as of October 2026 unless a later date is given.

## What an LLM gateway does

An LLM gateway handles these jobs, in the order a request reaches them:

1. One API for many models. Your code calls one base URL in a familiar format (usually OpenAI's) and switches between models served in that format by changing the `model` field.
2. Authentication and keys. The gateway issues its own keys and keeps provider credentials out of your apps.
3. Access rules. It decides whether this key may call this model.
4. Routing and failover. It picks a provider for the model and retries elsewhere if one fails.
5. Metering, logs and limits. It records tokens and cost per request and stops traffic when a budget is reached.

On ATP Token those stages map to status codes you can test: 401 for a bad key, 403 when the model isn't allowed for the project, 502 or 503 when providers fail, and 402 when the project's credits run out ([how it works](https://atptoken.ai/docs/how-it-works), [errors](https://atptoken.ai/docs/errors)).

## The six gateways at a glance

| | Runs where | You pay | Budgets attach to | At the limit | Model allowlist | API formats |
|---|---|---|---|---|---|---|
| [OpenRouter](https://openrouter.ai/pricing) | Hosted | Provider prices + 5.5% card fee on credit purchases (Standard) | API key, member, workspace | Rejected | Guardrails per member or key | OpenAI-compatible, Anthropic Messages |
| [Vercel AI Gateway](https://vercel.com/docs/ai-gateway/pricing) | Hosted | Provider list price, no token markup; payment fees may apply | Team, project, key, member | 402, soft cap | Team-wide model or provider restriction (paid add-on); per-request provider filter free | AI SDK, OpenAI Chat and Responses, Anthropic Messages |
| [LiteLLM](https://docs.litellm.ai/docs/proxy/budgets) | Self-hosted (open source) | Your provider bills + hosting; Enterprise license optional | Key, user, team, customer | Rejected | Access groups per key or team | OpenAI Chat and Responses, Anthropic Messages, Google generateContent |
| [Portkey](https://portkey.ai/docs/introduction/what-is-portkey) | Hosted; open-source or VPC options | Plans by monthly requests, from free Dev to custom Enterprise, plus your provider bills | API key, workspace (Enterprise, select Pro) | Key expires at the limit | Models switched on or off per workspace | OpenAI Chat and Responses, Anthropic Messages |
| [Helicone](https://docs.helicone.ai/gateway/overview) | Open source or hosted | See vendor | Not in public docs | Not in public docs | Not in public docs | OpenAI-compatible |
| [ATP Token](https://atptoken.ai/docs/how-it-works) | Hosted | Prepaid credits on a public price list, no platform fee; from $5 | Project, funded from workspace and organization | 402 when the balance is used up | Per project, checked before any provider (403) | OpenAI, Anthropic, Gemini |

"Not in public docs" means we didn't find the detail in the vendor's public documentation. Check with the vendor before you rely on it.

Side-by-side pages with sources: [ATP Token vs OpenRouter](https://atptoken.ai/compare/atp-token-vs-openrouter/), [ATP Token vs LiteLLM](https://atptoken.ai/compare/atp-token-vs-litellm/), [ATP Token vs Vercel AI Gateway](https://atptoken.ai/compare/atp-token-vs-vercel-ai-gateway/), [ATP Token vs Portkey](https://atptoken.ai/compare/atp-token-vs-portkey/).

## How to choose: six questions

### 1. Where does the gateway have to run?

If traffic can't pass through a third party, the shortlist is self-hosted: the LiteLLM proxy, Helicone's open-source gateway, or Portkey's open-source and VPC options. Everything else on this page is hosted.

### 2. How do you want to pay?

Hosted gateways charge in three ways:

- Provider price plus a fee on top-ups. OpenRouter: 5.5% on card purchases on Standard ($0.80 minimum), 8% on Business ([FAQ](https://openrouter.ai/docs/faq)).
- Provider list price, no token markup. Vercel AI Gateway; payment processing fees may apply ([pricing](https://vercel.com/docs/ai-gateway/pricing)).
- Prepaid credits on a public price list, no platform fee. ATP Token: 1 credit = $0.01, pay-as-you-go credits don't expire, top-ups from $5 ([credits](https://atptoken.ai/docs/credits)). Rates per model are in the [model price list](https://atptoken.ai/models/?view=table).

Self-hosted gateways charge no platform fee, but you pay the provider bills and spend engineering time running them.

### 3. What is a budget attached to, and is it a hard limit?

Gateways differ most on this question.

- OpenRouter: budgets in guardrails per member or key, resetting daily, weekly or monthly ([guardrails](https://openrouter.ai/docs/guides/features/guardrails)); workspace budgets, daily to lifetime, on every plan ([workspace budgets](https://openrouter.ai/docs/guides/features/workspaces/workspace-budgets), checked December 22, 2026).
- Vercel: team, project, key and member budgets. Vercel calls them a soft cap: the request that crosses the limit still completes, then requests get 402 ([budgets](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets)).
- LiteLLM: budgets per key, user, team or customer with reset durations like `30d`.
- ATP Token: credits are allocated down organization → workspace → project, and a project spends from its own allocation. There is no reset period; the project runs until its balance is used, then gets 402 until someone allocates more ([set up a team with budget caps](https://atptoken.ai/docs/cb-budget-caps)).

Use a budget that resets for "no more than $500 a month on this key." Use a prepaid allocation for "this product line has $5,000 for the quarter."

### 4. Which SDK formats do your apps already use?

Most gateways speak the OpenAI format. If some services use the Anthropic SDK (Claude Code does) or the Google GenAI SDK, check native support. OpenRouter, Vercel, LiteLLM and Portkey document Anthropic Messages, and LiteLLM also documents Google's generateContent. ATP Token accepts the OpenAI, Anthropic and Google GenAI SDKs unchanged; Claude models are called with the Anthropic SDK and Gemini text models with the Google GenAI SDK ([OpenAI SDK](https://atptoken.ai/docs/sdk-openai), [Anthropic SDK](https://atptoken.ai/docs/sdk-anthropic), [Google GenAI SDK](https://atptoken.ai/docs/sdk-google)).

### 5. Which models and modalities?

As of December 2026, OpenRouter's pricing page lists 700+ models from 100+ providers. ATP Token lists 145 on its [models page](https://atptoken.ai/models/), including video models such as [Seedance 2.0](https://atptoken.ai/models/seedance-2-0/) and [Kling V3 Pro](https://atptoken.ai/models/kling-v3-pro/) and image models such as [Nano Banana Pro](https://atptoken.ai/models/nano-banana-pro/) ([media models](https://atptoken.ai/docs/media)). If you only need a handful of frontier LLMs, catalog size matters less than the other questions.

### 6. What do the logs keep, and for how long?

ATP Token keeps request logs for 7 days for debugging. Billing events are the billing record ([request logs API](https://atptoken.ai/docs/console-api-logs)). If you review spend monthly, export the logs or summarize them weekly.

## Each gateway in more detail

### OpenRouter

- Best for: the widest hosted catalog and fast model evaluation.
- Controls: organizations, workspaces, guardrails with budgets, model and provider allowlists, ZDR rules; per-key credit limits on all plans.
- Watch out for: the fee on credit purchases, possible credit expiry after one year, and paying by invoice or purchase order only on Enterprise. Full breakdown in [OpenRouter alternatives for teams](https://atptoken.ai/blog/openrouter-vs-enterprise-governance).

### Vercel AI Gateway

- Best for: teams on Vercel, or anyone wanting a hosted gateway priced at provider list price.
- Controls: four budget scopes, spend alerts at 50/75/100%, request logs, provider and model fallbacks.
- Watch out for: soft-cap budgets; spend on your own provider keys isn't counted against budgets; some controls are paid add-ons.

### LiteLLM

- Best for: platform teams who want full control and already run infrastructure.
- Controls: virtual keys, budgets at several levels, access groups for models.
- Watch out for: you operate it. Per-model budgets at user and key level need an Enterprise license.

### Portkey

- Best for: teams that want a gateway with observability and guardrails in one product.
- Controls: budgets per API key and per workspace, in dollars or tokens, with periodic resets, on Enterprise and select Pro plans ([budget limits](https://portkey.ai/docs/product/ai-gateway/virtual-keys/budget-limits)).
- Watch out for: Portkey now presents itself as Prisma AIRS AI Gateway ([Portkey docs](https://portkey.ai/docs/introduction/what-is-portkey)), and its pricing page redirects to Palo Alto Networks sales. Logs are kept for 3 days on Dev, 30 days on Pro and a custom period on Enterprise (checked December 22, 2026).

### Helicone

- Best for: observability-first teams; the gateway is open source.
- Controls: request logging with tokens and cost, routing, fallbacks, caching across 100+ models.
- Watch out for: Mintlify announced in March 2026 that it is acquiring Helicone and that Helicone will run in maintenance mode, with security updates, bug fixes and new models continuing ([Mintlify](https://www.mintlify.com/blog/mintlify-acquires-helicone)). Check budget and access-control features against your requirements; we didn't find them in the gateway overview.

### ATP Token

- Best for: companies where several teams share one AI budget and each project should have a funded allocation and a reviewed model list.
- Controls: organization → workspace → project hierarchy, project-scoped keys, per-project allowed models, credit allocation as the spending cap, per-request logs, owner/admin/member roles ([team and roles](https://atptoken.ai/docs/team)).
- Watch out for: a smaller catalog than OpenRouter; credits are non-refundable; request logs are kept 7 days.

## Running two gateways

Some teams run two: a large-catalog gateway for research and evaluation, and one with budgets and access controls set up for production. If you do, keep production keys out of the research account, and give each production service its own key and budget. See [one project, one key](https://atptoken.ai/blog/one-project-one-key).

## Run your own comparison on ATP Token

1. Create a project ([quickstart](https://atptoken.ai/docs/quickstart)) and enable two or three models you want to compare, for example [claude-sonnet-4-6](https://atptoken.ai/models/claude-sonnet-4-6/), [gemini-3-5-flash](https://atptoken.ai/models/gemini-3-5-flash/) and [deepseek-v4-flash](https://atptoken.ai/models/deepseek-v4-flash/).
2. Allocate a small amount of credits, say 500 ($5), as the cap for the test.
3. Run the same prompts against each model, using the SDK it is served on: the Anthropic SDK for Claude, the Google GenAI SDK for Gemini and the OpenAI SDK for DeepSeek. All three work with the same project key.
4. Compare tokens and credits per request in Request logs ([usage and logs](https://atptoken.ai/docs/monitoring)). For a side-by-side page, see [Gemini vs GPT](https://atptoken.ai/compare/gemini-vs-gpt/).

## Related reading

- [ATP Token vs Cloudflare AI Gateway](https://atptoken.ai/compare/atp-token-vs-cloudflare-ai-gateway/)
- [ATP Token vs Kong AI Gateway](https://atptoken.ai/compare/atp-token-vs-kong-ai-gateway/)
- [OpenRouter alternatives for teams](https://atptoken.ai/blog/openrouter-vs-enterprise-governance)
- [OpenAI API or an OpenAI-compatible gateway](https://atptoken.ai/blog/openai-api-vs-enterprise-ai-gateway)
- [AI API spending limits compared](https://atptoken.ai/blog/ai-spending-caps-that-work)

## FAQ

### What is an LLM gateway?

An LLM gateway is a service between your application and model providers that exposes one API for many models. Depending on the product it also handles authentication, provider routing and failover, request logging, spend limits and model access rules.

### What is the best LLM gateway?

It depends on your main constraint: LiteLLM, or the open-source versions of Portkey or Helicone, if you must self-host; OpenRouter for the largest hosted catalog; Vercel AI Gateway for apps on Vercel; and ATP Token for prepaid budgets and model allowlists per project.

### Is an LLM gateway the same as an LLM proxy?

Mostly. A proxy forwards requests to providers through one consistent API. Gateway is the broader term, for a proxy that also enforces keys, budgets, and model access, and logs each request.

### Is LiteLLM free?

The LiteLLM proxy is open source and free to self-host; you pay your providers and your hosting costs. Some features, such as per-model budgets at the user and key level, require an Enterprise license.

### Do I still need provider accounts if I use a gateway?

With a self-hosted gateway, yes, because it calls providers with your keys. Hosted gateways such as OpenRouter, Vercel AI Gateway and ATP Token can bill model usage themselves, and some also accept your own provider keys.

---

Tags: LLM gateway, AI gateway, ATP
