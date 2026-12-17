# Kling 影片生成

> Source: https://atptoken.ai/zh-cn/docs/kling/

`POST /omni/media/v1/contents/generations/tasks`

所有影片模型共用的建立、轮询、下载、计费与错误规则见[影片生成](https://atptoken.ai/zh-cn/docs/media-video/)。

Kling 用和 Seedance 相同的端点。**操作与画质由模型名称决定，不是由参数决定**：`standard` 输出 720p、`pro` 输出 1080p（`-v2v`、`-video-edit` 例外）；后缀决定操作。

| 你要做什么 | 模型 | 素材 |
| --- | --- | --- |
| 文生影片 | `kling-o3-standard`／`-pro`、`kling-v3-standard`／`-pro` | 只有文字 |
| 图生影片 | 上述模型加 `-i2v` | 1 张 `first_frame` |
| 参考图生影片 | `kling-o3-standard-reference`／`kling-o3-pro-reference`（1–6 张图）、`-reference-7`（7 张图） | `reference_image` |
| 拿原片当参考生新片 | `kling-o3-standard-v2v`、`kling-o3-pro-v2v` | 放在 `input`，见下方 |
| 修改原片 | `kling-o3-standard-video-edit`、`kling-o3-pro-video-edit` | 放在 `input`，见下方 |

素材用 `content[]` 送就好，gateway 会转成模型要的格式，不要自己组 `reference_assets`（`-v2v`、`-video-edit` 除外）。尾帧（`last_frame`）请先不要送。

| 栏位 | 可用值 | 默认 |
| --- | --- | --- |
| `prompt`（文字区块） | 最长 2500 字；`kling-v3-*` 必填 | |
| `ratio` | 只有 `16:9`、`9:16`、`1:1` | `16:9` |
| `duration` | 3–15 秒 | `5` |
| `resolution` | `720p`、`1080p`；**只有 `-i2v` 吃这个栏位** | |
| `generate_audio` | 布林值；`kling-o3-*` 用 | `true` |
| `sound` | 布林值；`kling-v3-standard`、`kling-v3-*-i2v` 用 | `false` |
| `negative_prompt` | 最长 1000 字；`kling-v3-*` | |
| `cfg_scale` | 0–1；`kling-v3-standard`／`-standard-i2v` | `0.5` |
| `guidance_scale` | 0–1；`kling-v3-standard`、`kling-v3-*-i2v` | `0.5` |
| `multi_prompt` | 阵列；`kling-o3-*` | |

和你送的值不一样的地方：

- **音讯栏位两群不同。** o3 用 `generate_audio`，**默认是 `true`**，不送就有音轨；要无声就送 `false`。v3 用 `sound`。`kling-v3-pro` 没有音讯栏位。
- **`-i2v` 不吃 `ratio`**，长宽比跟著输入图。送了不报错，但不生效。
- **`-reference-7` 也不套用 `ratio`**：要 `16:9`，实际输出 960×960。
- 要确定就看回来的影片，或比对 `resolved_params`。

## 文生影片

```
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: kling-job-001" \
  -d '{
    "model": "kling-o3-standard",
    "content": [{ "type": "text", "text": "an orange cat walking slowly along the beach at sunset, steady tracking shot" }],
    "ratio": "16:9",
    "duration": 5,
    "generate_audio": false
  }'
# → 202 { "id": "cgt_..." }
```

## 图生影片

```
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

## 参考图生影片

```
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

## 影片转影片与影片编辑

先选操作：要**改这支原片**（换背景、换物件、改风格，其余保留）选 `-video-edit`；要**拿原片当动作或内容参考，生一支新片**选 `-v2v`。

这两类的请求放在 **`input`**，不是 `content[]`。来源影片要放在公开 `https://` 网址：

```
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
# → 202 { "id": "cgt_..." }
```

| 栏位（都在 `input` 里） | 可用值 | 说明 |
| --- | --- | --- |
| `prompt` | 最长 2500 字 | 必填 |
| `reference_assets` | 阵列 | 必填。恰好一个 `source_video`；参考图 0–4 张 |
| `keep_original_sound` | 布林值 | 默认 `false`。要保留原片声音送 `true` |
| `duration` | 3–15 秒 | 只有 `-v2v`；不送时 `5` |

要指定新主体的长相，再加参考图，每张一个项目，在 prompt 里用「the dog in Image 1」指名它：

```
{ "role": "reference", "asset_type": "image", "url": "https://example.com/dog.jpg" }
```

**输出跟著原片，不照 standard／pro 的 720p／1080p 规则。** 给一支 1280×720、3 秒的原片：`-video-edit` 输出 1280×720、3 秒（pro 也一样）；`-v2v` 不送 `duration` 时输出 1280×720、5 秒。

**prompt 第一句写要改什么。** 点名目标、说出新状态，保留只用一句带过。逐项列出要保留的东西，或要求新主体符合旧主体的外观，模型可能判断成「什么都不改」：任务照样 `succeeded`，回来的还是原片。`succeeded` 不代表修改生效，要看回来的影片。

这两类写错时在建立就被拒，不建立任务、不收费：

- 影片放在 `content[]`（不论 `role` 是 `source_video` 还是 `reference_video`）→ `422 The parameter combination is not supported.`
- 参考图的 `role` 写成 `reference_image` 或 `image` → 同上。这里要写 `reference`。

## 下一步

- [影片生成](https://atptoken.ai/zh-cn/docs/media-video/) — 所有影片模型的建立、轮询、下载、计费与错误。
- [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0/) — Seedance 家族。
- [模型查询](https://atptoken.ai/zh-cn/docs/models/) — 列出这把密钥能用的模型。
