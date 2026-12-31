# Wan and HappyHorse video generation

> Source: https://atptoken.ai/docs/wan/

`POST /omni/media/v1/contents/generations/tasks`

[Video generation](https://atptoken.ai/docs/media-video.md) covers the rules shared by every video model: creating, polling, downloading, billing, and errors.

`wan-2-7-t2v` / `wan-2-7-i2v` and the HappyHorse text/image/reference models use the same endpoint and `content[]` shape; the notes below cover what's specific to each model. **`happyhorse-1.0-video-edit` is the exception: it uses a different endpoint** (see below).

| Model | Input | Duration | Billed resolution | Endpoint |
| --- | --- | --- | --- | --- |
| `wan-2-7-t2v` | text | 2–15 s | 720p / 1080p as requested; 1080P if omitted | unified |
| `wan-2-7-i2v` | text + 1 `first_frame` | 2–15 s | 720p / 1080p as requested; 1080P if omitted | unified |
| `happyhorse-1.1-t2v` | text | 3–15 s | 720p / 1080p as requested | unified |
| `happyhorse-1.1-i2v` | text + 1 `first_frame` | 3–15 s | 720p / 1080p as requested | unified |
| `happyhorse-1.1-r2v` | text + 1–9 `reference_image` | 3–15 s | 720p / 1080p as requested | unified |
| `happyhorse-1.0-video-edit` | 1 source video (3–60 s) + up to 5 reference images | follows the source clip | 720P / 1080P as requested | **video-synthesis** |

| Field | Values | Notes |
| --- | --- | --- |
| `resolution` | `720p`, `1080p` (lowercase) | only these two tiers |
| `ratio` | `16:9` etc. | used together with `resolution` |
| `duration` | whole seconds | ranges in the table above |
| `watermark` | boolean | |
| `seed` | integer | |
| `audio_setting` | | `-video-edit` only |

> **Some models may be temporarily unavailable**
>
> `wan-2-7-t2v`, `wan-2-7-i2v` and `happyhorse-1.1-t2v` can return `404 not_found_error — upstream returned 404` at create. The model is temporarily unavailable; the request is not wrong. No task is created and nothing is billed. Try again later, or use `wan-3-0-video` (its body is `input.payload`).

> **wan-2-7 defaults to 1080P**
>
> `wan-2-7-t2v` / `wan-2-7-i2v` render and bill at 720P when the request says `720p`. Leave `resolution` out and you get a 1080P clip, billed at the 1080P rate. Send `720p` when you want 720P pricing.

> **HappyHorse accepts 720p and 1080p only**
>
> Sending `480p` is the same as sending nothing: the model uses its own default, rendering at roughly 1080P and billing at the 1080P rate. Send `720p` when you want 720P pricing.

## Text-to-video

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "happyhorse-1.1-t2v",
    "content": [{ "type": "text", "text": "a horse galloping across a green field" }],
    "resolution": "720p", "ratio": "16:9", "duration": 5,
    "watermark": false
  }'
# → 202 { "id": "cgt_..." }
```

## Image-to-video

Add an image block with `role: "first_frame"`:

```text
"content": [
  { "type": "text", "text": "the subject turns slowly toward the camera" },
  { "type": "image_url", "image_url": { "url": "https://example.com/first.jpg" }, "role": "first_frame" }
]
```

## Reference-to-video

`happyhorse-1.1-r2v` takes 1 to 9 reference images, each with `role: "reference_image"`. Refer to them in the prompt as `[Image 1]`, `[Image 2]`, …:

```text
"content": [
  { "type": "text", "text": "[Image 1] walks into the room shown in [Image 2]" },
  { "type": "image_url", "image_url": { "url": "https://example.com/person.jpg" }, "role": "reference_image" },
  { "type": "image_url", "image_url": { "url": "https://example.com/room.jpg" }, "role": "reference_image" }
]
```

## Video edit

For `happyhorse-1.0-video-edit`, **use the video-synthesis endpoint, not the unified one.** On the unified endpoint, create returns `400` with a message telling you to use this endpoint and put the video in `input.media[]`. After creating, poll `GET /omni/media/v1/tasks/{id}`:

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/services/aigc/video-generation/video-synthesis \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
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
# → 202 { "output": { "task_id": "cgt_...", "task_status": "PENDING" } }

curl https://api.atptoken.ai/omni/media/v1/tasks/cgt_... -H "Authorization: Bearer atp-..."
# → { "output": { "task_status": "SUCCEEDED", "video_url": "https://media.atptoken.ai/v/..." }, "usage": { … } }
```

