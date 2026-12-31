# Wan 与 HappyHorse 视频生成

> Source: https://atptoken.ai/zh-cn/docs/wan/

`POST /omni/media/v1/contents/generations/tasks`

所有视频模型共用的创建、轮询、下载、计费与错误规则见[视频生成](https://atptoken.ai/zh-cn/docs/media-video.md)。

`wan-2-7-t2v`、`wan-2-7-i2v` 和 HappyHorse 的文生视频、图生视频、参考图模型用同一个端点和 `content[]` 写法，下面只列各模型的不同之处。**`happyhorse-1.0-video-edit` 是例外：它用另一个端点**（见下）。

| 模型 | 输入 | 时长 | 计费分辨率 | 端点 |
| --- | --- | --- | --- | --- |
| `wan-2-7-t2v` | 文本 | 2–15 秒 | 按请求，720p 或 1080p；不传则为 1080P | 统一 |
| `wan-2-7-i2v` | 文本 + 1 张 `first_frame` | 2–15 秒 | 按请求，720p 或 1080p；不传则为 1080P | 统一 |
| `happyhorse-1.1-t2v` | 文本 | 3–15 秒 | 按请求，720p 或 1080p | 统一 |
| `happyhorse-1.1-i2v` | 文本 + 1 张 `first_frame` | 3–15 秒 | 按请求，720p 或 1080p | 统一 |
| `happyhorse-1.1-r2v` | 文本 + 1–9 张 `reference_image` | 3–15 秒 | 按请求，720p 或 1080p | 统一 |
| `happyhorse-1.0-video-edit` | 1 个输入视频（3–60 秒）+ 最多 5 张参考图 | 和输入视频一致 | 按请求，720P 或 1080P | **video-synthesis** |

| 字段 | 可用值 | 说明 |
| --- | --- | --- |
| `resolution` | `720p`、`1080p`（小写） | 只有这两档 |
| `ratio` | `16:9` 等 | 与 `resolution` 搭配使用 |
| `duration` | 整数秒 | 范围见上表 |
| `watermark` | 布尔值 | |
| `seed` | 整数 | |
| `audio_setting` | | 只有 `-video-edit` |

> **有些模型可能暂时不可用**
>
> `wan-2-7-t2v`、`wan-2-7-i2v`、`happyhorse-1.1-t2v` 可能在创建时就返回 `404 not_found_error — upstream returned 404`。这是模型暂时不可用，不是请求写错了；不会创建任务，也不收费。需要文生视频时可以改用 `wan-3-0-video`（请求用 `input.payload`），或稍后再试。

> **wan-2-7 默认输出 1080P**
>
> `wan-2-7-t2v` 和 `wan-2-7-i2v` 请求 `720p` 时，按 720P 输出和计费。不传 `resolution` 会输出 1080P，并按 1080P 费率计费。需要 720P 的价格，请显式传 `720p`。

> **HappyHorse 只支持 720p 与 1080p**
>
> 传 `480p` 等于没传，会用模型的默认值：输出约为 1080P，按 1080P 费率计费。需要 720P 的价格，请显式传 `720p`。

## 文生视频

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

## 图生视频

加一个 `role: "first_frame"` 的图片内容块：

```text
"content": [
  { "type": "text", "text": "the subject turns slowly toward the camera" },
  { "type": "image_url", "image_url": { "url": "https://example.com/first.jpg" }, "role": "first_frame" }
]
```

## 参考图生视频

`happyhorse-1.1-r2v` 接受 1 到 9 张参考图，每张带 `role: "reference_image"`，在提示词里用 `[Image 1]`、`[Image 2]` 指代：

```text
"content": [
  { "type": "text", "text": "[Image 1] walks into the room shown in [Image 2]" },
  { "type": "image_url", "image_url": { "url": "https://example.com/person.jpg" }, "role": "reference_image" },
  { "type": "image_url", "image_url": { "url": "https://example.com/room.jpg" }, "role": "reference_image" }
]
```

## 视频编辑

`happyhorse-1.0-video-edit` **要用 video-synthesis 端点，不是统一端点。** 发到统一端点，创建时会返回 `400`，报错信息会提示改用这个端点，并把视频放在 `input.media[]`。创建后轮询 `GET /omni/media/v1/tasks/{id}`：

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

- `input.media[].type` 只接受 `video` 与 `reference_image`，URL 字段名是 `url`（不是 `video_url`）。
- **写错时，创建仍返回 `202`**，要到轮询时才报 `InvalidParameter`，例如 `InvalidParameter: Field required: input.media`。创建成功不代表请求内容正确。
- 输入视频和每张参考图都必须能免登录直接下载；有一个下载不了，任务就会以 `FAILED` 结束，报 `Failed to download …`，不计费。
- 这个端点的返回格式不同（`output.task_status`、`output.video_url`）；过期后是 `SUCCEEDED` + `video_url: null`。输出时长和输入视频一致，不由 `parameters.duration` 决定。
- 这个模型也可能在创建时返回 `404 not_found_error — upstream returned 404`，原因同上：暂时不可用，不收费。
- 权限、余额与计费规则和统一端点完全相同。

## 其他注意事项

- **水印**：HappyHorse **默认开启**，要关闭请传 `watermark: false`；Wan 2.7 默认关闭。
- **画面比例**：HappyHorse 除了通用比例，还支持 `4:5`、`5:4`、`9:21`。
- **提示词长度**：最多 5,000 字符（HappyHorse 中文最多 2,500 字）。
- 这些模型暂不支持 `generate_audio`。

## Wan 3.0 pro／prime 与 spicy：扁平请求

`wan-3-0-video-pro, wan-3-0-video-prime, wan-2-2-i2v-spicy, wan-2-7-i2v-spicy` **不支持 `content[]`**，`prompt` 和素材都放在顶层。`content` 数组会被忽略，请求内容变空，返回 `missing_prompt_or_image`。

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

**最容易写错的两处：音频字段叫 `audio`，不是 `generate_audio`；`resolution` 要大写。**

| 字段 | 可用值 | 默认 |
| --- | --- | --- |
| `prompt` | 字符串 | 必填 |
| `first_frame`、`last_frame` | 图片 URL | 首尾帧模式 |
| `reference_images` | 最多 10 个 URL | 参考素材模式 |
| `reference_videos`、`reference_audios` | 各最多 5 个 URL | 参考素材模式 |
| `resolution` | `480P, 720P, 1080P`；`-pro` 另有 `2K, 4K` | `480P` |
| `duration` | `-1`（用模型默认时长，有输入视频时通常和输入视频一样长），或 2–30 秒 | `4` |
| `ratio` | `16:9, 9:16, 4:3, 3:4, 1:1, adaptive` | `16:9` |
| `audio` | 布尔值 | `false` |
| `prompt_extend` | 布尔值 | `false` |

- 支持文生视频、首帧、首尾帧、参考图 + 参考音频、参考视频。
- 同一个请求只能用首尾帧模式**或**参考素材模式，不能混用。
- 传 `aspect_ratio`、`generate_audio`、`watermark` 或 `media` 会返回 `400 Extra inputs are not permitted`。

  `content` 会被忽略，`input` 会被展开到顶层，两个都不要用。
- 两个 spicy 模型和 `wan-3-0-video-pro`／`-prime` 用同一种扁平格式，字段名规则相同。
- **`wan-3-0-video-pro` 的 `480P` 和 `720P` 都按 `1080P` 的价格计费。**
- 默认是 `480P`，所以不填 `resolution` 也按 `1080P` 的价格付费。
- 同一个模型，`4K` 每秒比 `2K` 贵，价格见[模型页](https://atptoken.ai/zh-cn/models/wan-3-0-video-pro/)。
- `wan-3-0-video-prime` 带参考视频时，参考视频的秒数也计费。

## input.payload 格式：Wan 3.0 Standard 与 Prime、HappyWan 1.0、Wan 2.x Vivid

下表的模型把字段放在 `input.payload` 里，不用 `content[]`，也不放在顶层。请求里没有 `input.payload` 时返回 `400 invalid_request_error`。

| 模型 ID | 模式 | 输出 |
| --- | --- | --- |
| `wan-3-0-video` | 文生、首尾帧、参考素材生视频 | `480P`、`720P`、`1080P` |
| `wan-3-0-stand`、`wan-3-0-prime` | 文生视频 | `480P`、`720P`、`1080P` |
| `wan-3-0-stand-480p-sr`、`wan-3-0-prime-480p-sr` 及各自的 720p、1080p 版本 | 文生视频，先按模型 ID 里的分辨率生成，再超分 | 更高的档位，最高 4K |
| `happywan-1.0`、`happywan-1.0-prime` 及各自的 `-480p-sr`、`-720p-sr`、`-1080p-sr` | 参考视频生视频 | 同上 |
| `wan-2-5-i2v-preview`、`wan-2-6-i2v-flash` | 图生视频（首帧放 `img_url`） | 各模型见[价格页](https://atptoken.ai/zh-cn/pricing/) |
| `wan-2-7-r2v` | 参考视频生视频（视频放 `media`，type `reference_video`） | 720P、1080P；参考视频的秒数也计费 |
| `wan-2-2-vivid`、`wan-2-2-i2v-lora` | 图生视频（首帧放 `image`） | 480p、720p |
| `wan-2-7-vivid` | 图生视频（首帧放 `first_frame`） | `720P`、`1080P` |
| `wan-2-7-video-edit` | 视频编辑 | `720P`、`1080P` |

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

| 字段（在 `input.payload` 内） | 可用值 | 说明 |
| --- | --- | --- |
| `prompt` | 字符串 | 必填 |
| `image` | 公开的 HTTPS 图片 URL | `wan-2-2-vivid`、`wan-2-2-i2v-lora` 的首帧；没传时任务会失败，返回 `key 'image' is required` |
| `img_url` | 公开的 HTTPS 图片 URL | `wan-2-5-i2v-preview`、`wan-2-6-i2v-flash` 的首帧；传 `image` 会在创建时返回 `400` |
| `first_frame` | 公开的 HTTPS 图片 URL | `wan-2-7-vivid` 的首帧；没传时任务会失败，返回 `key 'first_frame' is required` |
| `media` | `[{ "type": "reference_video", "url": "https://…mp4" }]` | `wan-2-7-r2v` 的参考视频；直接写 `video` 或 `reference_video` 键会被拒绝，返回 `… is not supported by this model`。参考视频的秒数计入计费秒数 |
| `resolution` | 480P、720P、1080P、2K、4K | 指**输出**档位：`-sr` 模型填超分后的分辨率，价格也按它算。大小写因模型而异：Wan 3.0 各模型用大写（480P），`wan-2-2-vivid` 用小写（480p），写错会在轮询时失败，返回 `'resolution' is not one of [720p, 480p]`；`wan-2-7-vivid` 用大写（720P） |
| `duration` | 整数秒 | 各模型支持的值不同；不支持的值在创建时就被拒绝，返回 `duration has an unsupported value for this model` |

- `wan-2-7-i2v`、`happyhorse-1.1-i2v` 走前面的 `content[]` 写法，不用 `input.payload`。
- `input.payload` 里的其他字段会原样转发给模型。
- 按最终生成的视频计费：视频 token = 宽 × 高 × 秒数 × 25 ÷ 1024，再乘以输出分辨率的单价。480P 的实际输出可能是 832×480 或 854×480，所以扣费和每秒价格会略有出入。`happywan-1.0-prime` 的参考视频秒数也计费。
- 轮询和下载与其他视频模型相同：`GET /omni/media/v1/contents/generations/tasks/{id}` → `content.video_url`。

## 下一步

- [视频生成](https://atptoken.ai/zh-cn/docs/media-video.md) — 所有视频模型的创建、轮询、下载、计费与错误。
- [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0.md) — Seedance 系列模型。
- [模型查询](https://atptoken.ai/zh-cn/docs/models.md) — 列出这把密钥能用的模型。

### wan-3-0-video 的字段

`wan-3-0-video` 原来是扁平请求，现在改用 `input.payload`。旧写法会失败。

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

| 字段（在 `input.payload` 内） | 可用值 | 默认 |
| --- | --- | --- |
| `prompt` | 字符串 | `prompt` 和 `media` 至少要有一个 |
| `media` | `[{ "type": …, "url": … }]`；`type` 见下表 | — |
| `resolution` | `480P, 720P, 1080P` | `1080P` |
| `ratio` | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | `-1` 或 2–30 秒 | `5` |
| `audio` | 布尔值 | `true` |
| `seed` | `-1` 到 `2147483647` | `-1` |
| `watermark` | 布尔值 | `false` |
| `prompt_extend`、`prompt_extend_pro` | 布尔值 | `true`、`false` |

首尾帧和参考素材不能混用；`last_frame` 要和 `first_frame` 一起用。

参考图最多 10 张，参考视频与参考音频各最多 5 个；参考视频总长最多 15 秒，输入加输出最多 30 秒。`resolution` 不填是 `1080P`，想节省费用请明确指定。带参考视频时，参考视频的秒数也计费。

| 旧字段（顶层） | 新写法（`media` 的 `type`） |
| --- | --- |
| `first_frame` | `first_frame` |
| `last_frame` | `last_frame` |
| `reference_images` | `reference_image` |
| `reference_videos` | `reference_video` |
| `reference_audios` | `reference_audio` |

其他字段原样移进 `input.payload`。`media` 另外支持 `file` 和 `link`。

| 不填时的默认值 | 旧写法 | 现在 |
| --- | --- | --- |
| `resolution` | `480P` | `1080P` |
| `duration` | `4` | `5` |
| `ratio` | `16:9` | `adaptive` |
| `audio` | `false` | `true` |
| `prompt_extend` | `false` | `true` |
