# 图像生成

> Source: https://atptoken.ai/zh-cn/docs/media-image/

`POST /omni/media/v1/images/generations/tasks`

图像生成是**异步**的，没有同步版本。流程分三步：创建任务（返回 `202` 和 `img_…` 任务 id）→ 轮询到终态 → 在 24 小时内下载 `data[].url`。客户端的 base URL 填 `https://api.atptoken.ai/omni/media/v1`，用项目（project）的 `atp-` 密钥验证。流程与视频生成一致。

- **输出是预签名 URL（`https://media-<env>.atptoken.ai/v/...`），有效期 24 小时**，不会内嵌 base64。需要保留就下载保存，不要把 URL 当作永久链接。
- 项目余额 ≤ 0 时，请求会被拒绝，返回 `402 insufficient_quota`。
- 可以传 `callback_url`，但**没有 webhook**，必须轮询。

> **先确认这把密钥能用哪些模型**
>
> 完整清单用 `GET https://api.atptoken.ai/v1/project/models` 查询，会列出这个项目能用的所有模型，包括文本、图像、视频和语音。`GET /v1/models` 只列 OpenAI 格式的对话模型，**图像模型不在里面**。项目没有权限的模型，创建任务时返回 `403`，不收费。

## 创建任务

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{ "model": "nano-banana-pro", "prompt": "an isometric paper-craft city at golden hour", "aspect_ratio": "16:9", "image_size": "2K" }'
# → 202 { "id": "img_..." }
```

返回 `202` 时**图片还没生成**，拿到的是任务 id。不确定用哪个模型时，先用 `nano-banana-pro`。

| 字段 | 类型 | 说明 |
|---|---|---|
| model | string · 必填 | 图像模型名称，例如 `nano-banana-pro`、`qwen-image-3.0`、`nano-banana-2` |
| prompt | string | 文字提示。大多数模型必填。只靠图像输入的模型（例如带 `face_image` 的 `face-swap`）可以不传。prompt 和输入图都没有时返回 `400` |
| 其他字段 | 取决于模型 | 除了 `model`，其余字段都**原样转发**给模型。各模型的字段见下一节 |

> **填错的字段不会报错，只会被忽略**
>
> 模型不认识的字段会被**直接忽略**：请求照样返回 `202`，也照样生成一张图，只是不是你要的效果。最常见的三种：
>
> - `size: "1024x1024"` 传给 `nano-banana*`：被忽略。要用 `image_size` + `aspect_ratio`。
> - `size` 放在顶层传给 `qwen-image-3.0`：被忽略。它只读 `parameters.size`。
> - `n: 4` 传给 `nano-banana*`：被忽略。要用 `num_images`。
>
> 要确认参数是否生效，请对比输出结果，不要只看状态码。反过来，模型**认识但不接受**的值会返回 4xx，报错信息会指出字段和合法值，照着改即可。

**幂等：** 因网络失败重试创建时，沿用同一个 `Idempotency-Key`；真正的新任务用新的 key。图像、视频、语音各用各的 key：同一个 key 先用于视频、再用于图像，会返回 `409`。

## 各模型的参数

各系列模型的参数，以及改图时输入图片放在哪里，见[图像模型](https://atptoken.ai/zh-cn/docs/image-models.md)。

## 轮询到终态

每 3–8 秒轮询一次。任务创建后立即可以查询：

```bash
curl https://api.atptoken.ai/omni/media/v1/images/generations/tasks/img_... \
  -H "Authorization: Bearer atp-..."
# → { "status": "succeeded", "data": [ { "url": "https://media-prod.atptoken.ai/v/image/...png?exp=...&sig=..." } ], "usage": { "prompt_tokens": 37, "completion_tokens": 7024, "total_tokens": 7061 } }
```

任务只有六种状态，其中四种是终态：

| 状态 | 终态 | 说明 |
| --- | --- | --- |
| `queued` | 否 | 已进入队列，继续轮询 |
| `running` | 否 | 正在生成，继续轮询 |
| `succeeded` | 是 | 有结果，在 `data[].url` |
| `failed` | 是 | 失败，原因在 `error` |
| `expired` | 是 | 结果已过期 |
| `cancelled` | 是 | 被取消 |

- **遇到四种终态都要退出循环。** 如果只等 `succeeded`，遇到 `failed` 会一直循环下去。
- **`succeeded` 不保证能拿到文件。** 超过 24 小时后，状态仍是 `succeeded`，但 `data[].url` 变成 `null`，并带有 `expired: true`。

  判断为 `succeeded` 后，还要检查 URL 是不是 `null`。过期后只能重新生成。
- `data` 是数组，一次生成多张时每张一个 URL，要遍历整个数组才能拿到全部图片。
- `usage` 返回 token 用量；`meters` 说明这次任务实际按什么计费（按张计费的模型没有 token，看 `meters`）。
- `failed` 任务带 `error` 对象（`code`、`message`；如果失败带有 HTTP 状态码，还有 `upstream_status`）。
- **参数值的错误可能在轮询时才出现。** `nano-banana` 系列、`gpt-image-2`、`qwen-image` 系列在创建时只检查请求结构，参数值不合法时，要到轮询才会变成 `failed`，例如 qwen-image 尺寸超出范围会返回 `{"code":"upstream_400","upstream_status":400,"message":"Image area must be between …"}`。`kling-*` 系列则在创建时就返回错误，状态码原样透传。
- **不能靠 `data[].url` 的扩展名判断格式**：结尾是 `.png` 的 URL，实际内容可能是 JPEG。如果格式会影响后续处理（例如再次上传或转换格式），请按文件内容（magic number）判断，不要依赖文件名。

| 方法 | 路径 | 操作 |
| --- | --- | --- |
| POST | /omni/media/v1/images/generations/tasks | 创建 |
| GET | /omni/media/v1/images/generations/tasks/{id} | 轮询；查不到或不属于你的项目返回 `404` |
| GET | /omni/media/v1/images/generations/tasks | 列出这个项目的任务 |
| DELETE | /omni/media/v1/images/generations/tasks/{id} | `queued` 会取消任务；已到终态的会删除记录；`running` 返回 `409`，不能取消 |

## Python 示例

最精简的创建和轮询流程：

```python
import os, time, uuid, requests

