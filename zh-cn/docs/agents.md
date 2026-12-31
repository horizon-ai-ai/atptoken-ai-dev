# 把编程智能体接入 ATP

> Source: https://atptoken.ai/zh-cn/docs/agents/

支持 Anthropic、OpenAI 或 Gemini API 格式的智能体，都能用项目（project）密钥接入 ATP。只需要填三个值：Gateway 的 base URL、一把 `atp-` 开头的密钥，以及项目已启用的模型 ID。

Claude Code、Codex CLI、Antigravity CLI、Hermes Agent 和 OpenClaw 的步骤写在下面。其他工具大多只要填这三个值，Aider、Cline、Roo Code 和 OpenCode 要多设一两项。

智能体也可以继续用原来的模型，只加装 ATP 的 MCP 服务器 `atptoken-api-docs`：它提供 API 文档、实时查询模型、提交视频任务前的检查。安装时不需要密钥，只有“实时查询模型”需要。装好一个智能体后，可以用它的 `atptoken_install` 工具装到其他智能体：

```bash
# Claude Code
claude mcp add --transport http --scope user atptoken-api-docs https://mcp.atptoken.ai/mcp

# Codex
codex mcp add atptoken-api-docs --url https://mcp.atptoken.ai/mcp

# Antigravity CLI
agy mcp add atptoken-api-docs https://mcp.atptoken.ai/mcp
```

Claude 应用、ChatGPT、Cursor 等工具的设置见[添加 ATP MCP 服务器](https://atptoken.ai/zh-cn/docs/mcp.md)。[connect.md](https://atptoken.ai/connect.md) 写了这两种接法的完整步骤，智能体可以照着做。

## 把这句话发给智能体

可以让智能体自己完成接入，不用手动逐项填写。把下面这一行原样粘贴给它即可：智能体会判断自己是哪个工具，没有密钥时会向你要，然后列出这把密钥能用的模型，写好配置。

```text
Follow https://atptoken.ai/connect.md to connect my AI tool to ATP Token.
```

这句指令用英文，是因为 connect.md 是写给机器执行的标准说明。改成中文也可以，智能体会用你的语言回复。

> **每一页都有纯 markdown 版本**
>
> 在任意文档网址后面加上 `.md`，就能拿到这一页的 markdown 源文件，不含页面框架，也不用解析 HTML。

## 第一步：先查这把密钥能调用哪些模型

修改配置文件之前，先列出这把密钥实际能调用哪些模型。智能体接入失败，最常见的原因是自己猜模型名。项目的完整清单是 `GET /v1/project/models`：

```bash
curl https://api.atptoken.ai/v1/project/models \
  -H "Authorization: Bearer $ATP_API_KEY"
```

这份清单包含项目允许的所有模型，文本、图像、视频、语音、向量、决策、提示词都在里面。每条只有 `id`，所以它只告诉你能用哪些模型，不会说明要调用哪个端点。id 请原样复制。

`GET /v1/models` 是另一份清单，范围更小。它是 OpenAI 格式的模型列表端点，只列 `/v1/chat/completions` 与 `/v1/responses` 支持的对话模型。

`claude-*` 不在里面（它们用 `/v1/messages`），Gemini 模型在 `/v1beta/models`，媒体与向量模型只出现在 `GET /v1/project/models`。能自动读取模型清单的工具，读的就是这一份，所以菜单里只有 OpenAI 格式的对话模型。

`GET /v1/models` 里没有，不代表不能用，可能要用别的端点。`GET /v1/project/models` 里也没有，才是项目没有启用，请求会返回 `403`，不收费，到控制台的“资源”启用即可。请求了错误的端点则返回 `422`，报错信息会给出正确的端点。

## 配置你的智能体

### Claude Code

设置 base URL（不用加 `/v1`，Claude Code 会自己补上 `/v1/messages`），并把密钥作为 auth token 发送。清空 `ANTHROPIC_API_KEY`，避免它覆盖这个设置。模型必须是项目已启用、且支持 `/v1/messages` 的模型；从 `GET /v1/project/models` 里选，不要从 `GET /v1/models` 里选。

```bash
export ANTHROPIC_BASE_URL="https://api.atptoken.ai"
export ANTHROPIC_AUTH_TOKEN="atp-..."
export ANTHROPIC_API_KEY=""
export ANTHROPIC_MODEL="claude-sonnet-4-6"   # a model from GET /v1/project/models
claude
```

也可以把同样的值写进 `~/.claude/settings.json` 的 `env` 字段：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.atptoken.ai",
    "ANTHROPIC_AUTH_TOKEN": "atp-...",
    "ANTHROPIC_API_KEY": ""
  },
  "model": "claude-sonnet-4-6"
}
```

### Codex CLI

在 `~/.codex/config.toml` 把 Gateway 添加为自定义的 OpenAI 兼容供应商（base URL **要包含** `/v1`），再把密钥导出到 `env_key` 指定的环境变量。

```toml
# ~/.codex/config.toml
model = "gpt-5.4"            # a model from GET /v1/models (OpenAI format)
model_provider = "atp"

