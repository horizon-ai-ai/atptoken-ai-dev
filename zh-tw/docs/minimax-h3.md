# MiniMax H3 影片生成

> Source: https://atptoken.ai/zh-tw/docs/minimax-h3/

`POST /omni/media/v1/contents/generations/tasks`

所有影片模型共用的建立、輪詢、下載、計費與錯誤規則見[影片生成](https://atptoken.ai/zh-tw/docs/media-video/)。

## 請求

`minimax-h3` 用 `content[]` 寫法：

```
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: minimax-job-001" \
  -d '{
    "model": "minimax-h3",
    "content": [{ "type": "text", "text": "a paper boat drifting on still water" }],
    "resolution": "768P",
    "duration": 6
  }'
# → 202 { "id": "cgt_..." }
```

- `resolution` 只有 `768P` 與 `2K` 兩階；送 `480p, 720p, 1080p, 4k` 會對映到這兩階。
- **不要送 `watermark`。** 不論 `false` 或 `"false"`，都會在建立時回 `400 invalid params, watermark is invalid (2013)`。

## 下一步

- [影片生成](https://atptoken.ai/zh-tw/docs/media-video/) — 所有影片模型的建立、輪詢、下載、計費與錯誤。
- [Seedance](https://atptoken.ai/zh-tw/docs/seedance-2-0/) — Seedance 家族。
- [模型查詢](https://atptoken.ai/zh-tw/docs/models/) — 列出這把金鑰能用的模型。
