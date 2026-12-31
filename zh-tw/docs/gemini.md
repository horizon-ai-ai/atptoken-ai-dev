# /v1/models/{model}:generateContent

> Source: https://atptoken.ai/zh-tw/docs/gemini/

`POST /v1/models/{model}:generateContent`

Gemini REST 風格的 `generateContent`、`streamGenerateContent` 與 `countTokens` 路由，在 `/v1` 與 `/v1beta` 底下都支援。

請用 `google-genai` SDK（Python 或 Node），不是已棄用的 `google-generativeai`。把 base URL 指到 `https://api.atptoken.ai`，`apiVersion` 設成 `"v1beta"`。

版本固定在 `apiVersion: "v1"` 的客戶端也能用：`/v1/models` 在 OpenAI 的 `data` 旁邊另附 Gemini 的 `models` 清單，`/v1/models/{model}:generateContent` 和 `/v1beta` 那條一樣是 Gemini 路由。

## 路由

| 方法 | 路徑 | 說明 |
| --- | --- | --- |
| POST | `/v1beta/models/{model}:generateContent` | 一次回應；SDK 預設的前綴 |
| POST | `/v1beta/models/{model}:streamGenerateContent` | Server-Sent Events |
| POST | `/v1/models/{model}:generateContent` | 同 `/v1beta` |
| POST | `/v1/models/{model}:streamGenerateContent` | 同 `/v1beta` |
| POST | `/v1beta/models/{model}:countTokens` | 計算輸入 token 數；不收費 |
| POST | `/v1/models/{model}:countTokens` | 同 `/v1beta` |