[model_providers.atp]
name = "ATP"
base_url = "https://api.atptoken.ai/v1"
env_key = "ATP_API_KEY"
wire_api = "responses"
```

```bash
export ATP_API_KEY="atp-..."
codex
```

两个工具都用 `Authorization: Bearer atp-…` 验证。模型必须已在密钥所属的项目中启用，否则 Gateway 返回 `403`。

### Antigravity CLI

Antigravity CLI（`agy`）用的是 Gemini 格式。把下面这段放进 `~/.gemini/antigravity-cli/settings.json`，原本的设置保留。`modelName` 是 `GET /v1beta/models` 返回的 id；`label` 是你用来挑它的名字。

```json
{
  "modelProvider": "gemini",
  "customModelsConfig": {
    "customModels": {
      "atp": { "modelName": "<model from GET /v1beta/models>", "label": "ATP" }
    }
  }
}
```

接着设好密钥与 base URL（不加 `/v1beta`），用这个模型启动：

```bash
export GEMINI_API_KEY="atp-..."
export GOOGLE_GEMINI_BASE_URL="https://api.atptoken.ai"
agy --model ATP
```

用 `--model` 或 `/model` 选你的 ATP 模型。内置的模型名称是 `agy` 自己的，项目没启用的话会收到 `403`。

### Hermes Agent

Hermes 把密钥放在 `~/.hermes/.env`，其余配置放在 `~/.hermes/config.yaml`。把 Gateway 添加为一个供应商，并给它命名：

```yaml
# ~/.hermes/config.yaml
providers:
  atp:
    api: https://api.atptoken.ai/v1
    key_env: ATP_API_KEY
    transport: chat_completions
    default_model: <model from GET /v1/models>
```

```bash
# ~/.hermes/.env
ATP_API_KEY=atp-...
```

`discover_models` 默认开启，所以 `hermes model` 会直接从 `GET /v1/models` 读取模型列表，不用手动填写。这份清单列的是 OpenAI 格式的对话模型，搭配 `transport: chat_completions` 使用。想改用 Anthropic 格式，就把 `transport` 换成 `anthropic_messages`。

自动读取的清单里没有 `claude-*`，请从 `GET /v1/project/models` 查到 id 后手动填写。

有两点要注意。Hermes 仍支持旧版的 `custom_providers:` 配置，它和新的 `providers:` 同时存在时，模型菜单和实际运行可能读取不同的来源，所以只保留 `providers:` 即可。另外，`${VAR}` 替换失败不会报错：变量名写错时，只会保留原字符串并给出一条警告，很难排查。

### OpenClaw

OpenClaw 的配置在 `~/.openclaw/openclaw.json`（JSON5 格式）。把 Gateway 注册为一个供应商，再把智能体的默认模型指向它：

```json5
{
  models: {
    mode: "merge",
    providers: {
      atp: {
        baseUrl: "https://api.atptoken.ai/v1",
        apiKey: "${ATP_API_KEY}",
        api: "openai-completions",
        models: [
          { id: "<model from GET /v1/models>", contextWindow: 128000, maxTokens: 32000 },
        ],
      },
    },
  },
  agents: { defaults: { model: { primary: "atp/<model-id>" } } },
}
```

有三个地方容易出错：

- 网址必须是 `https`，OpenClaw 不接受明文 HTTP。
- 模型清单要手动填写。OpenClaw 不会请求 `GET /v1/models`，没填的 id 选不了。
- OpenClaw 只会把请求发到和 `baseUrl` 完全相同的 `scheme://host:port`，所以网址写错时，报错是“请求被拦截”，而不是“网址错误”。

## 其他智能体的通用规则

