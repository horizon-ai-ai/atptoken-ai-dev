# OpenAI SDK

> Source: https://atptoken.ai/zh-cn/docs/sdk-openai/

官方 OpenAI SDK 可以直接用。把 base URL 设成 Gateway，填上项目（project）的 API 密钥，再从 [GET /v1/models](https://atptoken.ai/zh-cn/docs/models.md) 里选一个模型。这是 OpenAI 格式的清单端点，列的是 `/v1/chat/completions` 和 `/v1/responses` 的对话模型。

## 设置客户端

| 设置 | 值 |
|---|---|
| Base URL | `https://api.atptoken.ai/v1` |
| 验证 | `Authorization: Bearer atp-…`（SDK 默认） |
| 模型 | 从 GET /v1/models 里选一个 ID |

不在这份清单上的模型，项目也可能能用，只是要用别的端点：`claude-*` 用 [Anthropic SDK](https://atptoken.ai/zh-cn/docs/sdk-anthropic.md)，Gemini 用 [Google GenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-google.md)。`GET /v1/project/models` 会列出全部模型。用这个 SDK 请求它们会返回 `422`，报错信息会给出正确的端点。

把 `MODEL_ID` 换成清单上的模型 ID。密钥从环境变量 `ATP_API_KEY` 读取。

```Python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])
r = client.chat.completions.create(
    model="MODEL_ID",
    stream=False,
    messages=[{"role": "user", "content": "hi"}],
)
print(r.choices[0].message.content)
```

```Node.js
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });
const r = await client.chat.completions.create({
  model: "MODEL_ID",
  stream: false,
  messages: [{ role: "user", content: "hi" }],
});
console.log(r.choices[0].message.content);
```

Node.js 示例请保存为 `.mjs` 文件，例如 `chat.mjs`，再运行 `node chat.mjs`。

base URL 末尾要保留 `/v1`。少了它会返回 `403` 和一个 HTML 页面，而不是 JSON 错误。

## 流式输出，以及与 OpenAI 的差异

设置 `stream=True` 就会以 SSE 流式返回，见 [OpenAI SSE](https://atptoken.ai/zh-cn/docs/sse-openai.md)。请求体和响应体都是 OpenAI 格式，解析响应的代码不用改。

和直接调用 OpenAI 相比有三点不同：base URL 换成 Gateway，密钥用 `atp-` 开头的，项目没有启用的模型返回 `403`（不收费）。另外，部分模型会忽略 `stop`、JSON schema 这类字段，而且不报错，有哪些字段见 [/v1/chat/completions](https://atptoken.ai/zh-cn/docs/chat.md)。

`stream` 不传或传 `False`，会返回一个 JSON；要流式输出就传 `stream=True`。

## 下一步

- [/v1/chat/completions](https://atptoken.ai/zh-cn/docs/chat.md) — 这个端点的参数与响应格式。
- [OpenAI SSE](https://atptoken.ai/zh-cn/docs/sse-openai.md) — 设置 `stream=True` 时返回的流式格式。
- [从 OpenAI 迁移](https://atptoken.ai/zh-cn/docs/cb-migrate-openai.md) — 把现有的 OpenAI 接入迁移到 Gateway。
