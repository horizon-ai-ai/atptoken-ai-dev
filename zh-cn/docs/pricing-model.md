# 价格

> Source: https://atptoken.ai/zh-cn/docs/pricing-model/

账单以用量计费。文字模型的计算基准是 **input + output tokens**；其他种类的模型各按自己的单位计费（见下表）。每个模型有自己的费率；确切的单模型计价由 Gateway 的 pricing table 在 request time 决定，不是靠这一页的静态表。一把密钥能呼叫哪些模型，由其项目（project）范围决定。

## 各种模型怎么计费

| 模型种类 | 计费单位 | 细节 |
| --- | --- | --- |
| 文字（chat、messages、Gemini） | input tokens + output tokens | [Chat](https://atptoken.ai/zh-cn/docs/chat/) |
| 向量（Embedding） | 只按 input tokens，没有 output 计量 | [向量](https://atptoken.ai/zh-cn/docs/embeddings/) |
| 决策（TypeSafe） | 只按 input tokens，没有 output 计量 | [/typesafe/v1/systemone](https://atptoken.ai/zh-cn/docs/decision/) |
| 图像 | 每张成功交付的图片，按尺寸阶层（`1K` / `2K` / `4K`）计价 | [图像生成](https://atptoken.ai/zh-cn/docs/media-image/) |
| 影片 | 影片 tokens，任务结束后按实际用量结算；有来源影片时，输入秒数也计费 | [影片生成](https://atptoken.ai/zh-cn/docs/media-video/) |
| 语音（text-to-speech） | 按输入文字的字符数 | [语音生成 (TTS)](https://atptoken.ai/zh-cn/docs/media-audio/) |
| 提示词 | 每个成功的任务收一次固定金额 | [提示词生成](https://atptoken.ai/zh-cn/docs/prompt/) |

- **失败的工作不计费。** 失败的图像、影片或提示词任务不计费；提示词任务过期或被取消，也不计费。
- **创建任务时只检查余额。** 项目余额用完时，图像、影片、语音与提示词任务会被拒绝并回 `402`；费用在任务结束后才结算。
- **项目没开放的模型回 `403`，不计费。** 一把密钥能调用哪些模型，由其项目范围决定。

## 月费与存取层级

没有月费。模型阵容与存取层级请见 [价格页](https://atptoken.ai/zh-cn/pricing/)。

## 试算一次请求

用现行价格试算一次影片、文字、图像或向量请求：

**计费试算**

视频：video tokens ≈ 宽 × 高 × 秒数 × 24 ÷ 1024；费用 ≈ video tokens × 该分辨率档每 1M video tokens 的 USD 费率。像素按 16:9 计。实际输出可能比请求略长（例如请求 5 秒、输出 5.04 秒），所以结果是近似值。

| 模型 | 分辨率 | Video tokens（5 秒） | USD / 1M | USD（5 秒） |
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

文本：费用 = 输入 tokens × 输入费率 + 缓存读取 tokens × 缓存读取费率 + 输出 tokens × 输出费率（USD / 1M tokens）。
1 点数 = USD 0.01。

| 模型 | 输入 (USD / 1M) | 缓存读取 (USD / 1M) | 输出 (USD / 1M) |
| --- | --- | --- | --- |
| `gpt-5.4-pro` | 30 | — | 180 |
| `claude-fable-5` | 10 | 1 | 50 |
| `claude-opus-5-5` | 4 | 0.2 | 20 |
| `claude-fable-5-1` | 10 | 0.25 | 50 |
| `claude-haiku-5-5` (档位 ≤100K) | 0.1 | 0.01 | 0.5 |
| `claude-haiku-5-5` (档位 >100K) | 0.5 | 0.05 | 2.5 |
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
| `qwen-3-7-plus` (档位 ≤256K) | 0.4 | 0.08 | 1.6 |
| `qwen-3-7-plus` (档位 >256K) | 1.2 | 0.24 | 4.8 |
| `qwen-3-7-flash` (档位 ≤32K) | 0.03 | 0.006 | 0.13 |
| `qwen-3-7-flash` (档位 32K–256K) | 0.1 | 0.02 | 0.4 |
| `qwen-3-7-flash` (档位 >256K) | 0.2 | 0.04 | 0.8 |
| `qwen-3-6-plus` (档位 ≤256K) | 0.276 | — | 1.651 |
| `qwen-3-6-plus` (档位 >256K) | 1.101 | — | 6.602 |
| `qwen-3-6-flash` (档位 ≤256K) | 0.165 | — | 0.99 |
| `qwen-3-6-flash` (档位 >256K) | 0.66 | — | 3.961 |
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
| `minimax-m3` (档位 ≤512K) | 0.3 | 0.06 | 1.2 |
| `minimax-m3` (档位 >512K) | 0.6 | 0.12 | 2.4 |
| `minimax-m3-1-flash` | 0.15 | 0.015 | 0.6 |
| `qwen-3-8-flash` | 0.15 | 0.15 | 0.47 |

## 下一步

- [点数如何运作](https://atptoken.ai/zh-cn/docs/credits/) — 一点值多少，以及点数怎么流到项目。
- [充值与钱包](https://atptoken.ai/zh-cn/docs/topup/) — 购买点数，查看充值方案。
- [追踪消耗](https://atptoken.ai/zh-cn/docs/spend/) — 依模型、密钥与层级看点数花去哪里。
