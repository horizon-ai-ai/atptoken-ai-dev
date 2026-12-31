# /v1/files

> Source: https://atptoken.ai/zh-tw/docs/files/

`POST /v1/files`

上傳檔案到 Gateway，之後在請求中用回傳的 **`id`**（格式 `an_<ULID>`）引用它。不是每個模型都能用 `id`：GPT 模型不能用，要把檔案直接放進請求。**媒體任務（圖像、影片、語音）也不能用 `id`。**

## 上傳檔案

```bash
curl https://api.atptoken.ai/v1/files \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -F "file=@./input.pdf" \
  -F "purpose=assistants"
# → 200 { "id": "an_01H...", "object": "file", "bytes": 152340, "expires_at": ..., ... }
```

> **檔案 ID 欄位是 `id`**
>
> 回應與 OpenAI Files 相容，檔案 ID 在 **`id`**。每次上傳都會拿到不同的 `id`，內容相同也一樣。

上傳**不需要指定 `model`**。專案裡有哪些模型支援檔案，Gateway 就把檔案送給那些模型的供應商；之後只有成功收下的供應商能用這個 `id`。

Gateway 會把 `purpose` 和其他表單欄位原樣轉發給供應商，不補預設值。各供應商接受的值不同，常見的有 `assistants`、`user_data`、`file-extract` 和 `batch`。拒絕上傳的供應商那邊就不會有這個檔案。

要在 chat 引用的檔案請用 `assistants`：有些供應商上傳時接受 `user_data`，之後的 chat 請求卻回 `404 Files [file-…] were not found`。

## 引用上傳的檔案

在 `/v1/messages` 用 `document` block，`source.type` 設為 `"file"`；圖片的 `image` block 也一樣可以用：

```json
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 1024,
  "messages": [{ "role": "user", "content": [
    { "type": "document", "source": { "type": "file", "file_id": "an_01JXXXXXXXXXXXXXXXXXXXXX" } },
    { "type": "text", "text": "Summarize the key points of this document." }
  ]}]
}
```

不能用這個 `id` 的模型會回 `404`，訊息是 `file an_… is not available on the upstream serving this model`。這時請把檔案直接放進請求。

平常能用的模型，偶爾也會在某次上傳後回這個 `404`：重新上傳一次，或直接放進請求。在 `/v1/messages`，一樣用 `document` block，只改 `source`：

```json
{ "type": "document", "source": {
  "type": "base64", "media_type": "application/pdf", "data": "JVBERi0x..."
} }
```

## 不上傳，直接傳 PDF

在 `/v1/chat/completions`，把 PDF 轉成 base64，放進 `file` part 的 `file_data`。要讓 GPT 模型讀 PDF，就用這個寫法：

```Python
import base64
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])
with open("input.pdf", "rb") as f:
    pdf = base64.b64encode(f.read()).decode()

r = client.chat.completions.create(
    model="gpt-5.4",
    stream=False,
    max_completion_tokens=1024,
    messages=[{"role": "user", "content": [
        {"type": "file", "file": {
            "filename": "input.pdf",
            "file_data": f"data:application/pdf;base64,{pdf}",
        }},
        {"type": "text", "text": "Summarize the key points of this document."},
    ]}],
)
print(r.choices[0].message.content)
```

```Node.js
import { readFile } from "node:fs/promises";
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });
const pdf = await readFile("input.pdf", "base64");

const r = await client.chat.completions.create({
  model: "gpt-5.4",
  stream: false,
  max_completion_tokens: 1024,
  messages: [{ role: "user", content: [
    { type: "file", file: {
      filename: "input.pdf",
      file_data: `data:application/pdf;base64,${pdf}`,
    } },
    { type: "text", text: "Summarize the key points of this document." },
  ] }],
});
console.log(r.choices[0].message.content);
```

Node.js 範例請存成 `.mjs` 檔，例如 `pdf.mjs`，再執行 `node pdf.mjs`。

能不能讀檔案，由各模型決定。讀不了的模型可能回 `400`，也可能回 `200` 卻根本沒看到檔案。先用一份模型不可能事先知道內容的檔案試一次。

## 端點

### POST /v1/files
multipart/form-data 上傳，`file` part 必須帶 `Content-Type`。成功回 `200`。Gateway 把檔案轉發給供應商，自己不留存。
### GET /v1/files/:id
回傳檔案內容，從存有檔案的供應商讀回，`Content-Type` 沿用供應商回的值。不會重導，也不是每個供應商都支援讀取。回應帶 `Cache-Control: no-store`。

## Gemini SDK 的上傳

一定要給檔名，否則上傳會回 `503`。Python SDK 是在 `client.files.upload` 傳 `config={"display_name": "input.pdf"}`；直接打 HTTP 時，把 `{"file": {"display_name": "input.pdf"}}` 當作第 1 步的 body。

