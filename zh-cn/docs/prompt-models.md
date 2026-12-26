# 提示词生成模型

> Source: https://atptoken.ai/zh-cn/docs/prompt-models/

`POST /omni/media/v1/prompts/generations/tasks`

提示词模型把一段简短的场景或动作描述，转成可以喂给图像或影片模型的 prompt。它们是非同步的：建立任务（`prm_…`）、轮询到状态终止，再读 `generated_prompt`。

## 模型

| 模型 ID | 输入 | 备注 |
| --- | --- | --- |
| `zimage-1.0-pro-prompt` | `input.payload.text` | 只有文字。 |
| `berry-0.2-pro-prompt` | `input.payload.text` + `input.payload.image` | `image` 必填：公开的 HTTPS 首帧网址。 |

## 计费

每个**成功交付**的任务计一次呼叫；失败的任务不计费。费率见[价格页](https://atptoken.ai/zh-cn/pricing/)。

## 请求

```
curl https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks \
  -H "Authorization: Bearer $ATP_API_KEY" -H "Content-Type: application/json" \
  -d '{ "model": "zimage-1.0-pro-prompt", "input": { "payload": { "text": "a cat leaps onto a windowsill at dusk" } } }'
```

状态、轮询、错误与完整请求格式见[提示词生成](https://atptoken.ai/zh-cn/docs/prompt/)。

## 下一步

- [提示词生成](https://atptoken.ai/zh-cn/docs/prompt/) — 建立、轮询与错误。
- [媒体模型](https://atptoken.ai/zh-cn/docs/media/) — 各媒体介面的比较。
