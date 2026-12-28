# Token-based vs per-seat AI pricing: the math for a 40-person team

> Source: https://atptoken.ai/blog/from-seats-to-tokens-ai-budgeting/
> Published: 2026-09-04 · By: Hung Chien (Technical Partnerships Manager)

At an illustrative $25 a seat, 40 people cost $1,000 a month. The same usage billed by token comes to $586.15, though each heavy user would cost more than a seat. With a budget worksheet.

## TL;DR

- Token-based pricing charges per input and output token at a per-model rate, so cost follows usage rather than headcount. Per-seat pricing charges a flat fee per named user whether they use it daily or twice a month.
- In a 40-person example, seats at an illustrative $25 each cost $1,000 a month. The same team's chat usage at claude-sonnet-4-6 rates comes to $586.15: 8 heavy users each cost more than a seat, and the other 32 each cost far less.
- Budget tokens per project: estimate requests × tokens × rate, add a buffer, allocate credits per project, and charge back used credits at the end of the month.

With token-based pricing you pay for the tokens a model reads and writes, at a rate per million tokens set for each model, instead of a fixed fee per user. Which one costs less depends on how usage is spread across the team. In the 40-person example below, light users cost under $1 a month on tokens, while heavy users cost more than twice the price of a $25 seat.

| | Per-seat subscription | Token-based (API) |
|---|---|---|
| You pay for | Named users per month | Input and output tokens per request |
| Cost driver | Headcount | Requests × tokens × model rate |
| Light or idle users | Full seat price each | Close to zero |
| Heavy users | Same seat price | Can exceed a seat |
| How you cap it | Number of seats | Budget per project or key |

## Three AI pricing models finance teams will see

