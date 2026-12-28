# 媒體模型：圖像、影片、語音怎麼呼叫、怎麼計費

> Source: https://atptoken.ai/zh-tw/docs/media/

除了文字模型，ATP Token 還有**圖像、影片、語音（text-to-speech）、嵌入（embedding）、決策（TypeSafe）與提示詞**模型。它們與文字模型共用同一套帳號、點數與專案（project）控管，但每種模態有自己的計費單位，不是輸入與輸出 token。模型與定價見[價格頁](https://atptoken.ai/zh-tw/pricing/)。

> **Preview 狀態**
>
> 媒體生成以預覽版（Preview）陸續開放。價格頁上標示 **Preview** 的模型已上線，按價格頁的價格計費，但開放過程中仍可能調整。團隊想搶先大量使用的話，[告訴我們你的使用情境](https://atptoken.ai/zh-tw/enterprise-plan/)。

## 先確認能用哪些模型

用你的金鑰呼叫 `GET https://api.atptoken.ai/v1/project/models`，這是專案能用的完整清單，文字、圖像、影片、語音、嵌入、決策、提示詞模型都在裡面。`GET /v1/models` 只列 OpenAI 格式的對話模型，媒體模型不在上面。專案沒有權限的模型，建立任務時會回 `403`，不收費。

## 圖像、影片、語音都是非同步的

三種媒體都沒有同步版本，流程一樣：建立任務 → 輪詢到終態 → 在簽章 URL 過期前下載。**只有拿結果的欄位不同：**

| 類型 | 端點 | 任務 ID | 結果欄位 |
| --- | --- | --- | --- |
| 影片 | `/omni/media/v1/contents/generations/tasks` | `cgt_…` | `content.video_url` |
| 圖像 | `/omni/media/v1/images/generations/tasks` | `img_…` | `data[].url`（陣列） |
| 語音 | `/omni/media/v1/audio/generations/tasks` | `aud_…` | `audio_url`（頂層） |

- 狀態都是 `queued`、`running`、`succeeded`、`failed`、`expired`、`cancelled`，後四個是終態。
- **簽章 URL 24 小時後失效。** 之後狀態仍是 `succeeded`，但網址變成 `null`、另有 `expired: true`。
- 沒有 webhook，`callback_url` 不會被使用，必須輪詢。
- `Idempotency-Key` 每種媒體各用各的；同一把 key 用在兩種媒體會回 `409`。

## 影片

影片模型包含 Seedance（`seedance-2-0`、`-fast`、`-mini`、`seedance-2-5`）、Kling、Wan、HappyHorse、HappyWan 與 MiniMax 系列。不同系列的請求格式不一樣，完整清單與寫法見[影片生成](https://atptoken.ai/zh-tw/docs/media-video.md)。各模型費率見[價格頁](https://atptoken.ai/zh-tw/pricing/)。

大多數影片模型按**影片 token** 計費，任務結束後依實際用量結算。價格頁上的每秒價格就是由此換算的：

```text
video_tokens = (in_dur + out_dur) × W × H × fps ÷ 1024
cost = video_tokens × per-1M rate for the resolution tier
```

`in_dur` 是輸入影片秒數、`out_dur` 是輸出秒數、`W × H` 是輸出寬高。模型自己回報用量時，以回報的為準。有些模型則是每秒固定價格，例如 `minimax-h3`。

**輸出影片的每秒價格 · 720p、16:9**

| 項目 | USD / s |
|---|---:|
| seedance-2-0-fast | $0.121 |
| seedance-2-0 | $0.15 |
| seedance-2-5 | $0.2542 |
| kling-o3-standard | $0.084 |
| wan-3-0-video | $0.1 |
| happyhorse-1.1-t2v | $0.14 |

不帶參考影片。Kling 是無聲影片的價格。

送出任務前，先留意這幾點：

- **按影片 token 計費的模型，長寬比可能影響價格。** 費用按輸出影片實際的寬 × 高計算。
- **時長交給模型決定時，按實際秒數計費**，不是按請求上的數字。
- **參考影片也要計費。** 它的秒數會算進總量；Seedance 系列還會改用「帶影片輸入」的費率。
- **可用解析度依模型而定**，見[影片生成](https://atptoken.ai/zh-tw/docs/media-video.md)各系列的說明；費率見[價格頁](https://atptoken.ai/zh-tw/pricing/)。
- **餘額耗盡時建立任務回 `402`。** 結算時餘額不足會扣成負值，下一個請求會被擋住。
- **任務失敗不計費。**

Seedance 的參數與範例見 [Seedance](https://atptoken.ai/zh-tw/docs/seedance-2-0.md)。

## 圖像

文生圖也是非同步任務：建立任務後輪詢，結果在 `data[].url`。大多數模型按**張數**計費，單價依尺寸檔位（1K、2K、4K）而定；`gpt-image-2` 與 `gpt-image-2-edit` 按 token 計費。價格見[價格頁](https://atptoken.ai/zh-tw/pricing/)，也可以在[價格與計費方式](https://atptoken.ai/zh-tw/docs/pricing-model.md)試算一次請求。

## 語音（text-to-speech）

TTS 是非同步任務，結果在 `audio_url`。按輸入文字的**字元數**計費，不是 token。價格見[價格頁](https://atptoken.ai/zh-tw/pricing/)，也可以在[價格與計費方式](https://atptoken.ai/zh-tw/docs/pricing-model.md)試算一次請求。

## 決策（TypeSafe）

決策只要一次同步呼叫（`POST /typesafe/v1/systemone`）：送一段文字和指定型別的問題，回傳答案與機率。只按**輸入 token** 計費，輸出不收費。請求格式與模型見 [/typesafe/v1/systemone](https://atptoken.ai/zh-tw/docs/decision.md)；官方 SDK 見 [TypeSafe SDK](https://atptoken.ai/zh-tw/docs/sdk-typesafe.md)。

## 提示詞生成

提示詞生成把一段簡短的場景描述轉成可以餵給圖像或影片模型的 prompt。它和上面的媒體端點一樣是非同步任務：在 `/omni/media/v1/prompts/generations/tasks` 建立（任務 id `prm_…`）、輪詢，結果在 `generated_prompt`。**每個成功交付的任務計一次呼叫**；失敗的任務不計費。範例模型：`zimage-1.0-pro-prompt`、`berry-0.2-pro-prompt`。詳見[提示詞生成](https://atptoken.ai/zh-tw/docs/prompt.md)。

## 嵌入

嵌入模型只要一次同步呼叫（`POST /v1/embeddings`），只按**輸入 token** 計費，輸出不收費。費率見[價格頁](https://atptoken.ai/zh-tw/pricing/)；請求格式與模型見 [/v1/embeddings](https://atptoken.ai/zh-tw/docs/embeddings.md)。

## 下一步

- [Seedance](https://atptoken.ai/zh-tw/docs/seedance-2-0.md) — Seedance 的參數、範例與限制。
- [影片生成](https://atptoken.ai/zh-tw/docs/media-video.md) — 建立影片任務並輪詢結果。
- [圖像生成](https://atptoken.ai/zh-tw/docs/media-image.md) — 用 prompt 生成圖片。
- [語音生成 (TTS)](https://atptoken.ai/zh-tw/docs/media-audio.md) — 把文字轉成語音。
- [/typesafe/v1/systemone](https://atptoken.ai/zh-tw/docs/decision.md) — 送指定型別的問題，拿回答案與機率。
- [提示詞生成](https://atptoken.ai/zh-tw/docs/prompt.md) — 把場景描述轉成生成用的 prompt。
