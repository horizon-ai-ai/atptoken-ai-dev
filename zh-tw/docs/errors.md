# 錯誤碼與處理方式

> Source: https://atptoken.ai/zh-tw/docs/errors/

查 Gateway 回傳的狀態碼代表什麼、該先檢查哪裡，以及怎麼處理。**遇到 4xx，要看錯誤訊息，不要只看狀態碼。** Gateway 會把模型自己的 4xx 原樣轉給你，訊息裡通常就寫了是哪個欄位、合法值是什麼。

## 狀態碼

> **聯絡支援時附上 x-request-id**
>
> 每個 API 回應都有 `x-request-id` header，在請求紀錄裡就是靠它找出那一筆請求，聯絡支援時請附上。你自己帶的 request id 不會被採用。

| 狀態碼 | 代表什麼 | 先檢查 | 怎麼處理 |
|---|---|---|---|
| `400` | 請求格式錯誤。媒體請求常見：缺 `model` 或 prompt、混用不同來源的素材、`asset_not_ready`、`asset_failed` | 錯誤訊息，通常會指出是哪個欄位 | 對照該端點的參數表修正後再送 |
| `401` | `token_revoked`：金鑰有問題。`authentication_error`：你的金鑰沒問題，是模型的服務拒絕了這次呼叫 | 回應內容是哪一種 | 金鑰有問題，看[驗證方式](https://atptoken.ai/zh-tw/docs/auth.md)；其他見[401 的兩種原因](#401-的兩種原因) |
| `402` | `insufficient_quota`：點數用完 | 主控台「用量」的可用點數 | 這不是暫時性限流，不要重試。到「帳單」儲值；團隊組織再到「資源」撥點數 |
| `403` | 回 JSON：專案沒有啟用這個模型。回 HTML 頁面：網址錯了。回純文字：客戶端被擋 | 回的是 JSON、HTML 還是純文字 | 見[403 的原因](#403-的原因) |
| `404` | 請求裡有東西找不到。訊息是 `the request could not be processed as sent`，代表路徑錯了（打錯字，或 `/v1` 重複）。其他訊息會寫出是哪個任務或檔案 ID，或這個模型讀不到你上傳的檔案 | 錯誤訊息，再看客戶端實際呼叫的完整網址 | 修正路徑或 ID。訊息說檔案無法使用時，就把檔案內容直接放進請求 |
| `409` | `Idempotency-Key` 已經在用，或媒體任務此刻不能取消或刪除 | 你是在建立任務，還是在取消任務 | 換新的 key 之前，先看[409 的原因](#409-的原因) |
| `422` | 這個模型不能用這個端點呼叫（訊息會**寫出正確的端點**），或這個素材不能給你指定的模型用 | 訊息裡寫的端點 | 改用那個端點，或改傳公開網址，不要用素材 |
| `429` | 速率限制（RPM），或這個模型此刻沒有可用容量 | 回應的 `Retry-After` | 依 `Retry-After` 等待後重試 |
| `502` | 模型的服務回傳錯誤，或連線失敗、逾時 | — | 可以重試 |
| `503` | 此刻沒有可用容量、`balance_check_unavailable`，或 `no providers configured for this model` | 錯誤訊息，再看 `Retry-After` | 前兩種依 `Retry-After` 等待後重試；`no providers configured` 不用重試。詳見[503 的原因](#503-的原因) |
| `5xx` | 供應商或 Gateway 錯誤 | 回應的 `x-request-id` header | 在主控台「請求紀錄」用 request ID 查詢；聯絡支援時附上 |

### 401 的兩種原因

- **`token_revoked`**：金鑰沒帶、打錯、過期或已撤銷。先確認 header 真的有送出去，再看金鑰是否以 `atp-` 開頭、是否還在啟用中；不行就到「API 金鑰」重新建立。header 位置見[驗證方式](https://atptoken.ai/zh-tw/docs/auth.md)。
- **`authentication_error`**：你的金鑰沒問題，是模型的服務拒絕了這次呼叫。換一個模型，並把 `x-request-id` 提供給我們。

### 403 的原因

- **回 JSON，而且是 `permission_denied`**（`/v1/embeddings` 和決策端點是 `permission_error`）：專案沒有啟用這個模型，或模型 ID 不存在。先對照 `GET /v1/project/models` 回傳的模型 ID，再換一個模型，或請管理員到「資源」替專案加上模型。這次請求不收費。
- **回 HTML 頁面**：網址錯了，通常是 base URL 少了 `/v1`。修正 base URL。這一頁沒有進到 API，所以不會有 `x-request-id`。
- **回純文字 `error code: 1010`**：客戶端預設的 `User-Agent` 被擋，例如 Python 內建的 `urllib`。自己設一個 `User-Agent` header 就可以。

### 409 的原因

- **建立影片時，同一把 key 還在處理**：稍等一下，用**同一把** `Idempotency-Key` 重送。換新的 key 可能會多建一個任務，也多收一次費用。
- **建立媒體任務時，這把 key 已經屬於另一個任務**：換一把新的 key。影片、圖像、語音各用各的 key。
- **取消或刪除時，任務正在 `running`**：不能取消。
- **取消或刪除時，費用還在結算**：稍後再試。

### 503 的原因

- **此刻沒有可用容量**：依 `Retry-After` 等待後重試。
- **`balance_check_unavailable`**：餘額讀不到（**不是**餘額不足），請求沒有開始，也沒有扣款。依 `Retry-After` 等待後重試。
- **`no providers configured for this model`**：常見原因是把圖像、影片、語音或嵌入模型送到對話端點。不用重試，改用這個模型的端點，或換一個模型。
- **取消媒體任務時**：沒有取消成功，任務會繼續執行並計費。請再取消一次。

### 速率限制的 header

下面的回應 header 會告訴你請求上限、還剩幾次，以及額度什麼時候重置：

- **`/v1/chat/completions`、`/v1/responses` 與 Gemini 端點**：`x-ratelimit-limit-requests`、`x-ratelimit-remaining-requests`、`x-ratelimit-reset-requests`
- **`/v1/messages`**：`anthropic-ratelimit-requests-limit`、`anthropic-ratelimit-requests-remaining`、`anthropic-ratelimit-requests-reset`

`/v1/embeddings` 不會回傳這些 header。遇到 `429`，依 `Retry-After` 等待後再重試。沒有 `Retry-After` 時，依序等 1、2、4 秒再試，試幾次還是不行就停下來。

## 錯誤回應長什麼樣子

回應內容跟著你呼叫的端點格式走。下面三段是同一個 `403`。

OpenAI 格式（`/v1/chat/completions`、`/v1/responses`）：

```json
{
  "error": {
    "code": "permission_denied",
    "message": "model not available for this project",
    "type": "permission_denied",
    "request_id": "01J..."
  }
}
```

Anthropic 格式（`/v1/messages`）：

```json
{
  "type": "error",
  "error": {
    "type": "permission_denied",
    "message": "model not available for this project",
    "request_id": "01J..."
  }
}
```

Gemini 格式（`/v1beta`）：

```json
{
  "error": {
    "code": 403,
    "status": "PERMISSION_DENIED",
    "message": "model not available for this project",
    "request_id": "01J..."
  }
}
```

`token_revoked` 在每個端點都長一樣。這裡的 `error` 是字串，不是物件，兩種都要處理：

```json
{
  "error": "token_revoked",
  "message": "API key has been revoked or does not exist."
}
```

收到 HTML 頁面而不是 JSON，代表請求沒有進到 API。檢查路徑開頭是不是 `/v1`、`/v1beta`、`/omni`、`/typesafe` 或 `/upload`。

## 主控台登入的錯誤

下面的錯誤來自主控台（`admin.atptoken.ai`），不是 Gateway。呼叫 `POST /api/users/login`，或把外部登入方式連結到帳號時會遇到，因為這兩個動作都要通過人機驗證，只能在瀏覽器裡完成。詳見[驗證方式](https://atptoken.ai/zh-tw/docs/auth.md)。

- 400 — `captcha_required`：請求沒有帶人機驗證的結果。腳本做不到這一步，請改用瀏覽器登入。這不會算進你帳號的登入失敗次數。
- 400 — `captcha_invalid`：人機驗證沒通過，通常是重複使用同一個結果，或結果已經過期。回到登入頁重新登入一次。
- 503 — `captcha_unavailable` 或 `captcha_unconfigured`：人機驗證服務在我們這邊出了問題，不是你的請求有錯，請重試。

## 怎麼計費

一個請求只計費一次，不管中間試了幾次。同一個請求在紀錄裡可能有好幾列，**不要相加**。

點數在請求開始前先預留，完成後才實際扣款。`403` 在建立請求時就被擋下，不收費。`503 balance_check_unavailable` 的請求沒有開始，也沒有扣款。

## 看請求在哪裡被擋下

選一個情境，看請求被哪一道檢查擋下、回應長什麼樣子。

**一筆請求在 ATP 裡的路徑**

| 步驟 | 檢查 | 擋下時 |
| --- | --- | --- |
| 1. 用戶端 | 帶專案金鑰送出 | — |
| 2. 金鑰檢查 | 金鑰有效且啟用 | 401 |
| 3. 模型允許清單 | 專案已開放此模型 | 403 |
| 4. 點數 | 專案還有餘額 | 402 |
| 5. 速率限制 | 未超過限制 | 429 |
| 6. 供應商 | 路由與備援 | — |
| 7. 紀錄與計費 | 以點數計量 | — |

| 情境 | 停在 | 狀態 | 回應 |
| --- | --- | --- | --- |
| 放行 | 紀錄與計費 | 200 OK | 標頭：`x-ratelimit-limit-requests`, `x-ratelimit-remaining-requests`, `x-ratelimit-reset-requests` — 本體是供應商的回應，格式跟你用的 SDK 一致。速率限制標頭告訴你還剩多少額度。 |
| 金鑰無效 | 金鑰檢查 | 401 Unauthorized | `{"message":"API key has been revoked or does not exist.","error":"token_revoked"}` |
| 模型未開放 | 模型允許清單 | 403 Forbidden | `{"error":{"message":"model not available for this project","type":"permission_denied","request_id":"..."}}` |
| 點數用完 | 點數 | 402 Payment Required | 錯誤本體沿用 SDK 的錯誤格式：錢包或專案餘額已用完。儲值後恢復；重試沒有用。 |
| 被限流 | 速率限制 | 429 Too Many Requests | 錯誤本體沿用 SDK 的錯誤格式：速率限制、配額或供應商冷卻。退避後重試；有 Retry-After 就照它等。 |

## 200 但內容為空

請求可能回 `200 OK`，訊息卻是空的。這不是錯誤，只是沒有產生文字，幾乎都和請求參數有關。最常見的原因是推理模型（extended thinking）的 `max_tokens` 設太低：額度在產生任何可見輸出之前，就被內部推理用完，所以內容是空的。

在 `/v1/chat/completions`，這時 `finish_reason` 會是 `length` 或 `max_output_tokens`，看模型而定；`usage` 看得到模型用掉的 token。有些模型會把推理內容放在 `message.reasoning_content`。

解法：把 `max_tokens` 調高到「思考預算 + 預期輸出」都夠用，或關閉 extended thinking。讀取文字之前，一律先檢查 `finish_reason` / `stop_reason`。

拿到 `200` 也不代表模型看到了你送的全部內容。請求裡少了一則訊息，格式一樣合法，也一樣回 `200`。

不屬於這個端點的寫法也可能被忽略：把 OpenAI 的 `role: "tool"` 送到 `/v1/messages`，有的模型會回 `400`，有的回 `200` 卻當作沒收到。在這個端點，工具結果要放在 `user` 訊息的 `tool_result` 裡。

要確認內容真的送到，在訊息裡放一個模型猜不到的值，再請它回答出來。

## 下一步

- [驗證方式](https://atptoken.ai/zh-tw/docs/auth.md) — 金鑰放在哪裡，以及 `401` 代表什麼。
- [管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys.md) — 金鑰外洩時怎麼處理。
- [/v1/chat/completions](https://atptoken.ai/zh-tw/docs/chat.md) — 設好 `max_tokens`，讓推理模型產生可見輸出。
- [請求紀錄](https://atptoken.ai/zh-tw/docs/console-api-logs.md) — 用 request ID 查出失敗的那一筆請求。
