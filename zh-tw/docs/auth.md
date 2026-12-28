# 驗證方式：API 金鑰放在哪裡

> Source: https://atptoken.ai/zh-tw/docs/auth/

Gateway 可從下列位置讀取專案（project）API 金鑰。`Authorization: Bearer` 和 `x-api-key` 在每個端點都有效；Google GenAI SDK 送的 `x-goog-api-key` 也讀得到。所以官方 OpenAI、Anthropic、Google GenAI SDK 只要換 base URL 和金鑰就能用。Gateway 會在轉送請求前移除這把金鑰。

## 先拿到金鑰

金鑰不是從 API 申請的。到 [atptoken.ai](https://atptoken.ai) 登入，依序選擇或建立組織、工作區和專案，再到專案裡建立金鑰。一把金鑰屬於一個專案：能用哪些模型、費用算在誰頭上，都由那個專案決定。建立步驟請參考[管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys.md)。

## 金鑰放在哪裡

| 位置 | 適用的 SDK 或工具 |
|---|---|
| `Authorization: Bearer atp-…` | OpenAI SDK、curl |
| `x-api-key: atp-…` | Anthropic SDK（`api_key=`）、curl |
| `x-goog-api-key: atp-…` | Google GenAI SDK |
| `?key=atp-…` | Gemini REST client。Log 會遮蔽這個 query 參數，但可以的話仍建議用 header。 |

## 驗證失敗時

金鑰沒帶、被停用、過期或不存在，都回 `401`，代碼是 `token_revoked`，訊息是「API key has been revoked or does not exist」。先確認 header 真的有送出去，再檢查金鑰本身。

另外兩種錯誤看起來很像，但和你的金鑰無關：

- `401` 加上 `authentication_error`：模型的服務拒絕了這次呼叫。換一個模型，並把 `x-request-id` 提供給我們。
- `403`：回 JSON，是專案沒有啟用這個模型；回 HTML 頁面，是網址錯了，通常是 base URL 少了 `/v1`。

完整清單見[錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md)。金鑰外洩時，照[管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys.md)的步驟處理。

## 登入主控台

申請金鑰、儲值、讀主控台 API，都要先有人在瀏覽器登入 [atptoken.ai](https://atptoken.ai)。主控台沒有 API 金鑰、服務帳號或機器登入。

### 用 Google 或 GitHub 登入

用 Google（含 Google Workspace 帳號）或 GitHub 登入。

不用先有帳號。如果這個 Google 或 GitHub 帳號還沒有綁定任何帳號，登入頁會請你同意服務條款與隱私權政策（有推薦碼也可以填），然後替你建立帳號並完成綁定。Google 或 GitHub 帳號的信箱要先完成驗證。

如果這個信箱已經有 ATP Token 帳號，不會建立新帳號，也不會自動合併：請用原本的方式登入，再到帳號頁連結 Google 或 GitHub。你仍然可以在[註冊頁](https://atptoken.ai/signup/)用工作信箱建立帳號。

新帳號第一次登入時，會要求先設定兩步驟驗證（驗證器 App），完成後才能使用主控台。

### 建立帳號要過人機驗證

建立帳號與第一次登入都要通過人機驗證，這一步只能在瀏覽器裡完成。沒帶驗證結果的請求回 `400`，`reason` 是 `captcha_required`；驗證沒通過的回 `400`，`reason` 是 `captcha_invalid`。

## 下一步

- [管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys.md) — 建立專案金鑰，以及撤銷金鑰
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — `401` 代表什麼、先檢查什麼
- [快速開始](https://atptoken.ai/zh-tw/docs/quickstart.md) — 用專案金鑰送出第一個請求
