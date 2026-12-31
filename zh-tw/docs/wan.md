# Wan 與 HappyHorse 影片生成

> Source: https://atptoken.ai/zh-tw/docs/wan/

`POST /omni/media/v1/contents/generations/tasks`

所有影片模型共用的建立、輪詢、下載、計費與錯誤規則見[影片生成](https://atptoken.ai/zh-tw/docs/media-video.md)。

`wan-2-7-t2v`／`wan-2-7-i2v` 與 HappyHorse 的文生／圖生／參考圖模型用同一個端點與 `content[]` 寫法，以下只列各模型特有之處。**`happyhorse-1.0-video-edit` 是例外：它用另一個端點**（見下）。

| 模型 | 輸入 | 時長 | 計費解析度 | 端點 |
| --- | --- | --- | --- | --- |
| `wan-2-7-t2v` | 文字 | 2–15 秒 | 依請求 720p／1080p；沒寫就是 1080P | 統一 |
| `wan-2-7-i2v` | 文字 + 1 張 `first_frame` | 2–15 秒 | 依請求 720p／1080p；沒寫就是 1080P | 統一 |
| `happyhorse-1.1-t2v` | 文字 | 3–15 秒 | 依請求 720p／1080p | 統一 |
| `happyhorse-1.1-i2v` | 文字 + 1 張 `first_frame` | 3–15 秒 | 依請求 720p／1080p | 統一 |
| `happyhorse-1.1-r2v` | 文字 + 1–9 張 `reference_image` | 3–15 秒 | 依請求 720p／1080p | 統一 |
| `happyhorse-1.0-video-edit` | 1 支來源影片（3–60 秒）+ 最多 5 張參考圖 | 依來源影片長度 | 依請求 720P／1080P | **video-synthesis** |

| 欄位 | 可用值 | 說明 |
| --- | --- | --- |
| `resolution` | `720p`、`1080p`（小寫） | 只有這兩種 |
| `ratio` | `16:9` 等 | 與 `resolution` 搭配使用 |
| `duration` | 整數秒 | 範圍見上表 |
| `watermark` | 布林值 | |
| `seed` | 整數 | |
| `audio_setting` | | 只有 `-video-edit` |

> **有些模型可能暫時無法服務**
>
> `wan-2-7-t2v`、`wan-2-7-i2v`、`happyhorse-1.1-t2v` 可能在建立時就回 `404 not_found_error — upstream returned 404`。這是模型暫時無法服務，不是寫錯；不會建立任務，也不收費。要文字生影片可改用 `wan-3-0-video`（請求用 `input.payload`），或稍後再試。

> **wan-2-7 預設是 1080P**
>
> `wan-2-7-t2v`／`wan-2-7-i2v` 請求 `720p`，就以 720P 輸出和計費。沒寫 `resolution` 會輸出 1080P，也按 1080P 費率計費。要 720P 的價位，就自己寫上 `720p`。

> **HappyHorse 只支援 720p 與 1080p**
>
> 送 `480p` 等於沒送，會用模型自己的預設：輸出約 1080P，也按 1080P 費率計費。要 720P 的價位，就自己寫上 `720p`。

## 文生影片

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "happyhorse-1.1-t2v",
    "content": [{ "type": "text", "text": "a horse galloping across a green field" }],
    "resolution": "720p", "ratio": "16:9", "duration": 5,
    "watermark": false
  }'