- `input.media[].type` accepts only `video` and `reference_image`, and the URL field is `url` (not `video_url`).
- **A wrong body still gets `202` at create.** The error shows up only when you poll, as `InvalidParameter`, for example `InvalidParameter: Field required: input.media`. A successful create does not mean the body is right.
- The source video and every reference image must be directly downloadable without auth; if any one cannot be fetched, the task ends `FAILED` with `Failed to download …` and is not billed.
- This endpoint returns its own shape (`output.task_status`, `output.video_url`); after expiry it reports `SUCCEEDED` with `video_url: null`. Output length follows the source clip, not `parameters.duration`.
- This model can also return `404 not_found_error — upstream returned 404` at create: temporarily unavailable, not billed.
- Access, balance and billing rules are identical to the unified endpoint.

## Other model notes

- **Watermark**: HappyHorse has the watermark **on by default**. Pass `watermark: false` to disable it. Wan 2.7 defaults to off.
- **Ratio**: HappyHorse also accepts `4:5`, `5:4`, and `9:21` on top of the shared list.
- **Prompt length**: 5,000 characters (2,500 Chinese characters on HappyHorse).
- These models do not support `generate_audio` yet.

## Wan 3.0 pro / prime and spicy: flat requests

`wan-3-0-video-pro, wan-3-0-video-prime, wan-2-2-i2v-spicy` and `wan-2-7-i2v-spicy` **do not take `content[]`**; `prompt` and media go at the top level. A `content` array is dropped, and a body left empty returns `missing_prompt_or_image`.

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "wan-3-0-video-prime",
    "prompt": "a paper boat drifting on still water",
    "first_frame": "https://example.com/first-frame.png",
    "resolution": "480P",
    "ratio": "16:9",
    "duration": 4,
    "audio": false,
    "prompt_extend": false
  }'
# → 202 { "id": "cgt_..." }
```

**The two easiest mistakes: the audio field is `audio`, not `generate_audio`, and `resolution` is uppercase.**

| Field | Values | Default |
| --- | --- | --- |
| `prompt` | string | required |
| `first_frame`, `last_frame` | image URL | frame mode |
| `reference_images` | up to 10 URLs | reference mode |
| `reference_videos`, `reference_audios` | up to 5 URLs each | reference mode |
| `resolution` | `480P, 720P, 1080P`; `-pro` also `2K, 4K` | `480P` |
| `duration` | `-1` (model default length, usually following the input video), or 2–30 s | `4` |
| `ratio` | `16:9, 9:16, 4:3, 3:4, 1:1, adaptive` | `16:9` |
| `audio` | boolean | `false` |
| `prompt_extend` | boolean | `false` |

- Supports text-to-video, first frame, first and last frame, reference image plus reference audio, and reference video.
- A request uses frame mode **or** reference mode, never both.
- Sending `aspect_ratio`, `generate_audio`, `watermark` or `media` returns `400 Extra inputs are not permitted`.

  `content` is dropped and `input` is flattened into the top level; use neither.
- The two spicy models use the same flat shape and field-name rules as `wan-3-0-video-pro` / `-prime`.
- **On `wan-3-0-video-pro`, `480P` and `720P` are billed at the `1080P` price.**
- The default is `480P`, so leaving `resolution` out costs the same as `1080P`.
- On the same model, a second of `4K` costs more than a second of `2K`; see its [model page](https://atptoken.ai/models/wan-3-0-video-pro/).
- On `wan-3-0-video-prime`, the seconds of a reference video are billed too.

## Payload ids: Wan 3.0 Standard and Prime, HappyWan 1.0, Wan 2.x Vivid

The model IDs below take their fields inside `input.payload`, not in `content[]` or at the top level. A body without `input.payload` returns `400 invalid_request_error`.

| Model ID | Mode | Output |
| --- | --- | --- |
| `wan-3-0-video` | text, first/last frame, references | `480P`, `720P`, `1080P` |
| `wan-3-0-stand`, `wan-3-0-prime` | text-to-video | `480P`, `720P`, `1080P` |
| `wan-3-0-stand-480p-sr`, `wan-3-0-prime-480p-sr` and their 720p / 1080p variants | text-to-video, rendered at the tier in the id and upscaled | the next tiers up, to 4K |
| `happywan-1.0`, `happywan-1.0-prime` and their `-480p-sr` / `-720p-sr` / `-1080p-sr` variants | reference video to video | as above |
| `wan-2-5-i2v-preview`, `wan-2-6-i2v-flash` | image-to-video (first frame in `img_url`) | see each model on the [pricing page](https://atptoken.ai/pricing/) |
| `wan-2-7-r2v` | reference-video-to-video (clip in `media` as `reference_video`) | 720P / 1080P; the reference clip's seconds are billed too |
| `wan-2-2-vivid`, `wan-2-2-i2v-lora` | image-to-video (first frame in `image`) | 480p / 720p |
| `wan-2-7-vivid` | image-to-video (first frame in `first_frame`) | `720P`, `1080P` |
| `wan-2-7-video-edit` | video edit | `720P`, `1080P` |

```bash
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -d '{
    "model": "wan-3-0-stand",
    "input": { "payload": {
      "prompt": "a paper boat drifting on still water",
      "resolution": "480P",
      "duration": 2
    } }
  }'
