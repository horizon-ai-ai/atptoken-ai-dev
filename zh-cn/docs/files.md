# /v1/files

> Source: https://atptoken.ai/zh-cn/docs/files/

`POST /v1/files`

上传文件到 Gateway，之后在请求中用返回的 **`id`**（格式 `an_<ULID>`）引用它。并非所有模型都能用 `id`：GPT 模型不能用，要把文件直接放进请求。**媒体任务（图像、视频、语音）也不能用 `id`。**

## 上传文件

```bash
curl https://api.atptoken.ai/v1/files \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -F "file=@./input.pdf" \
  -F "purpose=assistants"
# → 200 { "id": "an_01H...", "object": "file", "bytes": 152340, "expires_at": ..., ... }
```

> **文件 ID 字段是 `id`**
>
> 响应与 OpenAI Files 兼容，文件 ID 在 **`id`** 字段里。每次上传都会返回不同的 `id`，内容相同也一样。

上传**不需要指定 `model`**。项目里有哪些模型支持文件，Gateway 就把文件发给那些模型的供应商；之后只有成功接收的供应商能用这个 `id`。

Gateway 会把 `purpose` 和其他表单字段原样转发给供应商，不补默认值。各供应商接受的值不同，常见的有 `assistants`、`user_data`、`file-extract` 和 `batch`。拒绝这次上传的供应商不会保存这个文件。

要在 chat 里引用的文件请用 `assistants`：有些供应商上传时接受 `user_data`，之后的 chat 请求却返回 `404 Files [file-…] were not found`。

## 引用已上传的文件

在 `/v1/messages` 用 `document` 内容块，`source.type` 设为 `"file"`；图片用 `image` 内容块，写法相同：

```json
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 1024,
  "messages": [{ "role": "user", "content": [
    { "type": "document", "source": { "type": "file", "file_id": "an_01JXXXXXXXXXXXXXXXXXXXXX" } },
    { "type": "text", "text": "Summarize the key points of this document." }
  ]}]
}
```

不能用这个 `id` 的模型会返回 `404`，报错信息是 `file an_… is not available on the upstream serving this model`。这时请把文件直接放进请求。

平时能用的模型，偶尔也会在某次上传后返回这个 `404`：重新上传一次，或直接放进请求。在 `/v1/messages`，仍然用 `document` 内容块，只改 `source`：

```json
{ "type": "document", "source": {
  "type": "base64", "media_type": "application/pdf", "data": "JVBERi0x..."
} }
```

## 不上传，直接发送 PDF

在 `/v1/chat/completions`，把 PDF 转成 base64，放进 `file` part 的 `file_data`。要让 GPT 模型读 PDF，就用这种写法：

```Python
import base64
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])
with open("input.pdf", "rb") as f:
    pdf = base64.b64encode(f.read()).decode()

r = client.chat.completions.create(
    model="gpt-5.4",
    stream=False,
    max_completion_tokens=1024,
    messages=[{"role": "user", "content": [
        {"type": "file", "file": {
            "filename": "input.pdf",
            "file_data": f"data:application/pdf;base64,{pdf}",
        }},
        {"type": "text", "text": "Summarize the key points of this document."},
    ]}],
)
print(r.choices[0].message.content)
```

```Node.js
import { readFile } from "node:fs/promises";
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });
const pdf = await readFile("input.pdf", "base64");

const r = await client.chat.completions.create({
  model: "gpt-5.4",
  stream: false,
  max_completion_tokens: 1024,
  messages: [{ role: "user", content: [
    { type: "file", file: {
      filename: "input.pdf",
      file_data: `data:application/pdf;base64,${pdf}`,
    } },
    { type: "text", text: "Summarize the key points of this document." },
  ] }],
});
console.log(r.choices[0].message.content);
```

Node.js 示例请保存为 `.mjs` 文件，例如 `pdf.mjs`，再运行 `node pdf.mjs`。

能否读取文件，由各模型决定。不支持的模型可能返回 `400`，也可能返回 `200`，但根本没看到文件。先用一份模型不可能事先知道内容的文件试一次。

## 端点

### POST /v1/files
以 multipart/form-data 上传，`file` 部分必须带 `Content-Type`。成功返回 `200`。Gateway 把文件转发给供应商，自己不保存。
### GET /v1/files/:id
返回文件内容，从保存该文件的供应商读取，`Content-Type` 沿用供应商返回的值。不会重定向，也不是每个供应商都支持读取。响应带 `Cache-Control: no-store`。

## 用 Gemini SDK 上传

必须给出文件名，否则上传会返回 `503`。Python SDK 在 `client.files.upload` 里传 `config={"display_name": "input.pdf"}`；直接发 HTTP 请求时，把 `{"file": {"display_name": "input.pdf"}}` 作为第 1 步的请求体。

