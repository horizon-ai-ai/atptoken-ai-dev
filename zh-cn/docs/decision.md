# /typesafe/v1/systemone

> Source: https://atptoken.ai/zh-cn/docs/decision/

`POST /typesafe/v1/systemone`

对一段文本提出限定答案类型的问题，一次同步调用就返回答案和概率。请求内容原样转发给决策模型，响应也原样返回。决策调用**只按输入 token** 计费。

## 请求

`state` 是要判断的内容。`questions` 的每一项是一个问题，key 由你自己命名。

```curl
curl https://api.atptoken.ai/typesafe/v1/systemone \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "jev",
    "state": "Every request returns 500 and we cannot take orders.",
    "questions": {
      "is_urgent": { "type": "noul", "instructions": "The message conveys urgency" }
    }
  }'
```

```Python
import os
import requests

r = requests.post(
    "https://api.atptoken.ai/typesafe/v1/systemone",
    headers={"Authorization": f"Bearer {os.environ['ATP_API_KEY']}"},
    json={
        "model": "jev",
        "state": "Every request returns 500 and we cannot take orders.",
        "questions": {"is_urgent": {"type": "noul", "instructions": "The message conveys urgency"}},
    },
)
print(r.json()["answers"])
```

```Node.js
const r = await fetch("https://api.atptoken.ai/typesafe/v1/systemone", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ATP_API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "jev",
    state: "Every request returns 500 and we cannot take orders.",
    questions: { is_urgent: { type: "noul", instructions: "The message conveys urgency" } },
  }),
});
console.log((await r.json()).answers);
```

## TypeSafe SDK

官方的 TypeSafe SDK 只要换掉 base URL 和密钥就能用。base URL 填域名加上 `/typesafe`：SDK 会自动补上 `/v1/systemone`，也就是上面这个端点。也可以直接发送压缩过的请求体。

```Python
# pip install typesafe-sdk   (Python 3.10+)
import os
from typesafe_sdk import Noul, TypeSafeClient

client = TypeSafeClient(
    api_key=os.environ["ATP_API_KEY"],
    base_url="https://api.atptoken.ai/typesafe",
    model="jev",
)
r = client.system_one(
    state="Every request returns 500 and we cannot take orders.",
    questions={"is_urgent": Noul(instructions="The message conveys urgency")},
)
print(r.nouls["is_urgent"].noul)
```

```Node.js
// npm install @typesafe-ai/sdk   (Node.js 22+)
import { TypeSafeClient, noul } from "@typesafe-ai/sdk";

const client = new TypeSafeClient({
  apiKey: process.env.ATP_API_KEY,
  baseURL: "https://api.atptoken.ai/typesafe",
  defaultModel: "jev",
});
const r = await client.systemOne({
  state: "Every request returns 500 and we cannot take orders.",
  questions: { is_urgent: noul("The message conveys urgency") },
});
console.log(r.answers.is_urgent.noul);
```

`client.models.list()` 也能用：返回你的项目可调用的决策模型，名称就是 `model` 里要填的值。`description` 与 `release_date` 是空字符串。

## 参数

字段名称沿用 TypeSafe API 的格式。

| 字段 | 类型 | 说明 |
|---|---|---|
| model | string · 必填 | 项目可用的决策模型 id。 |
| state | string 或 object · 必填 | 要判断的内容。 |
| questions | object · 必填 | 你的问题 id，每个都带 `type`、`instructions`，部分类型还需要 `criteria`。 |

### 问题类型

每个问题都要填 `type`，同一个请求可以混用不同类型。

| `type` | 回答什么 | `criteria` | 响应字段 |
|---|---|---|---|
| `noul` | 一句陈述有多大可能成立 | 可以不填 | `noul`，0 到 1 |
| `choice` | 哪个选项最符合 | 对象：key 是选项名称，值是这个选项的说明；名称够清楚就填 `null` | `choice`、`probabilities`、`confidence` |
| `score` | 内容落在量表的哪个位置 | 数组：从低到高写每一级的说明，第一项是第 0 级 | `score`、`probabilities`、`confidence` |

## 响应

```json
{
  "model": "jev-1.14.0",
  "answers": { "is_urgent": { "type": "noul", "noul": 0.99 } },
  "usage": { "input_tokens": 269, "output_tokens": 20 }
}
```

- `answers` 使用与 `questions` 相同的 id。
- `usage.input_tokens` 是计费用量。

## 错误

- 400 — 缺少 `model`。
- 401 — 没带 API 密钥，或密钥无效。
- 402 — 项目没有余额。
- 403 — `permission_error`：项目没有启用这个模型，不收费。`GET /typesafe/v1/models` 会列出你能调用的决策模型；列表为空，说明一个都没启用。
- 422 — 该模型不是项目可调用的决策模型。模型自己返回的错误会原样透传。

## 下一步

- [模型查询](https://atptoken.ai/zh-cn/docs/models.md) — 查询你的密钥能调用哪些模型 id。
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 各状态码怎么处理。
