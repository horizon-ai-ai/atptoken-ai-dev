# 添加 ATP MCP 服务器

> Source: https://atptoken.ai/zh-cn/docs/mcp/

把 `https://mcp.atptoken.ai/mcp` 加到 Claude、ChatGPT、Cursor、Codex 等 AI 工具里，就能让它查询 ATP API 指南、检查请求写法。不需要密钥。工具仍用它原来的模型；这个服务器只提供 ATP 的 API 指南和检查工具，帮它第一次就写对请求。

## 开始之前

需要服务器的 URL 和名称；只有查询实时模型清单时才需要 API 密钥。

| 项目 | 值 |
|---|---|
| URL | `https://mcp.atptoken.ai/mcp`（Streamable HTTP） |
| 名称 | `atptoken-api-docs`（可以自定义） |
| API 密钥 | 选填。只有 `atptoken_list_models` 会用到。放在环境变量 `ATP_API_KEY`。 |

服务器有四个工具：

| 工具 | 做什么 | 密钥 |
|---|---|---|
| `atptoken_docs` | ATP API 指南：端点、参数、媒体任务、错误 | — |
| `atptoken_check_media_request` | 发送视频请求、消耗点数之前，先检查请求体 | — |
| `atptoken_install` | 其他 AI 工具的安装命令 | — |
| `atptoken_list_models` | 密钥所属项目允许的模型 | 需要 |

各工具做不到的事：

- **`atptoken_docs`** 只返回指南内容，不会调用模型。
- **`atptoken_check_media_request`** 只检查视频请求，不检查图像、语音和提示词的请求。`ok` 表示字段写法没问题；项目能不能用这个模型、模型当下是否可用、素材里是什么内容，它都不检查。
- **`unknown_model`** 表示检查工具没有这个名称的规则。模型可能仍然存在，请用 `GET /v1/project/models` 确认。
- **`atptoken_install`** 只给出命令，需要自己执行。
- **`atptoken_list_models`** 列的是项目允许的模型，清单上的模型仍可能暂时无法服务。

