# 图像、视频、提示词模型的 input.payload 字段

> Source: https://atptoken.ai/zh-cn/docs/media-fields/

`POST /omni/media/v1/contents/generations/tasks`

这些模型的字段都放在 `input.payload`，请求原样转发给模型。字段相同的模型合并成一节。`prompt` 和 `media` 都没标必填的模型，两者至少要有一个。

以 `-480p-sr`、`-720p-sr`、`-1080p-sr` 结尾的 id，ID 里的分辨率是生成分辨率；`resolution` 要填超分后的输出尺寸。

## 视频

创建任务: `POST /omni/media/v1/contents/generations/tasks`

### flashvsr

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `video` | string | 是 | — | — |
| `target_resolution` | string | 是 | `720p, 1080p, 2k, 4k` | `720p` |

### happywan-1.0

- `happywan-1.0`
- `happywan-1.0-prime`

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | `×0–70` | — |
| `media[].type` | string | 是 | `first_frame, last_frame, reference_image, reference_video, reference_audio` | — |
| `media[].url` | string | 是 | — | — |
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

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | `×0–70` | — |
| `media[].type` | string | 是 | `first_frame, last_frame, reference_image, reference_video, reference_audio` | — |
| `media[].url` | string | 是 | — | — |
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

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | `×0–70` | — |
| `media[].type` | string | 是 | `first_frame, last_frame, reference_image, reference_video, reference_audio` | — |
| `media[].url` | string | 是 | — | — |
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

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | `×0–70` | — |
| `media[].type` | string | 是 | `first_frame, last_frame, reference_image, reference_video, reference_audio` | — |
| `media[].url` | string | 是 | — | — |
| `resolution` | string | — | `1080P, 2K, 4K` | `1080P` |
| `ratio` | string | — | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | integer | — | `-1, integers 2–45` | `-1` |
| `audio` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `reference_task_type` | string | — | `auto, reference, edit, extend` | `auto` |
| `return_last_frame` | boolean | — | — | `false` |
| `output_format` | string | — | `mp4, mov` | `mp4` |

### wan-2-2-i2v-lora

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `image` | string | 是 | — | — |
| `last_image` | string | — | — | — |
| `prompt` | string | 是 | — | — |
| `resolution` | string | — | `480p, 720p` | `480p` |
| `duration` | integer | — | `1, 5, 8` | `5` |
| `seed` | integer | — | `0–2147483647` | — |
| `loras` | array | — | `×0–3` | — |
| `loras[].url` | string | 是 | — | — |
| `loras[].scale` | number | 是 | `0–4` | — |
| `high_noise_loras` | array | — | `×0–3` | — |
| `high_noise_loras[].url` | string | 是 | — | — |
| `high_noise_loras[].scale` | number | 是 | `0–4` | — |
| `low_noise_loras` | array | — | `×0–3` | — |
| `low_noise_loras[].url` | string | 是 | — | — |
| `low_noise_loras[].scale` | number | 是 | `0–4` | — |

### wan-2-2-vivid

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `image` | string | 是 | — | — |
| `last_image` | string | — | — | — |
| `prompt` | string | 是 | — | — |
| `duration` | integer | — | `5, 8` | `5` |
| `resolution` | string | — | `480p, 720p` | `480p` |
| `seed` | integer | — | `0–2147483647` | — |

### wan-2-5-i2v-preview

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `img_url` | string | 是 | — | — |
| `prompt` | string | — | — | — |
| `negative_prompt` | string | — | — | — |
| `audio_url` | string | — | — | — |
| `resolution` | string | — | `480P, 720P, 1080P` | `1080P` |
| `duration` | integer | — | `5, 10` | `5` |
| `prompt_extend` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |

### wan-2-6-i2v-flash

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `img_url` | string | 是 | — | — |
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

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `media` | array | 是 | `×1–6` | — |
| `media[].type` | string | 是 | `reference_image, reference_video, first_frame` | — |
| `media[].url` | string | 是 | — | — |
| `media[].reference_voice` | string | — | — | — |
| `prompt` | string | 是 | — | — |
| `negative_prompt` | string | — | — | — |
| `resolution` | string | — | `720P, 1080P` | `1080P` |
| `ratio` | string | — | `16:9, 9:16, 1:1, 4:3, 3:4` | — |
| `duration` | integer | — | `2–15` | `5` |
| `prompt_extend` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |

