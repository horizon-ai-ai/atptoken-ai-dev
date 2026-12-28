# Gateway 運作方式：一個請求經過的四個階段

> Source: https://atptoken.ai/zh-tw/docs/how-it-works/

Gateway 位在你的程式和上游模型供應商之間。不論你用哪種 SDK 格式，每個請求都會經過相同的四個階段。

## 請求經過的路徑

你的程式帶著 `atp-…` 金鑰，用 OpenAI、Anthropic 或 Gemini 格式送出請求。Gateway 依序走完下面四個階段，再由選中的供應商執行模型。

**一個請求經過 Gateway**

1. 驗證 — 金鑰檢查 — 沒帶、已停用或過期都回 `401 token_revoked`
2. 檢查模型權限 — 專案允許的模型 — 專案沒開放回 `403`，用錯端點回 `422`
3. 路由到供應商 — 自動備援 — 遇到供應商錯誤或逾時就切換
4. 計費 — 點數 — 餘額耗盡回 `402`

## 1. 驗證

Gateway 會先驗證專案（project）API 金鑰，並在轉送上游前移除，所以供應商看不到你的 ATP 金鑰。金鑰可以放在 `Authorization: Bearer` 或 `x-api-key`。金鑰沒送、被停用或過期，都會回 `401 token_revoked`，先檢查 header 有沒有送出去。詳見[驗證方式](https://atptoken.ai/zh-tw/docs/auth.md)。

## 2. 檢查模型權限

請求的模型必須是專案允許的模型。專案沒開放時，請求送到供應商之前就會回 `403`，不收費。模型權限設在專案，不是設在金鑰。另外，每個模型只能從它那種格式的端點呼叫：OpenAI 格式是 `/v1/chat/completions` 或 `/v1/responses`，Anthropic 格式是 `/v1/messages`，Gemini 格式是 `/v1beta/models/{model}:generateContent`。用錯端點會回 `422`，訊息會寫出正確的那一個。詳見[列出這把金鑰能用的模型](https://atptoken.ai/zh-tw/docs/models.md)。

## 3. 路由到供應商

Gateway 會從提供這個模型的供應商裡挑一家，遇到供應商錯誤或逾時就換另一家。不管最後是哪一家回應，你呼叫的都是同一個模型 ID。詳見[供應商路由與備援](https://atptoken.ai/zh-tw/docs/provider-routing.md)。

## 4. 計費

輸入與輸出 token 會換算成點數，從專案的餘額扣款。一個請求只計費一次，不管中間試了幾次：同一個請求在紀錄裡可能有好幾列，不要加總。餘額用完時，請求會回 `402`。詳見[點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md)。

## 哪些由 Gateway 處理，哪些維持不變

你用哪種 SDK 格式送出，就收到同一種格式的回應。Gateway 不會把一種格式轉成另一種，但會在請求裡加上少量內容。

| 項目 | Gateway 怎麼處理 |
|---|---|
| 金鑰驗證與供應商驗證 | 由 Gateway 處理 |
| 模型權限檢查 | 由 Gateway 處理 |
| 供應商挑選與自動備援（fallback） | 由 Gateway 處理 |
| 計費與點數扣款 | 由 Gateway 處理 |
| 請求格式 | 維持 SDK 的格式 |
| 請求內容 | 你沒設快取時，可能補上快取設定 |
| 回應格式 | 維持 SDK 的格式 |
| 串流事件 | 維持 SDK 的事件格式 |
| 模型輸出 | 不改內容 |

`usage` 的輸入 token 可能比你自己的文字多幾個。快取設定見[提示快取](https://atptoken.ai/zh-tw/docs/messages.md#提示快取)。

### 搬移既有的整合

要把既有的 OpenAI、Anthropic 或 Gemini 整合搬過來，只要改三個地方：base URL、金鑰和模型 ID。前提是你要呼叫的模型支援那個 SDK 的格式。另外注意兩件事：

- `stream` 不送或送 `false`，會收到一個 JSON；要串流就送 `true`。
- HTTP `200` 不代表模型用到了你送的每個欄位。有些模型遇到不支援的欄位會直接忽略，重要的欄位請先測過。

每個 API 回應都帶 `x-request-id`，回報問題時請附上。

## 四個階段的詳細說明

- [驗證方式](https://atptoken.ai/zh-tw/docs/auth.md)
  金鑰可以放在哪些位置，以及 `401` 到底代表什麼。
- [列出這把金鑰能用的模型](https://atptoken.ai/zh-tw/docs/models.md)
  把模型 ID 寫死之前，先列出這把專案金鑰能呼叫哪些模型。
- [供應商路由與備援](https://atptoken.ai/zh-tw/docs/provider-routing.md)
  Gateway 什麼時候會改用另一家供應商，以及你會看到哪些狀態碼。
- [點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md)
  哪些用量會計費，以及專案餘額用完時會發生什麼事。

## 下一步

- [快速開始](https://atptoken.ai/zh-tw/docs/quickstart.md) — 透過 Gateway 送出第一個請求。
- [直接用 OpenAI API，還是接 OpenAI 相容閘道](https://atptoken.ai/zh-tw/blog/openai-api-vs-enterprise-ai-gateway/) — 直接呼叫供應商與經過閘道的差別。
- [LLM 閘道比較 2026](https://atptoken.ai/zh-tw/blog/ai-gateway-comparison-2026/) — 各家 AI 閘道的比較。
