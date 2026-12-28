# Kling 视频生成

> Source: https://atptoken.ai/zh-cn/docs/kling/

`POST /omni/media/v1/contents/generations/tasks`

所有视频模型共用的创建、轮询、下载、计费与错误规则见[视频生成](https://atptoken.ai/zh-cn/docs/media-video.md)。

Kling 和 Seedance 用相同的端点。**操作与画质由模型名称决定**：后缀决定操作，`standard` 输出 720p、`pro` 输出 1080p。有两种例外：`-i2v` 另有 `resolution` 字段；`-v2v`、`-video-edit` 的输出跟随原视频。

| 你要做什么 | 模型 | 素材 |
| --- | --- | --- |
| 文生视频 | `kling-o3-standard`、`-pro`、`kling-v3-standard`、`-pro` | 只有文字 |
| 图生视频 | 上述模型加 `-i2v` | 1 张 `first_frame` |
| 参考图生视频 | `kling-o3-standard-reference`、`kling-o3-pro-reference`（1–6 张图）、`-reference-7`（7 张图） | `reference_image` |
| 以原视频为参考生成新视频 | `kling-o3-standard-v2v`、`kling-o3-pro-v2v` | 放在 `input`，见下方 |
| 修改原视频 | `kling-o3-standard-video-edit`、`kling-o3-pro-video-edit` | 放在 `input`，见下方 |

素材用 `content[]` 传即可，Gateway 会转成模型要的格式，不要自己拼 `reference_assets`（`-v2v`、`-video-edit` 除外）。尾帧（`last_frame`）暂时不要传。

| 字段 | 可用值 | 默认 |
| --- | --- | --- |
| `prompt`（文本块） | 最长 2500 字；`kling-v3-*` 必填 | |
| `ratio` | 只有 `16:9`、`9:16`、`1:1` | `16:9` |
| `duration` | 3–15 秒 | `5` |
| `resolution` | `720p`、`1080p`；**只有 `-i2v` 支持这个字段** | |
| `generate_audio` | 布尔值；用于 `kling-o3-*` | `true` |
| `sound` | 布尔值；用于 `kling-v3-standard`、`kling-v3-*-i2v` | `false` |
| `negative_prompt` | 最长 1000 字；`kling-v3-*` | |
| `cfg_scale` | 0–1；`kling-v3-standard`、`-standard-i2v` | `0.5` |
| `guidance_scale` | 0–1；`kling-v3-standard`、`kling-v3-*-i2v` | `0.5` |
| `multi_prompt` | 数组；`kling-o3-*` | |

实际结果和你传的值不一样的地方：

- **两组模型的音频字段不同。** o3 用 `generate_audio`，**默认是 `true`**，不传就有音轨；要无声就传 `false`。v3 用 `sound`。`kling-v3-pro` 没有音频字段。
- **`-i2v` 不支持 `ratio`**，宽高比跟随输入图。传了不报错，但不生效。
- **`-reference-7` 也不支持 `ratio`**：传 `16:9`，实际输出 960×960。
- **价格页列的是无声视频的价格。** 见[价格页](https://atptoken.ai/zh-cn/pricing/)。
- 要确认就看返回的视频，或核对 `resolved_params`。

## 文生视频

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

## 图生视频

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

选 Pro 时换成 Pro 的模型 ID，并把 `resolution` 改成 `1080p`。

## 参考图生视频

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

## 视频转视频与视频编辑

先选操作：要**修改原视频**（换背景、换物体、改风格，其余保留）选 `-video-edit`；要**以原视频的动作或内容为参考，生成一段新视频**选 `-v2v`。

这两类的请求内容放在 **`input`** 里，不是 `content[]`。源视频要放在公开 `https://` URL：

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

| 字段（都在 `input` 里） | 可用值 | 说明 |
| --- | --- | --- |
| `prompt` | 最长 2500 字 | 必填 |
| `reference_assets` | 数组 | 必填。恰好一个 `source_video`；参考图 0–4 张 |
| `keep_original_sound` | 布尔值 | 默认 `false`。要保留原声就传 `true` |
| `duration` | 3–15 秒 | 只用于 `-v2v`；不传时为 `5` |

要指定新主体的外观，可以再加参考图，每张一项，在 prompt 里用“the dog in Image 1”来指代：

```json
{ "role": "reference", "asset_type": "image", "url": "https://example.com/dog.jpg" }
```

**输出跟随原视频，不按 standard、pro 的 720p、1080p 规则。** 传入一段 1280×720、3 秒的原视频：`-video-edit` 输出 1280×720、3 秒（pro 也一样）；`-v2v` 不传 `duration` 时输出 1280×720、5 秒。

**prompt 第一句写要改什么。** 写明修改对象和修改后的样子，需要保留的部分一句带过。如果逐项列出要保留的内容，或要求新主体符合旧主体的外观，模型可能判断成“什么都不改”：任务照样 `succeeded`，返回的还是原视频。`succeeded` 不代表修改生效，要看返回的视频。

这两类请求写错时，创建时就会被拒绝，不创建任务，也不收费：

- 视频放在 `content[]`（不论 `role` 是 `source_video` 还是 `reference_video`）→ `422 The parameter combination is not supported.`
- 参考图的 `role` 写成 `reference_image` 或 `image` → 同上。这里要写 `reference`。

## 下一步

- [视频生成](https://atptoken.ai/zh-cn/docs/media-video.md) — 所有视频模型的创建、轮询、下载、计费与错误。
- [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0.md) — Seedance 系列模型。
- [模型查询](https://atptoken.ai/zh-cn/docs/models.md) — 列出这把密钥能用的模型。
