# 影片生成

> Source: https://atptoken.ai/zh-tw/docs/media-video/

`POST /omni/media/v1/contents/generations/tasks`

影片生成是**非同步**的，沒有同步版本：先建立任務（回 `202` 和 task id），輪詢到終態（任務結束），再從簽章 URL 下載影片。base URL 與 `atp-` 金鑰都和圖像生成相同。**請求的寫法由模型決定**：同一個端點，不同模型收不同的欄位名，連大小寫都可能不同，不要拿一個模型的寫法去套另一個。

**每一個影片任務**

1. 建立任務 — `POST …/contents/generations/tasks` — 回 `202` + `cgt_…`
2. 輪詢到終態 — `GET …/contents/generations/tasks/{id}` — 四個終態都要跳出
3. 下載 `content.video_url` — 簽章 URL — 24 小時內有效
   - succeeded
   - failed：原因在 `error`
   - 超過 24 小時：仍是 `succeeded`，但 `video_url` 為 `null`、`expired: true`

- **`succeeded` 不保證拿得到檔案。** 超過 24 小時後狀態仍是 `succeeded`，但 `content.video_url` 變成 `null`，另有 `expired: true`，只能重建任務。要留存就下載，不要把網址存進資料庫當永久連結。
- **沒有 webhook，必須輪詢。** 送 `callback_url` 不會報錯，但也不會用到。
- 專案餘額耗盡時，建立任務會回 `402 insufficient_quota`。

## 選模型

不確定就用 `seedance-2-0`。先看模型屬於哪一系列：**請求外層由系列決定**。