用 `google-genai` SDK 上传时，会分两步请求 `/upload/v1beta/files`：

1. `POST https://api.atptoken.ai/upload/v1beta/files`：先声明要传什么，还不发送文件内容。**必须有 `x-goog-upload-header-content-type`**，缺少会返回 `400`；`x-goog-upload-header-content-length` 超过 20 MB 返回 `413`。第二步的 URL 在响应头 `x-goog-upload-url` 里。
2. 用 `POST` 或 `PUT` 把文件内容发到那个 URL。完成后 token 即失效，重复发送同一个会返回 `404`。
3. 响应的 `file.uri` 同样是 `an_<ulid>`，规则和 `POST /v1/files` 相同。

也可以从 `/upload/v1/files` 开始，第二步的 URL 会沿用你用的版本。

> **Gemini 模型不能引用上传的文件**
>
> 用 Gemini 端点（`:generateContent`）的模型**不能使用 `an_<ulid>`**，用 Gemini SDK 上传的也一样，引用它会返回错误。要把文件给 Gemini 模型用，请在请求里用 `inline_data` 直接内嵌。

## 在媒体任务中使用文件

媒体任务不能使用 `/v1/files` 上传的文件。`id` 不是 `asset://` 引用，媒体端点无法用 `id` 获取文件，`GET /v1/files/{id}` 返回的也是文件内容，不是供应商能下载的 URL。

把 `an_<ulid>` 或 `https://api.atptoken.ai/v1/files/{id}` 放进 `image_url.url`，都会返回 `400 The parameter content[1].image_url specified in the request is not valid`。请改用下面任意一种：

| 输入 | 适用端点 | 获取方式 |
| --- | --- | --- |
| 公开 `https://` URL | 图片与视频端点 | 把文件放在供应商无需验证就能下载的位置。 |
| `asset://` URI | 部分视频模型（例如 Seedance；`seedance-2-0-fast` 不支持） | 用公开 URL 通过素材 API 登记，见[视频生成](https://atptoken.ai/zh-cn/docs/media-video.md)。 |
| `data:` URI | 图片与视频端点，仅限图片 | 把图片编码成 base64，见[图像生成](https://atptoken.ai/zh-cn/docs/media-image.md)或[视频生成](https://atptoken.ai/zh-cn/docs/media-video.md)。视频模型返回 `invalid_parameters` 时，改用公开 URL。 |

## 错误

上传被拒时返回 `502`，报错信息以 `no provider accepted this file:` 开头，后面附供应商自己的状态码和信息（最多三种不同原因），例如 `files_api not supported in your workspace.`、`'purpose' must be one of ['file-extract', 'batch']`。读取被拒时，返回的是供应商自己的状态码和报错信息，以 `upstream refused to return this file:` 开头，据此可以区分是“文件不存在”还是“不支持读取”。

- 400 — 上传时：缺少 file 部分、file 部分没带 Content-Type，或这个项目的模型都不支持文件上传（报错信息会说明）。读取时：这个文件上传时用的 `purpose` 不支持读取。
- 404 — 读取时：文件 ID 已过期、不存在，或属于其他组织（三种情况的返回相同）。在 chat 或 messages 请求中：该模型不能用这个 `id`，请把文件直接放进请求。
- 413 — 上传时：文件超过 20 MB。
- 500 — 上传时：读取上传内容失败等内部错误。
- 502 — 上传时：供应商拒绝这次上传，原因见报错信息。读取时：无法连接。
- 503 — 没有供应商能完成这个请求。请稍后重试。

## 限制

- **保留时间：** `id` 的有效期是 1 小时，到期时间见响应的 `expires_at`。Gateway 不保存文件内容，过期后没有备份，请重新上传。
- **大小：** 每个文件最大 20 MB，图片、文档、音频都一样。
- **音频格式：** `audio/wav, audio/mpeg, audio/mp4, audio/flac, audio/ogg, audio/webm, audio/opus, audio/aac, audio/x-m4a, audio/pcm`。
- **GPT 模型：** 不能使用 `id`，请改用 base64 的 `file_data`。
- **Gemini 模型：** 不能使用 `id`，请改用 `inline_data` 内嵌文件。

## 下一步

- [视频生成](https://atptoken.ai/zh-cn/docs/media-video.md) — 把公开 URL 或素材 URI 作为首帧或参考图传入。
- [图像生成](https://atptoken.ai/zh-cn/docs/media-image.md) — 把公开 URL 作为编辑类模型的输入图。
- [/v1/messages](https://atptoken.ai/zh-cn/docs/messages.md) — 发送引用已上传文件的请求。
- [/v1/chat/completions](https://atptoken.ai/zh-cn/docs/chat.md) — 把图片和 PDF 发给 GPT 模型。
