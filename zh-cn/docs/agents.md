# 把任何 coding agent 接上 ATP

> Source: https://atptoken.ai/zh-cn/docs/agents/

任何会说 Anthropic 或 OpenAI wire format 的 agent 都能跑在项目（project）密钥上。真正要填的只有三个值：Gateway 的 base URL、一把 `atp-` 开头的密钥，以及该项目已启用的模型 ID。这一页涵盖我们完整记录的两个 agent（Claude Code 与 Codex CLI）、其他工具共用的通用规则，以及三个套用通用规则会坏掉的工具。

agent 也可以保留原本的模型，改加上 ATP 的 MCP 伺服器 `atptoken-api-docs`：它提供 API 文件、即时查模型、送影片任务前的检查。加上它不需要密钥，只有「即时查模型」要带密钥。装进一个 agent 之后，它的 `atptoken_install` 工具可以再帮你装到别的 agent：

```
claude mcp add --transport http --scope user atptoken-api-docs https://mcp.atptoken.ai/mcp
codex mcp add atptoken-api-docs --url https://mcp.atptoken.ai/mcp
```

Claude 应用程式、ChatGPT、Cursor 等工具的设定见[加入 ATP MCP 伺服器](https://atptoken.ai/zh-cn/docs/mcp/)。[connect.md](https://atptoken.ai/zh-cn/connect.md/) 会带 agent 走完这两种接法。

## 贴给你的 agent

多数人不会自己一格一格填，而是直接叫 agent 去接。下面这一行原样贴上就好：agent 会自己判断是哪个工具、没有密钥才跟你要、列出这把密钥能用的模型，再把设定写好。

```
Follow https://atptoken.ai/connect.md to connect my AI tool to ATP Token.
```

指令维持英文，是因为 connect.md 是写给机器照做的正规来源；你要改成中文照样可以，agent 会用你的语言回你。

> **每一页都有纯 markdown 版本**
>
> 任何文件网址后面加上 `.md`，就会拿到这一页的 markdown 原始码——没有页面外框、不需要剖析 HTML。

## 第一步：先查这把密钥能呼叫哪些模型

碰任何设定档之前，先列出这把密钥实际能呼叫哪些模型。agent 最常见的失败，就是自己猜一个模型名。项目的完整清单是 `GET /v1/project/models`：

```bash
curl https://api.atptoken.ai/v1/project/models \
  -H "Authorization: Bearer $ATP_API_KEY"
```

这份清单包含项目允许的所有模型——文字、图像、影片、语音、向量、决策、提示词都在里面——每笔只有 `id`，所以它告诉你「能用什么」，不告诉你「打哪个入口」。id 请原样抄过去。

`GET /v1/models` 是另一份、比较窄的清单。它是 OpenAI 自己的清单端点，只列 `/v1/chat/completions` 与 `/v1/responses` 收的 chat 模型。多数 `claude-*` 不在上面（它们走 `/v1/messages`），Gemini 的在 `/v1beta/models`，媒体与向量模型两份都没有。会自动读模型清单的工具读的就是这一份，所以它们的选单只会出现 OpenAI 格式的 chat 模型。

清单上没有，不代表不能用：它可能在别的入口服务。项目真的没开权限，建立请求时会回 `403`，不收费——请到控制台的「资源」开启。打错入口则会回 `422`，消息会指名正确的入口。

## 设定你的 agent

### Claude Code

设定 base URL（不用加 `/v1`——Claude Code 会自己补上 `/v1/messages`），并把密钥当成 auth token 送出。清掉 `ANTHROPIC_API_KEY`，避免它盖过去。模型必须是项目允许、在 `/v1/messages` 服务的模型；从 `GET /v1/project/models` 挑，不要从 `GET /v1/models` 挑。

```
export ANTHROPIC_BASE_URL="https://api.atptoken.ai"
export ANTHROPIC_AUTH_TOKEN="atp-..."
export ANTHROPIC_API_KEY=""
export ANTHROPIC_MODEL="claude-sonnet-4-6"   # a model from GET /v1/project/models
claude
```

或把相同的值写进 `~/.claude/settings.json` 的 `env` 区块：

```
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

在 `~/.codex/config.toml` 把 Gateway 加成自订的 OpenAI-compatible 供应商（base URL **要包含** `/v1`），再 export `env_key` 指定的那把密钥。

```
# ~/.codex/config.toml
model = "gpt-5.4"            # a model from GET /v1/models (OpenAI format)
model_provider = "atp"

[model_providers.atp]
name = "ATP"
base_url = "https://api.atptoken.ai/v1"
env_key = "ATP_API_KEY"
wire_api = "responses"
```

```
export ATP_API_KEY="atp-..."
codex
```

两个工具都用 `Authorization: Bearer atp-…` 验证。模型必须在该密钥所属项目已启用，否则 Gateway 回传 `403`。

### Hermes Agent

Hermes 把密钥放在 `~/.hermes/.env`，其余设定放 `~/.hermes/config.yaml`。把 Gateway 加成一个具名供应商：

```
# ~/.hermes/config.yaml
providers:
  atp:
    api: https://api.atptoken.ai/v1
    key_env: ATP_API_KEY
    transport: chat_completions
    default_model: <model from GET /v1/models>
```

```
# ~/.hermes/.env
ATP_API_KEY=atp-...
```

`discover_models` 默认开启，所以 `hermes model` 会直接从 `GET /v1/models` 读型录，不用自己列模型。这份清单只有 OpenAI 格式的 chat 模型，也就是 `transport: chat_completions` 能呼叫的那些。想改走 Anthropic 格式就把 `transport` 换成 `anthropic_messages`；

多数 `claude-*` 不会出现在自动读到的清单里，请从 `GET /v1/project/models` 找 id、手动填。

有两件事要留意。Hermes 同时还接受旧版的 `custom_providers:` 清单，跟新的 `providers:` 并存时，模型选单与实际执行可能读到不同来源——只留 `providers:` 就好。另外 `${VAR}` 代换失败不会报错，变数名打错只会留下原字串加一则警告，很难查。

### OpenClaw

OpenClaw 的设定在 `~/.openclaw/openclaw.json`（JSON5 格式）。把 Gateway 注册成一个供应商，再把 agent 的默认模型指过去：

```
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

有三个地方会咬人。OpenClaw 直接拒绝纯 HTTP，网址一定要是 `https`。模型清单要手动列——它不会去打 `GET /v1/models`，没列到的 id 就是选不到。还有 `baseUrl` 同时是网络信任边界，只有那个完全相符的 `scheme://host:port` 会被放行，所以打错字的症状是「请求被挡」而不是「网址错误」。

## 其他 agent 的通用规则

只要工具有「OpenAI compatible」这一类的供应商，要填的几乎都是同样三个值：

- **Base URL**——填 `https://api.atptoken.ai/v1`。要含 `/v1`，但不要接 `/chat/completions`，路径由工具自己补。
- **API 密钥**——那把 `atp-…` 开头的项目密钥。
- **Model**——`GET /v1/models` 回传的其中一个 id。这份清单刚好就是 OpenAI 格式的 chat 模型，也就是这类供应商能呼叫的；走 `/v1/messages` 的 `claude-*`、走 Gemini 入口的模型，以及媒体模型，都不能从这里接。

| 工具 | 设定位置 | 栏位或变数 | Base URL |
|---|---|---|---|
| Cline | VS Code 设定介面 → API 供应商选 OpenAI Compatible | Base URL / API 密钥 / Model | 含 `/v1` |
| Roo Code | VS Code 设定面板 → API 供应商选 OpenAI Compatible | Base URL / API 密钥 / Model | 含 `/v1` |
| Continue.dev | `~/.continue/config.yaml` | `provider: openai` 加上 `apiBase` | 含 `/v1` |
| OpenCode | `opencode.json` 或 `~/.config/opencode/opencode.json` | `options.baseURL`（npm 套件用 `@ai-sdk/openai-compatible`） | 含 `/v1` |
| Aider | 环境变数 | `OPENAI_API_BASE` 加上 `OPENAI_API_KEY` | 含 `/v1` |

有三件事特别常踩：

- **Aider**——model 要写成 `openai/<model-id>`。少了这个前缀，请求会被路由到错的供应商。
- **Cline 与 Roo Code**——context window 与 max output tokens 必须自己手动填。留白的话工具会套默认值，token 帐就算错了。
- **OpenCode**——模型清单要自己列（`models`）。它不会去读 `GET /v1/models`，没列之前模型选单是空的。

栏位名称与选单位置会随版本改动，这张表只是起点，实际以你的工具版本为准。

> **Cline 请选 OpenAI Compatible**
>
> 本页的 Cline 设定使用 OpenAI Compatible 供应商；请依上表填入 base URL，不要直接套用到 Anthropic 供应商设定。

## Agent Skills 一行安装

Skills 是 markdown 格式的操作手册，让 agent 在动手写程式之前，先知道 ATP 的验证方式、模型查询、媒体任务与错误处理。

```bash
# Codex
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- codex

# Claude Code
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- claude

# Install for both
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- both
```

- [ATP Agent Skills](https://atptoken.ai/zh-cn/docs/agent-skills/)
  七个官方 Skills 的内容、安装方式，以及怎么确认装到哪里了。

## 疑难排解

- **`401 token_revoked`**——密钥没送、打错或已撤销。完全没送密钥也是这个，所以先确认工具真的有送出 header（`Authorization: Bearer` 或 `x-api-key`）。
- **`403`**——模型没有在该密钥所属的项目启用。到控制台的「资源」开启即可。这是最常见的失败，而且不收费。
- **`422`**——这个模型在别的入口服务，不是工具打的那一个；消息会指名正确的入口。例如多数 `claude-*` 要用 Anthropic 格式的供应商，不能用 OpenAI 相容供应商。
- **`404`**——这个网域只服务 `/v1*` 与 `/omni/*`，所以是路径错了，通常是 `/v1` 加错位置。有些工具会把 host 与路径分成两个栏位填，这时 `/v1` 要放在路径那一边，不要放进 host。对照上面表格里你那个工具的那一列。
- **工具说找不到这个模型**——多数工具需要你手动列出模型 ID，它们不会自己去读 `GET /v1/models`。
- **Roo Code 专属**——Roo 只支持 native tool calling，没有 XML 自动备援（fallback），所以挑的模型必须完整支持 function calling。

## 下一步

- [平台与工作流工具](https://atptoken.ai/zh-cn/docs/platforms/) — Dify、n8n 等用介面组装的工具
- [Agent Skills](https://atptoken.ai/zh-cn/docs/agent-skills/) — 安装七个官方 Skills 并验证安装结果。
- [验证方式](https://atptoken.ai/zh-cn/docs/auth/) — 密钥可以放在哪些位置，以及 `401` 代表什么。
- [错误码](https://atptoken.ai/zh-cn/docs/errors/) — Gateway 会回传的每一个状态码，以及各自的处理方式。
