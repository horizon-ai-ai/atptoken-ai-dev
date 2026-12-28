# 請求紀錄

> Source: https://atptoken.ai/zh-tw/docs/console-api-logs/

`GET /api/request-logs`

Gateway 會記下你的金鑰送出的每一筆請求，包括端點、模型、HTTP 狀態、供應商結果、token 數與計費狀態，**保留 7 天**。這份紀錄用來除錯，對帳請用[計費活動](https://atptoken.ai/zh-tw/docs/console-api-billing.md)。

## 請求

```bash
curl -sS "https://admin.atptoken.ai/api/request-logs?org_id=<org>&limit=50&min_status=400" \
  -H "Authorization: Bearer $TOKEN"
```

`$TOKEN` 是登入主控台後拿到的 session token，有效約 2 小時；換成 `atp-` API 金鑰會回 `401`。取得方式見[主控台 API](https://atptoken.ai/zh-tw/docs/console-api.md) 的「驗證」。

## 參數

| 欄位 | 型別 | 說明 |
|---|---|---|
| org_id | string · 必填 | 組織 id。 |
| workspace_id / project_id | string | 縮小範圍。 |
| from / to | string | 時間區間。 |
| request_id | string | 查單一請求，填回應 header `x-request-id` 的值。 |
| unified_model_name / endpoint_url | string | 依模型或 API 路徑過濾。 |
| min_status / max_status | integer | 例：`min_status=400` 只看失敗。 |
| provider_id / provider_status / has_provider_error | — | 依供應商和它回傳的結果過濾。 |
| limit / cursor / sort_by | — | 分頁與排序。 |

> **回報問題請附上 request id**
>
> Gateway 每個回應都帶 `x-request-id` header。`/v1/chat/completions` 與 `/v1/messages` 回應 body 的 `id` 也是同一個值，其他端點不是。回報問題時附上 header 的值，支援團隊就能直接找到那一筆紀錄。

## 下一步

- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — 失敗請求的狀態碼代表什麼、怎麼處理。
- [帳務與儲值](https://atptoken.ai/zh-tw/docs/console-api-billing.md) — 計費活動，對帳以它為準。
- [用量與紀錄](https://atptoken.ai/zh-tw/docs/monitoring.md) — 在主控台查看請求紀錄、用量與活動。
