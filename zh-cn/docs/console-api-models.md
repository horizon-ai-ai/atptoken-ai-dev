# 模型目录

> Source: https://atptoken.ai/zh-cn/docs/console-api-models/

`GET /api/video/models`

七个目录端点，每种模态一个，返回平台上已启用（active）的 `unifiedModelName` 列表，已去除重复并按字母排序。

## 各模态的目录端点

| 端点 | 模态 |
|---|---|
| `GET /api/chat/models` | 对话、文本 |
| `GET /api/image/models` | 图像生成 |
| `GET /api/video/models` | 视频生成 |
| `GET /api/audio/models` | 语音（TTS） |
| `GET /api/embedding/models` | 向量（Embedding） |
| `GET /api/decision/models` | 决策 |
| `GET /api/prompt/models` | 提示词生成 |

## 平台目录和项目可用模型的区别

这几个端点列的是**平台上存在**的模型。*你的密钥*能调用哪些，取决于项目（project）的模型权限。请用 `atp-` 密钥调用 [`GET https://api.atptoken.ai/v1/project/models`](https://atptoken.ai/zh-cn/docs/models.md) 查询，项目能调用的模型都会列出来，包括媒体模型。

## 下一步

- [查询 API 密钥能用哪些模型](https://atptoken.ai/zh-cn/docs/models.md) — 用 `atp-` 密钥查询模型 ID。
- [资源与成员](https://atptoken.ai/zh-cn/docs/console-api-resources.md) — 项目详情里有该项目的可用模型。
- [媒体模型](https://atptoken.ai/zh-cn/docs/media.md) — 图像、视频、语音与向量模型怎么计费。
