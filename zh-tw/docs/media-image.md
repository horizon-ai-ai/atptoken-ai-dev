# 圖像生成

> Source: https://atptoken.ai/zh-tw/docs/media-image/

`POST /omni/media/v1/images/generations/tasks`

圖像生成是**非同步**的，沒有同步版本。流程是三步：建立任務（回 `202` + `img_…` 任務 id）→ 輪詢到終態 → 在 24 小時內下載 `data[].url`。把 client 指向媒體 base URL `https://api.atptoken.ai/omni/media/v1`，用專案（project）的 `atp-` 金鑰驗證。流程與影片生成一致。

- **輸出是簽章 URL（`https://media-<env>.atptoken.ai/v/...`），效期 24 小時**，不會內嵌 base64。要留存就下載，不要把 URL 當永久連結存起來。
- 專案餘額 ≤ 0 時，請求會以 `402 insufficient_quota` 拒絕。
- 送 `callback_url` 不會報錯，但**不會有 webhook**，一定要輪詢。

> **先確認這把金鑰能用哪些模型**
>
> 完整清單是 `GET https://api.atptoken.ai/v1/project/models`：列出這個專案能用的所有模型，文字、圖像、影片、語音都有。`GET /v1/models` 只列 OpenAI 格式的對話模型，**圖像模型不在裡面**。專案沒有權限的模型，建立任務時會回 `403`，不收費。

## 建立任務

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{ "model": "nano-banana-pro", "prompt": "an isometric paper-craft city at golden hour", "aspect_ratio": "16:9", "image_size": "2K" }'
# → 202 { "id": "img_..." }
```

回 `202` 時**圖還沒生出來**，拿到的是任務 id。不確定用哪個模型，就先用 `nano-banana-pro`。

| 欄位 | 型別 | 說明 |
|---|---|---|
| model | string · 必填 | 圖像模型名稱，例如 `nano-banana-pro`、`qwen-image-3.0`、`nano-banana-2` |
| prompt | string | 提示詞，大多數模型必填。只靠影像輸入的模型（例如帶 `face_image` 的 `face-swap`）可以不帶。prompt 和輸入圖都沒有時回 `400` |
| 其他欄位 | 依模型而定 | 除了 `model`，其餘欄位都**原名原值轉發**給模型。各模型的欄位見下一節 |

> **填錯的欄位不會報錯，只會被忽略**
>
> 模型不認得的欄位會**直接忽略，不會報錯**：請求照樣回 `202`、照樣生出一張圖，只是不是你要的那張。最常見的三個：
>
> - `size: "1024x1024"` 送給 `nano-banana*`：被忽略。要用 `image_size` + `aspect_ratio`。
> - `size` 放在頂層送給 `qwen-image-3.0`：被忽略。它只讀 `parameters.size`。
> - `n: 4` 送給 `nano-banana*`：被忽略。要用 `num_images`。
>
> 要確認參數有沒有生效，請比對輸出，不要只看狀態碼。反過來，模型**認得但不接受**的值會回 4xx，訊息會寫出欄位名與合法值，照著改就好。

**冪等：** 網路失敗重試建立時，沿用同一把 `Idempotency-Key`；真正的新任務用新的 key。圖像、影片、語音各用各的 key：同一把 key 先用在影片、再用在圖像，會回 `409`。

## 各模型的參數

各模型家族的參數，以及改圖時輸入圖要放在哪裡，見[圖像模型](https://atptoken.ai/zh-tw/docs/image-models.md)。

## 輪詢到任務結束

每 3–8 秒輪詢一次。任務一建立就查得到：

```bash
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks/img_... \
  -H "Authorization: Bearer atp-..."
# → { "status": "succeeded", "data": [ { "url": "https://media-prod.atptoken.ai/v/image/...png?exp=...&sig=..." } ], "usage": { "prompt_tokens": 37, "completion_tokens": 7024, "total_tokens": 7061 } }
```

狀態只有六個，其中四個是終態：

| 狀態 | 終態 | 意思 |
| --- | --- | --- |
| `queued` | 否 | 排隊中，繼續輪詢 |
| `running` | 否 | 正在生成，繼續輪詢 |
| `succeeded` | 是 | 有結果，在 `data[].url` |
| `failed` | 是 | 失敗，原因在 `error` |
| `expired` | 是 | 結果已經不在了 |
| `cancelled` | 是 | 被取消 |

- **四個終態都要跳出迴圈。** 只等 `succeeded` 的迴圈遇到 `failed` 會永遠轉下去。
- **`succeeded` 不保證拿得到檔案。** 超過 24 小時後，狀態仍是 `succeeded`，但 `data[].url` 變成 `null`，另外多一個 `expired: true`。

  確認是 `succeeded` 之後，還要檢查 URL 是不是 `null`。要重拿只能重新生成。
- `data` 是陣列，一次生多張時每張一個 URL，要全部就走完整個陣列。
- `usage` 回報 token 用量；`meters` 說明這次任務實際依什麼計費（按張計價的模型沒有 token，看 `meters`）。
- `failed` 任務帶 `error` 物件（`code`、`message`；若失敗帶有 HTTP 狀態碼，另有 `upstream_status`）。
- **參數值的錯誤可能在輪詢時才出現。** `nano-banana` 系列、`gpt-image-2`、`qwen-image` 系列在建立時只檢查請求格式，參數值不合法會在輪詢時變成 `failed`，例如 qwen-image 尺寸超界會是 `{"code":"upstream_400","upstream_status":400,"message":"Image area must be between …"}`。`kling-*` 系列則在建立當下就回錯誤，狀態碼原樣轉給你。
- **`data[].url` 的副檔名不能當格式依據**：結尾寫 `.png` 的 URL 實際內容可能是 JPEG。若格式會影響後續處理（例如把結果再上傳、或做轉檔），請用檔頭（magic number）判斷，不要相信檔名。

| 方法 | 路徑 | 動作 |
| --- | --- | --- |
| POST | /omni/media/v1/images/generations/tasks | 建立 |
| GET | /omni/media/v1/images/generations/tasks/{id} | 輪詢；查不到或不屬於你的專案回 `404` |
| GET | /omni/media/v1/images/generations/tasks | 列出這個專案的任務 |
| DELETE | /omni/media/v1/images/generations/tasks/{id} | `queued` 會取消；已結束的任務會刪除紀錄；`running` 回 `409`，不能取消 |

## Python 範例

最小的建立＋輪詢流程：

```python
import os, time, uuid, requests

