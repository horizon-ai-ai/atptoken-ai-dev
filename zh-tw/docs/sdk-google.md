# Google GenAI SDK

> Source: https://atptoken.ai/zh-tw/docs/sdk-google/

Google GenAI SDK 可以直接用：Python 用 `google-genai`（`from google import genai`），Node 用 `@google/genai`。舊的 `google-generativeai` 已棄用。

把 base URL 設成 Gateway、`apiVersion` 設 `v1beta`，以 `x-goog-api-key`（SDK 預設）驗證，再呼叫支援 Gemini 格式的模型。

## 設定客戶端

| 設定 | 值 |
|---|---|
| Base URL | `https://api.atptoken.ai` |
| API 版本 | `v1beta` |
| 驗證 | `x-goog-api-key: atp-…`（SDK 預設） |
| 模型 | GET /v1beta/models 的任一 id |

`GET /v1beta/models` 是 Gemini 自己的清單端點，只列能在 `:generateContent`／`:streamGenerateContent` 呼叫的模型。`GET /v1/models` 是 OpenAI 的清單，不是這一份。要看專案允許的全部模型，請用 `GET /v1/project/models`。文字模型不支援這個端點時會回 `422`，訊息會寫出正確的端點。

```Python
from google import genai

client = genai.Client(
    api_key="atp-...",
    http_options={"base_url": "https://api.atptoken.ai", "api_version": "v1beta"},
)
r = client.models.generate_content(
    model="<model from GET /v1beta/models>",
    contents="hi",
)
print(r.text)
```

```Node.js
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({
  apiKey: "atp-...",
  httpOptions: { baseUrl: "https://api.atptoken.ai", apiVersion: "v1beta" },
});
const r = await ai.models.generateContent({
  model: "<model from GET /v1beta/models>",
  contents: "hi",
});
console.log(r.text);
```

## Antigravity SDK

Antigravity SDK（套件名 `google-antigravity`）在你的電腦上跑 Agent，模型呼叫走 Gateway。需要 Python 3.10 以上：`pip install google-antigravity`。

```Python
import asyncio

from google.antigravity import Agent, CapabilitiesConfig, GeminiAPIEndpoint, LocalAgentConfig, ModelTarget
from google.antigravity.types import BuiltinTools

KEY = "atp-..."
config = LocalAgentConfig(
    api_key=KEY,
    capabilities=CapabilitiesConfig(disabled_tools=[BuiltinTools.GENERATE_IMAGE]),
    model=ModelTarget(
        name="<model from GET /v1beta/models>",
        endpoint=GeminiAPIEndpoint(api_key=KEY, base_url="https://api.atptoken.ai"),
    ),
)


async def main():
    async with Agent(config) as agent:
        response = await agent.chat("hi")
        print(await response.text())


asyncio.run(main())
```

- `base_url` 只填網域，`/v1beta` 由 SDK 自己加。
- 金鑰要給兩次：`LocalAgentConfig` 和 `GeminiAPIEndpoint` 都要。只給 endpoint，Agent 不會啟動。
- Agent 自帶工具，讀得到你執行它的資料夾裡的檔案。
- 生圖工具請像範例一樣關掉。它呼叫的是 `gemini-3.1-flash-lite-image`，Gateway 沒有提供這個模型，會回 `403`。要生圖請用[影像 API](https://atptoken.ai/zh-tw/docs/media-image.md)。

命令列工具 `agy` 的設定見 [Antigravity CLI](https://atptoken.ai/zh-tw/docs/agents.md#antigravity-cli)。

## 支援的路由

`generateContent` 與 `streamGenerateContent` 在 `/v1` 與 `/v1beta` 底下都能用。模型放在網址裡，不放在 body。這裡沒有 `stream` 欄位：要串流就改用 `:streamGenerateContent`。完整端點規格：[/v1/models/{model}:generateContent](https://atptoken.ai/zh-tw/docs/gemini.md)。

用 Gemini 上傳協定（`/upload/v1beta/files`）傳的檔案，這個端點的模型讀不到，引用會回 `404`。圖片、音訊和文件請改用 `inlineData` 直接內嵌。

如果用這個 SDK 上傳、要給別的端點使用，記得給檔名。沒有檔名，上傳會回 `503`，詳見[檔案](https://atptoken.ai/zh-tw/docs/files.md)。

```Python
client.files.upload(
    file="input.pdf",
    config={"display_name": "input.pdf"},
)
```

要用工具，直接複製[工具呼叫](https://atptoken.ai/zh-tw/docs/gemini.md#工具呼叫)裡兩個請求的完整範例。

## 下一步

- [/v1/models/{model}:generateContent](https://atptoken.ai/zh-tw/docs/gemini.md) — 這個端點的參數與回應格式。
- [模型查詢](https://atptoken.ai/zh-tw/docs/models.md) — 取得要填進 `model` 的模型 ID。
- [Gemini SSE](https://atptoken.ai/zh-tw/docs/sse-gemini.md) — `:streamGenerateContent` 逐個 chunk 送回的內容。
- [驗證方式](https://atptoken.ai/zh-tw/docs/auth.md) — 金鑰可以放在哪些位置，包括 `x-goog-api-key`。
