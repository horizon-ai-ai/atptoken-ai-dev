# 列出這把金鑰能用的模型

> Source: https://atptoken.ai/zh-tw/docs/models/

`GET /v1/project/models`

`GET /v1/project/models` 列出這把金鑰所屬專案能放進 `body.model` 的每一個模型 ID。文字、圖像、影片、語音、嵌入、決策、提示詞模型都在同一份清單。本頁其他清單各自只列一種格式的模型。模型 ID 直接從這裡複製，不必去產品頁或供應商後台找。

> **能用哪些模型，看專案**
>
> 一把金鑰屬於一個專案，能用哪些模型由那個專案決定。同一個組織裡的另一個專案，開放的模型可能不同。專案沒開放的模型，在建立請求時就回 `403`，不收費。

## 完整清單：GET /v1/project/models

```curl
curl https://api.atptoken.ai/v1/project/models \
  -H "Authorization: Bearer $ATP_API_KEY"
```

#### 回應

```json
{
  "data": [
    { "id": "gpt-5.5" },
    { "id": "claude-opus-4-8" },
    { "id": "seedance-2-0" },
    { "id": "text-embedding-3-small" }
  ]
}
```

- 每一筆只有 `id`。這份清單只告訴你**能呼叫什麼**，不告訴你**在哪裡呼叫**：對話模型和非同步的影片模型排在一起，沒有標記區分。
- 查的是這把金鑰自己的專案。沒有路徑參數，所以一把金鑰查不到別的專案。
- 專案沒有任何模型時，回 `200` 和 `{"data": []}`。
- 列在清單上，代表專案有權限呼叫這個模型，不保證當下有供應商可用。沒有供應商能處理時，請求會回路由錯誤。

## 每個模型該用哪個端點

清單不會寫端點，請查這張表。

| 模型 | 呼叫的端點 |
|---|---|
| `claude-*` | [/v1/messages](https://atptoken.ai/zh-tw/docs/messages.md) |
| Gemini 文字模型 | [:generateContent 與 :streamGenerateContent](https://atptoken.ai/zh-tw/docs/gemini.md) |
| 其他文字模型（GPT、DeepSeek、Kimi、GLM、Qwen） | [/v1/chat/completions](https://atptoken.ai/zh-tw/docs/chat.md) 或 `/v1/responses` |
| 影片、圖像、語音模型 | `/omni/media/v1/` 底下的[任務端點](https://atptoken.ai/zh-tw/docs/media.md) |
| 嵌入模型 | [/v1/embeddings](https://atptoken.ai/zh-tw/docs/embeddings.md) |
| 決策模型 | [/typesafe/v1/systemone](https://atptoken.ai/zh-tw/docs/decision.md) |
| 提示詞模型，例如 `zimage-1.0-pro-prompt` | [提示詞端點](https://atptoken.ai/zh-tw/docs/prompt.md) `/omni/media/v1/prompts/generations/tasks` |

## 各格式自己的清單

OpenAI 與 Gemini 兩種格式各有一個清單端點。會自動讀取模型清單的 SDK 和工具，讀的就是這兩個。

| 清單 | 列出什麼 | 格式 |
|---|---|---|
| `GET /v1/models` | `/v1/chat/completions` 與 `/v1/responses` 的文字模型（OpenAI 的清單端點） | `{"object":"list","data":[{"id":…}]}` |
| `GET /v1beta/models` | `:generateContent` 與 `:streamGenerateContent` 的文字模型（Gemini） | `{"models":[{"name":"models/<id>",…}]}` |

兩份清單都不含 `claude-*`、媒體、嵌入、決策與提示詞模型。

Gateway 沒有另外提供 Anthropic 格式的清單端點。Anthropic SDK 的 `models.list()` 呼叫的是 `/v1/models`，格式相容，所以不會報錯，只是清單上看不到 Claude 模型。

Gemini 客戶端如果把版本固定在 `apiVersion: "v1"`，會去 `/v1/models` 拿清單；那份回應裡也有 Gemini 的 `models` 清單，詳見 [Gemini](https://atptoken.ai/zh-tw/docs/gemini.md)。

#### GET /v1/models 的回應

```json
{
  "object": "list",
  "data": [
    { "id": "gpt-5.5", "object": "model", "created": 1700000000, "owned_by": "llm-gateway" },
    { "id": "deepseek-v4-flash", "object": "model", "created": 1700000000, "owned_by": "llm-gateway" }
  ]
}
```

## 模型和端點不符時會收到什麼

文字模型用了別種格式的文字端點，會回 `422`，訊息會寫出正確的端點：

```text
this model is not served on this endpoint; it is available on /v1/messages
```

媒體或嵌入模型用了對話端點，會回 `503` 和 `no providers configured for this model`。重試沒有用，請從上面的表查正確的端點。

專案沒開放的模型，在建立請求時回 `403`，不收費。請以 `GET /v1/project/models` 為準，不要看各格式的清單：這份清單上也沒有的話，請專案管理員到主控台的「資源」啟用。

## 平台目錄與專案權限

平台目錄和專案的模型允許清單為什麼要分開管，請看[模型目錄裡有的模型，為什麼呼叫還是回 403](https://atptoken.ai/zh-tw/blog/model-catalog-vs-access-control/)。金鑰、預算和稽核還要檢查什麼，請看 [AI 治理清單](https://atptoken.ai/zh-tw/blog/ai-governance-checklist/)。

### 怎麼決定專案能用哪些模型

_(模型列表請見 https://atptoken.ai/zh-tw/models/)_

## 下一步

- [工作區與專案](https://atptoken.ai/zh-tw/docs/resources.md) — 在「資源」替專案啟用模型。
- [/v1/chat/completions](https://atptoken.ai/zh-tw/docs/chat.md) — 用專案開放的模型 ID 送出請求。
- [模型目錄](https://atptoken.ai/zh-tw/docs/console-api-models.md) — 用主控台 API 查整個平台的模型清單，各種模態都有。
