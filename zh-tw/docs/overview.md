# 總覽

> Source: https://atptoken.ai/zh-tw/docs/overview/

ATP 用一個 API 提供多家 AI 模型，供應商出問題時會自動切換，帳單也只有一張。

- [快速開始](https://atptoken.ai/zh-tw/docs/quickstart.md)
  六個步驟，從儲值到在主控台看到第一筆請求。
- [API 參考](https://atptoken.ai/zh-tw/docs/chat.md)
  端點、參數、回應與錯誤碼。
- [SDK 與程式 Agent](https://atptoken.ai/zh-tw/docs/agents.md)
  把 OpenAI、Anthropic、Google SDK，或 Claude Code、Codex 指向 Gateway，或加上 ATP 的 MCP 伺服器（<https://mcp.atptoken.ai/mcp>）。
- [使用主控台](https://atptoken.ai/zh-tw/docs/console-setup.md)
  設定組織、專案與金鑰，再追蹤用量與帳單。

## 送出第一筆請求

把 `MODEL_ID` 換成 [GET /v1/models](https://atptoken.ai/zh-tw/docs/models.md) 回傳的模型 ID（這份清單列的是 `/v1/chat/completions` 的文字模型），或從範例上方的模型選單挑一個。先把專案 API 金鑰放進 `$ATP_API_KEY`；[快速開始](https://atptoken.ai/zh-tw/docs/quickstart.md)有完整步驟。`stream` 不送或送 `false`，會收到一個 JSON；要串流就送 `true`。

```curl
curl https://api.atptoken.ai/v1/chat/completions \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID",
    "stream": false,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

## 你會得到什麼

- **一個 API，多種模型。** `GET /v1/project/models` 會列出你的專案（project）允許的全部模型，文字、媒體、嵌入、決策、提示詞模型都在裡面。詳見[列出這把金鑰能用的模型](https://atptoken.ai/zh-tw/docs/models.md)。
- **三種 wire format（請求格式）。** 官方 OpenAI、Anthropic、Google GenAI SDK 都可以直接用，只要換 base URL、金鑰和模型 ID。Claude 模型用 Anthropic 格式，Gemini 文字模型用 Gemini 格式，其他文字模型用 OpenAI 格式。文字模型用錯端點會回 `422`，訊息會寫出正確的那一個。
- **自動備援（fallback）。** 一個模型背後可以有多家供應商，某一家不穩時，同一個模型 ID 還是能繼續用。詳見[供應商路由與備援](https://atptoken.ai/zh-tw/docs/provider-routing.md)。
- **單一帳單。** 所有模型與供應商的用量都用點數計費。詳見[點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md)。

## 三種串接方式

| 方式 | 適合 |
|---|---|
| API | 想完全自己控制，不限語言，也不必裝套件 |
| SDK | 沿用手上的 OpenAI / Anthropic / Google SDK，保有型別檢查 |
| 程式 Agent | Claude Code、Codex 等支援上述格式的工具 |

## AI 成本與閘道相關文章

- [LLM 成本優化：企業降低 AI 花費的 10 個做法](https://atptoken.ai/zh-tw/blog/enterprise-ai-cost-management-guide/)
- [LLM 閘道比較 2026](https://atptoken.ai/zh-tw/blog/ai-gateway-comparison-2026/)
- [LLM 上線後帳單為什麼暴增](https://atptoken.ai/zh-tw/blog/why-ai-bills-explode-after-go-live/)

## 下一步

- [快速開始](https://atptoken.ai/zh-tw/docs/quickstart.md) — 建立一把專案金鑰，六個步驟送出第一個請求。
- [運作方式](https://atptoken.ai/zh-tw/docs/how-it-works.md) — 一個請求會經過哪些步驟：驗證、模型授權、路由與計費。
- [價格與計費方式](https://atptoken.ai/zh-tw/docs/pricing-model.md) — 輸入與輸出 token 怎麼換算成點數。沒有月費。
