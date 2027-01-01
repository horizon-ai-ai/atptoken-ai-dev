# LLM 閘道比較 2026：OpenRouter、Vercel AI Gateway、LiteLLM、Portkey、Helicone 與 ATP Token

> 來源: https://atptoken.ai/zh-tw/blog/ai-gateway-comparison-2026/
> 發表於: 2026-08-21 · 作者: Hung Chien (技術商務經理)

多數 LLM 閘道都有預算和紀錄，差別在能不能自架、怎麼收費、上限綁在哪一層。OpenRouter、LiteLLM 等六個閘道，依各家 2026 年 10 月到 12 月的官方文件對照。

## 重點摘要

- 應用程式接上 LLM 閘道後，用一個 API 就能呼叫多家模型；金鑰、供應商路由與備援、請求紀錄與花費上限也由閘道處理。
- 到了 2026 年，多數閘道都有預算與紀錄，差別在於架在哪裡、怎麼付錢、預算設在哪一層，以及是硬上限還是軟上限。
- 看你的需求選：必須自架，選 LiteLLM，或 Portkey、Helicone 的開源版；要最大的模型目錄，選 OpenRouter；部署在 Vercel，選 Vercel AI Gateway；每個專案要有自己的預付預算和模型允許清單，選 ATP Token。

LLM 閘道架在應用程式和模型供應商之間：程式只接一個 API 就能呼叫多家模型，金鑰、路由與備援、請求紀錄和花費上限都由閘道處理。下面六個是 2026 年團隊選型時常列入考慮的閘道，價格和功能以各家官方文件為準，除非另外註明，都是 2026 年 10 月的資料。

## LLM 閘道做哪些事

依請求經過的順序：

1. 一個 API 呼叫多家模型。程式用熟悉的格式（通常是 OpenAI 格式）把請求送到同一個 base URL。模型只要走同一種格式，切換時改 `model` 欄位就好。
2. 驗證與金鑰。閘道發自己的金鑰，供應商的憑證不必放進應用程式。
3. 存取規則。決定這把金鑰能不能呼叫這個模型。
4. 路由與備援。為模型挑一個供應商，失敗時改送別家。
5. 計費、紀錄與上限。逐筆記錄 token 與費用，預算用完就擋下請求。