| 系列 | 模型 | 文字與素材放哪 |
| --- | --- | --- |
| Seedance | `seedance-2-0`、`seedance-2-0-fast`、`seedance-2-0-mini`、`seedance-2-5` | `content[]`，見 [Seedance](https://atptoken.ai/zh-tw/docs/seedance-2-0.md) |
| Kling | `kling-o3-*`、`kling-v3-*` | `content[]`；`-v2v`、`-video-edit` 例外，放 `input` |
| Wan 2.7、HappyHorse | `wan-2-7-t2v, wan-2-7-i2v, wan-2-7-video, happyhorse-1.1-t2v`／`-i2v`／`-r2v` | `content[]` |
| HappyHorse 影片編輯 | `happyhorse-1.0-video-edit` | 另一個端點，放 `input.media[]` |
| MiniMax | `minimax-h3` | `content[]` |
| Wan 3.0、spicy | `wan-3-0-video`、`wan-3-0-video-pro`、`wan-3-0-video-prime`、`wan-2-2-i2v-spicy`、`wan-2-7-i2v-spicy` | **扁平**：`prompt` 與素材放頂層 |
| Wan 3.0 Standard／Prime、HappyWan 1.0、Wan 2.x Vivid | `wan3.0-stand*`、`wan3.0-prime*`、`happywan1.0*`、`hh-1.1-i2v` 與 Wan 2.x 的 payload id | `input.payload`，見 [Wan 與 HappyHorse](https://atptoken.ai/zh-tw/docs/wan.md) |

> **先確認這把金鑰能用哪些模型**
>
> 完整清單是 `GET https://api.atptoken.ai/v1/project/models`：這個專案能用的每一個模型，文字、圖像、影片都有。`GET /v1/models` 只列 OpenAI 格式的對話模型，影片模型不在裡面。
>
> 清單上有的模型，也可能暫時沒有供應商提供服務。專案沒有權限的模型，建立任務時會回 `403`，不收費。

**專案要有這個影片模型的權限才能用。** 收到 `403 permission_denied` 就是專案沒有權限，跟金鑰和餘額無關：換一個模型，或請管理者授權。

## 建立任務

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "seedance-2-0",
    "content": [
      { "type": "text", "text": "a red fox running through snow, cinematic" },
      { "type": "image_url", "image_url": { "url": "https://example.com/first.jpg" }, "role": "first_frame" }
    ],
    "resolution": "720p",
    "ratio": "adaptive",
    "duration": 5
  }'
# → 202 { "id": "cgt_..." }
```

`seedance-2-0` 帶首幀時，`ratio: "adaptive"` 會讓影片維持那張圖的比例；指定 `16:9` 這類固定比例，畫面會被重新構圖。其他系列的 `ratio` 規則不同。

必填只有 `model` 和 `content`（扁平系列是 `model` 和 `prompt`）。下表是端點接受的所有欄位；某個模型實際吃哪些，看該模型的段落。

| 欄位 | 型別 | 說明 |
|---|---|---|
| model | string · 必填 | 模型 ID |
| content | array · 必填 | 文字與素材區塊（見下方） |
| resolution | string | `480p` `720p` `1080p` `4k` `768P` `2K`；部分模型只吃大寫 |
| ratio | string | `16:9 9:16 4:3 3:4 1:1 21:9 adaptive`（別名 `aspect_ratio`，但有模型會拒絕這個別名） |
| duration | integer | 秒數（與 `frames` 擇一） |
| frames | integer | 影格數（`duration` 的替代） |
| generate_audio | boolean | 生成音軌（別名 `add_audio`）；有模型的欄位叫 `audio` 或 `sound` |
| return_last_frame | boolean | 結果多帶 `content.last_frame_url` |
| seed | integer | |
| camera_fixed | boolean | |
| watermark | boolean | 有模型會拒絕 |

`callback_url`、`service_tier`、`safety_identifier`、`execution_expires_after` 送了不會報錯，但會直接丟掉，不影響輸出。

**`content[]` 區塊**：每個區塊是 `{ "type": "text" | "image_url" | "video_url" | "audio_url", ... }`。

- 只有文字 → 文生影片；含圖片 → 圖生影片。
- 網址放在 `image_url: { "url": "…" }`（影片用 `video_url`、音訊用 `audio_url`）。區塊**沒有頂層 `url`**，放錯會回 `400 missing content[1].image_url`。
- `role` 為 `first_frame`、`last_frame`、`reference_image`、`reference_video`、`reference_audio`。

**冪等**：帶 `Idempotency-Key`（或 `X-Idempotency-Key`、`X-Thankyou-Task-Id`），同一把 key 重送會回原本的 task id，不會重複建立、不會重複計費。影片、圖像、語音各用各的 key：同一把 key 先用在圖像再用在影片，會回 `409`。

### 欄位寫錯不會報錯

`content[]` 系列**不檢查欄位名**。拼錯的欄位、或這個模型不吃的欄位，一樣回 `202`，只是沒有效果。Kling、Seedance 沒宣告的頂層欄位會原樣轉給模型（例如 `negative_prompt`）；放進 `input: {…}` 的欄位也會轉送，而且同名時 `input` 裡的優先。

要確認參數有沒有生效，看輪詢結果裡的 `resolved_params`（模型實際採用的參數）；`params_raw` 是 gateway 實際送出的內容。`resolved_params` 也包含模型自己填的預設值，所以要比對**值**是不是你送的，不是只看欄位在不在。

扁平系列相反：多餘的欄位會被拒絕，回 `400 Extra inputs are not permitted`。

## 素材怎麼傳

`content[].image_url.url`（或 `video_url.url`、`audio_url.url`）可以放：

| 形式 | 說明 |
| --- | --- |
| 公開 `https://…` URL | 最簡單。模型要能免登入直接抓得到。 |
| base64 data URI | `data:image/jpeg;base64,…`。圖片在自己電腦裡時用這個，做法見下方。 |
| 素材 API 回傳的 `asset://…`（`AssetUri`） | 原樣放進來。部分模型要求這種方式，見下方。 |

**`/v1/files` 的檔案不能當素材。** 它回的 `an_…` 是 chat 用的檔案 id，放進 `image_url.url` 會回 `400 The parameter content[1].image_url specified in the request is not valid`；放 `https://api.atptoken.ai/v1/files/{id}` 也是 `400`。

請把檔案放到公開 `https://` URL，或登記成素材。圖片還可以轉成 data URI，直接放進請求。

圖像端點不支援 `asset://` 引用，收到時會在生成階段回 `provider_error / generation_failed`。

### 用自己電腦裡的圖片

讀取檔案，轉成 base64，再把 data URI 放進 `image_url.url`：

```python
import base64

with open("first.jpg", "rb") as f:
    encoded = base64.b64encode(f.read()).decode()

content = [
    {"type": "text", "text": "a red fox running through snow, cinematic"},
    {
        "type": "image_url",
        "image_url": {"url": f"data:image/jpeg;base64,{encoded}"},
        "role": "first_frame",
    },
]
```

類型要和檔案一致：JPG 用 `image/jpeg`，PNG 用 `image/png`。不能放 `./first.jpg` 這種檔案路徑，伺服器讀不到你的電腦。

如果模型回 `invalid_parameters`，請改用公開網址。

### 登記素材

登記素材本身也要一個公開網址，所以沒有公開網址時，這個方法幫不上忙。它只是部分模型要求的另一種引用方式。

**把素材登記成 asset**

1. 建立素材群組 — `POST /omni/media/v1/asset-groups` — body：`Name`、`Description`、`model`（建議帶）
2. 登記素材 — `POST /omni/media/v1/assets` — body：`group_id`、`url`、`asset_type`、`name`
3. 輪詢到就緒 — `POST /omni/media/v1/assets/get` — body：`asset_id`；回傳 `AssetUri`
4. 建立影片任務 — `POST …/contents/generations/tasks` — `AssetUri` 放在 `content[].image_url.url`

```json
{ "type": "image_url", "image_url": { "url": "asset://…" }, "role": "reference_image" }
```

這幾步最常出錯的地方：

- **順序不能跳。** 沒有 `group_id` 不能登記。素材還沒就緒就建任務，回 `400`（`reason: asset_not_ready`）；素材建立失敗，回 `400`（`reason: asset_failed`）。所以第三步的輪詢不能省。
- **`asset_type` 一定要寫**，值是 `Image`、`Video`、`Audio`。不寫的話，影片可能被登記成圖片，而且不會報錯。
- **建群組時帶 `model`。** 帶了才保證這個群組之後能給那個模型用。
- **群組有配額（約 50 個）。** 重複使用群組，不要一個素材開一個。
- **`name` 最多 64 個字元。** 超過時登記照樣回 200，輪詢才看到失敗（`InvalidParameter.Name`），拿它建任務會得到 `ATP_ASSET_FAILED`。縮短名字即可。
- **同一個任務不能混用不同來源的素材**，會回 `400`。
- 狀態變成 `Completed` 或 `Active`（依供應商而定）才算就緒。

**部分模型的登記要排隊。** 每個群組每 20 秒只建立一筆，所以會立刻回一個 `asset-q-…` 的 id（`AssetUri` 是 `asset://asset-q-…`）、狀態 `Processing`，並用 `Retry-After` 給出預估秒數。輪詢到 `Completed` 再拿去建任務。不同群組各自排隊。

群組一清掉，裡面的素材也跟著失效，這個 id 就查不到了。群組會在影片完成後回收，閒置超過一天的也會每天清掉。

`seedance-2-0-fast` 不接受素材，回 `422 this asset's upstream does not serve the requested model`，請直接傳公開網址。各 Seedance 模型的支援情況見 [Seedance](https://atptoken.ai/zh-tw/docs/seedance-2-0.md)。

### 真人照片

真人照片用公開網址送出時，可能被拒，回 `400 may contain real person`。被擋時，把同一張圖登記成素材，改傳 `AssetUri`，**不需要做身分驗證**。`seedance-2-0-fast` 不能用素材，所以真人照片不要用它。

只有你的產品要求身分驗證時，才走下面的驗證流程：

**真人素材身分驗證（選用）**

1. 開始驗證 — `POST /omni/media/v1/validate-session` — 回 `h5_link` + `session_ref`；不計費
2. 使用者完成驗證 — 把 `h5_link` 給使用者 — 完成後你拿到 `byted_token`
3. 取得群組 — `POST /omni/media/v1/validate-result` — body：`session_ref`、`byted_token`；回 `group_id`
4. 登記素材並建任務 — `POST /omni/media/v1/assets` → `assets/get` → 建立任務 — 用上一步的 `group_id`

身分驗證流程會自己給群組，**不要再去開新群組**。要查群組，用 `GET /omni/media/v1/asset-groups/{id}`（回 `group_type`）。

## 輪詢與下載

```bash
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks/cgt_... \
  -H "Authorization: Bearer atp-..."
# → { "status": "succeeded", "content": { "video_url": "https://media-prod.atptoken.ai/v/...mp4?exp=...&sig=..." } }
```

| 狀態 | 終態 | 意思 |
| --- | --- | --- |
| `queued` | | 排隊中，繼續輪詢 |
| `running` | | 生成中，繼續輪詢 |
| `succeeded` | ✓ | 有結果；仍要檢查 `video_url` 是不是 `null` |
| `failed` | ✓ | 失敗，原因在 `error: { code, message }` |
| `expired` | ✓ | 結果已不在 |
| `cancelled` | ✓ | 已取消 |

只等 `succeeded` 的迴圈碰到 `failed` 會永遠轉下去，四個終態都要跳出。影片通常要等上幾分鐘。

| 方法 | 路徑 | 動作 |
| --- | --- | --- |
| POST | /omni/media/v1/contents/generations/tasks | 建立 |
| GET | /omni/media/v1/contents/generations/tasks/{id} | 輪詢；查不到或不是你的回 `404` |
| GET | /omni/media/v1/contents/generations/tasks | 列出本專案的任務 |
| DELETE | /omni/media/v1/contents/generations/tasks/{id} | `queued` → 取消；終態 → 刪紀錄；`running` → `409` |

要最後一幀：建立時送 `return_last_frame: true`，結果在 `content.last_frame_url`。

## Python 範例

建立任務、輪詢到終態，再把影片存下來：

```python
import os, time, uuid, requests

BASE = "https://api.atptoken.ai/omni/media/v1"
HEADERS = {
    "Authorization": f"Bearer {os.environ['ATP_API_KEY']}",
    "Content-Type": "application/json",
}

key = str(uuid.uuid4())  # one key per task; reuse it only to resend this request
resp = requests.post(
    f"{BASE}/contents/generations/tasks",
    headers={**HEADERS, "Idempotency-Key": key},
    json={
        "model": "seedance-2-0",
        "content": [
            {"type": "text", "text": "a red fox running through snow, cinematic"},
        ],
        "resolution": "480p",
        "ratio": "16:9",
        "duration": 4,
    },
    timeout=60,
)
resp.raise_for_status()
task_id = resp.json()["id"]

while True:
    task = requests.get(
        f"{BASE}/contents/generations/tasks/{task_id}", headers=HEADERS, timeout=60
    ).json()
    if task["status"] in ("succeeded", "failed", "cancelled", "expired"):
        break
    time.sleep(5)

if task["status"] != "succeeded":
    raise RuntimeError(task.get("error"))

url = task["content"]["video_url"]
if url is None:  # signed URL expired after 24h (expired: true)
    raise RuntimeError("result expired; generate again")
video = requests.get(url, timeout=300).content  # signed URL, 24h TTL
with open("result.mp4", "wb") as f:
    f.write(video)
```

想從圖片開始，就把 `content` 換成前面「用自己電腦裡的圖片」那一段，並把 `ratio` 設成 `adaptive`。

## 各模型的請求格式

Seedance 有[自己的頁面](https://atptoken.ai/zh-tw/docs/seedance-2-0.md)。其他家族也各有頁面：[Kling](https://atptoken.ai/zh-tw/docs/kling.md)、[Wan 與 HappyHorse](https://atptoken.ai/zh-tw/docs/wan.md)（含 Wan 3.0、spicy 與 `input.payload` 一組）、[MiniMax H3](https://atptoken.ai/zh-tw/docs/minimax-h3.md)。

## 計費

任務進入終態後才結算，依**實際**用量扣款：

```text
video_tokens = (in_dur + out_dur) × W × H × fps ÷ 1024
```

`in_dur` 是輸入影片秒數、`out_dur` 是輸出秒數、`W × H` 是輸出的寬高。有些模型會自己回報用量，這時以回報的為準。輪詢結果的 `usage` 是 token 用量，影片的 input 永遠是 0。有些模型不套用這個公式，而是每秒固定價格，例如 `minimax-h3`。費率見[價格頁](https://atptoken.ai/zh-tw/pricing/)。

- **建立時只做簡單的預留**：餘額還是正的就能建立；餘額耗盡（`credit − inflight ≤ 0`）才回 `402`。
- 結算時餘額不足會扣成負值，**下一個請求會被擋住**。
- 要不要授權只決定誰能用，不影響計價；不用授權的模型照樣計費。
- 建立時就被拒的請求不會產生任務，也不收費。任務失敗不計費。
- 帶輸入影片的模型（例如 `-r2v`、`-video-edit`）**輸入秒數一併計費**：以 5 秒來源影片產出 5 秒成品，計 10 秒。

## 錯誤

**遇到 4xx 要看錯誤訊息，不要只看狀態碼。** 模型自己的 4xx 會原樣轉給你，通常直接寫出欄位名與合法值。回報問題時帶上回應的 `x-request-id`。

- 400 — 請求格式錯：缺 `model` 或 prompt、混用不同來源的素材、`asset_not_ready`、`asset_failed`。照錯誤訊息修正。
- 401 — `token_revoked`：金鑰無效，或**根本沒送金鑰**。先確認 header 有送出。
- 402 — `insufficient_quota`：專案餘額耗盡。不是暫時性限流，**不要重試**，儲值後再送。
- 403 — `permission_denied`：專案沒有這個模型的權限。換模型或請管理者授權。
- 404 — 建立時回 `upstream returned 404`：模型暫時無法服務，換模型或稍後再試。輪詢時回 404：任務不存在或不是你的。
- 409 — 建立時有兩種原因。同一把 `Idempotency-Key` 的請求還在處理：稍等一下，用**同一把** key 重送。這把 key 已經屬於另一個任務：換一把新的。刪除時：任務正在 `running`，不能取消；或費用還在結算（`this task is still being settled`），稍後再試。
- 422 — 請求外層或素材角色不是這個模型要的；或素材不能給這個模型用；或模型沒有可用容量。
- 429 — 限流。等一段時間再重試。
- 502 — 建立失敗。可以重試（這把 key 會釋放，可以再用）。
- 503 — 建立時：任務排不進佇列，或 `balance_check_unavailable`（**讀不到餘額，不是餘額不足**；沒有扣款），依 `Retry-After` 重試。取消時：沒有取消成功，任務照常計費，請再取消一次。

常見訊息（都在建立時就被拒，不建立任務、不收費）：

| 訊息 | 原因 | 怎麼辦 |
| --- | --- | --- |
| `422 The parameter combination is not supported.` | 外層或素材角色不對，最常見是 Kling `-v2v`／`-video-edit` 把影片放進 `content[]` | 照該模型的範例寫 |
| `422 this asset's upstream does not serve the requested model` | 素材不能給這個模型用（例如 `seedance-2-0-fast`） | 改傳公開網址 |
| `400 may contain real person` | 公開網址的圖含真人 | 登記成素材，傳 `AssetUri` |
| `400 The parameter content[1].image_url specified in the request is not valid` | `url` 不是可下載的網址，例如 `/v1/files` 的 `an_…` | 放公開網址或 `AssetUri` |
| `400 missing content[1].image_url` | 網址放在區塊頂層 | 放進 `image_url: { "url": … }` |
| `400 Extra inputs are not permitted` | 扁平模型收到不認得的欄位 | 用該模型自己的欄位名 |
| `400 invalid params, watermark is invalid (2013)` | 這個模型不收 `watermark` | 拿掉 `watermark` |

任務本身失敗時，狀態是 `failed`，原因在 `error`。

## 下一步

- [Seedance](https://atptoken.ai/zh-tw/docs/seedance-2-0.md) — Seedance 2.0 與 2.5 的模型選擇、素材組合、參數與範例。
- [/v1/files](https://atptoken.ai/zh-tw/docs/files.md) — 上傳給 chat 與 messages 請求使用的檔案。媒體任務無法使用。
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — 每個狀態碼代表什麼、先檢查什麼。
