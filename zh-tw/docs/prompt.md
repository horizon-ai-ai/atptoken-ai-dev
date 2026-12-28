# 提示詞生成

> Source: https://atptoken.ai/zh-tw/docs/prompt/

`POST /omni/media/v1/prompts/generations/tasks`

提示詞生成把一小段場景或動作的描述，變成可以交給圖像或影片模型的提示詞。它是**非同步**的：先建立任務（回 `202` 與 `prm_…` 任務 ID），輪詢到任務結束（進入終態），再讀取 `generated_prompt`。結果只有文字，不會產生檔案。

- 專案餘額 ≤ 0 時，請求會被拒絕並回 `402 insufficient_quota`。
- 產生的文字直接存在任務裡，沒有簽章 URL，也沒有下載期限。
- 請求內容會原樣轉給模型，只替換 `model`。

> **先確認這把金鑰能用哪些模型**
>
> 用同一把金鑰呼叫 `GET /v1/project/models`。不在專案允許清單上的模型，建立任務會回 `403`，不收費。

## 建立任務

```bash
curl https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "zimage-1.0-pro-prompt",
    "input": { "payload": { "text": "A cat playing in a sunny garden." } }
  }'
# → 202 { "id": "prm_..." }
```

回 `202` 代表**提示詞還沒產生**。你拿到的是任務 ID，不是文字。

| 欄位 | 型別 | 說明 |
|---|---|---|
| model | string · 必填 | 專案清單上的提示詞模型 ID。 |
| input.payload.text | string · 必填 | 要描述的場景或動作。 |
| input.payload.image | string | 首幀圖片網址，只有需要它的模型才填。必須是公開的 HTTPS 連結，本機檔案與需要登入的連結無法讀取。 |

有些提示詞模型只讀 `text`，有些還要求 `image`。少送了模型要求的欄位，任務就會失敗，`error` 會指出是哪個欄位。

### 模型

| 模型 | 輸入 | 說明 |
|---|---|---|
| `zimage-1.0-pro-prompt` | `text` | 只需要文字。 |
| `berry-0.2-pro-prompt` | `text` + `image` | `image` 必填：公開的 HTTPS 首幀圖片網址。 |

模型名稱以專案清單上顯示的為準。需要圖片的模型範例：

```bash
curl https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "berry-0.2-pro-prompt",
    "input": { "payload": {
      "text": "She turns and waves.",
      "image": "https://example.com/first-frame.png"
    } }
  }'
```

**冪等：** 網路失敗後重試建立任務時，沿用同一把 `Idempotency-Key`；真正不同的任務用新的 key。圖像、影片、語音與提示詞任務各用各的 key。

## 輪詢到終態

每 2–5 秒輪詢一次。任務一建立就看得到：

```bash
curl https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks/prm_... \
  -H "Authorization: Bearer $ATP_API_KEY"
# → { "id": "prm_...", "status": "succeeded",
#     "generated_prompt": "A cinematic landscape at sunrise." }
```

```Python
import os
import time
import requests

base = "https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks"
headers = {"Authorization": f"Bearer {os.environ['ATP_API_KEY']}"}

task = requests.post(
    base,
    headers=headers,
    json={
        "model": "zimage-1.0-pro-prompt",
        "input": {"payload": {"text": "A cat playing in a sunny garden."}},
    },
).json()

while True:
    r = requests.get(f"{base}/{task['id']}", headers=headers).json()
    if r["status"] in ("succeeded", "failed", "expired", "cancelled"):
        break
    time.sleep(3)

print(r.get("generated_prompt") or r.get("error"))
```

```Node.js
const base = "https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks";
const headers = {
  Authorization: `Bearer ${process.env.ATP_API_KEY}`,
  "Content-Type": "application/json",
};

const task = await (
  await fetch(base, {
    method: "POST",
    headers,
    body: JSON.stringify({
      model: "zimage-1.0-pro-prompt",
      input: { payload: { text: "A cat playing in a sunny garden." } },
    }),
  })
).json();

let r;
do {
  await new Promise((resolve) => setTimeout(resolve, 3000));
  r = await (await fetch(`${base}/${task.id}`, { headers })).json();
} while (["queued", "running"].includes(r.status));

console.log(r.generated_prompt ?? r.error);
```

一共六種狀態，其中四種是終態：

| 狀態 | 終態 | 意義 |
| --- | --- | --- |
| `queued` | 否 | 排隊中，繼續輪詢 |
| `running` | 否 | 生成中，繼續輪詢 |
| `succeeded` | 是 | 文字在 `generated_prompt` |
| `failed` | 是 | 失敗，原因在 `error` |
| `expired` | 是 | 任務在完成前就超過時限 |
| `cancelled` | 是 | 已取消 |

- **四種終態都要跳出迴圈。** 只等 `succeeded` 的迴圈，遇到 `failed` 永遠不會結束。
- `failed` 的任務帶有 `error` 物件，內含 `code` 與 `message`。
- `generated_prompt` 只會出現在 `succeeded`。

| 方法 | 路徑 | 動作 |
| --- | --- | --- |
| POST | /omni/media/v1/prompts/generations/tasks | 建立 |
| GET | /omni/media/v1/prompts/generations/tasks/{id} | 輪詢；找不到或不屬於你的專案回 `404` |
| GET | /omni/media/v1/prompts/generations/tasks | 列出這個專案的任務 |
| DELETE | /omni/media/v1/prompts/generations/tasks/{id} | `queued` 會被取消；`running` 回 `409`，無法取消 |

## 計費

提示詞任務每次呼叫收一筆固定金額，而且只在成功時收。失敗、逾時或取消的任務不收費，輪詢也不收費。費率請看[價格與計費方式](https://atptoken.ai/zh-tw/docs/pricing-model.md)。

## 錯誤

請讀 4xx 的訊息，不要只看狀態碼。模型自己的 4xx 會原樣轉出，訊息通常會指出欄位與合法值。

- 400 — 缺少 `model`，或 `input.payload.text` 沒帶或留空。
- 401 — 沒帶 API 金鑰，或金鑰無效。
- 402 — `insufficient_quota`：專案餘額已用完。請先儲值，不要重試。
- 403 — 模型不在你專案的允許清單上。不收費。
- 404 — 輪詢時：任務不存在，或不屬於你的專案。
- 409 — 建立時：這個 `Idempotency-Key` 已經用在另一個媒體端點的任務上。取消時：任務正在 `running`，或費用還在結算，稍後再試。
- 422 — 在你的專案裡，這個模型不能當提示詞模型用。請檢查模型名稱與專案的存取權限。
- 503 — 建立時：任務無法排入佇列，可以重試。取消時：沒有取消成功，任務照常計費，請再取消一次。

## 下一步

- [圖像生成](https://atptoken.ai/zh-tw/docs/media-image.md) — 圖像模型使用相同的任務流程。
- [影片生成](https://atptoken.ai/zh-tw/docs/media-video.md) — 把產生的提示詞交給影片模型。
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — 每個狀態碼的意義與先檢查什麼。
