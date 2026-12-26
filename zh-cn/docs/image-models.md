# 图像模型

> Source: https://atptoken.ai/zh-cn/docs/image-models/

`POST /omni/media/v1/images/generations/tasks`

所有图像模型共用的建立、轮询与错误规则见[图像生成](https://atptoken.ai/zh-cn/docs/media-image/)。

## 各模型的参数

### nano-banana 系列

适用 `nano-banana`、`nano-banana-2`、`nano-banana-pro`，以及改图用的 `nano-banana-edit`、`nano-banana-2-edit`、`nano-banana-pro-edit`。

| 栏位 | 型别 | 说明 |
|---|---|---|
| prompt | string · 必填 | 文字提示，`-edit` 系列也要带 |
| aspect_ratio | string | `auto 21:9 16:9 3:2 4:3 5:4 1:1 4:5 3:4 2:3 9:16 4:1 1:4 8:1 1:8` |
| image_size | string | `1K` / `2K` / `4K`。**只有 `-pro` 与 `-2` 支持**，也是计费档位 |
| num_images | integer | 1–4。**只有 `-pro` 与 `-2` 支持** |
| output_format | string | `jpeg` / `png` / `webp` |
| seed | number | `-1` 为随机 |
| safety_tolerance | string | `1`–`6`，默认 `6` |
| enable_web_search | boolean | **只有 `-pro` 与 `-2` 支持** |
| thinking_level | string | `minimal` / `high`。**只有 `-2` 支持** |
| reference_assets | array | 输入图，`[{ "asset_type": "image", "url": "…" }]`，`nano-banana-2` 系列最多 14 张，`nano-banana`、`nano-banana-pro` 系列最多 10 张。**`-edit` 系列必填**，见下方「改图」一节 |

这个系列不读 `size`、`quality`、`n`。

### qwen-image-3.0 / qwen-image-3.0-pro

这两个是**唯一参数不放顶层**的模型：只读巢状的 `parameters` 物件，顶层的同名栏位会被安静忽略。`{"size": "1024*1024"}` 没有作用，要写成 `{"parameters": {"size": "1024*1024"}}`。

| 栏位（放在 `parameters` 内） | 型别 | 说明 |
|---|---|---|
| size | string | **星号**格式 `宽*高`，例如 `1024*1024`，不是 `1024x1024`。面积要在 512×512 到 2560×2560 之间，超出会失败并指名实际面积。也决定计费档位（1k/2k/4k）。不填默认 2048×2048 |
| n | integer | 张数，**每张都计费** |
| prompt_extend | boolean | **默认 `true`**：模型会自动改写你的 prompt（回应的 `rewrite_status` 会是 `success`）。要照原文送，明确给 `false` |
| watermark | boolean | 浮水印 |

```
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

这两个读 OpenAI Images 的栏位：

| 栏位 | 型别 | 说明 |
|---|---|---|
| prompt | string · 必填 | 文字提示 |
| size | string | **叉号**格式，例如 `1024x1024` |
| quality | string | 画质 |
| n | integer | 张数，默认 `1` |
| images | array | **只有 `gpt-image-2-edit`，必填**：输入图 1–4 张，形状 `[{ "image_url": "…" }]`，可放公开 https 网址或 data URI |
| output_format | string | `png`（默认）、`jpeg`、`webp` |

### face-swap

这个模型**不吃文字**，参数只有三个：

| 栏位 | 型别 | 说明 |
|---|---|---|
| image | string | 要被换脸的底图 |
| face_image | string · 必填 | 要换上去的脸。有它就不需要 `prompt` |
| seed | number | 随机种子 |

只送 `image`、没有 `face_image` 时，不会免除 `prompt`，会得到「prompt is required」。

### 其他图像模型

`qwen-image-edit-spicy`、`wan-2-7-image`、`wan-2-7-pro-image`、`z-image-spicy` 没有可查的参数表。做法是：先送 `model` + `prompt`（加上你的输入图），再读回应。模型认得但不接受的栏位会回 4xx 并指名栏位与合法值；请求成功不代表栏位生效，要比对输出。

### Qwen-Image 2.x、Wan 2.7 Image、Z-Image：payload 一组

下列 id 的栏位放在 `input.payload`。把 `prompt` 放顶层建立时会收，但轮询时任务会失败并回 `input.payload must be an object`。

- `qwen-image-2.0`、`qwen-image-2.0-pro`
- `qwen-image-2.1-pro`、`qwen-image-2.1-turbo`
- `wan2.7-image`、`wan2.7-image-pro`
- `zimage_vivid`、`z_image_vivid_pro`

```
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -d '{
    "model": "zimage_vivid",
    "input": { "payload": { "prompt": "a small paper boat on a pond, watercolor" } }
  }'