# → 202 { "id": "cgt_..." }
```

## 圖生影片

加一個 `role: "first_frame"` 的圖片區塊：

```text
"content": [
  { "type": "text", "text": "the subject turns slowly toward the camera" },
  { "type": "image_url", "image_url": { "url": "https://example.com/first.jpg" }, "role": "first_frame" }
]
```

## 參考圖生影片

`happyhorse-1.1-r2v` 接受 1 至 9 張參考圖，每張帶 `role: "reference_image"`，在提示詞裡用 `[Image 1]`、`[Image 2]` 指定是哪一張：

```text
"content": [
  { "type": "text", "text": "[Image 1] walks into the room shown in [Image 2]" },
  { "type": "image_url", "image_url": { "url": "https://example.com/person.jpg" }, "role": "reference_image" },
  { "type": "image_url", "image_url": { "url": "https://example.com/room.jpg" }, "role": "reference_image" }
]
```

## 影片編輯

`happyhorse-1.0-video-edit` **要用 video-synthesis 端點，不是統一端點。** 送到統一端點會在建立時回 `400`，訊息要你改用這個端點、把影片放在 `input.media[]`。建立後輪詢 `GET /omni/media/v1/tasks/{id}`：

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/services/aigc/video-generation/video-synthesis \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "happyhorse-1.0-video-edit",
    "input": {
      "prompt": "replace the background with a snowy street",
      "media": [
        { "type": "video",           "url": "https://example.com/source.mp4" },
        { "type": "reference_image", "url": "https://example.com/style.jpg" }
      ]
    },
    "parameters": { "resolution": "720P", "watermark": false }
  }'
# → 202 { "output": { "task_id": "cgt_...", "task_status": "PENDING" } }

curl https://api.atptoken.ai/omni/media/v1/tasks/cgt_... -H "Authorization: Bearer atp-..."
# → { "output": { "task_status": "SUCCEEDED", "video_url": "https://media.atptoken.ai/v/..." }, "usage": { … } }
```

- `input.media[].type` 只接受 `video` 與 `reference_image`，網址欄位名為 `url`（不是 `video_url`）。
- **寫錯時建立仍回 `202`**，錯誤要等輪詢才以 `InvalidParameter` 出現，例如 `InvalidParameter: Field required: input.media`。建立成功不代表內容正確。
- 來源影片與每一張參考圖都必須能免登入直接下載；任一個抓不到時任務會以 `FAILED`＋`Failed to download …` 結束且不計費。
- 這個端點回自己的格式（`output.task_status`、`output.video_url`）；過期後是 `SUCCEEDED` + `video_url: null`。輸出長度依來源影片，不是 `parameters.duration`。
- 這個模型也可能在建立時回 `404 not_found_error — upstream returned 404`，意思同上：暫時無法服務，不收費。
- 權限、餘額與計費規則跟統一端點完全相同。

## 其他模型特性

- **浮水印**：HappyHorse **預設開啟**，要關閉請傳 `watermark: false`；Wan 2.7 預設關閉。
- **畫面比例**：HappyHorse 在共用清單之外另支援 `4:5`、`5:4`、`9:21`。
- **Prompt 長度**：5,000 字元（HappyHorse 中文 2,500 字）。
- 這些模型尚未支援 `generate_audio`。

## Wan 3.0 pro／prime 與 spicy：扁平請求

`wan-3-0-video-pro, wan-3-0-video-prime, wan-2-2-i2v-spicy, wan-2-7-i2v-spicy` **不吃 `content[]`**，`prompt` 和素材都放在頂層。`content` 陣列會被丟掉；丟掉後內容變空，會回 `missing_prompt_or_image`。

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "wan-3-0-video-prime",
    "prompt": "a paper boat drifting on still water",
    "first_frame": "https://example.com/first-frame.png",
    "resolution": "480P",
    "ratio": "16:9",
    "duration": 4,
    "audio": false,
    "prompt_extend": false
  }'
