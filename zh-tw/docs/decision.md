# /typesafe/v1/systemone

> Source: https://atptoken.ai/zh-tw/docs/decision/

`POST /typesafe/v1/systemone`

送一段文字和幾個指定型別的問題，一次同步呼叫就能拿到答案與機率。請求內容照你送的原樣轉給決策模型，回應也原樣傳回。決策呼叫**只按輸入 token** 計費。

## 請求

`state` 是要判斷的內容。`questions` 每一項是一件你想知道的事，key 由你自己命名。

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

官方的 TypeSafe SDK 只要換掉 base URL 和金鑰就能用。base URL 填網域加上 `/typesafe`：SDK 會自己接上 `/v1/systemone`，也就是上面這個端點。壓縮過的請求內容可以直接送。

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

`client.models.list()` 也能用：回傳你的專案可呼叫的決策模型，名稱就是你要填在 `model` 的值。`description` 與 `release_date` 是空字串。

## 參數

欄位名稱沿用 TypeSafe API 的格式。

| 欄位 | 型別 | 說明 |
|---|---|---|
| model | string · 必填 | 專案允許清單內的決策模型 id。 |
| state | string 或 object · 必填 | 要判斷的內容。 |
| questions | object · 必填 | 你的問題 id，各自帶 `type`、`instructions`，以及該型別需要時的 `criteria`。 |

### 問題型別

每個問題都要填 `type`，同一個請求可以混用不同型別。

| `type` | 回答什麼 | `criteria` | 回應欄位 |
|---|---|---|---|
| `noul` | 一句敘述有多可能成立 | 可以不填 | `noul`，0 到 1 |
| `choice` | 哪個選項最符合 | 物件：key 是選項名稱，值是這個選項的說明；名稱夠清楚就填 `null` | `choice`、`probabilities`、`confidence` |
| `score` | 內容落在量表的哪個位置 | 陣列：由低到高寫每一級的說明，第一項是第 0 級 | `score`、`probabilities`、`confidence` |

## 回應

```json
{
  "model": "jev-1.14.0",
  "answers": { "is_urgent": { "type": "noul", "noul": 0.99 } },
  "usage": { "input_tokens": 269, "output_tokens": 20 }
}
```

- `answers` 使用與 `questions` 相同的 id。
- `usage.input_tokens` 是計費量。

## 錯誤

- 400 — 缺少 `model`。
- 401 — API 金鑰缺少或無效。
- 402 — 專案沒有餘額。
- 403 — `permission_error`：專案沒有啟用這個模型，不收費。`GET /typesafe/v1/models` 會列出你能呼叫的決策模型；清單是空的，代表一個都沒啟用。
- 422 — 該模型不是專案可呼叫的決策模型。模型本身回的錯誤會原樣傳回。

## 下一步

- [模型查詢](https://atptoken.ai/zh-tw/docs/models.md) — 查你的金鑰能呼叫哪些模型 id。
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — 各狀態碼怎麼處理。
