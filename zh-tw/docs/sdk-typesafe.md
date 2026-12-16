# TypeSafe SDK

> Source: https://atptoken.ai/zh-tw/docs/sdk-typesafe/

直接用官方 TypeSafe SDK（Python 是 `typesafe-sdk`，Node.js 是 `@typesafe-ai/sdk`），不改任何東西，就能對一段文字向 [Jev](https://atptoken.ai/zh-tw/docs/decision/) 提出有型別的問題。把 base URL 設成 Gateway 加上 `/typesafe`，帶上專案 API 金鑰，模型 id 用 `jev`。

## 開始之前

- 一把專案 API 金鑰（`atp-…`），且該專案允許使用 `jev`。專案的允許清單沒有它時，呼叫會回 `403`，不會計費。
- Python 3.10 以上，或 Node.js 22 以上。
- 決策呼叫只依輸入 token 計費，計到金鑰所屬的專案。

## 設定 client

| 設定 | 值 |
|---|---|
| Base URL | `https://api.atptoken.ai/typesafe` |
| 驗證 | 你的專案 API 金鑰，填在 SDK 的 `api_key` |
| 模型 | `jev`（用 `client.models.list()` 看你的專案可用哪些） |

給 SDK 的只有網域加 `/typesafe`，後面不要再加東西：SDK 會自己接上 `/v1/systemone`，也就是 [/typesafe/v1/systemone](https://atptoken.ai/zh-tw/docs/decision/) 這個端點。壓縮過的請求內容可以直接送。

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

送出一個問題。答案裡出現 0 到 1 之間的數字，代表呼叫已經到達 Jev 並且計費。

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

`client.models.list()` 會回傳你的專案可以呼叫的決策模型，用的是你要填進 `model` 的 id。`description` 與 `release_date` 是空的。

## 疑難排解

| 症狀 | 原因 | 解法 |
|---|---|---|
| `401` | 沒帶 API 金鑰，或金鑰無效。 | 把有效的專案金鑰填在 `api_key`。 |
| `403` | `jev` 不在專案的允許模型清單裡。 | 到專案的模型設定加上它。這次呼叫不會計費。 |
| `402` | 專案已經沒有餘額。 | 為專案儲值點數。 |
| `404` 或回一個 HTML 頁面 | base URL 少了 `/typesafe`，或結尾多接了 `/v1/systemone`。 | 完整寫成 `https://api.atptoken.ai/typesafe`。 |
| `422` | `model` 不是你的專案可以呼叫的決策模型。 | 用 `client.models.list()` 回傳的 id。 |

## 下一步

- [/typesafe/v1/systemone](https://atptoken.ai/zh-tw/docs/decision/) — SDK 實際送出的請求與回應，逐欄說明。
- [列出平台可用模型](https://atptoken.ai/zh-tw/docs/models/) — 取得你的金鑰可以呼叫的模型 ID。
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors/) — 每種狀態碼該怎麼處理。
