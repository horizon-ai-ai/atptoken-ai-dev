# 图像模型参数

> Source: https://atptoken.ai/zh-cn/docs/image-models/

`POST /omni/media/v1/images/generations/tasks`

所有图像模型共用的创建、轮询与错误规则见[图像生成](https://atptoken.ai/zh-cn/docs/media-image.md)。

## 各模型的参数

### nano-banana 系列

适用于 `nano-banana`、`nano-banana-2`、`nano-banana-pro`，以及改图用的 `nano-banana-edit`、`nano-banana-2-edit`、`nano-banana-pro-edit`。

| 字段 | 类型 | 说明 |
|---|---|---|
| prompt | string · 必填 | 文字提示，`-edit` 系列也要传 |
| aspect_ratio | string | `auto 21:9 16:9 3:2 4:3 5:4 1:1 4:5 3:4 2:3 9:16 4:1 1:4 8:1 1:8` |
| image_size | string | `1K` / `2K` / `4K`。**只有 `-pro` 与 `-2` 支持**，也是计费档位 |
| num_images | integer | 1–4。**只有 `-pro` 与 `-2` 支持** |
| output_format | string | `jpeg` / `png` / `webp` |
| seed | number | `-1` 为随机 |
| safety_tolerance | string | `1`–`6`，默认 `6` |
| enable_web_search | boolean | **只有 `-pro` 与 `-2` 支持** |
| thinking_level | string | `minimal` / `high`。**只有 `-2` 支持** |
| reference_assets | array | 输入图，`[{ "asset_type": "image", "url": "…" }]`，`nano-banana-2` 系列最多 14 张，`nano-banana`、`nano-banana-pro` 系列最多 10 张。**`-edit` 系列必填**，见下方“改图”一节 |

这个系列不读 `size`、`quality`、`n`。

Google 将停用 `nano-banana` 和 `nano-banana-edit`，新项目请用 `-2` 或 `-pro`。

### qwen-image-3.0 / qwen-image-3.0-pro

这两个模型的参数要放在**嵌套的 `parameters` 对象**里，顶层的同名字段会被忽略，也不会报错。`{"size": "1024*1024"}` 没有作用，要写成 `{"parameters": {"size": "1024*1024"}}`。

| 字段（放在 `parameters` 内） | 类型 | 说明 |
|---|---|---|
| size | string | **星号**格式 `宽*高`，例如 `1024*1024`，不是 `1024x1024`。面积要在 512×512 到 2560×2560 之间，超出会失败，报错里会写明实际面积。也决定计费档位（1k/2k/4k）。不填时默认 2048×2048 |
| n | integer | 张数，**每张都计费** |
| prompt_extend | boolean | **默认 `true`**：模型会自动改写你的 prompt（响应的 `rewrite_status` 会是 `success`）。要按原文发送，请明确传 `false` |
| watermark | boolean | 水印 |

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

这两个模型使用 OpenAI Images 的字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| prompt | string · 必填 | 文字提示 |
| size | string | 用**字母 x** 分隔，例如 `1024x1024` |
| quality | string | 画质 |
| n | integer | 张数，默认 `1` |
| images | array | **只有 `gpt-image-2-edit`，必填**：输入图 1–4 张，格式为 `[{ "image_url": "…" }]`，可以传公开 https URL 或 data URI |
| output_format | string | `png`（默认）、`jpeg`、`webp` |

这两个模型按 token 计费，不按张数。OpenAI 将停用它们，停用日期见 [`gpt-image-2` 模型页](https://atptoken.ai/zh-cn/models/gpt-image-2/)。

### face-swap

这个模型不在价格页上，使用前先确认它在项目的清单里（`GET /v1/project/models`）。它**不接受文本输入**，参数只有三个：

| 字段 | 类型 | 说明 |
|---|---|---|
| image | string | 要换脸的底图 |
| face_image | string · 必填 | 要换上去的脸。传了它就不需要 `prompt` |
| seed | number | 随机种子 |

只传 `image`、不传 `face_image` 时，`prompt` 仍是必填，没传会返回“prompt is required”。

### 其他图像模型

`qwen-image-edit-spicy` 和 `z-image-spicy` 不在价格页上，也没有可查的参数表。先确认模型在项目的清单里（`GET /v1/project/models`）。

然后发送 `model` + `prompt`（加上你的输入图），查看响应。模型认识但不接受的字段会返回 4xx，并指出字段和合法值；请求成功不代表字段生效，要对比输出结果。

### Qwen-Image 2.x、Wan 2.7 Image、Z-Image：使用 payload 的模型

以下 id 的字段放在 `input.payload`。如果把 `prompt` 放在顶层，创建任务会成功，但轮询时任务会失败，返回 `input.payload must be an object`。

- `qwen-image-2.0`、`qwen-image-2.0-pro`
- `qwen-image-2.1-pro`、`qwen-image-2.1-turbo`
- `wan-2-7-image`、`wan-2-7-image-pro`
- `z-image-vivid`、`z-image-vivid-pro`

```bash
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -d '{
    "model": "z-image-vivid",
    "input": { "payload": { "prompt": "a small paper boat on a pond, watercolor" } }
  }'
# → 202 { "id": "img_..." }
```

文生图只需要 `prompt`；`input.payload` 里的其他字段原样转发给模型。这组 id 每张价格相同，不分输出尺寸；`meters` 虽然会返回一个尺寸档位，但不影响扣款。`qwen-image-edit-vivid`、`qwen-image-2.1-edit-vivid` 是这组里的改图 id（1–3 张参考图，同样放在 `input.payload`）。

## 改图：输入图放哪里

端点和流程相同，但**不同模型放输入图的位置完全不同**：

| 模型 | 输入图放哪里 | 格式 |
| --- | --- | --- |
| `nano-banana-edit`、`nano-banana-2-edit`、`nano-banana-pro-edit` | 顶层 `reference_assets` | `[{ "asset_type": "image", "url": "…" }]`，`nano-banana-2-edit` 最多 14 张、另两个最多 10 张，必填 |
| `qwen-image-3.0`、`qwen-image-3.0-pro` | `messages` 里的内容块 | `{ "type": "image", "image": "<data URI 或 URL>" }`，**不是** `image_url` |
| `gpt-image-2-edit` | 顶层 `images` | `[{ "image_url": "…" }]`，1–4 张，必填。**不要用 `reference_assets`**：创建会成功，但轮询时会失败 |
| `face-swap` | `image` 与 `face_image` | 见上一节 |

### nano-banana 的 `-edit` 系列

> **输入图要放在顶层 `reference_assets`**
>
> 输入图要放在**顶层 `reference_assets` 数组、元素是对象**：`[{ "asset_type": "image", "url": "…" }]`。
>
> - `content[]`、`image`、`image_url` 三种写法都会被拒绝，返回 `422 Invalid input.reference_assets: required.`
> - 传纯字符串数组也会被拒绝，返回 `Invalid input.reference_assets`。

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

这个系列改图时 `prompt` 仍是必填，写一句简短的指示即可。

**`url` 接受哪些形式**（图片端点）：

| 形式 | 图片端点 | 说明 |
| --- | --- | --- |
| 公开 `https://…` URL | 可用 | 供应商必须**无需验证**就能下载 |
| `data:image/png;base64,…` | 可用 | 整段内容都放在请求体里，base64 请控制在 2 MB 以内，过大可能在供应商失败 |
| `asset://<id>` 或 `asset://<pid>.<id>` | **不支持** | 每次都会在生成阶段失败，返回 `provider_error / generation_failed` |

`/v1/files` 上传的文件不能用在这里：它返回的 `an_<ulid>` 是 chat 用的文件 id，不是媒体引用，`GET /v1/files/{id}` 返回的也是文件内容，不是 URL。要用本地图片，请放到公开 `https://` URL，或把小图片编码成 `data:` URI 传入。见 [/v1/files](https://atptoken.ai/zh-cn/docs/files.md)。

### qwen-image 改图

qwen-image 改图用 `messages`，参数仍放在 `parameters`：

```json
{"model": "qwen-image-3.0",
 "parameters": {"size": "1024*1024", "n": 1, "prompt_extend": false},
 "messages": [{"role": "user", "content": [
   {"type": "image", "image": "data:image/png;base64,…"},
   {"type": "text",  "text": "make the square blue"}]}]}
```

- 输入图的内容块是 `{"type": "image", "image": …}`，这两个模型不支持 `image_url` 的写法。
- 传了 `messages` 就以它为准。如果同时传 `prompt`，`prompt` 会作为另一条 user 消息接在最后，两者都会保留。

## 下一步

- [图像生成](https://atptoken.ai/zh-cn/docs/media-image.md) — 所有图像模型的创建、轮询与错误。
- [模型查询](https://atptoken.ai/zh-cn/docs/models.md) — 列出这把密钥能用的模型。
