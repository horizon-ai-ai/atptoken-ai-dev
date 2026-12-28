# 媒体模型

> Source: https://atptoken.ai/zh-cn/docs/media/

除了文本模型，目录里还有**图像、视频、语音（text-to-speech）、向量、决策（TypeSafe）和提示词**模型。它们和文本模型共用同一套账号、点数和项目（project）管理，但每种模型有自己的计费单位，不是输入加输出 token。模型与定价见[价格页](https://atptoken.ai/zh-cn/pricing/)。

> **Preview 状态**
>
> 媒体生成以预览版的形式陆续开放。价格页上标有 **Preview** 的模型已经可以调用，按价格页计费，后续仍可能调整。团队需要提前大规模使用，请[告诉我们你的使用场景](https://atptoken.ai/zh-cn/enterprise-plan/)。

## 先确认能用哪些模型

用你的密钥调用 `GET https://api.atptoken.ai/v1/project/models`，返回项目能用的完整清单，文本、图像、视频、语音、向量、决策、提示词模型都在里面。`GET /v1/models` 只列 OpenAI 格式的对话模型，媒体模型不在里面。项目没有权限的模型，创建任务时返回 `403`，不收费。

## 图像、视频、语音都是异步的

三种媒体都没有同步接口，流程一样：创建任务 → 轮询到终态 → 在预签名 URL 过期前下载。**只有拿结果的字段不同：**

| 类型 | 端点 | 任务 ID | 结果字段 |
| --- | --- | --- | --- |
| 视频 | `/omni/media/v1/contents/generations/tasks` | `cgt_…` | `content.video_url` |
| 图像 | `/omni/media/v1/images/generations/tasks` | `img_…` | `data[].url`（数组） |
| 语音 | `/omni/media/v1/audio/generations/tasks` | `aud_…` | `audio_url`（顶层） |

- 状态都是 `queued`、`running`、`succeeded`、`failed`、`expired`、`cancelled`，后四个是终态。
- **预签名 URL 24 小时后失效。** 之后状态仍是 `succeeded`，但 URL 变成 `null`，并带上 `expired: true`。
- 没有 webhook，`callback_url` 不会被使用，必须轮询。
- `Idempotency-Key` 按媒体类型分开，同一个 key 用在两种媒体上会返回 `409`。

## 视频

视频模型包含 Seedance（`seedance-2-0`、`-fast`、`-mini`、`seedance-2-5`）、Kling、Wan、HappyHorse、HappyWan 与 MiniMax 系列。不同系列的请求格式不一样，完整清单与写法见[视频生成](https://atptoken.ai/zh-cn/docs/media-video.md)。各模型费率见[价格页](https://atptoken.ai/zh-cn/pricing/)。

大多数视频模型按**视频 token**（video tokens）计费，任务结束后按实际用量结算。价格页上的每秒价格由此换算得出：

```text
video_tokens = (in_dur + out_dur) × W × H × fps ÷ 1024
cost = video_tokens × per-1M rate for the resolution tier
```

`in_dur` 是输入视频秒数、`out_dur` 是输出秒数、`W × H` 是输出宽高。模型返回了用量时，以返回的为准。有些模型则是每秒固定价格，例如 `minimax-h3`。

**输出视频的每秒价格 · 720p、16:9**

| 项目 | USD / s |
|---|---:|
| seedance-2-0-fast | $0.121 |
| seedance-2-0 | $0.15 |
| seedance-2-5 | $0.2542 |
| kling-o3-standard | $0.084 |
| wan-3-0-video | $0.1 |
| happyhorse-1.1-t2v | $0.14 |

不带参考视频。Kling 是无声视频的价格。

创建任务前先看这几点：

- **按视频 token 计费的模型，长宽比可能影响价格。** 费用按输出视频实际的宽 × 高计算。
- **时长交给模型决定时，按实际秒数计费**，不按请求里填的数字。
- **参考视频也要计费。** 它的秒数会计入总量；Seedance 系列还会改用“带视频输入”的费率。
- **可用分辨率因模型而异**，见[视频生成](https://atptoken.ai/zh-cn/docs/media-video.md)各系列的说明；费率见[价格页](https://atptoken.ai/zh-cn/pricing/)。
- **余额用完时，创建任务返回 `402`。** 结算时余额不足会扣成负数，之后的请求会被拒绝。
- **任务失败不计费。**

Seedance 的参数与示例见 [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0.md)。

## 图像

文生图也是异步任务：创建任务后轮询，结果在 `data[].url`。大多数模型按**张数**计费，单价取决于尺寸档位（1K、2K、4K）；`gpt-image-2` 和 `gpt-image-2-edit` 按 token 计费。价格见[价格页](https://atptoken.ai/zh-cn/pricing/)，也可以用[价格与计费方式](https://atptoken.ai/zh-cn/docs/pricing-model.md)里的计算器估算一次请求。

## 语音（text-to-speech）

TTS 是异步任务，结果在 `audio_url`。按输入文本的**字符数**计费，不按 token。价格见[价格页](https://atptoken.ai/zh-cn/pricing/)，也可以用[价格与计费方式](https://atptoken.ai/zh-cn/docs/pricing-model.md)里的计算器估算一次请求。

## 决策（TypeSafe）

决策是同步接口，调用一次就返回结果（`POST /typesafe/v1/systemone`）：对一段文本提问，每题限定答案类型，返回答案和概率。只按**输入 token** 计费，输出不收费。请求格式与模型见 [/typesafe/v1/systemone](https://atptoken.ai/zh-cn/docs/decision.md)；官方 SDK 见 [TypeSafe SDK](https://atptoken.ai/zh-cn/docs/sdk-typesafe.md)。

## 提示词生成

提示词生成把一段简短的场景描述转成图像或视频模型用的提示词。它和上面的媒体端点一样是异步任务：在 `/omni/media/v1/prompts/generations/tasks` 创建（任务 id `prm_…`）、轮询，结果在 `generated_prompt`。**每个成功交付的任务计一次调用**；失败的任务不计费。示例模型：`zimage-1.0-pro-prompt`、`berry-0.2-pro-prompt`。见[提示词生成](https://atptoken.ai/zh-cn/docs/prompt.md)。

## 向量

向量模型同步返回结果，只需调用一次（`POST /v1/embeddings`），只按**输入 token** 计费，输出不收费。费率见[价格页](https://atptoken.ai/zh-cn/pricing/)；请求格式与模型见[向量](https://atptoken.ai/zh-cn/docs/embeddings.md)。

## 下一步

- [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0.md) — Seedance 的参数、示例与限制。
- [视频生成](https://atptoken.ai/zh-cn/docs/media-video.md) — 创建视频任务并轮询结果。
- [图像生成](https://atptoken.ai/zh-cn/docs/media-image.md) — 用提示词生成图片。
- [语音生成 (TTS)](https://atptoken.ai/zh-cn/docs/media-audio.md) — 把文字转成语音。
- [/typesafe/v1/systemone](https://atptoken.ai/zh-cn/docs/decision.md) — 对文本提问，返回答案和概率。
- [提示词生成](https://atptoken.ai/zh-cn/docs/prompt.md) — 把场景描述转成提示词。
