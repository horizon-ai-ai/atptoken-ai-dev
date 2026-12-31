# 圖像模型的參數與改圖方式

> Source: https://atptoken.ai/zh-tw/docs/image-models/

`POST /omni/media/v1/images/generations/tasks`

所有圖像模型共用的建立、輪詢與錯誤規則見[圖像生成](https://atptoken.ai/zh-tw/docs/media-image.md)。

## 各模型的參數

### nano-banana 系列

適用 `nano-banana`、`nano-banana-2`、`nano-banana-pro`，以及改圖用的 `nano-banana-edit`、`nano-banana-2-edit`、`nano-banana-pro-edit`。

| 欄位 | 型別 | 說明 |
|---|---|---|
| prompt | string · 必填 | 提示詞，`-edit` 系列也要帶 |
| aspect_ratio | string | `auto 21:9 16:9 3:2 4:3 5:4 1:1 4:5 3:4 2:3 9:16 4:1 1:4 8:1 1:8` |
| image_size | string | `1K` / `2K` / `4K`。**只有 `-pro` 與 `-2` 支援**，也是計費檔位 |
| num_images | integer | 1–4。**只有 `-pro` 與 `-2` 支援** |
| output_format | string | `jpeg` / `png` / `webp` |
| seed | number | `-1` 為隨機 |
| safety_tolerance | string | `1`–`6`，預設 `6` |
| enable_web_search | boolean | **只有 `-pro` 與 `-2` 支援** |
| thinking_level | string | `minimal` / `high`。**只有 `-2` 支援** |
| reference_assets | array | 輸入圖，`[{ "asset_type": "image", "url": "…" }]`，`nano-banana-2` 系列最多 14 張，`nano-banana`、`nano-banana-pro` 系列最多 10 張。**`-edit` 系列必填**，見下方「改圖」一節 |

這個系列不讀 `size`、`quality`、`n`。

Google 會停用 `nano-banana` 與 `nano-banana-edit`，新的開發請用 `-2` 或 `-pro`。

### qwen-image-3.0 / qwen-image-3.0-pro

這兩個模型的參數要放在**巢狀的 `parameters` 物件**裡，頂層的同名欄位會直接忽略，不會報錯。`{"size": "1024*1024"}` 沒有作用，要寫成 `{"parameters": {"size": "1024*1024"}}`。

| 欄位（放在 `parameters` 內） | 型別 | 說明 |
|---|---|---|
| size | string | **星號**格式 `寬*高`，例如 `1024*1024`，不是 `1024x1024`。面積要在 512×512 到 2560×2560 之間，超出會失敗，訊息會寫出實際面積。也決定計費檔位（1k/2k/4k）。不填預設 2048×2048 |
| n | integer | 張數，**每張都計費** |
| prompt_extend | boolean | **預設 `true`**：模型會自動改寫你的 prompt（回應的 `rewrite_status` 會是 `success`）。要照原文送，就設成 `false` |
| watermark | boolean | 浮水印 |

```bash
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -d '{
    "model": "qwen-image-3.0",
    "prompt": "a red square on a white background",
    "parameters": { "size": "1024*1024", "n": 1, "prompt_extend": false }
  }'
# → 202 { "id": "img_..." }
```

### gpt-image-2 / gpt-image-2-edit

這兩個讀 OpenAI Images 的欄位：

| 欄位 | 型別 | 說明 |
|---|---|---|
| prompt | string · 必填 | 提示詞 |
| size | string | **叉號**格式，例如 `1024x1024` |
| quality | string | 畫質 |
| n | integer | 張數，預設 `1` |
| images | array | **只有 `gpt-image-2-edit`，必填**：輸入圖 1–4 張，形狀 `[{ "image_url": "…" }]`，可放公開 https 網址或 data URI |
| output_format | string | `png`（預設）、`jpeg`、`webp` |

這兩個模型按 token 計費，不按張數。OpenAI 將會停用它們，停用日期見 [`gpt-image-2` 模型頁](https://atptoken.ai/zh-tw/models/gpt-image-2/)。

### face-swap

這個模型不在價格頁上，使用前先確認它在專案的清單裡（`GET /v1/project/models`）。它**不收文字**，參數只有三個：

| 欄位 | 型別 | 說明 |
|---|---|---|
| image | string | 要被換臉的底圖 |
| face_image | string · 必填 | 要換上去的臉。有它就不需要 `prompt` |
| seed | number | 隨機種子 |

只送 `image`、沒送 `face_image` 的話，還是要帶 `prompt`，否則會回「prompt is required」。

### 其他圖像模型

`qwen-image-edit-spicy` 與 `z-image-spicy` 不在價格頁上，也沒有可查的參數表。先確認模型在專案的清單裡（`GET /v1/project/models`）。

接著送 `model` + `prompt`（加上你的輸入圖），看回應。模型認得但不接受的欄位會回 4xx，並寫出欄位名與合法值；請求成功不代表欄位有生效，要比對輸出。

### Qwen-Image 2.x、Wan 2.7 Image、Z-Image：欄位放在 payload

下列 id 的欄位放在 `input.payload`。把 `prompt` 放在頂層，建立時不會報錯，但輪詢時任務會失敗，並回 `input.payload must be an object`。

- `qwen-image-2.0`、`qwen-image-2.0-pro`
- `qwen-image-2.1-pro`、`qwen-image-2.1-turbo`
- `wan-2-7-image`、`wan-2-7-image-pro`
- `z-image-vivid`、`z-image-vivid-pro`

```bash
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -d '{
    "model": "z-image-vivid",
    "input": { "payload": { "prompt": "a small paper boat on a pond, watercolor" } }
  }'
# → 202 { "id": "img_..." }
```

文生圖只需要 `prompt`；`input.payload` 裡的其他欄位原樣轉給模型。這組 id 按張計價，不管輸出尺寸多大，單價都不變；`meters` 雖然會回一個尺寸檔位，但不影響扣款。`qwen-image-edit-vivid`、`qwen-image-2.1-edit-vivid` 是這組的改圖 id（1–3 張參考圖，同樣放 `input.payload`）。

## 改圖：輸入圖放哪裡

同一個端點、同一個流程，但**不同模型放輸入圖的位置完全不同**：

| 模型 | 輸入圖放哪裡 | 形狀 |
| --- | --- | --- |
| `nano-banana-edit`、`nano-banana-2-edit`、`nano-banana-pro-edit` | 頂層 `reference_assets` | `[{ "asset_type": "image", "url": "…" }]`，`nano-banana-2-edit` 最多 14 張、另兩個最多 10 張，必填 |
| `qwen-image-3.0`、`qwen-image-3.0-pro` | `messages` 裡的 content block | `{ "type": "image", "image": "<data URI 或 URL>" }`，**不是** `image_url` |
| `gpt-image-2-edit` | 頂層 `images` | `[{ "image_url": "…" }]`，1–4 張，必填。**不要用 `reference_assets`**：建立會成功，輪詢時才失敗 |
| `face-swap` | `image` 與 `face_image` | 見上一節 |

### nano-banana 的 `-edit` 系列

> **輸入圖要放在頂層 `reference_assets`**
>
> 輸入圖要放在**頂層的 `reference_assets` 陣列，每個元素是一個物件**：`[{ "asset_type": "image", "url": "…" }]`。
>
> - `content[]`、`image`、`image_url` 三種寫法都會被擋 `422 Invalid input.reference_assets: required.`
> - 給一個純字串陣列也會被擋 `Invalid input.reference_assets`。

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "nano-banana-pro-edit",
    "prompt": "Background: a sunlit marble kitchen counter. Preserve the product exactly — same shape, label text, colors and proportions as the reference.",
    "reference_assets": [
      { "asset_type": "image", "url": "https://example.com/product.png" }
    ],
    "aspect_ratio": "16:9",
    "image_size": "2K",
    "output_format": "png"
  }'
# → 202 { "id": "img_..." }
```

這個系列改圖時仍然必填 `prompt`。帶一句簡短指示就夠。

**`url` 接受哪些形式**（圖像端點）：

| 形式 | 圖像端點 | 說明 |
| --- | --- | --- |
| 公開 `https://…` URL | 可用 | 供應商必須能**免驗證**抓取 |
| `data:image/png;base64,…` | 可用 | 整段內容都塞在 request body，base64 請控制在 2 MB 以內，過大可能在供應商失敗 |
| `asset://<id>`／`asset://<pid>.<id>` | **不支援** | 每次都在生成階段失敗，回 `provider_error / generation_failed` |

`/v1/files` 上傳的檔案不能用在這裡：它回的 `an_<ulid>` 是 chat 用的檔案 id，不是媒體引用，`GET /v1/files/{id}` 回傳的也是檔案內容，不是 URL。要用本機圖片，請放到公開 `https://` URL，或把小圖片編碼成 `data:` URI 傳入。詳見 [/v1/files](https://atptoken.ai/zh-tw/docs/files.md)。

### qwen-image 改圖

qwen-image 改圖用 `messages`，參數照樣放在 `parameters`：

```json
{"model": "qwen-image-3.0",
 "parameters": {"size": "1024*1024", "n": 1, "prompt_extend": false},
 "messages": [{"role": "user", "content": [
   {"type": "image", "image": "data:image/png;base64,…"},
   {"type": "text",  "text": "make the square blue"}]}]}
```

- 輸入圖的 block 是 `{"type": "image", "image": …}`，這兩個模型不收 `image_url` 的形狀。
- 送了 `messages` 就以你的為準。若同時送 `prompt`，`prompt` 會接在最後成為另一則 user 訊息，兩者都不會被丟掉。

## 下一步

- [圖像生成](https://atptoken.ai/zh-tw/docs/media-image.md) — 所有圖像模型的建立、輪詢與錯誤。
- [模型查詢](https://atptoken.ai/zh-tw/docs/models.md) — 列出這把金鑰能用的模型。
