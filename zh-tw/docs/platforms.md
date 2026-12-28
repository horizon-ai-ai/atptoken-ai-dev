# 把 Dify 與 n8n 接上 ATP

> Source: https://atptoken.ai/zh-tw/docs/platforms/

Dify、n8n 這類工具不用寫程式，在介面上就能組出 AI 應用和自動化流程。接 Gateway 的方式跟 SDK 一樣：把工具裡的 OpenAI 相容供應商指向 Gateway。只要是專案（project）允許、用 OpenAI 格式的對話模型，都能在裡面用，共用一把金鑰、一張帳單。

> **這一頁也有純 markdown 版本**
>
> 任何文件網址加上 `.md` 就能讀到純文字版：`https://atptoken.ai/docs/platforms.md`。想把整頁餵給 AI 助理時很好用。

## 開始之前

不管用哪個工具，要填的都是這三個值：

- **Base URL**：填 `https://api.atptoken.ai/v1`。要含 `/v1`，但不要接 `/chat/completions`。
- **API 金鑰**：那把 `atp-…` 開頭的專案金鑰。
- **Model**：`GET /v1/models` 回傳的其中一個 id。

`GET /v1/models` 列的是 OpenAI 格式端點（`/v1/chat/completions` 與 `/v1/responses`）的對話模型。設定 OpenAI 相容供應商時從這裡挑。專案能用的模型可能不只這些：`claude-*`（用 `/v1/messages`）、用 Gemini 端點的模型、媒體、嵌入、決策與提示詞模型都不在上面。完整清單是 `GET /v1/project/models`。

工具之間的差別，在於它能不能自己去讀你的模型清單：

| 工具 | 設定位置 | 模型清單 |
|---|---|---|
| Dify | Settings → Model Providers | 一次加一個，手動 |
| n8n | OpenAI credential 的 Base URL 欄位 | 從 `GET /v1/models` 自動讀（只有 OpenAI 格式的對話模型） |

如果你要接的是 Claude Code、Codex、Cline 這類程式 Agent，請看[把程式 Agent 接上 ATP](https://atptoken.ai/zh-tw/docs/agents.md)。

## 接上 Dify

從 marketplace 安裝 **OpenAI-API-compatible** 這個模型供應商，然後在它的卡片上按 **Add Model**。要填的欄位：

| 欄位 | 值 |
|---|---|
| Model Name | `GET /v1/models` 回傳的模型 id |
| API Key | 你的 `atp-…` 金鑰 |
| API Base URL | `https://api.atptoken.ai/v1` |
| Model context size | 這個模型實際的上下文長度 |
| Upper bound for max tokens | 這個模型實際的輸出上限 |
| Function Call Type | 想讓 Agent 使用工具就選 `Tool Call` |
| Vision Support | 能讀圖片的模型選 `Support` |

設定完卻跟預期不一樣，多半是因為兩個預設值。**Model context size 預設只有 4096**，超過就會直接截斷，不會提示，所以每個模型都要照實填。還有 **Function Call Type 預設是 `no_call`**，代表 Dify 根本不會送出 tools 陣列。改掉它之前，用這個模型建的 Agent 不會呼叫任何工具，也不會報錯。

Dify 不會去讀 `GET /v1/models`，每個模型都要各按一次 Add Model。先呼叫那個端點，再照它回傳的清單一個個加。

Dify Cloud 與自架版的設定方式相同。

## 接上 n8n

n8n 用它內建的 **OpenAI** credential。建一組，在 **Add option** 裡把 **Base URL** 設成 `https://api.atptoken.ai/v1`，**API Key** 貼上 `atp-…` 金鑰。

之後模型下拉選單就會透過這個 base URL 去讀 `GET /v1/models`，你專案的 OpenAI 格式的對話模型會自己出現，不用手動加。用別的端點的模型不會出現在選單裡，包括 `claude-*`、用 Gemini 端點的模型，以及媒體、嵌入、決策與提示詞模型。

使用時，在 **AI Agent** 或 **Basic LLM Chain** 節點底下掛一個 **OpenAI Chat Model** 子節點，選這組 credential。

> **要用 AI Agent 節點，不要用 OpenAI 節點的 Message a model**
>
> OpenAI 節點自己的 `Message a model` 動作，配自訂 Base URL 時有一個尚未修復的問題：credential 測試會過，但實際執行回 `404`。請改用 `AI Agent` 加 `OpenAI Chat Model` 子節點。

Base URL 欄位在 credential 上，不在節點上。後來的版本把節點上的這個欄位隱藏了，很容易以為沒有這個欄位。n8n 官方文件也沒有列出這個欄位，要到 credential 介面的 **Add option** 裡才看得到。

n8n Cloud 與自架版的行為相同。

## 疑難排解

- **`401 token_revoked`**：金鑰沒填、打錯或已撤銷，先檢查金鑰欄位。
- **`403`，內容是 JSON**：金鑰所屬的專案沒有啟用這個模型。到主控台的「資源」替該專案啟用。被拒的請求不收費。
- **`403`，內容是 HTML 頁面**：base URL 少了 `/v1`。改成 `https://api.atptoken.ai/v1`。
- **`422`**：這個模型要用別的端點（例如 `/v1/messages`），OpenAI 相容供應商呼叫不到；訊息會寫出正確的端點。
- **`404`**：`/v1` 出現兩次，或工具在已經以 `/chat/completions` 結尾的網址後面又接了一次。
- **模型選單是空的**：Dify 本來就不會替你列模型，要一個個加。n8n 的下拉是由 `GET /v1/models` 填的，所以空的代表兩種可能：金鑰或 base URL 有誤，或專案沒有啟用任何 OpenAI 格式的對話模型。可以拿 `GET /v1/project/models` 對照。
- **工具都沒有被呼叫**：Dify 那邊的 `Function Call Type` 還停在 `no_call`。

## 下一步

- [把程式 Agent 接上 ATP](https://atptoken.ai/zh-tw/docs/agents.md) — Claude Code、Codex 與其他終端機 Agent
- [管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys.md) — 接進共用工具之前，先把金鑰限定在單一專案
- [點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md) — 這些工具的用量怎麼計費
