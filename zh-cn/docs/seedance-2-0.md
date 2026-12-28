# Seedance 视频生成

> Source: https://atptoken.ai/zh-cn/docs/seedance-2-0/

`POST /omni/media/v1/contents/generations/tasks`

Seedance 系列支持文生视频、图生视频、首帧与尾帧控制、参考图、参考视频与参考音频，也可以同时生成音频。所有 Seedance 模型共用[视频生成](https://atptoken.ai/zh-cn/docs/media-video.md)的端点与 `content[]` 格式：创建任务、轮询到终态、下载 `content.video_url`。不确定选哪个时，用 `seedance-2-0`。

## 选模型

| 模型 ID | 适合 | 分辨率 | 时长 | 素材怎么传 |
| --- | --- | --- | --- | --- |
| `seedance-2-0` | 通用 | `480p`、`720p`、`1080p`、`4k` | 4–15 秒 | 公开 URL 或素材 |
| `seedance-2-0-fast` | 速度优先 | `480p`、`720p` | 4–15 秒 | **只能用公开 URL** |
| `seedance-2-0-mini` | 控制成本 | `480p`、`720p` | 4–15 秒 | 取决于素材组合，见下文 |
| `seedance-2-5` | 素材较多、时长较长 | `480p`、`720p`、`1080p` | `-1`，或 4–30 秒 | 公开 URL 或素材 |

> **先确认这把密钥能用哪些模型**
>
> 用创建任务时的同一把密钥调用 `GET https://api.atptoken.ai/v1/project/models`，返回项目能用的完整清单（`/v1/models` 只列对话模型）。项目没有权限的模型，创建任务时返回 `403`，不收费。
>
> 模型 ID 是 `seedance-2-0-mini`。`seedance-2-mini` 不是它的别名，传了会返回 `400 InvalidParameter`。

## 支持的生成模式

| 模式 | 要传什么 |
| --- | --- |
| 文生视频 | 只传文本内容块 |
| 图生视频 | 一个 `role: "first_frame"` 的图片内容块 |
| 首帧与尾帧 | 分别带 `first_frame` 与 `last_frame` 的图片内容块 |
| 参考素材 | 一个或多个 `reference_image`、`reference_video` 或 `reference_audio` 内容块 |
| 生成音频 | `generate_audio: true` |

首尾帧模式和参考素材模式的作用不同：首帧就是视频的第一个画面；参考图只用来参考外观、风格或角色，不会成为第一个画面。

### 各模型支持的素材组合

| 模型 | 支持的组合（纯文本都支持，未列出） |
| --- | --- |
| `seedance-2-0` | 首帧；首帧 + 尾帧；参考图；参考图 + 参考音频；参考视频；图 + 视频 + 音频全模态 |
| `seedance-2-0-fast` | 首帧；首帧 + 尾帧；参考图（都用公开 URL） |
| `seedance-2-0-mini` | 首帧（公开 URL）；首帧 + 尾帧（素材）；最多 3 张参考图（公开 URL） |
| `seedance-2-5` | 只传参考音频；首帧 + 尾帧；参考图；参考图 + 参考音频；参考视频 |

### 素材数量上限

| 模型 | 图 | 视频 | 音频 |
| --- | --- | --- | --- |
| `seedance-2-0`、`-fast`、`-mini` | 9 | 3 | 3，**不能单独使用** |
| `seedance-2-5` | 30 | 10 | 10，**可以只有音频** |

### 素材的 role 取值

| `role` | 内容块类型 | 用途 |
| --- | --- | --- |
| `first_frame` | `image_url` | 视频的起始画面。 |
| `last_frame` | `image_url` | 视频的结尾画面。 |
| `reference_image` | `image_url` | 外观、风格或角色参考。 |
| `reference_video` | `video_url` | 动作或风格参考。 |
| `reference_audio` | `audio_url` | 声音参考。只有 `seedance-2-5` 可以只传参考音频。 |

## 参数

| 字段 | 可用值 | 默认 | 说明 |
| --- | --- | --- | --- |
| `model` | 见上文“选模型” | | 必填。 |
| `content` | 文本，可以再加素材内容块 | | 必填。 |
| `resolution` | 因模型而异，见上文“选模型” | `480p` | `480p` 适合低成本测试。只有 `seedance-2-0` 支持 `4k`；fast、mini 版最高 `720p`。 |
| `ratio` | `16:9, 9:16, 4:3, 3:4, 1:1, 21:9, adaptive` | `16:9` | 有首帧时的用法见下文。 |
| `duration` | 整数秒，见上文“选模型” | `4` | 只测功能时用 `4` 秒，花费最少。`seedance-2-5` 可以传 `-1`，由模型决定时长，有输入视频时通常和输入视频一样长；按实际输出秒数计费。 |
| `generate_audio` | `true`、`false` | `false` | 要求模型同时生成音轨。 |
| `return_last_frame` | `true`、`false` | | 启用后，完成的任务会多返回 `content.last_frame_url`。 |
| `output_format` | `mp4`、`mov` | `mp4` | 仅 `seedance-2-5`。 |

### 有首帧时，画面比例怎么决定

- **`seedance-2-0` 系列（含 fast、mini）：输出比例由 `ratio` 决定，不是由首帧决定。** `ratio` 默认 `16:9`，所以竖版首帧不指定比例时，会生成横版视频（480p 时 864×496），画面被重新构图。传 `ratio: "adaptive"`，输出就和首帧比例一致（竖版首帧 → 496×864）。
- **`seedance-2-5`：** 带首尾帧时**不要传 `ratio`**。没有首尾帧时可以传，例如 `ratio: "16:9"`。

## 素材怎么传

`content[].image_url.url` 可以放公开 `https://` URL、base64 data URI（`data:image/jpeg;base64,…`），或素材 API 返回的 `asset://…`（`AssetUri`）。用 data URI 时如果模型返回 `invalid_parameters`，请改用公开 URL。素材怎么登记、常见错误和排队规则，见[视频生成](https://atptoken.ai/zh-cn/docs/media-video.md)的“素材怎么传”。

| 模型 | 公开 URL | 素材（`asset://`） |
| --- | --- | --- |
| `seedance-2-0` | 可以 | 可以 |
| `seedance-2-0-mini` | 首帧、参考图 | 首帧 + 尾帧 |
| `seedance-2-0-fast` | 只能用公开 URL | 不支持，返回 `422 this asset's upstream does not serve the requested model` |
| `seedance-2-5` | 可以 | 可以 |

`/v1/files` 的文件 ID（`an_…`）不是素材地址，传进来会返回 `400`。

> **素材名称最多 64 个字符**
>
> 在 `seedance-2-0`、`seedance-2-0-mini` 上登记素材时，如果 `name` 超过 64 个字符，登记仍会返回 200，但 `assets/get` 会返回失败（`InvalidParameter.Name`），创建任务时报 `ATP_ASSET_FAILED`。
>
> 这不是偶发错误，缩短 `name` 即可，不用改用公开 URL。

### 真人照片

真人照片用公开 URL 传时，可能被拒绝并返回 `400 … may contain real person`。这时把同一张图登记成素材，改传 `AssetUri`，不需要核身。`seedance-2-0-fast` 不能用素材，所以**真人照片和 `-fast` 不能一起用**，请改用 `seedance-2-0` 或 `seedance-2-5`。产品要求核身时，流程见[视频生成](https://atptoken.ai/zh-cn/docs/media-video.md)的“真人照片”。

## 示例

以下示例都请求同一个端点：

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  --data-binary @request.json
# → 202 { "id": "cgt_..." }
```

把下列任一段存成 `request.json`。网络中断后重发同一个请求时，沿用同一个 `Idempotency-Key`；生成新视频时换一个新的 key。

### 文生视频

```json
{
  "model": "seedance-2-0",
  "content": [
    { "type": "text", "text": "A cinematic tracking shot of Taipei at night, neon reflections, smooth camera motion" }
  ],
  "resolution": "480p",
  "ratio": "16:9",
  "duration": 4,
  "generate_audio": false
}
```

### 图生视频

```json
{
  "model": "seedance-2-0",
  "content": [
    { "type": "text", "text": "Animate this product shot with a slow premium studio push-in." },
    { "type": "image_url", "image_url": { "url": "https://example.com/product.jpg" }, "role": "first_frame" }
  ],
  "resolution": "720p",
  "ratio": "adaptive",
  "duration": 4,
  "generate_audio": false,
  "return_last_frame": true
}
```

`"ratio": "adaptive"` 不要删掉，原因见上文“画面比例怎么决定”。

### 首帧与尾帧（Seedance 2.5）

```json
{
  "model": "seedance-2-5",
  "content": [
    { "type": "text", "text": "Create a smooth transition from morning to night with consistent camera framing." },
    { "type": "image_url", "image_url": { "url": "https://example.com/morning.jpg" }, "role": "first_frame" },
    { "type": "image_url", "image_url": { "url": "https://example.com/night.jpg" }, "role": "last_frame" }
  ],
  "resolution": "720p",
  "duration": 6,
  "generate_audio": false,
  "output_format": "mp4"
}
```

这里特意不传 `ratio`，原因见上文“画面比例怎么决定”。

### 参考图加参考视频

```json
{
  "model": "seedance-2-0",
  "content": [
    { "type": "text", "text": "The character from the reference image dances with the motion of the reference video." },
    { "type": "image_url", "image_url": { "url": "https://example.com/character.jpg" }, "role": "reference_image" },
    { "type": "video_url", "video_url": { "url": "https://example.com/motion.mp4" }, "role": "reference_video" }
  ],
  "resolution": "480p",
  "ratio": "16:9",
  "duration": 4,
  "generate_audio": false
}
```

## 获取结果

```bash
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks/cgt_xxx \
  -H "Authorization: Bearer $ATP_API_KEY"
```

持续轮询，直到 `status` 变成 `succeeded`、`failed`、`cancelled` 或 `expired`。成功时从 `content.video_url` 下载视频。完整的 Python 代码见[视频生成](https://atptoken.ai/zh-cn/docs/media-video.md)的“Python 示例”。

这个 URL 在 **24 小时**后失效：状态仍是 `succeeded`，但 `video_url` 变成 `null`，并带上 `expired: true`。请在失效前保存到自己的存储空间。

## 计费

视频按视频 token（video tokens）计费，任务进入终态后按实际用量结算：

```text
video_tokens = (in_dur + out_dur) × W × H × fps ÷ 1024
```

`in_dur` 是输入视频秒数、`out_dur` 是输出秒数。模型返回了用量时，以返回的为准。任务失败不计费。想用最少的费用跑通一次完整流程，可以用 `480p`、`duration: 4`、`generate_audio: false`。

**输出视频的每秒价格 · 480p**

| 项目 | USD / s |
|---|---:|
| seedance-2-0 | $0.07 |
| seedance-2-0-fast | $0.0538 |

## 下一步

- [视频生成](https://atptoken.ai/zh-cn/docs/media-video.md) — 端点说明，包括 `url` 支持的格式、素材 API 和错误码。
- [价格](https://atptoken.ai/zh-cn/docs/pricing-model.md) — 各类模型怎么计费。
- [点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md) — 用量怎么换算成点数并扣除。