# → 202 { "id": "cgt_..." }
```

| Field (inside `input.payload`) | Values | Notes |
| --- | --- | --- |
| `prompt` | string | required |
| `image` | public HTTPS image URL | first frame for `wan-2-2-vivid` and `wan-2-2-i2v-lora`; the task fails with `key 'image' is required` when it is missing |
| `img_url` | public HTTPS image URL | first frame for `wan-2-5-i2v-preview` and `wan-2-6-i2v-flash`; sending `image` returns `400` at create |
| `first_frame` | public HTTPS image URL | first frame for `wan-2-7-vivid`; the task fails with `key 'first_frame' is required` when it is missing |
| `media` | `[{ "type": "reference_video", "url": "https://…mp4" }]` | the reference clip for `wan-2-7-r2v`; a flat `video` or `reference_video` key is refused with `… is not supported by this model`. The clip's seconds are added to the billed seconds |
| `resolution` | 480P, 720P, 1080P, 2K, 4K | the **output** tier: on the `-sr` ids this is the upscaled size, and it sets the price. The letter case follows the model: the Wan 3.0 ids take uppercase (480P); `wan-2-2-vivid` takes lowercase (480p) and fails on poll with `'resolution' is not one of [720p, 480p]` otherwise; `wan-2-7-vivid` takes uppercase (720P) |
| `duration` | whole seconds | the allowed values differ by model; an unsupported value is refused at create with `duration has an unsupported value for this model` |

- The pooled `wan-2-7-i2v` / `happyhorse-1.1-i2v` use `content[]` above, not `input.payload`.
- Everything else in `input.payload` is forwarded to the model as sent.
- Billing follows the delivered clip: video tokens = width × height × seconds × 25 ÷ 1024 at the output resolution's rate. A 480P request may render at 832×480 or 854×480, so the charge can differ slightly from the per-second price. On `happywan-1.0-prime`, the reference clip's seconds are billed too.
- Poll and download exactly as for the other video models: `GET /omni/media/v1/contents/generations/tasks/{id}` → `content.video_url`.

## Next steps

- [Video generation](https://atptoken.ai/docs/media-video.md) — Create, poll, download, billing and errors for every video model.
- [Seedance](https://atptoken.ai/docs/seedance-2-0.md) — The Seedance family.
- [Model discovery](https://atptoken.ai/docs/models.md) — List the models this key can use.

### wan-3-0-video fields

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
