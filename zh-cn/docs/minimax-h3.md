# MiniMax H3 视频生成

> Source: https://atptoken.ai/zh-cn/docs/minimax-h3/

`POST /omni/media/v1/contents/generations/tasks`

所有视频模型共用的创建、轮询、下载、计费与错误规则见[视频生成](https://atptoken.ai/zh-cn/docs/media-video.md)。

## 请求

`minimax-h3` 用 `content[]` 写法：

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

- `resolution` 只有 `768P` 和 `2K` 两档；传 `480p, 720p, 1080p, 4k` 会映射到这两档。
- `duration` 为 4–15 秒。
- **不要传 `watermark`。** 不管传 `false` 还是 `"false"`，创建时都会返回 `400 invalid params, watermark is invalid (2013)`。

## 计费

`minimax-h3` 按秒计费，每种分辨率各有固定的每秒价格。以下两种输入会额外增加费用：

- **参考视频：** 它的秒数也计费。
- **图片较多时：** 每个任务包含固定张数的图片，超出的每一张另外计费。

价格和包含的张数，见 [`minimax-h3` 模型页](https://atptoken.ai/zh-cn/models/minimax-h3/)。

## 下一步

- [视频生成](https://atptoken.ai/zh-cn/docs/media-video.md) — 所有视频模型的创建、轮询、下载、计费与错误。
- [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0.md) — Seedance 系列模型。
- [模型查询](https://atptoken.ai/zh-cn/docs/models.md) — 列出这把密钥能用的模型。
