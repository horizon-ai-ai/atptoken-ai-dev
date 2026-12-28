# Errors & rate limits

The gateway returns errors in the format of the surface you called. **For a 4xx, read the message, not just the status** — the gateway passes a model's own 4xx through unchanged, and those messages usually name the field and the allowed values.

Every response carries an **`x-request-id`** header. It is the one handle for reporting a problem; a request id you send yourself is not used.

## OpenAI surface error shape (`/v1/chat/completions`, `/v1/responses`)

```json
{
  "error": {
    "type": "<type>",
    "code": "<code>",
    "message": "<human-readable>",
    "request_id": "<id>"
  }
}
```

## Anthropic surface error shape (`/v1/messages`)

```json
{
  "type": "error",
  "error": { "type": "<type>", "message": "<human-readable>", "request_id": "<id>" }
}
```

## Gemini surface error shape (`/v1beta`)

```json
{
  "error": {
    "code": 403,
    "status": "PERMISSION_DENIED",
    "message": "<human-readable>",
    "request_id": "<id>"
  }
}
```

## 401 shape (any surface)

```json
{ "message": "API key has been revoked or does not exist.", "error": "token_revoked" }
```

Here `error` is a string, not an object, so handle both shapes.

A 401 with `authentication_error` in the body is a different case: your key is fine, but the model's service refused the call. Use another model and report the `x-request-id`.

## HTML instead of JSON

A **403** with an HTML page and no `x-request-id` means the request never reached the API: the path is outside `/v1`, `/v1beta`, `/omni`, `/typesafe` and `/upload`. The usual cause is an OpenAI base URL without `/v1`.

## Status codes

| Situation | HTTP | Code / type | Extra headers | What to do |
|-----------|------|-------------|---------------|------------|
| Missing, invalid, revoked or expired API key | 401 | `token_revoked` — "API key has been revoked or does not exist" | — | **Sending no key at all also returns this.** First check the header (`Authorization: Bearer` or `x-api-key`) actually went out, then the key. |
| Balance exhausted (`credit − inflight ≤ 0`, any of org/workspace/project) | 402 | `insufficient_quota` | — | Not a temporary limit — **do not retry**. Top up or raise the quota, then send again. **Exception:** the chat **Gemini** surface passes through Google's native **429** for this, not 402. |
| Model not enabled for the project, or the model id doesn't exist | 403 | `permission_denied` (`permission_error` on `/v1/embeddings` and `/typesafe/v1/systemone`) | — | Not a key or balance problem. Use another model or ask an admin to enable it. Refused at create time — not billed. Check `GET /v1/project/models`. |
| Missing/invalid request | 400 | `invalid_request_error` | — | Read the message; fix the request body. |
| Path outside the API | 403 | HTML page, no JSON | — | Fix the base URL. It is usually missing `/v1`. |
| Wrong path under `/v1` | 404 | message: `the request could not be processed as sent` | — | Fix the path: a typo, or `/v1` twice (`/v1/v1/...`). |
| Task or file not found, or a file this model can't read | 404 | the message names the id | — | Check the id. If the message lists the models the file is available on, use one of them or send the file inline. |
| `Idempotency-Key` already belongs to another task, for example on a **different** media endpoint | 409 | — | — | Use a new key; keep one key per endpoint (video / image / audio). |
| A video request with the same `Idempotency-Key` is still being processed | 409 | — | — | Wait, then resend with the **same** key. A new key can create and bill a second task. |
| Canceling or deleting a media task that is `running`, or whose charge is still being settled | 409 | message for the second case: `this task is still being settled` | — | A `running` task can't be canceled. If the charge is still being settled, retry later. |
| Canceling a media task didn't go through | 503 | — | — | The task still runs and is billed. Retry the cancel; don't treat it as canceled. |
| Model not served on this entry point | 422 | message: `this model is not served on this endpoint; it is available on /v1/messages` (names the right one) | — | Switch to the entry point the message names. Also returned when an asset cannot be used with the requested model — use a direct URL instead. |
| Rate limit (RPM) exceeded, or no capacity for the model right now | 429 | `rate_limit_exceeded` (OpenAI) / `rate_limit_error` (Anthropic) | `Retry-After: <secs>` | Back off: wait `Retry-After`, then retry. |
| Model's service returned an error / unreachable | 502 | `server_error` / `provider_error` | — | Transient; retry with backoff. |
| No capacity right now, or enqueue failed | 503 | `server_error` / `no_provider_available` (OpenAI), `overloaded_error` (Anthropic) | `Retry-After` | Retry after `Retry-After`, with backoff. |
| Balance could not be **read** (not a low balance) | 503 | `balance_check_unavailable` | `Retry-After` | The request never started and nothing was charged. Retry after `Retry-After`. For an actually empty balance see 402. |
| No provider serves this model on this endpoint | 503 | message: `no providers configured for this model` | — | Don't retry. Often an image, video, audio or embedding model sent to a chat endpoint: call the endpoint that serves it, or use another model. |
| Gateway internal error | 500 | `server_error` / `internal_error` | — | Transient; retry with backoff. |

## Rate-limit headers

Responses from the chat endpoints show your request limit, how many requests are left and when the limit resets:

| Endpoint | Headers |
|---|---|
| `/v1/chat/completions`, `/v1/responses`, Gemini endpoints | `x-ratelimit-limit-requests`, `x-ratelimit-remaining-requests`, `x-ratelimit-reset-requests` |
| `/v1/messages` | `anthropic-ratelimit-requests-limit`, `anthropic-ratelimit-requests-remaining`, `anthropic-ratelimit-requests-reset` |

`/v1/embeddings` doesn't return them.

## Order of checks before a chat request starts

Model not on the project's allowed list → **403**; balance used up → **402**; no capacity right now → **429**. Only after all three pass does output (or the stream) start. Errors found before streaming come back as a normal JSON response, not an event stream.

## Billing

- Billing is **per request, not per attempt**. One request can appear as several rows in your logs — do not add them up.
- Credits are reserved before a request starts and charged after it completes.
- HTTP **200 does not prove the model saw everything** you sent: a request missing a message is still valid and still 200, and a message in the wrong format for the entry point gets a `400` from some models and a `200` that ignores it from others. To verify, put a value the model cannot guess in the message and ask for it back.

## Suggested retry policy

- **429** → honor `Retry-After` exactly; without it, back off (1s, 2s, 4s) a few attempts.
- **402** → do **not** retry; it won't clear until the balance/quota is topped up or raised. Surface it to the user.
- **503** (including `balance_check_unavailable`) / **502** / **500** → exponential backoff (e.g. 1s, 2s, 4s), a few attempts max. For 503 start at the `Retry-After` value. **Exception:** `no providers configured for this model` → don't retry.
- **409** because the same `Idempotency-Key` is still being processed, or the task's charge is still being settled → wait, then send the same request again.
- **401 / 400 / 403 / 404 / 422, and any other 409** → do not retry unchanged; fix the key (401 `token_revoked`), the request (400), the model, project access or base URL (403), the path or id (404), the idempotency key (409) or the entry point (422).

Include the `x-request-id` response header when you report a problem.
