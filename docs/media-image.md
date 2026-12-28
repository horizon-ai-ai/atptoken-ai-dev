# Image generation

> Source: https://atptoken.ai/docs/media-image/

`POST /omni/media/v1/images/generations/tasks`

Image generation is **asynchronous**, with no synchronous version. It takes three steps: create a task (`202` + an `img_…` task id), poll until the status is terminal, then download `data[].url` within 24 hours. Point your client at the media base URL `https://api.atptoken.ai/omni/media/v1` and authenticate with a project `atp-` key. The flow is the same as for video generation.

- **Output is a signed URL (`https://media-<env>.atptoken.ai/v/...`) valid for 24 hours**, never inline base64. Download it if you need to keep it; don't store the URL as a permanent link.
- Requests are refused with `402 insufficient_quota` when the project balance is ≤ 0.
- `callback_url` is accepted but **no webhook is ever sent**. You must poll.

> **Check which models this key can use**
>
> The complete list is `GET https://api.atptoken.ai/v1/project/models`: every model the project allows, text, image, video and audio alike. `GET /v1/models` lists only OpenAI-format chat models, so **image models are not on it**. If your project doesn't have access to a model, creating the task returns `403` and nothing is billed.

## Create a task

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{ "model": "nano-banana-pro", "prompt": "an isometric paper-craft city at golden hour", "aspect_ratio": "16:9", "image_size": "2K" }'
# → 202 { "id": "img_..." }
```

A `202` means the **image does not exist yet**. You get a task id to poll. If you're unsure which model to use, start with `nano-banana-pro`.

| Field | Type | Notes |
|---|---|---|
| model | string · Req | image model name, e.g. `nano-banana-pro`, `qwen-image-3.0`, `nano-banana-2` |
| prompt | string | text prompt. Required by most models. Models driven only by image input (e.g. `face-swap` with `face_image`) can omit it. Sending neither a prompt nor an input image returns `400` |
| other fields | per model | everything except `model` is **forwarded under its own name and value**. See the next section for each model's fields |

> **Wrong fields are ignored without an error**
>
> A field the model doesn't recognize is **silently ignored**: the request still returns `202` and still produces an image, just not the one you wanted. The three most common:
>
> - `size: "1024x1024"` on `nano-banana*`: ignored. Use `image_size` + `aspect_ratio`.
> - top-level `size` on `qwen-image-3.0`: ignored. It reads only `parameters.size`.
> - `n: 4` on `nano-banana*`: ignored. Use `num_images`.
>
> To confirm a parameter took effect, check the output, not the status code. Conversely, a value the model **recognizes but rejects** returns a 4xx whose message names the field and its valid values; follow it.

**Idempotency:** reuse the same `Idempotency-Key` when retrying a create after a network failure; use a fresh key for a genuinely new task. Image, video and audio each need their own keys: a key used first for video and then for an image returns `409`.

## Parameters by model

[Image models](https://atptoken.ai/docs/image-models.md) lists the parameters for each model family and where the input image goes when editing.

## Poll until terminal

Poll every 3–8 seconds. A task is visible as soon as it is created:

```bash
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks/img_... \
  -H "Authorization: Bearer atp-..."
# → { "status": "succeeded", "data": [ { "url": "https://media-prod.atptoken.ai/v/image/...png?exp=...&sig=..." } ], "usage": { "prompt_tokens": 37, "completion_tokens": 7024, "total_tokens": 7061 } }
```

There are six statuses; four are terminal:

| Status | Terminal | Meaning |
| --- | --- | --- |
| `queued` | no | queued; keep polling |
| `running` | no | generating; keep polling |
| `succeeded` | yes | result is in `data[].url` |
| `failed` | yes | failed; reason in `error` |
| `expired` | yes | the result is gone |
| `cancelled` | yes | canceled |

- **Exit the loop on all four terminal statuses.** A loop that waits only for `succeeded` spins forever on `failed`.
- **`succeeded` does not guarantee a file.** After 24 hours the status is still `succeeded`, but `data[].url` becomes `null` and `expired: true` appears.

  After checking `succeeded`, check that the URL is not `null`. The only way to get it back is to generate again.
- `data` is an array with one URL per image. When you generate several, walk the whole array to get them all.
- `usage` reports token usage; `meters` says what the task was actually metered on (per-image models have no tokens, so read `meters`).
- A `failed` task carries an `error` object (`code`, `message`, plus `upstream_status` when the failure had an HTTP status).
- **Parameter-value errors may only show up when polling.** For the `nano-banana` family, `gpt-image-2` and the `qwen-image` family, only the request shape is checked when you create the task; an invalid value shows up as `failed` when you poll. For example, an out-of-range qwen-image size gives `{"code":"upstream_400","upstream_status":400,"message":"Image area must be between …"}`. The `kling-*` family instead returns errors when you create the task, with the status code passed through unchanged.
- **The extension in `data[].url` is not a format signal**: a URL ending `.png` can carry JPEG bytes. If the format matters downstream (re-uploading the result, converting it), sniff the bytes (magic number) instead of trusting the filename.

| Method | Path | Action |
| --- | --- | --- |
| POST | /omni/media/v1/images/generations/tasks | create |
| GET | /omni/media/v1/images/generations/tasks/{id} | poll; `404` if not found or not your project's |
| GET | /omni/media/v1/images/generations/tasks | list this project's tasks |
| DELETE | /omni/media/v1/images/generations/tasks/{id} | `queued` is canceled; terminal deletes the record; `running` returns `409` and cannot be canceled |

## Python example

A minimal create + poll loop:

```python
import os, time, uuid, requests

