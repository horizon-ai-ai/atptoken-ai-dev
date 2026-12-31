# OpenRouter 替代方案：團隊換掉它的理由和三個選項

> 來源: https://atptoken.ai/zh-tw/blog/openrouter-vs-enterprise-governance/
> 發表於: 2026-08-26 · 作者: Hung Chien (技術商務經理)

OpenRouter 已有工作區預算和模型允許清單，團隊換掉它是因為別的需求：要自架，選 LiteLLM；部署在 Vercel，選 Vercel AI Gateway；要每個專案各自預付預算，選 ATP Token。

## 重點摘要

- 截至 2026 年 10 月，OpenRouter 在按量付費方案購買點數時，刷卡收 5.5% 平台費（最低 0.80 美元），Business 方案收 8%，模型 token 價格則照供應商原價計算。
- OpenRouter 已經有組織、各方案都能用的工作區預算，也能用 guardrails 對成員或金鑰設預算與模型允許清單。團隊換掉它，通常是因為必須自架、計費方式不合、想以專案為單位預付預算，或需要別的 SDK 格式與模型。
- 必須自架，選 LiteLLM；已經部署在 Vercel，選 Vercel AI Gateway；希望每個專案有自己的預付點數和模型允許清單，而且文字、圖像、影片模型都能用，選 ATP Token。

OpenRouter 用一個 API 就能呼叫多家模型，也有組織、工作區預算和模型允許清單。團隊會找替代方案，通常是因為必須自架、計費方式不合採購流程，或需要以專案為單位的預付預算。下面的收費和功能除非另外註明，都是 2026 年 10 月的資料。

## 快速比較

