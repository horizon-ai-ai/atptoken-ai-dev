# input.payload fields for image, video and prompt models

> Source: https://atptoken.ai/docs/media-fields/

`POST /omni/media/v1/contents/generations/tasks`

These models take their fields in `input.payload`, and the request is forwarded to the model as sent. Models with identical fields share a section. Where neither `prompt` nor `media` is marked required, send at least one.

On ids ending in `-480p-sr`, `-720p-sr` or `-1080p-sr`, the size in the id is the generation size. `resolution` takes the upscaled output size.

## Video

Create: `POST /omni/media/v1/contents/generations/tasks`

### flashvsr

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `video` | string | yes | — | — |
| `target_resolution` | string | yes | `720p, 1080p, 2k, 4k` | `720p` |

### happywan-1.0

- `happywan-1.0`
- `happywan-1.0-prime`

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | `×0–70` | — |
| `media[].type` | string | yes | `first_frame, last_frame, reference_image, reference_video, reference_audio` | — |
| `media[].url` | string | yes | — | — |
| `resolution` | string | — | `480P, 720P, 1080P` | `1080P` |
| `ratio` | string | — | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | integer | — | `-1, integers 2–45` | `-1` |
| `audio` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `reference_task_type` | string | — | `auto, reference, edit, extend` | `auto` |
| `return_last_frame` | boolean | — | — | `false` |
| `output_format` | string | — | `mp4, mov` | `mp4` |

### happywan-1.0-1080p-sr

- `happywan-1.0-1080p-sr`
- `happywan-1.0-prime-1080p-sr`

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | `×0–70` | — |
| `media[].type` | string | yes | `first_frame, last_frame, reference_image, reference_video, reference_audio` | — |
| `media[].url` | string | yes | — | — |
| `resolution` | string | — | `2K, 4K` | `2K` |
| `ratio` | string | — | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | integer | — | `-1, integers 2–45` | `-1` |
| `audio` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `reference_task_type` | string | — | `auto, reference, edit, extend` | `auto` |
| `return_last_frame` | boolean | — | — | `false` |
| `output_format` | string | — | `mp4, mov` | `mp4` |

### happywan-1.0-480p-sr

- `happywan-1.0-480p-sr`
- `happywan-1.0-prime-480p-sr`

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | `×0–70` | — |
| `media[].type` | string | yes | `first_frame, last_frame, reference_image, reference_video, reference_audio` | — |
| `media[].url` | string | yes | — | — |
| `resolution` | string | — | `720P, 1080P, 2K, 4K` | `1080P` |
| `ratio` | string | — | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | integer | — | `-1, integers 2–45` | `-1` |
| `audio` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `reference_task_type` | string | — | `auto, reference, edit, extend` | `auto` |
| `return_last_frame` | boolean | — | — | `false` |
| `output_format` | string | — | `mp4, mov` | `mp4` |

### happywan-1.0-720p-sr

- `happywan-1.0-720p-sr`
- `happywan-1.0-prime-720p-sr`

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | `×0–70` | — |
| `media[].type` | string | yes | `first_frame, last_frame, reference_image, reference_video, reference_audio` | — |
| `media[].url` | string | yes | — | — |
| `resolution` | string | — | `1080P, 2K, 4K` | `1080P` |
| `ratio` | string | — | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | integer | — | `-1, integers 2–45` | `-1` |
| `audio` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `reference_task_type` | string | — | `auto, reference, edit, extend` | `auto` |
| `return_last_frame` | boolean | — | — | `false` |
| `output_format` | string | — | `mp4, mov` | `mp4` |

### wan-2-2-i2v-lora

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `image` | string | yes | — | — |
| `last_image` | string | — | — | — |
| `prompt` | string | yes | — | — |
| `resolution` | string | — | `480p, 720p` | `480p` |
| `duration` | integer | — | `1, 5, 8` | `5` |
| `seed` | integer | — | `0–2147483647` | — |
| `loras` | array | — | `×0–3` | — |
| `loras[].url` | string | yes | — | — |
| `loras[].scale` | number | yes | `0–4` | — |
| `high_noise_loras` | array | — | `×0–3` | — |
| `high_noise_loras[].url` | string | yes | — | — |
| `high_noise_loras[].scale` | number | yes | `0–4` | — |
| `low_noise_loras` | array | — | `×0–3` | — |
| `low_noise_loras[].url` | string | yes | — | — |
| `low_noise_loras[].scale` | number | yes | `0–4` | — |

### wan-2-2-vivid

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `image` | string | yes | — | — |
| `last_image` | string | — | — | — |
| `prompt` | string | yes | — | — |
| `duration` | integer | — | `5, 8` | `5` |
| `resolution` | string | — | `480p, 720p` | `480p` |
| `seed` | integer | — | `0–2147483647` | — |

