# ATP Agent Skills

> Source: https://atptoken.ai/zh-cn/docs/agent-skills/

ATP Agent Skills 是公开的操作手册，给 Codex、Claude Code 和其他支持 `SKILL.md` 的智能体使用。安装后，智能体就知道 ATP 的验证方式、统一模型名称、请求体格式、异步媒体任务和常见错误，不用把各家供应商的接口写进你的代码。

## 想用 MCP？ATP 有 MCP 服务器

同样的内容也有 MCP 版本：`atptoken-api-docs`，网址 `https://mcp.atptoken.ai/mcp`（Streamable HTTP）。它提供 API 文档、实时查询模型、提交视频任务前的检查。安装时不需要密钥，只有“实时查询模型”需要。装好一个智能体后，可以用它的 `atptoken_install` 工具装到其他智能体：

```bash
# Claude Code
claude mcp add --transport http --scope user atptoken-api-docs https://mcp.atptoken.ai/mcp

# Codex
codex mcp add atptoken-api-docs --url https://mcp.atptoken.ai/mcp
```

Claude 应用、ChatGPT、Cursor 等工具的设置见[添加 ATP MCP 服务器](https://atptoken.ai/zh-cn/docs/mcp.md)。想让智能体自己完成接入，把这句话发给它：`照 https://atptoken.ai/connect.md 的步骤，帮我把 ATP Token 接上。`

## 开始之前

Skills 不能代替接入配置。先把智能体接入 Gateway，再安装 Skills。

- [先接入你的智能体](https://atptoken.ai/zh-cn/docs/agents.md)
  Claude Code、Codex CLI 与其他智能体的 base URL、密钥与模型怎么填，包括几个需要额外设置的工具。

> **Skills 不会保存你的 API 密钥**
>
> Skills 只包含 Markdown 说明。`atp-` 密钥仍应放在环境变量或密钥管理服务，不要写入 `SKILL.md`、代码或 git。

## 一行安装

安装全部七个官方 Skills：

```bash
# Codex
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- codex

# Claude Code
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- claude

# Install for both
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- both
```

安装程序默认不覆盖已有文件。要用官方版本更新，加上 `ATP_SKILLS_FORCE=1` 就会覆盖：

```bash
curl -fsSL https://atptoken.ai/skills/install.sh | ATP_SKILLS_FORCE=1 sh -s -- codex
```

如果公司的安全规范不允许把下载内容直接通过管道交给 shell 执行，就先下载、检查，再执行：

```bash
curl -fsSL https://atptoken.ai/skills/install.sh -o /tmp/install-atptoken-skills.sh
less /tmp/install-atptoken-skills.sh
sh /tmp/install-atptoken-skills.sh codex
```

## Skills 内容

| Skill | 适用场景 |
|---|---|
| `atptoken-gateway` | 验证、模型查询、通用错误、文件与媒体路由 |
| `atptoken-openai` | OpenAI 兼容的对话接口与 Responses 工作流 |
| `atptoken-anthropic` | Anthropic Messages 格式与 Claude 工具 |
| `atptoken-gemini` | Gemini 原生 `generateContent` 格式 |
| `atptoken-image` | 图像生成与编辑（异步任务） |
| `atptoken-video` | 文生视频、图生视频、任务创建与轮询 |
| `atptoken-audio` | TTS、语音与音频任务 |

直接下载：[Gateway](https://atptoken.ai/skills/atptoken-gateway/SKILL.md) · [OpenAI](https://atptoken.ai/skills/atptoken-openai/SKILL.md) · [Anthropic](https://atptoken.ai/skills/atptoken-anthropic/SKILL.md) · [Gemini](https://atptoken.ai/skills/atptoken-gemini/SKILL.md) · [Image](https://atptoken.ai/skills/atptoken-image/SKILL.md) · [Video](https://atptoken.ai/skills/atptoken-video/SKILL.md) · [Audio](https://atptoken.ai/skills/atptoken-audio/SKILL.md)。

机器可读的完整清单在 [`/skills/manifest.json`](https://atptoken.ai/skills/manifest.json)。

## 验证安装

```bash
# Codex
find "${CODEX_HOME:-$HOME/.codex}/skills" -maxdepth 2 -name SKILL.md \
  -path "*/atptoken-*"

# Claude Code
find "${CLAUDE_HOME:-$HOME/.claude}/skills" -maxdepth 2 -name SKILL.md \
  -path "*/atptoken-*"
```

接着让智能体“用 ATP 生成一张图片”或“用 ATP 创建 Wan 视频任务”。智能体应该先用同一把项目（project）密钥调用 `GET https://api.atptoken.ai/v1/project/models`（项目的完整清单，媒体模型也在里面），再选择该项目已启用的模型。这和[把编程智能体接入 ATP](https://atptoken.ai/zh-cn/docs/agents.md) 的第一步相同。这里不能用 `GET /v1/models`：它只列 OpenAI 格式的对话模型，不含图像和视频模型。如果智能体跳过这一步，直接写死模型名，就让它先查清单。

> **模型权限仍由项目管控**
>
> 安装 Skill 不会自动启用模型，也不会绕过项目的模型权限。调用项目未启用的模型会返回 `403`（不收费），请先到控制台的“资源”调整项目的可用模型。

## 下一步

- [把编程智能体接入 ATP](https://atptoken.ai/zh-cn/docs/agents.md) — 配置 Skills 依赖的 base URL、密钥与模型。
- [查询 API 密钥能用哪些模型](https://atptoken.ai/zh-cn/docs/models.md) — 智能体选模型之前应该先查的清单。
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 请求失败时，每个状态码代表什么。
