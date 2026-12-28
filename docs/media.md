# Media models

> Source: https://atptoken.ai/docs/media/

Beyond text, the catalog includes **image, video, audio (text-to-speech), embedding, decision (TypeSafe) and prompt** models. They share the same account, credits and project scoping as text models, but each modality is billed in its own unit instead of input + output tokens. Models and prices are on the [pricing page](https://atptoken.ai/pricing/).

> **Preview status**
>
> Media generation is rolling out in preview. Models marked **Preview** on the pricing page are live and billed at the prices shown there, but they may still change as they roll out. If your team wants early access at scale, [tell us about your use case](https://atptoken.ai/enterprise-plan/).

## Check which models you can use

Call `GET https://api.atptoken.ai/v1/project/models` with your key. It is the project's complete list: text, image, video, audio, embedding, decision and prompt models together. `GET /v1/models` lists only OpenAI-format chat models; media models aren't on it. If your project doesn't have access to a model, creating the task returns `403` and nothing is billed.

## Image, video and audio are all asynchronous

None of the three has a synchronous version, and the flow is the same: create a task → poll until terminal → download before the signed URL expires. **Only the result field differs:**

| Modality | Endpoint | Task id | Result |
| --- | --- | --- | --- |
| Video | `/omni/media/v1/contents/generations/tasks` | `cgt_…` | `content.video_url` |
| Image | `/omni/media/v1/images/generations/tasks` | `img_…` | `data[].url` (array) |
| Audio | `/omni/media/v1/audio/generations/tasks` | `aud_…` | `audio_url` (top level) |

- Statuses are `queued`, `running`, `succeeded`, `failed`, `expired` and `cancelled`; the last four are terminal.
- **Signed URLs expire after 24 hours.** After that the status is still `succeeded`, but the URL is `null` and `expired: true` appears.
- There are no webhooks; `callback_url` is never used, so you must poll.
- Use a separate `Idempotency-Key` for each media endpoint; reusing one across two endpoints returns `409`.

## Video

Video models include the Seedance family (`seedance-2-0`, `-fast`, `-mini`, `seedance-2-5`) plus the Kling, Wan, HappyHorse, HappyWan and MiniMax families. Request shapes differ by family; see [Video generation](https://atptoken.ai/docs/media-video.md) for the full list and how to call each. Per-model rates are on the [pricing page](https://atptoken.ai/pricing/).

Most video models are billed in **video tokens**, based on actual usage once the task finishes. The pricing page shows what that comes to per second:

```text
video_tokens = (in_dur + out_dur) × W × H × fps ÷ 1024
cost = video_tokens × per-1M rate for the resolution tier
```

`in_dur` is the input video length in seconds, `out_dur` the output length, and `W × H` the output size. When a model reports its own usage, that figure is used. Some models, such as `minimax-h3`, have a fixed price per second instead.

**Price per second of output · 720p, 16:9**

| Item | USD / s |
|---|---:|
| seedance-2-0-fast | $0.121 |
| seedance-2-0 | $0.15 |
| seedance-2-5 | $0.2542 |
| kling-o3-standard | $0.084 |
| wan-3-0-video | $0.1 |
| happyhorse-1.1-t2v | $0.14 |

Without reference video. Kling prices are for video without sound.

Worth knowing before you render:

- **Aspect ratio can change the price on models billed in video tokens.** Cost follows the actual width × height of the output.
- **When the model picks the duration, you pay for the seconds it actually renders**, not the number in the request.
- **A reference video is billed too.** Its seconds count toward the total. On Seedance models, sending one also switches the task to the rate for video input.
- **Available resolutions depend on the model**; see each family in [Video generation](https://atptoken.ai/docs/media-video.md), and the [pricing page](https://atptoken.ai/pricing/) for rates.
- **If your balance is used up, creating a task returns `402`.** If the balance is short at settlement, it goes negative and the next request is blocked.
- **Failed tasks are not billed.**

For Seedance parameters and examples, see [Seedance](https://atptoken.ai/docs/seedance-2-0.md).

## Image

Text-to-image is an asynchronous task too: create it, poll, and read the result from `data[].url`. Most models are billed **per image**, by size tier (1K, 2K, 4K); `gpt-image-2` and `gpt-image-2-edit` are billed on tokens instead. Prices are on the [pricing page](https://atptoken.ai/pricing/), and you can estimate a request in the [billing calculator](https://atptoken.ai/docs/pricing-model.md).

## Audio (text-to-speech)

TTS is an asynchronous task; the result is in `audio_url`. It's billed **per character** of input text, not per token. Prices are on the [pricing page](https://atptoken.ai/pricing/), and you can estimate a request in the [billing calculator](https://atptoken.ai/docs/pricing-model.md).

## Decision (TypeSafe)

Decision is a single synchronous call (`POST /typesafe/v1/systemone`): you send typed questions about a piece of text and get answers with probabilities. It's billed on **input tokens only**, with no charge for output. [/typesafe/v1/systemone](https://atptoken.ai/docs/decision.md) covers the request format and models; the official client is the [TypeSafe SDK](https://atptoken.ai/docs/sdk-typesafe.md).

## Prompt generation

Prompt generation turns a short scene description into a prompt you can feed to an image or video model. It's an asynchronous task, like image, video, and audio: create it at `/omni/media/v1/prompts/generations/tasks` (task id `prm_…`), poll, and read the text from `generated_prompt`. You're billed for **one call per delivered task**; failed tasks aren't billed. Examples: `zimage-1.0-pro-prompt`, `berry-0.2-pro-prompt`. See [Prompt generation](https://atptoken.ai/docs/prompt.md).

## Embeddings

Embeddings are a single synchronous call (`POST /v1/embeddings`), billed on **input tokens only**, with no charge for output. Rates are on the [pricing page](https://atptoken.ai/pricing/), and [Embeddings](https://atptoken.ai/docs/embeddings.md) covers the request format and models.

## Next steps

- [Seedance](https://atptoken.ai/docs/seedance-2-0.md) — Seedance parameters, examples, and limits.
- [Video generation](https://atptoken.ai/docs/media-video.md) — Create a video task and poll for the result.
- [Image generation](https://atptoken.ai/docs/media-image.md) — Generate images from a prompt.
- [Speech generation (TTS)](https://atptoken.ai/docs/media-audio.md) — Turn text into speech.
- [/typesafe/v1/systemone](https://atptoken.ai/docs/decision.md) — Typed questions with probabilities.
- [Prompt generation](https://atptoken.ai/docs/prompt.md) — Turn a scene description into a generation prompt.
