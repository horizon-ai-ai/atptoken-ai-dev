# 查询 API 密钥能用哪些模型

> Source: https://atptoken.ai/zh-cn/docs/models/

`GET /v1/project/models`

`GET /v1/project/models` 返回密钥所属项目能填进 `body.model` 的全部模型 ID，文本、图像、视频、语音、向量、决策、提示词模型都在里面。本页其他清单各自只列一种格式的模型。模型 ID 以这一份为准，不要从宣传页或供应商后台复制名称。

> **能用哪些模型由项目决定**
>
> 每把密钥只属于一个项目，用的是这个项目的模型权限。同一组织下，不同项目启用的模型可能不同。调用没启用的模型，创建请求时就返回 `403`，不收费。

## 完整清单：GET /v1/project/models

```curl
curl https://api.atptoken.ai/v1/project/models \
  -H "Authorization: Bearer $ATP_API_KEY"
```

#### 响应

```json
{
  "data": [
    { "id": "gpt-5.5" },
    { "id": "claude-opus-4-8" },
    { "id": "seedance-2-0" },
    { "id": "text-embedding-3-small" }
  ]
}
```

- 每条记录只有 `id`。这份清单只说明**能调用什么**，不说明**用哪个端点调用**：对话模型和异步的视频模型列在一起，没有标记区分。
- 只能查密钥所属的项目。没有路径参数，所以查不到别的项目。
- 项目没有启用任何模型时，返回 `200` 和 `{"data": []}`。
- 列在清单上，说明项目有权限调用这个模型，不保证当下有供应商可用。没有可用供应商时，请求会返回路由错误。

## 每个模型用哪个端点调用

清单里不写端点，请查这张表。

| 模型 | 调用的端点 |
|---|---|
| `claude-*` | [/v1/messages](https://atptoken.ai/zh-cn/docs/messages.md) |
| Gemini 文本模型 | [:generateContent 与 :streamGenerateContent](https://atptoken.ai/zh-cn/docs/gemini.md) |
| 其他文本模型（GPT、DeepSeek、Kimi、GLM、Qwen） | [/v1/chat/completions](https://atptoken.ai/zh-cn/docs/chat.md) 或 `/v1/responses` |
| 视频、图像、语音模型 | `/omni/media/v1/` 下的[任务端点](https://atptoken.ai/zh-cn/docs/media.md) |
| 向量模型 | [/v1/embeddings](https://atptoken.ai/zh-cn/docs/embeddings.md) |
| 决策模型 | [/typesafe/v1/systemone](https://atptoken.ai/zh-cn/docs/decision.md) |
| 提示词模型，例如 `zimage-1.0-pro-prompt` | [提示词端点](https://atptoken.ai/zh-cn/docs/prompt.md) `/omni/media/v1/prompts/generations/tasks` |

## 各格式自己的清单

OpenAI 与 Gemini 两种格式各有一个清单端点。会自动读取模型清单的 SDK 和工具，读的就是这两个。

| 清单 | 列出什么 | 格式 |
|---|---|---|
| `GET /v1/models` | `/v1/chat/completions` 与 `/v1/responses` 的文本模型（OpenAI 的清单端点） | `{"object":"list","data":[{"id":…}]}` |
| `GET /v1beta/models` | `:generateContent` 与 `:streamGenerateContent` 的文本模型（Gemini） | `{"models":[{"name":"models/<id>",…}]}` |

两份清单都不包含 `claude-*`、媒体、向量、决策和提示词模型。

Gateway 没有另外提供 Anthropic 格式的清单端点。Anthropic SDK 的 `models.list()` 请求的是 `/v1/models`，格式兼容，所以不会报错，但清单里看不到 Claude 模型。

Gemini 客户端如果固定用 `apiVersion: "v1"`，会从 `/v1/models` 取清单；它的响应里也带有 Gemini 格式的 `models` 清单，见 [Gemini](https://atptoken.ai/zh-cn/docs/gemini.md)。

#### GET /v1/models 的响应

```json
{
  "object": "list",
  "data": [
    { "id": "gpt-5.5", "object": "model", "created": 1700000000, "owned_by": "llm-gateway" },
    { "id": "deepseek-v4-flash", "object": "model", "created": 1700000000, "owned_by": "llm-gateway" }
  ]
}
```

## 模型和端点不匹配时会收到什么

文本模型请求了别的格式的文本端点，会返回 `422`，报错信息会给出正确的端点：

```text
this model is not served on this endpoint; it is available on /v1/messages
```

媒体或向量模型请求了对话端点，会返回 `503` 和 `no providers configured for this model`。重试没有用，请从上面的表里查正确的端点。

项目没启用的模型，创建请求时返回 `403`，不收费。请以 `GET /v1/project/models` 为准，不要看各格式的清单：这份清单里也没有的话，请项目管理员在控制台的“资源”里启用。

## 平台目录与项目权限

平台目录和项目可用模型为什么要分开管理，见[模型目录里有的模型，为什么调用还是返回 403](https://atptoken.ai/zh-cn/blog/model-catalog-vs-access-control/)。完整的落地步骤见 [AI 治理清单](https://atptoken.ai/zh-cn/blog/ai-governance-checklist/)。

### 模型权限怎么运作

_(模型列表请见 https://atptoken.ai/zh-cn/models/)_

## 下一步

- [工作区与项目](https://atptoken.ai/zh-cn/docs/resources.md) — 在“资源”里给项目启用模型。
- [/v1/chat/completions](https://atptoken.ai/zh-cn/docs/chat.md) — 用项目已启用的模型 ID 发送请求。
- [模型目录](https://atptoken.ai/zh-cn/docs/console-api-models.md) — 用控制台 API 获取整个平台的模型清单，按模态分类。
