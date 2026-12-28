# 在 ATP 上跑 Claude Code

> Source: https://atptoken.ai/zh-tw/docs/cb-claude-code/

只要設定幾個環境變數，Claude Code 就會改走 Gateway，用一把專案（project）金鑰呼叫專案允許的模型，不用改程式。

## 1. 建立專案 API 金鑰

登入 atptoken.ai，依序建立（或選擇）組織、工作區和專案。三層都有了，才能在專案裡建立 API 金鑰。一把金鑰只綁一個專案：它沿用那個專案允許的模型與點數餘額。完整金鑰只顯示一次，記得複製。詳見[管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys.md)。

## 2. 把 Claude Code 指向 Gateway

設定 base URL（不用加 `/v1`，Claude Code 會自己補上 `/v1/messages`），把金鑰當 auth token 送出，並清掉 `ANTHROPIC_API_KEY`，以免它蓋過去。

macOS 和 Linux 用第一個分頁，Windows 用第二個。這樣設定，關掉終端機就會失效。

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

想長期保留，就寫進 `~/.claude/settings.json`（Windows 是 `%USERPROFILE%\.claude\settings.json`）：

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

要寫在家目錄的這個檔案，不要寫進專案裡的 `.claude/settings.json`：那個檔案通常會跟著 git 送出去，金鑰也會一起外流。

## 3. 挑一個允許的模型

`ANTHROPIC_MODEL` 必須是該金鑰所屬專案已啟用、而且支援 `/v1/messages` 的模型。不要去 `GET /v1/models` 找：那是 OpenAI 格式的清單，上面沒有 `claude-*`。用同一把金鑰呼叫 `GET /v1/project/models`，拿專案的完整清單。

```bash
curl https://api.atptoken.ai/v1/project/models \
  -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN"
```

專案沒有啟用的模型會回 `403`（不收費）；要用別的端點的模型會回 `422`，訊息會寫出是哪一個。詳見[列出這把金鑰能用的模型](https://atptoken.ai/zh-tw/docs/models.md)。

## 4. 驗證

1. 在 Claude Code 輸入 `/status`。base URL 應該是 `https://api.atptoken.ai`，auth token 應該來自 `ANTHROPIC_AUTH_TOKEN`。
2. 送出一句簡短的 prompt。
3. 打開主控台。這次呼叫會出現在請求紀錄，花掉的點數會顯示在用量頁。這兩頁怎麼看，請參考[用量與紀錄](https://atptoken.ai/zh-tw/docs/monitoring.md)。

## 疑難排解

- **`/status` 看不到 base URL**：Claude Code 沒有讀到設定。先關掉它，再從設好環境變數的那個終端機重新啟動，或檢查 `settings.json`。這個檔案 `env` 裡的值，會蓋過終端機裡設的值。
- **`401`**：金鑰沒帶、打錯或已撤銷。檢查 `ANTHROPIC_AUTH_TOKEN`，並確認 `ANTHROPIC_API_KEY` 是空的。
- **`403`，內容是 JSON**：專案沒有啟用這個模型。從第 3 步的清單挑一個，或到主控台的「資源」啟用。
- **`403`，內容是 HTML 頁面**：base URL 錯了，或公司網路擋下了請求。base URL 要完整寫成 `https://api.atptoken.ai`。
- **`404`**：base URL 結尾多了 `/v1`，請求變成送到 `/v1/v1/messages`。把 `/v1` 拿掉。
- **`422`**：這個模型要用別的端點。改選 `claude-*` 模型。

> **Codex 也一樣**
>
> 同樣的做法也適用於 Codex，以及其他支援 OpenAI 或 Anthropic wire format 的 Agent。Codex 的設定見[把程式 Agent 接上 ATP](https://atptoken.ai/zh-tw/docs/agents.md)。

## 下一步

- [把程式 Agent 接上 ATP](https://atptoken.ai/zh-tw/docs/agents.md) — 在同一個 Gateway 上接 Codex、Cline 與其他 Agent。
- [列出這把金鑰能用的模型](https://atptoken.ai/zh-tw/docs/models.md) — 列出可以設成 `ANTHROPIC_MODEL` 的模型 ID。
- [用量與紀錄](https://atptoken.ai/zh-tw/docs/monitoring.md) — 找到每一次 Claude Code 呼叫與它花掉的點數。