模型放在 **URL** 裡，不放在 body。`{model}` 是 `GET /v1beta/models` 回傳的 id，這份清單列的就是這些路由能呼叫的模型，例如 `gemini-3-5-flash-lite`。專案的完整清單見 [GET /v1/project/models](https://atptoken.ai/zh-tw/docs/models.md)。

Gemini 文字模型請用這些路由呼叫。送到 `/v1/chat/completions` 通常會回 `422`，訊息會寫出正確的端點。

## 驗證

下面幾種都可以用，照你的客戶端預設的方式就好。詳見[驗證方式](https://atptoken.ai/zh-tw/docs/auth.md)。

| 方式 | 範例 |
| --- | --- |
| `x-goog-api-key` header | `x-goog-api-key: atp-...`（Google GenAI SDK 的預設） |
| `key` query 參數 | `…:generateContent?key=atp-...`（log 會遮蔽，但仍建議用 header） |
| Bearer header | `Authorization: Bearer atp-...` |
| `x-api-key` header | `x-api-key: atp-...` |

## 請求

```curl
curl "https://api.atptoken.ai/v1/models/<model>:generateContent" \
  -H "x-goog-api-key: atp-..." \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [{ "parts": [{ "text": "hi" }] }]
  }'
```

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

`contents`、`systemInstruction` 與 `generationConfig`（例如 `maxOutputTokens`、`temperature`）都使用 Gemini 的欄位名稱。

其他最上層欄位還有工具（`tools`、`toolConfig`）、安全設定、快取內容與標籤。每個模型支援的欄位不同，同一個欄位可能有的模型收，有的會拒絕。

### 檔案

- 圖片、音訊、文件用 `inlineData`（base64）內嵌。
- 或用 `fileData` 帶模型讀得到的 `fileUri`，例如你自己的 bucket 或 Gemini File API 的 URI。
- 上傳到 Gateway 的檔案（`an_<ulid>`）在這個端點**用不了**：引用它會回 `404`，訊息說明這個模型讀不到該檔案。請改用 `inlineData` 內嵌檔案內容。

### 工具呼叫

工具宣告放在 `tools[].functionDeclarations`。模型會回一個 `functionCall` part；你執行工具後，把結果放進 `user` 回合的 `functionResponse` part 送回。模型那一回合長這樣：

```json
{
  "role": "model",
  "parts": [
    {
      "functionCall": {
        "id": "call_2524389052017736123",
        "name": "get_weather",
        "args": { "city": "Paris" }
      },
      "thoughtSignature": "AY89a18rS3x+8ApT6BrN..."
    }
  ]
}
```

送回時，這一回合要**整段照原樣放回去**，包括 `thoughtSignature`。如果只拿名稱和參數自己重組 `functionCall`，下一個請求會回 `400`。

```Python
import os
from google import genai
from google.genai import types

client = genai.Client(
    api_key=os.environ["ATP_API_KEY"],
    http_options={"base_url": "https://api.atptoken.ai", "api_version": "v1beta"},
)

config = types.GenerateContentConfig(tools=[{"function_declarations": [{
    "name": "get_weather",
    "description": "Get the current weather for a city",
    "parameters": {
        "type": "OBJECT",
        "properties": {"city": {"type": "STRING"}},
        "required": ["city"],
    },
}]}])

def get_weather(city):
    return {"city": city, "weather": "22°C and sunny"}

contents = [types.Content(role="user", parts=[types.Part(text="What's the weather in Paris?")])]

while True:
    r = client.models.generate_content(
        model="gemini-3-5-flash-lite", contents=contents, config=config
    )
    if not r.function_calls:
        break
    # Append the model's turn as it is: its parts carry thoughtSignature.
    contents.append(r.candidates[0].content)
    contents.append(types.Content(role="user", parts=[
        types.Part(function_response=types.FunctionResponse(
            id=call.id, name=call.name, response=get_weather(**call.args)
        ))
        for call in r.function_calls
    ]))

print(r.text)
```

```Node.js
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({
  apiKey: process.env.ATP_API_KEY,
  httpOptions: { baseUrl: "https://api.atptoken.ai", apiVersion: "v1beta" },
});

const config = {
  tools: [{
    functionDeclarations: [{
      name: "get_weather",
      description: "Get the current weather for a city",
      parameters: {
        type: "OBJECT",
        properties: { city: { type: "STRING" } },
        required: ["city"],
      },
    }],
  }],
};

const getWeather = ({ city }) => ({ city, weather: "22°C and sunny" });

const contents = [{ role: "user", parts: [{ text: "What's the weather in Paris?" }] }];

let r;
while (true) {
  r = await ai.models.generateContent({ model: "gemini-3-5-flash-lite", contents, config });
  if (!r.functionCalls?.length) break;
  // Append the model's turn as it is: its parts carry thoughtSignature.
  contents.push(r.candidates[0].content);
  contents.push({
    role: "user",
    parts: r.functionCalls.map((call) => ({
      functionResponse: { id: call.id, name: call.name, response: getWeather(call.args) },
    })),
  });
}

console.log(r.text);
```

- 結果用**名稱**對應到呼叫。呼叫如果帶有 `id`，就把同一個 `id` 一併送回。
- 一次回覆可能有好幾個 `functionCall` part。每一個都要回一個 `functionResponse`，放在同一個 `user` 回合裡。
- 這個端點的助理角色叫 `model`，不是 `assistant`。

> **可能呼叫工具的回合，不要用串流**
>
> 請改用 `:generateContent`。用 `:streamGenerateContent` 時，`functionCall` part 可能沒有附上 `thoughtSignature`，下一個請求就會回 `400`。

## 回應

#### 回應

```json
{
  "candidates": [
    {
      "content": {
        "parts": [{ "text": "Hello there, friend!" }],
        "role": "model"
      },
      "finishReason": "STOP"
    }
  ],
  "createTime": "2026-10-07T08:32:26.357216Z",
  "modelVersion": "gemini-3-5-flash-lite",
  "responseId": "01M3F7W9CNBGWDEBPB0NBDS0AD",
  "usageMetadata": {
    "candidatesTokenCount": 5,
    "promptTokenCount": 31,
    "totalTokenCount": 36
  }
}
```

token 數在 `usageMetadata`，`responseId` 是 Gateway 的 id，不是 Google 的。

## 串流

`streamGenerateContent` 一律以 Server-Sent Events 回應（`Content-Type: text/event-stream`），加不加 `?alt=sse` 都一樣。這點和 Google 自己的 API 不同：Google 在沒加 `alt=sse` 時會回傳一個 JSON 陣列，預期拿到陣列的客戶端需要改成處理 SSE。Google GenAI SDK 本來就會要求 SSE，可以直接使用。

#### 請求

```bash
curl -N "https://api.atptoken.ai/v1beta/models/gemini-3-5-flash-lite:streamGenerateContent?alt=sse" \
  -H "x-goog-api-key: atp-..." \
  -H "Content-Type: application/json" \
  -d '{ "contents": [{ "role": "user", "parts": [{ "text": "Say hi in 3 words" }] }] }'
```

#### 回應

```text
data: {"candidates":[{"content":{"parts":[{"text":"Hello there"}],"role":"model"}}],"usageMetadata":{}}

data: {"candidates":[{"content":{"parts":[{"text":", friend!"}],"role":"model"}}],"usageMetadata":{}}

data: {"candidates":[{"content":{"parts":[{"text":""}],"role":"model"},"finishReason":"STOP"}],"usageMetadata":{"candidatesTokenCount":5,"promptTokenCount":31,"totalTokenCount":36}}
```

每個 `data:` 事件都是一個完整的 `GenerateContentResponse` JSON 物件，不是 OpenAI 那種增量 delta。完整的事件格式、工具呼叫與計費見 [Gemini SSE](https://atptoken.ai/zh-tw/docs/sse-gemini.md)。

在最後一個區塊之前，`finishReason` 不會出現或是 `null`，`usageMetadata` 是空的；兩者都在最後一個區塊。沒有 `[DONE]` 行，連線關閉就代表串流結束。程式如果在等 `data: [DONE]`，會一直卡住。

## 與 Google API 的差異

| 功能 | Google 的 API | Gateway |
| --- | --- | --- |
| 不加 `?alt=sse` 的 `streamGenerateContent` | 一個 JSON 陣列 | Server-Sent Events |

## 錯誤

- 401 — `token_revoked`：沒帶金鑰或金鑰無效。完全沒送金鑰也是這個錯誤。
- 402 — `insufficient_quota`：餘額用完。不要重試，先儲值。
- 403 — 這個專案沒開放該模型，或模型不存在。不收費。
- 404 — 你引用了上傳到 Gateway 的檔案（`an_<ulid>`），這個模型讀不到。請改用 `inlineData`。
- 422 — 這個端點不支援這個模型。訊息會寫出正確的端點。
- 429 — 限流，或這個模型此刻沒有可用容量。依 `Retry-After` 等待。

各狀態碼的意義與先檢查什麼，見[錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md)。

## 下一步

- [Google GenAI SDK](https://atptoken.ai/zh-tw/docs/sdk-google.md) — 把 SDK 指向 Gateway，程式碼不用改
- [驗證方式](https://atptoken.ai/zh-tw/docs/auth.md) — 金鑰可以放的位置，以及 `401` 代表什麼
- [錯誤碼](https://atptoken.ai/zh-tw/docs/errors.md) — 每個狀態碼先檢查什麼
