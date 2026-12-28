# 从 OpenAI 迁移

> Source: https://atptoken.ai/zh-cn/docs/cb-migrate-openai/

把现有的 OpenAI 集成迁移到 ATP，只要改三个值。base URL 换成 Gateway，API 密钥换成项目（project）密钥，模型 ID 换成 ATP 的模型 ID。请求和响应的格式不变。

## 1. 创建项目密钥

在控制台创建项目 API 密钥。它以 `atp-` 开头，沿用所属项目的可用模型和点数。见[管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys.md)。

## 2. 更换 base URL 与密钥

把 OpenAI SDK 的 base URL 换成 Gateway，密钥换成 `atp-` 开头的项目密钥（放在环境变量 `ATP_API_KEY` 里），messages 与 tools 都不变。

`stream` 不传或传 `false`，会返回一个 JSON；要流式输出就传 `true`。

```Python
import os
from openai import OpenAI

# Before: client = OpenAI(api_key="sk-...")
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

// Before: const client = new OpenAI({ apiKey: "sk-..." });
const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });

const r = await client.chat.completions.create({
  model: "MODEL_ID",
  stream: false,
  messages: [{ role: "user", content: "hi" }],
});
console.log(r.choices[0].message.content);
```

`MODEL_ID` 在下一步替换。Node.js 示例请保存为 `.mjs` 文件，例如 `chat.mjs`，再运行 `node chat.mjs`。base URL 末尾要保留 `/v1`，少了它会返回 `403` 和一个 HTML 页面。

## 3. 替换模型 ID

ATP 的模型 ID 来自 [GET /v1/models](https://atptoken.ai/zh-cn/docs/models.md)，不是 OpenAI 的目录。这份清单列的是 OpenAI 格式端点的对话模型，把 `model` 字段改成其中一个即可。项目没启用的模型返回 `403`（不收费）。想用的模型不在里面，就查项目的完整清单 `GET /v1/project/models`：它可能要用另一个端点，例如 `claude-*` 用 `/v1/messages`；用 OpenAI SDK 调用会返回 `422`，报错信息会给出正确的端点。

## 4. 测试并确认

发送一个请求，再看控制台：它会出现在请求记录里（含输入和输出 token 数），消耗的点数显示在用量页。见[用量与记录](https://atptoken.ai/zh-cn/docs/monitoring.md)。

如果程序会用到 `stop`、`n`、`logprobs`、`reasoning_effort` 或 JSON schema，这些请求也要测试。部分模型会返回 `200` 却忽略字段。GPT 模型的思考强度和 JSON schema 请改用 `/v1/responses`，写法见 [/v1/chat/completions](https://atptoken.ai/zh-cn/docs/chat.md)。

如果程序用 `finish_reason` 判断回答是否被截断，除了 `length`，也要接受 `max_output_tokens`。

> **结构不变，统一按点数计费**
>
> 响应保持 OpenAI 格式，只要处理好第 4 步提到的 `finish_reason`，程序里解析响应的部分就不用改。所有模型的用量都按点数计费。见[点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md)。

## 下一步

- [OpenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-openai.md) — 用 OpenAI SDK 接入 Gateway 的完整配置。
- [/v1/chat/completions](https://atptoken.ai/zh-cn/docs/chat.md) — 迁移后调用的端点。
- [点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md) — 用量如何按点数计费。
