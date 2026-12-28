# AI API 花費上限比較：OpenAI、Anthropic、OpenRouter、Vercel 與 ATP Token

> 來源: https://atptoken.ai/zh-tw/blog/ai-spending-caps-that-work/
> 發表於: 2026-08-12 · 作者: Hung Chien (技術商務經理)

超過花費上限時，OpenAI 回 429、Anthropic 回 400，Vercel 和 OpenRouter 的金鑰上限回 402。五個平台的上限設在哪一層、多久重置，以及每月 2,000 美元怎麼分給各專案。

## 重點摘要

- 同樣叫花費上限，超過之後的反應各家不同：OpenAI 硬上限回傳 429，Anthropic 工作區上限回傳 400，Vercel 與 OpenRouter 金鑰上限回傳 402，OpenRouter guardrail 回傳 403。
- 重置週期也不同：OpenAI 與 Anthropic 按月重置，OpenRouter 與 Vercel 可選每日、每週或每月，ATP Token 的專案額度不會自動重置，用完要再撥點數。
- 依用途拆預算：每月 2,000 美元等於 200,000 點，分給正式環境客服機器人、staging 專案、coding agent 沙盒，並保留一筆未分配的備用額度。

AI API 花費上限，是一把金鑰、一個專案、一個工作區或整個組織最多能花多少錢，超過之後平台就不再處理它的請求。上限設在哪一層，跟金額本身一樣重要：下面比較的五個平台，適用範圍、重置週期，以及到達上限時程式收到的 HTTP 狀態碼都不一樣。各平台的行為以官方文件為準，除非另外註明，都是 2026 年 10 月的內容。後面再把每月 2,000 美元的預算換成 ATP Token 點數，分給各個專案，算式都列出來。

## AI API 花費上限一覽