| | OpenRouter | LiteLLM | Vercel AI Gateway | ATP Token |
|---|---|---|---|---|
| 部署方式 | 代管 | 自架、開源 | 代管 | 代管 |
| 要付哪些錢 | 供應商價格＋購買點數的手續費 | 自家供應商帳單＋主機成本 | 供應商定價，可能另有金流手續費 | 預付點數；公開價格表，不收平台費 |
| 預算設在哪一層 | API 金鑰、成員、工作區 | 金鑰、使用者、團隊、客戶 | 團隊、專案、金鑰、成員 | 組織 → 工作區之下的專案額度 |
| 到達上限時 | 拒絕請求 | 拒絕請求 | HTTP 402（軟上限） | 專案餘額用完回傳 HTTP 402 |
| 模型允許清單 | 對成員或金鑰設 guardrails | 依金鑰或團隊設 access group | 全團隊的模型或供應商限制（付費加購） | 每個專案一份，在送到供應商前檢查（403） |
| API 格式 | OpenAI 相容、Anthropic Messages | OpenAI Chat 與 Responses、Anthropic Messages、Google generateContent | AI SDK、OpenAI Chat 與 Responses、Anthropic | OpenAI、Anthropic、Gemini |
| 模型目錄 | 700+ 模型、100+ 供應商 | 你設定的任何供應商 | 文字、圖像、影片、語音、嵌入 | [目錄頁](https://atptoken.ai/zh-tw/models/)上的 138 個模型，文字、圖像、影片、語音與嵌入都有 |

資料來源：[OpenRouter 定價](https://openrouter.ai/pricing)、[OpenRouter guardrails](https://openrouter.ai/docs/guides/features/guardrails)、[LiteLLM 預算](https://docs.litellm.ai/docs/proxy/budgets)、[Vercel AI Gateway 預算](https://vercel.com/docs/ai-gateway/observability-and-spend/budgets)、[ATP 運作方式](https://atptoken.ai/zh-tw/docs/how-it-works)。

逐項比較與出處：[ATP Token vs OpenRouter](https://atptoken.ai/zh-tw/compare/atp-token-vs-openrouter/)、[ATP Token vs LiteLLM](https://atptoken.ai/zh-tw/compare/atp-token-vs-litellm/)、[ATP Token vs Vercel AI Gateway](https://atptoken.ai/zh-tw/compare/atp-token-vs-vercel-ai-gateway/)。

## OpenRouter 怎麼收費（截至 2026 年 10 月）

OpenRouter 不在 token 價格上加價，官方說法是照供應商的價格計費，另外在購買點數時收取費用（[FAQ](https://openrouter.ai/docs/faq)）：

- Standard（按量付費）：刷卡 5.5%，最低 0.80 美元；加密貨幣 5%。
- Business：8%。Enterprise：另議。
- 自帶供應商金鑰（BYOK）：Standard 與 Business 按定價計算的用量，每月前 25,000 美元免費，超過的部分收 5%。

舉兩個例子。在 Standard 刷卡買 1,000 美元點數，實付 1,055 美元。買 10 美元則實付 10.80 美元，因為最低 0.80 美元高於 5.5%。

財務要注意兩條條款：OpenRouter 保留權利，可以在購買一年後讓未使用的點數失效；未使用的點數要退款，必須在 24 小時內申請。購買後可以取得 invoice，也能加上[稅號](https://openrouter.ai/docs/cookbook/administration/tax-id)；用 invoice 或採購單付款則只列在 Enterprise 方案（2026 年 12 月 22 日查證）。

## OpenRouter 現在有哪些團隊功能

有些比較文章（包括本文的舊版）說 OpenRouter 只是開發者儲值用的錢包、沒有團隊控管，這個說法已經過時。

- 組織共用一個點數池，只有管理員能購買點數、調整帳務、供應商與隱私設定。
- [工作區](https://openrouter.ai/docs/guides/features/workspaces)可以把 API 金鑰、路由預設、guardrails 與觀測分開，例如分成測試與正式環境。每個工作區可以設每日、每週、每月重置的預算，也可以設不重置的預算，各方案都能用（[工作區預算](https://openrouter.ai/docs/guides/features/workspaces/workspace-budgets)，2026 年 12 月 22 日查證）。
- [Guardrails](https://openrouter.ai/docs/guides/features/guardrails) 可套在成員或金鑰上，同時設定按日、週、月重置的美元預算、模型與供應商的允許清單、零資料保留規則，以及提示注入或個資過濾。多條同時適用時，以最嚴格的為準。
- 每把 API 金鑰都能設自己的點數上限，任何方案都可以。
- 所有方案都有活動紀錄與匯出，可依模型、金鑰或成員分組。
- Claude Code 可以接 OpenRouter 的 Anthropic 相容端點（[設定說明](https://openrouter.ai/docs/cookbook/coding-agents/claude-code-integration)）。

如果這些控管已經夠用，手續費也能接受，可以繼續用 OpenRouter，不一定要換。

## 團隊為什麼找替代方案

常見的原因有這些，對應的差異官方文件都有寫：

1. 閘道必須跑在公司網路內，或流量只能送到公司自己持有的供應商帳號。
2. 財務希望事先把錢撥給各產品線或成本中心。OpenRouter 的工作區在各方案都能設預算，但它限制的是從組織共用點數花掉多少，不會先把點數撥出來。
3. 財務希望預付點數不會過期。OpenRouter 則保留權利，可以在購買一年後讓未用點數失效。
4. 部分應用程式用的是 Google GenAI SDK，團隊希望閘道直接接受這個格式，不必改寫。

## 三個替代方案各適合誰

### LiteLLM：自架 proxy

- 適合：閘道必須放在自家雲端或 VPC，而且已經有供應商帳號的團隊。
- 費用：開源 proxy 免費；你直接付供應商帳單，加上維運成本。部分功能需要 Enterprise 授權，例如替個別使用者或金鑰按模型設預算。
- 控管：可依金鑰、使用者、團隊與客戶設預算，重置週期如 `30d`；模型權限用 access group 管理。
- 要注意：可用性、資料庫、升級與資安審查都要自己負責。Anthropic 的 Claude Code 文件提到有企業用 LiteLLM 依金鑰追蹤花費，也註明它和 Anthropic 沒有關係，Anthropic 也沒有審查過（[來源](https://code.claude.com/docs/en/costs)）。

### Vercel AI Gateway：代管，照供應商定價

- 適合：已經部署在 Vercel 的團隊，或想要代管閘道、又不想在 token 上付平台費的人。
- 費用：token 不加價、不收平台費；可能有金流手續費；Enterprise 可用 invoice 付款（[定價](https://vercel.com/docs/ai-gateway/pricing)）。
- 控管：可對團隊、專案、API 金鑰或成員設預算，按日、週、月或不重置；超過回傳 HTTP 402；在 50%、75%、100% 寄信通知。
- 要注意：Vercel 自己說預算是軟上限，超過上限的那一筆請求仍會跑完。用自帶供應商金鑰的花費不計入預算。整個團隊層級的模型或供應商限制，每 1,000 筆計費請求收 0.10 美元；單次請求的供應商篩選免費。

### ATP Token：每個專案有預付額度和自己的模型允許清單

- 適合：好幾個團隊共用一筆 AI 預算，財務要先撥款給每個專案，而且只准用審核過的模型。
- 費用：依輸入與輸出 token 計費，各模型價格列在公開價格表，從點數扣抵，不收平台費。1 點 = 0.01 美元，儲值 5 美元起，隨用隨付的點數不會過期（[點數如何運作](https://atptoken.ai/zh-tw/docs/credits)、[儲值與錢包](https://atptoken.ai/zh-tw/docs/topup)、[價格頁](https://atptoken.ai/zh-tw/pricing)）。
- 控管：點數由組織往下撥到工作區、再到專案，專案從撥到的額度扣點，用完回傳 402。每個專案有自己的模型允許清單，呼叫清單外的模型會在送到供應商之前回傳 403（[運作方式](https://atptoken.ai/zh-tw/docs/how-it-works)）。
- 格式：OpenAI、Anthropic、Google GenAI 官方 SDK 都能原樣使用，只要換 base URL、金鑰與模型 id。Claude 用 Anthropic SDK 呼叫，Gemini 文字模型用 Google GenAI SDK 呼叫（[OpenAI SDK](https://atptoken.ai/zh-tw/docs/sdk-openai)、[Anthropic SDK](https://atptoken.ai/zh-tw/docs/sdk-anthropic)、[Google GenAI SDK](https://atptoken.ai/zh-tw/docs/sdk-google)）。
- 要注意：模型目錄比 OpenRouter 小（ATP [目錄頁](https://atptoken.ai/zh-tw/models/)上的 138 個模型，OpenRouter 700+）。點數不可退款。請求紀錄保留 7 天，月度檢討需要的資料請先匯出。

Portkey 與 Helicone 也常出現在「OpenRouter 替代方案」清單裡，放在 [LLM 閘道比較 2026](https://atptoken.ai/zh-tw/blog/ai-gateway-comparison-2026) 一起談。

## OpenRouter 與 LiteLLM 比較

差別在閘道由誰維運。

| | OpenRouter | LiteLLM |
|---|---|---|
| 誰維運 | OpenRouter | 你自己 |
| 供應商帳號 | OpenRouter 的，或透過 BYOK 用你的 | 你的 |
| token 之外的成本 | 購買點數的手續費；BYOK 每月超過 2.5 萬美元的部分收 5% | 主機與維護人力 |
| 送出第一筆請求要多久 | 幾分鐘 | 幾小時到幾天，取決於內部基礎設施審查 |

五個人的團隊在試模型，通常從 OpenRouter 開始。流量不能經過第三方閘道的銀行，通常最後會用 LiteLLM。

## 怎麼選

| 情境 | 建議 |
|---|---|
| 一位工程師這週要比較 30 個模型 | OpenRouter |
| 閘道必須跑在自家 VPC | LiteLLM |
| 應用部署在 Vercel，想依 Vercel 專案設預算 | Vercel AI Gateway |
| 四個產品團隊共用一筆預算，財務要先替每個團隊撥好預算，餘額用完就停 | ATP Token |
| 應用分散在 OpenAI、Anthropic、Google GenAI 三種 SDK，希望各自不改 | ATP Token |
| 做研究要用冷門模型，正式環境只准用固定清單上的模型 | 研究用 OpenRouter，正式環境用能鎖定模型清單的閘道 |

## 從 OpenRouter 搬到 ATP Token

如果你的程式用 OpenAI SDK 呼叫 OpenRouter，搬家只要換 base URL、金鑰與模型 id。原本用它呼叫 Claude 或 Gemini 的部分還要換 SDK：在 ATP Token 上，Claude 用 [Anthropic SDK](https://atptoken.ai/zh-tw/docs/sdk-anthropic) 呼叫，Gemini 文字模型用 [Google GenAI SDK](https://atptoken.ai/zh-tw/docs/sdk-google) 呼叫，專案金鑰同一把。

1. 在主控台建立專案，勾選允許的模型，例如 [gpt-5.4](https://atptoken.ai/zh-tw/models/gpt-5.4/) 與 [deepseek-v4-flash](https://atptoken.ai/zh-tw/models/deepseek-v4-flash/)（[工作區與專案](https://atptoken.ai/zh-tw/docs/resources)）。
2. 撥點數給專案。專案從這筆額度扣點，用完後請求會被拒絕（[建立團隊並設定預算上限](https://atptoken.ai/zh-tw/docs/cb-budget-caps)）。
3. 為專案建立金鑰，開頭是 `atp-`，只顯示一次（[管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys)）。
4. 改 client 與模型 id。OpenRouter 的 id 帶供應商前綴（`vendor/model`）；用 OpenAI SDK 時，ATP 的 id 從 `GET /v1/models` 找。`stream` 要明確寫 `true` 或 `false`。

```
import os

from openai import OpenAI

# 原本：OpenAI(base_url="https://openrouter.ai/api/v1", api_key="sk-or-...")
client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])

r = client.chat.completions.create(
    model="gpt-5.4",
    stream=False,
    messages=[{"role": "user", "content": "用兩行摘要這張工單。"}],
)
print(r.choices[0].message.content)
```

5. 送一筆測試請求，確認它出現在請求紀錄裡，並有輸入與輸出 token（[用量與紀錄](https://atptoken.ai/zh-tw/docs/monitoring)）。

Claude Code 的做法一樣，設定四個環境變數就好（[在 ATP 上跑 Claude Code](https://atptoken.ai/zh-tw/docs/cb-claude-code)）。

## 延伸閱讀

- [LLM 閘道比較 2026](https://atptoken.ai/zh-tw/blog/ai-gateway-comparison-2026)
- [AI API 花費上限比較](https://atptoken.ai/zh-tw/blog/ai-spending-caps-that-work)
- [直接用 OpenAI API，還是接 OpenAI 相容閘道](https://atptoken.ai/zh-tw/blog/openai-api-vs-enterprise-ai-gateway)

## 常見問題

### 最好的 OpenRouter 替代方案是哪一個？

看你為什麼要換。閘道必須跑在自家基礎設施時，常見選擇是 LiteLLM；應用程式已經部署在 Vercel，選 Vercel AI Gateway；財務希望先撥預付點數給每個專案，還要各自限定模型，選 ATP Token。

### OpenRouter 怎麼收費？

截至 2026 年 10 月，OpenRouter 的 token 價格照供應商原價，另在購買點數時收平台費：按量付費的 Standard 方案刷卡 5.5%、最低 0.80 美元，Business 方案 8%，加密貨幣 5%。自帶供應商金鑰（BYOK）時，按定價計算的用量每月前 25,000 美元免費，超過的部分收 5%。

### OpenRouter 可以設花費上限嗎？

可以。每把 API 金鑰都能設點數上限，按日、週或月重置；組織管理員也能用 guardrails 對成員或金鑰設預算，以及模型與供應商的允許清單。工作區預算各方案都能用（2026 年 12 月 22 日查證）。

### OpenRouter 和 LiteLLM 差在哪？

OpenRouter 是代管服務，你向它購買點數；LiteLLM 是開源 proxy，要自己部署並接上自家的供應商帳號。用 LiteLLM 沒有平台費，但主機、升級與資安審查都要自己負責。

### OpenRouter 和 ATP Token 可以一起用嗎？

可以。常見分工是用 OpenRouter 的大型模型目錄做評估，正式流量放在 ATP Token 的專案上，每個服務各有自己的金鑰、模型允許清單與點數額度。

---

Tags: OpenRouter 替代方案, LLM 閘道, ATP