# → 202 { "id": "img_..." }
```

文生图只需要 `prompt`；`input.payload` 里的其他栏位原样转给模型。这组 id 每张同一价、不分输出尺寸，所以 `meters` 会回一个尺寸档位，但档位不影响扣款。`qwen_image_edit_vivid`、`qwen_image2.1_edit_vivid` 是这组的改图 id（1–3 张参考图，同样放 `input.payload`）。

## 改图：输入图放哪里

同一个端点、同一个流程，但**不同模型放输入图的位置完全不同**：

| 模型 | 输入图放哪里 | 形状 |
| --- | --- | --- |
| `nano-banana-edit`、`nano-banana-2-edit`、`nano-banana-pro-edit` | 顶层 `reference_assets` | `[{ "asset_type": "image", "url": "…" }]`，`nano-banana-2-edit` 最多 14 张、另两个最多 10 张，必填 |
| `qwen-image-3.0`、`qwen-image-3.0-pro` | `messages` 里的 content block | `{ "type": "image", "image": "<data URI 或 URL>" }`，**不是** `image_url` |
| `gpt-image-2-edit` | 顶层 `images` | `[{ "image_url": "…" }]`，1–4 张，必填。**不要用 `reference_assets`**：建立会成功，但轮询时才失败 |
| `face-swap` | `image` 与 `face_image` | 见上一节 |

### nano-banana 的 `-edit` 系列

> **输入图要放在顶层 `reference_assets`**
>
> 输入图要放在**顶层 `reference_assets` 阵列、元素是物件**：`[{ "asset_type": "image", "url": "…" }]`。
>
> - `content[]`、`image`、`image_url` 三种写法都会被挡 `422 Invalid input.reference_assets: required.`
> - 给一个纯字串阵列也会被挡 `Invalid input.reference_assets`。

```
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: img-edit-001" \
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

这个系列改图时仍然必填 `prompt`。带一句简短指示就够。

**`url` 接受哪些形式**（图片端点）：

| 形式 | 图片端点 | 说明 |
| --- | --- | --- |
| 公开 `https://…` URL | 可用 | 上游必须能**免验证**抓取 |
| `data:image/png;base64,…` | 可用 | 整段内容都塞在 request body，base64 请控制在 2 MB 以内，过大可能在上游失败 |
| `asset://<id>`／`asset://<pid>.<id>` | **不支持** | 每次都在生成阶段失败，回 `provider_error / generation_failed` |

`/v1/files` 上传的文件不能用在这里：它回的 `an_<ulid>` 是 chat 用的文件 id，不是媒体引用，`GET /v1/files/{id}` 回传的也是文件内容，不是 URL。要用本机图片，请放到公开 `https://` URL，或把小图片编码成 `data:` URI 传入。见 [/v1/files](https://atptoken.ai/zh-cn/docs/files/)。

### qwen-image 改图

qwen-image 改图走 `messages`，参数照样放在 `parameters`：

```
{"model": "qwen-image-3.0",
 "parameters": {"size": "1024*1024", "n": 1, "prompt_extend": false},
 "messages": [{"role": "user", "content": [
   {"type": "image", "image": "data:image/png;base64,…"},
   {"type": "text",  "text": "make the square blue"}]}]}
```

- 输入图的 block 是 `{"type": "image", "image": …}`，这两个模型不收 `image_url` 的形状。
- 送了 `messages` 就以你的为准。若同时送 `prompt`，`prompt` 会接在最后成为另一则 user 消息，两者都不会被丢掉。

## 下一步

- [图像生成](https://atptoken.ai/zh-cn/docs/media-image/) — 所有图像模型的建立、轮询与错误。
- [模型查询](https://atptoken.ai/zh-cn/docs/models/) — 列出这把密钥能用的模型。