# → 202 { "id": "cgt_..." }
```

**最容易寫錯的兩處：音訊欄位叫 `audio`，不是 `generate_audio`；`resolution` 要大寫。**

| 欄位 | 可用值 | 預設 |
| --- | --- | --- |
| `prompt` | 字串 | 必填 |
| `first_frame`、`last_frame` | 圖片 URL | 首尾幀模式 |
| `reference_images` | 最多 10 個 URL | 參考素材模式 |
| `reference_videos`、`reference_audios` | 各最多 5 個 URL | 參考素材模式 |
| `resolution` | `480P, 720P, 1080P`；`-pro` 另有 `2K, 4K` | `480P` |
| `duration` | `-1`（用模型預設長度，有輸入影片時通常跟著影片），或 2–30 秒 | `4` |
| `ratio` | `16:9, 9:16, 4:3, 3:4, 1:1, adaptive` | `16:9` |
| `audio` | 布林值 | `false` |
| `prompt_extend` | 布林值 | `false` |

- 支援文生影片、首幀、首尾幀、參考圖＋參考音訊、參考影片。
- 同一個請求只能用首尾幀模式**或**參考素材模式，不能混用。
- 送 `aspect_ratio`、`generate_audio`、`watermark` 或 `media` 會回 `400 Extra inputs are not permitted`。

  `content` 會被丟掉，`input` 會被拆開併到頂層，都不要用。
- 兩個 spicy 模型跟 `wan-3-0-video-pro`／`-prime` 同一種扁平格式，欄位名規則相同。
- **`wan-3-0-video-pro` 的 `480P` 與 `720P` 都照 `1080P` 的價格計費。**
- 預設是 `480P`，所以不填 `resolution` 也是付 `1080P` 的價格。
- 同一個模型，`4K` 每秒比 `2K` 貴，價格見[模型頁](https://atptoken.ai/zh-tw/models/wan-3-0-video-pro/)。
- `wan-3-0-video-prime` 帶參考影片時，參考影片的秒數也計費。

## 用 input.payload 的模型：Wan 3.0 Standard 與 Prime、HappyWan 1.0、Wan 2.x Vivid

下表的模型 ID 要把欄位放在 `input.payload`，不用 `content[]`，也不放在頂層。沒有 `input.payload` 的請求會回 `400 invalid_request_error`。

| 模型 ID | 模式 | 輸出 |
| --- | --- | --- |
| `wan-3-0-video` | 文生、首尾幀、參考素材生影片 | `480P`、`720P`、`1080P` |
| `wan-3-0-stand`、`wan-3-0-prime` | 文生影片 | `480P`、`720P`、`1080P` |
| `wan-3-0-stand-480p-sr`、`wan-3-0-prime-480p-sr` 與各自的 720p／1080p 版本 | 文生影片，先用 ID 裡的解析度生成，再放大（超解析度） | 比 ID 裡的更高，最高 4K |
| `happywan-1.0`、`happywan-1.0-prime` 及各自的 `-480p-sr`／`-720p-sr`／`-1080p-sr` | 參考影片生影片 | 同上 |
| `wan-2-5-i2v-preview`、`wan-2-6-i2v-flash` | 圖生影片（首幀放 `img_url`） | 各模型見[價格頁](https://atptoken.ai/zh-tw/pricing/) |
| `wan-2-7-r2v` | 參考影片生影片（影片放 `media`，type `reference_video`） | 720P／1080P；參考影片的秒數也計費 |
| `wan-2-2-vivid`、`wan-2-2-i2v-lora` | 圖生影片（首幀放 `image`） | 480p／720p |
| `wan-2-7-vivid` | 圖生影片（首幀放 `first_frame`） | `720P`、`1080P` |
| `wan-2-7-video-edit` | 影片編輯 | `720P`、`1080P` |

```bash
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -d '{
    "model": "wan-3-0-stand",
    "input": { "payload": {
      "prompt": "a paper boat drifting on still water",
      "resolution": "480P",
      "duration": 2
    } }
  }'
