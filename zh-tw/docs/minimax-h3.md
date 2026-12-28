# MiniMax H3 影片生成

> Source: https://atptoken.ai/zh-tw/docs/minimax-h3/

`POST /omni/media/v1/contents/generations/tasks`

所有影片模型共用的建立、輪詢、下載、計費與錯誤規則見[影片生成](https://atptoken.ai/zh-tw/docs/media-video.md)。

## 請求

`minimax-h3` 用 `content[]` 寫法：

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "minimax-h3",
    "content": [{ "type": "text", "text": "a paper boat drifting on still water" }],
    "resolution": "768P",
    "duration": 6
  }'
# → 202 { "id": "cgt_..." }
```

- `resolution` 只有 `768P` 與 `2K` 兩種；送 `480p, 720p, 1080p, 4k` 會自動換成其中一種。
- `duration` 是 4–15 秒。
- **不要送 `watermark`。** 不論 `false` 或 `"false"`，都會在建立時回 `400 invalid params, watermark is invalid (2013)`。

## 計費

`minimax-h3` 按秒計費，每種解析度各有固定的每秒價格。以下兩種輸入會另外增加費用：

- **參考影片：** 它的秒數也計費。
- **圖片較多時：** 每個任務包含固定張數的圖片，超過的每一張另外計費。

價格與包含的張數，見 [`minimax-h3` 模型頁](https://atptoken.ai/zh-tw/models/minimax-h3/)。

## 下一步

- [影片生成](https://atptoken.ai/zh-tw/docs/media-video.md) — 所有影片模型的建立、輪詢、下載、計費與錯誤。
- [Seedance](https://atptoken.ai/zh-tw/docs/seedance-2-0.md) — Seedance 系列的模型。
- [模型查詢](https://atptoken.ai/zh-tw/docs/models.md) — 列出這把金鑰能用的模型。
