# fish-s2-pro 語音生成

> Source: https://atptoken.ai/zh-tw/docs/fish-s2-pro/

`POST /omni/media/v1/audio/generations/tasks`

`fish-s2-pro` 是文字轉語音（text-to-speech）模型。它是非同步的：建立任務、輪詢到狀態終止，再下載有效期 24 小時的簽名 `audio_url`。

## 一覽

| | |
| --- | --- |
| 模型 ID | `fish-s2-pro` |
| 輸入 | `text`，加上 `format`（例如 `mp3`） |
| 任務 ID | `aud_…` |
| 結果 | 頂層的 `audio_url` |
| 計費 | 按輸入文字的**字元數**，不是 token |

## 請求

```
curl https://api.atptoken.ai/omni/media/v1/audio/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: tts-job-001" \
  -d '{ "model": "fish-s2-pro", "text": "Hello from ATP Token.", "format": "mp3" }'
# → 202 { "id": "aud_..." }
```

輪詢、簽名網址、錯誤與其他參數見[語音生成 (TTS)](https://atptoken.ai/zh-tw/docs/media-audio/)。

## 下一步

- [語音生成 (TTS)](https://atptoken.ai/zh-tw/docs/media-audio/) — 建立、輪詢、下載與錯誤。
- [媒體模型](https://atptoken.ai/zh-tw/docs/media/) — 各媒體介面的比較。
