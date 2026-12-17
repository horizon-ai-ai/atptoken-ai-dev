# Wan 与 HappyHorse 影片生成

> Source: https://atptoken.ai/zh-cn/docs/wan/

`POST /omni/media/v1/contents/generations/tasks`

所有影片模型共用的建立、轮询、下载、计费与错误规则见[影片生成](https://atptoken.ai/zh-cn/docs/media-video/)。

`wan-2-7-t2v`／`wan-2-7-i2v` 与 HappyHorse 的文生／图生／参考图模型用同一个端点与 `content[]` 写法，以下只列各模型特有之处。**`happyhorse-1.0-video-edit` 是例外：它用另一个端点**（见下）。

| 模型 | 输入 | 时长 | 计费解析度 | 端点 |
| --- | --- | --- | --- | --- |
| `wan-2-7-t2v` | 文字 | 2–15 秒 | **一律 1080P**（见注意事项） | 统一 |
| `wan-2-7-i2v` | 文字 + 1 张 `first_frame` | 2–15 秒 | **一律 1080P**（见注意事项） | 统一 |
| `happyhorse-1.1-t2v` | 文字 | 3–15 秒 | 依请求 720p／1080p | 统一 |
| `happyhorse-1.1-i2v` | 文字 + 1 张 `first_frame` | 3–15 秒 | 依请求 720p／1080p | 统一 |
| `happyhorse-1.1-r2v` | 文字 + 1–9 张 `reference_image` | 3–15 秒 | 依请求 720p／1080p | 统一 |
| `happyhorse-1.0-video-edit` | 1 支来源影片（3–60 秒）+ 最多 5 张参考图 | 依来源影片长度 | 依请求 720P／1080P | **video-synthesis** |

| 栏位 | 可用值 | 说明 |
| --- | --- | --- |
| `resolution` | `720p`、`1080p`（小写） | 只有这两阶 |
| `ratio` | `16:9` 等 | 与 `resolution` 搭配使用 |
| `duration` | 整数秒 | 范围见上表 |
| `watermark` | 布林值 | |
| `seed` | 整数 | |
| `audio_setting` | | 只有 `-video-edit` |

> **有些模型可能暂时无法服务**
>
> `wan-2-7-t2v`、`wan-2-7-i2v`、`happyhorse-1.1-t2v` 可能在建立时就回 `404 not_found_error — upstream returned 404`。这是模型暂时无法服务，不是写错；不会建立任务，也不收费。要文字生影片可改用 `wan-2-7-video`（同样的 `content[]` 写法），或稍后再试。

> **wan-2-7 不论请求解析度皆输出 1080P**
>
> `wan-2-7-t2v`／`wan-2-7-i2v` 即使请求 `720p` 仍回传 1080P 影片，且计费依实际产出计算——5 秒影片会以 1080P 费率计价。请以 1080P 估算预算；若需要 720P 价位请改用 `happyhorse-1.1-*`。

> **HappyHorse 只支持 720p 与 1080p**
>
> 送 `480p` 等于没送，会用模型自己的默认：约 1080P 产出、按 1080P 费率计费。需要 720P 价位请明确送 `720p`。

## 文生影片

```
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: hh-job-001" \
  -d '{
    "model": "happyhorse-1.1-t2v",
    "content": [{ "type": "text", "text": "a horse galloping across a green field" }],
    "resolution": "720p", "ratio": "16:9", "duration": 5,
    "watermark": false
  }'
# → 202 { "id": "cgt_..." }
```

## 图生影片

加一个 `role: "first_frame"` 的图片区块：

```
"content": [
  { "type": "text", "text": "the subject turns slowly toward the camera" },
  { "type": "image_url", "image_url": { "url": "https://example.com/first.jpg" }, "role": "first_frame" }
]
```

## 参考图生影片

`happyhorse-1.1-r2v` 接受 1 至 9 张参考图，每张带 `role: "reference_image"`，在 prompt 中以 `[Image 1]`、`[Image 2]` 指代：

```
"content": [
  { "type": "text", "text": "[Image 1] walks into the room shown in [Image 2]" },
  { "type": "image_url", "image_url": { "url": "https://example.com/person.jpg" }, "role": "reference_image" },
  { "type": "image_url", "image_url": { "url": "https://example.com/room.jpg" }, "role": "reference_image" }
]
```

## 影片编辑

`happyhorse-1.0-video-edit` **要用 video-synthesis 端点，不是统一端点。** 送到统一端点会在建立时回 `400`，消息要你改用这个端点、把影片放在 `input.media[]`。建立后轮询 `GET /omni/media/v1/tasks/{id}`：

```
curl https://api.atptoken.ai/omni/media/v1/services/aigc/video-generation/video-synthesis \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: my-stable-key-123" \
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

- `input.media[].type` 只接受 `video` 与 `reference_image`，网址栏位名为 `url`（不是 `video_url`）。
- **写错时建立仍回 `202`**，错误要等轮询才以 `InvalidParameter` 出现，例如 `InvalidParameter: Field required: input.media`。建立成功不代表内容正确。
- 来源影片与每一张参考图都必须能免登录直接下载；任一个抓不到时任务会以 `FAILED`＋`Failed to download …` 结束且不计费。
- 这个端点回自己的格式（`output.task_status`、`output.video_url`）；过期后是 `SUCCEEDED` + `video_url: null`。输出长度依来源影片，不是 `parameters.duration`。
- 这个模型也可能在建立时回 `404 not_found_error — upstream returned 404`，意思同上：暂时无法服务，不收费。
- 权限、余额与计费规则跟统一端点完全相同。

## 其他模型特性

- **浮水印**：HappyHorse 浮水印**默认开启**——需传 `watermark: false` 关闭；Wan 2.7 默认关闭。
- **画面比例**：HappyHorse 在共用清单之外另支持 `4:5`、`5:4`、`9:21`、`21:9`。
- **Prompt 长度**：5,000 字元（HappyHorse 中文 2,500 字）。
- 这些模型尚未支持 `generate_audio`。

## Wan 3.0 与 spicy：扁平请求

`wan-3-0-video, wan-3-0-video-pro, wan-3-0-video-prime, wan-2-2-i2v-spicy, wan-2-7-i2v-spicy` **不吃 `content[]`**，`prompt` 和素材都放在顶层。`content` 阵列会被丢掉；丢掉后内容变空，会回 `missing_prompt_or_image`。

```
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: wan3-job-001" \
  -d '{
    "model": "wan-3-0-video",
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

**最容易写错的两处：音讯栏位叫 `audio`，不是 `generate_audio`；`resolution` 要大写。**

| 栏位 | 可用值 | 默认 |
| --- | --- | --- |
| `prompt` | 字串 | 必填 |
| `first_frame`、`last_frame` | 图片 URL | 首尾帧模式 |
| `reference_images` | 最多 10 个 URL | 参考素材模式 |
| `reference_videos`、`reference_audios` | 各最多 5 个 URL | 参考素材模式 |
| `resolution` | `480P, 720P, 1080P`；`-pro` 另有 `2K, 4K` | `480P` |
| `duration` | `-1`（用模型默认长度，有输入影片时通常跟著影片），或 2–30 秒 | `4` |
| `ratio` | `16:9, 9:16, 4:3, 3:4, 1:1, adaptive` | `16:9` |
| `audio` | 布林值 | `false` |
| `prompt_extend` | 布林值 | `false` |

- 支持文生影片、首帧、首尾帧、参考图＋参考音讯、参考影片。
- 同一个请求只能用首尾帧模式**或**参考素材模式，不能混用。
- 送 `aspect_ratio`、`generate_audio`、`watermark` 或 `media` 会回 `400 Extra inputs are not permitted`。

  `content` 会被丢掉，`input` 会被拆开并到顶层，都不要用。
- 两个 spicy 模型跟 `wan-3-0-video*` 同一种扁平格式，栏位名规则相同。

## 下一步

- [影片生成](https://atptoken.ai/zh-cn/docs/media-video/) — 所有影片模型的建立、轮询、下载、计费与错误。
- [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0/) — Seedance 家族。
- [模型查询](https://atptoken.ai/zh-cn/docs/models/) — 列出这把密钥能用的模型。
