# 模型目錄裡有的模型，為什麼呼叫還是回 403

> 來源: https://atptoken.ai/zh-tw/blog/model-catalog-vs-access-control/
> 發表於: 2026-08-28 · 作者: Hung Chien (技術商務經理)

模型目錄列的是平台有哪些模型，專案的允許清單才決定金鑰能呼叫哪些，清單外的模型會回 403。附請求範例，以及 OpenAI 和 OpenRouter 的做法。

## 重點摘要

- 模型目錄列的是平台有哪些模型。在 ATP Token，金鑰能呼叫什麼，由專案的模型允許清單決定；呼叫清單外的模型，還沒送到供應商就會收到 403。
- OpenAI 用每個專案的 Model usage 設定做同一件事；OpenRouter 則用 guardrail 裡的模型允許清單。
- 每種用途各設一份允許清單，寫明模型與價格，例如客服機器人只允許 claude-haiku-4-5 與 gemini-3-5-flash。

模型目錄列出平台有哪些模型，模型存取控制決定某把金鑰能呼叫其中哪幾個，兩件事分開管。在 ATP Token，每次請求進來，閘道會核對專案的模型允許清單，呼叫不在清單上的模型，還沒送到供應商就先回 403。

## 能不能呼叫，要看四個問題

| 問題 | ATP Token 在哪裡檢查 | 不符合時 |
|---|---|---|
| 這把金鑰有效嗎？ | 驗證 | 401 |
| 平台上有這個模型嗎？ | [模型目錄](https://atptoken.ai/zh-tw/models) | 目錄裡找不到這個模型 |
| 這把金鑰的專案可以呼叫它嗎？ | 專案的允許模型 | 403，不會送到供應商 |
| 專案還有點數嗎？ | 專案的點數餘額 | 402 |

順序很重要。閘道先驗證金鑰，再拿模型比對專案的允許清單，接著路由到供應商，最後按 token 計費，從專案餘額扣點（[運作方式](https://atptoken.ai/zh-tw/docs/how-it-works)）。所以目錄裡有的模型，還是可能卡在第三列。

## GET /v1/models 回傳什麼

請求使用你的專案金鑰與 OpenAI 格式的 base URL：

```
curl https://api.atptoken.ai/v1/models \
  -H "Authorization: Bearer $ATP_API_KEY"
```

回應是 OpenAI 風格的清單，每個 `id` 就是請求裡 `model` 欄位要填的字串：

```
{
  "object": "list",
  "data": [
    { "id": "deepseek-v4-flash", "object": "model", "created": 1700000000, "owned_by": "llm-gateway" },
    { "id": "gpt-5.4", "object": "model", "created": 1700000000, "owned_by": "llm-gateway" }
  ]
}
```

這份清單只有能在 OpenAI 格式端點呼叫的對話模型（詳見[模型查詢](https://atptoken.ai/zh-tw/docs/models)）。專案允許的所有模型，要用 `GET /v1/project/models` 查。模型 ID 請從這兩份清單複製，不要抄供應商後台或部落格文章裡的名稱。

## 403 代表什麼

ATP Token 回傳 403，表示金鑰有效、模型 ID 也存在，但這個模型沒有在金鑰所屬的專案啟用（[錯誤碼](https://atptoken.ai/zh-tw/docs/errors)）。請求停在授權步驟，不會送到任何供應商。和 ATP 的其他回應一樣，它帶有 `x-request-id` 標頭。

常見的情況是，一位開發者在目錄裡看到 `claude-opus-4-8`，在功能分支把客服機器人換成它。客服機器人的專案只允許 claude-haiku-4-5 與 gemini-3-5-flash，所以 staging 第一筆請求就回傳 403。允許清單就是為了擋下這種情況。以 ATP 價格計算，2,000 token 的提示詞加 300 token 的回覆，在 [claude-opus-4-8](https://atptoken.ai/zh-tw/models/claude-opus-4-8/)（每百萬 token 輸入 5 美元、輸出 25 美元）要 1.75 點，在 [claude-haiku-4-5](https://atptoken.ai/zh-tw/models/claude-haiku-4-5/)（1 美元與 5 美元）只要 0.35 點，每則回覆差五倍。

用戶端收到 403 不要重試，再試幾次結果都一樣。把錯誤連同請求 ID 記錄下來，交給專案負責人，由對方改程式碼裡的模型，或請管理員放寬清單。

## OpenAI 與 OpenRouter 怎麼做同一件事

| 平台 | 模型規則放在哪 | 管到哪一層 |
|---|---|---|
| OpenAI API | 專案設定的 Limits 裡的 Model usage（[Help Center](https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform)） | 每個專案 |
| OpenRouter | Guardrail 裡的模型允許清單（[guardrails](https://openrouter.ai/docs/guides/features/guardrails)） | 每位成員或每把金鑰；多個 guardrail 同時適用時，只有所有 guardrail 都允許的模型可用 |
| ATP Token | 專案的允許模型（[工作區與專案](https://atptoken.ai/zh-tw/docs/resources)） | 每個專案，不能按金鑰設定；每個專案至少一個模型 |

在 OpenAI，Model usage 設定和專案的每月花費上限、通知門檻放在一起。在 OpenRouter，同一個 guardrail 還能設花費上限與供應商允許清單，以最嚴格的規則為準。在 ATP Token，允許清單和專案的點數分配放在一起，專案裡的每把金鑰兩者都繼承。

## 允許清單怎麼設：四個專案範本

| 專案 | 允許的模型 | ATP 價格，每百萬 token（輸入 / 輸出） | 分配建議 |
|---|---|---|---|
| support-bot-prod | [claude-haiku-4-5](https://atptoken.ai/zh-tw/models/claude-haiku-4-5/)、[gemini-3-5-flash](https://atptoken.ai/zh-tw/models/gemini-3-5-flash/) | 1 / 5 美元；1.5 / 9 美元 | 依回覆量推算 |
| coding-agent | [claude-sonnet-4-6](https://atptoken.ai/zh-tw/models/claude-sonnet-4-6/)、[gpt-5.4](https://atptoken.ai/zh-tw/models/gpt-5.4/) | 3 / 15 美元；2.5 / 15 美元 | 按團隊分配，每週檢視 |
| batch-classification | [deepseek-v4-flash](https://atptoken.ai/zh-tw/models/deepseek-v4-flash/)、qwen-3-7-flash | 0.2 / 0.4 美元；0.03 / 0.13 美元（提示詞 32K 以內） | 依任務推算 |
| research-sandbox | claude-opus-4-8、[gpt-5.5](https://atptoken.ai/zh-tw/models/gpt-5.5/) | 5 / 25 美元；5 / 30 美元 | 小額、固定 |

1. **通過評測的模型裡，先用單價最低的**，再加一個別家廠商的模型當備案。同一個模型 ID 在不同供應商之間的自動備援，閘道已經處理（[供應商路由與備援](https://atptoken.ai/zh-tw/docs/provider-routing)）；第二個模型是給你想在程式碼裡換模型時用的。在 Gemini 與 GPT 之間選擇，請見 [Gemini vs GPT](https://atptoken.ai/zh-tw/compare/gemini-vs-gpt/)。
2. 前沿模型另外開一個專案，給小額分配。研究團隊能用 Opus 與 GPT-5.5，客服機器人也不會因為改一行設定就換過去。
3. 把放寬清單當成變更申請處理。要有管理員權限才能改資源，活動紀錄會記下資源更新（[用量與紀錄](https://atptoken.ai/zh-tw/docs/monitoring)）。
4. 每份允許清單都搭配預算。只限制模型、不限制花費，帳單一樣會嚇人（[AI API 花費上限比較](https://atptoken.ai/zh-tw/blog/ai-spending-caps-that-work)）。

## 上線前先試過清單裡的每個模型

1. 在「資源」頁建立專案並選擇允許的模型（[工作區與專案](https://atptoken.ai/zh-tw/docs/resources)）。
2. 撥點數給專案，再從專案發金鑰（[管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys)）。
3. 呼叫 `GET /v1/project/models`，把模型 ID 原樣複製到設定檔。
4. 在 staging 對設定檔裡的每個模型各送一筆測試請求。200 表示有權限；403 表示專案清單裡沒有這個模型；422 表示這個模型走別的入口，訊息會寫出是哪一個。
5. 部署後在請求紀錄依狀態篩選，找出 403。

[快速開始：列出模型並送出第一筆請求](https://atptoken.ai/zh-tw/docs/quickstart)

## 延伸閱讀

- [一個專案一把金鑰](https://atptoken.ai/zh-tw/blog/one-project-one-key)
- [AI API 花費上限比較](https://atptoken.ai/zh-tw/blog/ai-spending-caps-that-work)
- [LLM 閘道比較 2026](https://atptoken.ai/zh-tw/blog/ai-gateway-comparison-2026)

## 常見問題

### GET /v1/models 會列出我的金鑰能用的所有模型嗎？

不會。它只列能在 OpenAI 格式端點呼叫的對話模型。要看專案允許的完整清單，請呼叫 GET /v1/project/models。

### 為什麼目錄裡有的模型，呼叫時卻回傳 403？

因為平台上雖然有這個模型，你的金鑰所屬的專案卻沒有啟用它。ATP Token 驗證金鑰後會檢查專案的允許清單，模型不在清單上就直接以 403 拒絕，不會送到供應商。請改用允許的模型，或請專案的管理員加入。

### 什麼是模型允許清單？

模型允許清單列出一個專案、一把金鑰或一位成員可以呼叫的模型 ID。程式碼裡寫什麼模型都一樣，只要不在清單上，平台一律拒絕。

### 可以限制 OpenAI 專案能用哪些模型嗎？

可以。在 OpenAI API 平台，專案的 Limits 設定裡有 Model usage，可選擇該專案能用哪些模型，旁邊就是每月花費上限與通知門檻。

### ATP Token 的模型權限是按金鑰還是按專案設定？

按專案。同一個專案的每把金鑰都繼承相同的允許模型，而且每個專案至少要允許一個模型。

---

Tags: 模型允許清單, LLM 存取控制, AI 閘道, ATP
