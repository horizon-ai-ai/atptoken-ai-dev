# 语音生成 (TTS)

> Source: https://atptoken.ai/zh-cn/docs/media-audio/

`POST /omni/media/v1/audio/generations/tasks`

文字转语音是**异步**的，没有同步版本。流程和图像、视频一样分三步：创建任务（返回 `202` 和 `aud_…` 任务 id）→ 轮询到终态 → 在 24 小时内下载**顶层的 `audio_url`**。base URL 与 `atp-` 密钥和图像生成相同。

- **输出是预签名 URL（`https://media-<env>.atptoken.ai/v/...`），有效期 24 小时**，不会内嵌 base64。需要保留就下载保存。
- 项目（project）余额 ≤ 0 时，请求会被拒绝，返回 `402 insufficient_quota`。
- 可以传 `callback_url`，但**没有 webhook**，必须轮询。

为什么是异步：语音要全部合成完才会返回第一个字节，文本太长时，连接会因为空闲而断开。改成排队加轮询，才能支持长文本。

## 创建任务

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/audio/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{ "model": "fish-s2-pro", "text": "Hello from ATP Token.", "format": "mp3" }'
# → 202 { "id": "aud_..." }
```

返回 `202` 时**还没开始合成**，拿到的是任务 id。

先用 `fish-s2-pro`。这把密钥能用哪些语音模型，以 `GET /v1/project/models` 为准；`GET /v1/models` 只列对话模型，语音模型不在里面。没有权限的模型会在创建时返回 `403`，不收费。

**必填的只有两个：`model` 和 `text`。** 字段名是 `text`，不是 `input`，也不是 `prompt`。

下表列出全部参数。每个模型只用到它支持的部分，其余用模型自己的默认值。**传了不报错，不代表参数生效**，要确认就对比输出结果。

| 字段 | 类型 | 说明 |
|---|---|---|
| model | string · 必填 | 语音模型名称 |
| text | string · 必填 | 要转成语音的文字 |
| format | string | `mp3`（默认）、`wav`、`pcm`、`opus`。决定扩展名与 content-type，无效值返回 `400` |
| reference_id | string / array | 语音模型 ID；多说话人可以传数组 |
| references | array | 直接内嵌的声音样本 `{audio, text}`（音频和对应文本）；多说话人可以传嵌套数组 |
| sample_rate | integer | 采样率（Hz）；不填时用该格式的默认值 |
| mp3_bitrate | integer | `64`、`128`（默认）、`192`，只用于 `format=mp3` |
| opus_bitrate | integer | `-1000`（自动，默认）、`24000`、`32000`、`48000`、`64000`，只用于 `format=opus` |
| temperature | number | 表现力，0–1（默认 `0.7`） |
| top_p | number | 多样性，0–1（默认 `0.7`） |
| prosody | object | `{ "speed": 1, "volume": 0, "normalize_loudness": true }`：语速倍率 0.5–2.0、音量调整（dB）、响度归一化 |
| chunk_length | integer | 文字分段大小，100–300（默认 `300`） |
| min_chunk_length | integer | 开始新分段前的最少字符数，0–100（默认 `50`） |
| max_new_tokens | integer | 每段最多生成的音频 token 数（默认 `1024`） |
| normalize | boolean | 文本规范化，让数字读法稳定（默认 `true`） |
| condition_on_previous_chunks | boolean | 参考前段音频，维持声音一致（默认 `true`） |
| latency | string | `low`、`balanced`、`normal`（默认），延迟与质量的取舍 |
| repetition_penalty | number | 大于 1 可以减少重复（默认 `1.2`） |
| early_stop_threshold | number | 批量提前停止的阈值，0–1（默认 `1`） |

**想用特定声音**有两种做法：`reference_id`（已注册的语音模型 ID），或 `references`（直接内嵌音频样本和对应文本）。多说话人时两者都可以传数组。

**幂等：** 因网络失败重试创建时，沿用同一个 `Idempotency-Key`。图像、视频、语音要各用各的 key：同一个 key 已用于别的媒体端点时，会返回 `409`。

## 轮询到终态

```bash
curl https://api.atptoken.ai/omni/media/v1/audio/generations/tasks/aud_... \
  -H "Authorization: Bearer atp-..."