| 設定位置 | 範圍 | 重置 | 到達上限時 | 狀態碼 |
|---|---|---|---|---|
| [OpenAI API](https://developers.openai.com/api/docs/guides/rate-limits) | 組織或專案 | 每月 | 花費提醒：只通知，請求照樣處理。硬上限：受影響的請求失敗 | 429 |
| [Anthropic Console](https://platform.claude.com/docs/en/api/rate-limits) | 組織或工作區（工作區上限不能超過組織上限） | 每月 | 請求被拒，直到調高上限或當月結束 | 自訂上限 400；等級上限 429 |
| [OpenRouter guardrails](https://openrouter.ai/docs/guides/features/guardrails) | 每位成員或每把金鑰 | 每日、每週或每月 | 請求被拒 | 403 |
| [OpenRouter 金鑰點數上限](https://openrouter.ai/docs/api_reference/limits) | 每把金鑰 | 每日、每週、每月或不重置 | 請求被拒 | 402 |
| [Vercel AI Gateway 預算](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets) | 團隊、專案、金鑰或團隊成員 | 每日、每週、每月或不重置 | 軟上限：超過上限的那一筆會跑完，之後的請求被拒 | 402 |
| [ATP Token](https://atptoken.ai/zh-tw/docs/credits) | 專案，點數由組織、工作區一路撥到專案 | 不重置；撥下去的點數會一直留著，直到用完或移走 | 專案餘額用盡後請求被拒 | 402 |

狀態碼決定用戶端接下來該怎麼做。429 看起來像一般的速率限制，多數 SDK 會自動重試。Anthropic 文件特別註明，花費等級上限的 429 不帶 `retry-after` 標頭，在恢復之前重試都會失敗。402 或 400 重試也不會成功。用戶端應該讀錯誤內容，然後停下來。

## 各平台怎麼執行花費上限

### OpenAI：專案花費上限

OpenAI 建議把 staging 與正式環境分成不同專案，並且可以[替每個專案設定自訂的速率與花費上限](https://developers.openai.com/api/docs/guides/production-best-practices)。在專案的 Limits 設定裡，可以設定每月花費上限、通知門檻，以及這個專案能用哪些模型（[OpenAI Help Center](https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform)）。

花費提醒會發通知，請求照樣處理。硬性花費上限會讓受影響的請求回傳 429。再往上還有用量等級的上限：Free 每月 100 美元，付費等級 Build、Launch、Grow 分別是每月 500 美元、5,000 美元、200,000 美元。要注意，花費上限和速率限制用的是同一個狀態碼。處理速率限制的重試迴圈如果不檢查錯誤內容，就會對著預算已經用完的專案一直重送。

### Anthropic Console：工作區花費上限

Claude Console 的[工作區](https://platform.claude.com/docs/en/manage-claude/workspaces)各自有每月花費上限，以及每個模型的速率上限，兩者都可以設得比組織低，但不能更高。API 金鑰可以限定在單一工作區。Default Workspace 的上限不會計入或擋下其中部分用量（Console playground、Managed Agents 工作階段，以及用 Console 帳號登入的 Claude Code 或 Claude Desktop），所以要受上限控管的金鑰，請放在另外建立的工作區。

到達你自己設定的上限時，請求回傳 HTTP 400（`invalid_request_error`），訊息會寫何時恢復。等級上限（Start 每月 500 美元、Build 1,000 美元、Scale 200,000 美元）則回傳 429，用量暫停到下個月 1 日 00:00 UTC。只有 Console 自動建立的 Claude Code 工作區，才能替每位使用者設每月花費上限。

### OpenRouter：guardrails 與單一金鑰點數上限

OpenRouter 有兩套機制。Guardrails 由組織管理員針對成員或金鑰設定，可以設一個每日、每週或每月重置的美元花費上限；超過的請求收到 403。Guardrail 也能設模型與供應商的允許清單；多個 guardrail 同時適用時，以最嚴格的規則為準。

單一金鑰點數上限所有方案都能用。每把金鑰有 `limit` 與 `limit_reset`（每日、每週、每月或不重置），在 UTC 午夜重置。額度用完的金鑰回傳 402。工作區層級預算也是所有方案都能用（[OpenRouter 文件](https://openrouter.ai/docs/guides/features/workspaces/workspace-budgets)，2026-12-22 查閱）。

### Vercel AI Gateway：幾種預算會疊加

Vercel 的預算有四種範圍（團隊、專案、API 金鑰、團隊成員），而且會疊加，適用的預算只要有一個用完，請求就過不了。重置週期可選每日、每週、每月或不重置，皆以 UTC 計。超過預算回傳 402 與 `quota_for_entity_exceeded`，訊息會寫出是哪個範圍用完。

Vercel 把自家的預算稱為軟上限：每筆請求開始時才檢查，所以超過上限的那一筆仍會跑完。可選的 email 提醒在 50%、75%、100% 觸發。有兩個細節容易漏看。第一，API 金鑰只有在建立時用 REST API 的 `projectId` 綁定到專案，花費才會算進該專案預算，否則專案預算只看該專案部署的 OIDC token。第二，自帶供應商金鑰（BYOK）的花費不計入任何預算。

### ATP Token：每個專案有自己的預付額度

ATP Token 用預付點數控制花費。點數（1 點 = 0.01 美元）由組織撥到工作區、再撥到專案，每把金鑰都從自己專案的餘額扣。餘額用盡時，閘道會在計費階段以 402 拒絕請求（[運作方式](https://atptoken.ai/zh-tw/docs/how-it-works)）。扣款在請求完成後才結算，所以專案可能超出分配額度；超出後專案會標示為「已超支」（In debt），請求會被拒絕，直到再撥點數給它。

這裡沒有重置週期。隨用隨付點數不會過期，沒用完的分配會留到下個月。要做月預算，就每個月分配一次，或使用專案自動儲值：隨用隨付的專案在餘額低於門檻時自動補點，單次扣款與每月扣款都可以設上限。開啟自動儲值後，一個月最多補多少點，由每月扣款上限決定。

## 設定花費上限的原則

1. **每個工作負載分開設上限。** 每個正式服務一個專案，staging 一個，每個沙盒一個。組織層級的總上限一觸發，所有產品會一起停，包括正常運作的那些。金鑰的部分請見[一個專案一把金鑰](https://atptoken.ai/zh-tw/blog/one-project-one-key)。
2. 用戶端程式收到預算錯誤就停下來。遇到 402、Anthropic 的 400 上限錯誤、花費上限造成的 429，都要停止並通知負責人，不要套用指數退避重試。
3. 每個上限都從單位成本推算。每筆請求的 token 數乘上模型費率，再乘上預估量，得到一個能向財務說明、流量變了也能調整的數字。
4. 在最上層保留未分配的備用額度。正式環境的額度如果在 27 號見底，管理員幾分鐘內就能撥點過去，不必動到 staging。
5. 每週對照一次「已分配」與「已用」。ATP Token 的[用量頁面](https://atptoken.ai/zh-tw/docs/spend)在每一層都同時顯示兩者。想要自動警示的話，可以用主控台 API 輪詢專案的即時餘額（[用量與餘額](https://atptoken.ai/zh-tw/docs/console-api-usage)），發到你自己的頻道。

## 實際算一次：每月 2,000 美元的 AI 預算換成點數

2,000 美元等於 200,000 點。下面示範一種拆法：分給三個專案，再留一筆備用額度。

| 專案 | 工作區 | 允許的模型 | 分配 | 夠用來做什麼 |
|---|---|---|---|---|
| support-bot-prod | Production | [claude-haiku-4-5](https://atptoken.ai/zh-tw/models/claude-haiku-4-5/) | 140,000 點（1,400 美元） | 約 400,000 則回覆 |
| support-bot-staging | Pre-production | claude-haiku-4-5 | 10,000 點（100 美元） | 約 28,500 次測試呼叫 |
| coding-agent-sandbox | Engineering | [claude-sonnet-4-6](https://atptoken.ai/zh-tw/models/claude-sonnet-4-6/) | 30,000 點（300 美元） | 約 23 個開發者工作天 |
| 未分配備用額度 | 組織 | 無 | 20,000 點（200 美元） | 緊急補點 |

客服機器人用 claude-haiku-4-5，ATP 價格是每百萬輸入 token 1 美元、每百萬輸出 token 5 美元。一則典型回覆用 2,000 個輸入 token、300 個輸出 token，成本是 2,000 × 1 / 1,000,000 + 300 × 5 / 1,000,000 = 0.0035 美元，也就是 0.35 點。140,000 點 ÷ 0.35 = 每月 400,000 則回覆，約每天 13,300 則。

再假設 staging 有個重試 bug，每秒打 5 次請求，每次一樣 0.35 點，等於每秒燒掉 1.75 點，10,000 點的 staging 額度大約撐 10,000 ÷ 1.75 ≈ 5,700 秒，約 95 分鐘。接著 staging 收到 402，正式環境照常回覆客戶。如果沒有拆開，同一個迴圈從週五 18:00 跑到週一 09:00（63 小時，226,800 秒），會花掉 226,800 × 1.75 = 396,900 點，幾乎是整個月預算的兩倍。

Coding agent 的部分，Anthropic 公布的 Claude Code 平均成本是[每位開發者每個使用日約 13 美元](https://code.claude.com/docs/en/costs)。照這個平均，300 美元約可支撐 23 個開發者工作天，大約是一位開發者一個月的工作日。沙盒在下午撞到 402 時，先看那個 session 在做什麼，再決定要不要補點。agent 做一項任務為什麼比單次呼叫貴，請見 [Agent tax 是什麼](https://atptoken.ai/zh-tw/blog/what-is-the-agent-tax)。

到了下個月 1 日，額度不會重置。如果客服機器人用掉 120,000 點，就還剩 20,000 點；再撥 120,000 點，就回到 140,000 點。

## 把這 200,000 點分進 ATP Token 的專案

1. 建立團隊組織，再到「資源」頁建立工作區（Production、Pre-production、Engineering）（[設定組織](https://atptoken.ai/zh-tw/docs/console-setup)）。
2. 建立每個專案並選擇允許的模型，每個專案至少一個（[工作區與專案](https://atptoken.ai/zh-tw/docs/resources)）。
3. 依組織、工作區、專案的順序往下撥點數（[建立團隊並設定預算上限](https://atptoken.ai/zh-tw/docs/cb-budget-caps)）。備用額度留在組織層，不要分出去。
4. 每個專案發一把金鑰，金鑰繼承該專案的模型與餘額（[管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys)）。
5. 在用戶端把 402 視為「預算用盡」，並通知專案負責人（[錯誤碼](https://atptoken.ai/zh-tw/docs/errors)）。

## 延伸閱讀

- [LLM 上線後帳單為什麼暴增](https://atptoken.ai/zh-tw/blog/why-ai-bills-explode-after-go-live)
- [一個專案一把金鑰](https://atptoken.ai/zh-tw/blog/one-project-one-key)
- [Claude Code 團隊費用](https://atptoken.ai/zh-tw/blog/coding-agents-cost-control-checklist)

## 常見問題

### OpenAI 的用量限制有哪些？

有兩種。用量等級（usage tier）替組織設定每月上限，Free 為每月 100 美元，付費等級 Build、Launch、Grow 最高到 200,000 美元；另外你可以替組織或單一專案設定自己的花費上限。花費提醒只會通知，請求照樣處理；硬性花費上限會讓受影響的請求回傳 429。

### Claude API 可以設定花費上限嗎？

可以。在 Claude Console 可以替組織與每個工作區設定每月花費上限，但工作區上限不能高於組織上限。Default Workspace 的上限管不到部分用量，例如 Console playground 與 Managed Agents 工作階段。到達自己設定的上限時，請求會回傳 HTTP 400（invalid_request_error），直到調高上限或進入下個月。

### AI API 金鑰到達花費上限時會怎樣？

平台會開始拒絕這把金鑰的請求，狀態碼各家不同。OpenAI 硬上限回傳 429，Anthropic 自訂上限回傳 400，Vercel AI Gateway 預算與 OpenRouter 單一金鑰點數上限回傳 402，OpenRouter guardrail 預算回傳 403，ATP Token 在專案餘額用盡時回傳 402。程式收到這些狀態碼就該停下來，不要再重試。

### ATP Token 的花費上限會每月重置嗎？

不會。ATP Token 的專案用多少，就從撥給它的點數裡扣；隨用隨付點數不會過期，沒用完的會留到下個月。要做月預算，就每月重新分配一次，或開啟專案自動儲值並設定每月扣款上限。

### staging 和實驗應該跟正式環境共用 AI 預算嗎？

不應該。替 staging 和沙盒各開一個專案或工作區，給小額上限。staging 的重試迴圈會先撞到自己的上限而停下，正式環境繼續服務。

---

Tags: AI API 花費上限, OpenAI 用量限制, AI 預算, ATP
