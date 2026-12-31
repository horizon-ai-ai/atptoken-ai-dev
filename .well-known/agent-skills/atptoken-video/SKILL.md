---
name: atptoken-video
description: Generate video (text-to-video / image-to-video / video edit) through the Atptoken LLM Gateway media surface at /omni/media/v1. Video is asynchronous — create a task, poll until it is terminal, then download a signed URL within 24 hours. The model decides the body shape. Most models use the contents/generations/tasks endpoint (content[] format); happyhorse-1.0-video-edit uses the video-synthesis endpoint (input.media[] format). Use for Seedance / Kling / Wan / HappyHorse / MiniMax video models via Atptoken with an atp- key. See atptoken-gateway for auth and errors. Includes a Wan 3.0 prompt-writing guide.
---

# Atptoken video generation

Video generation is **asynchronous** and has no synchronous variant: you create a task (`202` + task id), poll until the status is terminal, then download the signed URL for the output. A video takes minutes.

- **Base URL:** `https://api.atptoken.ai/omni/media/v1`
- **Auth:** `Authorization: Bearer atp-...` + `Content-Type: application/json`
- **Model:** confirm what this key may call with `GET https://api.atptoken.ai/v1/project/models` (every model the project allows, all modalities). `GET /v1/models` lists only OpenAI-format chat models, so video models are not on it. A model missing from `GET /v1/models` may still be available; `GET /v1/project/models` decides. A model your project does not allow returns `403` at create and is not billed. If unsure, use `seedance-2-0`.

**The model decides the body shape.** On the same endpoint different model families take different field names, sometimes with different casing. Never infer one model's fields from another's.

**Output delivery:** the succeeded task carries `content.video_url` = a signed URL `https://media-<env>.atptoken.ai/v/...?exp=&sig=` valid for **24 hours**. After that the task still reports `succeeded`, but `video_url` is `null` and `expired: true` (re-create to regenerate). Always check for `null` after `succeeded`. Do not store the URL as a permanent link.

**No webhooks.** `callback_url` is accepted but never used; you must poll. `service_tier`, `safety_identifier` and `execution_expires_after` are likewise accepted and dropped.

**Balance gate:** create is refused with `402 insufficient_quota` when the project balance is exhausted (`credit − inflight ≤ 0`). Poll / list / cancel stay open.

Two endpoints share one task store. Use the `contents/generations/tasks` endpoint for every model except `happyhorse-1.0-video-edit`, which needs the video-synthesis endpoint.

---

## Pick the body shape by family

| Family | Models | Text and media go in |
|---|---|---|
| Seedance | `seedance-2-0`, `seedance-2-0-fast`, `seedance-2-0-mini`, `seedance-2-5` | `content[]` with `role` |
| Kling | `kling-o3-*`, `kling-v3-*` | `content[]` with `role` — **except `-v2v` / `-video-edit`: `input`** |
| Wan 2.7 / HappyHorse | `wan-2-7-t2v`, `wan-2-7-i2v`, `happyhorse-1.1-t2v` / `-i2v` / `-r2v` | `content[]` with `role` |
| HappyHorse video edit | `happyhorse-1.0-video-edit` | video-synthesis endpoint, `input.media[]` |
| MiniMax | `minimax-h3` | `content[]` |
| Wan 3.0 / spicy | `wan-3-0-video-pro`, `wan-3-0-video-prime`, `wan-2-2-i2v-spicy`, `wan-2-7-i2v-spicy` | **flat**: top-level `prompt`, `first_frame`, … |
| Wan 3.0 (`input.payload`) | `wan-3-0-video` | `input.payload`, media in `media[]` |

---

## `contents/generations/tasks` endpoint (`content[]` format)

| Method | Path | Action |
|---|---|---|
| `POST` | `/omni/media/v1/contents/generations/tasks` | create |
| `GET` | `/omni/media/v1/contents/generations/tasks/{id}` | poll status/result |
| `GET` | `/omni/media/v1/contents/generations/tasks` | list your tasks |
| `DELETE` | `/omni/media/v1/contents/generations/tasks/{id}` | cancel |

### Create

```bash
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: my-stable-key-123" \
  -d '{
    "model": "seedance-2-0",
    "content": [
      { "type": "text", "text": "a red fox running through snow, cinematic" },
      { "type": "image_url", "image_url": { "url": "https://example.com/first.jpg" }, "role": "first_frame" }
    ],
    "resolution": "720p",
    "ratio": "16:9",
    "duration": 5
  }'
```

