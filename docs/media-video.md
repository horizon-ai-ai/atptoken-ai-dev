# Video generation

> Source: https://atptoken.ai/docs/media-video/

`POST /omni/media/v1/contents/generations/tasks`

Video generation is **asynchronous**, with no synchronous version: create a task (`202` + task id), poll until the status is terminal, then download the signed URL. Same base URL and `atp-` key as image. **The model decides the request shape**: on the same endpoint, different models take different field names, sometimes with different casing. Do not infer one model's fields from another's.

**Every video task**

1. Create the task — `POST …/contents/generations/tasks` — `202` + `cgt_…`
2. Poll until terminal — `GET …/contents/generations/tasks/{id}` — stop on all four terminal states
3. Download `content.video_url` — signed URL — valid for 24 hours
   - succeeded
   - failed: reason in `error`
   - after 24 hours: still `succeeded`, but `video_url` is `null` and `expired: true`

- **`succeeded` does not guarantee a file.** After 24 hours the task still reports `succeeded`, but `content.video_url` becomes `null` and `expired: true` appears; the only fix is a new task. Download what you want to keep, and do not store the URL as a permanent link.
- **There are no webhooks; you must poll.** `callback_url` is accepted but never used.
- When the project balance is exhausted, creating a task returns `402 insufficient_quota`.

## Choose a model

If unsure, use `seedance-2-0`. First find the model's family: **the family decides the outer shape of the request**.