# → 202 { "id": "cgt_..." }
```

| 欄位（在 `input.payload` 內） | 可用值 | 說明 |
| --- | --- | --- |
| `prompt` | 字串 | 必填 |
| `image` | 公開的 HTTPS 圖片 URL | `wan-2-2-vivid`、`wan-2-2-i2v-lora` 的首幀；沒帶時任務會失敗並回 `key 'image' is required` |
| `img_url` | 公開的 HTTPS 圖片 URL | `wan-2-5-i2v-preview`、`wan-2-6-i2v-flash` 的首幀；送 `image` 會在建立時回 `400` |
| `first_frame` | 公開的 HTTPS 圖片 URL | `wan-2-7-vivid` 的首幀；沒帶時任務會失敗並回 `key 'first_frame' is required` |
| `media` | `[{ "type": "reference_video", "url": "https://…mp4" }]` | `wan-2-7-r2v` 的參考影片；直接放 `video` 或 `reference_video` 欄位會被拒絕，回 `… is not supported by this model`。參考影片的秒數會併入計費秒數 |
| `resolution` | 480P、720P、1080P、2K、4K | 指**輸出**的解析度：`-sr` 的 ID 要填放大後的尺寸，計價也以它為準。大小寫跟著模型：Wan 3.0 各 id 收大寫（480P）；`wan-2-2-vivid` 收小寫（480p），寫錯會在輪詢時失敗並回 `'resolution' is not one of [720p, 480p]`；`wan-2-7-vivid` 收大寫（720P） |
| `duration` | 整數秒 | 各模型允許的值不同；不支援的值在建立時就被拒絕，回 `duration has an unsupported value for this model` |

- `wan-2-7-i2v`、`happyhorse-1.1-i2v` 用前面的 `content[]` 寫法，不用 `input.payload`。
- `input.payload` 裡的其他欄位原樣轉給模型。
- 計費看交付的影片：影片 token＝寬 × 高 × 秒數 × 25 ÷ 1024，乘輸出解析度的單價。480P 可能出成 832×480 或 854×480，所以扣款會跟每秒價格略有出入。`happywan-1.0-prime` 的參考影片秒數也計費。
- 輪詢與下載跟其他影片模型一樣：`GET /omni/media/v1/contents/generations/tasks/{id}` → `content.video_url`。

## 下一步

- [影片生成](https://atptoken.ai/zh-tw/docs/media-video.md) — 所有影片模型的建立、輪詢、下載、計費與錯誤。
- [Seedance](https://atptoken.ai/zh-tw/docs/seedance-2-0.md) — Seedance 系列的模型。
- [模型查詢](https://atptoken.ai/zh-tw/docs/models.md) — 列出這把金鑰能用的模型。

### wan-3-0-video 的欄位

`wan-3-0-video` 原本是扁平請求，現在改用 `input.payload`。舊寫法會失敗。

```json
{
  "model": "wan-3-0-video",
  "input": { "payload": {
    "prompt": "a paper boat drifting on still water",
    "media": [ { "type": "first_frame", "url": "https://example.com/first-frame.png" } ],
    "resolution": "480P",
    "ratio": "16:9",
    "duration": 4,
    "audio": false,
    "prompt_extend": false
  } }
}
```

| 欄位（在 `input.payload` 內） | 可用值 | 預設 |
| --- | --- | --- |
| `prompt` | 字串 | `prompt` 和 `media` 至少要有一個 |
| `media` | `[{ "type": …, "url": … }]`；`type` 見下表 | — |
| `resolution` | `480P, 720P, 1080P` | `1080P` |
| `ratio` | `21:9, 16:9, 4:3, 1:1, 3:4, 9:16, adaptive` | `adaptive` |
| `duration` | `-1` 或 2–30 秒 | `5` |
| `audio` | 布林值 | `true` |
| `seed` | `-1` 到 `2147483647` | `-1` |
| `watermark` | 布林值 | `false` |
| `prompt_extend`、`prompt_extend_pro` | 布林值 | `true`、`false` |

首尾幀和參考素材不能混用；`last_frame` 要搭配 `first_frame`。

參考圖最多 10 張，參考影片與參考音訊各最多 5 個；參考影片總長最多 15 秒，輸入加輸出最多 30 秒。`resolution` 不填是 `1080P`，想省費用請明確指定。帶參考影片時，參考影片的秒數也計費。

| 舊欄位（頂層） | 新寫法（`media` 的 `type`） |
| --- | --- |
| `first_frame` | `first_frame` |
| `last_frame` | `last_frame` |
| `reference_images` | `reference_image` |
| `reference_videos` | `reference_video` |
| `reference_audios` | `reference_audio` |

其他欄位原樣搬進 `input.payload`。`media` 另外支援 `file` 和 `link`。

| 沒填時的預設 | 舊寫法 | 現在 |
| --- | --- | --- |
| `resolution` | `480P` | `1080P` |
| `duration` | `4` | `5` |
| `ratio` | `16:9` | `adaptive` |
| `audio` | `false` | `true` |
| `prompt_extend` | `false` | `true` |
