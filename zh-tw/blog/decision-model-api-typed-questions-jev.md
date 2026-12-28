# 決策模型 API：讓 Jev 回答是非題、選擇題和評分題

> 來源: https://atptoken.ai/zh-tw/blog/decision-model-api-typed-questions-jev/
> 發表於: 2026-12-16 · 作者: Hung Chien (技術商務經理)

把一段文字和幾個問題送給 Jev，每題拿回一個答案和機率，程式可以直接拿機率設門檻。只按輸入 token 計費，附請求範例和 SDK 設定。

## 重點摘要

- 把一段文字和一組固定格式的問題送給決策模型 API，每題會回一個固定格式的答案和機率，程式可以拿機率設門檻。
- 在 ATP Token 上用 POST /typesafe/v1/systemone 或 TypeSafe SDK 呼叫 Jev；請求內容照你送的原樣交給模型，回應也原樣傳回。
- 決策呼叫只按輸入 token 計費，能不能呼叫 Jev，由專案的模型允許清單決定。

決策模型 API 針對一段文字回答固定格式的問題：是非題給機率，選擇題從你列的選項裡挑一個，評分題照評分標準給分。你送出文字和問題，一次同步呼叫就拿回每題的答案，每個答案都附機率。ATP Token 上的決策模型 Jev 用 `POST /typesafe/v1/systemone` 呼叫，只按輸入 token 計費。

## 對話模型為什麼不適合做判斷

分流和核准這類邏輯，多半只需要一個明確的值：這張工單急不急、該由哪個團隊處理、這次變更風險多高。對話模型用文字回答，程式得自己解析回覆，還得猜模型有多確定。

決策模型把值和機率放進你自己命名的欄位。程式拿機率和門檻一比，就知道下一步：高於某個值就呼叫值班工程師，介於兩個值之間送去人工複核，低於就忽略。門檻要設多少，請從自己的流量挑一批範例、標註好再決定，因為每個流程判錯一次的代價不同。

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

把有順序的評分標準放進 `criteria`，由低到高。答案是依這份標準給的分數，每個等級各有機率。

```json
"questions": {
  "severity": {
    "type": "score",
    "instructions": "How severe is the problem for the customer?",
    "criteria": ["No impact", "Degraded", "Cannot do their work"]
  }
}
```

一個請求可以放好幾個問題，類型不限。模型只讀一次 `state`，所以問三個問題的成本，大約等於讀一遍輸入。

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

## 把 Jev 開給你的專案用

Jev 的控管方式和平台上其他模型一樣：專案的允許清單有列它，專案才呼叫得到，而且一把金鑰只屬於一個專案。

1. 在主控台打開專案，把 `jev` 加進允許的模型。[模型目錄](https://atptoken.ai/zh-tw/models)列出有哪些模型，專案實際能呼叫哪些由允許清單決定，兩者差在哪，請看[模型目錄裡有的模型，為什麼呼叫還是回 403](https://atptoken.ai/zh-tw/blog/model-catalog-vs-access-control)。
2. 替這個專案發一把金鑰。每個工作負載一個專案、一把金鑰，花費才追得到來源，道理寫在[一個專案一把金鑰](https://atptoken.ai/zh-tw/blog/one-project-one-key)。
3. 用這把金鑰送出前面的範例請求。
4. 打開專案的請求紀錄，拿輸入 token 對照帳單。

## 費用與權限

決策呼叫只按輸入 token 計費，所以費用跟著 `state` 加上問題文字的長度走，和答案長度無關。費率是每百萬輸入 token 0.042 美元，列在 [Jev 模型頁](https://atptoken.ai/zh-tw/models/jev/)。要核對一筆費用，可以照 [LLM token 成本怎麼算](https://atptoken.ai/zh-tw/blog/how-to-read-your-ai-bill)的步驟，因為每次決策呼叫都是專案請求紀錄裡的一筆，有自己的輸入 token 數。

允許清單是逐專案檢查的，所以你可以讓一個團隊呼叫 Jev、另一個團隊不能，金鑰外洩時也只能碰到所屬專案的模型。

## 需要處理的錯誤

| 狀態 | 意思 | 該怎麼做 |
|---|---|---|
| 400 | 缺少 `model` | 送決策模型 id，例如 `jev` |
| 401 | API 金鑰缺少或無效 | 檢查金鑰和它所屬的專案 |
| 402 | 專案已沒有餘額 | 再撥點數給專案 |
| 422 | 這個模型不是你的專案可以呼叫的決策模型 | 加進允許清單，或修正 id |

模型本身的錯誤會原樣傳回。完整清單在[錯誤碼](https://atptoken.ai/zh-tw/docs/errors)。

## 延伸閱讀

- [模型目錄裡有的模型，為什麼呼叫還是回 403](https://atptoken.ai/zh-tw/blog/model-catalog-vs-access-control)
- [一個專案一把金鑰](https://atptoken.ai/zh-tw/blog/one-project-one-key)
- [LLM token 成本怎麼算](https://atptoken.ai/zh-tw/blog/how-to-read-your-ai-bill)

## 常見問題

### 什麼是決策模型 API？

決策模型 API 針對一段文字回答固定格式的問題：是非題給機率，選擇題從你列的選項裡挑一個，評分題依評分標準打分數，一次同步呼叫就完成。答案是附機率的結構化欄位，程式不用解析文字就能直接處理。

### Jev 端點支援哪些問題類型？

是非題（noul）、選擇題和評分題，這三種就是官方 TypeSafe SDK 會組出來的格式。questions 物件裡的每個問題都有 type 和 instructions，選擇題和評分題另外要有 criteria。

### 在 ATP Token 上，Jev 的呼叫怎麼計費？

只按輸入 token 計費。回應裡的 usage.input_tokens 就是計費量，費用記在擁有該 API 金鑰的專案。

### 怎麼用程式呼叫 Jev？

用專案金鑰送 POST /typesafe/v1/systemone，或把官方 TypeSafe SDK 的 base URL 指到 https://api.atptoken.ai/typesafe 並把 model 設為 jev。這個模型必須在專案的允許清單內。

---

Tags: 決策模型 API, Jev, 固定格式問題, ATP