添加服务器不收费。通过 API 生成图片、视频或语音才会扣点数，这需要用在[控制台](https://atptoken.ai/console/keys/)创建的 `atp-` 密钥。

## 配置

找到你用的工具，每段配置都可以直接粘贴。添加后开一个新对话或重启工具：MCP 工具在启动时加载。

### Claude Code

```bash
claude mcp add --transport http --scope user atptoken-api-docs https://mcp.atptoken.ai/mcp
```

加上 `--scope user`，在每个文件夹里都能用；不加的话，只在执行命令的那个文件夹里有效。

要查实时模型清单，需要加上带密钥的请求头。如果之前添加过不带密钥的版本，先移除：

```bash
claude mcp remove --scope user atptoken-api-docs
claude mcp add --transport http --scope user atptoken-api-docs https://mcp.atptoken.ai/mcp \
  --header "Authorization: Bearer $ATP_API_KEY"
```

### Codex

```bash
codex mcp add atptoken-api-docs --url https://mcp.atptoken.ai/mcp
```

带密钥的版本，Codex 每次启动时从环境变量读取密钥：

```bash
codex mcp add atptoken-api-docs --url https://mcp.atptoken.ai/mcp --bearer-token-env-var ATP_API_KEY
```

### Claude 应用（网页版与桌面版）

1. 打开 **Customize → Connectors**。
2. 点击 **+ Add**，再选 **Add custom connector**。
3. 名称填 `ATP Token`，URL 粘贴 `https://mcp.atptoken.ai/mcp`，点击 **Continue**。
4. **Authentication** 选 **No sign in**。要查实时模型清单，再加一个请求头 `Authorization`，值是 `Bearer atp-…`。
5. 点击 **Add**，然后在新对话里打开这个 connector。

Team 与 Enterprise 套餐由所有者在 `Organization settings → Connectors` 添加，成员再点击 **Connect**。桌面版的 `claude_desktop_config.json` 不支持填写 URL，请改用 Connectors。

### ChatGPT

1. 在 **Settings → Apps & Connectors → Advanced settings** 打开 **Developer mode**。
2. 回到 **Apps & Connectors**，点击 **Create**。
3. 名称填 `ATP Token`，URL 粘贴 `https://mcp.atptoken.ai/mcp`，验证方式选 **No authentication**。
4. 在新对话的工具菜单里打开它。

菜单名称，以及哪些套餐能添加自定义 connector，会不定期调整；找不到 **Developer mode** 时，请查看 OpenAI 对你所用套餐的说明。

### Cursor

加到 `~/.cursor/mcp.json`（所有项目）或 `.cursor/mcp.json`（单个项目）：

```json
{
  "mcpServers": {
    "atptoken-api-docs": {
      "url": "https://mcp.atptoken.ai/mcp",
      "headers": { "Authorization": "Bearer ${env:ATP_API_KEY}" }
    }
  }
}
```

不需要实时模型清单时，删掉 `headers`。

### Cline

加到 `cline_mcp_settings.json`（MCP Servers → Configure）。必须写 `type`；不写的话 Cline 会用旧的 SSE 传输，连接不上：

```json
{
  "mcpServers": {
    "atptoken-api-docs": {
      "type": "streamableHttp",
      "url": "https://mcp.atptoken.ai/mcp"
    }
  }
}
```

### Antigravity CLI

用命令添加服务器：

```bash
agy mcp add atptoken-api-docs https://mcp.atptoken.ai/mcp
```

### Gemini CLI

```bash
gemini mcp add --transport http --scope user atptoken-api-docs https://mcp.atptoken.ai/mcp
```

### 其他工具

支持远程 MCP 服务器的工具，都是填 URL `https://mcp.atptoken.ai/mcp`、传输方式选 Streamable HTTP。这个设置通常叫“remote”“HTTP”或“URL”服务器。只能运行本地（stdio）服务器的工具，把命令设为 `npx -y mcp-remote https://mcp.atptoken.ai/mcp` 转接。

在一个工具里添加服务器后，也可以让它调用 `atptoken_install`，帮你添加到另一个工具。它没有 ChatGPT 和 Gemini CLI 的安装方式，这两个请按本页的步骤配置。

## 确认连接成功

在新的对话里问你的工具：

```text
Use the atptoken_docs tool to open the "start" page and summarize how to call ATP.
```

返回 ATP 指南的摘要，就说明连上了，这一步不收费。如果加了密钥，还可以让它用 `atptoken_list_models` 列出你的模型。

## 故障排除

| 现象 | 原因 | 解决办法 |
|---|---|---|
| 看不到这些工具 | MCP 工具在对话开始时加载 | 开一个新对话或重启工具 |
| Claude Code 只在某个文件夹里能用 | 添加时没带 `--scope user` | 移除后带上 `--scope user` 重新添加 |
| 添加带密钥的版本时出现 `already exists` | 已有同名服务器 | 先移除再添加 |
| `atptoken_list_models` 提示需要密钥 | 没带 `Authorization` 请求头，或环境变量是空的 | 在启动工具的终端设置 `ATP_API_KEY`，再重启工具 |
| Cline 连接不上 | 没写 `type`，用了旧的 SSE 传输 | 加上 `"type": "streamableHttp"` |
| 用浏览器打开 URL 报错 | 这个 URL 只响应 MCP 请求（POST），不提供网页 | 属于正常现象，请在工具里添加 |

## 下一步

- [把编程智能体接入 ATP](https://atptoken.ai/zh-cn/docs/agents.md) — 用项目密钥让 Claude Code、Codex 等智能体使用 ATP 的模型。
- [Agent Skills](https://atptoken.ai/zh-cn/docs/agent-skills.md) — 同样的指南做成本地文件，给不支持 MCP 的工具用。
- [快速开始](https://atptoken.ai/zh-cn/docs/quickstart.md) — 发送第一个 API 请求。