BASE = "https://api.atptoken.ai/omni/media/v1"
HEADERS = {
    "Authorization": f"Bearer {os.environ['ATP_API_KEY']}",
    "Content-Type": "application/json",
}

key = str(uuid.uuid4())  # one key per task; reuse it only to resend this request
resp = requests.post(
    f"{BASE}/images/generations/tasks",
    headers={**HEADERS, "Idempotency-Key": key},
    json={
        "model": "nano-banana-pro",
        "prompt": "a watercolor cat",
        "aspect_ratio": "1:1",
        "image_size": "1K",
        "output_format": "png",
    },
    timeout=60,
)
resp.raise_for_status()
task_id = resp.json()["id"]

while True:
    task = requests.get(
        f"{BASE}/images/generations/tasks/{task_id}", headers=HEADERS, timeout=60
    ).json()
    if task["status"] in ("succeeded", "failed", "cancelled", "expired"):
        break
    time.sleep(5)

if task["status"] != "succeeded":
    raise RuntimeError(task.get("error"))

for i, item in enumerate(task["data"]):
    if item.get("url") is None:  # signed URL expired after 24h (expired: true)
        raise RuntimeError("result expired; generate again")
    image = requests.get(item["url"], timeout=120).content  # signed URL, 24h TTL
    with open(f"result_{i}.png", "wb") as f:
        f.write(image)
```

## How per-image billing picks a size tier

The tier depends on the model:

- **`nano-banana-pro`, `nano-banana-2`**: the tier is the `image_size` you send (`1K` / `2K` / `4K`).
- **`qwen-image-3.0` family**: the tier is set by `parameters.size` (1k / 2k / 4k), and every image from `n` is billed.
- **Other per-image models**: the tier is set by the **image we actually deliver**, using its **longest side**:

| Longest side | Tier |
| --- | --- |
| ≤ 1024 px | `1K` |
| ≤ 2048 px | `2K` |
| larger | `4K` |

Before you estimate cost, keep in mind:

- **A model's default output can be wider than you expect.** A 1408×768 result (about 1.1 megapixels) has a longest side of 1408, so it's billed at `2K`, even though its pixel count is closer to a 1K image.
- **Some models ignore the requested `size`** and always return their native resolution. If the tier matters to your cost, read the dimensions of the image you got back rather than assuming your request was honored.

Only delivered images are billed. A failed generation or an incomplete upload is not. Where a model prices several tiers the same (Nano Banana, Nano Banana Pro), the tier doesn't change what you pay. For prices, see [pricing](https://atptoken.ai/docs/pricing-model.md).

## Errors

Read the 4xx message, not just the status code: the model's own 4xx is passed through unchanged, and its message usually names the field and valid values. Include the response's `x-request-id` when you report a problem.

- 400 — missing `model`, or neither a prompt nor an input image. Read the message.
- 401 — `token_revoked`: the key is invalid, or **no key was sent at all**. Check that the header actually went out.
- 402 — two sources: the project balance is exhausted (`insufficient_quota`: not a transient rate limit, so **don't retry** until you top up), or the model's own 402, passed through.
- 403 — `permission_denied`: the model is restricted and your project is not on its allowed list. Not a key or balance problem; switch models or ask an admin for access. Not billed.
- 404 — when polling: the task doesn't exist or isn't your project's.
- 409 — when creating: this `Idempotency-Key` already belongs to a task on another media endpoint; use a new key. When canceling: the task is `running` and can't be canceled, or its charge is still being settled, so retry later.
- 422 — the model has no available capacity (switch models), or the model's own `validation_error`, naming the field and valid values.
- 429 — the model is rate-limited. The response's `retryable` field says whether to retry; if so, back off and retry.
- 500 — the model's own 5xx, passed through unchanged.
- 502 — no response from the model (timeout, connection failure, unparseable body). Retryable.
- 503 — when creating: the task couldn't be queued, or `balance_check_unavailable` (**the balance couldn't be read, which doesn't mean it is too low**; nothing started, nothing charged). Both are retryable. When canceling: the cancellation did not go through and the task is still billed. Cancel again.

## Next steps

- [/v1/files](https://atptoken.ai/docs/files.md) — Upload files for chat and messages requests. Media tasks cannot use them.
- [Video generation](https://atptoken.ai/docs/media-video.md) — Video models use the same task flow.
- [Error codes](https://atptoken.ai/docs/errors.md) — What each status code means and what to check first.