### wan-2-7-video-edit

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `media` | array | 是 | `×1–5` | — |
| `media[].type` | string | 是 | `video, reference_image` | — |
| `media[].url` | string | 是 | — | — |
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

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | 是 | — | — |
| `first_frame` | string | 是 | — | — |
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

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | — | — |
| `media[].type` | string | 是 | `reference_image, reference_video, reference_audio, file, link, first_frame, last_frame` | — |
| `media[].url` | string | 是 | — | — |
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

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | — | — |
| `media[].type` | string | 是 | `reference_image, reference_video, reference_audio, file, link, first_frame, last_frame` | — |
| `media[].url` | string | 是 | — | — |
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

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | — | — |
| `media[].type` | string | 是 | `reference_image, reference_video, reference_audio, file, link, first_frame, last_frame` | — |
| `media[].url` | string | 是 | — | — |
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

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | — | — | — |
| `media` | array | — | — | — |
| `media[].type` | string | 是 | `reference_image, reference_video, reference_audio, file, link, first_frame, last_frame` | — |
| `media[].url` | string | 是 | — | — |
| `resolution` | string | — | `1080P, 2K, 4K` | `1080P` |
| `ratio` | string | — | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | integer | — | `-1 / 2–30` | `5` |
| `audio` | boolean | — | — | `true` |
| `seed` | integer | — | `-1–2147483647` | `-1` |
| `watermark` | boolean | — | — | `false` |
| `prompt_extend` | boolean | — | — | `true` |
| `prompt_extend_pro` | boolean | — | — | `false` |

### wan-animate

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `image` | string | 是 | — | — |
| `video` | string | 是 | — | — |
| `mode` | string | 是 | `animate, replace` | `animate` |
| `resolution` | string | 是 | `480p, 720p` | `480p` |
| `prompt` | string | — | — | — |
| `seed` | integer | — | `0–2147483647` | — |

## 图像

创建任务: `POST /omni/media/v1/images/generations/tasks`

### head-swap

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `image` | string | 是 | — | — |
| `head_image` | string | 是 | — | — |
| `seed` | integer | — | `0–2147483647` | `0` |

### qwen-image-2.0

- `qwen-image-2.0`
- `qwen-image-2.0-pro`

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | 是 | — | — |
| `image` | string / array | — | `×1–3` | — |
| `size` | string | — | `width*height` | — |
| `n` | integer | — | `1–6` | `1` |
| `negative_prompt` | string | — | — | — |
| `prompt_extend` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |

### qwen-image-2.1-edit-vivid

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `image` | string | 是 | — | — |
| `prompt` | string | 是 | — | — |
| `image_2` | string | — | — | — |
| `image_3` | string | — | — | — |
| `seed` | integer | — | — | — |

### qwen-image-2.1-pro

- `qwen-image-2.1-pro`
- `qwen-image-2.1-turbo`

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | 是 | — | — |
| `image` | string / array | — | `×1–10` | — |
| `size` | string | — | `width*height` | — |
| `n` | integer | — | `1–6` | `1` |
| `prompt_extend` | boolean | — | — | `true` |
| `prompt_extend_mode` | string | — | `direct, agent` | `direct` |
| `enable_thinking` | boolean | — | — | `true` |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |

### qwen-image-edit-vivid

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `image` | string | 是 | — | — |
| `prompt` | string | 是 | — | — |
| `seed` | integer | — | `0–2147483647` | `0` |
| `image_2` | string | — | — | — |
| `image_3` | string | — | — | — |

### wan-2-7-image

- `wan-2-7-image`
- `wan-2-7-image-pro`

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | 是 | — | — |
| `image` | string / array | — | `×1–9` | — |
| `bbox_list` | array | — | `×0–9` | — |
| `enable_sequential` | boolean | — | — | `false` |
| `size` | string | — | `1K, 2K, width*height` | `2K` |
| `n` | integer | — | `1–12` | — |
| `thinking_mode` | boolean | — | — | `true` |
| `color_palette` | array | — | `×3–10` | — |
| `color_palette[].hex` | string | 是 | — | — |
| `color_palette[].ratio` | string | 是 | — | — |
| `watermark` | boolean | — | — | `false` |
| `seed` | integer | — | `0–2147483647` | — |

### z-image-vivid

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | 是 | — | — |
| `width` | integer | — | `256–1536` | `1024` |
| `height` | integer | — | `256–1536` | `1536` |
| `seed` | integer | — | `0–2147483647` | `0` |

### z-image-vivid-pro

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `prompt` | string | 是 | — | — |
| `width` | integer | — | `256–2560` | `1024` |
| `height` | integer | — | `256–2560` | `1024` |
| `seed` | integer | — | `0–2147483647` | `0` |
| `prompt_extend` | boolean | — | — | `false` |

## 提示词

创建任务: `POST /omni/media/v1/prompts/generations/tasks`

### berry-0.2-pro-prompt

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `text` | string | 是 | — | — |
| `image` | string | 是 | — | — |

### zimage-1.0-pro-prompt

| 字段 | 类型 | 必填 | 可用值 | 默认 |
| --- | --- | --- | --- | --- |
| `text` | string | 是 | — | — |

## 下一步

- [图像生成](https://atptoken.ai/zh-cn/docs/media-image.md) — 所有图像模型的创建、轮询与错误。
- [模型查询](https://atptoken.ai/zh-cn/docs/models.md) — 列出这把密钥能用的模型。