**Request body** (the space the endpoint accepts — what a given model reads is per model, below)

| Field | Type | Req | Notes |
|---|---|:--:|---|
| `model` | string | ✅ | model ID |
| `content` | array | ✅ | multimodal input blocks (see below). Text only → text-to-video; include an image → image-to-video. Flat models use `prompt` instead |
| `resolution` | string | | `480p` / `720p` / `1080p` / `4k` / `768P` / `2K`; some models take uppercase only |
| `ratio` | string | | `16:9` `9:16` `4:3` `3:4` `1:1` `21:9` `adaptive` (alias `aspect_ratio`, which some models reject) |
| `duration` | int | | seconds (mutually exclusive with `frames`) |
| `frames` | int | | frame count (alt to `duration`) |
| `generate_audio` | bool | | generate a soundtrack (alias `add_audio`); some models call it `audio` or `sound` |
| `return_last_frame` | bool | | also return `content.last_frame_url` |
| `seed` | int | | |
| `camera_fixed` | bool | | |
| `watermark` | bool | | some models reject it |
| `service_tier` | string | | `default` / `flex` (accepted; no effect) |

**`content[]` block**: `{ "type": "text"|"image_url"|"video_url"|"audio_url", ... }`
- `text` — the prompt text (`type: text`)
- `image_url` / `video_url` / `audio_url` — `{ "url": "<url>" }`. The block has **no top-level `url`**; putting it there returns `400 missing content[1].image_url`.
- `role` — `first_frame` / `last_frame` / `reference_image` / `reference_video` / `reference_audio`

**The endpoint does not validate field names** on `content[]` models. A misspelled field, or one the model does not read, still gets `202` and has no effect. Undeclared top-level fields on Kling / Seedance are forwarded as-is (e.g. `negative_prompt`); fields in an `input: {…}` bag are forwarded too and win over same-named top-level fields. To confirm a parameter took effect, compare the **value** in the polled task's `resolved_params` (what the model actually used; it also contains model defaults) with what you sent. `params_raw` is the body the gateway sent. Flat models are the opposite: extra fields return `400 Extra inputs are not permitted`.

### What `url` accepts

| Form | Video endpoint | Image endpoint |
|---|---|---|
| public `https://…` URL | works — must be fetchable by the model without auth | works |
| base64 data URI (`data:image/jpeg;base64,…`) | images accepted in `image_url.url` on the `content[]` models; if a model answers `invalid_parameters`, use a public URL | works |
| `asset://…` (`AssetUri` from the asset API) | works where the model accepts assets (not `seedance-2-0-fast`) | NOT SUPPORTED — fails at generation with `provider_error / generation_failed` |

**`/v1/files` is not a media source.** Its `an_<ulid>` id in `image_url.url` returns `400 The parameter content[1].image_url specified in the request is not valid`; `https://api.atptoken.ai/v1/files/{id}` returns `400` too. Host the file at a public `https://` URL, or register it as an asset.

### Asset chain

Registering an asset needs a public URL too; assets are a different reference form that some models require, not a substitute for having a URL.

1. `POST /omni/media/v1/asset-groups` — body `Name`, `Description`, `model` (optional but recommended: it guarantees the group works with that model). Groups have a quota (~50) — **reuse groups**, do not open one per asset.
2. `POST /omni/media/v1/assets` — body `group_id`*, `url`*, `asset_type`, `name`. **Always set `asset_type`** (`Image` / `Video` / `Audio`); without it a video can be silently registered as an image. Keep `name` ≤ 64 characters: a longer name still returns 200 here, then fails in step 3 (`InvalidParameter.Name`) and a task using it gets `ATP_ASSET_FAILED`.
3. `POST /omni/media/v1/assets/get` — body `asset_id`*. Poll until ready (`Completed`, or `Active`, depending on the provider), then read `AssetUri`. **Not optional:** a task with an unready asset returns `400` (`reason: asset_not_ready`); a failed asset returns `400` (`reason: asset_failed`).
4. Pass the `AssetUri` unchanged as `content[].image_url.url`.

