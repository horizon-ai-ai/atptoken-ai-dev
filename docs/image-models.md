# Image models

> Source: https://atptoken.ai/docs/image-models/

`POST /omni/media/v1/images/generations/tasks`

Creating tasks, polling, and errors work the same for every image model; see [Image generation](https://atptoken.ai/docs/media-image.md).

## Parameters by model

### nano-banana family

Applies to `nano-banana`, `nano-banana-2`, `nano-banana-pro`, and the editing models `nano-banana-edit`, `nano-banana-2-edit`, `nano-banana-pro-edit`.

| Field | Type | Notes |
|---|---|---|
| prompt | string · Req | text prompt, also required on `-edit` models |
| aspect_ratio | string | `auto 21:9 16:9 3:2 4:3 5:4 1:1 4:5 3:4 2:3 9:16 4:1 1:4 8:1 1:8` |
| image_size | string | `1K` / `2K` / `4K`. **`-pro` and `-2` only**; also the billing tier |
| num_images | integer | 1–4. **`-pro` and `-2` only** |
| output_format | string | `jpeg` / `png` / `webp` |
| seed | number | `-1` for random |
| safety_tolerance | string | `1`–`6`, default `6` |
| enable_web_search | boolean | **`-pro` and `-2` only** |
| thinking_level | string | `minimal` / `high`. **`-2` only** |
| reference_assets | array | input images, `[{ "asset_type": "image", "url": "…" }]`, up to 14 on the `nano-banana-2` family and up to 10 on `nano-banana` and `nano-banana-pro`. **Required on `-edit` models**; see "Editing" below |

This family does not read `size`, `quality` or `n`.

Google is retiring `nano-banana` and `nano-banana-edit`; use the `-2` or `-pro` models for new work.

### qwen-image-3.0 / qwen-image-3.0-pro

These two models take their parameters in a **nested `parameters` object**. Top-level fields of the same name are silently ignored. `{"size": "1024*1024"}` does nothing; write `{"parameters": {"size": "1024*1024"}}`.

| Field (inside `parameters`) | Type | Notes |
|---|---|---|
| size | string | **asterisk** format `width*height`, e.g. `1024*1024`, not `1024x1024`. The area must be between 512×512 and 2560×2560; outside that the task fails with the actual area in the message. Also sets the billing tier (1k/2k/4k). Default 2048×2048 |
| n | integer | number of images; **each one is billed** |
| prompt_extend | boolean | **defaults to `true`**: the model rewrites your prompt (the response's `rewrite_status` is `success`). Send `false` to use your prompt as written |
| watermark | boolean | watermark |

```bash
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -d '{
    "model": "qwen-image-3.0",
    "prompt": "a red square on a white background",
    "parameters": { "size": "1024*1024", "n": 1, "prompt_extend": false }
  }'
# → 202 { "id": "img_..." }
```

### gpt-image-2 / gpt-image-2-edit

These models use the OpenAI Images field names:

| Field | Type | Notes |
|---|---|---|
| prompt | string · Req | text prompt |
| size | string | **x** format, e.g. `1024x1024` |
| quality | string | image quality |
| n | integer | number of images, default `1` |
| images | array | **`gpt-image-2-edit` only, required**: 1–4 input images shaped `[{ "image_url": "…" }]`; a public https URL or a data URI |
| output_format | string | `png` (default), `jpeg`, `webp` |

Both models are billed by token, not per image. OpenAI is retiring them; the shutdown date is on the [`gpt-image-2` page](https://atptoken.ai/models/gpt-image-2/).

### face-swap

This model is not on the pricing page, so check that it's in your project's list (`GET /v1/project/models`) before you use it. It **takes no text** and has three parameters:

| Field | Type | Notes |
|---|---|---|
| image | string | the base image whose face is replaced |
| face_image | string · Req | the face to swap in. When present, `prompt` is not needed |
| seed | number | random seed |

Sending only `image` without `face_image` does not make `prompt` optional: you get "prompt is required".

### Other image models

`qwen-image-edit-spicy` and `z-image-spicy` are not on the pricing page and have no documented parameter set. First check that the model is in your project's list (`GET /v1/project/models`).

Then send `model` + `prompt` (plus your input image) and read the response: a field the model recognizes but rejects returns a 4xx naming the field and its valid values. A successful request does not prove a field took effect, so compare the output.

### Qwen-Image 2.x, Wan 2.7 Image, Z-Image: payload ids

These ids take their fields inside `input.payload`. A top-level `prompt` is accepted when you create the task, but the task then fails and polling returns `input.payload must be an object`.

- `qwen-image-2.0`, `qwen-image-2.0-pro`
- `qwen-image-2.1-pro`, `qwen-image-2.1-turbo`
- `wan-2-7-image`, `wan-2-7-image-pro`
- `z-image-vivid`, `z-image-vivid-pro`

```bash
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -d '{
    "model": "z-image-vivid",
    "input": { "payload": { "prompt": "a small paper boat on a pond, watercolor" } }
  }'
# → 202 { "id": "img_..." }
```

Text-to-image needs only `prompt`; other fields in `input.payload` are forwarded to the model as sent. Each of these ids is billed at one price per image, regardless of output size, so `meters` reports a size tier but the tier does not change the charge. `qwen-image-edit-vivid` and `qwen-image-2.1-edit-vivid` are the editing ids of this group (one to three reference images, also inside `input.payload`).

## Editing: where the input image goes

Editing uses the same endpoint and flow, but **each model family puts the input image in a different place**:

| Model | Input image goes in | Shape |
| --- | --- | --- |
| `nano-banana-edit`, `nano-banana-2-edit`, `nano-banana-pro-edit` | top-level `reference_assets` | `[{ "asset_type": "image", "url": "…" }]`, up to 14 on `nano-banana-2-edit`, 10 on the other two; required |
| `qwen-image-3.0`, `qwen-image-3.0-pro` | a content block in `messages` | `{ "type": "image", "image": "<data URI or URL>" }`, **not** `image_url` |
| `gpt-image-2-edit` | top-level `images` | `[{ "image_url": "…" }]`, 1–4, required. **Do not use `reference_assets`**: the task is created but fails when you poll |
| `face-swap` | `image` and `face_image` | see the section above |

### nano-banana `-edit` models

> **Put input images in top-level `reference_assets`**
>
> Input images go in a **top-level `reference_assets` array of objects**: `[{ "asset_type": "image", "url": "…" }]`.
>
> - `content[]`, `image` and `image_url` are all rejected with `422 Invalid input.reference_assets: required.`
> - A plain array of URL strings is rejected as `Invalid input.reference_assets`.

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "nano-banana-pro-edit",
    "prompt": "Background: a sunlit marble kitchen counter. Preserve the product exactly — same shape, label text, colors and proportions as the reference.",
    "reference_assets": [
      { "asset_type": "image", "url": "https://example.com/product.png" }
    ],
    "aspect_ratio": "16:9",
    "image_size": "2K",
    "output_format": "png"
  }'
# → 202 { "id": "img_..." }
```

`prompt` is still required when editing with this family. A short instruction is enough.

**What `url` accepts** (image endpoint):

| Form | Image endpoint | Notes |
| --- | --- | --- |
| public `https://…` URL | works | must be fetchable by the upstream **without authentication** |
| `data:image/png;base64,…` | works | the whole payload travels in the request body, so keep the base64 under 2 MB; larger payloads can fail upstream |
| `asset://<id>` / `asset://<pid>.<id>` | **not supported** | every attempt fails at generation time with `provider_error / generation_failed` |

A `/v1/files` upload cannot be used here: its `an_<ulid>` is a chat file id, not a media reference, and `GET /v1/files/{id}` returns the file's bytes, not a URL. To use a local image, host it at a public `https://` URL, or send a small image as a `data:` URI. See [/v1/files](https://atptoken.ai/docs/files.md).

### qwen-image editing

qwen-image edits go through `messages`; parameters still go in `parameters`:

```json
{"model": "qwen-image-3.0",
 "parameters": {"size": "1024*1024", "n": 1, "prompt_extend": false},
 "messages": [{"role": "user", "content": [
   {"type": "image", "image": "data:image/png;base64,…"},
   {"type": "text",  "text": "make the square blue"}]}]}
```

- The image block is `{"type": "image", "image": …}`; these models don't accept the `image_url` shape.
- When you send `messages`, they are used as-is. If you also send `prompt`, it is appended as a separate final user message, so neither is dropped.

## Next steps

- [Image generation](https://atptoken.ai/docs/media-image.md) — Create, poll and errors for every image model.
- [Model discovery](https://atptoken.ai/docs/models.md) — List the models this key can use.