### wan-2-5-i2v-preview

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `img_url` | string | yes | — | — |
| `prompt` | string | — | — | — |
| `negative_prompt` | string | — | — | — |
| `audio_url` | string | — | — | — |
| `resolution` | string | — | `480P, 720P, 1080P` | `1080P` |
| `duration` | integer | — | `5, 10` | `5` |
| `prompt_extend` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |

### wan-2-6-i2v-flash

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `img_url` | string | yes | — | — |
| `prompt` | string | — | — | — |
| `negative_prompt` | string | — | — | — |
| `audio_url` | string | — | — | — |
| `resolution` | string | — | `720P, 1080P` | `1080P` |
| `duration` | integer | — | `2–15` | `5` |
| `prompt_extend` | boolean | — | — | `true` |
| `shot_type` | string | — | `single, multi` | `single` |
| `audio` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |

### wan-2-7-r2v

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `media` | array | yes | `×1–6` | — |
| `media[].type` | string | yes | `reference_image, reference_video, first_frame` | — |
| `media[].url` | string | yes | — | — |
| `media[].reference_voice` | string | — | — | — |
| `prompt` | string | yes | — | — |
| `negative_prompt` | string | — | — | — |
| `resolution` | string | — | `720P, 1080P` | `1080P` |
| `ratio` | string | — | `16:9, 9:16, 1:1, 4:3, 3:4` | — |
| `duration` | integer | — | `2–15` | `5` |
| `prompt_extend` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |

### wan-2-7-video-edit

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `media` | array | yes | `×1–5` | — |
| `media[].type` | string | yes | `video, reference_image` | — |
| `media[].url` | string | yes | — | — |
| `prompt` | string | — | — | — |
| `negative_prompt` | string | — | — | — |
| `resolution` | string | — | `720P, 1080P` | `1080P` |
| `ratio` | string | — | `16:9, 9:16, 1:1, 4:3, 3:4` | — |
| `duration` | integer | — | `0, integers 2–10` | `0` |
| `audio_setting` | string | — | `auto, origin` | `auto` |
| `prompt_extend` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |

### wan-2-7-vivid

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | yes | — | — |
| `first_frame` | string | yes | — | — |
| `negative_prompt` | string | — | — | — |
| `driving_audio` | string | — | — | — |
| `resolution` | string | — | `720P, 1080P` | `1080P` |
| `duration` | integer | — | `2–15` | `5` |
| `prompt_extend` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |
| `audio` | boolean | — | — | `true` |

### wan-3-0-prime

- `wan-3-0-prime`
- `wan-3-0-stand`
- `wan-3-0-video`

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | — | — |
| `media[].type` | string | yes | `reference_image, reference_video, reference_audio, file, link, first_frame, last_frame` | — |
| `media[].url` | string | yes | — | — |
| `resolution` | string | — | `480P, 720P, 1080P` | `1080P` |
| `ratio` | string | — | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | integer | — | `-1 / 2–30` | `5` |
| `audio` | boolean | — | — | `true` |
| `seed` | integer | — | `-1–2147483647` | `-1` |
| `watermark` | boolean | — | — | `false` |
| `prompt_extend` | boolean | — | — | `true` |
| `prompt_extend_pro` | boolean | — | — | `false` |

### wan-3-0-prime-1080p-sr

- `wan-3-0-prime-1080p-sr`
- `wan-3-0-stand-1080p-sr`

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | — | — |
| `media[].type` | string | yes | `reference_image, reference_video, reference_audio, file, link, first_frame, last_frame` | — |
| `media[].url` | string | yes | — | — |
| `resolution` | string | — | `2K, 4K` | `2K` |
| `ratio` | string | — | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | integer | — | `-1 / 2–30` | `5` |
| `audio` | boolean | — | — | `true` |
| `seed` | integer | — | `-1–2147483647` | `-1` |
| `watermark` | boolean | — | — | `false` |
| `prompt_extend` | boolean | — | — | `true` |
| `prompt_extend_pro` | boolean | — | — | `false` |

### wan-3-0-prime-480p-sr

- `wan-3-0-prime-480p-sr`
- `wan-3-0-stand-480p-sr`

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | — | — |
| `media[].type` | string | yes | `reference_image, reference_video, reference_audio, file, link, first_frame, last_frame` | — |
| `media[].url` | string | yes | — | — |
| `resolution` | string | — | `720P, 1080P, 2K, 4K` | `1080P` |
| `ratio` | string | — | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | integer | — | `-1 / 2–30` | `5` |
| `audio` | boolean | — | — | `true` |
| `seed` | integer | — | `-1–2147483647` | `-1` |
| `watermark` | boolean | — | — | `false` |
| `prompt_extend` | boolean | — | — | `true` |
| `prompt_extend_pro` | boolean | — | — | `false` |