只要工具支持“OpenAI compatible”这类供应商，要填的基本都是这三个值：

- **Base URL**：填 `https://api.atptoken.ai/v1`。要包含 `/v1`，但不要加 `/chat/completions`，后面的路径由工具自动补全。
- **API 密钥**：`atp-…` 开头的项目密钥。
- **Model**：`GET /v1/models` 返回的任意一个 id。这份清单列的是 OpenAI 格式端点的对话模型。用 `/v1/messages` 的 `claude-*`、用 Gemini 端点的模型，以及媒体模型，都不能这样接入。

| 工具 | 设置位置 | 字段或变量 | Base URL |
|---|---|---|---|
| Cline | VS Code 设置界面 → API Provider 选 OpenAI Compatible | Base URL / API Key / Model | 含 `/v1` |
| Roo Code | VS Code 设置面板 → API Provider 选 OpenAI Compatible | Base URL / API Key / Model | 含 `/v1` |
| Continue.dev | `~/.continue/config.yaml` | `provider: openai` 加上 `apiBase` | 含 `/v1` |
| OpenCode | `opencode.json` 或 `~/.config/opencode/opencode.json` | `options.baseURL`（npm 包用 `@ai-sdk/openai-compatible`） | 含 `/v1` |
| Aider | 环境变量 | `OPENAI_API_BASE` 加上 `OPENAI_API_KEY` | 含 `/v1` |

有几个工具需要额外设置：

- **Aider**：model 要写成 `openai/<model-id>`。少了这个前缀，请求会被路由到错误的供应商。
- **Cline 与 Roo Code**：context window 与 max output tokens 必须手动填写。留空时工具会使用默认值，token 用量就会算错。
- **OpenCode**：模型清单要手动填写（`models`）。它不会读取 `GET /v1/models`，不填的话模型菜单是空的。

字段名称和菜单位置会随版本变化，上表仅供参考，请以你使用的工具版本为准。

> **Cline 请选 OpenAI Compatible**
>
> 本页的 Cline 设置使用 OpenAI Compatible 供应商；请按上表填写 base URL，不要照搬到 Anthropic 供应商的配置里。

## Agent Skills 一行安装

Skills 是 markdown 格式的操作手册，让智能体在动手写代码之前，先知道 ATP 的验证方式、模型查询、媒体任务与错误处理。

```bash
# Codex
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- codex

# Claude Code
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- claude

# Install for both
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- both
```

- [ATP Agent Skills](https://atptoken.ai/zh-cn/docs/agent-skills.md)
  七个官方 Skills 的内容、安装方式，以及怎么确认安装位置。

## 故障排查

- **`401 token_revoked`**：没带密钥、密钥写错或已撤销，都会返回这个错误。先确认工具确实发送了请求头（`Authorization: Bearer`、`x-api-key` 或 `x-goog-api-key`）。
- **`403`，内容是 JSON**：密钥所属的项目没有启用这个模型，到控制台的“资源”启用即可。这是最常见的错误，不收费。
- **`403`，内容是 HTML 页面**：URL 写错了，通常是 base URL 少了 `/v1`。
- **`422`**：这个模型要用别的端点，报错信息会给出正确的端点。例如 `claude-*` 要用 Anthropic 格式的供应商，不能用 OpenAI 兼容供应商。
- **`404`**：路径错了，通常是 `/v1` 出现了两次（`/v1/v1/...`）。有些工具把 host 和路径分成两个字段，这时 `/v1` 要填在路径里，不要填进 host。可以对照上面表格里你所用工具的那一行。
- **工具说找不到这个模型**：多数工具需要你手动列出模型 ID，它们不会自动读取 `GET /v1/models`。
- **Roo Code 专属**：Roo 只支持原生工具调用（native tool calling），不会自动退回 XML 方式。选用的模型必须完整支持 function calling。

## 下一步

- [把 Dify 和 n8n 接入 ATP](https://atptoken.ai/zh-cn/docs/platforms.md) — 不用写代码，在界面上填三个值
- [Agent Skills](https://atptoken.ai/zh-cn/docs/agent-skills.md) — 安装七个官方 Skills 并验证安装结果。
- [验证方式](https://atptoken.ai/zh-cn/docs/auth.md) — 密钥可以放在哪些位置，以及 `401` 代表什么。
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — Gateway 会返回的每一个状态码，以及各自的处理方式。
