# TypeSafe SDK

> Source: https://atptoken.ai/zh-tw/docs/sdk-typesafe/

用官方 TypeSafe SDK（Python 是 `typesafe-sdk`，Node.js 是 `@typesafe-ai/sdk`）就能針對一段文字問 [Jev](https://atptoken.ai/zh-tw/docs/decision.md) 問題，並指定答案的型別。把 base URL 設成 Gateway 加上 `/typesafe`，帶上專案 API 金鑰，模型 id 用 `jev`。

## 開始之前

- 一把專案 API 金鑰（`atp-…`），且該專案允許使用 `jev`。專案的允許清單沒有它時，呼叫會回 `403`，不會計費。
- Python 3.10 以上，或 Node.js 22 以上。
- 決策呼叫只依輸入 token 計費，費用算在金鑰所屬的專案。

## 設定客戶端

| 設定 | 值 |
|---|---|
| Base URL | `https://api.atptoken.ai/typesafe` |
| 驗證 | 你的專案 API 金鑰，填在 SDK 的 `api_key` |
| 模型 | `jev`（用 `client.models.list()` 看你的專案可用哪些） |

base URL 只填到 `/typesafe`，後面不要再接任何路徑：SDK 會自己接上 `/v1/systemone`，也就是 [/typesafe/v1/systemone](https://atptoken.ai/zh-tw/docs/decision.md) 這個端點。壓縮過的請求內容可以直接送。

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

## 確認可以用

送出一個問題。答案裡出現 0 到 1 之間的數字，就代表 Jev 有回應，這次呼叫也已經計費。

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

`client.models.list()` 會回傳你的專案可以呼叫的決策模型，清單裡的 id 就是要填進 `model` 的值。`description` 與 `release_date` 是空的。

## 疑難排解

| 症狀 | 原因 | 解法 |
|---|---|---|
| `401` | 沒帶 API 金鑰，或金鑰無效。 | 把有效的專案金鑰填在 `api_key`。 |
| `403`，內容是 JSON | 專案沒有啟用 `jev`。一個決策模型都沒啟用時，`client.models.list()` 回傳空清單。 | 到專案的模型設定加上 `jev`。這次呼叫不會計費。 |
| `402` | 專案已經沒有餘額。 | 儲值；團隊組織還要把點數撥給這個專案。 |
| `404`，或 `403` 加上 HTML 頁面 | base URL 錯了：少了或打錯 `/typesafe`，或結尾多接了 `/v1/systemone`。 | 完整寫成 `https://api.atptoken.ai/typesafe`。 |
| `422` | `model` 不是你的專案可以呼叫的決策模型。 | 用 `client.models.list()` 回傳的 id。 |

## 下一步

- [/typesafe/v1/systemone](https://atptoken.ai/zh-tw/docs/decision.md) — SDK 實際送出的請求與回應，逐欄說明。
- [模型查詢](https://atptoken.ai/zh-tw/docs/models.md) — 取得你的金鑰可以呼叫的模型 ID。
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — 每種狀態碼該怎麼處理。
