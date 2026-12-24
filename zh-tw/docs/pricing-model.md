# 價格

> Source: https://atptoken.ai/zh-tw/docs/pricing-model/

帳單以用量計費。文字模型的計算基準是 **input + output tokens**；其他種類的模型各按自己的單位計費（見下表）。每個模型有自己的費率；確切的單模型計價由 Gateway 的 pricing table 在 request time 決定，不是靠這一頁的靜態表。一把金鑰能呼叫哪些模型，由其專案（project）範圍決定。

## 各種模型怎麼計費

| 模型種類 | 計費單位 | 細節 |
| --- | --- | --- |
| 文字（chat、messages、Gemini） | input tokens + output tokens | [Chat](https://atptoken.ai/zh-tw/docs/chat/) |
| 向量（Embedding） | 只按 input tokens，沒有 output 計量 | [向量](https://atptoken.ai/zh-tw/docs/embeddings/) |
| 決策（TypeSafe） | 只按 input tokens，沒有 output 計量 | [/typesafe/v1/systemone](https://atptoken.ai/zh-tw/docs/decision/) |
| 圖像 | 每張成功交付的圖片，依尺寸階層（`1K` / `2K` / `4K`）計價 | [圖像生成](https://atptoken.ai/zh-tw/docs/media-image/) |
| 影片 | 影片 tokens，任務結束後按實際用量結算；有來源影片時，輸入秒數也計費 | [影片生成](https://atptoken.ai/zh-tw/docs/media-video/) |
| 語音（text-to-speech） | 按輸入文字的字元數 | [語音生成 (TTS)](https://atptoken.ai/zh-tw/docs/media-audio/) |
| 提示詞 | 每個成功的任務收一次固定金額 | [提示詞生成](https://atptoken.ai/zh-tw/docs/prompt/) |

- **失敗的工作不計費。** 失敗的圖像、影片或提示詞任務不計費；提示詞任務過期或被取消，也不計費。
- **建立任務時只檢查餘額。** 專案餘額用完時，圖像、影片、語音與提示詞任務會被拒絕並回 `402`；費用在任務結束後才結算。
- **專案沒開放的模型回 `403`，不計費。** 一把金鑰能呼叫哪些模型，由其專案範圍決定。

## 月費與存取層級

沒有月費。模型陣容與存取層級請見 [價格頁](https://atptoken.ai/zh-tw/pricing/)。

## 試算一次請求

用現行價格試算一次影片、文字、圖像或向量請求：

**計費試算**

影片：video tokens ≈ 寬 × 高 × 秒數 × 24 ÷ 1024；費用 ≈ video tokens × 該解析度檔每 1M video tokens 的 USD 費率。像素以 16:9 計。實際輸出可能比要求略長（例如要求 5 秒、輸出 5.04 秒），所以結果是約略值。

| 模型 | 解析度 | Video tokens（5 秒） | USD / 1M | USD（5 秒） |
| --- | --- | --- | --- | --- |
| `seedance-2-0` | 480p | ≈ 48,038 | 7 | ≈ 0.3363 |
| `seedance-2-0` | 720p | ≈ 108,000 | 7 | ≈ 0.7560 |
| `seedance-2-0` | 1080p | ≈ 243,000 | 7.7 | ≈ 1.8711 |
| `seedance-2-0` | 4k | ≈ 972,000 | 4 | ≈ 3.8880 |
| `seedance-2-0-fast` | 480p | ≈ 48,038 | 5.6 | ≈ 0.2690 |
| `seedance-2-0-fast` | 720p | ≈ 108,000 | 5.6 | ≈ 0.6048 |
| `kling-v3-standard` | 720P | ≈ 108,000 | 3.888889 | ≈ 0.4200 |
| `kling-v3-standard-i2v` | 720P | ≈ 108,000 | 3.888889 | ≈ 0.4200 |
| `kling-v3-pro` | 1080P | ≈ 243,000 | 2.304527 | ≈ 0.5600 |
| `kling-v3-pro-i2v` | 1080P | ≈ 243,000 | 2.304527 | ≈ 0.5600 |
| `kling-o3-standard` | 720P | ≈ 108,000 | 3.888889 | ≈ 0.4200 |
| `kling-o3-standard-i2v` | 720P | ≈ 108,000 | 3.888889 | ≈ 0.4200 |
| `kling-o3-standard-reference` | 720P | ≈ 108,000 | 3.888889 | ≈ 0.4200 |
| `kling-o3-standard-reference-7` | 720P | ≈ 108,000 | 3.888889 | ≈ 0.4200 |
| `kling-o3-pro` | 1080P | ≈ 243,000 | 2.304527 | ≈ 0.5600 |
| `kling-o3-pro-i2v` | 1080P | ≈ 243,000 | 2.304527 | ≈ 0.5600 |
| `kling-o3-pro-reference` | 1080P | ≈ 243,000 | 2.304527 | ≈ 0.5600 |
| `kling-o3-pro-reference-7` | 1080P | ≈ 243,000 | 2.304527 | ≈ 0.5600 |
| `kling-o3-standard-v2v` | 720P | ≈ 108,000 | 5.833333 | ≈ 0.6300 |
| `kling-o3-standard-video-edit` | 720P | ≈ 108,000 | 5.833333 | ≈ 0.6300 |
| `kling-o3-pro-v2v` | 1080P | ≈ 243,000 | 3.45679 | ≈ 0.8400 |
| `kling-o3-pro-video-edit` | 1080P | ≈ 243,000 | 3.45679 | ≈ 0.8400 |
| `wan-2-7-t2v` | 720P | ≈ 108,000 | 4.62963 | ≈ 0.5000 |
| `wan-2-7-t2v` | 1080P | ≈ 243,000 | 3.08642 | ≈ 0.7500 |
| `wan-2-7-i2v` | 720P | ≈ 108,000 | 4.62963 | ≈ 0.5000 |
| `wan-2-7-i2v` | 1080P | ≈ 243,000 | 3.08642 | ≈ 0.7500 |
| `wan-3-0-video` | 720P | ≈ 108,000 | 4.62963 | ≈ 0.5000 |
| `wan-3-0-video` | 1080P | ≈ 243,000 | 4.11523 | ≈ 1.0000 |
| `wan-3-0-video-pro` | 1080P | ≈ 243,000 | 3.7037 | ≈ 0.9000 |
| `wan-3-0-video-pro` | 2K | ≈ 432,000 | 2.31481 | ≈ 1.0000 |
| `happyhorse-1.1-t2v` | 720P | ≈ 108,000 | 6.481481 | ≈ 0.7000 |
| `happyhorse-1.1-t2v` | 1080P | ≈ 243,000 | 3.703704 | ≈ 0.9000 |
| `happyhorse-1.1-i2v` | 720P | ≈ 108,000 | 6.481481 | ≈ 0.7000 |
| `happyhorse-1.1-i2v` | 1080P | ≈ 243,000 | 3.703704 | ≈ 0.9000 |
| `happyhorse-1.1-r2v` | 720P | ≈ 108,000 | 6.481481 | ≈ 0.7000 |
| `happyhorse-1.1-r2v` | 1080P | ≈ 243,000 | 3.703704 | ≈ 0.9000 |
| `happyhorse-1.0-video-edit` | 720P | ≈ 108,000 | 6.481481 | ≈ 0.7000 |
| `happyhorse-1.0-video-edit` | 1080P | ≈ 243,000 | 4.938272 | ≈ 1.2000 |
| `seedance-2-5` | 480p | ≈ 48,038 | 11.77 | ≈ 0.5654 |
| `seedance-2-5` | 720p | ≈ 108,000 | 11.77 | ≈ 1.2712 |
| `seedance-2-5` | 1080p | ≈ 243,000 | 12.87 | ≈ 3.1274 |

文字：費用 ＝ 輸入 tokens × 輸入費率 ＋ 快取讀取 tokens × 快取讀取費率 ＋ 輸出 tokens × 輸出費率（USD / 1M tokens）。
1 點數 ＝ USD 0.01。

| 模型 | 輸入 (USD / 1M) | 快取讀取 (USD / 1M) | 輸出 (USD / 1M) |
| --- | --- | --- | --- |
| `gpt-5.4-pro` | 30 | — | 180 |
| `claude-fable-5` | 10 | 1 | 50 |
| `claude-opus-5-5` | 4 | 0.2 | 20 |
| `claude-fable-5-1` | 10 | 0.25 | 50 |
| `claude-haiku-5-5` (級距 ≤100K) | 0.1 | 0.01 | 0.5 |
| `claude-haiku-5-5` (級距 >100K) | 0.5 | 0.05 | 2.5 |
| `claude-opus-5` | 5 | 0.5 | 25 |
| `gpt-6-astra` | 10 | 1 | 50 |
| `gpt-6-sol` | 2 | 0.2 | 10 |
| `gpt-6-luna` | 0.1 | 0.01 | 0.5 |
| `gpt-6.1-sol` | 2 | 0.1 | 10 |
| `gpt-6.1-terra` | 1 | 0.05 | 5 |
| `gpt-5.6-sol` | 4 | 0.4 | 20 |
| `gpt-5.5` | 5 | — | 30 |
| `claude-opus-4-8` | 5 | 0.5 | 25 |
| `claude-opus-4-7` | 5 | 0.5 | 25 |
| `claude-opus-4-6` | 5 | 0.5 | 25 |
| `claude-sonnet-5-5` | 2 | 0.1 | 10 |
| `claude-sonnet-5` | 2 | 0.2 | 10 |
| `gpt-5.6-terra` | 2 | 0.2 | 12 |
| `claude-sonnet-4-6` | 3 | 0.3 | 15 |
| `gpt-5.4` | 2.5 | — | 15 |
| `gemini-3-1-pro-preview` | 2 | — | 12 |
| `gemini-3-5-flash` | 1.5 | — | 9 |
| `qwen-3-6-max` | 1.29 | — | 7.71 |
| `qwen-3-8-max` | 2 | 0.25 | 6 |
| `qwen-3-7-max` | 2.5 | 0.5 | 7.5 |
| `qwen-3-7-plus` (級距 ≤256K) | 0.4 | 0.08 | 1.6 |
| `qwen-3-7-plus` (級距 >256K) | 1.2 | 0.24 | 4.8 |
| `qwen-3-7-flash` (級距 ≤32K) | 0.03 | 0.006 | 0.13 |
| `qwen-3-7-flash` (級距 32K–256K) | 0.1 | 0.02 | 0.4 |
| `qwen-3-7-flash` (級距 >256K) | 0.2 | 0.04 | 0.8 |
| `qwen-3-6-plus` (級距 ≤256K) | 0.276 | — | 1.651 |
| `qwen-3-6-plus` (級距 >256K) | 1.101 | — | 6.602 |
| `qwen-3-6-flash` (級距 ≤256K) | 0.165 | — | 0.99 |
| `qwen-3-6-flash` (級距 >256K) | 0.66 | — | 3.961 |
| `qwen-plus-character` | 0.115 | 0.023 | 0.287 |
| `gpt-5.6-luna` | 0.2 | 0.02 | 1.2 |
| `claude-haiku-4-5` | 1 | 0.1 | 5 |
| `glm-5-1` | 1.54 | — | 4.84 |
| `kimi-k2.6` | 0.95 | — | 4 |
| `glm-5-2` | 1.4 | 0.28 | 4.4 |
| `kimi-k2.7-code` | 0.95 | 0.19 | 4 |
| `kimi-k3` | 3 | 0.3 | 15 |
| `deepseek-v4-pro` | 2.4 | 0.2 | 4.8 |
| `glm-5` | 1 | — | 3.2 |
| `gemini-3-flash-preview` | 0.5 | — | 3 |
| `deepseek-v4-flash` | 0.2 | 0.04 | 0.4 |
| `deepseek-v3-2` | 0.57 | 0.114 | 1.71 |
| `gemini-3-5-flash-lite` | 0.3 | 0.03 | 2.5 |
| `gemini-3-6-flash` | 1.5 | — | 7.5 |
| `gemini-4-neon` | 3 | 0.15 | 15 |
| `gemini-4-carbon` | 4 | 0.2 | 20 |
| `gemini-4-hydrogen` | 1.5 | 0.075 | 7.5 |
| `gemini-4-argon` | 4 | 0.2 | 20 |
| `deepseek-v4-1-flash` | 0.3 | 0.006 | 1.2 |
| `glm-5-3-flash` | 0.15 | 0.03 | 0.5 |
| `minimax-m3` (級距 ≤512K) | 0.3 | 0.06 | 1.2 |
| `minimax-m3` (級距 >512K) | 0.6 | 0.12 | 2.4 |
| `minimax-m3-1-flash` | 0.15 | 0.015 | 0.6 |
| `qwen-3-8-flash` | 0.15 | 0.15 | 0.47 |

## 下一步

- [點數如何運作](https://atptoken.ai/zh-tw/docs/credits/) — 一點值多少，以及點數怎麼流到專案。
- [儲值與錢包](https://atptoken.ai/zh-tw/docs/topup/) — 購買點數，查看儲值方案。
- [追蹤消耗](https://atptoken.ai/zh-tw/docs/spend/) — 依模型、金鑰與層級看點數花去哪裡。
