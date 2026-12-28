# 提示词生成模型

> Source: https://atptoken.ai/zh-cn/docs/prompt-models/

`POST /omni/media/v1/prompts/generations/tasks`

提示词模型把一段简短的场景或动作描述，转成图像或视频模型用的提示词。调用是异步的：创建任务（`prm_…`），轮询到终态，再读取 `generated_prompt`。

## 模型

| 模型 ID | 输入 | 备注 |
| --- | --- | --- |
| `zimage-1.0-pro-prompt` | `input.payload.text` | 只需要文本。 |
| `berry-0.2-pro-prompt` | `input.payload.text` + `input.payload.image` | `image` 必填：首帧图片的公开 HTTPS URL。 |

## 计费

每个**成功交付**的任务计一次调用；失败的任务不计费。费率见[价格页](https://atptoken.ai/zh-cn/pricing/)。

## 请求

```bash
curl https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks \
  -H "Authorization: Bearer $ATP_API_KEY" -H "Content-Type: application/json" \
  -d '{ "model": "zimage-1.0-pro-prompt", "input": { "payload": { "text": "a cat leaps onto a windowsill at dusk" } } }'
```

状态、轮询、错误与完整请求格式见[提示词生成](https://atptoken.ai/zh-cn/docs/prompt.md)。

## 下一步

- [提示词生成](https://atptoken.ai/zh-cn/docs/prompt.md) — 创建、轮询与错误。
- [媒体模型](https://atptoken.ai/zh-cn/docs/media.md) — 各类媒体模型的端点和计费单位对比。
