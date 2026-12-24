# 決策模型 API：具型別的問題、機率，以及如何呼叫 Jev（2026）

> 來源: https://atptoken.ai/zh-tw/blog/decision-model-api-typed-questions-jev/
> 發表於: 2026-12-16 · 作者: hung-chien (技術商務經理)

決策模型 API 用一次同步呼叫，針對一段文字回答具型別的問題並附上機率。本文說明請求格式、三種問題類型、SDK 設定，以及在 ATP Token 上的計費。

## 重點摘要

- 決策模型 API 收一段文字和一組具型別的問題，每個問題回一個具型別的答案，並附上程式可以拿來設門檻的機率。
- 在 ATP Token 上用 POST /typesafe/v1/systemone 或 TypeSafe SDK 呼叫 Jev；請求內容照你送的原樣交給模型，回應也原樣傳回。
- 決策呼叫只按輸入 token 計費，能不能呼叫 Jev 由專案的允許模型清單決定。

決策模型 API 針對一段文字回答具型別的問題，例如是非題的機率、在有標籤的選項中選一個，或依評分標準打分數，一次同步呼叫就完成。你送文字和問題，拿回每個問題一個具型別的答案，每個答案都附機率。ATP Token 上的決策模型 Jev 用 `POST /typesafe/v1/systemone` 呼叫，決策呼叫只按輸入 token 計費。

本文說明什麼時候該用決策模型、請求與回應的格式、三種問題類型，以及怎麼在專案上設定。

## 為什麼做判斷時，聊天模型不是合適的工具

多數分流和核准邏輯需要的是一個值，不是一段文章：這張工單急不急、該由哪個團隊處理、這次變更風險多高。聊天模型用文字回答，程式得自己解析回覆，還得猜模型有多確定。

決策模型把值和機率放進你自己命名的欄位。程式拿機率和門檻比較就能動作：高於某個值就呼叫值班工程師，介於兩個值之間送去人工複核，低於就忽略。門檻請用你自己流量中的已標註範例來決定，因為合適的數字取決於這個流程裡判錯一次的代價。

## 一個請求，三種問題類型

請求有 `model`、`state`（要判斷的文字或物件）和 `questions` 物件。`questions` 裡的每個 key 是你自己取的 id，答案會用同樣的 id 傳回。

### 是非題

一句要判斷的敘述，答案是 0 到 1 之間的數字。

```bash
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

### 選擇題

把選項放進 `criteria`，每個選項附一句說明。答案會指出選了哪個選項，並附每個選項的機率。

```json
"questions": {
  "team": {
    "type": "choice",
    "instructions": "Which team should handle this message?",
    "criteria": {
      "billing": "Invoices, refunds and payment problems",
      "outage": "The service is down or returning errors"
    }
  }
}
```

### 評分題

把有順序的評分標準放進 `criteria`，由低到高。答案是這個標準上的分數，每個等級各有機率。

```json
"questions": {
  "severity": {
    "type": "score",
    "instructions": "How severe is the problem for the customer?",
    "criteria": ["No impact", "Degraded", "Cannot do their work"]
  }
}
```

一個請求可以放多個任何類型的問題。模型只讀一次 `state`，所以問三個問題的成本大約是讀一遍輸入的成本。

## 回應長什麼樣子

```json
{
  "model": "jev-1.14.0",
  "answers": { "is_urgent": { "type": "noul", "noul": 0.99 } },
  "usage": { "input_tokens": 269, "output_tokens": 20 }
}
```

`answers` 的 id 和你的 `questions` 一致，`usage.input_tokens` 是計費量。ATP Token 把請求照你送的原樣交給決策模型，回應也原樣傳回，所以你看到的欄位就是模型自己的欄位。

## 用 TypeSafe SDK 呼叫

官方 TypeSafe SDK 只要改 base URL 和金鑰就能用。把 base URL 設成主機加上 `/typesafe`，SDK 會自己補上 `/v1/systemone`，壓縮過的請求內容也接受。

```python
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

