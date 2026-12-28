# 提示词生成

> Source: https://atptoken.ai/zh-cn/docs/prompt/

`POST /omni/media/v1/prompts/generations/tasks`

提示词生成把一小段场景或动作的描述，变成可以交给图像或视频模型的提示词。它是**异步**的：先创建任务（返回 `202` 和 `prm_…` 任务 ID），轮询到终态，再读取 `generated_prompt`。结果只有文本，不生成文件。

- 项目余额 ≤ 0 时，请求会被拒绝，返回 `402 insufficient_quota`。
- 生成的文本保存在任务里，没有预签名 URL，也没有下载期限。
- 请求内容会原样转发给模型，只替换 `model`。

> **先确认这把密钥能用哪些模型**
>
> 用同一把密钥调用 `GET /v1/project/models`。项目没有启用的模型，创建任务时返回 `403`，不收费。

## 创建任务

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

返回 `202` 时，**提示词还没有生成**，拿到的只是任务 ID。

| 字段 | 类型 | 说明 |
|---|---|---|
| model | string · 必填 | 项目清单上的提示词模型 ID。 |
| input.payload.text | string · 必填 | 要描述的场景或动作。 |
| input.payload.image | string | 首帧图片 URL，只有要求图片的模型才填。必须是公开的 HTTPS 链接，本地文件和需要登录的链接读取不到。 |

有些提示词模型只读 `text`，有些还要求 `image`。缺少模型要求的字段时，任务会失败，`error` 里会写明缺哪个字段。

### 模型

| 模型 | 输入 | 说明 |
|---|---|---|
| `zimage-1.0-pro-prompt` | `text` | 只需要文本。 |
| `berry-0.2-pro-prompt` | `text` + `image` | `image` 必填：首帧图片的公开 HTTPS URL。 |

模型名称以项目的模型清单为准。需要图片的模型示例：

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

**幂等：** 网络失败后重试创建任务时，沿用同一个 `Idempotency-Key`；新任务用新的 key。图像、视频、语音和提示词任务的 key 互不通用。

## 轮询到终态

每 2–5 秒轮询一次。任务创建后立即可以查询：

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

一共六种状态，其中四种是终态：

| 状态 | 终态 | 含义 |
| --- | --- | --- |
| `queued` | 否 | 排队中，继续轮询 |
| `running` | 否 | 生成中，继续轮询 |
| `succeeded` | 是 | 已生成，文本在 `generated_prompt` |
| `failed` | 是 | 失败，原因在 `error` |
| `expired` | 是 | 超过时限仍未完成 |
| `cancelled` | 是 | 已取消 |

- **四种终态都要跳出循环。** 只等 `succeeded` 的循环，遇到 `failed` 永远不会结束。
- `failed` 的任务带有 `error` 对象，包含 `code` 和 `message`。
- `generated_prompt` 只在 `succeeded` 时返回。

| 方法 | 路径 | 动作 |
| --- | --- | --- |
| POST | /omni/media/v1/prompts/generations/tasks | 创建 |
| GET | /omni/media/v1/prompts/generations/tasks/{id} | 轮询；任务不存在或不属于你的项目时返回 `404` |
| GET | /omni/media/v1/prompts/generations/tasks | 列出这个项目的任务 |
| DELETE | /omni/media/v1/prompts/generations/tasks/{id} | `queued` 的任务会被取消；`running` 的任务不能取消，返回 `409` |

## 计费

提示词任务每次成功调用收一笔固定费用。失败、超时或取消的任务不收费，轮询也不收费。价格见[价格](https://atptoken.ai/zh-cn/docs/pricing-model.md)。

## 错误

遇到 4xx 要看报错信息，不要只看状态码。模型返回的 4xx 会原样转发，信息里通常会写明字段和可用值。

- 400 — 缺少 `model`，或者 `input.payload.text` 缺失或为空。
- 401 — API 密钥缺少或无效。
- 402 — `insufficient_quota`：项目余额已用完。请先充值，不要重试。
- 403 — 项目没有启用这个模型。不收费。
- 404 — 轮询时：任务不存在，或不属于你的项目。
- 409 — 创建时：这个 `Idempotency-Key` 已属于另一个媒体端点上的任务。取消时：任务正在 `running`，或费用还在结算，稍后再试。
- 422 — 这个模型不是你的项目能用的提示词模型。请检查模型名称和项目的模型权限。
- 503 — 创建时：任务没能进入队列，可以重试。取消时：没有取消成功，任务照常计费，请再取消一次。

## 下一步

- [图像生成](https://atptoken.ai/zh-cn/docs/media-image.md) — 图像模型的任务流程和这里相同。
- [视频生成](https://atptoken.ai/zh-cn/docs/media-video.md) — 用生成的提示词创建视频任务。
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 每个状态码的含义，以及先检查什么。
