# 视频生成

> Source: https://atptoken.ai/zh-cn/docs/media-video/

`POST /omni/media/v1/contents/generations/tasks`

视频生成是**异步**的，没有同步版本：先创建任务（返回 `202` 和 task id），轮询到终态，再用预签名 URL 下载。base URL 与 `atp-` 密钥和图像生成相同。**请求的写法由模型决定**：同一个端点，不同模型接受的字段名不同，连大小写都可能不同，不要把一个模型的写法照搬到另一个。

**视频任务的流程**

1. 创建任务 — `POST …/contents/generations/tasks` — 返回 `202` + `cgt_…`
2. 轮询到终态 — `GET …/contents/generations/tasks/{id}` — 四种终态都要退出循环
3. 下载 `content.video_url` — 预签名 URL — 24 小时内有效
   - succeeded
   - failed：原因在 `error`
   - 超过 24 小时：仍是 `succeeded`，但 `video_url` 为 `null`、`expired: true`

- **`succeeded` 不保证能拿到文件。** 超过 24 小时后状态仍是 `succeeded`，但 `content.video_url` 变成 `null`，并带有 `expired: true`，只能重新创建任务。需要保留就下载保存，不要把 URL 当作永久链接存进数据库。
- **没有 webhook，必须轮询。** 可以传 `callback_url`，但不会生效。
- 项目余额用完时，创建任务会返回 `402 insufficient_quota`。

## 选模型

不确定就用 `seedance-2-0`。先看模型属于哪个系列：**请求的外层结构由系列决定**。