- **Queued registration:** for some models each group accepts one creation every 20 seconds, so the upload returns immediately with an `asset-q-<ULID>` id (`AssetUri` `asset://asset-q-<ULID>`), status `Processing`, and a `Retry-After` estimate. Poll to `Completed` before use. Different groups queue independently.
- **Lifetime:** an asset lives as long as its group; groups are reclaimed after the video completes, or in the daily cleanup of groups idle for over a day.
- **Do not mix asset sources in one task** → `400`.
- `seedance-2-0-fast` does not take assets → `422 this asset's upstream does not serve the requested model`; pass a public URL.

**Photos of real people:** a public URL can be rejected with `400 may contain real person`. Register the same image as an asset and pass the `AssetUri`; no identity verification is needed. `seedance-2-0-fast` cannot use assets, so real-person photos and `-fast` are mutually exclusive.

**Optional identity verification (KYC)** — only when your product requires it:
1. `POST /omni/media/v1/validate-session` (body `callback_url` optional) → `h5_link` + `session_ref`. Passthrough, not billed.
2. Give `h5_link` to the end user; after verifying you receive a `byted_token`.
3. `POST /omni/media/v1/validate-result` with `session_ref`* + `byted_token`* → `group_id`.
4. Continue at asset step 2 with that `group_id` — **do not create another group**.

Check a group with `GET /omni/media/v1/asset-groups/{id}` (returns `group_type`).

**Idempotency** (retry-safe create): send one of `Idempotency-Key`, `X-Idempotency-Key`, `X-Thankyou-Task-Id`. The same key returns the original task id without creating a duplicate (no double charge). No key → a fresh task every call. Use a separate key per media surface: a key reused across image and video returns `409`. A key whose first request is still being processed also returns `409`: wait, then resend with the **same** key.

**Response `202`:** `{ "id": "cgt_01JABCDEF..." }` — use `id` to poll / cancel.

### Poll — `GET .../tasks/{id}`

```json
{
  "id": "cgt_01J...",
  "model": "seedance-2-0",
  "status": "succeeded",
  "content": {
    "video_url": "https://media-prod.atptoken.ai/v/video/<key>.mp4?exp=...&sig=...",
    "last_frame_url": null
  },
  "usage": { "completion_tokens": 108900, "total_tokens": 108900, "source": "formula" },
  "expired": false,
  "created_at": 1781776187,
  "updated_at": 1781776321
}
```

- `status` ∈ `queued | running | succeeded | failed | expired | cancelled`; the last four are terminal — exit the loop on all four, not only `succeeded`.
- `content.video_url` — signed URL (24 h); `null` + `"expired": true` once it expires (status stays `succeeded`)
- `usage.source` — `actual` (reported by the model) or `formula`; video `input` tokens are always 0
- `status: "failed"` → an `error: { "code": ..., "message": ... }` block explains the failure
- `404` — not found, or not your task

### List — `GET .../tasks`
`{ "items": [ <task>, ... ] }` — tasks belonging to your api key's project/org only.

