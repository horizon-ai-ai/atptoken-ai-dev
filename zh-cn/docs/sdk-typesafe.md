# TypeSafe SDK

> Source: https://atptoken.ai/zh-cn/docs/sdk-typesafe/

直接用官方 TypeSafe SDK（Python 是 `typesafe-sdk`，Node.js 是 `@typesafe-ai/sdk`），不改任何东西，就能对一段文字向 [Jev](https://atptoken.ai/zh-cn/docs/decision/) 提出有型别的问题。把 base URL 设成 Gateway 加上 `/typesafe`，带上项目 API 密钥，模型 id 用 `jev`。

## 开始之前

- 一把项目 API 密钥（`atp-…`），且该项目允许使用 `jev`。项目的允许清单没有它时，呼叫会回 `403`，不会计费。
- Python 3.10 以上，或 Node.js 22 以上。
- 决策呼叫只依输入 token 计费，计到密钥所属的项目。

## 设定 client

| 设定 | 值 |
|---|---|
| Base URL | `https://api.atptoken.ai/typesafe` |
| 验证 | 你的项目 API 密钥，填在 SDK 的 `api_key` |
| 模型 | `jev`（用 `client.models.list()` 看你的项目可用哪些） |

给 SDK 的只有网域加 `/typesafe`，后面不要再加东西：SDK 会自己接上 `/v1/systemone`，也就是 [/typesafe/v1/systemone](https://atptoken.ai/zh-cn/docs/decision/) 这个端点。压缩过的请求内容可以直接送。

```Python
# pip install typesafe-sdk   (Python 3.10+)
import os
from typesafe_sdk import Noul, TypeSafeClient

client = TypeSafeClient(
    api_key=os.environ["ATP_API_KEY"],
    base_url="https://api.atptoken.ai/typesafe",
    model="jev",
)
```

```Node.js
// npm install @typesafe-ai/sdk   (Node.js 22+)
import { TypeSafeClient, noul } from "@typesafe-ai/sdk";

const client = new TypeSafeClient({
  apiKey: process.env.ATP_API_KEY,
  baseURL: "https://api.atptoken.ai/typesafe",
  defaultModel: "jev",
});
```

## 确认可以用

送出一个问题。答案里出现 0 到 1 之间的数字，代表呼叫已经到达 Jev 并且计费。

```Python
r = client.system_one(
    state="Every request returns 500 and we cannot take orders.",
    questions={"is_urgent": Noul(instructions="The message conveys urgency")},
)
print(r.nouls["is_urgent"].noul)
```

```Node.js
const r = await client.systemOne({
  state: "Every request returns 500 and we cannot take orders.",
  questions: { is_urgent: noul("The message conveys urgency") },
});
console.log(r.answers.is_urgent.noul);
```

`client.models.list()` 会回传你的项目可以呼叫的决策模型，用的是你要填进 `model` 的 id。`description` 与 `release_date` 是空的。

## 疑难排解

| 症状 | 原因 | 解法 |
|---|---|---|
| `401` | 没带 API 密钥，或密钥无效。 | 把有效的项目密钥填在 `api_key`。 |
| `403` | `jev` 不在项目的允许模型清单里。 | 到项目的模型设定加上它。这次呼叫不会计费。 |
| `402` | 项目已经没有余额。 | 为项目充值点数。 |
| `404` 或回一个 HTML 页面 | base URL 少了 `/typesafe`，或结尾多接了 `/v1/systemone`。 | 完整写成 `https://api.atptoken.ai/typesafe`。 |
| `422` | `model` 不是你的项目可以呼叫的决策模型。 | 用 `client.models.list()` 回传的 id。 |

## 下一步

- [/typesafe/v1/systemone](https://atptoken.ai/zh-cn/docs/decision/) — SDK 实际送出的请求与回应，逐栏说明。
- [列出平台可用模型](https://atptoken.ai/zh-cn/docs/models/) — 取得你的密钥可以呼叫的模型 ID。
- [错误码](https://atptoken.ai/zh-cn/docs/errors/) — 每种状态码该怎么处理。