BASE = "https://api.atptoken.ai/omni/media/v1"
HEADERS = {
    "Authorization": f"Bearer {os.environ['ATP_API_KEY']}",
    "Content-Type": "application/json",
}

key = str(uuid.uuid4())  # one key per task; reuse it only to resend this request
resp = requests.post(
    f"{BASE}/images/generations/tasks",
    headers={**HEADERS, "Idempotency-Key": key},
    json={
        "model": "nano-banana-pro",
        "prompt": "a watercolor cat",
        "aspect_ratio": "1:1",
        "image_size": "1K",
        "output_format": "png",
    },
    timeout=60,
)
resp.raise_for_status()
task_id = resp.json()["id"]

while True:
    task = requests.get(
        f"{BASE}/images/generations/tasks/{task_id}", headers=HEADERS, timeout=60
    ).json()
    if task["status"] in ("succeeded", "failed", "cancelled", "expired"):
        break
    time.sleep(5)

if task["status"] != "succeeded":
    raise RuntimeError(task.get("error"))

for i, item in enumerate(task["data"]):
    if item.get("url") is None:  # signed URL expired after 24h (expired: true)
        raise RuntimeError("result expired; generate again")
    image = requests.get(item["url"], timeout=120).content  # signed URL, 24h TTL
    with open(f"result_{i}.png", "wb") as f:
        f.write(image)
```

## 按张计费怎么确定尺寸档位

计费档位取决于模型：

- **`nano-banana-pro`、`nano-banana-2`**：档位就是你传的 `image_size`（`1K`、`2K`、`4K`）。
- **`qwen-image-3.0` 系列**：档位由 `parameters.size` 决定（1k、2k、4k），`n` 每张都计费。
- **其他按张计费的模型**：按**实际交付的图片**的**最长边**确定档位：

| 最长边 | 档位 |
| --- | --- |
| ≤ 1024 px | `1K` |
| ≤ 2048 px | `2K` |
| 更大 | `4K` |

估算成本前要注意两点：

- **模型的默认输出可能比你以为的宽。** 例如 1408×768 的图片（约 110 万像素）最长边是 1408，所以按 `2K` 档计费，即使总像素更接近 1K 图。
- **部分模型会忽略请求里的 `size`**，始终返回原生分辨率。如果档位会影响你的成本，请读取返回图片的实际尺寸，不要默认参数已经生效。

只有实际交付的图片才计费，生成失败或上传未完成的不收费。如果某个模型的多个档位同价（Nano Banana、Nano Banana Pro），档位就不影响你付的金额。价格见[价格](https://atptoken.ai/zh-cn/docs/pricing-model.md)。

## 错误

遇到 4xx，要看报错信息，不要只看状态码：模型自己的 4xx 会原样透传，报错信息里通常已经写明字段和合法值。反馈问题时请附上响应的 `x-request-id`。

- 400 — 缺少 `model`，或 prompt 与输入图都没有。请按报错信息修正。
- 401 — `token_revoked`：密钥无效，**完全没带密钥也会返回这个错误**。先确认请求头真的发出去了。
- 402 — 两种来源：项目余额用完（`insufficient_quota`，不是临时限流，**不要重试**，充值后再发送）；或模型自己返回的 402，原样透传。
- 403 — `permission_denied`：这个模型限制访问，你的项目没有权限。不是密钥或余额的问题；请换一个模型，或请管理员授权。不收费。
- 404 — 轮询时：任务不存在或不属于这个项目。
- 409 — 创建时：这个 `Idempotency-Key` 已用于另一个媒体端点的任务，请换一个。取消时：任务正在 `running`，不能取消；或费用还在结算，稍后再试。
- 422 — 这个模型没有可用容量（请换一个模型）；或模型自己返回的 `validation_error`，会指出字段和合法值。
- 429 — 模型限流。响应的 `retryable` 会告诉你能不能重试；可以的话，退避后重试。
- 500 — 模型自己返回的 5xx，原样透传。
- 502 — 没有收到模型的响应（超时、连接失败、无法解析）。可以重试。
- 503 — 创建时：任务无法进入队列，或 `balance_check_unavailable`（**余额读取失败，不是余额不足**，请求没有开始、没有扣款），两种都可以重试。取消时：没有取消成功，任务照常计费，请再取消一次。

## 下一步

- [/v1/files](https://atptoken.ai/zh-cn/docs/files.md) — 上传供 chat 与 messages 请求使用的文件。媒体任务不能使用。
- [视频生成](https://atptoken.ai/zh-cn/docs/media-video.md) — 视频模型用的是同一套任务流程。
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 每个状态码代表什么、先检查什么。
