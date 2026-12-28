# Prompt generation

> Source: https://atptoken.ai/docs/prompt/

`POST /omni/media/v1/prompts/generations/tasks`

Prompt generation turns a short description of a scene or an action into a prompt you can feed to an image or video model. It is **asynchronous**: create a task (`202` + a `prm_…` task id), poll until the status is terminal, then read `generated_prompt`. The result is text only. No file is produced.

- Requests are refused with `402 insufficient_quota` when the project balance is ≤ 0.
- The text stays on the task. There is no signed URL and no download window.
- The request body is forwarded to the model as you send it, with only `model` replaced.

> **Check which models this key can use**
>
> Call `GET /v1/project/models` with the same key. A model that is not on the project's allowed list returns `403` on create, and nothing is billed.

## Create a task

```bash
curl https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "zimage-1.0-pro-prompt",
    "input": { "payload": { "text": "A cat playing in a sunny garden." } }
  }'
# → 202 { "id": "prm_..." }
```

A `202` means the **prompt does not exist yet**. You get a task id, not text.

| Field | Type | Description |
|---|---|---|
| model | string · required | A prompt model id from your project's list. |
| input.payload.text | string · required | The scene or action to describe. |
| input.payload.image | string | A first-frame image URL, for the models that take one. It must be a public HTTPS link. Local files and login-protected links cannot be fetched. |

Some prompt models read only `text`; others also require `image`. A field the model requires and you omit comes back as a failed task whose `error` names the field.

### Models

| Model | Input | Notes |
|---|---|---|
| `zimage-1.0-pro-prompt` | `text` | Text only. |
| `berry-0.2-pro-prompt` | `text` + `image` | `image` is required: a public HTTPS first-frame URL. |

Use the model name as it appears in your project list. Example for a model that also needs an image:

```bash
curl https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "berry-0.2-pro-prompt",
    "input": { "payload": {
      "text": "She turns and waves.",
      "image": "https://example.com/first-frame.png"
    } }
  }'
```

**Idempotency:** reuse the same `Idempotency-Key` when you retry a create after a network failure, and use a new key for a different task. Image, video, audio and prompt tasks each need their own keys.

## Poll until terminal

Poll every 2–5 seconds. A task is visible as soon as it is created:

```bash
curl https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks/prm_... \
  -H "Authorization: Bearer $ATP_API_KEY"
# → { "id": "prm_...", "status": "succeeded",
#     "generated_prompt": "A cinematic landscape at sunrise." }
```

```Python
import os
import time
import requests

base = "https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks"
headers = {"Authorization": f"Bearer {os.environ['ATP_API_KEY']}"}

task = requests.post(
    base,
    headers=headers,
    json={
        "model": "zimage-1.0-pro-prompt",
        "input": {"payload": {"text": "A cat playing in a sunny garden."}},
    },
).json()

while True:
    r = requests.get(f"{base}/{task['id']}", headers=headers).json()
    if r["status"] in ("succeeded", "failed", "expired", "cancelled"):
        break
    time.sleep(3)

print(r.get("generated_prompt") or r.get("error"))
```

```Node.js
const base = "https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks";
const headers = {
  Authorization: `Bearer ${process.env.ATP_API_KEY}`,
  "Content-Type": "application/json",
};

const task = await (
  await fetch(base, {
    method: "POST",
    headers,
    body: JSON.stringify({
      model: "zimage-1.0-pro-prompt",
      input: { payload: { text: "A cat playing in a sunny garden." } },
    }),
  })
).json();

let r;
do {
  await new Promise((resolve) => setTimeout(resolve, 3000));
  r = await (await fetch(`${base}/${task.id}`, { headers })).json();
} while (["queued", "running"].includes(r.status));

console.log(r.generated_prompt ?? r.error);
```

Four of the six statuses are terminal:

| Status | Terminal | Meaning |
| --- | --- | --- |
| `queued` | no | queued; keep polling |
| `running` | no | generating; keep polling |
| `succeeded` | yes | the text is in `generated_prompt` |
| `failed` | yes | failed; reason in `error` |
| `expired` | yes | the task ran out of time before it finished |
| `cancelled` | yes | canceled |

- **Exit the loop on all four terminal statuses.** A loop that waits only for `succeeded` never ends on `failed`.
- A `failed` task carries an `error` object with `code` and `message`.
- `generated_prompt` appears only on `succeeded`.

| Method | Path | Action |
| --- | --- | --- |
| POST | /omni/media/v1/prompts/generations/tasks | create |
| GET | /omni/media/v1/prompts/generations/tasks/{id} | poll; `404` if not found or not your project's |
| GET | /omni/media/v1/prompts/generations/tasks | list this project's tasks |
| DELETE | /omni/media/v1/prompts/generations/tasks/{id} | `queued` is canceled; `running` returns `409` and cannot be canceled |

## Billing

A prompt task is billed once, as a fixed amount per call, and only when it succeeds. A failed, expired or canceled task is not billed. Polling is free. For prices, see [pricing](https://atptoken.ai/docs/pricing-model.md).

## Errors

Read the 4xx message, not just the status code. The model's own 4xx is passed through unchanged, and its message usually names the field and the valid values.

- 400 — missing `model`, or `input.payload.text` is missing or empty.
- 401 — the API key is missing or invalid.
- 402 — `insufficient_quota`: the project balance is exhausted. Top up first; do not retry.
- 403 — the model is not on your project's allowed list. Not billed.
- 404 — on poll: the task does not exist or is not your project's.
- 409 — on create: this `Idempotency-Key` already belongs to a task on another media endpoint. On cancel: the task is `running`, or its charge is still being settled, so retry later.
- 422 — the model is not served as a prompt model for your project. Check the model name and the project's access.
- 503 — on create: the task could not be queued. Retryable. On cancel: the cancellation did not go through and the task is still billed. Cancel again.

## Next steps

- [Image generation](https://atptoken.ai/docs/media-image.md) — Image models use the same task flow.
- [Video generation](https://atptoken.ai/docs/media-video.md) — Feed a generated prompt to a video model.
- [Error codes](https://atptoken.ai/docs/errors.md) — What each status code means and what to check first.