BASE = "https://api.atptoken.ai/omni/media/v1"
HEADERS = {
    "Authorization": f"Bearer {os.environ['ATP_API_KEY']}",
    "Content-Type": "application/json",
}

key = str(uuid.uuid4())  # one key per task; reuse it only to resend this request
resp = requests.post(
    f"{BASE}/images/generations/tasks",
    headers={**HEADERS, "Idempotency-Key": key},
    json={
        "model": "nano-banana-pro",
        "prompt": "a watercolor cat",
        "aspect_ratio": "1:1",
        "image_size": "1K",
        "output_format": "png",
    },
    timeout=60,
)
resp.raise_for_status()
task_id = resp.json()["id"]

while True:
    task = requests.get(
        f"{BASE}/images/generations/tasks/{task_id}", headers=HEADERS, timeout=60
    ).json()
    if task["status"] in ("succeeded", "failed", "cancelled", "expired"):
        break
    time.sleep(5)

if task["status"] != "succeeded":
    raise RuntimeError(task.get("error"))

for i, item in enumerate(task["data"]):
    if item.get("url") is None:  # signed URL expired after 24h (expired: true)
        raise RuntimeError("result expired; generate again")
    image = requests.get(item["url"], timeout=120).content  # signed URL, 24h TTL
    with open(f"result_{i}.png", "wb") as f:
        f.write(image)
```

## 按張計費怎麼判尺寸檔位

計費檔位依模型而定：

- **`nano-banana-pro`、`nano-banana-2`**：檔位就是你送的 `image_size`（`1K`／`2K`／`4K`）。
- **`qwen-image-3.0` 系列**：檔位由 `parameters.size` 決定（1k／2k／4k），`n` 每張都計費。
- **其他按張計費的模型**：看**我們實際交付的圖片**，依**最長邊**判定檔位：

| 最長邊 | 檔位 |
| --- | --- |
| ≤ 1024 px | `1K` |
| ≤ 2048 px | `2K` |
| 更大 | `4K` |

估算成本前有兩點要知道：

- **模型的預設輸出可能比你以為的寬。** 例如 1408×768 的結果（約 1.1 百萬像素）最長邊是 1408，因此依 `2K` 檔計費，即使它的總像素更接近 1K 圖。
- **部分模型會忽略請求中的 `size`**，一律回傳原生解析度。若檔位會影響你的成本，請讀取回傳圖片的實際尺寸，不要假設請求一定被採用。

只有實際交付的圖片才計費，生成失敗或上傳未完成的不收費。若某模型多個檔位同價（Nano Banana、Nano Banana Pro），檔位就不影響你付的金額。價格見[價格與計費方式](https://atptoken.ai/zh-tw/docs/pricing-model.md)。

## 錯誤

遇到 4xx 要看錯誤訊息，不要只看狀態碼：模型自己的 4xx 會原樣轉給你，通常已經寫出欄位名與合法值。回報問題時附上回應的 `x-request-id`。

- 400 — 缺 `model`，或 prompt 與輸入圖都沒有。照錯誤訊息修正。
- 401 — `token_revoked`：金鑰無效，**完全沒送金鑰也會回這個錯誤**。先確認 header 有送出去。
- 402 — 兩種來源：專案餘額耗盡（`insufficient_quota`，不是暫時性限流，**不要重試**，儲值後再送）；或模型自己回的 402，原樣轉回。
- 403 — `permission_denied`：這個模型要授權才能用，你的專案不在允許清單上。不是金鑰也不是餘額問題；換模型或請管理者授權。不收費。
- 404 — 輪詢時：任務不存在或不屬於此專案。
- 409 — 建立時：這把 `Idempotency-Key` 已用在另一個媒體端點的任務上，請換一把。取消時：任務正在 `running`，不能取消；或費用還在結算，稍後再試。
- 422 — 這個模型沒有可用容量（換模型）；或模型自己回的 `validation_error`，會寫出欄位名與合法值。
- 429 — 模型限流。回應的 `retryable` 會告訴你能不能重試；可以的話，等一段時間再重試。
- 500 — 模型自己回的 5xx，原樣轉給你。
- 502 — 沒有收到模型的回應（逾時、連線失敗、無法解析）。可重試。
- 503 — 建立時：任務排不進佇列，或 `balance_check_unavailable`（**餘額讀取失敗，不是餘額不足**，請求沒有開始、沒有扣款），兩種都可重試。取消時：沒有取消成功，任務照常計費，請再取消一次。

## 下一步

- [/v1/files](https://atptoken.ai/zh-tw/docs/files.md) — 上傳給 chat 與 messages 請求使用的檔案。媒體任務無法使用。
- [影片生成](https://atptoken.ai/zh-tw/docs/media-video.md) — 影片模型用的是同一套任務流程。
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — 每個狀態碼代表什麼、先檢查什麼。
