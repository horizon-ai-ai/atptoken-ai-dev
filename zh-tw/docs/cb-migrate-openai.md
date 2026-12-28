# 從 OpenAI 遷移

> Source: https://atptoken.ai/zh-tw/docs/cb-migrate-openai/

把現有的 OpenAI 整合搬到 ATP，只要改三個值。base URL 換成 Gateway，API 金鑰換成專案（project）金鑰，模型 ID 換成 ATP 的模型 ID。請求與回應的格式不變。

## 1. 拿一把專案金鑰

在主控台建立專案 API 金鑰。它以 `atp-` 開頭，沿用所屬專案允許的模型與點數。步驟請參考[管理 API 金鑰](https://atptoken.ai/zh-tw/docs/console-keys.md)。

## 2. 換掉 base URL 與金鑰

把 OpenAI SDK 指向 Gateway，改用 `atp-` 開頭的金鑰（放在環境變數 `ATP_API_KEY`）。messages 與 tools 都不變。

`stream` 不送或送 `false`，會收到一個 JSON；要串流就送 `true`。

```Python
import os
from openai import OpenAI

# Before: client = OpenAI(api_key="sk-...")
client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])

r = client.chat.completions.create(
    model="MODEL_ID",
    stream=False,
    messages=[{"role": "user", "content": "hi"}],
)
print(r.choices[0].message.content)
```

```Node.js
import OpenAI from "openai";

// Before: const client = new OpenAI({ apiKey: "sk-..." });
const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });

const r = await client.chat.completions.create({
  model: "MODEL_ID",
  stream: false,
  messages: [{ role: "user", content: "hi" }],
});
console.log(r.choices[0].message.content);
```

`MODEL_ID` 在下一步替換。Node.js 範例請存成 `.mjs` 檔，例如 `chat.mjs`，再執行 `node chat.mjs`。base URL 結尾要保留 `/v1`，少了它會回 `403` 和一個 HTML 頁面。

## 3. 對應你的模型 ID

ATP 的模型 ID 來自 [GET /v1/models](https://atptoken.ai/zh-tw/docs/models.md)，不是 OpenAI 的型錄。這份清單列的是 OpenAI 格式端點的對話模型；把 `model` 欄位改成其中一個。專案沒啟用的模型會回 `403`（不收費）。想用的模型不在上面，就查專案的完整清單 `GET /v1/project/models`：它可能要用另一個端點，例如 `claude-*` 用 `/v1/messages`；用 OpenAI SDK 呼叫會回 `422`，訊息會寫出那個端點。

## 4. 測試並確認

送一個請求，再看主控台：它會出現在請求紀錄（含輸入／輸出 token），花掉的點數顯示在用量頁。詳見[用量與紀錄](https://atptoken.ai/zh-tw/docs/monitoring.md)。

如果你的程式會用到 `stop`、`n`、`logprobs`、`reasoning_effort` 或 JSON schema，這些請求也要測。有些模型會回 `200` 卻忽略欄位。GPT 模型的思考強度和 JSON schema 請改用 `/v1/responses`，寫法見 [/v1/chat/completions](https://atptoken.ai/zh-tw/docs/chat.md)。

如果你的程式用 `finish_reason` 判斷回答有沒有被截斷，除了 `length`，也要接受 `max_output_tokens`。

> **解析 response 的程式不用改**
>
> 回應維持 OpenAI 格式，只要處理好第 4 步提到的 `finish_reason`，原本解析 response 的程式就能照用。所有模型的用量都以點數計費，詳見[點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md)。

## 下一步

- [OpenAI SDK](https://atptoken.ai/zh-tw/docs/sdk-openai.md) — 用 OpenAI SDK 接 Gateway 的完整設定。
- [/v1/chat/completions](https://atptoken.ai/zh-tw/docs/chat.md) — 遷移後會呼叫的端點。
- [點數如何運作](https://atptoken.ai/zh-tw/docs/credits.md) — 用量如何以點數計費。
