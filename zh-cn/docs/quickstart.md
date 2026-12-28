# 快速开始

> Source: https://atptoken.ai/zh-cn/docs/quickstart/

用项目的 API 密钥，通过你熟悉的 SDK 调用模型，最后在控制台的“请求记录”里查到这次调用。本页以 OpenAI 格式为例；Anthropic 和 Gemini 格式见 [Anthropic SDK](https://atptoken.ai/zh-cn/docs/sdk-anthropic.md) 与 [Google GenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-google.md)。

> **开始前需要**
>
> - ATP Token 账号：用工作邮箱[免费注册](https://atptoken.ai/signup/)，或直接用 Google 或 GitHub 登录，没有账号会自动创建。
> - 至少 5 美元的点数（500 点）。没有点数时请求会返回 `402`。
> - 已安装 Python 或 Node.js，或者只用终端里的 curl。

- [自己接 API](#1-创建账号并充值)
  六个步骤，从充值到在控制台查到第一次请求。
- [用编程智能体接](https://atptoken.ai/zh-cn/docs/agents.md)
  Claude Code、Codex、Cline 等工具的设置方式。

## 1. 创建账号并充值

1. 登录[控制台](https://atptoken.ai/console/)。用 Google 或 GitHub 登录时如果还没有账号，同意条款后会自动创建。
2. 新账号首次登录时，按页面提示设置两步验证。
3. 到“账单”点击“充值”，最低 5 美元（500 点），点数不会过期。

创建账号后会自动生成一个个人组织。如果你用的是团队组织，充值会先进入你的个人钱包，请再到“资源”把点数分配给要使用的工作区。详见[充值与钱包](https://atptoken.ai/zh-cn/docs/topup.md)。

## 2. 创建 API 密钥

到控制台的“API 密钥”，点击“创建 API 密钥”。在向导里选择已有的工作区和项目，有权限时也可以新建；然后设置项目可调用的模型，生成密钥。**至少勾选一个模型**，这把密钥只能调用这些模型。
一把密钥只绑定一个项目，能用哪些模型、从哪里扣点数都由这个项目决定。密钥以 `atp-` 开头，完整内容只显示这一次，请立即复制保存。

## 3. 安装 SDK 并设置密钥

```curl
export ATP_API_KEY="atp-your-key"
```

```Python
pip install openai
export ATP_API_KEY="atp-your-key"
```

```Node.js
npm install openai
export ATP_API_KEY="atp-your-key"
```

Gateway 地址是 `https://api.atptoken.ai/v1`（OpenAI 格式）。密钥可以放在哪些请求头里，见[验证方式](https://atptoken.ai/zh-cn/docs/auth.md)。

第 4、5 步的代码放在同一个文件里。Python 保存为 `quickstart.py`，用 `python quickstart.py` 运行；Node.js 保存为 `quickstart.mjs`，用 `node quickstart.mjs` 运行。

## 4. 查询 OpenAI 格式能调用的模型

```curl
curl https://api.atptoken.ai/v1/models \
  -H "Authorization: Bearer $ATP_API_KEY"
```

```Python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])
for m in client.models.list().data:
    print(m.id)
```

```Node.js
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });
const models = await client.models.list();
for (const m of models.data) console.log(m.id);
```

`GET /v1/models` 列的是 OpenAI 格式端点（`/v1/chat/completions` 与 `/v1/responses`）的对话模型。下一步会用到，先从清单里选一个模型 ID。不确定选哪个时，清单里有 `gpt-5.4` 就用它。

它不是项目的完整清单：`claude-*` 用 `/v1/messages`，Gemini 在 `/v1beta/models`，媒体、向量、决策与提示词模型也不在里面。要看项目可用的全部模型，用同一把密钥请求 `GET /v1/project/models`。两份清单都为空，说明项目还没有启用模型，到控制台的“资源”里给项目启用。

## 5. 发送第一个请求

把 `MODEL_ID` 换成上一步选的模型 ID。`stream` 传 `false` 或不传，会返回一个 JSON；要[流式输出](https://atptoken.ai/zh-cn/docs/sse-openai.md)就改成 `true`。

```curl
curl https://api.atptoken.ai/v1/chat/completions \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID",
    "stream": false,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

```Python
r = client.chat.completions.create(model="MODEL_ID", stream=False, messages=[{"role": "user", "content": "hi"}])
print(r.choices[0].message.content)
print(r.usage)
```

```Node.js
const r = await client.chat.completions.create({ model: "MODEL_ID", stream: false, messages: [{ role: "user", content: "hi" }] });
console.log(r.choices[0].message.content, r.usage);
```

成功时会收到 OpenAI 格式的响应：`choices[0].message.content` 是模型的回复，`usage` 是这次请求的输入和输出 token 数。输入可能比你写的文字多几个 token。

```json
{
  "object": "chat.completion",
  "model": "MODEL_ID",
  "choices": [
    {
      "message": { "role": "assistant", "content": "Hi! How can I help?" },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 30,
    "completion_tokens": 9,
    "total_tokens": 39
  }
}
```

| 响应 | 含义 | 怎么处理 |
|---|---|---|
| `401 token_revoked` | 没带密钥、密钥填错或已停用 | 先确认请求头里带了密钥，`ATP_API_KEY` 有值且以 `atp-` 开头；必要时到“API 密钥”重新创建 |
| `402` | 点数用完 | 到“账单”充值；团队组织还要到“资源”分配点数 |
| `403` | 返回 JSON：项目没有启用这个模型，请求不收费。返回 HTML 页面：base URL 少了 `/v1` | JSON：改用第 4 步清单里的模型 ID，或到“资源”给项目启用这个模型。HTML：base URL 改成 `https://api.atptoken.ai/v1` |
| `422` | 这个模型不在这个端点提供，报错信息会给出正确的端点 | 改用报错信息里的端点和对应的 SDK，见 [Anthropic SDK](https://atptoken.ai/zh-cn/docs/sdk-anthropic.md) 或 [Google GenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-google.md) |

其他状态码见[错误码](https://atptoken.ai/zh-cn/docs/errors.md)。

## 6. 在控制台查看这次请求

打开控制台的“总览”，在“最近请求”点击“查看全部”，或直接打开[请求记录](https://atptoken.ai/console/logs/)。刚才的请求排在最上面，显示模型、状态以及输入和输出 token；扣掉的点数计入“用量”。

## 下一步

- [验证方式](https://atptoken.ai/zh-cn/docs/auth.md) — 密钥可以放在哪些位置，以及 `401` 代表什么。
- [点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md) — token 怎么换算成点数。
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 每个状态码先检查什么。
