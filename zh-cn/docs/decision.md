# /typesafe/v1/systemone

> Source: https://atptoken.ai/zh-cn/docs/decision/

`POST /typesafe/v1/systemone`

对一段文字提出具型别的问题，一次同步呼叫拿回答案与机率。请求内容照你送的原样转给决策模型，回应也原样传回。决策呼叫**只按输入 token** 计费。

## Request

`state` 是要判断的内容。`questions` 每一项是一个你想知道的事，key 由你自己命名。

```curl
curl https://api.atptoken.ai/typesafe/v1/systemone \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "jev-latest",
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
        "model": "jev-latest",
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
    model: "jev-latest",
    state: "Every request returns 500 and we cannot take orders.",
    questions: { is_urgent: { type: "noul", instructions: "The message conveys urgency" } },
  }),
});
console.log((await r.json()).answers);
```

## TypeSafe SDK

官方的 TypeSafe SDK 只要换掉 base URL 和密钥就能用。base URL 填网域加上 `/typesafe`：SDK 会自己接上 `/v1/systemone`，也就是上面这个端点。压缩过的请求内容可以直接送。

```Python
# pip install typesafe-sdk   (Python 3.10+)
import os
from typesafe_sdk import Noul, TypeSafeClient

client = TypeSafeClient(
    api_key=os.environ["ATP_API_KEY"],
    base_url="https://api.atptoken.ai/typesafe",
    model="jev-latest",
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
  defaultModel: "jev-latest",
});
const r = await client.systemOne({
  state: "Every request returns 500 and we cannot take orders.",
  questions: { is_urgent: noul("The message conveys urgency") },
});
console.log(r.answers.is_urgent.noul);
```

`client.models.list()` 也能用：回传你的项目可呼叫的决策模型，名称就是你要填在 `model` 的值。`description` 与 `release_date` 是空字串。

## Parameters

以下栏位依上游模型自己的格式。

| 栏位 | 型别 | 说明 |
|---|---|---|
| model | string · required | 项目允许清单内的决策模型 id。 |
| state | string 或 object · required | 要判断的内容。 |
| questions | object · required | 你的问题 id，各自带 `type`、`instructions`，以及该型别需要时的 `criteria`。 |

## Response

```
{
  "model": "jev-1.14.0",
  "answers": { "is_urgent": { "type": "noul", "noul": 0.99 } },
  "usage": { "input_tokens": 269, "output_tokens": 20 }
}
```

- `answers` 使用与 `questions` 相同的 id。
- `usage.input_tokens` 是计费量。

## Errors

- 400 — 缺少 `model`。
- 401 — API 密钥缺少或无效。
- 402 — 项目没有余额。
- 422 — 该模型不是项目可呼叫的决策模型。模型本身回的错误会原样传回。

## 下一步

- [模型探索](https://atptoken.ai/zh-cn/docs/models/) — 查你的密钥能呼叫哪些模型 id。
- [错误码](https://atptoken.ai/zh-cn/docs/errors/) — 各状态码怎么处理。