| 系列 | 模型 | 文本与素材放在哪里 |
| --- | --- | --- |
| Seedance | `seedance-2-0`、`seedance-2-0-fast`、`seedance-2-0-mini`、`seedance-2-5` | `content[]`，见 [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0.md) |
| Kling | `kling-o3-*`、`kling-v3-*` | `content[]`；`-v2v`、`-video-edit` 例外，放在 `input` |
| Wan 2.7、HappyHorse | `wan-2-7-t2v, wan-2-7-i2v, wan-2-7-video, happyhorse-1.1-t2v`、`-i2v`、`-r2v` | `content[]` |
| HappyHorse 视频编辑 | `happyhorse-1.0-video-edit` | 用另一个端点，放在 `input.media[]` |
| MiniMax | `minimax-h3` | `content[]` |
| Wan 3.0、spicy | `wan-3-0-video`、`wan-3-0-video-pro`、`wan-3-0-video-prime`、`wan-2-2-i2v-spicy`、`wan-2-7-i2v-spicy` | **扁平结构**：`prompt` 与素材放在顶层 |
| Wan 3.0 Standard、Prime、HappyWan 1.0、Wan 2.x Vivid | `wan3.0-stand*`、`wan3.0-prime*`、`happywan1.0*`、`hh-1.1-i2v` 与 Wan 2.x 的 payload id | `input.payload`，见 [Wan 与 HappyHorse](https://atptoken.ai/zh-cn/docs/wan.md) |

> **先确认这把密钥能用哪些模型**
>
> 完整清单用 `GET https://api.atptoken.ai/v1/project/models` 查询，会列出这个项目能用的所有模型，包括文本、图像和视频。`GET /v1/models` 只列 OpenAI 格式的对话模型，视频模型不在里面。
>
> 清单上有的模型，也可能暂时没有供应商提供服务。项目没有权限的模型，创建任务时返回 `403`，不收费。

**项目要有这个视频模型的权限才能用。** 收到 `403 permission_denied` 就是项目没有权限，与密钥和余额无关：请换一个模型，或请管理员授权。

## 创建任务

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

`seedance-2-0` 带首帧时，`ratio: "adaptive"` 会让视频保持那张图的比例；指定 `16:9` 这类固定比例，画面会被重新构图。其他系列的 `ratio` 规则不同。

必填的只有 `model` 和 `content`（扁平结构的系列是 `model` 和 `prompt`）。下表是端点接受的所有字段；某个模型实际支持哪些，见该模型的说明。

| 字段 | 类型 | 说明 |
|---|---|---|
| model | string · 必填 | 模型 ID |
| content | array · 必填 | 文本块和素材块（见下方） |
| resolution | string | `480p` `720p` `1080p` `4k` `768P` `2K`；部分模型只接受大写 |
| ratio | string | `16:9 9:16 4:3 3:4 1:1 21:9 adaptive`（别名 `aspect_ratio`，但有的模型会拒绝这个别名） |
| duration | integer | 秒数（与 `frames` 二选一） |
| frames | integer | 帧数（用来代替 `duration`） |
| generate_audio | boolean | 生成音轨（别名 `add_audio`）；有的模型的字段叫 `audio` 或 `sound` |
| return_last_frame | boolean | 结果里多返回 `content.last_frame_url` |
| seed | integer | |
| camera_fixed | boolean | |
| watermark | boolean | 有的模型会拒绝 |

`callback_url`、`service_tier`、`safety_identifier`、`execution_expires_after` 可以传，但会被丢弃，对输出没有影响。

**`content[]` 内容块**：每个内容块是 `{ "type": "text" | "image_url" | "video_url" | "audio_url", ... }`。

- 只有文本 → 文生视频；含图片 → 图生视频。
- URL 放在 `image_url: { "url": "…" }`（视频用 `video_url`、音频用 `audio_url`）。内容块**没有顶层 `url`**，放错位置会返回 `400 missing content[1].image_url`。
- `role` 可以是 `first_frame`、`last_frame`、`reference_image`、`reference_video`、`reference_audio`。

**幂等**：带上 `Idempotency-Key`（或 `X-Idempotency-Key`、`X-Thankyou-Task-Id`），用同一个 key 重新发送会返回原来的 task id，不会重复创建，也不会重复计费。视频、图像、语音各用各的 key：同一个 key 先用于图像、再用于视频，会返回 `409`。

### 字段写错不会报错

`content[]` 系列**不检查字段名**。拼错的字段，或这个模型不支持的字段，同样返回 `202`，只是没有效果。Kling、Seedance 未声明的顶层字段会原样转发给模型（例如 `negative_prompt`）；放进 `input: {…}` 的字段也会转发，同名时以 `input` 里的为准。

要确认参数是否生效，看轮询结果里的 `resolved_params`（模型实际采用的参数）；`params_raw` 是 Gateway 实际发送的内容。`resolved_params` 也包含模型自己填的默认值，所以要核对**值**是不是你传的，不能只看字段在不在。

扁平结构的系列相反：多余的字段会被拒绝，返回 `400 Extra inputs are not permitted`。

## 素材怎么传

`content[].image_url.url`（或 `video_url.url`、`audio_url.url`）可以放：

| 形式 | 说明 |
| --- | --- |
| 公开 `https://…` URL | 最简单。模型必须能免登录直接下载。 |
| base64 data URI | `data:image/jpeg;base64,…`。图片在自己电脑上时用这种方式，做法见下方。 |
| 素材 API 返回的 `asset://…`（`AssetUri`） | 原样传入。部分模型要求用这种方式，见下方。 |

**`/v1/files` 的文件不能当素材。** 它返回的 `an_…` 是 chat 用的文件 id，放进 `image_url.url` 会返回 `400 The parameter content[1].image_url specified in the request is not valid`；放 `https://api.atptoken.ai/v1/files/{id}` 也是 `400`。

请把文件放到公开 `https://` URL，或登记为素材。图片还可以转成 data URI，直接放进请求。

图片端点不支持 `asset://` 引用，收到时会在生成阶段返回 `provider_error / generation_failed`。

### 使用自己电脑上的图片

读取文件，转成 base64，再把 data URI 放进 `image_url.url`：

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

类型要和文件一致：JPG 用 `image/jpeg`，PNG 用 `image/png`。不能传 `./first.jpg` 这样的文件路径，服务器读不到你的电脑。

如果模型返回 `invalid_parameters`，请改用公开 URL。

### 登记素材

登记素材同样需要公开 URL，所以它解决不了“没有公开 URL”的问题，只是部分模型要求的另一种引用方式。

**登记素材的流程**

1. 创建素材组 — `POST /omni/media/v1/asset-groups` — 请求体：`Name`、`Description`、`model`（建议传）
2. 登记素材 — `POST /omni/media/v1/assets` — 请求体：`group_id`、`url`、`asset_type`、`name`
3. 轮询到就绪 — `POST /omni/media/v1/assets/get` — 请求体：`asset_id`；返回 `AssetUri`
4. 创建视频任务 — `POST …/contents/generations/tasks` — `AssetUri` 放在 `content[].image_url.url`

```json
{ "type": "image_url", "image_url": { "url": "asset://…" }, "role": "reference_image" }
```

这个流程最容易出错的地方：

- **顺序不能跳。** 没有 `group_id` 就不能登记。素材还没就绪就创建任务，返回 `400`（`reason: asset_not_ready`）；素材创建失败，返回 `400`（`reason: asset_failed`）。所以第三步的轮询不能省。
- **必须写 `asset_type`**，可选值是 `Image`、`Video`、`Audio`。不写的话，视频可能被登记成图片，而且不会报错。
- **创建素材组时带上 `model`。** 带了才能保证这个素材组之后可以用于该模型。
- **素材组有配额（约 50 个）。** 请重复使用素材组，不要每个素材建一个。
- **`name` 最多 64 个字符。** 超出时登记照样返回 200，轮询时才会看到失败（`InvalidParameter.Name`），用它创建任务会返回 `ATP_ASSET_FAILED`。缩短名称即可。
- **同一个任务不能混用不同来源的素材**，否则会返回 `400`。
- 状态变为 `Completed` 或 `Active`（取决于供应商）才算就绪。

**部分模型的素材登记需要排队。** 每个素材组每 20 秒只创建一个，所以会立刻返回一个 `asset-q-…` 的 id（`AssetUri` 是 `asset://asset-q-…`）、状态 `Processing`，并用 `Retry-After` 给出预估秒数。轮询到 `Completed` 后再用它创建任务。不同素材组分别排队。

素材的有效期和素材组相同：素材组被清理后（视频完成后回收，或每天清理闲置超过一天的素材组），这个 id 就查不到了。

`seedance-2-0-fast` 不支持素材，会返回 `422 this asset's upstream does not serve the requested model`，请直接传公开 URL。各 Seedance 模型的支持情况见 [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0.md)。

### 真人照片

用公开 URL 传真人照片时，可能会被拒绝，返回 `400 may contain real person`。被拒后，把同一张图登记为素材，改传 `AssetUri`，**不需要核身**。`seedance-2-0-fast` 不支持素材，所以传真人照片时不要用它。

只有你的产品要求核身时，才需要走核身流程：

**真人素材核身（可选）**

1. 开始核身 — `POST /omni/media/v1/validate-session` — 返回 `h5_link` 和 `session_ref`；不计费
2. 用户完成核身 — 把 `h5_link` 给用户 — 完成后你拿到 `byted_token`
3. 获取素材组 — `POST /omni/media/v1/validate-result` — 请求体：`session_ref`、`byted_token`；返回 `group_id`
4. 登记素材并创建任务 — `POST /omni/media/v1/assets` → `assets/get` → 创建任务 — 用上一步的 `group_id`

核身流程会自动给出素材组，**不要再新建**。查询素材组用 `GET /omni/media/v1/asset-groups/{id}`（返回 `group_type`）。

## 轮询与下载

```bash
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks/cgt_... \
  -H "Authorization: Bearer atp-..."
# → { "status": "succeeded", "content": { "video_url": "https://media-prod.atptoken.ai/v/...mp4?exp=...&sig=..." } }
```

| 状态 | 终态 | 说明 |
| --- | --- | --- |
| `queued` | | 已进入队列，继续轮询 |
| `running` | | 生成中，继续轮询 |
| `succeeded` | ✓ | 有结果；仍要检查 `video_url` 是不是 `null` |
| `failed` | ✓ | 失败，原因在 `error: { code, message }` |
| `expired` | ✓ | 结果已过期 |
| `cancelled` | ✓ | 已取消 |

如果只等 `succeeded`，遇到 `failed` 会一直循环下去，遇到四种终态都要退出循环。视频生成的耗时以分钟计。

| 方法 | 路径 | 操作 |
| --- | --- | --- |
| POST | /omni/media/v1/contents/generations/tasks | 创建 |
| GET | /omni/media/v1/contents/generations/tasks/{id} | 轮询；查不到或不属于你时返回 `404` |
| GET | /omni/media/v1/contents/generations/tasks | 列出本项目的任务 |
| DELETE | /omni/media/v1/contents/generations/tasks/{id} | `queued` → 取消；终态 → 删除记录；`running` → `409` |

需要最后一帧时，在创建时传 `return_last_frame: true`，结果在 `content.last_frame_url`。

## Python 示例

创建任务、轮询到终态，再把视频保存下来：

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

要从图片开始，就把 `content` 换成前面“使用自己电脑上的图片”里的那一段，并把 `ratio` 设为 `adaptive`。

## 各模型的请求格式

Seedance 有[自己的页面](https://atptoken.ai/zh-cn/docs/seedance-2-0.md)。其他系列见各自的页面：[Kling](https://atptoken.ai/zh-cn/docs/kling.md)、[Wan 与 HappyHorse](https://atptoken.ai/zh-cn/docs/wan.md)（含 Wan 3.0、spicy 和使用 `input.payload` 的模型）、[MiniMax H3](https://atptoken.ai/zh-cn/docs/minimax-h3.md)。

## 计费

任务进入终态后才结算，按**实际**用量扣款：

```text
video_tokens = (in_dur + out_dur) × W × H × fps ÷ 1024
```

`in_dur` 是输入视频的秒数、`out_dur` 是输出秒数、`W × H` 是输出的宽高。有些模型会自己上报用量，这时以上报的为准。轮询结果的 `usage` 是 token 用量，视频的输入始终为 0。有些模型不用这个公式，而是按每秒固定价格计费，例如 `minimax-h3`。费率见[价格页](https://atptoken.ai/zh-cn/pricing/)。

- **创建时只做简单的预留**：只要余额为正就放行；余额用完（`credit − inflight ≤ 0`）才返回 `402`。
- 结算时余额不足会扣成负数，**下一个请求会被拒绝**。
- 是否限制访问只决定谁能用，不影响计价；不限制访问的模型照样计费。
- 创建时就被拒绝的请求不创建任务，也不收费。任务失败不计费。
- 带输入视频的模型（例如 `-r2v`、`-video-edit`）**输入秒数一并计费**：用 5 秒源视频生成 5 秒视频，按 10 秒计费。

## 错误

**遇到 4xx，要看报错信息，不要只看状态码。** 模型自己的 4xx 会原样透传，报错信息里通常会写明字段和合法值。反馈问题时请附上响应的 `x-request-id`。

- 400 — 请求格式错误：缺少 `model` 或 prompt、混用不同来源的素材、`asset_not_ready`、`asset_failed`。请按报错信息修正。
- 401 — `token_revoked`：密钥无效，或**根本没带密钥**。先确认请求头真的发出去了。
- 402 — `insufficient_quota`：项目余额用完。不是临时限流，**不要重试**，充值后再发送。
- 403 — `permission_denied`：项目没有这个模型的权限。请换一个模型，或请管理员授权。
- 404 — 创建时返回 `upstream returned 404`：模型暂时不可用，请换一个模型或稍后再试。轮询时返回 404：任务不存在或不属于你。
- 409 — 创建时有两种原因。同一个 `Idempotency-Key` 的请求还在处理：稍等片刻，用**同一个** key 重发。这个 key 已经属于另一个任务：换一个新的 key。删除时：任务正在 `running`，不能取消；或费用还在结算（`this task is still being settled`），稍后再试。
- 422 — 请求的外层结构或素材角色不符合这个模型的要求；或素材不能用于这个模型；或模型没有可用容量。
- 429 — 限流。退避后重试。
- 502 — 创建失败。可以重试（这个 key 会释放，可以再用）。
- 503 — 创建时：任务无法进入队列，或 `balance_check_unavailable`（**余额读取失败，不是余额不足**；没有扣款），按 `Retry-After` 重试。取消时：没有取消成功，任务照常计费，请再取消一次。

常见的报错信息（都在创建时就被拒绝，不创建任务，也不收费）：

| 报错信息 | 原因 | 解决办法 |
| --- | --- | --- |
| `422 The parameter combination is not supported.` | 外层结构或素材角色不对，最常见的是 Kling `-v2v`、`-video-edit` 把视频放进了 `content[]` | 按该模型的示例写 |
| `422 this asset's upstream does not serve the requested model` | 素材不能用于这个模型（例如 `seedance-2-0-fast`） | 改传公开 URL |
| `400 may contain real person` | 公开 URL 的图片含真人 | 登记为素材，传 `AssetUri` |
| `400 The parameter content[1].image_url specified in the request is not valid` | `url` 不是可下载的 URL，例如 `/v1/files` 的 `an_…` | 传公开 URL 或 `AssetUri` |
| `400 missing content[1].image_url` | URL 放在内容块顶层 | 放进 `image_url: { "url": … }` |
| `400 Extra inputs are not permitted` | 扁平结构的模型收到不认识的字段 | 用该模型自己的字段名 |
| `400 invalid params, watermark is invalid (2013)` | 这个模型不支持 `watermark` | 删掉 `watermark` |

任务本身失败时，状态是 `failed`，原因在 `error`。

## 下一步

- [Seedance](https://atptoken.ai/zh-cn/docs/seedance-2-0.md) — Seedance 2.0 与 2.5 的模型选择、素材组合、参数与示例。
- [/v1/files](https://atptoken.ai/zh-cn/docs/files.md) — 上传供 chat 与 messages 请求使用的文件。媒体任务不能使用。
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 每个状态码代表什么、先检查什么。
