# /v1/embeddings

> Source: https://atptoken.ai/zh-cn/docs/embeddings/

`POST /v1/embeddings`

一次同步调用把文本、图片、音频或视频转成向量。请求格式沿用 OpenAI 的 embeddings 接口，官方 `openai` SDK 改一下 base URL 就能用。Embedding 只按**输入 token** 计费，没有输出费用。费率见[价格页](https://atptoken.ai/zh-cn/pricing/)。

## 请求

`input` 是一个字符串或一个数组；数组里的每个元素各返回一个向量，顺序与发送时相同。字符串按文本处理。图片、音频或视频要传对象，不能传字符串，见“输入类型”。

```curl
curl https://api.atptoken.ai/v1/embeddings \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemini-embedding-2-text",
    "input": ["first passage", "second passage"]
  }'
```

```Python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])
r = client.embeddings.create(
    model="gemini-embedding-2-text",
    input=["first passage", "second passage"],
)
print(len(r.data), len(r.data[0].embedding))
```

```Node.js
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });
const r = await client.embeddings.create({
  model: "gemini-embedding-2-text",
  input: ["first passage", "second passage"],
});
console.log(r.data.length, r.data[0].embedding.length);
```

## 参数

只有 `model` 与 `input` 必填。

| 字段 | 类型 | 说明 |
|---|---|---|
| model | string · 必填 | 下方表格里的向量模型 id，项目必须有这个模型的权限。 |
| input | string、object，或两者组成的数组 · 必填 | 要转成向量的内容。字符串表示文本；对象表示一个内容片段（`inlineData` 或 `fileData`），或带 `parts` 数组的完整内容。传数组时，按顺序为每个元素返回一个向量。 |
| dimensions | integer | 向量长度。传模型支持的值（见表格）可以得到较短的向量；不传则用模型的原生长度。 |
| encoding_format | string | 默认 `float`。`text-embedding-3-*` 也接受 `base64`。 |
| user | string | 供你自己追踪用的标识字符串，不影响结果。 |

## 响应

```json
{
  "object": "list",
  "model": "gemini-embedding-2-text",
  "data": [
    { "object": "embedding", "index": 0, "embedding": [0.0123, -0.0456, ...] },
    { "object": "embedding", "index": 1, "embedding": [0.0078, 0.0211, ...] }
  ],
  "usage": { "prompt_tokens": 11, "total_tokens": 11 }
}
```

- `data[].index` 是该元素在 `input` 里的位置。
- `usage.prompt_tokens` 是计费用量，等于请求里所有元素的总和。
- 一次请求里的元素要么全部成功，要么全部失败：任何一个元素失败，整个请求都会返回错误，不计费。

## 模型

| 模型 | 原生维度 | `dimensions` | 每个元素的输入 |
|---|---|---|---|
| gemini-embedding-2-text | 3072 | 128 到 3072 | 文本，最多 8,192 token |
| gemini-embedding-2-image | 3072 | 128 到 3072 | 图片（PNG、JPEG、WebP、BMP、HEIC、HEIF、AVIF），最多 6 张 |
| gemini-embedding-2-audio | 3072 | 128 到 3072 | 音频（MP3、WAV），最长 180 秒 |
| gemini-embedding-2-video | 3072 | 128 到 3072 | 视频（MP4、MPEG），最长 120 秒 |
| text-embedding-3-large | 3072 | 3072 以内任意值 | 仅支持文本，最多 8,192 token |
| text-embedding-3-small | 1536 | 1536 以内任意值 | 仅支持文本，最多 8,192 token |

四个 Gemini id 是同一个模型，按内容类型分开计费。生成的向量都在同一个 3072 维空间里，所以不同 id 的向量可以互相比较，例如用文本匹配图片、用查询匹配视频。各 id 的费率见[价格页](https://atptoken.ai/zh-cn/pricing/)。

### 长度上限

- **`text-embedding-3-*`：** 每个元素最多 8,192 个 token。超过时整个请求返回 `400`，不会截断内容。上限按元素分别计算，所以一个请求里可以放两个各 5,000 token 的元素。
- **`gemini-embedding-2-*`：** 同一个请求的所有元素合计最多 8,192 个 token，超出的内容会被截断，不会报错。

## 输入类型

`input` 的每个元素是以下类型之一：

| 元素 | 格式 | 转换结果 |
|---|---|---|
| 字符串 | `"a passage of text"` | 一个文本片段 |
| 内嵌数据 | `{ "inlineData": { "mimeType": "image/png", "data": "<base64>" } }` | 一个包含文件数据的片段 |
| 文件引用 | `{ "fileData": { "mimeType": "image/png", "fileUri": "https://…" } }` | 一个由模型自行下载的片段 |
| 完整内容 | `{ "parts": [ { "text": "…" }, { "inlineData": { … } } ] }` | 多个片段，合成一个向量 |

三种对象写法只适用于 `gemini-embedding-2-*`。`text-embedding-3-*` 只接受文本，传对象会返回 `400`。

遇到模型无法处理的片段（未知字段、超过限制的文件、无法访问的 URL），会返回 `400`，并附上模型自己的报错信息。

#### 带图片的请求

```bash
curl https://api.atptoken.ai/v1/embeddings \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemini-embedding-2-image",
    "input": [
      { "inlineData": { "mimeType": "image/png", "data": "iVBORw0KGgo..." } }
    ]
  }'
```

> **id 决定费率**
>
> 每个 Gemini id 都接受所有元素类型，请求按你调用的 id 计费。图片用 `gemini-embedding-2-image`，音频用 `-audio`，视频用 `-video`，文本用 `-text`。

## 计费

Embedding 只按输入 token 计费。Gemini 各 id 的 token 数取决于内容：

- 文本：按 token 计
- 图片：每张 258 个 token
- 音频：每秒 25 个 token
- 视频：每帧 66 个 token，每秒一帧

包含多个片段的元素，按各片段之和计费。token 怎么换算成点数见[点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md)。

## 错误

- 400 — 没传 `input` 或内容为空，或模型拒绝了某个元素：未知字段、超过限制的文件、无法访问的 URL。报错信息由模型返回。
- 402 — `insufficient_quota`：余额用完。不要重试，先充值。
- 403 — 项目没有这个模型的权限，不是密钥或余额的问题。
- 422 — `embedding_error`：这个 id 在你的项目里不是向量模型。用 `GET /v1/project/models` 核对。
- 429 — 被限流，或这个模型当前没有可用容量。按 `Retry-After` 重试。

## 下一步

- [模型查询](https://atptoken.ai/zh-cn/docs/models.md) — 列出项目可调用的所有模型 id，包括向量模型。
- [媒体模型](https://atptoken.ai/zh-cn/docs/media.md) — 用同一把密钥生成图像、视频和语音。
- [点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md) — 计费 token 怎么换算成点数。
