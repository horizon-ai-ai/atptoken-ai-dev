# /typesafe/v1/systemone

> Source: https://atptoken.ai/zh-tw/docs/decision/

`POST /typesafe/v1/systemone`

對一段文字提出具型別的問題，一次同步呼叫拿回答案與機率。請求內容照你送的原樣轉給決策模型，回應也原樣傳回。決策呼叫**只按輸入 token** 計費。

## Request

`state` 是要判斷的內容。`questions` 每一項是一個你想知道的事，key 由你自己命名。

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

官方的 TypeSafe SDK 只要換掉 base URL 和金鑰就能用。base URL 填網域加上 `/typesafe`：SDK 會自己接上 `/v1/systemone`，也就是上面這個端點。壓縮過的請求內容可以直接送。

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

`client.models.list()` 也能用：回傳你的專案可呼叫的決策模型，名稱就是你要填在 `model` 的值。`description` 與 `release_date` 是空字串。

## Parameters

以下欄位依上游模型自己的格式。

| 欄位 | 型別 | 說明 |
|---|---|---|
| model | string · required | 專案允許清單內的決策模型 id。 |
| state | string 或 object · required | 要判斷的內容。 |
| questions | object · required | 你的問題 id，各自帶 `type`、`instructions`，以及該型別需要時的 `criteria`。 |

## Response

```
{
  "model": "jev-1.14.0",
  "answers": { "is_urgent": { "type": "noul", "noul": 0.99 } },
  "usage": { "input_tokens": 269, "output_tokens": 20 }
}
```

- `answers` 使用與 `questions` 相同的 id。
- `usage.input_tokens` 是計費量。

## Errors

- 400 — 缺少 `model`。
- 401 — API 金鑰缺少或無效。
- 402 — 專案沒有餘額。
- 422 — 該模型不是專案可呼叫的決策模型。模型本身回的錯誤會原樣傳回。

## 下一步

- [模型探索](https://atptoken.ai/zh-tw/docs/models/) — 查你的金鑰能呼叫哪些模型 id。
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors/) — 各狀態碼怎麼處理。
