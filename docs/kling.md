# Kling video generation

> Source: https://atptoken.ai/docs/kling/

`POST /omni/media/v1/contents/generations/tasks`

Creating tasks, polling, downloading, billing, and errors work the same for every video model; see [Video generation](https://atptoken.ai/docs/media-video.md).

Kling uses the same endpoint as Seedance. **The model name decides the operation and quality**: the suffix picks the operation, `standard` renders 720p and `pro` renders 1080p. Two exceptions: `-i2v` also takes a `resolution` field, and `-v2v` and `-video-edit` follow the source video.

| What you want | Models | Media |
| --- | --- | --- |
| Text-to-video | `kling-o3-standard` / `-pro`, `kling-v3-standard` / `-pro` | text only |
| Image-to-video | the models above plus `-i2v` | one `first_frame` |
| Reference images to video | `kling-o3-standard-reference` / `kling-o3-pro-reference` (1–6 images), `-reference-7` (7 images) | `reference_image` |
| New video using a source clip as reference | `kling-o3-standard-v2v`, `kling-o3-pro-v2v` | in `input`, see below |
| Edit a source clip | `kling-o3-standard-video-edit`, `kling-o3-pro-video-edit` | in `input`, see below |

Send media in `content[]`; the gateway converts it to the shape the model needs. Do not build `reference_assets` yourself (except for `-v2v` and `-video-edit`). Do not send `last_frame` for now.

| Field | Values | Default |
| --- | --- | --- |
| `prompt` (text block) | up to 2500 characters; required on `kling-v3-*` | |
| `ratio` | only `16:9`, `9:16`, `1:1` | `16:9` |
| `duration` | 3–15 s | `5` |
| `resolution` | `720p`, `1080p`; **read only by `-i2v`** | |
| `generate_audio` | boolean; `kling-o3-*` | `true` |
| `sound` | boolean; `kling-v3-standard`, `kling-v3-*-i2v` | `false` |
| `negative_prompt` | up to 1000 characters; `kling-v3-*` | |
| `cfg_scale` | 0–1; `kling-v3-standard` / `-standard-i2v` | `0.5` |
| `guidance_scale` | 0–1; `kling-v3-standard`, `kling-v3-*-i2v` | `0.5` |
| `multi_prompt` | array; `kling-o3-*` | |

Where the output differs from what you send:

- **The audio field differs by group.** o3 uses `generate_audio`, which **defaults to `true`**, so leaving it out adds a soundtrack; send `false` for a silent clip. v3 uses `sound`. `kling-v3-pro` has no audio field.
- **`-i2v` ignores `ratio`**; the input image sets the aspect ratio. Sending it has no effect and doesn't return an error.
- **`-reference-7` ignores `ratio` too**: ask for `16:9` and you get 960×960.
- **The listed price is for video without sound.** Prices are on the [pricing page](https://atptoken.ai/pricing/).
- To be sure, inspect the returned video or compare `resolved_params`.

## Text-to-video

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "kling-o3-standard",
    "content": [{ "type": "text", "text": "an orange cat walking slowly along the beach at sunset, steady tracking shot" }],
    "ratio": "16:9",
    "duration": 5,
    "generate_audio": false
  }'
# → 202 { "id": "cgt_..." }
```

## Image-to-video

```json
{
  "model": "kling-o3-standard-i2v",
  "content": [
    { "type": "text", "text": "the person slowly turns and smiles; keep the outfit and background unchanged" },
    { "type": "image_url", "image_url": { "url": "https://example.com/first.jpg" }, "role": "first_frame" }
  ],
  "resolution": "720p",
  "duration": 5
}
```

For Pro, switch to the Pro model ID and set `resolution` to `1080p`.

## Reference images to video

```json
{
  "model": "kling-o3-standard-reference",
  "content": [
    { "type": "text", "text": "the figure turns and walks away" },
    { "type": "image_url", "image_url": { "url": "https://example.com/figure.jpg" }, "role": "reference_image" }
  ],
  "ratio": "16:9",
  "duration": 3,
  "generate_audio": false
}
```

## Video-to-video and video editing

Pick the operation first: to **change this clip** (swap the background or an object, restyle it, keep the rest), use `-video-edit`; to **generate a new clip that uses the source for motion or content**, use `-v2v`.

Both put the request in **`input`**, not `content[]`. The source video must be at a public `https://` URL:

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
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
# → 202 { "id": "cgt_..." }
```

| Field (all inside `input`) | Values | Notes |
| --- | --- | --- |
| `prompt` | up to 2500 characters | Required |
| `reference_assets` | array | Required. Exactly one `source_video`; 0–4 reference images |
| `keep_original_sound` | boolean | Default `false`. Send `true` to keep the source audio |
| `duration` | 3–15 s | `-v2v` only; `5` when omitted |

To set how a new subject looks, add reference images, one entry each, and name them in the prompt, for example "the dog in Image 1":

```json
{ "role": "reference", "asset_type": "image", "url": "https://example.com/dog.jpg" }
```

**The output follows the source clip, not the standard/pro 720p/1080p rule.** Given a 1280×720, 3-second source: `-video-edit` returns 1280×720, 3 s (pro too); `-v2v` without `duration` returns 1280×720, 5 s.

**Put the change in the first sentence of the prompt.** Name the target and its new state, and cover what to keep in one sentence. Listing everything to preserve, or asking the new subject to match the old one's look, can make the model change nothing: the task still `succeeded` and you get the original back. `succeeded` does not mean the edit took effect; check the video.

These mistakes are rejected when you create the task. No task is created and nothing is billed:

- Video placed in `content[]` (with `role` `source_video` or `reference_video`) → `422 The parameter combination is not supported.`
- Reference image `role` written as `reference_image` or `image` → same error. Use `reference` here.

## Next steps

- [Video generation](https://atptoken.ai/docs/media-video.md) — Create, poll, download, billing and errors for every video model.
- [Seedance](https://atptoken.ai/docs/seedance-2-0.md) — The Seedance family.
- [Model discovery](https://atptoken.ai/docs/models.md) — List the models this key can use.
