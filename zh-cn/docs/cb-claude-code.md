# 在 ATP 上运行 Claude Code

> Source: https://atptoken.ai/zh-cn/docs/cb-claude-code/

只要设置几个环境变量，Claude Code 就会改走 Gateway，用一把项目（project）密钥调用项目已启用的模型，不用改代码。

## 1. 创建项目 API 密钥

登录 atptoken.ai，依次创建（或选择）组织、工作区和项目。三层都有了，才能在项目里创建 API 密钥。一把密钥只属于一个项目，沿用该项目的可用模型和点数余额。完整密钥只显示一次，请及时复制。见[管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys.md)。

## 2. 把 Claude Code 接入 Gateway

设置 base URL（不用加 `/v1`，Claude Code 会自己补上 `/v1/messages`），把密钥作为 auth token 发送，并清空 `ANTHROPIC_API_KEY`，避免它覆盖这个设置。

macOS 和 Linux 用第一个标签页，Windows 用第二个。这样设置，关掉终端就会失效。

```bash
export ANTHROPIC_BASE_URL="https://api.atptoken.ai"
export ANTHROPIC_AUTH_TOKEN="atp-..."
export ANTHROPIC_API_KEY=""
export ANTHROPIC_MODEL="claude-sonnet-4-6"
claude
```

```PowerShell
$env:ANTHROPIC_BASE_URL = "https://api.atptoken.ai"
$env:ANTHROPIC_AUTH_TOKEN = "atp-..."
$env:ANTHROPIC_API_KEY = ""
$env:ANTHROPIC_MODEL = "claude-sonnet-4-6"
claude
```

想长期保留，就写进 `~/.claude/settings.json`（Windows 是 `%USERPROFILE%\.claude\settings.json`）：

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

要写在用户目录的这个文件里，不要写进项目里的 `.claude/settings.json`：那个文件通常会提交到 git，密钥也会一起泄露。

## 3. 选一个已启用的模型

`ANTHROPIC_MODEL` 必须是密钥所属项目已启用、且支持 `/v1/messages` 的模型。不要从 `GET /v1/models` 里找：那是 OpenAI 格式的清单，里面没有 `claude-*`。用同一把密钥请求 `GET /v1/project/models`，获取项目的完整清单。

```bash
curl https://api.atptoken.ai/v1/project/models \
  -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN"
```

项目没有启用的模型返回 `403`（不收费）；要用别的端点的模型返回 `422`，报错信息会给出正确的端点。见[查询 API 密钥能用哪些模型](https://atptoken.ai/zh-cn/docs/models.md)。

## 4. 验证

1. 在 Claude Code 里输入 `/status`。base URL 应该是 `https://api.atptoken.ai`，auth token 应该来自 `ANTHROPIC_AUTH_TOKEN`。
2. 发送一条简短的提示词。
3. 打开控制台。这次调用会出现在请求记录里，消耗的点数显示在用量页。见[用量与记录](https://atptoken.ai/zh-cn/docs/monitoring.md)。

## 故障排查

- **`/status` 里没有 base URL**：Claude Code 没有读到设置。先退出，再从设好环境变量的那个终端重新启动，或检查 `settings.json`。这个文件 `env` 里的值，会覆盖终端里设置的值。
- **`401`**：密钥没带、写错或已撤销。检查 `ANTHROPIC_AUTH_TOKEN`，并确认 `ANTHROPIC_API_KEY` 为空。
- **`403`，内容是 JSON**：项目没有启用这个模型。从第 3 步的清单里选一个，或到控制台的“资源”启用。
- **`403`，内容是 HTML 页面**：base URL 写错了，或公司网络拦截了请求。base URL 要完整写成 `https://api.atptoken.ai`。
- **`404`**：base URL 结尾多了 `/v1`，请求发到了 `/v1/v1/messages`。去掉 `/v1`。
- **`422`**：这个模型要用别的端点。改选 `claude-*` 模型。

> **Codex 也一样**
>
> 同样的做法也适用于 Codex，以及其他支持 OpenAI 或 Anthropic API 格式的智能体。Codex 的设置见[把编程智能体接入 ATP](https://atptoken.ai/zh-cn/docs/agents.md)。

## 下一步

- [把编程智能体接入 ATP](https://atptoken.ai/zh-cn/docs/agents.md) — 把 Codex、Cline 和其他智能体接入同一个 Gateway。
- [查询 API 密钥能用哪些模型](https://atptoken.ai/zh-cn/docs/models.md) — 列出可以设成 `ANTHROPIC_MODEL` 的模型 ID。
- [用量与记录](https://atptoken.ai/zh-cn/docs/monitoring.md) — 查看每次 Claude Code 调用及其消耗的点数。