### wan-3-0-prime-720p-sr

- `wan-3-0-prime-720p-sr`
- `wan-3-0-stand-720p-sr`

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | — | — |
| `media[].type` | string | yes | `reference_image, reference_video, reference_audio, file, link, first_frame, last_frame` | — |
| `media[].url` | string | yes | — | — |
| `resolution` | string | — | `1080P, 2K, 4K` | `1080P` |
| `ratio` | string | — | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | integer | — | `-1 / 2–30` | `5` |
| `audio` | boolean | — | — | `true` |
| `seed` | integer | — | `-1–2147483647` | `-1` |
| `watermark` | boolean | — | — | `false` |
| `prompt_extend` | boolean | — | — | `true` |
| `prompt_extend_pro` | boolean | — | — | `false` |

### wan-animate

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `image` | string | yes | — | — |
| `video` | string | yes | — | — |
| `mode` | string | yes | `animate, replace` | `animate` |
| `resolution` | string | yes | `480p, 720p` | `480p` |
| `prompt` | string | — | — | — |
| `seed` | integer | — | `0–2147483647` | — |

## Image

Create: `POST /omni/media/v1/images/generations/tasks`

### head-swap

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `image` | string | yes | — | — |
| `head_image` | string | yes | — | — |
| `seed` | integer | — | `0–2147483647` | `0` |

### qwen-image-2.0

- `qwen-image-2.0`
- `qwen-image-2.0-pro`

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | yes | — | — |
| `image` | string / array | — | `×1–3` | — |
| `size` | string | — | `width*height` | — |
| `n` | integer | — | `1–6` | `1` |
| `negative_prompt` | string | — | — | — |
| `prompt_extend` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |

### qwen-image-2.1-edit-vivid

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `image` | string | yes | — | — |
| `prompt` | string | yes | — | — |
| `image_2` | string | — | — | — |
| `image_3` | string | — | — | — |
| `seed` | integer | — | — | — |

### qwen-image-2.1-pro

- `qwen-image-2.1-pro`
- `qwen-image-2.1-turbo`

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | yes | — | — |
| `image` | string / array | — | `×1–10` | — |
| `size` | string | — | `width*height` | — |
| `n` | integer | — | `1–6` | `1` |
| `prompt_extend` | boolean | — | — | `true` |
| `prompt_extend_mode` | string | — | `direct, agent` | `direct` |
| `enable_thinking` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |

### qwen-image-edit-vivid

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `image` | string | yes | — | — |
| `prompt` | string | yes | — | — |
| `seed` | integer | — | `0–2147483647` | `0` |
| `image_2` | string | — | — | — |
| `image_3` | string | — | — | — |

### wan-2-7-image

- `wan-2-7-image`
- `wan-2-7-image-pro`

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | yes | — | — |
| `image` | string / array | — | `×1–9` | — |
| `bbox_list` | array | — | `×0–9` | — |
| `enable_sequential` | boolean | — | — | `false` |
| `size` | string | — | `1K, 2K, width*height` | `2K` |
| `n` | integer | — | `1–12` | — |
| `thinking_mode` | boolean | — | — | `true` |
| `color_palette` | array | — | `×3–10` | — |
| `color_palette[].hex` | string | yes | — | — |
| `color_palette[].ratio` | string | yes | — | — |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |

### z-image-vivid

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | yes | — | — |
| `width` | integer | — | `256–1536` | `1024` |
| `height` | integer | — | `256–1536` | `1536` |
| `seed` | integer | — | `0–2147483647` | `0` |

### z-image-vivid-pro

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `prompt` | string | yes | — | — |
| `width` | integer | — | `256–2560` | `1024` |
| `height` | integer | — | `256–2560` | `1024` |
| `seed` | integer | — | `0–2147483647` | `0` |
| `prompt_extend` | boolean | — | — | `false` |

## Prompt

Create: `POST /omni/media/v1/prompts/generations/tasks`

### berry-0.2-pro-prompt

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `text` | string | yes | — | — |
| `image` | string | yes | — | — |

### zimage-1.0-pro-prompt

| Field | Type | Required | Values | Default |
| --- | --- | --- | --- | --- |
| `text` | string | yes | — | — |

## Next steps

- [Image generation](https://atptoken.ai/docs/media-image.md) — Create, poll and errors for every image model.
- [Model discovery](https://atptoken.ai/docs/models.md) — List the models this key can use.
