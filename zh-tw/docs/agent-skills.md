# ATP Agent Skills

> Source: https://atptoken.ai/zh-tw/docs/agent-skills/

ATP Agent Skills 是公開的操作手冊，給 Codex、Claude Code 和其他支援 `SKILL.md` 的 Agent 使用。安裝後，Agent 會知道 ATP 的驗證方式、統一模型名稱、API payload、非同步媒體任務與常見錯誤，不需要把各家供應商的介面寫進你的程式。

## 想用 MCP？ATP 有 MCP 伺服器

同一套指引也有 MCP 版本：`atptoken-api-docs`，網址 `https://mcp.atptoken.ai/mcp`（Streamable HTTP）。它提供 API 文件、即時查模型、送影片任務前的檢查。加上它不需要金鑰，只有「即時查模型」要帶金鑰。裝進一個 Agent 之後，它的 `atptoken_install` 工具可以再幫你裝到別的 Agent：

```bash
# Claude Code
claude mcp add --transport http --scope user atptoken-api-docs https://mcp.atptoken.ai/mcp

# Codex
codex mcp add atptoken-api-docs --url https://mcp.atptoken.ai/mcp
```

Claude 應用程式、ChatGPT、Cursor 等工具的設定見[加入 ATP MCP 伺服器](https://atptoken.ai/zh-tw/docs/mcp.md)。想讓 Agent 自己接好，把這句話貼給它：`照 https://atptoken.ai/connect.md 的步驟，幫我把 ATP Token 接上。`

## 開始之前

Skills 不能取代連線設定。先把 Agent 指向 Gateway，再安裝這些 Skills。

- [先接上你的 Agent](https://atptoken.ai/zh-tw/docs/agents.md)
  Claude Code、Codex CLI 與其他 Agent 的 base URL、金鑰與模型怎麼填，包括幾個需要額外設定的工具。

> **Skills 不會保存你的 API 金鑰**
>
> Skills 只有 Markdown 指引。`atp-` 金鑰仍應放在環境變數或金鑰管理服務，不要寫入 `SKILL.md`、程式碼或 git。

## 一行安裝

安裝全部七個官方 Skills：

```bash
# Codex
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- codex

# Claude Code
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- claude

# Install for both
curl -fsSL https://atptoken.ai/skills/install.sh | sh -s -- both
```

安裝器預設不覆寫既有檔案。要更新成新的官方版本，加上 `ATP_SKILLS_FORCE=1` 就會覆寫：

```bash
curl -fsSL https://atptoken.ai/skills/install.sh | ATP_SKILLS_FORCE=1 sh -s -- codex
```

如果公司的安全規範不允許把下載的內容直接交給 shell 執行，就先下載、看過再執行：

```bash
curl -fsSL https://atptoken.ai/skills/install.sh -o /tmp/install-atptoken-skills.sh
less /tmp/install-atptoken-skills.sh
sh /tmp/install-atptoken-skills.sh codex
```

## Skills 內容

| Skill | 何時使用 |
|---|---|
| `atptoken-gateway` | 驗證、查詢模型、共通錯誤、檔案與媒體路由 |
| `atptoken-openai` | OpenAI 相容的 chat 與 Responses 用法 |
| `atptoken-anthropic` | Anthropic Messages 格式與 Claude 工具 |
| `atptoken-gemini` | Gemini 原生 `generateContent` 格式 |
| `atptoken-image` | 圖像生成與改圖（非同步任務） |
| `atptoken-video` | 文生影／圖生影、task 建立與輪詢 |
| `atptoken-audio` | 文字轉語音（TTS）等語音任務 |

直接下載：[Gateway](https://atptoken.ai/skills/atptoken-gateway/SKILL.md) · [OpenAI](https://atptoken.ai/skills/atptoken-openai/SKILL.md) · [Anthropic](https://atptoken.ai/skills/atptoken-anthropic/SKILL.md) · [Gemini](https://atptoken.ai/skills/atptoken-gemini/SKILL.md) · [Image](https://atptoken.ai/skills/atptoken-image/SKILL.md) · [Video](https://atptoken.ai/skills/atptoken-video/SKILL.md) · [Audio](https://atptoken.ai/skills/atptoken-audio/SKILL.md)。

機器可讀的完整清單在 [`/skills/manifest.json`](https://atptoken.ai/skills/manifest.json)。

## 驗證安裝

```bash
# Codex
find "${CODEX_HOME:-$HOME/.codex}/skills" -maxdepth 2 -name SKILL.md \
  -path "*/atptoken-*"

# Claude Code
find "${CLAUDE_HOME:-$HOME/.claude}/skills" -maxdepth 2 -name SKILL.md \
  -path "*/atptoken-*"
```

接著在 Agent 中要求「使用 ATP 產生一張圖片」或「用 ATP 建立 Wan 影片任務」。Agent 應該先用同一把專案（project）金鑰呼叫 `GET https://api.atptoken.ai/v1/project/models`（專案的完整清單，媒體模型也在裡面），再選擇該專案已啟用的模型。這和[把程式 Agent 接上 ATP](https://atptoken.ai/zh-tw/docs/agents.md) 的第一步相同。這裡不能用 `GET /v1/models`：它只列 OpenAI 格式的對話模型，圖像與影片模型不會出現在上面。如果 Agent 跳過這一步，自己寫死一個模型名，請要求它先讀清單。

> **模型權限仍由專案控管**
>
> 安裝 Skill 不會自動啟用模型，也不會繞過專案的模型權限。專案沒有啟用的模型，請求會回 `403`（不收費）；請先到主控台的「資源」調整專案允許的模型。

## 下一步

- [把程式 Agent 接上 ATP](https://atptoken.ai/zh-tw/docs/agents.md) — 設好 Skills 會用到的 base URL、金鑰與模型。
- [列出這把金鑰能用的模型](https://atptoken.ai/zh-tw/docs/models.md) — Agent 選模型之前應該先讀的模型清單。
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — 請求失敗時，每個狀態碼代表什麼。