# → { "id": "aud_...", "status": "succeeded", "audio_url": "https://media-prod.atptoken.ai/v/audio/aud_....mp3?exp=...&sig=..." }
```

- 状态：`queued`、`running`、`succeeded`、`failed`、`expired`、`cancelled`。后四个是终态，**遇到任何一个都要退出循环**。
- **结果在顶层 `audio_url`**，不是 `content.audio_url`，也不是 `data[].url`。
- **`succeeded` 不保证能拿到文件。** 超过 24 小时后，状态仍是 `succeeded`，但 `audio_url` 变成 `null`，并带有 `expired: true`。

  判断为 `succeeded` 后，还要检查 `audio_url` 是不是 `null`。
- `failed` 任务带 `error: { code, message }`。
- 任务创建后立即可以查询；查不到或不属于你的项目返回 `404`。

完整的创建、轮询、下载流程：

```bash
TASK=$(curl -s https://api.atptoken.ai/omni/media/v1/audio/generations/tasks \
  -H "Authorization: Bearer $ATP_API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{ "model": "fish-s2-pro", "text": "Hello from ATP Token.", "format": "mp3" }' | jq -r '.id')

while true; do
  RESP=$(curl -s https://api.atptoken.ai/omni/media/v1/audio/generations/tasks/$TASK \
    -H "Authorization: Bearer $ATP_API_KEY")
  S=$(echo "$RESP" | jq -r '.status')
  case "$S" in
    succeeded) break ;;
    failed|expired|cancelled) echo "$RESP" | jq '.error'; exit 1 ;;
  esac
  sleep 3
done

URL=$(echo "$RESP" | jq -r '.audio_url')
[ "$URL" = "null" ] && { echo "expired"; exit 1; }
curl -s -o out.mp3 "$URL"
```

| 方法 | 路径 | 操作 |
| --- | --- | --- |
| POST | /omni/media/v1/audio/generations/tasks | 创建 |
| GET | /omni/media/v1/audio/generations/tasks/{id} | 轮询 |
| GET | /omni/media/v1/audio/generations/tasks | 列出这个项目的任务 |
| DELETE | /omni/media/v1/audio/generations/tasks/{id} | `queued` 会取消任务；已到终态的会删除记录；`running` 返回 `409` |

取消时如果返回 `503`，说明取消请求**没有送达**：任务会照常生成并计费。请重试取消，不要当作已取消。

## 错误

- 400 — 缺少 `model` 或 `text`，或 `format` 无效。请按报错信息修正。
- 401 — `token_revoked`：密钥无效，**完全没带密钥也会返回这个错误**。先确认请求头真的发出去了。
- 402 — `insufficient_quota`：项目余额用完。不是临时限流，**不要重试**；充值后再发送。
- 403 — `permission_denied`：这个模型限制访问，你的项目没有权限。不是密钥或余额的问题。不收费。
- 404 — 轮询时：任务不存在或不属于这个项目。
- 409 — 这个 `Idempotency-Key` 已用于另一个媒体端点的任务，请换一个；或取消时任务正在 `running`，不能取消；或费用还在结算，稍后再试。
- 422 — 这个模型没有可用容量。请换一个模型。
- 503 — 任务无法进入队列，或 `balance_check_unavailable`（**余额读取失败，不是余额不足**，请求没有开始、没有扣款）。两种都可以重试。

## 下一步

- [媒体模型](https://atptoken.ai/zh-cn/docs/media.md) — 目录里有哪些图像、视频与语音模型。
- [图像生成](https://atptoken.ai/zh-cn/docs/media-image.md) — 用同样的 base URL 和密钥生成图片。
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 每个状态码代表什么、先检查什么。
