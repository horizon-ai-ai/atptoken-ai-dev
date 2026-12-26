# 影片生成

> Source: https://atptoken.ai/zh-cn/docs/media-video/

`POST /omni/media/v1/contents/generations/tasks`

影片生成是**非同步**的，没有同步版本：先建立任务（回 `202` 和 task id），轮询到终态，再下载签章 URL。base URL 与 `atp-` 密钥同图像。**请求的写法由模型决定**：同一个端点，不同模型收不同的栏位名，连大小写都可能不同，不要从一个模型推另一个。

**每一个影片任务**

1. 建立任务 — `POST …/contents/generations/tasks` — 回 `202` + `cgt_…`
2. 轮询到终态 — `GET …/contents/generations/tasks/{id}` — 四个终态都要跳出
3. 下载 `content.video_url` — 签章 URL — 24 小时内有效
   - succeeded
   - failed：原因在 `error`
   - 超过 24 小时：仍是 `succeeded`，但 `video_url` 为 `null`、`expired: true`

- **`succeeded` 不保证拿得到文件。** 超过 24 小时后状态仍是 `succeeded`，但 `content.video_url` 变成 `null`，另有 `expired: true`，只能重建任务。要留存就下载，不要把网址存进数据库当永久连结。
- **没有 webhook，必须轮询。** `callback_url` 会被接受，但不会被使用。
- 项目余额耗尽时，建立任务会回 `402 insufficient_quota`。

## 选模型

不确定就用 `seedance-2-0`。先看模型属于哪一系列：**请求外层由系列决定**。