### Cancel — `DELETE .../tasks/{id}`
`200 {}` when queued (→ cancelled) or terminal (record deleted); **`409`** if the task is already `running` (can't cancel it) or its charge is still being settled (retry later); `404` if not found / not yours. **`503`** means the cancellation did not go through: the task still runs and is billed. Retry the cancel; don't treat it as cancelled.

---

## Seedance

| Model | Resolution | Duration | Media transport | Supported combinations (plus text-only) |
|---|---|---|---|---|
| `seedance-2-0` | `480p` `720p` `1080p` `4k` (default `480p`) | 4–15 (default 4) | public URL or asset | first frame; first+last; reference image; ref image + ref audio; reference video; image+video+audio |
| `seedance-2-0-fast` | `480p` `720p` | same | **public URL only** | first frame; first+last; reference image |
| `seedance-2-0-mini` | `480p` `720p` | same | first frame and refs: public URL; first+last: asset | first frame; first+last; up to 3 reference images |
| `seedance-2-5` | `480p` `720p` `1080p` | `-1` (model default; usually follows the input video), or 4–30 | asset or public URL | reference audio only; first+last; reference image; ref image + ref audio; reference video |

- Media limits: `seedance-2-0` / `-fast` / `-mini` — 9 images, 3 videos, 3 audio (audio **not alone**). `seedance-2-5` — 30 images, 10 videos, 10 audio (audio alone OK).
- `ratio` defaults to `16:9`; `generate_audio` defaults to `false`. `seedance-2-5` also takes `output_format` (`mp4` / `mov`).
- **Aspect ratio with a first frame:** on the `seedance-2-0` family `ratio` sets the output shape, not the frame — a portrait frame without `ratio` gives a landscape video (864×496 at 480p). Send `ratio: "adaptive"` to follow the frame (496×864). On `seedance-2-5`, **do not send `ratio` with first+last frames**.
- The ID is `seedance-2-0-mini`; `seedance-2-mini` is not an alias and returns `400 InvalidParameter`.

## Kling

The **model name** decides operation and quality: `standard` renders 720p, `pro` 1080p (except `-v2v` / `-video-edit`). Suffix: `-i2v` (first frame), `-reference` (1–6 images), `-reference-7` (7 images), `-v2v` (new clip using a source video), `-video-edit` (edit the source clip).

Send media in `content[]` — the gateway builds the model's `reference_assets`; do not build it yourself (except `-v2v` / `-video-edit`). Do not send `last_frame` for now.

| Param | Values | Default |
|---|---|---|
| prompt (text block) | ≤ 2500 chars; required on `kling-v3-*` | — |
| `ratio` | `16:9` `9:16` `1:1` only | `16:9` |
| `duration` | 3–15 | `5` |
| `resolution` | `720p` `1080p` — **only `-i2v` reads it** | — |
| `generate_audio` | bool (o3) | **`true`** |
| `sound` | bool (`kling-v3-standard`, `kling-v3-*-i2v`) | `false` |
| `negative_prompt` | ≤ 1000 chars (v3) | — |
| `cfg_scale` | 0–1 (`kling-v3-standard` / `-standard-i2v`) | `0.5` |
| `guidance_scale` | 0–1 (`kling-v3-standard`, `kling-v3-*-i2v`) | `0.5` |
| `multi_prompt` | array (o3) | — |

- o3 outputs have a soundtrack unless you send `generate_audio: false`. `kling-v3-pro` has no audio field.
- `-i2v` ignores `ratio` (the image decides). `-reference-7` ignores `ratio` too — `16:9` yields 960×960.

### Kling `-v2v` / `-video-edit` — body in `input`, not `content[]`

`kling-o3-standard-v2v`, `kling-o3-pro-v2v`, `kling-o3-standard-video-edit`, `kling-o3-pro-video-edit`. Use `-video-edit` to change this clip (background, object, style; keep the rest); `-v2v` to generate a new clip using the source for motion/content.

```bash
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: kling-edit-001" \
  -d '{
    "model": "kling-o3-standard-video-edit",
    "input": {
      "prompt": "Replace the cat in the video with a Shiba Inu. Keep the motion, camera and everything else unchanged.",
      "reference_assets": [
        { "role": "source_video", "asset_type": "video", "url": "https://example.com/source.mp4" }
      ],
      "keep_original_sound": false
    }
  }'
```

| `input` field | Values | Notes |
|---|---|---|
| `prompt` | ≤ 2500 chars | required |
| `reference_assets` | array | required; exactly one `{"role":"source_video","asset_type":"video","url":…}`; plus 0–4 `{"role":"reference","asset_type":"image","url":…}` |
| `keep_original_sound` | bool | default `false` (this is the audio field here, not `generate_audio`) |
| `duration` | 3–15 | `-v2v` only; default `5` |

- Output follows the source clip, not the 720p/1080p rule: a 1280×720, 3 s source → `-video-edit` 1280×720, 3 s (pro too); `-v2v` 1280×720, 5 s without `duration`.
- Video in `content[]` (role `source_video` or `reference_video`), or a reference image role of `reference_image` / `image` → `422 The parameter combination is not supported.` at create (no charge).
- **Prompt: put the change in the first sentence** ("Replace X with Y. Keep the motion…"). Long preserve-lists, or asking the new subject to match the old one, can return the original unchanged while the task still `succeeded`. Check the video.

## Wan 2.7 / HappyHorse (`content[]`)

- `resolution`: `720p` / `1080p` (lowercase) only; `480p` is treated as not sent (model default, ~1080P, billed at 1080P). `ratio`, `duration`, `watermark`, `seed`; `audio_setting` only on `-video-edit`.
- Roles by suffix: `-i2v` → one `first_frame`; `-r2v` → 1–9 `reference_image` (refer to them in the prompt as `[Image 1]`, `[Image 2]`, … — render one short low-resolution clip and inspect it before batching).
- `wan-2-7-t2v`, `wan-2-7-i2v`, `happyhorse-1.1-t2v` (and `happyhorse-1.0-video-edit`) can return `404 not_found_error — upstream returned 404` at create: temporarily unavailable, not a body error, no task, no charge. For text-to-video you can use `wan-3-0-video` (its body is `input.payload`).
- `happyhorse-1.0-video-edit` is not served on this endpoint (`400` pointing you to `input.media`); use the video-synthesis endpoint below.

## Wan 3.0 pro / prime and spicy — flat body, not `content[]`

`wan-3-0-video-pro`, `wan-3-0-video-prime`, `wan-2-2-i2v-spicy`, `wan-2-7-i2v-spicy`.

```json
{
  "model": "wan-3-0-video-prime",
  "prompt": "a paper boat drifting on still water",
  "first_frame": "https://example.com/first-frame.png",
  "resolution": "480P",
  "ratio": "16:9",
  "duration": 4,
  "audio": false,
  "prompt_extend": false
}
```

- `resolution` uppercase: `480P` `720P` `1080P` (default `480P`); `-pro` also `2K` `4K`. `duration` `-1` (model default length, usually follows the input video) or 2–30 (default 4). `ratio` `16:9` `9:16` `4:3` `3:4` `1:1` `adaptive`. `audio` (not `generate_audio`, default `false`). `prompt_extend` (default `false`).
- Frame mode (`first_frame` / `last_frame`) **or** reference mode (`reference_images` ≤ 10, `reference_videos` ≤ 5, `reference_audios` ≤ 5), never both.
- A `content` array is dropped; a body left empty returns `missing_prompt_or_image`. `input` is flattened into the top level — use neither. Sending `aspect_ratio`, `generate_audio`, `watermark` or `media` returns `400 Extra inputs are not permitted`.
- **Writing the prompt:** see `references/wan-3-prompting.md` (https://atptoken.ai/skills/atptoken-video/references/wan-3-prompting.md): action before style, one camera move per shot, 3–5 identity anchors repeated in every shot, one job per reference, the fix for each common failure, and a full example.

## wan-3-0-video — `input.payload`

`wan-3-0-video` used to take a flat body. It now takes `input.payload`, and the old shape fails.

```json
{
  "model": "wan-3-0-video",
  "input": { "payload": {
    "prompt": "a paper boat drifting on still water",
    "media": [ { "type": "first_frame", "url": "https://example.com/first-frame.png" } ],
    "resolution": "480P",
    "ratio": "16:9",
    "duration": 4,
    "audio": false,
    "prompt_extend": false
  } }
}
```

| Field (inside `input.payload`) | Values | Default |
| --- | --- | --- |
| `prompt` | string | `prompt` or `media` is required |
| `media` | `[{ "type": …, "url": … }]`; see the table below for `type` | — |
| `resolution` | `480P, 720P, 1080P` | `1080P` |
| `ratio` | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | `-1`, or 2–30 seconds | `5` |
| `audio` | boolean | `true` |
| `seed` | `-1` to `2147483647` | `-1` |
| `watermark` | boolean | `false` |
| `prompt_extend`, `prompt_extend_pro` | boolean | `true`, `false` |

Frame mode and reference mode cannot be mixed, and `last_frame` needs `first_frame`.

Up to 10 reference images, 5 reference videos and 5 reference audio files; reference video totals at most 15 seconds, and input plus output at most 30 seconds. Leaving out `resolution` means `1080P`, so set it to control cost. With a reference video, its seconds are billed too.

| Old top-level field | New `media` item `type` |
| --- | --- |
| `first_frame` | `first_frame` |
| `last_frame` | `last_frame` |
| `reference_images` | `reference_image` |
| `reference_videos` | `reference_video` |
| `reference_audios` | `reference_audio` |

Every other field moves into `input.payload`. `media` also accepts `file` and `link`.

| Default when omitted | Old shape | Now |
| --- | --- | --- |
| `resolution` | `480P` | `1080P` |
| `duration` | `4` | `5` |
| `ratio` | `16:9` | `adaptive` |
| `audio` | `false` | `true` |
| `prompt_extend` | `false` | `true` |

## MiniMax H3

`minimax-h3` uses `content[]`. `resolution` has two tiers, `768P` and `2K`; standard tiers (`480p` `720p` `1080p` `4k`) map onto them. **Do not send `watermark`** (`false` or `"false"`) → `400 invalid params, watermark is invalid (2013)`.

---

## video-synthesis endpoint (`input.media[]` format)

| Method | Path | Action |
|---|---|---|
| `POST` | `/omni/media/v1/services/aigc/video-generation/video-synthesis` | create |
| `GET` | `/omni/media/v1/tasks/{id}` | poll |

```bash
curl https://api.atptoken.ai/omni/media/v1/services/aigc/video-generation/video-synthesis \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -d '{
    "model": "happyhorse-1.0-video-edit",
    "input": {
      "prompt": "replace the background with a snowy street",
      "media": [
        { "type": "video",           "url": "https://example.com/source.mp4" },
        { "type": "reference_image", "url": "https://example.com/style.jpg" }
      ]
    },
    "parameters": { "resolution": "720P", "watermark": false }
  }'
```

**Request:** `model` (required), `input` (required — contents depend on the model), `parameters`. **`happyhorse-1.0-video-edit`** goes here, with the video in `input.media[]`.

A wrong body still gets `202` here; the error surfaces when polling as `InvalidParameter` (e.g. `InvalidParameter: Field required: input.media`). Output length follows the source clip.

**Response `202`:** `{ "output": { "task_id": "cgt_...", "task_status": "PENDING" } }`

**Poll — `GET /omni/media/v1/tasks/{id}`:**
```json
{
  "output": { "task_id": "cgt_...", "task_status": "SUCCEEDED",
              "video_url": "https://media-prod.atptoken.ai/v/..." },
  "usage": { "completion_tokens": 108900, "total_tokens": 108900, "source": "formula" }
}
```
`task_status` ∈ `PENDING | RUNNING | SUCCEEDED | FAILED | CANCELED`. Succeeded-but-expired → `video_url: null`. Access control, balance gate and pricing are identical to the `contents/generations/tasks` endpoint.

---

## Billing

Settled after the task is terminal, on actual usage: `(in_dur + out_dur) × W × H × fps ÷ 1024` video tokens, or the usage the model reports. Create only reserves lightly (any positive balance passes); a short balance at settlement goes negative and blocks the next request. Gated or not, every video model is billed the same way. Requests rejected at create are not billed.

## Errors

**Read the 4xx message** — model 4xx errors pass through as-is and usually name the field and valid values. Report problems with the response's `x-request-id`.

| Status | Meaning | Retry? |
|---|---|---|
| `400` | missing `model` / prompt, mixed asset sources, `asset_not_ready`, `asset_failed`, `may contain real person`, `missing content[1].image_url`, `Extra inputs are not permitted`, `watermark is invalid (2013)` | fix the body |
| `401` `token_revoked` | key invalid **or not sent at all** | check the header |
| `402` `insufficient_quota` | balance exhausted | **no** — top up first |
| `403` `permission_denied` | the model is **gated** (whitelist-only) and your project isn't enabled — not a key or balance problem | switch model or ask your Atptoken admin |
| `404` | at create: `upstream returned 404` — model temporarily unavailable; at poll: not found / not yours | switch model or retry later |
| `409` | at create: a request with this `Idempotency-Key` is still being processed, or the key belongs to another task; at cancel: the task is `running`, or its charge is still being settled | still processing: wait, resend with the **same** key; key belongs to another task: use a new key; still settling: retry later; `running`: can't be cancelled |
| `422` | wrong outer shape / role (`The parameter combination is not supported.`), asset not usable by this model (`this asset's upstream does not serve the requested model`), or no capacity | follow the model's shape; use a public URL instead of an asset |
| `429` | rate limited | back off and retry |
| `502` | create failed — the idempotency reservation is released | yes |
| `503` | at create: enqueue failed, or `balance_check_unavailable` (balance could not be read — not insufficient; nothing charged); at cancel: the cancellation did not go through and the task is still billed | yes, after `Retry-After` |

A failed task reports `status: failed` with the reason in `error`. Video model gating is independent of chat permissions. For image or audio generation see the **atptoken-image** / **atptoken-audio** skills; for auth and the cross-surface error table see **atptoken-gateway**.