用 `google-genai` SDK 上傳時，它會走兩段式的 `/upload/v1beta/files`：

1. `POST https://api.atptoken.ai/upload/v1beta/files`：先宣告要傳什麼，還不送檔案內容。**必須有 `x-goog-upload-header-content-type`**，缺了就是 `400`；`x-goog-upload-header-content-length` 超過 20 MB 回 `413`。第二步的網址在回應的 `x-goog-upload-url` header 裡。
2. 用 `POST` 或 `PUT` 把檔案內容送到那個網址。完成後 token 就作廢，重送同一個回 `404`。
3. 回應的 `file.uri` 一樣是 `an_<ulid>`，規則和 `POST /v1/files` 相同。

從 `/upload/v1/files` 開始也可以，第二步的網址會保留你用的版本。

> **Gemini 模型用不到上傳的檔案**
>
> 用 Gemini 端點（`:generateContent`）的模型**不能使用 `an_<ulid>`**，用 Gemini SDK 上傳的也一樣，引用它會回錯。要給 Gemini 模型用，請在請求裡直接內嵌 `inline_data`。

## 在媒體任務中使用檔案

媒體任務不能使用 `/v1/files` 上傳的檔案。`id` 不是 `asset://` 引用，媒體端點無法用 `id` 取檔，`GET /v1/files/{id}` 回傳的也是檔案內容，不是供應商能抓取的 URL。

把 `an_<ulid>` 或 `https://api.atptoken.ai/v1/files/{id}` 放進 `image_url.url`，都會回 `400 The parameter content[1].image_url specified in the request is not valid`。請改傳下列其中一種：

| 輸入 | 適用端點 | 取得方式 |
| --- | --- | --- |
| 公開 `https://` URL | 圖像與影片端點 | 把檔案放在供應商免驗證就能抓取的位置。 |
| `asset://` URI | 部分影片模型（例如 Seedance；`seedance-2-0-fast` 不收） | 用公開 URL 透過素材 API 登記，見[影片生成](https://atptoken.ai/zh-tw/docs/media-video.md)。 |
| `data:` URI | 圖像與影片端點，僅限圖片 | 把圖片編碼成 base64，見[圖像生成](https://atptoken.ai/zh-tw/docs/media-image.md)或[影片生成](https://atptoken.ai/zh-tw/docs/media-video.md)。影片模型回 `invalid_parameters` 時，改用公開網址。 |

## 錯誤

上傳被拒時回 `502`，訊息以 `no provider accepted this file:` 開頭，後面帶供應商自己的狀態和訊息（最多三種不同原因），例如 `files_api not supported in your workspace.`、`'purpose' must be one of ['file-extract', 'batch']`。讀取被拒時，你拿到的是供應商自己的狀態碼和訊息，以 `upstream refused to return this file:` 開頭，所以分得出是「檔案不在」還是「不支援讀取」。

- 400 — 上傳時：缺少 file part、file part 沒帶 Content-Type，或這個專案的模型都不支援檔案上傳（訊息會說明）。讀取時：這個檔案上傳時用的 `purpose` 不能被讀回。
- 404 — 讀取時：檔案 ID 已過期、不存在，或屬於其他組織（三者回同一個答案）。在 chat 或 messages 請求中：這個模型不能用這個 `id`，請把檔案直接放進請求。
- 413 — 上傳時：檔案超過 20 MB。
- 500 — 上傳時：讀不到上傳的檔案內容等內部錯誤。
- 502 — 上傳時：供應商拒絕這次上傳，原因見訊息。讀取時：無法連線。
- 503 — 沒有供應商能完成這個請求。請稍後重試。

## 限制

- **保留時間：** `id` 的效期是 1 小時，到期時間見回應的 `expires_at`。Gateway 不留存檔案內容，過期後沒有備份，請重新上傳。
- **大小：** 每個檔案上限 20 MB，圖片、文件、音訊都一樣。
- **音訊格式：** `audio/wav, audio/mpeg, audio/mp4, audio/flac, audio/ogg, audio/webm, audio/opus, audio/aac, audio/x-m4a, audio/pcm`。
- **GPT 模型：** 無法使用 `id`，請改用 base64 的 `file_data`。
- **Gemini 模型：** 無法使用 `id`，請改用 `inline_data` 內嵌檔案。

## 下一步

- [影片生成](https://atptoken.ai/zh-tw/docs/media-video.md) — 把公開 URL 或素材 URI 當首幀或參考圖傳入。
- [圖像生成](https://atptoken.ai/zh-tw/docs/media-image.md) — 把公開 URL 當編輯類模型的輸入圖。
- [/v1/messages](https://atptoken.ai/zh-tw/docs/messages.md) — 送出引用已上傳檔案的請求。
- [/v1/chat/completions](https://atptoken.ai/zh-tw/docs/chat.md) — 把圖片和 PDF 傳給 GPT 模型。