| 系列 | 模型 | 文字与素材放哪 |
| --- | --- | --- |
| Seedance | `seedance-2-0`、`seedance-2-0-fast`、`seedance-2-0-mini`、`seedance-2-5` | `content[]`，见 [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0/) |
| Kling | `kling-o3-*`、`kling-v3-*` | `content[]`；`-v2v`、`-video-edit` 例外，放 `input` |
| Wan 2.7、HappyHorse | `wan-2-7-t2v, wan-2-7-i2v, wan-2-7-video, happyhorse-1.1-t2v`／`-i2v`／`-r2v` | `content[]` |
| HappyHorse 影片编辑 | `happyhorse-1.0-video-edit` | 另一个端点，放 `input.media[]` |
| MiniMax | `minimax-h3` | `content[]` |
| Wan 3.0、spicy | `wan-3-0-video`、`wan-3-0-video-pro`、`wan-3-0-video-prime`、`wan-2-2-i2v-spicy`、`wan-2-7-i2v-spicy` | **扁平**：`prompt` 与素材放顶层 |
| Wan 3.0 Standard／Prime、HappyWan 1.0、Wan 2.x Vivid | `wan3.0-stand*`、`wan3.0-prime*`、`happywan1.0*`、`hh-1.1-i2v` 与 Wan 2.x 的 payload id | `input.payload`，见 [Wan 与 HappyHorse](https://atptoken.ai/zh-cn/docs/wan/) |

> **先确认这把密钥能用哪些模型**
>
> 完整清单是 `GET https://api.atptoken.ai/v1/project/models`：这个项目放行的每一个模型，不分文字、影像、影片。`GET /v1/models` 只列 OpenAI 格式的 chat 模型，影片模型不在里面。
>
> 清单上没有，不代表不能用；清单上有，也可能暂时没有上游在服务。没有权限时，建立任务会回 `403`，不收费。

**影片模型默认开放。** 管理者可以把特定模型设为受控，只有白名单账号能用。收到 `403 permission_denied` 不是密钥或余额问题：换一个模型，或请管理者授权。这个机制只作用于影片，跟 chat 的权限无关。

## 建立任务

```
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: my-stable-key-123" \
  -d '{
    "model": "seedance-2-0",
    "content": [
      { "type": "text", "text": "a red fox running through snow, cinematic" },
      { "type": "image_url", "image_url": { "url": "https://example.com/first.jpg" }, "role": "first_frame" }
    ],
    "resolution": "720p",
    "ratio": "16:9",
    "duration": 5
  }'
# → 202 { "id": "cgt_..." }
```

必填只有 `model` 和 `content`（扁平系列是 `model` 和 `prompt`）。下表是端点接受的所有栏位；某个模型实际吃哪些，看该模型的段落。

| 栏位 | 型别 | 说明 |
|---|---|---|
| model | string · 必填 | 模型 ID |
| content | array · 必填 | 文字与素材区块（见下方） |
| resolution | string | `480p` `720p` `1080p` `4k` `768P` `2K`；部分模型只吃大写 |
| ratio | string | `16:9 9:16 4:3 3:4 1:1 21:9 adaptive`（别名 `aspect_ratio`，但有模型会拒绝这个别名） |
| duration | integer | 秒数（与 `frames` 择一） |
| frames | integer | 影格数（`duration` 的替代） |
| generate_audio | boolean | 生成音轨（别名 `add_audio`）；有模型的栏位叫 `audio` 或 `sound` |
| return_last_frame | boolean | 结果多带 `content.last_frame_url` |
| seed | integer | |
| camera_fixed | boolean | |
| watermark | boolean | 有模型会拒绝 |

`callback_url`、`service_tier`、`safety_identifier`、`execution_expires_after` 会被接受但丢掉，对输出没有影响。

**`content[]` 区块**：每个区块是 `{ "type": "text" | "image_url" | "video_url" | "audio_url", ... }`。

- 只有文字 → 文生影片；含图片 → 图生影片。
- 网址放在 `image_url: { "url": "…" }`（影片用 `video_url`、音讯用 `audio_url`）。区块**没有顶层 `url`**，放错会回 `400 missing content[1].image_url`。
- `role` 为 `first_frame`、`last_frame`、`reference_image`、`reference_video`、`reference_audio`。

**幂等**：带 `Idempotency-Key`（或 `X-Idempotency-Key`、`X-Thankyou-Task-Id`），同一把 key 重送会回原本的 task id，不会重复建立、不会重复计费。影片、图像、语音各用各的 key：同一把 key 先用在图像再用在影片，会回 `409`。

### 栏位写错不会报错

`content[]` 系列**不检查栏位名**。拼错的栏位、或这个模型不吃的栏位，一样回 `202`，只是没有效果。Kling、Seedance 没宣告的顶层栏位会原样转给模型（例如 `negative_prompt`）；放进 `input: {…}` 的栏位也会转送，而且同名时 `input` 里的优先。

要确认参数有没有生效，看轮询结果里的 `resolved_params`（模型实际采用的参数）；`params_raw` 是 gateway 实际送出的内容。`resolved_params` 也包含模型自己填的默认值，所以要比对**值**是不是你送的，不是只看栏位在不在。

扁平系列相反：多余的栏位会被拒绝，回 `400 Extra inputs are not permitted`。

## 素材怎么传

`content[].image_url.url`（或 `video_url.url`、`audio_url.url`）可以放：

| 形式 | 说明 |
| --- | --- |
| 公开 `https://…` URL | 最简单。模型要能免登录直接抓得到。 |
| base64 | 也接受。 |
| 素材 API 回传的 `asset://…`（`AssetUri`） | 原样放进来。部分模型要求这种方式，见下方。 |

**`/v1/files` 的文件不能当素材。** 它回的 `an_…` 是 chat 用的文件 id，放进 `image_url.url` 会回 `400 The parameter content[1].image_url specified in the request is not valid`；放 `https://api.atptoken.ai/v1/files/{id}` 也是 `400`。

请把文件放到公开 `https://` URL，或登记成素材。

图片端点不支持 `asset://` 引用，收到时会在生成阶段回 `provider_error / generation_failed`。

### 登记素材

登记素材本身也要一个公开网址，所以它不是「没有公开网址时」的替代品，而是部分模型要求的另一种引用方式。

**把素材登记成 asset**

1. 建立素材群组 — `POST /omni/media/v1/asset-groups` — body：`Name`、`Description`、`model`（建议带）
2. 登记素材 — `POST /omni/media/v1/assets` — body：`group_id`、`url`、`asset_type`、`name`
3. 轮询到就绪 — `POST /omni/media/v1/assets/get` — body：`asset_id`；回传 `AssetUri`
4. 建立影片任务 — `POST …/contents/generations/tasks` — `AssetUri` 放在 `content[].image_url.url`

```
{ "type": "image_url", "image_url": { "url": "asset://…" }, "role": "reference_image" }
```

这条链最常出错的地方：

- **顺序不能跳。** 没有 `group_id` 不能登记。素材还没就绪就建任务，回 `400`（`reason: asset_not_ready`）；素材建立失败，回 `400`（`reason: asset_failed`）。所以第三步的轮询不能省。
- **`asset_type` 一定要写**，值是 `Image`、`Video`、`Audio`。不写的话，影片可能被登记成图片，而且不会报错。
- **建群组时带 `model`。** 带了才保证这个群组之后能给那个模型用。
- **群组有配额（约 50 个）。** 重复使用群组，不要一个素材开一个。
- **`name` 最多 64 个字元。** 超过时登记照样回 200，轮询才看到失败（`InvalidParameter.Name`），拿它建任务会得到 `ATP_ASSET_FAILED`。缩短名字即可。
- **同一个任务不能混用不同来源的素材**，会回 `400`。
- 状态变成 `Completed` 或 `Active`（依上游而定）才算就绪。

**部分模型的登记是排队的。** 每个群组每 20 秒只建立一笔，所以会立刻回一个 `asset-q-…` 的 id（`AssetUri` 是 `asset://asset-q-…`）、状态 `Processing`，并用 `Retry-After` 给出预估秒数。轮询到 `Completed` 再拿去建任务。不同群组各自排队。

素材跟群组同寿命：群组被清理后（影片完成后回收，或每天清掉闲置超过一天的群组），这个 id 就查不到了。

`seedance-2-0-fast` 不接受素材，回 `422 this asset's upstream does not serve the requested model`，请直接传公开网址。各 Seedance 模型的支持情况见 [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0/)。

### 真人照片

真人照片用公开网址送出时，可能被拒，回 `400 may contain real person`。被挡时，把同一张图登记成素材，改传 `AssetUri`，**不需要核身**。`seedance-2-0-fast` 不能用素材，所以真人照片不要用它。

只有你的产品要求核身时，才走核身流程：

**真人素材核身（选用）**

1. 开始核身 — `POST /omni/media/v1/validate-session` — 回 `h5_link` + `session_ref`；不计费
2. 使用者完成核身 — 把 `h5_link` 给使用者 — 完成后你拿到 `byted_token`
3. 取得群组 — `POST /omni/media/v1/validate-result` — body：`session_ref`、`byted_token`；回 `group_id`
4. 登记素材并建任务 — `POST /omni/media/v1/assets` → `assets/get` → 建立任务 — 用上一步的 `group_id`

核身流程自己会给群组，**不要再去开新群组**。要查群组，用 `GET /omni/media/v1/asset-groups/{id}`（回 `group_type`）。

## 轮询与下载

```
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks/cgt_... \
  -H "Authorization: Bearer atp-..."
# → { "status": "succeeded", "content": { "video_url": "https://media-prod.atptoken.ai/v/...mp4?exp=...&sig=..." } }
```

| 状态 | 终态 | 意思 |
| --- | --- | --- |
| `queued` | | 已入列，继续轮询 |
| `running` | | 生成中，继续轮询 |
| `succeeded` | ✓ | 有结果；仍要检查 `video_url` 是不是 `null` |
| `failed` | ✓ | 失败，原因在 `error: { code, message }` |
| `expired` | ✓ | 结果已不在 |
| `cancelled` | ✓ | 已取消 |

只等 `succeeded` 的回圈碰到 `failed` 会永远转下去，四个终态都要跳出。影片是分钟级的。

| 方法 | 路径 | 动作 |
| --- | --- | --- |
| POST | /omni/media/v1/contents/generations/tasks | 建立 |
| GET | /omni/media/v1/contents/generations/tasks/{id} | 轮询；查不到或不是你的回 `404` |
| GET | /omni/media/v1/contents/generations/tasks | 列出本项目的任务 |
| DELETE | /omni/media/v1/contents/generations/tasks/{id} | `queued` → 取消；终态 → 删记录；`running` → `409` |

要最后一帧：建立时送 `return_last_frame: true`，结果在 `content.last_frame_url`。

## 各模型的请求格式

Seedance 有[自己的页面](https://atptoken.ai/zh-cn/docs/seedance-2-0/)。其他家族已搬到各自的页面：[Kling](https://atptoken.ai/zh-cn/docs/kling/)、[Wan 与 HappyHorse](https://atptoken.ai/zh-cn/docs/wan/)（含 Wan 3.0、spicy 与 `input.payload` 一组）、[MiniMax H3](https://atptoken.ai/zh-cn/docs/minimax-h3/)。

## 计费

任务进入终态后才结算，依**实际**用量扣款：

```text
video_tokens = (in_dur + out_dur) × W × H × fps ÷ 1024
```

`in_dur` 是输入影片秒数、`out_dur` 是输出秒数、`W × H` 是输出的宽高。有些模型会自己回报用量，这时以回报的为准。轮询结果的 `usage` 是 token 用量，影片的 input 永远是 0。费率见[价格页](https://atptoken.ai/zh-cn/pricing/)。

- **建立时只做轻量预留**：只要余额还是正的就放行；余额耗尽（`credit − inflight ≤ 0`）才回 `402`。
- 结算时余额不足会扣成负值，**下一个请求会被挡住**。
- 受控与否只决定谁能用，不影响计价；不受控的模型照样计费。
- 在建立时就被拒的请求不建立任务、不收费。任务失败不计费。
- 带输入影片的模型（例如 `-r2v`、`-video-edit`）**输入秒数一并计费**：以 5 秒来源影片产出 5 秒成品，计 10 秒。

## 错误

**4xx 要读消息，不要只看状态码。** 模型自己的 4xx 会原样转给你，消息通常直接指名栏位与合法值。回报问题时带上回应的 `x-request-id`。

- 400 — 请求格式错：缺 `model` 或 prompt、混用不同来源的素材、`asset_not_ready`、`asset_failed`。读消息后修正。
- 401 — `token_revoked`：密钥无效，或**根本没送密钥**。先确认 header 有送出。
- 402 — `insufficient_quota`：项目余额耗尽。不是暂时性限流，**不要重试**，加值后再送。
- 403 — `permission_denied`：这个模型受控，项目不在白名单。换模型或请管理者授权。
- 404 — 建立时回 `upstream returned 404`：模型暂时无法服务，换模型或稍后再试。轮询时回 404：任务不存在或不是你的。
- 409 — 这把 `Idempotency-Key` 已用在另一个媒体介面；或想取消 `running` 的任务。
- 422 — 请求外层或素材角色不是这个模型要的；或素材不能给这个模型用；或模型没有可用容量。
- 429 — 限流。退避后重试。
- 502 — 建立失败。可以重试（幂等保留会释放）。
- 503 — 入列失败，或 `balance_check_unavailable`（**读不到余额，不是余额不足**；没有扣款）。依 `Retry-After` 重试。

常见消息（都在建立时就被拒，不建立任务、不收费）：

| 消息 | 原因 | 怎么办 |
| --- | --- | --- |
| `422 The parameter combination is not supported.` | 外层或素材角色不对，最常见是 Kling `-v2v`／`-video-edit` 把影片放进 `content[]` | 照该模型的范例写 |
| `422 this asset's upstream does not serve the requested model` | 素材不能给这个模型用（例如 `seedance-2-0-fast`） | 改传公开网址 |
| `400 may contain real person` | 公开网址的图含真人 | 登记成素材，传 `AssetUri` |
| `400 The parameter content[1].image_url specified in the request is not valid` | `url` 不是可下载的网址，例如 `/v1/files` 的 `an_…` | 放公开网址或 `AssetUri` |
| `400 missing content[1].image_url` | 网址放在区块顶层 | 放进 `image_url: { "url": … }` |
| `400 Extra inputs are not permitted` | 扁平模型收到不认得的栏位 | 用该模型自己的栏位名 |
| `400 invalid params, watermark is invalid (2013)` | 这个模型不收 `watermark` | 拿掉 `watermark` |

任务本身失败时，状态是 `failed`，原因在 `error`。

## 下一步

- [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0/) — Seedance 2.0 与 2.5 的模型选择、素材组合、参数与范例。
- [/v1/files](https://atptoken.ai/zh-cn/docs/files/) — 上传给 chat 与 messages 请求使用的文件。媒体任务无法使用。
- [错误码](https://atptoken.ai/zh-cn/docs/errors/) — 每个状态码代表什么、先检查什么。
