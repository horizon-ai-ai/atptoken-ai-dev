# TypeSafe SDK

> Source: https://atptoken.ai/zh-cn/docs/sdk-typesafe/

用官方 TypeSafe SDK（Python 是 `typesafe-sdk`，Node.js 是 `@typesafe-ai/sdk`）可以调用 [Jev](https://atptoken.ai/zh-cn/docs/decision.md) 决策模型：对一段文本提问，每题限定答案类型，返回答案和概率。把 base URL 设成 Gateway 加上 `/typesafe`，填上项目 API 密钥，模型 ID 用 `jev`。

## 开始之前

- 项目 API 密钥（`atp-…`），项目需要启用 `jev`。没有启用时，调用返回 `403`，不计费。
- Python 3.10 或更高版本，或者 Node.js 22 或更高版本。
- 决策调用只按输入 token 计费，费用从密钥所属的项目扣除。

## 设置客户端

| 设置 | 值 |
|---|---|
| Base URL | `https://api.atptoken.ai/typesafe` |
| 验证 | 你的项目 API 密钥，填在 SDK 的 `api_key` |
| 模型 | `jev`（用 `client.models.list()` 查询项目能用哪些） |

base URL 只填域名加 `/typesafe`，后面不要再加路径：SDK 会自动拼接 `/v1/systemone`，请求的就是 [/typesafe/v1/systemone](https://atptoken.ai/zh-cn/docs/decision.md) 端点。请求体可以压缩后发送。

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

## 验证是否接通

发送一个问题。如果答案里有 0 到 1 之间的数字，说明已经调用到 Jev，这次调用会计费。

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

`client.models.list()` 会返回项目能调用的决策模型，把其中的 ID 填进 `model` 即可。`description` 和 `release_date` 为空。

## 故障排查

| 症状 | 原因 | 解法 |
|---|---|---|
| `401` | 没带 API 密钥，或密钥无效。 | 把有效的项目密钥填在 `api_key`。 |
| `403`，内容是 JSON | 项目没有启用 `jev`。一个决策模型都没启用时，`client.models.list()` 返回空列表。 | 到项目的模型设置里启用 `jev`。这次调用不计费。 |
| `402` | 项目余额已用完。 | 充值；团队组织还要给项目分配点数。 |
| `404`，或 `403` 加上 HTML 页面 | base URL 写错了：少了或写错 `/typesafe`，或结尾多加了 `/v1/systemone`。 | 完整写成 `https://api.atptoken.ai/typesafe`。 |
| `422` | `model` 填的不是项目能调用的决策模型。 | 用 `client.models.list()` 返回的 id。 |

## 下一步

- [/typesafe/v1/systemone](https://atptoken.ai/zh-cn/docs/decision.md) — SDK 实际发送的请求和收到的响应，逐个字段说明。
- [模型查询](https://atptoken.ai/zh-cn/docs/models.md) — 查询密钥能调用的模型 ID。
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 每种状态码该怎么处理。
