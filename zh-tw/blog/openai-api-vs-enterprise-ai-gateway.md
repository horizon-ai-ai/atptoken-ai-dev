# 直接用 OpenAI API，還是接 OpenAI 相容閘道

> 來源: https://atptoken.ai/zh-tw/blog/openai-api-vs-enterprise-ai-gateway/
> 發表於: 2026-08-19 · 作者: Hung Chien (技術商務經理)

只用 OpenAI 的模型，直接接 OpenAI API 就夠了。要加第二家供應商，或讓多家共用一筆預算，再換成閘道；用 OpenAI SDK 的程式只改 base URL、金鑰和模型 id。

## 重點摘要

- OpenAI 相容 API 接受 OpenAI 的請求與回應格式，官方 OpenAI SDK 只要換 base URL 與金鑰就能使用。
- OpenAI 平台已經能分專案，也能替每個專案設花費上限、限制模型，但只管得到 OpenAI 的模型。要用第二家供應商，或讓多家共用一筆預算時，才值得加一層閘道。
- 在 ATP Token 上，用 OpenAI SDK 的程式要改的是 base URL、金鑰（換成 atp- 開頭的專案金鑰）和模型 id（從 GET /v1/models 找）。Claude 和 Gemini 模型用各自的 SDK 呼叫，金鑰是同一把。

OpenAI 相容 API 的請求和回應格式跟 OpenAI API 一樣，官方 OpenAI SDK 換掉 base URL 和金鑰就能呼叫。該不該換過去，要看你用幾家供應商的模型，以及預算要不要放在一起管。

## 先講結論

只有一個團隊、只用 OpenAI 模型，而且 OpenAI 的專案上限已經符合你的預算規則，就直接用 OpenAI API。

出現下列任一情況，就該加一層 OpenAI 相容閘道：

- 開始用第二家供應商，例如寫程式用 Claude、大量分類用 Gemini Flash，財務又希望只有一張帳單、一套上限。
- 好幾個團隊共用一筆 AI 預算，每個團隊都需要跨供應商的上限與模型清單。
- 想用自己的提示詞比較幾家供應商的模型，又不想每家都開一個帳號。

## OpenAI 平台本身能管到哪裡

如果只用 OpenAI，以前要靠閘道才管得到的事，OpenAI 平台現在大多做得到：

