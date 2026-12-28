# 用量與餘額

> Source: https://atptoken.ai/zh-tw/docs/console-api-usage/

`GET /api/quota/balance`

點數從帳戶撥到組織，再到工作區和專案（project）。**只有專案的餘額會隨請求變動**，每筆請求完成後就扣一次。組織與工作區的餘額是留著往下撥的，只有撥款或退回時才會變。

## 查詢餘額

> **要輪詢哪一個？**
>
> 要在登入期間監看餘額、切換模型，請輪詢 **`/api/quota/balance`**（三個 id 都帶），只有這個值會隨每筆請求更新。`billing/summary` 的彙總會慢幾分鐘，適合做報表，不適合拿來即時判斷。

### GET /api/quota/balance

查即時餘額用這個端點。`proj_balance` 是專案的即時餘額，每筆請求完成後就會扣；`proj_inflight` 是替還在跑的請求預留的點數。

| 欄位 | 型別 | 說明 |
|---|---|---|
| org_id | string · 必填 | 組織 id。 |
| workspace_id | string | 加上工作區範圍。 |
| project_id | string | 須同時帶 workspace_id；回傳專案即時餘額。 |

#### 請求

```bash
curl -sS "https://admin.atptoken.ai/api/quota/balance?org_id=<org>&workspace_id=<ws>&project_id=<proj>" \
  -H "Authorization: Bearer $TOKEN"
```

`$TOKEN` 是登入主控台後拿到的 session token，有效約 2 小時；換成 `atp-` API 金鑰會回 `401`。取得方式見[主控台 API](https://atptoken.ai/zh-tw/docs/console-api.md) 的「驗證」。

#### 回應

```json
{
  "org_id": "<org>",
  "workspace_id": "<ws>",
  "project_id": "<proj>",
  "proj_balance": 1250.5,
  "proj_inflight": 3.2
}
```

### GET /api/quota/status

同樣回三層的餘額，一層一個區塊，但只有剩餘點數。系統不記錄一開始撥了多少，所以沒有使用率欄位。

### GET /api/billing/wallet

自己帳號的方案與點數餘額。

## 查詢用量

### GET /api/billing/summary

每月用量與計費彙總：指定 `period`（`YYYY-MM`，預設當前 UTC 月份）內各模型的 token 總量、請求數、計費用量與點數。涵蓋該組織／工作區／專案下的**所有金鑰**。

| 欄位 | 型別 | 說明 |
|---|---|---|
| org_id | string · 必填 | 組織 id。 |
| period | string | `YYYY-MM`（UTC），預設當月。 |
| workspace_id / project_id | string | 縮小範圍。 |

### GET /api/billing/usage-by-key

每月各 API 金鑰用量。**只回你自己建立的金鑰**；要看整個組織的用量，請用 `billing/summary`。

### GET /api/billing/usage-series

單月的每日用量趨勢（以 UTC 切分），支援 `interval` 與 `group_by`。和 usage-by-key 一樣，只算你自己建立的金鑰。

### GET /api/quota/monthly

過去每個月的結算快照，月底產生；當月還沒結算，會另外補一筆 `is_current: true` 的資料。`months` 1–24（預設 6），或以 `period` 查單月。

### GET /api/quota/history

原始 token 使用紀錄（ledger），支援 `since`／`until`／`cursor` 分頁。

## 下一步

- [帳務與儲值](https://atptoken.ai/zh-tw/docs/console-api-billing.md) — 逐筆計費活動與儲值紀錄。
- [請求紀錄](https://atptoken.ai/zh-tw/docs/console-api-logs.md) — 逐筆列出每個請求，除錯用。
- [建立團隊並設定預算上限](https://atptoken.ai/zh-tw/docs/cb-budget-caps.md) — 把點數撥給專案，當成花費上限。
