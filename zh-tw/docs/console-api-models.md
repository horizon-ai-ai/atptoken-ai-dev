# 模型目錄

> Source: https://atptoken.ai/zh-tw/docs/console-api-models/

`GET /api/video/models`

七個目錄端點，每種模態一個，回傳平台上啟用中（active）的 `unifiedModelName` 清單，已去除重複並依字母排序。

## 各模態的目錄端點

| 端點 | 模態 |
|---|---|
| `GET /api/chat/models` | 文字對話 |
| `GET /api/image/models` | 圖像生成 |
| `GET /api/video/models` | 影片生成 |
| `GET /api/audio/models` | 語音（TTS） |
| `GET /api/embedding/models` | 嵌入（Embedding） |
| `GET /api/decision/models` | 決策 |
| `GET /api/prompt/models` | 提示詞生成 |

## 平台目錄和你的專案能用的模型，差在哪裡

這幾個端點列的是**整個平台**有的模型。*你的金鑰*能呼叫哪些，取決於專案（project）允許的模型。請在資料面用 `atp-` 金鑰打 [`GET https://api.atptoken.ai/v1/project/models`](https://atptoken.ai/zh-tw/docs/models.md) 查詢，專案能呼叫的模型都會列出來，包含媒體模型。

## 下一步

- [列出這把金鑰能用的模型](https://atptoken.ai/zh-tw/docs/models.md) — 在資料面用 `atp-` 金鑰查模型 ID。
- [資源與成員](https://atptoken.ai/zh-tw/docs/console-api-resources.md) — 專案明細裡有該專案允許的模型。
- [媒體模型](https://atptoken.ai/zh-tw/docs/media.md) — 圖像、影片、語音與嵌入模型怎麼計費。
