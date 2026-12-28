# Kling 影片生成

> Source: https://atptoken.ai/zh-tw/docs/kling/

`POST /omni/media/v1/contents/generations/tasks`

所有影片模型共用的建立、輪詢、下載、計費與錯誤規則見[影片生成](https://atptoken.ai/zh-tw/docs/media-video.md)。

Kling 用和 Seedance 相同的端點。**操作與畫質由模型名稱決定**：後綴決定操作，`standard` 輸出 720p、`pro` 輸出 1080p。有兩種例外：`-i2v` 另外有 `resolution` 欄位；`-v2v`、`-video-edit` 的輸出跟著原影片。

| 你要做什麼 | 模型 | 素材 |
| --- | --- | --- |
| 文生影片 | `kling-o3-standard`／`-pro`、`kling-v3-standard`／`-pro` | 只有文字 |
| 圖生影片 | 上述模型加 `-i2v` | 1 張 `first_frame` |
| 參考圖生影片 | `kling-o3-standard-reference`／`kling-o3-pro-reference`（1–6 張圖）、`-reference-7`（7 張圖） | `reference_image` |
| 拿原片當參考生新片 | `kling-o3-standard-v2v`、`kling-o3-pro-v2v` | 放在 `input`，見下方 |
| 修改原片 | `kling-o3-standard-video-edit`、`kling-o3-pro-video-edit` | 放在 `input`，見下方 |

素材用 `content[]` 送就好，gateway 會轉成模型要的格式，不要自己組 `reference_assets`（`-v2v`、`-video-edit` 除外）。尾幀（`last_frame`）請先不要送。

| 欄位 | 可用值 | 預設 |
| --- | --- | --- |
| `prompt`（文字區塊） | 最長 2500 字；`kling-v3-*` 必填 | |
| `ratio` | 只有 `16:9`、`9:16`、`1:1` | `16:9` |
| `duration` | 3–15 秒 | `5` |
| `resolution` | `720p`、`1080p`；**只有 `-i2v` 吃這個欄位** | |
| `generate_audio` | 布林值；`kling-o3-*` 用 | `true` |
| `sound` | 布林值；`kling-v3-standard`、`kling-v3-*-i2v` 用 | `false` |
| `negative_prompt` | 最長 1000 字；`kling-v3-*` | |
| `cfg_scale` | 0–1；`kling-v3-standard`／`-standard-i2v` | `0.5` |
| `guidance_scale` | 0–1；`kling-v3-standard`、`kling-v3-*-i2v` | `0.5` |
| `multi_prompt` | 陣列；`kling-o3-*` | |

實際輸出可能和你送的值不一樣，要留意這幾點：

- **音訊欄位兩群不同。** o3 用 `generate_audio`，**預設是 `true`**，不送就有音軌；要無聲就送 `false`。v3 用 `sound`。`kling-v3-pro` 沒有音訊欄位。
- **`-i2v` 不吃 `ratio`**，長寬比跟著輸入圖。送了不報錯，但不生效。
- **`-reference-7` 也不套用 `ratio`**：要 `16:9`，實際輸出 960×960。
- **價格頁列的是無聲影片的價格。** 見[價格頁](https://atptoken.ai/zh-tw/pricing/)。
- 要確定就看回來的影片，或比對 `resolved_params`。

## 文生影片

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "kling-o3-standard",
    "content": [{ "type": "text", "text": "an orange cat walking slowly along the beach at sunset, steady tracking shot" }],
    "ratio": "16:9",
    "duration": 5,
    "generate_audio": false
  }'
# → 202 { "id": "cgt_..." }
```

## 圖生影片

```json
{
  "model": "kling-o3-standard-i2v",
  "content": [
    { "type": "text", "text": "the person slowly turns and smiles; keep the outfit and background unchanged" },
    { "type": "image_url", "image_url": { "url": "https://example.com/first.jpg" }, "role": "first_frame" }
  ],
  "resolution": "720p",
  "duration": 5
}
```

選 Pro 時換成 Pro 的模型 ID，並把 `resolution` 改成 `1080p`。

## 參考圖生影片

```json
{
  "model": "kling-o3-standard-reference",
  "content": [
    { "type": "text", "text": "the figure turns and walks away" },
    { "type": "image_url", "image_url": { "url": "https://example.com/figure.jpg" }, "role": "reference_image" }
  ],
  "ratio": "16:9",
  "duration": 3,
  "generate_audio": false
}
```

## 影片轉影片與影片編輯

先選操作：要**改這支原片**（換背景、換物件、改風格，其餘保留）選 `-video-edit`；要**拿原片當動作或內容參考，生一支新片**選 `-v2v`。

這兩類的請求放在 **`input`**，不是 `content[]`。來源影片要放在公開 `https://` 網址：

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "kling-o3-standard-video-edit",
    "input": {
      "prompt": "Replace the cat in the video with a Shiba Inu. Keep the motion, camera and everything else unchanged.",
      "reference_assets": [
        { "role": "source_video", "asset_type": "video", "url": "https://example.com/source.mp4" }
      ],
      "keep_original_sound": false
    }
  }'
# → 202 { "id": "cgt_..." }
```

| 欄位（都在 `input` 裡） | 可用值 | 說明 |
| --- | --- | --- |
| `prompt` | 最長 2500 字 | 必填 |
| `reference_assets` | 陣列 | 必填。恰好一個 `source_video`；參考圖 0–4 張 |
| `keep_original_sound` | 布林值 | 預設 `false`。要保留原片聲音送 `true` |
| `duration` | 3–15 秒 | 只有 `-v2v`；不送時 `5` |

要指定新主體的長相，再加參考圖，每張一個項目，在 prompt 裡用「the dog in Image 1」指名它：

```json
{ "role": "reference", "asset_type": "image", "url": "https://example.com/dog.jpg" }
```

**輸出跟著原片，不照 standard／pro 的 720p／1080p 規則。** 給一支 1280×720、3 秒的原片：`-video-edit` 輸出 1280×720、3 秒（pro 也一樣）；`-v2v` 不送 `duration` 時輸出 1280×720、5 秒。

**prompt 第一句寫要改什麼。** 指明要改哪個東西、改成什麼樣子；要保留的部分，一句話帶過就好。逐項列出要保留的東西，或要求新主體符合舊主體的外觀，模型可能判斷成「什麼都不改」：任務照樣 `succeeded`，回來的還是原片。`succeeded` 不代表修改生效，要看回來的影片。

這兩類請求寫錯，建立時就會被拒，不會建立任務，也不收費：

- 影片放在 `content[]`（不論 `role` 是 `source_video` 還是 `reference_video`）→ `422 The parameter combination is not supported.`
- 參考圖的 `role` 寫成 `reference_image` 或 `image` → 同上。這裡要寫 `reference`。

## 下一步

- [影片生成](https://atptoken.ai/zh-tw/docs/media-video.md) — 所有影片模型的建立、輪詢、下載、計費與錯誤。
- [Seedance](https://atptoken.ai/zh-tw/docs/seedance-2-0.md) — Seedance 家族。
- [模型查詢](https://atptoken.ai/zh-tw/docs/models.md) — 列出這把金鑰能用的模型。
