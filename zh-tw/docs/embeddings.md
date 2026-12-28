# /v1/embeddings

> Source: https://atptoken.ai/zh-tw/docs/embeddings/

`POST /v1/embeddings`

一次同步呼叫把文字、圖片、音訊或影片轉成向量。請求格式沿用 OpenAI 的 embeddings 結構，官方 `openai` SDK 只要改 base URL 就能用。Embedding 只按**輸入 token** 計費，輸出不收費。費率見[價格頁](https://atptoken.ai/zh-tw/pricing/)。

## 請求

`input` 是一個字串或一個陣列；每個元素各回一個向量，順序與送出時相同。字串以文字處理。圖片、音訊或影片要送物件，詳見「輸入類型」。

```curl
curl https://api.atptoken.ai/v1/embeddings \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemini-embedding-2-text",
    "input": ["first passage", "second passage"]
  }'
```

```Python
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])
r = client.embeddings.create(
    model="gemini-embedding-2-text",
    input=["first passage", "second passage"],
)
print(len(r.data), len(r.data[0].embedding))
```

```Node.js
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });
const r = await client.embeddings.create({
  model: "gemini-embedding-2-text",
  input: ["first passage", "second passage"],
});
console.log(r.data.length, r.data[0].embedding.length);
```

## 參數

只有 `model` 與 `input` 必填。

| 欄位 | 型別 | 說明 |
|---|---|---|
| model | string · 必填 | 下方表格裡的嵌入模型 id，必須在專案的允許清單上。 |
| input | string、object，或兩者組成的陣列 · 必填 | 要轉成向量的內容。字串是文字；物件是一個內容片段（`inlineData` 或 `fileData`），或帶 `parts` 陣列的完整內容。陣列會依序各回一個向量。 |
| dimensions | integer | 向量長度。送模型支援的值（見表格）可取得較短的向量；不送就用模型原生長度。 |
| encoding_format | string | 預設 `float`。`text-embedding-3-*` 也接受 `base64`。 |
| user | string | 你自己追蹤用的識別字串，不影響結果。 |

## 回應

```json
{
  "object": "list",
  "model": "gemini-embedding-2-text",
  "data": [
    { "object": "embedding", "index": 0, "embedding": [0.0123, -0.0456, ...] },
    { "object": "embedding", "index": 1, "embedding": [0.0078, 0.0211, ...] }
  ],
  "usage": { "prompt_tokens": 11, "total_tokens": 11 }
}
```

- `data[].index` 是該元素在 `input` 裡的位置。
- `usage.prompt_tokens` 是計費數量，為整個請求所有元素的加總。
- 同一批只要有一個元素失敗，整個請求就回錯誤，也不計費。

## 模型

| 模型 | 原生維度 | `dimensions` | 每個元素可放什麼 |
|---|---|---|---|
| gemini-embedding-2-text | 3072 | 128 到 3072 | 文字，最多 8,192 個 token |
| gemini-embedding-2-image | 3072 | 128 到 3072 | 圖片（PNG、JPEG、WebP、BMP、HEIC、HEIF、AVIF），最多 6 張 |
| gemini-embedding-2-audio | 3072 | 128 到 3072 | 音訊（MP3、WAV），最長 180 秒 |
| gemini-embedding-2-video | 3072 | 128 到 3072 | 影片（MP4、MPEG），最長 120 秒 |
| text-embedding-3-large | 3072 | 3072 以內任意值 | 只收文字，最多 8,192 個 token |
| text-embedding-3-small | 1536 | 1536 以內任意值 | 只收文字，最多 8,192 個 token |

四個 Gemini id 是同一個模型，依內容類型分開計費。產生的向量都在同一個 3072 維空間，所以不同 id 的向量可以互相比較，例如拿文字比對圖片、拿查詢比對影片。各 id 的費率見[價格頁](https://atptoken.ai/zh-tw/pricing/)。

### 長度上限

- **`text-embedding-3-*`：** 每個元素最多 8,192 個 token。超過時整個請求會回 `400`，不會截掉內容。上限是每個元素分開算，所以一個請求可以放兩個各 5,000 token 的元素。
- **`gemini-embedding-2-*`：** 同一個請求的所有元素合計最多 8,192 個 token，超過的部分會被截掉，不會報錯。

## 輸入類型

`input` 的每個元素是下列其中一種：

| 元素 | 寫法 | 會變成什麼 |
|---|---|---|
| 字串 | `"a passage of text"` | 一個文字片段 |
| 內嵌資料 | `{ "inlineData": { "mimeType": "image/png", "data": "<base64>" } }` | 一個片段，直接帶檔案內容 |
| 檔案參照 | `{ "fileData": { "mimeType": "image/png", "fileUri": "https://…" } }` | 一個片段，內容由模型自己去抓 |
| 完整內容 | `{ "parts": [ { "text": "…" }, { "inlineData": { … } } ] }` | 多個片段，合成一個向量 |

三種物件寫法只適用 `gemini-embedding-2-*`。`text-embedding-3-*` 只收文字，送物件會回 `400`。

遇到模型用不了的片段（未知的欄位、超過限制的檔案、抓不到的網址），會回 `400`，並附上模型自己的訊息。

#### 帶圖片的請求

```bash
curl https://api.atptoken.ai/v1/embeddings \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemini-embedding-2-image",
    "input": [
      { "inlineData": { "mimeType": "image/png", "data": "iVBORw0KGgo..." } }
    ]
  }'
```

> **id 決定費率**
>
> 每個 Gemini id 都收所有元素類型，但費率看你呼叫的是哪個 id。圖片請用 `gemini-embedding-2-image`，音訊用 `-audio`，影片用 `-video`，文字用 `-text`。

## 計費

Embedding 只按輸入 token 計費。Gemini 各 id 的 token 數看內容而定：

- 文字：照 token 計
- 圖片：每張 258 個 token
- 音訊：每秒 25 個 token
- 影片：每幀 66 個 token，每秒一幀

一個元素有好幾個片段時，加總計費。token 怎麼換算成點數，詳見[點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md)。

## 錯誤

- 400 — `input` 缺少或為空，或模型拒收某個元素：未知的欄位、超過限制的檔案、抓不到的網址。訊息是模型自己回的。
- 402 — `insufficient_quota`：餘額用完。不要重試，先儲值。
- 403 — 模型不在專案的允許清單上，不是金鑰或餘額的問題。
- 422 — `embedding_error`：這個 id 在你的專案裡不是嵌入模型。用 `GET /v1/project/models` 核對。
- 429 — 被限流，或這個模型現在沒有容量。依 `Retry-After` 重試。

## 下一步

- [模型查詢](https://atptoken.ai/zh-tw/docs/models.md) — 列出專案可呼叫的所有模型 id，含嵌入模型。
- [媒體模型](https://atptoken.ai/zh-tw/docs/media.md) — 同一把金鑰的圖像、影片與語音生成。
- [點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md) — 計費 token 如何換算成點數。