在 ATP Token 上，請求卡在哪個階段，看狀態碼就知道：金鑰錯誤 401、模型不在專案允許清單 403、專案點數用完 402、供應商失敗 502 或 503（[運作方式](https://atptoken.ai/zh-tw/docs/how-it-works)、[錯誤碼](https://atptoken.ai/zh-tw/docs/errors)）。

## 六個閘道一覽

| | 跑在哪裡 | 你付的錢 | 預算綁在 | 到上限時 | 模型允許清單 | API 格式 |
|---|---|---|---|---|---|---|
| [OpenRouter](https://openrouter.ai/pricing) | 代管 | 供應商價格＋購買點數刷卡 5.5%（Standard） | API 金鑰、成員、工作區 | 拒絕 | 對成員或金鑰設 guardrails | OpenAI 相容、Anthropic Messages |
| [Vercel AI Gateway](https://vercel.com/docs/ai-gateway/pricing) | 代管 | 供應商定價，token 不加價；可能有金流手續費 | 團隊、專案、金鑰、成員 | 402，軟上限 | 全團隊的模型或供應商限制（付費加購）；單次請求的供應商篩選免費 | AI SDK、OpenAI Chat 與 Responses、Anthropic Messages |
| [LiteLLM](https://docs.litellm.ai/docs/proxy/budgets) | 自架（開源） | 自家供應商帳單＋主機；可選 Enterprise 授權 | 金鑰、使用者、團隊、客戶 | 拒絕 | 依金鑰或團隊設 access group | OpenAI Chat 與 Responses、Anthropic Messages、Google generateContent |
| [Portkey](https://portkey.ai/docs/introduction/what-is-portkey) | 代管；另有開源與 VPC 選項 | 方案依每月請求數計，從免費的 Dev 到客製的 Enterprise；另付自家供應商帳單 | API 金鑰、工作區（Enterprise 與部分 Pro） | 金鑰到上限即失效 | 依工作區開關模型 | OpenAI Chat 與 Responses、Anthropic Messages |
| [Helicone](https://docs.helicone.ai/gateway/overview) | 開源或代管 | 見廠商說明 | 文件未寫明 | 文件未寫明 | 文件未寫明 | OpenAI 相容 |
| [ATP Token](https://atptoken.ai/zh-tw/docs/how-it-works) | 代管 | 預付點數，公開價格表，不收平台費；5 美元起 | 專案，額度由工作區與組織往下撥 | 餘額用完回傳 402 | 每個專案一份，送到供應商前檢查（403） | OpenAI、Anthropic、Gemini |

「文件未寫明」代表我們在廠商的公開文件裡沒有找到這一項，採用前請向廠商確認。

逐項比較與出處：[ATP Token vs OpenRouter](https://atptoken.ai/zh-tw/compare/atp-token-vs-openrouter/)、[ATP Token vs LiteLLM](https://atptoken.ai/zh-tw/compare/atp-token-vs-litellm/)、[ATP Token vs Vercel AI Gateway](https://atptoken.ai/zh-tw/compare/atp-token-vs-vercel-ai-gateway/)、[ATP Token vs Portkey](https://atptoken.ai/zh-tw/compare/atp-token-vs-portkey/)。

## 怎麼選：六個問題

### 1. 閘道要架在哪裡？

如果流量不能經過第三方，就只剩可以自架的選項：LiteLLM proxy、Helicone 開源閘道，或 Portkey 的開源與 VPC 選項。其他都是代管。

### 2. 想怎麼付錢？

代管閘道有三種收費方式：

- 供應商價格加上儲值手續費。OpenRouter：Standard 刷卡 5.5%（最低 0.80 美元）、Business 8%（[FAQ](https://openrouter.ai/docs/faq)）。
- 照供應商定價、token 不加價。Vercel AI Gateway，可能有金流手續費（[定價](https://vercel.com/docs/ai-gateway/pricing)）。
- 預付點數，公開價格表，不收平台費。ATP Token：1 點 = 0.01 美元，隨用隨付點數不會過期，儲值 5 美元起（[點數](https://atptoken.ai/zh-tw/docs/credits)）。各模型費率見[模型價格表](https://atptoken.ai/zh-tw/models/?view=table)。

自架閘道沒有平台費，成本在供應商帳單與工程時間。

### 3. 預算設在哪一層？是硬上限嗎？

這是各閘道差最多的地方。

- OpenRouter：guardrails 裡的預算掛在成員或金鑰上，按日、週、月重置（[guardrails](https://openrouter.ai/docs/guides/features/guardrails)）；工作區預算從每日重置到不重置都能設，各方案都能用（[工作區預算](https://openrouter.ai/docs/guides/features/workspaces/workspace-budgets)，2026 年 12 月 22 日查證）。
- Vercel：團隊、專案、金鑰、成員四種預算。Vercel 稱之為軟上限：超過上限的那一筆仍會跑完，之後的請求回傳 402（[預算](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets)）。
- LiteLLM：依金鑰、使用者、團隊或客戶設預算，重置週期如 `30d`。
- ATP Token：點數沿組織 → 工作區 → 專案往下撥，專案從自己的額度扣點。沒有重置週期，專案用到餘額為零就回傳 402，直到有人再撥點數（[建立團隊並設定預算上限](https://atptoken.ai/zh-tw/docs/cb-budget-caps)）。

週期重置的預算適合「這把金鑰每月不超過 500 美元」；預付額度適合「這條產品線這一季有 5,000 美元」。

### 4. 應用程式現在用哪些 SDK 格式？

多數閘道支援 OpenAI 格式。如果有服務用 Anthropic SDK（Claude Code 就是）或 Google GenAI SDK，要確認是否原生支援：OpenRouter、Vercel、LiteLLM 與 Portkey 的文件都寫明支援 Anthropic Messages，LiteLLM 另外支援 Google 的 generateContent。ATP Token 可直接使用 OpenAI、Anthropic、Google GenAI 三種官方 SDK，其中 Claude 用 Anthropic SDK 呼叫，Gemini 文字模型用 Google GenAI SDK 呼叫（[OpenAI SDK](https://atptoken.ai/zh-tw/docs/sdk-openai)、[Anthropic SDK](https://atptoken.ai/zh-tw/docs/sdk-anthropic)、[Google GenAI SDK](https://atptoken.ai/zh-tw/docs/sdk-google)）。

### 5. 需要哪些模型？會用到影片或圖像嗎？

截至 2026 年 12 月，OpenRouter 定價頁列出 100+ 家供應商、700+ 個模型。ATP Token 的[目錄頁](https://atptoken.ai/zh-tw/models/)上有 145 個模型。影片有 [Seedance 2.0](https://atptoken.ai/zh-tw/models/seedance-2-0/)、[Kling V3 Pro](https://atptoken.ai/zh-tw/models/kling-v3-pro/) 等，圖像有 [Nano Banana Pro](https://atptoken.ai/zh-tw/models/nano-banana-pro/) 等（[媒體模型](https://atptoken.ai/zh-tw/docs/media)）。如果只需要幾個前沿 LLM，目錄大小就不如其他幾題重要。

### 6. 紀錄保留什麼、保留多久？

ATP Token 的請求紀錄保留 7 天，供除錯用；計費以帳務事件為準（[請求紀錄 API](https://atptoken.ai/zh-tw/docs/console-api-logs)）。如果一個月才檢討一次花費，請每週先匯出或彙整。

## 各閘道細看

### OpenRouter

- 適合：需要最大的代管模型目錄、想快速評估模型的團隊。
- 控管：組織、工作區、guardrails（可設預算，以及模型與供應商的允許清單）、零資料保留（ZDR）規則；所有方案都能對單把金鑰設點數上限。
- 要注意：購買點數要付手續費，點數可能在一年後失效，用 invoice 或採購單付款只列在 Enterprise 方案。完整說明見 [OpenRouter 替代方案](https://atptoken.ai/zh-tw/blog/openrouter-vs-enterprise-governance)。

### Vercel AI Gateway

- 適合：部署在 Vercel 的團隊，或想用代管閘道、又希望照供應商定價計費的團隊。
- 控管：四種預算範圍、50/75/100% 花費通知、請求紀錄、供應商與模型備援。
- 要注意：預算是軟上限；用自帶供應商金鑰的花費不計入預算；部分控管是付費加購。

### LiteLLM

- 適合：想完全掌控、本來就在維運基礎設施的平台團隊。
- 控管：虛擬金鑰、多層預算、用 access group 管模型。
- 要注意：要自己維運。替個別使用者或金鑰按模型設預算，需要 Enterprise 授權。

### Portkey

- 適合：希望閘道、觀測與 guardrails 在同一個產品裡的團隊。
- 控管：預算可設在 API 金鑰與工作區，以金額或 token 計，可定期重置，適用 Enterprise 與部分 Pro 方案（[預算上限](https://portkey.ai/docs/product/ai-gateway/virtual-keys/budget-limits)）。
- 要注意：Portkey 現在改用 Prisma AIRS AI Gateway 這個名稱（[Portkey 文件](https://portkey.ai/docs/introduction/what-is-portkey)），定價頁轉到 Palo Alto Networks 業務。紀錄在 Dev 方案保留 3 天、Pro 30 天，Enterprise 可自訂（2026 年 12 月 22 日查證）。

### Helicone

- 適合：以觀測為主的團隊；閘道開源。
- 控管：記錄每筆請求的 token 與費用，支援 100+ 個模型的路由、備援與快取。
- 要注意：Mintlify 在 2026 年 3 月宣布收購 Helicone，Helicone 之後會進入維護模式，仍會提供安全更新、錯誤修正與新模型（[Mintlify](https://www.mintlify.com/blog/mintlify-acquires-helicone)）。閘道總覽文件沒有寫到預算與存取控管，需要這些功能請先向廠商確認。

### ATP Token

- 適合：多個團隊共用一筆 AI 預算，每個專案要有撥好的額度與審核過的模型清單。
- 控管：組織 → 工作區 → 專案的階層、綁專案的金鑰、每個專案的允許模型、以點數額度作為上限、逐筆請求紀錄、擁有者／管理員／成員三種角色（[團隊與角色](https://atptoken.ai/zh-tw/docs/team)）。
- 要注意：模型目錄比 OpenRouter 小；點數不可退款；請求紀錄保留 7 天。

## 同時用兩個閘道

有些團隊會用兩個閘道：模型目錄大的拿來做研究與評估，另一個設好控管，跑正式環境。這樣做的話，正式環境的金鑰不要放在研究帳號裡，每個正式服務也要有自己的金鑰與預算。參考[一個專案一把金鑰](https://atptoken.ai/zh-tw/blog/one-project-one-key)。

## 用同一組提示詞，比兩三個模型

1. 在 ATP Token 建立一個專案，啟用兩三個想比較的模型，例如 [claude-sonnet-4-6](https://atptoken.ai/zh-tw/models/claude-sonnet-4-6/)、[gemini-3-5-flash](https://atptoken.ai/zh-tw/models/gemini-3-5-flash/) 與 [deepseek-v4-flash](https://atptoken.ai/zh-tw/models/deepseek-v4-flash/)。
2. 撥少量點數當作這次測試的上限，例如 500 點（5 美元）。
3. 用同一組提示詞跑每個模型，各用對應的 SDK：Claude 用 Anthropic SDK、Gemini 用 Google GenAI SDK、DeepSeek 用 OpenAI SDK，三套都用同一把專案金鑰。
4. 在請求紀錄裡比較每筆請求的 token 與點數（[用量與紀錄](https://atptoken.ai/zh-tw/docs/monitoring)）。想看模型並排比較，請看 [Gemini vs GPT](https://atptoken.ai/zh-tw/compare/gemini-vs-gpt/)。

還沒有帳號的話，先照[快速開始](https://atptoken.ai/zh-tw/docs/quickstart)註冊、儲值並送出第一個請求，再回來比。

## 延伸閱讀

- [ATP Token vs Cloudflare AI Gateway](https://atptoken.ai/zh-tw/compare/atp-token-vs-cloudflare-ai-gateway/)
- [ATP Token vs Kong AI Gateway](https://atptoken.ai/zh-tw/compare/atp-token-vs-kong-ai-gateway/)
- [OpenRouter 替代方案](https://atptoken.ai/zh-tw/blog/openrouter-vs-enterprise-governance)
- [直接用 OpenAI API，還是接 OpenAI 相容閘道](https://atptoken.ai/zh-tw/blog/openai-api-vs-enterprise-ai-gateway)
- [AI API 花費上限比較](https://atptoken.ai/zh-tw/blog/ai-spending-caps-that-work)

## 常見問題

### 什麼是 LLM 閘道？

LLM 閘道是位於應用程式與模型供應商之間的服務，對外提供一個能呼叫多家模型的 API。依產品不同，它也負責驗證、供應商路由與備援、請求紀錄、花費上限與模型權限。

### 最好的 LLM 閘道是哪一個？

要看你最在意什麼，沒有哪一個適合所有團隊。必須自架，選 LiteLLM，或 Portkey、Helicone 的開源版；要最大的代管模型目錄，選 OpenRouter；應用程式部署在 Vercel，選 Vercel AI Gateway；想讓每個專案有自己的預付預算和模型允許清單，選 ATP Token。

### LLM 閘道和 LLM proxy 一樣嗎？

大致一樣。proxy 負責把請求轉給供應商，你的程式一直接同一個 API 就好；閘道管的事更多，連金鑰、預算、模型權限與紀錄也一起管。

### LiteLLM 免費嗎？

LiteLLM proxy 開源、自架免費；你付的是供應商費用與主機成本。部分功能需要 Enterprise 授權，例如替個別使用者或金鑰按模型設預算。

### 用了閘道還需要供應商帳號嗎？

自架閘道需要，因為它用你的金鑰呼叫供應商。OpenRouter、Vercel AI Gateway、ATP Token 這類代管閘道可以直接向你收取模型用量的費用，部分也接受你自帶供應商金鑰。

---

Tags: LLM 閘道, AI 閘道, ATP
