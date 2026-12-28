# 主控台 API

> Source: https://atptoken.ai/zh-tw/docs/console-api/

ATP Token 網頁主控台看得到的資料，都有對應的 REST API，網址是 `https://admin.atptoken.ai/api`。可以查即時餘額、每月各模型用量、計費活動、模型目錄，以及組織／工作區／專案（project）結構，用來出報表、對帳，或在登入期間監看餘額、切換模型。

完整規格在線上 Swagger：[admin.atptoken.ai/api/docs](https://admin.atptoken.ai/api/docs)，內容永遠與實作同步，以下各頁的每個端點都能在那裡直接試打。同一份規格另有靜態的鏡像版本，方便 Agent 讀取，含 operation ID 與型別化參數，放在 [/openapi.json](https://atptoken.ai/openapi.json)。

## 驗證

> **兩種憑證，不要混用**
>
> **`atp-` API 金鑰**只用於資料面（`api.atptoken.ai` 的 chat、媒體與 embeddings）。主控台 API 用的是**真人登入後取得的 session token**。對主控台 API 端點送 `atp-` 金鑰一律回 `401`，換哪個端點都一樣。

### 需要真人登入

`POST /api/users/login` 的 body 必須帶人機驗證的結果，而這個結果只能在瀏覽器裡取得。主控台 API 沒有 API 金鑰、沒有服務帳號，也沒有給機器登入的端點：這幾頁上的每一個呼叫，用的都是真人在 [atptoken.ai](https://atptoken.ai) 登入後拿到的 session token。

用登入頁的 Google 或 GitHub 按鈕登入時，不需要這道驗證；第一次把 Google 或 GitHub 連結到帳號時則要驗證。

在瀏覽器登入之後，主控台會把 session token 放在 `localStorage` 的 `atp_token`，也就是以下範例裡的 `$TOKEN`。這是 Bearer token，效期約 **2 小時**，`POST /api/users/logout` 可以提前結束它。

### 所以哪些事做不到

token 過期之後，要有人重新登入，腳本不能自己續期。主控台 API 適合在登入期間處理的工作，例如出報表、對帳、追查一個失敗的請求，不適合用來跑長期無人看管的服務。

如果你要的是完全不需要 session 的花費上限，請改用點數分配，不要靠監看餘額：專案從分配到的點數扣款，用完後 Gateway 就會拒絕新的請求。做法請參考[建立團隊並設定預算上限](https://atptoken.ai/zh-tw/docs/cb-budget-caps.md)。

## 輪詢餘額、切換模型

最常見的用法是監看專案的即時餘額，低於門檻就切換到費率較低的模型。程式只能跑到 session token 過期為止。

```bash
# $TOKEN is one signed-in person's session token (see Authentication)

# 1) Real-time project balance (Redis-backed, reflects every request instantly)
curl -sS "https://admin.atptoken.ai/api/quota/balance?org_id=<org>&workspace_id=<ws>&project_id=<proj>" \
  -H "Authorization: Bearer $TOKEN"

# 2) Current-month usage per model
curl -sS "https://admin.atptoken.ai/api/billing/summary?org_id=<org>" \
  -H "Authorization: Bearer $TOKEN"
```

## 查自己的 ID

多數端點需要 `org_id`／`workspace_id`／`project_id` 查詢參數，用以下端點列出：

```bash
curl -sS "https://admin.atptoken.ai/api/orgs" -H "Authorization: Bearer $TOKEN"
curl -sS "https://admin.atptoken.ai/api/workspaces?org=<org_id>" -H "Authorization: Bearer $TOKEN"
curl -sS "https://admin.atptoken.ai/api/projects?workspace=<workspace_id>" -H "Authorization: Bearer $TOKEN"
```

## 端點分組

- [用量與餘額](https://atptoken.ai/zh-tw/docs/console-api-usage.md)：即時餘額、每月用量、各金鑰用量、趨勢、錢包
- [帳務與儲值](https://atptoken.ai/zh-tw/docs/console-api-billing.md)：計費活動、儲值紀錄、結帳連結、點數調整歷史
- [模型目錄](https://atptoken.ai/zh-tw/docs/console-api-models.md)：平台上各模態的模型清單（chat／image／video／audio／embedding／decision／prompt）
- [資源與成員](https://atptoken.ai/zh-tw/docs/console-api-resources.md)：組織、工作區、專案、成員、我的帳號
- [請求紀錄](https://atptoken.ai/zh-tw/docs/console-api-logs.md)：每一筆請求的紀錄（保留 7 天）

## 錯誤

- 400 — 參數缺漏或格式錯誤（多數端點必帶 `org_id`）。
- 400 — `POST /api/users/login` 回 `captcha_required` 或 `captcha_invalid`：人機驗證沒有通過。腳本過不了，請在瀏覽器登入。
- 401 — 沒帶 session token、token 過期，或誤用了 `atp-` API 金鑰。
- 403 — 登入有效，但沒有這個範圍的權限。
- 404 — 可見範圍內找不到資源。

## 下一步

- [用量與餘額](https://atptoken.ai/zh-tw/docs/console-api-usage.md) — 讀取專案即時餘額與每月用量。
- [資源與成員](https://atptoken.ai/zh-tw/docs/console-api-resources.md) — 查出多數端點需要的組織、工作區與專案 ID。
- [請求紀錄](https://atptoken.ai/zh-tw/docs/console-api-logs.md) — 依狀態碼或 request ID 找出失敗的請求。
