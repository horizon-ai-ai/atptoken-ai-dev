# 金鑰放在哪裡

> Source: https://atptoken.ai/zh-tw/docs/auth/

Gateway 可從下列位置讀取專案（project）API 金鑰。`Authorization: Bearer` 和 `x-api-key` 在每個端點都有效，所以官方 OpenAI、Anthropic、Google GenAI SDK 都不用改，只要換 base URL。Gateway 會在轉送請求前移除這把金鑰。

## 先拿到金鑰

金鑰不是從 API 申請的。到 [atptoken.ai](https://atptoken.ai) 登入，依序選擇或建立 組織 → 工作區 → 專案，再到專案裡建立金鑰。一把金鑰屬於一個專案：能用哪些模型、費用算在誰頭上，都由那個專案決定。見[管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys/)。

## 金鑰放在哪裡

| 位置 | 使用者 |
|---|---|
| `Authorization: Bearer atp-…` | OpenAI SDK、curl |
| `x-api-key: atp-…` | Anthropic SDK（`api_key=`）、curl |
| `x-goog-api-key: atp-…` | Google GenAI SDK |
| `?key=atp-…` | Gemini REST client。Log 會遮蔽這個 query param——可以的話優先用 header。 |

## 驗證失敗時

沒帶、被停用、過期或不存在的金鑰，都回 `401`，代碼是 `token_revoked`，訊息是「API key has been revoked or does not exist」。**完全沒送金鑰也是同一個錯誤**，所以先確認 header 真的有送出去，再懷疑金鑰本身。

`403` 是另一回事：金鑰沒問題，但模型不在這個專案的允許清單上。見[錯誤碼](https://atptoken.ai/zh-tw/docs/errors/)。

## 登入主控台

申請金鑰、儲值、讀主控台 API，起點都一樣：有一個人在瀏覽器裡到 [atptoken.ai](https://atptoken.ai) 登入。主控台沒有 API 金鑰、服務帳號或機器登入。

### 用 Google 或 GitHub 登入

用 Google（含 Google Workspace 帳號）或 GitHub 登入。

新帳號在[註冊頁](https://atptoken.ai/zh-tw/signup/)以工作信箱建立。第一次登入時，主控台會請你連結 Google 或 GitHub；之後就用其中一種登入。

### 建立帳號要過人機驗證

建立帳號與第一次登入都要通過人機驗證，而只有瀏覽器答得出來。沒帶答案的請求回 `400`，`reason` 是 `captcha_required`；答案驗不過的回 `400`，`reason` 是 `captcha_invalid`。

## 下一步

- [管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys/) — 建立專案金鑰，以及撤銷金鑰
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors/) — `401` 代表什麼、先檢查什麼
- [快速開始](https://atptoken.ai/zh-tw/docs/quickstart/) — 用專案金鑰送出第一個請求