- Per seat: a flat monthly fee per named user, whether they use it daily or twice a month. The examples below use an illustrative $25 per seat per month.
- Seat plus usage: a seat fee plus usage billed at API rates, so the usage part scales with model and task.
- Token-based: API access charged per token at a rate set per model. On the ATP Token public price list, [claude-sonnet-4-6](https://atptoken.ai/models/claude-sonnet-4-6/) is $3 per 1M input tokens and $15 per 1M output tokens.

Many companies mix the two: seats for people who chat with a model all day, and token billing for the applications, automations, and agents that call models from code.

## Worked comparison: a 40-person team

Assumptions for one month with 21 workdays, all requests on claude-sonnet-4-6 at $3 / $15:

- A standard request is 3,000 input and 600 output tokens: 3,000 × $3 ÷ 1M + 600 × $15 ÷ 1M = $0.009 + $0.009 = $0.018.
- A long-document request is 20,000 input and 600 output tokens: $0.06 + $0.009 = $0.069.

| User group | People | Requests per workday | Cost per request | Token cost per person per month | Group total |
|---|---|---|---|---|---|
| Heavy, long documents | 8 | 40 | $0.069 | $57.96 | $463.68 |
| Regular | 20 | 15 | $0.018 | $5.67 | $113.40 |
| Light | 12 | 2 | $0.018 | $0.756 | $9.07 |
| Total | 40 | | | | $586.15 |

The same 40 people on $25 seats cost 40 × $25 = $1,000 a month.

What finance should take from this table:

1. Break-even is per person. At $0.018 per request, a user matches a $25 seat at $25 ÷ $0.018 = 1,389 requests a month, about 66 per workday. At $0.069 per request it's about 362 a month, or 17 per workday.
2. The heavy group costs $57.96 per person on tokens, more than twice a $25 seat. The light group costs under $1 per person.
3. The comparison prices model usage only. A seat includes the vendor's chat apps and features; token usage needs an internal tool or integration to call the API, which has its own cost.

Coding agents cost far more. Anthropic reports Claude Code averages around $13 per developer per active day and $150 to $250 per developer per month ([Claude Code costs](https://code.claude.com/docs/en/costs)), several times the chat usage above. Budget for coding agents as a separate line item.

## A chargeback model with credits per project

Seat chargeback is simple: seats × price per department. Token chargeback needs one more step, because spend lands on workloads rather than on people. This setup holds up at the month-end close:

- Each workload is a project with its own key, grouped into a workspace per department.
- Finance funds the organization, and each project gets a monthly allocation in credits (1 credit = $0.01).
- Each cost center is charged for credits used, not credits allocated.

Example month, using the allocations from the worksheet in the next section:

| Workspace | Project | Allocated credits | Used credits | % used | Chargeback |
|---|---|---|---|---|---|
| Support | support-bot-prod | 145,000 | 118,240 | 81.5% | $1,182.40 |
| Support | ticket-triage | 1,500 | 1,105 | 73.7% | $11.05 |
| Sales | proposal-drafts | 27,000 | 26,880 | 99.6% | $268.80 |
| Engineering | code-review-bot | 49,000 | 37,615 | 76.8% | $376.15 |
| All staff | team-assistant | 70,500 | 61,020 | 86.6% | $610.20 |
| Total | | 293,000 | 244,860 | 83.6% | $2,448.60 |

By department: Support $1,193.45, Sales $268.80, Engineering $376.15, All staff $610.20. The 48,140 unspent credits stay in the project balances, since pay-as-you-go credits don't expire, so next month's allocation can be smaller. Proposal-drafts used 99.6% of its allocation, so ask its owner whether volume grew before you raise the allocation.

## Monthly AI budgeting worksheet

Fill one row per workload. Take the request count and average tokens from one full week of request logs, then multiply the request count by 4.33 to get a month.

| Project | Model | Requests / month | Avg input / output tokens | Cost per request | Monthly cost | With 20% buffer | Credits |
|---|---|---|---|---|---|---|---|
| support-bot-prod | claude-sonnet-4-6 | 120,000 | 1,284 / 412 | $0.010032 | $1,203.84 | $1,444.61 | 144,461 |
| ticket-triage | [qwen-3-7-flash](https://atptoken.ai/models/qwen-3-7-flash/) | 400,000 | 800 / 50 | $0.0000305 | $12.20 | $14.64 | 1,464 |
| proposal-drafts | [gpt-5.5](https://atptoken.ai/models/gpt-5.5/) | 3,000 | 6,000 / 1,500 | $0.075 | $225.00 | $270.00 | 27,000 |
| code-review-bot | claude-sonnet-4-6 | 8,000 | 12,000 / 1,000 | $0.051 | $408.00 | $489.60 | 48,960 |
| team-assistant (long docs) | claude-sonnet-4-6 | 6,720 | 20,000 / 600 | $0.069 | $463.68 | $556.42 | 55,642 |
| team-assistant (standard) | claude-sonnet-4-6 | 6,804 | 3,000 / 600 | $0.018 | $122.47 | $146.97 | 14,697 |
| Total | | | | | $2,435.19 | $2,922.24 | 292,224 |

Rounded up per project, the allocations are 145,000, 1,500, 27,000, 49,000 and 70,500 credits, 293,000 in total. Three Scale top-ups of $1,000 (100,000 credits each) fund 300,000 credits and leave 7,000 unallocated at the organization level as a reserve. Rates come from each model's page; qwen-3-7-flash uses its rate for prompts up to 32K tokens.

## What throws off a token budget

- A model switch. Moving proposal-drafts from gpt-5.5 to claude-sonnet-4-6 changes its cost per request from $0.075 to $0.0405, with no change in volume. [Compare models side by side](https://atptoken.ai/models/compare/) before and after.
- Context growth. If support-bot prompts grow from 1,284 to 4,000 input tokens, cost per reply rises from $0.010032 to $0.01818.
- Reasoning tokens. OpenAI and Anthropic bill reasoning tokens as output, so turning on extended thinking can multiply output cost without a visible change in answers.
- Agents. Each step resends context; Anthropic reports agent teams use approximately 7× more tokens than standard sessions in plan mode.

A weekly look at used against allocated catches all four before month-end. [How to calculate LLM token cost](https://atptoken.ai/blog/how-to-read-your-ai-bill) explains how to read the numbers.

## Set up a monthly chargeback

1. In ATP Token, create a Team organization with one workspace per department and one project per workload ([set up your organization](https://atptoken.ai/docs/console-setup)).
2. Top up through the Billing page (minimum $5; packages of $5, $50, $200, and $1,000). Top-ups credit your personal account; allocate from there to the organization in Resources, then to workspaces and projects ([top up & wallet](https://atptoken.ai/docs/topup)). Top-ups are non-refundable.
3. Set each project's allowed models and create its `atp-` key, so spend by key equals spend by project.
4. Each week, compare Allocated and Used in the allocation tree on the Usage page ([tracking spend](https://atptoken.ai/docs/spend)).
5. At the end of the month, use billing events to close the books, and charge each cost center for used credits ([how credits work](https://atptoken.ai/docs/credits)).

Before you fill in next month's worksheet, check each model's current rate in the [model price list](https://atptoken.ai/models/?view=table).

## Related reading

- [LLM cost optimization: 10 ways to lower enterprise AI spend](https://atptoken.ai/blog/enterprise-ai-cost-management-guide)
- [AI API spending limits compared](https://atptoken.ai/blog/ai-spending-caps-that-work)
- [What is the agent tax?](https://atptoken.ai/blog/what-is-the-agent-tax)

## FAQ

### What is token-based pricing?

Token-based pricing charges for the tokens a model reads (input) and writes (output), each at a rate per million tokens that differs by model. A request with 1,284 input and 412 output tokens on claude-sonnet-4-6 at $3 / $15 costs $0.010032.

### Does token-based pricing cost less than per-seat pricing?

It costs less for light users and more for heavy ones. In a worked example at $0.018 per request, a user breaks even with a $25 seat at about 1,389 requests a month, roughly 66 per workday. With long documents in every prompt, break-even drops to about 17 requests per workday.

### What are the main AI pricing models?

Three: per-seat subscriptions (for example Claude Team), seat plus usage (Claude Enterprise lists a seat price plus usage at API rates), and pure token-based API billing. Many companies run more than one at the same time.

### How do you charge back AI costs to departments?

Give each department's workloads their own projects, allocate credits per project, and charge each cost center for the credits it used, not the credits it was allocated. On ATP Token, 1 credit = $0.01.

### How do you budget for token-based AI usage?

For each workload, multiply requests per month by average tokens per request and the model's rates, add a buffer such as 20%, and convert to credits. Review used against allocated weekly and adjust next month's allocation.

---

Tags: Token based pricing, AI budgeting, ATP
