# MiniMax H3 影片生成

> Source: https://atptoken.ai/zh-cn/docs/minimax-h3/

`POST /omni/media/v1/contents/generations/tasks`

所有影片模型共用的建立、轮询、下载、计费与错误规则见[影片生成](https://atptoken.ai/zh-cn/docs/media-video/)。

## 请求

`minimax-h3` 用 `content[]` 写法：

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

- `resolution` 只有 `768P` 与 `2K` 两阶；送 `480p, 720p, 1080p, 4k` 会对映到这两阶。
- **不要送 `watermark`。** 不论 `false` 或 `"false"`，都会在建立时回 `400 invalid params, watermark is invalid (2013)`。

## 下一步

- [影片生成](https://atptoken.ai/zh-cn/docs/media-video/) — 所有影片模型的建立、轮询、下载、计费与错误。
- [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0/) — Seedance 家族。
- [模型查询](https://atptoken.ai/zh-cn/docs/models/) — 列出这把密钥能用的模型。
