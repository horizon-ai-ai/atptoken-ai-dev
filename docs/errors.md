# API error codes and how to fix them

> Source: https://atptoken.ai/docs/errors/

Look up a status code the Gateway returned to see what it means, what to check first, and what to do next. **For a 4xx, read the message, not just the status.** The Gateway passes a model's own 4xx through unchanged, and those messages usually name the field and the allowed values.

## Status codes

> **Include the x-request-id when you contact support**
>
> Every API response carries an `x-request-id` header. It identifies the request in the logs, so include it when you contact support. A request id you send yourself is not used.

| Status | What it means | Check first | What to do |
|---|---|---|---|
| `400` | Malformed request. For media: missing `model` or prompt, mixed asset sources, `asset_not_ready`, `asset_failed` | The message, which usually names the field | Fix the request against the endpoint's parameter table and send it again |
| `401` | `token_revoked`: a problem with the key. `authentication_error`: your key is fine, but the model's service refused the call | Which of the two the body contains | Key problem: see [Authentication](https://atptoken.ai/docs/auth.md). Otherwise: [Two causes of a 401](#two-causes-of-a-401) |
| `402` | `insufficient_quota`: credits are used up | Available credits under "Usage" in the Console | Not a temporary limit, so do not retry. Add credits under "Billing"; for a team organization, also allocate credits under "Resources" |
| `403` | JSON: the model is not enabled for the project. An HTML page: the URL is wrong. Plain text: your client was blocked | Whether the body is JSON, HTML or plain text | See [Causes of a 403](#causes-of-a-403) |
| `404` | Something in the request was not found. `the request could not be processed as sent` means the path is wrong (a typo, or `/v1` twice). Other messages name a task or file id, or an uploaded file this model can't read | The message, then the full URL your client called | Fix the path or the id. If the message says a file is not available, send the file inline |
| `409` | The `Idempotency-Key` is already in use, or a media task can't be canceled or deleted right now | Whether you were creating or canceling | See [Causes of a 409](#causes-of-a-409) before you switch to a new key |
| `422` | The model is not served on this endpoint (the message **names the right one**), or this asset cannot be used with the model you asked for | The endpoint named in the message | Switch to that endpoint, or use a direct URL instead of the asset |
| `429` | Rate limit (RPM), or no capacity for this model right now | The `Retry-After` response header | Back off: wait for `Retry-After`, then retry |
| `502` | The model's service returned an error, or the connection failed or timed out | — | Safe to retry |
| `503` | No capacity right now, `balance_check_unavailable`, or `no providers configured for this model` | The message, then `Retry-After` | First two: wait for `Retry-After`, then retry. `no providers configured`: don't retry. See [Causes of a 503](#causes-of-a-503) |
| `5xx` | Provider or Gateway error | The `x-request-id` response header | Look up the request ID under "Request logs" in the Console; include it when you contact support |

### Two causes of a 401

- **`token_revoked`**: the key is missing, wrong, expired or revoked. Check that the header actually went out, then that the key starts with `atp-` and is still active. If not, recreate it under "API Keys". For header placement, see [Authentication](https://atptoken.ai/docs/auth.md).
- **`authentication_error`**: your key is fine, but the model's service refused the call. Use another model and send us the `x-request-id`.

### Causes of a 403

- **JSON with `permission_denied`** (`permission_error` on `/v1/embeddings` and the decision endpoint): the project hasn't enabled this model, or the model id doesn't exist. Compare it with the ids returned by `GET /v1/project/models`. Use another model, or ask an admin to add the model to the project under "Resources". Not billed.
- **An HTML page**: the URL is wrong, usually a base URL without `/v1`. Fix the base URL. This page never reached the API, so it has no `x-request-id`.
- **Plain text `error code: 1010`**: the client's default `User-Agent` was blocked, as happens with Python's built-in `urllib`. Set your own `User-Agent` header.

### Causes of a 409

- **Creating a video, and the same key is still being processed**: wait, then resend with the **same** `Idempotency-Key`. A new key can create and bill a second task.
- **Creating a media task, and the key already belongs to another task**: use a new key. Keep separate keys for video, image and audio.
- **Canceling or deleting a task that is `running`**: it can't be canceled.
- **Canceling or deleting a task whose charge is still being settled**: try again later.

### Causes of a 503

- **No capacity right now**: wait for `Retry-After`, then retry.
- **`balance_check_unavailable`**: the balance could not be read (**not** that it is low), so the request never started and nothing was charged. Wait for `Retry-After`, then retry.
- **`no providers configured for this model`**: often an image, video, audio or embedding model sent to a chat endpoint. Don't retry; call the endpoint that serves the model, or use another model.
- **Canceling a media task**: the cancellation did not go through, so the task still runs and is billed. Cancel again.

### Rate-limit headers

These response headers show your request limit, how many requests are left, and when the limit resets:

- **`/v1/chat/completions`, `/v1/responses` and the Gemini endpoints**: `x-ratelimit-limit-requests`, `x-ratelimit-remaining-requests`, `x-ratelimit-reset-requests`
- **`/v1/messages`**: `anthropic-ratelimit-requests-limit`, `anthropic-ratelimit-requests-remaining`, `anthropic-ratelimit-requests-reset`

`/v1/embeddings` doesn't return them. On a `429`, wait for `Retry-After` before you retry. If there is no `Retry-After`, wait 1 second, then 2, then 4, and stop after a few attempts.

## What the error body looks like

The body follows the format of the endpoint you called. These three show the same `403`.

OpenAI format (`/v1/chat/completions`, `/v1/responses`):

```json
{
  "error": {
    "code": "permission_denied",
    "message": "model not available for this project",
    "type": "permission_denied",
    "request_id": "01J..."
  }
}
```

Anthropic format (`/v1/messages`):

```json
{
  "type": "error",
  "error": {
    "type": "permission_denied",
    "message": "model not available for this project",
    "request_id": "01J..."
  }
}
```

Gemini format (`/v1beta`):

```json
{
  "error": {
    "code": 403,
    "status": "PERMISSION_DENIED",
    "message": "model not available for this project",
    "request_id": "01J..."
  }
}
```

`token_revoked` looks the same on every endpoint. Here `error` is a string, not an object, so handle both shapes:

```json
{
  "error": "token_revoked",
  "message": "API key has been revoked or does not exist."
}
```

An HTML page instead of JSON means the request never reached the API. Check that the path starts with `/v1`, `/v1beta`, `/omni`, `/typesafe`, or `/upload`.

## Console sign-in errors

These come from the console (`admin.atptoken.ai`), not the Gateway. You'll see them on `POST /api/users/login` and when you connect a sign-in provider to your account. Both require a human-verification check that only works in a browser. See [Authentication](https://atptoken.ai/docs/auth.md).

- 400 — `captcha_required`: the request had no human-verification answer. A script can't produce one, so sign in with a browser. This doesn't count as a failed attempt on your account.
- 400 — `captcha_invalid`: the answer failed the check, usually because it was reused or had expired. Go back to the sign-in page and sign in again.
- 503 — `captcha_unavailable` or `captcha_unconfigured`: we couldn't run the check on our side. Nothing is wrong with your request; try again.

## How requests are billed

Billing is per request, not per attempt. One request can appear as several rows in your logs, so do not add them up.

Credits are reserved before a request starts and charged after it completes. A request that gets a `403` is refused before it starts and isn't billed. A `503 balance_check_unavailable` request never started and was not charged.

## See where a request stops

Choose a scenario to see where the request stops and what the response looks like.

**Request path through ATP**

| Step | Check | Stops with |
| --- | --- | --- |
| 1. Client | Sends a project key | — |
| 2. Key check | Valid, active key | 401 |
| 3. Model allowlist | Model enabled for the project | 403 |
| 4. Credits | Project balance left | 402 |
| 5. Rate limit | Within limits | 429 |
| 6. Provider | Routed with failover | — |
| 7. Log & billing | Metered in credits | — |

| Scenario | Stops at | Status | Response |
| --- | --- | --- | --- |
| OK | Log & billing | 200 OK | headers: `x-ratelimit-limit-requests`, `x-ratelimit-remaining-requests`, `x-ratelimit-reset-requests` — The body is the provider's response in your SDK's format. Rate-limit headers tell you how much room is left. |
| Bad key | Key check | 401 Unauthorized | `{"message":"API key has been revoked or does not exist.","error":"token_revoked"}` |
| Model not allowed | Model allowlist | 403 Forbidden | `{"error":{"message":"model not available for this project","type":"permission_denied","request_id":"..."}}` |
| Out of credits | Credits | 402 Payment Required | An error body in your SDK's error format: the wallet or project balance is exhausted. Top up to resume; retrying won't help. |
| Rate limited | Rate limit | 429 Too Many Requests | An error body in your SDK's error format: a rate limit, quota or provider cooldown. Back off and retry; honor Retry-After if present. |

## 200 with empty content

A request can return `200 OK` with an empty message and no error. This almost always comes from the request parameters, not from a failure. The most common cause is a `max_tokens` that is too low for a reasoning (extended-thinking) model: the model spends the whole budget on internal reasoning before it produces any visible output.

On `/v1/chat/completions`, `finish_reason` is then `length` or `max_output_tokens`, depending on the model, and `usage` shows the tokens the model spent. Some models return the reasoning in `message.reasoning_content`.

Raise `max_tokens` so it covers the model's thinking budget plus your expected output, or turn extended thinking off. Always check `finish_reason` / `stop_reason` before assuming text exists.

A `200` also does not prove the model saw everything you sent. A request missing a message is still valid and still `200`.

A message in a format that doesn't belong to the endpoint can also be ignored: if you send OpenAI's `role: "tool"` to `/v1/messages`, some models return `400`, and others return `200` but ignore the message. There, send tool results as `tool_result` in a `user` message.

To confirm content arrived, put a value the model cannot guess in the message and ask for it back.

## Next steps

- [Authentication](https://atptoken.ai/docs/auth.md) — Where your key goes, and what a `401` means.
- [Managing API keys](https://atptoken.ai/docs/console-keys.md) — What to do when a key leaks.
- [/v1/chat/completions](https://atptoken.ai/docs/chat.md) — Set `max_tokens` so reasoning models return visible output.
- [Request logs](https://atptoken.ai/docs/console-api-logs.md) — Look up a failed request by its request ID.
