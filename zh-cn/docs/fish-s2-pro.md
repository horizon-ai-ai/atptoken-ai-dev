# fish-s2-pro 语音生成

> Source: https://atptoken.ai/zh-cn/docs/fish-s2-pro/

`POST /omni/media/v1/audio/generations/tasks`

`fish-s2-pro` 是文字转语音（text-to-speech）模型。它是异步的：创建任务，轮询到终态，再用预签名的 `audio_url` 下载音频，链接有效期 24 小时。

## 概览

| | |
| --- | --- |
| 模型 ID | `fish-s2-pro` |
| 输入 | `text`，加上 `format`（例如 `mp3`） |
| 任务 ID | `aud_…` |
| 结果 | 顶层的 `audio_url` |
| 计费 | 按输入文字的**字符数**，不是 token |

## 请求

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/audio/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{ "model": "fish-s2-pro", "text": "Hello from ATP Token.", "format": "mp3" }'
# → 202 { "id": "aud_..." }
```

轮询、预签名 URL、错误与其他参数见[语音生成 (TTS)](https://atptoken.ai/zh-cn/docs/media-audio.md)。

## 下一步

- [语音生成 (TTS)](https://atptoken.ai/zh-cn/docs/media-audio.md) — 创建、轮询、下载与错误。
- [媒体模型](https://atptoken.ai/zh-cn/docs/media.md) — 各媒体端点的区别。
