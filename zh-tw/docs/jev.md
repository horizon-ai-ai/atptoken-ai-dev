# jev 決策模型

> Source: https://atptoken.ai/zh-tw/docs/jev/

`POST /typesafe/v1/systemone`

`jev` 是決策模型。你送一段文字（`state`）和指定型別的 `questions`，它會逐題回答並附上機率。呼叫是同步的，body 照你送的轉發，回應也原樣傳回。

## 一覽

| | |
| --- | --- |
| 模型 ID | `jev` |
| 端點 | `POST /typesafe/v1/systemone` |
| 輸入 | `state`（要判斷的內容）與 `questions`（以你自己的 id 當 key） |
| 計費 | **只按輸入 token**，輸出不收費 |

## 請求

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

問題型別、回應欄位與錯誤見 [/typesafe/v1/systemone](https://atptoken.ai/zh-tw/docs/decision.md)。官方客戶端是 [TypeSafe SDK](https://atptoken.ai/zh-tw/docs/sdk-typesafe.md)。

## 下一步

- [/typesafe/v1/systemone](https://atptoken.ai/zh-tw/docs/decision.md) — 請求、回應與錯誤。
- [TypeSafe SDK](https://atptoken.ai/zh-tw/docs/sdk-typesafe.md) — 官方客戶端。
