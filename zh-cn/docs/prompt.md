# 提示词生成

> Source: https://atptoken.ai/zh-cn/docs/prompt/

`POST /omni/media/v1/prompts/generations/tasks`

提示词生成把一小段场景或动作的描述，变成可以交给图像或影片模型的提示词。它是**非同步**的：先建立任务（回 `202` 与 `prm_…` 任务 ID），轮询到状态进入终态，再读取 `generated_prompt`。结果只有文字，不会产生文件。

- 项目余额 ≤ 0 时，请求会被拒绝并回 `402 insufficient_quota`。
- 文字就留在任务上，没有签章网址，也没有下载期限。
- 请求内容会照你送的样子转发给模型，只替换 `model`。

> **先确认这把密钥能用哪些模型**
>
> 用同一把密钥呼叫 `GET /v1/project/models`。不在项目允许清单上的模型，建立任务会回 `403`，不收费。

## 建立任务

```
curl https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "zimage-1.0-pro-prompt",
    "input": { "payload": { "text": "A cat playing in a sunny garden." } }
  }'
# → 202 { "id": "prm_..." }
```

回 `202` 代表**提示词还没产生**。你拿到的是任务 ID，不是文字。

| 栏位 | 型别 | 说明 |
|---|---|---|
| model | string · 必填 | 项目清单上的提示词模型 ID。 |
| input.payload.text | string · 必填 | 要描述的场景或动作。 |
| input.payload.image | string | 首帧图片网址，只有需要它的模型才填。必须是公开的 HTTPS 连结，本机文件与需要登录的连结无法读取。 |

有些提示词模型只读 `text`，有些还要求 `image`。模型要求而你没送的栏位，会以失败任务回来，`error` 会指出栏位名称。

### 模型

| 模型 | 输入 | 说明 |
|---|---|---|
| `zimage-1.0-pro-prompt` | `text` | 只需要文字。 |
| `berry-0.2-pro-prompt` | `text` + `image` | `image` 必填：公开的 HTTPS 首帧图片网址。 |

模型名称以项目清单上显示的为准。需要图片的模型示例：

```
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

**幂等键：** 网络失败后重试建立任务时，沿用同一个 `Idempotency-Key`；真正不同的任务用新的键。图像、影片、语音与提示词任务各用各的键。

## 轮询到终态

每 2–5 秒轮询一次。任务一建立就看得到：

```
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

| 状态 | 终态 | 意义 |
| --- | --- | --- |
| `queued` | 否 | 排队中，继续轮询 |
| `running` | 否 | 生成中，继续轮询 |
| `succeeded` | 是 | 文字在 `generated_prompt` |
| `failed` | 是 | 失败，原因在 `error` |
| `expired` | 是 | 任务在完成前就超过时限 |
| `cancelled` | 是 | 已取消 |

- **四种终态都要跳出回圈。** 只等 `succeeded` 的回圈，遇到 `failed` 永远不会结束。
- `failed` 的任务带有 `error` 物件，内含 `code` 与 `message`。
- `generated_prompt` 只会出现在 `succeeded`。

| 方法 | 路径 | 动作 |
| --- | --- | --- |
| POST | /omni/media/v1/prompts/generations/tasks | 建立 |
| GET | /omni/media/v1/prompts/generations/tasks/{id} | 轮询；找不到或不属于你的项目回 `404` |
| GET | /omni/media/v1/prompts/generations/tasks | 列出这个项目的任务 |
| DELETE | /omni/media/v1/prompts/generations/tasks/{id} | `queued` 会被取消；`running` 回 `409`，无法取消 |

## 计费

提示词任务每次呼叫收一笔固定金额，而且只在成功时收。失败、逾时或取消的任务不收费，轮询也不收费。价格见[定价](https://atptoken.ai/zh-cn/docs/pricing-model/)。

## 错误

请读 4xx 的消息，不要只看状态码。模型自己的 4xx 会原样转出，消息通常会指出栏位与合法值。

- 400 — 缺少 `model`，或 `input.payload.text` 缺少或是空的。
- 401 — API 密钥缺少或无效。
- 402 — `insufficient_quota`：项目余额已用完。请先充值，不要重试。
- 403 — 模型不在你项目的允许清单上。不收费。
- 404 — 轮询时：任务不存在，或不属于你的项目。
- 409 — 建立时：这个 `Idempotency-Key` 已属于另一个媒体介面上的任务。取消时：任务正在 `running`。
- 422 — 这个模型对你的项目不是提示词模型。请检查模型名称与项目的存取权限。
- 503 — 任务无法排入伫列。可以重试。

## 下一步

- [图像生成](https://atptoken.ai/zh-cn/docs/media-image/) — 图像模型使用相同的任务流程。
- [影片生成](https://atptoken.ai/zh-cn/docs/media-video/) — 把产生的提示词交给影片模型。
- [错误码](https://atptoken.ai/zh-cn/docs/errors/) — 每个状态码的意义与先检查什么。