`client.models.list()` 也能用，它會回傳你的專案可以呼叫的決策模型，id 就是你放進 `model` 的值。[決策 API 參考](https://atptoken.ai/zh-tw/docs/decision)有 Node.js 版本和每個欄位的說明。

## 在 ATP Token 上設定

Jev 和平台上其他模型一樣受治理：專案的允許清單有列它，專案才呼叫得到，而且一把金鑰只屬於一個專案。

1. 在主控台打開專案，把 `jev` 加進允許的模型。[模型目錄](https://atptoken.ai/zh-tw/models)列出有哪些模型，專案實際能呼叫哪些由允許清單決定，這個區分在[模型目錄與存取控制](https://atptoken.ai/zh-tw/blog/model-catalog-vs-access-control)有詳細說明。
2. 替這個專案發一把金鑰。每個工作負載一個專案、一把金鑰，花費才追得到來源，道理寫在[一專案一金鑰](https://atptoken.ai/zh-tw/blog/one-project-one-key)。
3. 用這把金鑰送上面的請求。
4. 打開專案的請求紀錄，拿輸入 token 對照帳單。

[閱讀決策 API 參考](https://atptoken.ai/zh-tw/docs/decision)

## 費用與存取

決策呼叫只按輸入 token 計費，所以費用跟著 `state` 加上問題文字的長度走，和答案長度無關。jev 的費率尚未公布，[價格頁](https://atptoken.ai/zh-tw/pricing)目前標示為即將公布。要核對一筆費用，[怎麼看懂 AI 帳單](https://atptoken.ai/zh-tw/blog/how-to-read-your-ai-bill)的逐步方法同樣適用，因為每次決策呼叫都是專案請求紀錄裡的一筆，有自己的輸入 token 數。

允許清單是逐專案檢查的，所以你可以讓一個團隊呼叫 Jev、另一個團隊不能，金鑰外洩時也只能碰到所屬專案的模型。

## 需要處理的錯誤

| 狀態 | 意思 | 該怎麼做 |
|---|---|---|
| 400 | 缺少 `model` | 送決策模型 id，例如 `jev` |
| 401 | API 金鑰缺少或無效 | 檢查金鑰和它所屬的專案 |
| 402 | 專案已沒有餘額 | 為專案儲值點數 |
| 422 | 這個模型不是你的專案可以呼叫的決策模型 | 加進允許清單，或修正 id |

模型本身的錯誤會照它送出的原樣傳回。完整清單在[錯誤碼參考](https://atptoken.ai/zh-tw/docs/errors)。

[建立專案金鑰並送出第一個決策請求](https://atptoken.ai/zh-tw/docs/quickstart)

## 延伸閱讀

- [模型目錄與存取控制](https://atptoken.ai/zh-tw/blog/model-catalog-vs-access-control)
- [一專案一金鑰](https://atptoken.ai/zh-tw/blog/one-project-one-key)
- [怎麼看懂 AI 帳單](https://atptoken.ai/zh-tw/blog/how-to-read-your-ai-bill)

## 常見問題

### 什麼是決策模型 API？

它是針對一段文字回答具型別問題的 API，例如是非題的機率、在有標籤的選項中選一個，或依評分標準打分數，一次同步呼叫就完成。答案是附有機率的結構化欄位，程式不用解析文章就能直接處理。

### Jev 端點支援哪些問題類型？

請求帶一個 questions 物件，每個問題有 type、instructions，選擇題和評分題另外有 criteria。本文的範例用是非題（noul）、選擇題和評分題，這三種是官方 TypeSafe SDK 會組出來的格式。

### 在 ATP Token 上，Jev 的呼叫怎麼計費？

只按輸入 token 計費。回應裡的 usage.input_tokens 就是計費量，費用記在擁有該 API 金鑰的專案。

### 怎麼用程式呼叫 Jev？

用專案金鑰送 POST /typesafe/v1/systemone，或把官方 TypeSafe SDK 的 base URL 指到 https://api.atptoken.ai/typesafe 並把 model 設為 jev。這個模型必須在專案的允許清單內。

---

Tags: 決策模型 API, Jev, 具型別問題, ATP
