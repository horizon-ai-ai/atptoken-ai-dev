# Console API: usage, billing and resources

> Source: https://atptoken.ai/docs/console-api/

Everything you can see in the ATP Token web console is also available as a REST API at `https://admin.atptoken.ai/api`. That includes real-time balances, monthly usage per model, billing events, the model catalog, and your org/workspace/project tree. Use it to pull reports, reconcile usage, or watch a balance and switch models while you are signed in.

The full specification, always in sync with the API, is a live Swagger UI at [admin.atptoken.ai/api/docs](https://admin.atptoken.ai/api/docs), where you can try every endpoint on the pages that follow. A static copy that agents can read, with operation IDs and typed parameters for function-calling tools, is published at [/openapi.json](https://atptoken.ai/openapi.json).

## Authentication

> **Do not mix up the two credentials**
>
> Your **`atp-` API key** works only on the data plane: chat, media and embeddings on `api.atptoken.ai`. The Console API uses a **session token that belongs to a signed-in person**. Sending an `atp-` key to any Console API endpoint returns `401`.

### A person has to sign in

`POST /api/users/login` requires a human-verification answer in its body, and only a browser can produce one. There is no API key, no service account and no machine sign-in for the Console API: every call on these pages is made with the session token of a person who signed in at [atptoken.ai](https://atptoken.ai).

Signing in with the Google or GitHub button skips this check. Connecting Google or GitHub to an account for the first time requires it.

After you sign in with a browser, the console keeps that session token in `localStorage` under `atp_token`. It is the `$TOKEN` in the examples below. The token is a Bearer token valid for roughly **2 hours**, and `POST /api/users/logout` ends it early.

### What you can't automate

Once the token expires, a person has to sign in again; a script can't renew it. Use the Console API for work you do while signed in, such as pulling a report, reconciling usage or tracing a failed request. Don't build an unattended service on it.

To limit spending without a session, allocate credits instead of polling the balance: a project spends from the credits allocated to it, and the Gateway refuses new requests once they are used up. See [Set up a team with budget caps](https://atptoken.ai/docs/cb-budget-caps.md).

## Poll the balance and switch models

The most common integration watches the real-time project balance and switches to a model with a lower rate when it crosses a threshold. It runs only until the session token expires.

```bash
# $TOKEN is one signed-in person's session token (see Authentication)

# 1) Real-time project balance (Redis-backed, reflects every request instantly)
curl -sS "https://admin.atptoken.ai/api/quota/balance?org_id=<org>&workspace_id=<ws>&project_id=<proj>" \
  -H "Authorization: Bearer $TOKEN"

# 2) Current-month usage per model
curl -sS "https://admin.atptoken.ai/api/billing/summary?org_id=<org>" \
  -H "Authorization: Bearer $TOKEN"
```

## Find your IDs

Most endpoints take `org_id` / `workspace_id` / `project_id` query parameters. List them with:

```bash
curl -sS "https://admin.atptoken.ai/api/orgs" -H "Authorization: Bearer $TOKEN"
curl -sS "https://admin.atptoken.ai/api/workspaces?org=<org_id>" -H "Authorization: Bearer $TOKEN"
curl -sS "https://admin.atptoken.ai/api/projects?workspace=<workspace_id>" -H "Authorization: Bearer $TOKEN"
```

## Endpoint groups

- [Usage & balance](https://atptoken.ai/docs/console-api-usage.md): real-time balance, monthly usage, per-key usage, trends, wallet
- [Billing & top-ups](https://atptoken.ai/docs/console-api-billing.md): billing events, top-up records, checkout, credit adjustments
- [Model catalog](https://atptoken.ai/docs/console-api-models.md): platform-wide model lists per modality (chat / image / video / audio / embedding / decision / prompt)
- [Resources & members](https://atptoken.ai/docs/console-api-resources.md): orgs, workspaces, projects, members, your account
- [Request logs](https://atptoken.ai/docs/console-api-logs.md): per-request records, kept for 7 days

## Errors

- 400 — Missing or malformed parameter (most endpoints require `org_id`).
- 400 — `captcha_required` or `captcha_invalid` on `POST /api/users/login`: the human check was not passed. A script cannot pass it, so sign in with a browser.
- 401 — Missing/expired session token, or an `atp-` API key was sent instead.
- 403 — Authenticated, but no access to the requested scope.
- 404 — Resource not found within your visible scope.

## Next steps

- [Usage & balance](https://atptoken.ai/docs/console-api-usage.md) — Read the real-time project balance and monthly usage.
- [Resources & members](https://atptoken.ai/docs/console-api-resources.md) — Look up the org, workspace and project IDs most endpoints need.
- [Request logs](https://atptoken.ai/docs/console-api-logs.md) — Find a failed request by status code or request ID.
