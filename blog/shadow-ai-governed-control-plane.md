# What is shadow AI? Five examples, the risks and what to do about it

> Source: https://atptoken.ai/blog/shadow-ai-governed-control-plane/
> Published: 2026-09-02 · By: Hung Chien (Technical Partnerships Manager)

Shadow AI is any AI tool, account, or API key employees use without IT approval. One in five organizations in IBM's 2025 study reported a breach due to it. How to find it and what to offer instead.

## TL;DR

- Shadow AI is the use of AI tools, accounts or API keys without approval or oversight from IT. In IBM's 2025 breach study, one in five organizations reported a breach due to shadow AI.
- The common forms are personal chatbot accounts, personal API keys on company cards, unreviewed SaaS AI features, browser extensions and unsanctioned coding agents. Expense reports, SSO logs, DNS logs and secret scanning find most of them.
- Bans just move the usage somewhere you can't see. Offer an approved path that's faster: a project key in minutes, a model allowlist, a small sandbox budget and per-request logs.

Shadow AI is the use of AI tools or applications by employees without the approval or oversight of the IT department, in [IBM's definition](https://www.ibm.com/think/topics/shadow-ai). Examples include a personal ChatGPT account with a customer contract pasted in and a personal API key running a nightly job on a company card. Banning it usually just moves the usage out of your logs. Finding it and offering an approved path that is as quick to start works better.

## Shadow AI at a glance

| Form | What leaves the company | Who pays | Where you first see it |
|---|---|---|---|
| Personal chatbot account | Pasted text and uploaded files | Employee, or expensed | DNS logs, browser telemetry |
| Personal API key in a script | Whatever the script sends | Company card, expensed | Expense reports |
| SaaS AI feature turned on without review | Data already in that SaaS tool | Bundled into the SaaS bill | Vendor admin settings, renewal |
| AI browser extension | Page content it can read | Often free | Endpoint inventory, OAuth consents |
| Unsanctioned coding agent | Source code and secrets in context | Personal key or subscription | Secret scanning, egress logs |

Shadow AI is a subset of shadow IT. The difference is that every prompt is a data transfer, and API usage is billed per token, so one unreviewed script can create both a data problem and a cost problem in the same week.

## How common shadow AI is: IBM and Verizon data

[IBM's 2025 Cost of a Data Breach report](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls) (published July 2025) found:

- One in five organizations reported a breach due to shadow AI.
- Organizations with high levels of shadow AI saw breach costs an average of $670,000 higher than those with low or no shadow AI.
- 13% reported breaches of AI models or applications, and 97% of those organizations lacked proper AI access controls.
- Only 37% have policies to manage AI or detect shadow AI.

The [Verizon 2026 Data Breach Investigations Report executive summary](https://www.verizon.com/business/resources/executivebriefs/2026-dbir-executive-summary.pdf) adds numbers on how many employees use AI and which accounts they use. 45% of employees are now regular users of AI on their corporate devices, up from 15% the year before, and 67% of users access AI services with non-corporate accounts on corporate devices.

The 67% figure matters for offboarding. A personal account is outside your identity provider, so disabling the employee's SSO login doesn't close it.

## Five shadow AI examples

### 1. Personal ChatGPT or Claude accounts with company data

A finance analyst pastes a draft board memo into a personal chatbot account to tighten the wording. The data is now processed under the terms of whatever plan that person signed up for, and nobody in security knows it happened.

### 2. A personal API key in a script, paid with a company card

A sales-ops analyst writes a script that summarizes 2,000 call transcripts every night with GPT-5.5. At 6,000 input and 800 output tokens per transcript, that's 12M input tokens ($60) and 1.6M output tokens ($48) at $5 / $30 per 1M tokens, the [gpt-5.5](https://atptoken.ai/models/gpt-5.5/) rate on the ATP Token public price list. That comes to about $108 a night, roughly $3,240 over a 30-day month, expensed as "software" with no cap.

### 3. AI features switched on inside approved SaaS

The CRM or the help desk ships an AI assistant, and a workspace admin turns it on. The vendor was reviewed years ago for storage, and the new feature sends that same data to a model provider under terms nobody re-read.

### 4. A browser extension

An "AI summarize this page" extension needs permission to read every page the employee opens, including the internal admin panel and the HR system. It is free, so it never shows up in procurement.

### 5. An unsanctioned coding agent

A contractor runs a coding agent against the company monorepo with a personal key. The agent reads `.env` files into its context and keeps working after the contract ends, because the key belongs to the contractor.

## Shadow AI risks

### Data

Prompts and uploaded files leave the company without classification. The retention and training terms that apply are those of the employee's own plan, which legal has not reviewed.

### Spend

Per-token billing on a personal card has no cap and no owner. Finance sees it as a stream of small reimbursements, and the total only appears when someone adds up a quarter of expense reports.

### Offboarding

Keys and accounts tied to a person keep working after that person leaves. If an offboarded contractor used a personal key, only the contractor can revoke it.

### Audit

When a customer security questionnaire asks which AI providers process their data, you need a vendor list and request records. Shadow usage leaves no record to point to.

## How to detect shadow AI

Most companies already have these four sources, and they work for any AI provider.

1. Expense reports and card statements. Search merchant names of AI providers and AI SaaS tools for the last 12 months. Small recurring charges from the same employee usually mean a personal API key in production use.
2. SSO and OAuth consent logs. List third-party apps users have granted access to through "Sign in with" flows, and filter for AI tools and extensions that aren't in your approved catalog.
3. Egress and DNS logs. Look up requests to AI provider API domains from servers and CI runners that aren't supposed to call them, and from laptops at volumes that suggest scripted use.
4. Secret scanning. Run your secret scanner over repositories, CI variables and notebooks for AI provider key patterns. Every hit is both a leak to rotate and a usage path to migrate.

Use the results as a migration list. If people are punished for what a scan finds, the next scan finds less while the usage stays where it was.

## What to offer instead of shadow AI

Getting started with shadow AI takes about five minutes: sign up, add a card, copy a key. The approved path has to be about as quick, or people won't switch. It needs:

- A project key issued in minutes, without a procurement ticket for each new model.
- A model allowlist per project, so access is decided once and enforced on every call.
- A small sandbox budget, so a runaway script can't turn into a surprise bill.
- Per-request logs that show which project and key made each call, and which model it used.

## Move a shadow script to an approved key in six steps

ATP Token gives each team a project key that reaches 100+ models through the OpenAI, Anthropic and Gemini SDKs, with the controls above enforced at the gateway.

### Step 1: Create a Team organization and a sandbox workspace

Create a Team organization so you can invite people and assign roles, then add a workspace for experiments next to your production workspace. See [Set up your organization](https://atptoken.ai/docs/console-setup).

### Step 2: Create a project per team and pick its allowed models

In Resources, create a project and choose its allowed models (at least one). A call to any other model is rejected with `403` before it reaches a provider, as described in [How it works](https://atptoken.ai/docs/how-it-works). People who want to compare models first can try them in the console Studio before writing code.

### Step 3: Allocate a small budget

Allocate, for example, 2,000 credits ($20, since 1 credit = $0.01) to the sandbox project. The project spends from that allocation; when the balance is exhausted, requests return `402`. Charges settle after a request finishes, so the last requests can take it past the allocation. [Set up a team with budget caps](https://atptoken.ai/docs/cb-budget-caps) walks through it, and [AI API spending limits compared](https://atptoken.ai/blog/ai-spending-caps-that-work) covers how to size the budget.

### Step 4: Issue a key and swap it into the shadow script

Keys start with `atp-` and are shown once. For the transcript script in example 2, the change is the base URL and the key:

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.atptoken.ai/v1",
    api_key=os.environ["ATP_API_KEY"],  # project key
)
```

For the coding agent in example 5, point Claude Code at the gateway with environment variables, as in [Run Claude Code on ATP](https://atptoken.ai/docs/cb-claude-code):

```bash
export ANTHROPIC_BASE_URL="https://api.atptoken.ai"
export ANTHROPIC_AUTH_TOKEN="atp-..."
export ANTHROPIC_API_KEY=""
export ANTHROPIC_MODEL="claude-sonnet-4-6"
```

The model id must be on the project's allowed list, for example [Claude Sonnet 4.6](https://atptoken.ai/models/claude-sonnet-4-6/).

### Step 5: Add people with the right role

Invite teammates as Members at the workspace or project level so they can use the budget without moving it; Admins manage keys and allocation. See [Team & roles](https://atptoken.ai/docs/team).

### Step 6: Review usage and revoke on offboarding

The Usage page breaks credits and tokens down by model and by key. Request logs show each call with time, scope, model, status, request ID and token counts, kept for 7 days as a debugging view. The Activity log records sign-ins, invites and quota changes ([Usage & logs](https://atptoken.ai/docs/monitoring)). When someone leaves, revoke their project keys on the API keys page: revoked keys stop working immediately and stay in the roster for audit ([Managing API keys](https://atptoken.ai/docs/console-keys)).

ATP only sees traffic that goes through it. The detection steps above still apply to chatbot accounts, extensions and SaaS features; what changes is that the scripts and agents you find have somewhere approved to move to.

## Related reading

- [One project, one key](https://atptoken.ai/blog/one-project-one-key)
- [Why a model in the catalog can still return 403](https://atptoken.ai/blog/model-catalog-vs-access-control)
- [AI governance checklist](https://atptoken.ai/blog/ai-governance-checklist)

## FAQ

### What is shadow AI?

Shadow AI is the use of AI tools, applications, accounts or API keys by employees without the approval or oversight of the IT department. Typical cases are personal ChatGPT or Claude accounts used with company data and personal API keys running inside company scripts.

### What are examples of shadow AI?

Common examples are a personal chatbot account used to summarize customer documents, a personal API key in a script paid with a company card, an AI feature switched on inside an approved SaaS tool without review, an AI browser extension, and a coding agent installed outside the approved toolset.

### What are the risks of shadow AI?

The main risks are company data processed under terms nobody reviewed, spend that sits on personal cards with no cap, access that survives offboarding, and no record to show an auditor. IBM's 2025 Cost of a Data Breach report found high levels of shadow AI added an average of $670,000 to breach costs.

### How do you detect shadow AI?

Start with four sources you already have: expense reports and card statements, SSO and OAuth consent logs, egress and DNS logs for AI provider domains, and secret scanning across repositories and CI variables.

### Does banning AI tools stop shadow AI?

Usually not. People move the work to personal devices and accounts, which removes it from your logs. What reduces shadow AI is an approved path that is as quick to start as the personal one and has budgets and logging built in.

---

Tags: Shadow AI, AI governance, ATP
