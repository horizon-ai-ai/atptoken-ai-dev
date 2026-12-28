# 把 Dify 和 n8n 接入 ATP

> Source: https://atptoken.ai/zh-cn/docs/platforms/

Dify、n8n 这类工具不用写代码，在界面上就能搭建 AI 应用和工作流。接入方式和 SDK 一样：把工具里的 OpenAI 兼容供应商指向 Gateway，就能使用项目（project）里 OpenAI 格式的对话模型。所有工具共用一把密钥、一张账单。

> **这一页也有纯 markdown 版本**
>
> 任意文档网址后面加上 `.md` 就是纯文本版：`https://atptoken.ai/docs/platforms.md`，方便把整页内容发给 AI 助手。

## 开始之前

不管用哪个工具，都要填这三项：

- **Base URL**：填 `https://api.atptoken.ai/v1`。要带 `/v1`，后面不要加 `/chat/completions`。
- **API 密钥**：`atp-…` 开头的项目密钥。
- **Model**：`GET /v1/models` 返回的任意一个模型 ID。

`GET /v1/models` 列的是 OpenAI 格式端点（`/v1/chat/completions` 与 `/v1/responses`）的对话模型。配置 OpenAI 兼容供应商时从这里选。项目可用的模型可能不止这些：`claude-*`（用 `/v1/messages`）、用 Gemini 端点的模型，以及媒体、向量、决策与提示词模型都不在里面。完整清单用 `GET /v1/project/models` 查。

各工具的区别在于能不能自动读取模型清单：

| 工具 | 设置位置 | 模型清单 |
|---|---|---|
| Dify | Settings → Model Providers | 手动逐个添加 |
| n8n | OpenAI credential 的 Base URL 字段 | 从 `GET /v1/models` 自动读取（只有 OpenAI 格式的对话模型） |

如果你要接的是 Claude Code、Codex、Cline 这类编程智能体，请看[把编程智能体接入 ATP](https://atptoken.ai/zh-cn/docs/agents.md)。

## 接入 Dify

在插件市场（Marketplace）安装 **OpenAI-API-compatible** 模型供应商，然后在它的卡片上点击 **Add Model**，填写以下字段：

| 字段 | 值 |
|---|---|
| Model Name | `GET /v1/models` 返回的模型 id |
| API Key | 你的 `atp-…` 密钥 |
| API Base URL | `https://api.atptoken.ai/v1` |
| Model context size | 该模型实际的上下文长度 |
| Upper bound for max tokens | 该模型实际的输出上限 |
| Function Call Type | 需要智能体调用工具时选 `Tool Call` |
| Vision Support | 支持图片输入的模型选 `Support` |

接好后表现不符合预期，多半是因为两个默认值。**Model context size 默认只有 4096**，超过会直接截断，而且不提示，所以每个模型都要按实际长度填写。**Function Call Type 默认是 `no_call`**，此时 Dify 不会发送 tools 数组，用这个模型创建的智能体不会调用任何工具，也不报错。

Dify 不会去读 `GET /v1/models`，每个模型都要单独点一次 Add Model。先请求这个端点，再按返回的清单逐个添加。

Dify Cloud 和自部署版的设置方式相同。

## 接入 n8n

n8n 使用内置的 **OpenAI** 凭证（credential）。新建一个凭证，在 **Add option** 里把 **Base URL** 设成 `https://api.atptoken.ai/v1`，在 **API Key** 里粘贴 `atp-…` 密钥。

之后模型下拉菜单会通过这个 base URL 读取 `GET /v1/models`，自动列出项目里 OpenAI 格式的对话模型，不用手动添加。用别的端点的模型不会出现在菜单里，包括 `claude-*`、用 Gemini 端点的模型，以及媒体、向量、决策与提示词模型。

使用时，在 **AI Agent** 或 **Basic LLM Chain** 节点下面添加一个 **OpenAI Chat Model** 子节点，选择这个凭证。

> **要用 AI Agent 节点，不要用 OpenAI 节点的 Message a model**
>
> OpenAI 节点自己的 `Message a model` 动作，配自定义 Base URL 时有一个尚未修复的问题：凭证测试能通过，实际执行却返回 `404`。请改用 `AI Agent` 加 `OpenAI Chat Model` 子节点。

找不到 Base URL 字段时，请到凭证里找，不在节点上：n8n 后来的版本隐藏了节点上的这个字段。n8n 官方文档没有写到它，它在凭证界面的 **Add option** 里。

n8n Cloud 和自部署版的行为相同。

## 故障排查

- **`401 token_revoked`**：密钥没填、填错或已撤销。先检查密钥字段。
- **`403`，内容是 JSON**：密钥所属的项目没有启用这个模型。到控制台的“资源”里给项目启用。被拒的请求不收费。
- **`403`，内容是 HTML 页面**：base URL 少了 `/v1`。改成 `https://api.atptoken.ai/v1`。
- **`422`**：这个模型要通过别的端点调用（例如 `/v1/messages`），OpenAI 兼容供应商调用不到；报错信息会给出正确的端点。
- **`404`**：`/v1` 出现了两次，或者 Base URL 已经以 `/chat/completions` 结尾，工具又拼接了一次。
- **模型菜单是空的**：Dify 不会自动列出模型，要逐个添加。n8n 的下拉菜单读的是 `GET /v1/models`，为空有两种可能：密钥或 base URL 有误，或者项目没有启用任何 OpenAI 格式的对话模型。可以用 `GET /v1/project/models` 对照。
- **工具没有被调用**：检查 Dify 的 `Function Call Type` 是不是还是 `no_call`。

## 下一步

- [把编程智能体接入 ATP](https://atptoken.ai/zh-cn/docs/agents.md) — Claude Code、Codex 与其他终端智能体
- [管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys.md) — 接入共用工具之前，先把密钥限定在单个项目
- [点数如何运作](https://atptoken.ai/zh-cn/docs/credits.md) — 这些工具的用量怎么计费