- 專案可以把測試與正式環境分開，各自有金鑰、速率上限與花費上限（[正式環境最佳實務](https://developers.openai.com/api/docs/guides/production-best-practices)）。
- 兩種花費控管：花費提醒只發通知，流量照跑；硬性花費上限會讓受影響的請求回傳 429（[速率上限說明](https://developers.openai.com/api/docs/guides/rate-limits)）。
- 專案層級的「Model usage」設定，限制專案可以呼叫哪些模型（[管理專案](https://help.openai.com/en/articles/9186755-managing-projects-in-the-api-platform)）。
- 用量等級（usage tier）會在付款累積到一定金額前限制每月花費，從 Free 每月 100 美元到 Grow 每月 200,000 美元。

如果只呼叫 OpenAI 的模型，先把這些功能用好。

## 直接串接會卡在哪裡

上面這些上限只管得到 OpenAI 的模型。團隊一旦也用 Claude，就要另外管理 Anthropic 主控台，那裡有自己的工作區、花費上限與金鑰（[Anthropic 工作區](https://platform.claude.com/docs/en/manage-claude/workspaces)）。再加上 Gemini，就是第三個主控台。實際上會變成：

- 金鑰要在三個地方發放，有人離職時也要在三個地方撤銷。
- 三套預算互相看不到，「客服機器人每月在所有供應商加起來最多花 3,000 美元」這種規則沒有地方可以設。
- 月底收到三張格式不同的帳單。

接上閘道後，金鑰、上限與紀錄都只剩一套。

## 程式要改哪裡

GPT、DeepSeek、GLM 這類走 OpenAI 格式端點的模型，在 ATP Token 上照樣用 OpenAI SDK 呼叫，只改三個值（[OpenAI SDK](https://atptoken.ai/zh-tw/docs/sdk-openai)、[從 OpenAI 遷移](https://atptoken.ai/zh-tw/docs/cb-migrate-openai)）：

```
import os

from openai import OpenAI

# 原本：client = OpenAI(api_key="sk-...")
client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])

for model in ["gpt-5.4", "deepseek-v4-flash", "glm-5-2"]:
    r = client.chat.completions.create(
        model=model,
        stream=False,
        messages=[{"role": "user", "content": "請分類這張工單：「退款十天還沒收到」"}],
    )
    print(model, r.choices[0].message.content, r.usage.total_tokens)
```

不用改的有：Chat Completions 的請求內容、回應內容、`stream=True` 的串流（[OpenAI SSE](https://atptoken.ai/zh-tw/docs/sse-openai)），以及工具定義。

要留意的差別：

- 每次呼叫都明確送 `stream`，寫 `true` 或 `false`，不要依賴預設值。
- 用 OpenAI SDK 時，模型 id 從 `GET /v1/models` 找。`GET /v1/project/models` 列的是專案可以呼叫的所有模型，包括走其他格式的（[模型查詢](https://atptoken.ai/zh-tw/docs/models)）。OpenAI 模型沿用 `gpt-5.4` 這類熟悉的名稱；其他模型用 `deepseek-v4-flash` 這類 id。
- 呼叫不在專案允許清單上的模型，請求不會送到供應商，直接回傳 403。
- 專案點數用完時，請求回傳 402（[錯誤碼](https://atptoken.ai/zh-tw/docs/errors)）。
- ATP 的 OpenAI 格式端點有下面五個。程式若呼叫其他 OpenAI 端點，搬移前先查 [API 參考](https://atptoken.ai/zh-tw/docs/chat)。
  - `/v1/chat/completions`
  - `/v1/responses`
  - `/v1/embeddings`
  - `/v1/files`
  - `/v1/models`

Claude 和 Gemini 模型用各自的 SDK：Claude 用 [Anthropic SDK](https://atptoken.ai/zh-tw/docs/sdk-anthropic)（`/v1/messages`），Gemini 文字模型用 [Google GenAI SDK](https://atptoken.ai/zh-tw/docs/sdk-google)（`generateContent`）。兩套的 base URL 都填 `https://api.atptoken.ai`，金鑰用同一把專案金鑰。模型送錯端點會回 422，例如把 Claude 送到 `/v1/chat/completions`；錯誤訊息會寫出正確的端點。

## 同樣的用量，六個模型各要花多少

假設一個分類服務每月處理 100 萬筆請求，每筆輸入 1,000 個 token、輸出 300 個 token，也就是每月 10 億個輸入 token、3 億個輸出 token。依各模型頁的定價：

| 模型 | 輸入／輸出（每 100 萬 token） | 每月輸入 | 每月輸出 | 每月合計 |
|---|---|---|---|---|
| [gpt-5.5](https://atptoken.ai/zh-tw/models/gpt-5.5/) | $5 / $30 | $5,000 | $9,000 | $14,000 |
| [claude-sonnet-4-6](https://atptoken.ai/zh-tw/models/claude-sonnet-4-6/) | $3 / $15 | $3,000 | $4,500 | $7,500 |
| [gpt-5.4](https://atptoken.ai/zh-tw/models/gpt-5.4/) | $2.5 / $15 | $2,500 | $4,500 | $7,000 |
| [gemini-3-5-flash](https://atptoken.ai/zh-tw/models/gemini-3-5-flash/) | $1.5 / $9 | $1,500 | $2,700 | $4,200 |
| [claude-haiku-4-5](https://atptoken.ai/zh-tw/models/claude-haiku-4-5/) | $1 / $5 | $1,000 | $1,500 | $2,500 |
| [deepseek-v4-flash](https://atptoken.ai/zh-tw/models/deepseek-v4-flash/) | $0.2 / $0.4 | $200 | $120 | $320 |

換模型不要只看價格，先確認品質：挑兩三個單價最低的候選模型，拿幾百張真實工單跑一遍，看哪些合格。可以從 [DeepSeek vs Claude](https://atptoken.ai/zh-tw/compare/deepseek-vs-claude/)、[Gemini vs GPT](https://atptoken.ai/zh-tw/compare/gemini-vs-gpt/) 的並排比較頁開始。

## 遷移清單

1. 列出程式裡每個建立 OpenAI client 的地方，以及各自呼叫的端點。
2. 每個服務在 ATP 建一個專案，只啟用該服務需要的模型（[工作區與專案](https://atptoken.ai/zh-tw/docs/resources)）。
3. 撥點數給每個專案。專案從這筆額度扣點，用完後請求會被拒絕（[建立團隊並設定預算上限](https://atptoken.ai/zh-tw/docs/cb-budget-caps)）。
4. 每個專案發一把金鑰，存進 secret manager（[管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys)）。
5. 先在測試環境改 base URL、金鑰與模型 id，每次呼叫都送 `stream`，再比對輸出，並在請求紀錄裡核對 token 數（[用量與紀錄](https://atptoken.ai/zh-tw/docs/monitoring)）。
6. 正式環境一次搬一個服務，最後撤銷不再使用的 OpenAI 金鑰。

## 延伸閱讀

- [LLM 閘道比較 2026](https://atptoken.ai/zh-tw/blog/ai-gateway-comparison-2026)
- [LLM token 成本怎麼算](https://atptoken.ai/zh-tw/blog/how-to-read-your-ai-bill)
- [OpenRouter 替代方案](https://atptoken.ai/zh-tw/blog/openrouter-vs-enterprise-governance)

## 常見問題

### 什麼是 OpenAI 相容 API？

指請求和回應格式都跟 OpenAI 一樣的 API，通常是 Chat Completions 端點。官方 OpenAI SDK 換掉 base URL 與 API 金鑰後就能直接呼叫。

### 可以用 OpenAI SDK 呼叫 Claude 或 Gemini 嗎？

要看閘道。在 ATP Token 上，Claude 用 Anthropic SDK 呼叫，Gemini 文字模型用 Google GenAI SDK 呼叫，base URL 都是 https://api.atptoken.ai，用同一把專案金鑰。OpenAI SDK 能呼叫的是 GET /v1/models 列出的模型，送錯端點會回 422。

### OpenAI 可以替每個專案設花費上限嗎？

可以。OpenAI 專案可以設花費提醒（只通知，流量照跑）與硬性花費上限（受影響的請求回傳 429），也能限制專案可以使用哪些模型。

### OpenAI API 有哪些替代方案？

常見的選擇有 Anthropic 的 Claude、Google 的 Gemini，以及 DeepSeek、Qwen 等開放權重模型。想同時用好幾家，又只想管一套金鑰、上限與紀錄，就透過閘道呼叫。

### 改用 OpenAI 相容閘道需要重寫程式嗎？

如果用的是 Chat Completions，通常不用。改 base URL、金鑰與模型 id 即可。程式若還用到其他 OpenAI 端點，先對照閘道的 API 參考。

---

Tags: OpenAI 相容 API, OpenAI API, ATP
