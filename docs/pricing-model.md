# Pricing

> Source: https://atptoken.ai/docs/pricing-model/

You pay for what you use. Text models are billed by **input + output tokens**, and every other type of model has its own unit (see the table below). Each model has its own rate, which the Gateway looks up when the request runs. See the [pricing page](https://atptoken.ai/pricing/) for current prices. Which models a key can call is set on its project.

## Billing unit by model type

| Model type | Billing unit | Details |
| --- | --- | --- |
| Text (chat, messages, Gemini) | Input tokens + output tokens | [Chat](https://atptoken.ai/docs/chat.md) |
| Embedding | Input tokens only; no output charge | [Embeddings](https://atptoken.ai/docs/embeddings.md) |
| Decision (TypeSafe) | Input tokens only; no output charge | [/typesafe/v1/systemone](https://atptoken.ai/docs/decision.md) |
| Image | Per delivered image, priced by size tier (`1K` / `2K` / `4K`); `gpt-image-2` and `gpt-image-2-edit` are billed by token | [Image generation](https://atptoken.ai/docs/media-image.md) |
| Video | Video tokens on most models, or a fixed price per second on others; charged on actual usage when the task finishes. If you send a source video, its seconds are billed too | [Video generation](https://atptoken.ai/docs/media-video.md) |
| Audio (text-to-speech) | Per character of input text | [Speech generation (TTS)](https://atptoken.ai/docs/media-audio.md) |
| Prompt | One fixed amount per successful task | [Prompt generation](https://atptoken.ai/docs/prompt.md) |

- **Cached text input can have its own price.** Some text models list separate prices for cache reads and cache writes. A cache write can cost more than normal input. Open the model from the [model catalog](https://atptoken.ai/models/) to see both.
- **Failed work is not billed.** A failed image, video or prompt task is not billed; a prompt task that expires or is cancelled is not billed either.
- **Creating a task only checks the balance.** If the project has no balance left, image, video, audio, and prompt tasks are refused with `402`. The charge is settled after the task finishes.
- **A model your project does not allow returns `403` and is not billed.** A key's project decides which models it can call.

## Monthly fee and access tiers

There is no monthly fee. See the [pricing page](https://atptoken.ai/pricing/) for the model lineup and access tiers.

## Estimate a request

Estimate a video, text, image or embedding request from current prices:

**Billing calculator**

Video: video tokens ≈ width × height × seconds × 24 ÷ 1024; cost ≈ video tokens × the resolution tier's USD per 1M video tokens. Pixels assume 16:9. Output can run slightly longer than requested (e.g. 5.04 s for a 5 s request), so results are approximate.

| Model | Resolution | Video tokens (5 s) | USD / 1M | USD (5 s) |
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
| `wan-3-0-stand` | 480P | ≈ 48,038 | 4.996097 | ≈ 0.2400 |
| `wan-3-0-stand` | 720P | ≈ 108,000 | 4.996097 | ≈ 0.5396 |
| `wan-3-0-stand` | 1080P | ≈ 243,000 | 3.950617 | ≈ 0.9600 |
| `wan-3-0-stand-480p-sr` | 720P | ≈ 108,000 | 2.666667 | ≈ 0.2880 |
| `wan-3-0-stand-480p-sr` | 1080P | ≈ 243,000 | 1.382716 | ≈ 0.3360 |
| `wan-3-0-stand-480p-sr` | 2K | ≈ 432,000 | 0.833333 | ≈ 0.3600 |
| `wan-3-0-stand-480p-sr` | 4K | ≈ 972,000 | 0.833333 | ≈ 0.8100 |
| `wan-3-0-stand-720p-sr` | 1080P | ≈ 243,000 | 2.37037 | ≈ 0.5760 |
| `wan-3-0-stand-720p-sr` | 2K | ≈ 432,000 | 1.444444 | ≈ 0.6240 |
| `wan-3-0-stand-720p-sr` | 4K | ≈ 972,000 | 1.444444 | ≈ 1.4040 |
| `wan-3-0-stand-1080p-sr` | 2K | ≈ 432,000 | 2.555556 | ≈ 1.1040 |
| `wan-3-0-stand-1080p-sr` | 4K | ≈ 972,000 | 2.555556 | ≈ 2.4840 |
| `wan-3-0-prime` | 480P | ≈ 48,038 | 6.794692 | ≈ 0.3264 |
| `wan-3-0-prime` | 720P | ≈ 108,000 | 6.794692 | ≈ 0.7338 |
| `wan-3-0-prime` | 1080P | ≈ 243,000 | 5.530864 | ≈ 1.3440 |
| `wan-3-0-prime-480p-sr` | 720P | ≈ 108,000 | 3.333333 | ≈ 0.3600 |
| `wan-3-0-prime-480p-sr` | 1080P | ≈ 243,000 | 1.679012 | ≈ 0.4080 |
| `wan-3-0-prime-480p-sr` | 2K | ≈ 432,000 | 1.111111 | ≈ 0.4800 |
| `wan-3-0-prime-480p-sr` | 4K | ≈ 972,000 | 1.111111 | ≈ 1.0800 |
| `wan-3-0-prime-720p-sr` | 1080P | ≈ 243,000 | 2.765432 | ≈ 0.6720 |
| `wan-3-0-prime-720p-sr` | 2K | ≈ 432,000 | 1.666667 | ≈ 0.7200 |
| `wan-3-0-prime-720p-sr` | 4K | ≈ 972,000 | 1.666667 | ≈ 1.6200 |
| `wan-3-0-prime-1080p-sr` | 2K | ≈ 432,000 | 3.111111 | ≈ 1.3440 |
| `wan-3-0-prime-1080p-sr` | 4K | ≈ 972,000 | 3.111111 | ≈ 3.0240 |
| `happywan-1.0` | 480P | ≈ 48,038 | 5.295863 | ≈ 0.2544 |
| `happywan-1.0` | 720P | ≈ 108,000 | 5.295863 | ≈ 0.5720 |
| `happywan-1.0` | 1080P | ≈ 243,000 | 4.187654 | ≈ 1.0176 |
| `happywan-1.0-480p-sr` | 720P | ≈ 108,000 | 2.666667 | ≈ 0.2880 |
| `happywan-1.0-480p-sr` | 1080P | ≈ 243,000 | 1.382716 | ≈ 0.3360 |
| `happywan-1.0-480p-sr` | 2K | ≈ 432,000 | 0.833333 | ≈ 0.3600 |
| `happywan-1.0-480p-sr` | 4K | ≈ 972,000 | 0.833333 | ≈ 0.8100 |
| `happywan-1.0-720p-sr` | 1080P | ≈ 243,000 | 2.37037 | ≈ 0.5760 |
| `happywan-1.0-720p-sr` | 2K | ≈ 432,000 | 1.444444 | ≈ 0.6240 |
| `happywan-1.0-720p-sr` | 4K | ≈ 972,000 | 1.444444 | ≈ 1.4040 |
| `happywan-1.0-1080p-sr` | 2K | ≈ 432,000 | 2.555556 | ≈ 1.1040 |
| `happywan-1.0-1080p-sr` | 4K | ≈ 972,000 | 2.555556 | ≈ 2.4840 |
| `happywan-1.0-prime` | 480P | ≈ 48,038 | 7.194379 | ≈ 0.3456 |
| `happywan-1.0-prime` | 720P | ≈ 108,000 | 7.194379 | ≈ 0.7770 |
| `happywan-1.0-prime` | 1080P | ≈ 243,000 | 5.846914 | ≈ 1.4208 |
| `happywan-1.0-prime-480p-sr` | 720P | ≈ 108,000 | 3.333333 | ≈ 0.3600 |
| `happywan-1.0-prime-480p-sr` | 1080P | ≈ 243,000 | 1.679012 | ≈ 0.4080 |
| `happywan-1.0-prime-480p-sr` | 2K | ≈ 432,000 | 1.111111 | ≈ 0.4800 |
| `happywan-1.0-prime-480p-sr` | 4K | ≈ 972,000 | 1.111111 | ≈ 1.0800 |
| `happywan-1.0-prime-720p-sr` | 1080P | ≈ 243,000 | 2.765432 | ≈ 0.6720 |
| `happywan-1.0-prime-720p-sr` | 2K | ≈ 432,000 | 1.666667 | ≈ 0.7200 |
| `happywan-1.0-prime-720p-sr` | 4K | ≈ 972,000 | 1.666667 | ≈ 1.6200 |
| `happywan-1.0-prime-1080p-sr` | 2K | ≈ 432,000 | 3.111111 | ≈ 1.3440 |
| `happywan-1.0-prime-1080p-sr` | 4K | ≈ 972,000 | 3.111111 | ≈ 3.0240 |
| `wan-2-2-vivid` | 480P | ≈ 48,038 | 1.998439 | ≈ 0.0960 |
| `wan-2-2-vivid` | 720P | ≈ 108,000 | 1.998439 | ≈ 0.2158 |
| `wan-2-2-i2v-lora` | 480P | ≈ 48,038 | 1.998439 | ≈ 0.0960 |
| `wan-2-2-i2v-lora` | 720P | ≈ 108,000 | 1.998439 | ≈ 0.2158 |
| `wan-2-7-vivid` | 720P | ≈ 108,000 | 5.777778 | ≈ 0.6240 |
| `wan-2-7-vivid` | 1080P | ≈ 243,000 | 3.950617 | ≈ 0.9600 |
| `wan-2-5-i2v-preview` | 480P | ≈ 48,038 | 4.996097 | ≈ 0.2400 |
| `wan-2-5-i2v-preview` | 720P | ≈ 108,000 | 4.996097 | ≈ 0.5396 |
| `wan-2-5-i2v-preview` | 1080P | ≈ 243,000 | 2.962963 | ≈ 0.7200 |
| `wan-2-6-i2v-flash` | 720P | ≈ 108,000 | 2.222222 | ≈ 0.2400 |
| `wan-2-6-i2v-flash` | 1080P | ≈ 243,000 | 1.481481 | ≈ 0.3600 |
| `wan-2-7-r2v` | 720P | ≈ 108,000 | 4.444444 | ≈ 0.4800 |
| `wan-2-7-r2v` | 1080P | ≈ 243,000 | 2.962963 | ≈ 0.7200 |
| `wan-2-7-video-edit` | 720P | ≈ 108,000 | 4.444444 | ≈ 0.4800 |
| `wan-2-7-video-edit` | 1080P | ≈ 243,000 | 2.962963 | ≈ 0.7200 |

Text: cost = input tokens × input rate + cache-read tokens × cache-read rate + output tokens × output rate (USD per 1M tokens).
1 credit = USD 0.01.

| Model | Input (USD / 1M) | Cache read (USD / 1M) | Output (USD / 1M) |
| --- | --- | --- | --- |
| `gpt-5.4-pro` | 30 | — | 180 |
| `claude-fable-5` | 10 | 1 | 50 |
| `claude-opus-5-6` | 4 | 0.2 | 20 |
| `claude-opus-5-5` | 4 | 0.2 | 20 |
| `claude-fable-5-1` | 10 | 0.25 | 50 |
| `claude-haiku-5-5` (tier ≤100K) | 0.1 | 0.01 | 0.5 |
| `claude-haiku-5-5` (tier >100K) | 0.5 | 0.05 | 2.5 |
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
| `claude-sonnet-5-6` | 2 | 0.1 | 10 |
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
| `qwen-3-7-plus` (tier ≤256K) | 0.4 | 0.08 | 1.6 |
| `qwen-3-7-plus` (tier >256K) | 1.2 | 0.24 | 4.8 |
| `qwen-3-7-flash` (tier ≤32K) | 0.03 | 0.006 | 0.13 |
| `qwen-3-7-flash` (tier 32K–256K) | 0.1 | 0.02 | 0.4 |
| `qwen-3-7-flash` (tier >256K) | 0.2 | 0.04 | 0.8 |
| `qwen-3-6-plus` (tier ≤256K) | 0.276 | — | 1.651 |
| `qwen-3-6-plus` (tier >256K) | 1.101 | — | 6.602 |
| `qwen-3-6-flash` (tier ≤256K) | 0.165 | — | 0.99 |
| `qwen-3-6-flash` (tier >256K) | 0.66 | — | 3.961 |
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
| `glm-5-3` | 1.4 | 0.26 | 4.4 |
| `glm-5-4` | 1.4 | 0.26 | 4.4 |
| `kimi-k3-1-pro` | 2 | 0.2 | 10 |
| `deepseek-v4-1-flash-1214` | 0.3 | 0.006 | 1.2 |
| `ergo-1-0` | 1 | 0.03 | 3 |
| `minimax-m3` (tier ≤512K) | 0.3 | 0.06 | 1.2 |
| `minimax-m3` (tier >512K) | 0.6 | 0.12 | 2.4 |
| `minimax-m3-1-flash` | 0.15 | 0.015 | 0.6 |
| `qwen-3-8-flash` | 0.15 | 0.15 | 0.47 |
| `deepseek-v4-flash-0731` | 0.44 | 0.044 | 1.32 |
| `deepseek-v4.1-flash` | 0.3 | 0.006 | 1.2 |

## Next steps

- [How credits work](https://atptoken.ai/docs/credits.md) — What one credit is worth and how credits flow to a project.
- [Top up & wallet](https://atptoken.ai/docs/topup.md) — Buy credits and see the top-up packages.
- [Tracking spend](https://atptoken.ai/docs/spend.md) — See where credits go by model, key, and level.
