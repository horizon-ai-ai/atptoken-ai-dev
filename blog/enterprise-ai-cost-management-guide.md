# LLM cost optimization: 10 ways to lower enterprise AI spend

> Source: https://atptoken.ai/blog/enterprise-ai-cost-management-guide/
> Published: 2026-08-05 · By: Hung Chien (Technical Partnerships Manager)

Model choice and output length move the bill most: the same support reply costs a third as much on a smaller model, if quality holds. Ten ways to spend less, and a 30-day plan.

## TL;DR

- LLM cost management has four layers: price per request, one budget in credits, an owner for every key, and a cap per project.
- Model choice and output length matter most. Moving a support reply from claude-sonnet-4-6 to claude-haiku-4-5 cuts it from $0.010032 to $0.003344 at ATP prices, if quality holds.
- Project controls cap the cost of mistakes: a project allowed only gpt-5.6-luna ($1.20 output) can't call gpt-5.5 ($30 output), and a staging project allocated 5,000 credits stops near $50.

LLM cost optimization means spending less on language models for each useful output, without losing quality. It starts with cost management: until you can price a request, name the owner of every key and cap each project, you can't tell where a smaller model or a shorter answer will pay off.

All model rates are ATP prices from the model pages, as of October 2026.

| Layer | Practice to set up first | ATP doc |
|---|---|---|
| 1. Token economics | Price your top three request shapes per 1,000 requests | [How API pricing and billing work](https://atptoken.ai/docs/pricing-model) |
| 2. Credits | Fund one monthly budget in credits and split it by workspace | [How credits work](https://atptoken.ai/docs/credits) |
| 3. Ownership | One project and key per service per environment | [Managing API keys](https://atptoken.ai/docs/console-keys) |
| 4. Caps and review | Allocate a fixed budget per project and review usage weekly | [Set up a team with budget caps](https://atptoken.ai/docs/cb-budget-caps) |

## Layer 1: token economics

Price the three request shapes that make up most of your traffic, per 1,000 requests, before you argue about the monthly total.

A support reply with 1,284 input and 412 output tokens on claude-sonnet-4-6 ($3 / $15 per 1M) costs 1,284 × 3 ÷ 1,000,000 + 412 × 15 ÷ 1,000,000 = $0.010032, or $10.03 per 1,000 requests. At 300,000 replies a month that is $3,009.60. Once you have that number for each request shape, you can put a dollar value on every item below. The full method, with five models side by side, is in [how to calculate LLM token cost](https://atptoken.ai/blog/how-to-read-your-ai-bill).

## Layer 2: one budget in credits

Fund one monthly budget in credits and push it down the hierarchy, so finance reconciles one unit while engineering keeps model-level detail.

On ATP Token, 1 credit = $0.01. A $3,000 monthly budget is 300,000 credits, or three Scale top-ups of $1,000 each. Credits flow organization → workspace → project, and each level shows Available, Received, Allocated and Used. Pay-as-you-go credits don't expire, and top-ups are non-refundable, so fund for the month you are planning rather than the year.

## Layer 3: ownership through projects and keys

Create one project per service per environment, each with its own key.

Six services in staging and production means 12 projects and 12 keys. A key belongs to exactly one project and inherits its allowed models and credit balance, so the Usage page's breakdown by key reads directly as spend by owner. When a contractor leaves, revoking their project's key stops it immediately without touching the other 11 projects. The pattern is explained in [one project, one key](https://atptoken.ai/blog/one-project-one-key).

## Layer 4: caps and a weekly review

Give every project a fixed allocation, and look at usage once a week.

A project spends from what it was allocated. A staging project with 5,000 credits stops at about $50: when its balance runs out, calls return `402`. Charges settle after a request finishes, so the last requests can take it past its allocation; it's then flagged In debt and refuses requests until it gets more credits. A staging job left running all weekend then costs about $50.

For the review, ATP [request logs](https://atptoken.ai/docs/monitoring) keep 7 days of per-request rows (model, status, input and output tokens, request ID), so a weekly look catches anomalies while the detail still exists. Month-end reconciliation uses [billing events](https://atptoken.ai/docs/console-api-billing), the 90-day ledger that is the billing source of truth.

## 10 ways to lower LLM cost

The effects below use the support-reply example above (1,284 in / 412 out on claude-sonnet-4-6, $0.010032).

| # | What to do | Typical effect | Where to set it |
|---|---|---|---|
| 1 | Match the model to the task | claude-haiku-4-5 ($1 / $5) prices the same request at $0.003344, one third of claude-sonnet-4-6 | Model id in code; project allowed models |
| 2 | Cap output length | 412 → 250 output tokens saves $0.00243 per request (24%) | `max_tokens`, response format, prompt instructions |
| 3 | Set the reasoning budget | 1,500 thinking tokens add $0.0225 per request, since reasoning bills as output | Reasoning effort or thinking budget parameter |
| 4 | Trim context | A 20,000-token document on every turn costs $0.06 of input per turn; a 2,000-token retrieved excerpt costs $0.006 | Context assembly in your app |
| 5 | Use vendor prompt caching | Lowers the input cost of repeated prompt prefixes; rates and rules differ by vendor and model | The vendor's caching settings; cached-input prices are on each [model page](https://atptoken.ai/models) |
| 6 | Batch asynchronous jobs | Runs work asynchronously on batch terms set by each vendor | Vendor Batch API, for evals, backfills, nightly jobs |
| 7 | Allow only the models a project needs | Keeps a project built for gpt-5.6-luna ($1.20 output) from calling gpt-5.5 ($30 output), a 25× output rate | ATP project allowed models; other models return `403` |
| 8 | Fixed allocation per project | Staging allocated 5,000 credits stops near $50 | ATP Resources, allocation tree |
| 9 | Limit agent steps and retries | 10 steps resending 30,000 tokens = 300,000 input tokens = $0.90 per task; 5 steps = $0.45 | Agent framework configuration |
| 10 | Weekly review and idle-key cleanup | No fixed percentage; finds the top-spending key while 7-day request detail exists | Usage page by key; API keys page |

Items 1 to 4 and 9 apply to any provider. Items 5 and 6 are vendor pricing programs with their own rules, so price them per vendor. Items 7, 8 and 10 are controls you configure in the ATP console.

## Choosing models by task

Item 1 usually saves the most, and it needs an evaluation first. Run 50 to 100 real prompts from each workload through two or three candidates and compare quality before moving traffic.

| Workload | Candidates (ATP price, input / output per 1M) | Side-by-side page |
|---|---|---|
| High-volume classification, routing, tagging | qwen-3-7-flash $0.03 / $0.13 (prompts up to 32K tokens); [deepseek-v4-flash](https://atptoken.ai/models/deepseek-v4-flash/) $0.20 / $0.40 | [Qwen vs DeepSeek](https://atptoken.ai/compare/qwen-vs-deepseek/) |
| Support replies and internal assistants | claude-haiku-4-5 $1 / $5; gemini-3-5-flash $1.50 / $9; claude-sonnet-4-6 $3 / $15 | [Gemini vs GPT](https://atptoken.ai/compare/gemini-vs-gpt/) |
| Coding and long reasoning | [claude-opus-4-8](https://atptoken.ai/models/claude-opus-4-8/) $5 / $25; gpt-5.5 $5 / $30; deepseek-v4-pro $2.40 / $4.80 | [DeepSeek vs Claude](https://atptoken.ai/compare/deepseek-vs-claude/), [best LLM for coding](https://atptoken.ai/guides/best-llm-for-coding/) |

Token counts also differ between models. Anthropic notes the Claude 4.7+ tokenizer produces approximately 30% more tokens for the same text, so compare cost on your own prompts rather than on rate cards.

## Agents: measure cost per completed task

A coding or research agent sends many requests per job, and each step can resend the full context. Anthropic reports that Claude Code averages around $13 per developer per active day and $150 to $250 per developer per month, and that agent teams use approximately 7× more tokens than standard sessions in plan mode ([Claude Code costs](https://code.claude.com/docs/en/costs)).

Cost per request stays flat while cost per task climbs, so track both. Put agents in their own project with their own allocation, so a looping agent hits its own cap instead of draining production. For coding agents specifically, see [Claude Code cost for teams](https://atptoken.ai/blog/coding-agents-cost-control-checklist).

## 30-day rollout plan

- Week 1: list every key and vendor account in use, and the service behind each. Price the top three request shapes per 1,000 requests.
- Week 2: create the organization, workspaces and one project per service per environment. Move the three highest-spend services to project keys; with the OpenAI, Anthropic and Google GenAI SDKs, you change the base URL, key and model id.
- Week 3: allocate monthly credits per project, set allowed models, and move agents into separate projects. Apply items 1 to 4 to the most expensive workload.
- Week 4: close the month from billing events, compare Used against Allocated per project, and set next month's allocations from that.

## What to track, who owns it and how often to check it

| Metric | Owner | Cadence |
|---|---|---|
| Used vs allocated credits, per project | Platform and finance | Weekly |
| Cost per 1,000 requests, per request shape | Engineering | Weekly |
| Cost per completed agent task | Agent owners | Weekly |
| Share of `402` and `403` responses | Platform | Daily |
| Keys revoked or unused for 30 days | Security | Monthly |

## Put the four layers in place

1. In ATP Token, create a Team organization, then workspaces and projects in Resources.
2. For each project, choose its allowed models and allocate credits. In a team organization, keys spend the credits allocated by the organization, not anyone's personal credit balance.
3. Create one `atp-` key per project. The secret is shown once; the API keys page lists every key across workspaces and lets you revoke any of them.
4. Read the Usage page weekly by model and by key, and use request logs to drill into a spike within 7 days.

## Related reading

- [How to calculate LLM token cost](https://atptoken.ai/blog/how-to-read-your-ai-bill)
- [Why LLM costs jump after launch](https://atptoken.ai/blog/why-ai-bills-explode-after-go-live)
- [Token-based vs per-seat AI pricing](https://atptoken.ai/blog/from-seats-to-tokens-ai-budgeting)

## FAQ

### What is LLM cost optimization?

LLM cost optimization means paying less for each useful model output: choosing the right model per task, limiting input and output tokens, using vendor batch and caching prices where they apply, and capping spend per project so mistakes stay small.

### What is the fastest way to reduce LLM costs?

Start with model choice and output length. Output tokens cost 5× input on claude-sonnet-4-6 and 6× on gpt-5.5, and a smaller model in the same family can cost one third as much per token. Test quality on 50 to 100 real prompts before switching.

### How do you attribute AI costs to teams?

Give each service and environment its own project and key, then read usage by key. On ATP Token a key belongs to exactly one project, so usage by key is usage by owner.

### How do AI agents change cost management?

Agents send many requests per job, and each step can resend the full context. Track cost per completed task next to cost per request, and limit steps and retries in the agent configuration.

### Does batch processing reduce LLM cost?

It can, depending on the batch terms each vendor sets, so check those before you plan on it. Batch APIs run work asynchronously, so they work well for evaluations, backfills, and nightly jobs.

---

Tags: LLM cost optimization, AI cost management, ATP