| Family | Models | Where text and media go |
| --- | --- | --- |
| Seedance | `seedance-2-0`, `seedance-2-0-fast`, `seedance-2-0-mini`, `seedance-2-5` | `content[]`; see [Seedance](https://atptoken.ai/docs/seedance-2-0.md) |
| Kling | `kling-o3-*`, `kling-v3-*` | `content[]`; except `-v2v` and `-video-edit`, which use `input` |
| Wan 2.7, HappyHorse | `wan-2-7-t2v, wan-2-7-i2v, wan-2-7-video, happyhorse-1.1-t2v` / `-i2v` / `-r2v` | `content[]` |
| HappyHorse video edit | `happyhorse-1.0-video-edit` | a separate endpoint, `input.media[]` |
| MiniMax | `minimax-h3` | `content[]` |
| Wan 3.0, spicy | `wan-3-0-video`, `wan-3-0-video-pro`, `wan-3-0-video-prime`, `wan-2-2-i2v-spicy`, `wan-2-7-i2v-spicy` | **flat**: `prompt` and media at the top level |
| Wan 3.0 Standard / Prime, HappyWan 1.0, Wan 2.x Vivid | `wan3.0-stand*`, `wan3.0-prime*`, `happywan1.0*`, `hh-1.1-i2v` and the Wan 2.x payload ids | `input.payload`; see [Wan and HappyHorse](https://atptoken.ai/docs/wan.md) |

> **Check which models this key can use**
>
> The complete list is `GET https://api.atptoken.ai/v1/project/models`: every model this project allows, text, image and video alike. `GET /v1/models` lists only OpenAI-format chat models; video models aren't on it.
>
> A listed model may still have no provider serving it right now. If your project doesn't have access to a model, creating the task returns `403` and nothing is billed.

**Your project needs access to the video model.** A `403 permission_denied` means it doesn't have it; the key and balance are not the problem. Switch models, or ask an administrator for access.

## Create a task

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "seedance-2-0",
    "content": [
      { "type": "text", "text": "a red fox running through snow, cinematic" },
      { "type": "image_url", "image_url": { "url": "https://example.com/first.jpg" }, "role": "first_frame" }
    ],
    "resolution": "720p",
    "ratio": "adaptive",
    "duration": 5
  }'
# → 202 { "id": "cgt_..." }
```

With a first frame, `ratio: "adaptive"` keeps the shape of that image on `seedance-2-0`; a fixed ratio such as `16:9` reframes it. Other families have their own `ratio` rules.

Only `model` and `content` are required (`model` and `prompt` for the flat family). The table lists every field the endpoint accepts; which ones a model actually reads is in that model's section.

| Field | Type | Notes |
|---|---|---|
| model | string · Req | model ID |
| content | array · Req | text and media blocks (see below) |
| resolution | string | `480p` `720p` `1080p` `4k` `768P` `2K`; some models take uppercase only |
| ratio | string | `16:9 9:16 4:3 3:4 1:1 21:9 adaptive` (alias `aspect_ratio`, which some models reject) |
| duration | integer | seconds (mutually exclusive with `frames`) |
| frames | integer | frame count (alt to `duration`) |
| generate_audio | boolean | generate a soundtrack (alias `add_audio`); some models call it `audio` or `sound` |
| return_last_frame | boolean | adds `content.last_frame_url` to the result |
| seed | integer | |
| camera_fixed | boolean | |
| watermark | boolean | some models reject it |

`callback_url`, `service_tier`, `safety_identifier` and `execution_expires_after` are accepted but ignored.

**`content[]` blocks**: each block is `{ "type": "text" | "image_url" | "video_url" | "audio_url", ... }`.

- Text only → text-to-video; with an image → image-to-video.
- The URL goes inside `image_url: { "url": "…" }` (`video_url` for video, `audio_url` for audio). A block has **no top-level `url`**; putting it there returns `400 missing content[1].image_url`.
- `role` is `first_frame`, `last_frame`, `reference_image`, `reference_video` or `reference_audio`.

**Idempotency**: send `Idempotency-Key` (or `X-Idempotency-Key`, `X-Thankyou-Task-Id`). Resending with the same key returns the original task id, with no duplicate task and no double charge. Use a separate key for each media endpoint: a key first used for an image task and then for a video task returns `409`.

### Wrong field names do not raise errors

The `content[]` families **do not check field names**. A misspelled field, or one the model does not read, still gets `202` and simply has no effect. Undeclared top-level fields on Kling and Seedance are forwarded to the model as-is (for example `negative_prompt`); fields placed in an `input: {…}` bag are forwarded too, and `input` wins when names clash.

To confirm a parameter took effect, read `resolved_params` (the parameters the model actually used) in the polled task; `params_raw` is the body the gateway sent. `resolved_params` also includes defaults the model filled in, so compare the **value** with what you sent, not just whether the field is present.

The flat family is the opposite: extra fields are rejected with `400 Extra inputs are not permitted`.

## Passing media

`content[].image_url.url` (or `video_url.url`, `audio_url.url`) can hold:

| Form | Notes |
| --- | --- |
| public `https://…` URL | Simplest. The model must be able to fetch it without auth. |
| base64 data URI | `data:image/jpeg;base64,…`. Use it for an image on your own computer; see below. |
| `asset://…` (`AssetUri` from the asset API) | Pass it exactly as returned. Some models require this; see below. |

**`/v1/files` uploads cannot be used as media.** The `an_…` id it returns is a chat file id; in `image_url.url` it returns `400 The parameter content[1].image_url specified in the request is not valid`, and `https://api.atptoken.ai/v1/files/{id}` returns `400` too.

Host the file at a public `https://` URL, or register it as an asset. An image can also go in the request as a data URI.

The image endpoint does not support `asset://` references; it fails at generation time with `provider_error / generation_failed`.

### Use an image on your computer

Read the file, encode it as base64, and put the data URI in `image_url.url`:

```python
import base64

with open("first.jpg", "rb") as f:
    encoded = base64.b64encode(f.read()).decode()

content = [
    {"type": "text", "text": "a red fox running through snow, cinematic"},
    {
        "type": "image_url",
        "image_url": {"url": f"data:image/jpeg;base64,{encoded}"},
        "role": "first_frame",
    },
]
```

Match the type to the file: `image/jpeg` for a JPG, `image/png` for a PNG. A file path such as `./first.jpg` does not work, because the server cannot read your disk.

If a model answers `invalid_parameters`, use a public URL instead.

### Register an asset

You still need a public URL to register an asset. An asset is another way to reference media, and some models require it.

**Register media as an asset**

1. Create an asset group — `POST /omni/media/v1/asset-groups` — body: `Name`, `Description`, `model` (recommended)
2. Register the media — `POST /omni/media/v1/assets` — body: `group_id`, `url`, `asset_type`, `name`
3. Poll until ready — `POST /omni/media/v1/assets/get` — body: `asset_id`; returns `AssetUri`
4. Create the video task — `POST …/contents/generations/tasks` — `AssetUri` goes in `content[].image_url.url`

```json
{ "type": "image_url", "image_url": { "url": "asset://…" }, "role": "reference_image" }
```

Common mistakes in this flow:

- **The order is fixed.** You cannot register without a `group_id`. Creating a task before the asset is ready returns `400` (`reason: asset_not_ready`); a failed asset returns `400` (`reason: asset_failed`). The polling step is not optional.
- **Always set `asset_type`** to `Image`, `Video` or `Audio`. Without it, a video can be registered as an image with no error.
- **Pass `model` when creating the group.** That guarantees the group can be used with that model later.
- **The limit is about 50 groups.** Reuse groups; don't create one per asset.
- **`name` is at most 64 characters.** A longer name still gets 200 at registration and only fails when polled (`InvalidParameter.Name`); a task using it gets `ATP_ASSET_FAILED`. Shorten the name.
- **One task cannot mix assets from different sources**; that returns `400`.
- The asset is ready when its status is `Completed` or `Active`; which one you get depends on the provider.

**Some models queue registrations.** Each group accepts one creation every 20 seconds, so you immediately get an `asset-q-…` id (`AssetUri` is `asset://asset-q-…`), status `Processing`, and an estimated wait in `Retry-After`. Poll until `Completed` before using it. Different groups queue independently.

An asset lives as long as its group: once the group is cleaned up (reclaimed after the video completes, or in the daily cleanup of groups idle for more than a day), the id no longer resolves.

`seedance-2-0-fast` does not take assets and returns `422 this asset's upstream does not serve the requested model`; pass a public URL. [Seedance](https://atptoken.ai/docs/seedance-2-0.md) lists which Seedance models support assets.

### Photos of real people

A public URL of a photo of a real person can be rejected with `400 may contain real person`. When that happens, register the same image as an asset and pass the `AssetUri`; **no identity verification is needed**. `seedance-2-0-fast` cannot use assets, so do not use it for these photos.

Use the identity verification flow only when your product requires it:

**Real-person verification (optional)**

1. Start verification — `POST /omni/media/v1/validate-session` — returns `h5_link` + `session_ref`; not billed
2. The user verifies — give the user `h5_link` — you receive a `byted_token` afterward
3. Get the group — `POST /omni/media/v1/validate-result` — body: `session_ref`, `byted_token`; returns `group_id`
4. Register and create — `POST /omni/media/v1/assets` → `assets/get` → create the task — use that `group_id`

The verification flow supplies its own group; **do not create another one**. To inspect a group, call `GET /omni/media/v1/asset-groups/{id}` (returns `group_type`).

## Poll and download

```bash
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks/cgt_... \
  -H "Authorization: Bearer atp-..."
# → { "status": "succeeded", "content": { "video_url": "https://media-prod.atptoken.ai/v/...mp4?exp=...&sig=..." } }
```

| Status | Terminal | Meaning |
| --- | --- | --- |
| `queued` | | queued; keep polling |
| `running` | | generating; keep polling |
| `succeeded` | ✓ | has a result; still check whether `video_url` is `null` |
| `failed` | ✓ | failed; reason in `error: { code, message }` |
| `expired` | ✓ | the result is gone |
| `cancelled` | ✓ | canceled |

A loop that only waits for `succeeded` spins forever on `failed`; stop on all four terminal states. A video takes minutes.

| Method | Path | Action |
| --- | --- | --- |
| POST | /omni/media/v1/contents/generations/tasks | create |
| GET | /omni/media/v1/contents/generations/tasks/{id} | poll; `404` if not found or not yours |
| GET | /omni/media/v1/contents/generations/tasks | list this project's tasks |
| DELETE | /omni/media/v1/contents/generations/tasks/{id} | `queued` → cancel; terminal → delete record; `running` → `409` |

For the last frame, send `return_last_frame: true` when you create the task; the result includes `content.last_frame_url`.

## Python example

Create a task, poll until it is terminal, and save the video:

```python
import os, time, uuid, requests

BASE = "https://api.atptoken.ai/omni/media/v1"
HEADERS = {
    "Authorization": f"Bearer {os.environ['ATP_API_KEY']}",
    "Content-Type": "application/json",
}

key = str(uuid.uuid4())  # one key per task; reuse it only to resend this request
resp = requests.post(
    f"{BASE}/contents/generations/tasks",
    headers={**HEADERS, "Idempotency-Key": key},
    json={
        "model": "seedance-2-0",
        "content": [
            {"type": "text", "text": "a red fox running through snow, cinematic"},
        ],
        "resolution": "480p",
        "ratio": "16:9",
        "duration": 4,
    },
    timeout=60,
)
resp.raise_for_status()
task_id = resp.json()["id"]

while True:
    task = requests.get(
        f"{BASE}/contents/generations/tasks/{task_id}", headers=HEADERS, timeout=60
    ).json()
    if task["status"] in ("succeeded", "failed", "cancelled", "expired"):
        break
    time.sleep(5)

if task["status"] != "succeeded":
    raise RuntimeError(task.get("error"))

url = task["content"]["video_url"]
if url is None:  # signed URL expired after 24h (expired: true)
    raise RuntimeError("result expired; generate again")
video = requests.get(url, timeout=300).content  # signed URL, 24h TTL
with open("result.mp4", "wb") as f:
    f.write(video)
```

To start from an image, replace `content` with the one in "Use an image on your computer" above, and set `ratio` to `adaptive`.

## Model-specific requests

Seedance has [its own page](https://atptoken.ai/docs/seedance-2-0.md). The other families moved to their own pages: [Kling](https://atptoken.ai/docs/kling.md), [Wan and HappyHorse](https://atptoken.ai/docs/wan.md) (including Wan 3.0, spicy and the `input.payload` ids), and [MiniMax H3](https://atptoken.ai/docs/minimax-h3.md).

## Billing

Charges settle after the task reaches a terminal state, on **actual** usage:

```text
video_tokens = (in_dur + out_dur) × W × H × fps ÷ 1024
```

`in_dur` is the input video length in seconds, `out_dur` the output length, and `W × H` the output size. When a model reports its own usage, that figure is used instead. The polled task's `usage` holds the token counts; video input is always 0. Some models, such as `minimax-h3`, have a fixed price per second instead. Rates are on the [pricing page](https://atptoken.ai/pricing/).

- **Creating a task places only a basic hold on the balance**: any positive balance passes, and only an exhausted balance (`credit − inflight ≤ 0`) returns `402`.
- If the balance is short at settlement it goes negative, and **the next request is blocked**.
- Restricting a model decides who can use it, not what it costs. Unrestricted models are billed the same way.
- If a request is rejected when you create it, there's no task and no charge. Failed tasks aren't billed either.
- Models that take an input video (for example `-r2v`, `-video-edit`) **are also billed for the input seconds**: a 5-second source producing a 5-second clip is billed as 10 seconds.

## Errors

**Read the 4xx message, not just the status code.** Model 4xx errors are passed through as-is, and the message usually names the field and the valid values. Include the response's `x-request-id` when reporting a problem.

- 400 — Malformed request: missing `model` or prompt, mixed asset sources, `asset_not_ready`, `asset_failed`. Read the message and fix it.
- 401 — `token_revoked`: the key is invalid, or **no key was sent at all**. Check that the header went out.
- 402 — `insufficient_quota`: the project balance is exhausted. Not a temporary limit; **do not retry** until you top up.
- 403 — `permission_denied`: your project doesn't have access to this model. Switch models or ask an administrator for access.
- 404 — When creating, `upstream returned 404`: the model is temporarily unavailable; switch models or retry later. When polling: the task does not exist or is not yours.
- 409 — When creating, there are two causes. A request with this `Idempotency-Key` is still being processed: wait, then resend with the **same** key. Or the key already belongs to another task: use a new key. When deleting: the task is `running` and can't be canceled, or its charge is still being settled (`this task is still being settled`), so retry later.
- 422 — The outer shape or media role is not what the model expects; or the asset cannot be used with this model; or the model has no capacity right now.
- 429 — Rate limited. Back off and retry.
- 502 — The task couldn't be created. Safe to retry (the idempotency reservation is released).
- 503 — When creating: the task couldn't be queued, or `balance_check_unavailable` (**the balance could not be read, which does not mean it is too low**; nothing was charged). Retry after `Retry-After`. When canceling: the cancellation did not go through and the task is still billed. Cancel again.

Common error messages. You get these when you create the task, so there's no task and no charge:

| Message | Cause | Fix |
| --- | --- | --- |
| `422 The parameter combination is not supported.` | wrong outer shape or media role; most often Kling `-v2v` / `-video-edit` with the video in `content[]` | follow that model's example |
| `422 this asset's upstream does not serve the requested model` | the asset cannot be used with this model (e.g. `seedance-2-0-fast`) | pass a public URL |
| `400 may contain real person` | a public-URL image shows a real person | register it as an asset and pass the `AssetUri` |
| `400 The parameter content[1].image_url specified in the request is not valid` | `url` is not downloadable, e.g. an `an_…` id from `/v1/files` | pass a public URL or an `AssetUri` |
| `400 missing content[1].image_url` | the URL is at the block's top level | put it in `image_url: { "url": … }` |
| `400 Extra inputs are not permitted` | a flat model received a field it does not know | use that model's own field names |
| `400 invalid params, watermark is invalid (2013)` | the model does not accept `watermark` | remove `watermark` |

When the task itself fails, its status is `failed` and the reason is in `error`.

## Next steps

- [Seedance](https://atptoken.ai/docs/seedance-2-0.md) — Seedance 2.0 and 2.5 model choice, media combinations, parameters, and examples.
- [/v1/files](https://atptoken.ai/docs/files.md) — upload files for chat and messages requests. Media tasks cannot use them.
- [Error codes](https://atptoken.ai/docs/errors.md) — what each status code means and what to check first.
