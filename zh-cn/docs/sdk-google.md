# Google GenAI SDK

> Source: https://atptoken.ai/zh-cn/docs/sdk-google/

Google GenAI SDK 可以直接用：Python 用 `google-genai`（`from google import genai`），Node 用 `@google/genai`。旧的 `google-generativeai` 已弃用。

把 base URL 设成 Gateway、`apiVersion` 设成 `v1beta`，密钥用 `x-goog-api-key`（SDK 默认）传，就能调用支持 Gemini 格式的模型。

## 设置客户端

| 设置 | 值 |
|---|---|
| Base URL | `https://api.atptoken.ai` |
| API 版本 | `v1beta` |
| 验证 | `x-goog-api-key: atp-…`（SDK 默认） |
| 模型 | GET /v1beta/models 返回的任意一个 ID |

`GET /v1beta/models` 是 Gemini 自己的清单端点，只列能通过 `:generateContent` 和 `:streamGenerateContent` 调用的模型。`GET /v1/models` 是 OpenAI 的清单，两者不同。要看项目可用的全部模型，请求 `GET /v1/project/models`。文本模型不支持这个端点时返回 `422`，报错信息会给出正确的端点。

```Python
from google import genai

client = genai.Client(
    api_key="atp-...",
    http_options={"base_url": "https://api.atptoken.ai", "api_version": "v1beta"},
)
r = client.models.generate_content(
    model="<model from GET /v1beta/models>",
    contents="hi",
)
print(r.text)
```

```Node.js
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({
  apiKey: "atp-...",
  httpOptions: { baseUrl: "https://api.atptoken.ai", apiVersion: "v1beta" },
});
const r = await ai.models.generateContent({
  model: "<model from GET /v1beta/models>",
  contents: "hi",
});
console.log(r.text);
```

## 支持的路由

`generateContent` 与 `streamGenerateContent` 路由在 `/v1` 和 `/v1beta` 下都能用。模型写在 URL 里，不放在请求体。这里没有 `stream` 字段，要流式输出就改用 `:streamGenerateContent`。全部参数见[/v1/models/{model}:generateContent](https://atptoken.ai/zh-cn/docs/gemini.md)。

通过 Gemini 上传协议（`/upload/v1beta/files`）上传的文件，这个端点的模型读不到，引用时返回 `404`。图片、音频和文档请改用 `inlineData` 直接内嵌。

如果用这个 SDK 上传、供其他端点使用，要给文件名。没有文件名，上传会返回 `503`。见[文件](https://atptoken.ai/zh-cn/docs/files.md)。

```Python
client.files.upload(
    file="input.pdf",
    config={"display_name": "input.pdf"},
)
```

要用工具，直接复制[工具调用](https://atptoken.ai/zh-cn/docs/gemini.md#工具调用)里两个请求的完整示例。

## 下一步

- [/v1/models/{model}:generateContent](https://atptoken.ai/zh-cn/docs/gemini.md) — 这个端点的参数与响应格式。
- [模型查询](https://atptoken.ai/zh-cn/docs/models.md) — 查询 `model` 字段要填的模型 ID。
- [Gemini SSE](https://atptoken.ai/zh-cn/docs/sse-gemini.md) — `:streamGenerateContent` 逐个 chunk 返回的内容。
- [验证方式](https://atptoken.ai/zh-cn/docs/auth.md) — 密钥可以放在哪些位置，包括 `x-goog-api-key`。
