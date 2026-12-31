# 常見問題：連接 Gateway、模型與計費

> Source: https://atptoken.ai/zh-tw/docs/faq/

常見問題的簡短回答：怎麼接上 Gateway、能呼叫哪些模型、用量怎麼計費。

## 連接 Gateway

### 有 MCP 伺服器嗎？

有：`atptoken-api-docs`，網址 `https://mcp.atptoken.ai/mcp`。它讓 Claude Code、Codex 等 Agent 可以查 API 文件、即時查模型，並在送影片任務前先檢查。加入時不需要金鑰；只有「即時查模型」要帶你的金鑰。各工具的設定方式見[加入 ATP MCP 伺服器](https://atptoken.ai/zh-tw/docs/mcp.md)。

### 我需要特別的 SDK 嗎？

不用。官方 OpenAI、Anthropic 與 Google GenAI（`google-genai`）SDK 都可以直接用，把 base URL 指向 Gateway，再帶上專案（project）API 金鑰。舊的 `google-generativeai` 已棄用。每個模型只支援一種 SDK 格式；用錯端點會回 `422`，訊息會寫出正確的那一個。詳見[把程式 Agent 接上 ATP](https://atptoken.ai/zh-tw/docs/agents.md)。

### base URL 是什麼？

Anthropic 與 Gemini 格式用 `https://api.atptoken.ai`（Gemini 另外要設 `apiVersion: "v1beta"`），OpenAI 格式用 `https://api.atptoken.ai/v1`。各 SDK 頁會列出確切值。

可用的路徑開頭有 `/v1`、`/v1beta`、`/omni`、`/typesafe` 和 `/upload`。

呼叫其他路徑，或 OpenAI 格式的 base URL 少了 `/v1`，會收到 `403` 和一個 HTML 頁面。

### 可以串流回應嗎？

可以，把 `stream` 設成 `true`。送 `false` 或不帶這個欄位，會收到一個 JSON。

Gemini 沒有 `stream` 欄位，要換成 `:streamGenerateContent` 端點，詳見 [Gemini SSE](https://atptoken.ai/zh-tw/docs/sse-gemini.md)。

## 模型與可用性

### 我的金鑰能呼叫哪些模型？

只有它所屬專案允許的模型。完整清單用同一把金鑰呼叫 `GET /v1/project/models`，文字、媒體、嵌入、決策、提示詞模型都在裡面。

`GET /v1/models` 是 OpenAI 格式的清單，只列 `/v1/chat/completions` 與 `/v1/responses` 收的對話模型，所以 `claude-*`（用 `/v1/messages`）、Gemini（在 `/v1beta/models`）、媒體與嵌入模型都不在上面。

`GET /v1/models` 上沒有，不代表不能用。以 `GET /v1/project/models` 為準：連那裡都沒有，才是專案沒有啟用，請求會回 `403`，不收費。詳見[列出這把金鑰能用的模型](https://atptoken.ai/zh-tw/docs/models.md)。

### 某個供應商掛掉會怎樣？

一個模型可以有多家供應商，其中一家出問題時，Gateway 會自動改用另一家。若某模型的所有供應商都不可用，你會收到帶 `Retry-After` 的 `503`。詳見[供應商路由與備援](https://atptoken.ai/zh-tw/docs/provider-routing.md)。

### 為什麼推理模型回傳 200，內容卻是空的？

`max_tokens` 設太低了。推理模型（extended thinking）的思考也算在這個額度裡。額度在產生可見輸出前就用完時，你會拿到空的 `200`；在 `/v1/chat/completions`，`finish_reason` 會是 `length` 或 `max_output_tokens`，看模型而定。

把 `max_tokens` 調高到「思考 + 預期輸出」都夠用。詳見[錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md)。

### ATP Token 只有文字模型嗎？

不是。目錄還包含圖像、影片、語音（TTS）與嵌入（embedding）模型。媒體都是非同步：先建立任務、輪詢，再於 24 小時內從簽章 URL 下載。各模態的用途與計費方式見[媒體模型](https://atptoken.ai/zh-tw/docs/media.md)。

## 計費與用量

### 怎麼計費？點數可以退款嗎？

文字模型依輸入和輸出 token 計費，其他類型的模型各有自己的計費單位。用量以點數扣款（1 點 = 0.01 美元）。儲值與點數都不能退款。詳見[點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md)與[儲值與錢包](https://atptoken.ai/zh-tw/docs/topup.md)。

### 我怎麼看花了多少？

用量頁依模型與金鑰加總點數與 token；要一筆一筆查，看請求紀錄。一個請求只計費一次，不管中間試了幾次：同一個請求在紀錄裡可能有好幾列，不要加總。詳見[用量與紀錄](https://atptoken.ai/zh-tw/docs/monitoring.md)與[追蹤點數花在哪裡](https://atptoken.ai/zh-tw/docs/spend.md)。

## 下一步

- [快速開始](https://atptoken.ai/zh-tw/docs/quickstart.md) — 建立一把專案金鑰，送出第一個請求。
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — 每個狀態碼代表什麼、先檢查什麼。
- [點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md) — 用量怎麼換算成點數、點數花在哪裡。
