# /v1/models/{model}:generateContent

> Source: https://atptoken.ai/zh-cn/docs/gemini/

`POST /v1/models/{model}:generateContent`

`/v1` 和 `/v1beta` 都支持 Gemini REST 风格的 `generateContent`、`streamGenerateContent` 与 `countTokens` 路由。

请用 `google-genai` SDK（Python 或 Node），不要用已弃用的 `google-generativeai`。base URL 填 `https://api.atptoken.ai`，`apiVersion` 设为 `"v1beta"`。

固定使用 `apiVersion: "v1"` 的客户端也能用：`/v1/models` 除了 OpenAI 的 `data`，还会返回 Gemini 的 `models` 清单；`/v1/models/{model}:generateContent` 和 `/v1beta` 下的一样，都是 Gemini 路由。

## 路由

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/v1beta/models/{model}:generateContent` | 一次性返回；SDK 默认的前缀 |
| POST | `/v1beta/models/{model}:streamGenerateContent` | Server-Sent Events |
| POST | `/v1/models/{model}:generateContent` | 同 `/v1beta` |
| POST | `/v1/models/{model}:streamGenerateContent` | 同 `/v1beta` |
| POST | `/v1beta/models/{model}:countTokens` | 计算输入 token 数；不收费 |
| POST | `/v1/models/{model}:countTokens` | 同 `/v1beta` |

模型写在 **URL** 里，不写在请求体里。`{model}` 是 `GET /v1beta/models` 返回的 id，清单里列的就是这些路由支持的模型，例如 `gemini-3-5-flash-lite`。项目的完整清单见 [GET /v1/project/models](https://atptoken.ai/zh-cn/docs/models.md)。

Gemini 文本模型请用这些路由调用。如果请求 `/v1/chat/completions`，通常会返回 `422`，报错信息会给出正确的端点。

## 验证

下面几种都可以，用客户端默认的即可。见[验证方式](https://atptoken.ai/zh-cn/docs/auth.md)。

| 方式 | 示例 |
| --- | --- |
| `x-goog-api-key` 请求头 | `x-goog-api-key: atp-...`（Google GenAI SDK 的默认） |
| `key` 查询参数 | `…:generateContent?key=atp-...`（日志会脱敏，但仍建议用请求头） |
| Bearer 请求头 | `Authorization: Bearer atp-...` |
| `x-api-key` 请求头 | `x-api-key: atp-...` |

## 请求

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

`contents`、`systemInstruction` 与 `generationConfig`（例如 `maxOutputTokens`、`temperature`）都使用 Gemini 的字段名称。

其他顶层字段还有工具（`tools`、`toolConfig`）、安全设置、缓存内容与标签。各模型支持的字段不同，同一个字段可能有的模型接受，有的会拒绝。

### 文件

- 图片、音频、文档用 `inlineData`（base64）内嵌。
- 或用 `fileData` 传入模型能读取的 `fileUri`，例如你自己的存储桶或 Gemini File API 的 URI。
- 上传到 Gateway 的文件（`an_<ulid>`）在这个端点**不能用**：引用它会返回 `404`，报错信息会说明这个模型读不到该文件。请改用 `inlineData` 内嵌文件内容。

### 工具调用

工具在 `tools[].functionDeclarations` 里声明。模型返回一个 `functionCall` part；你执行工具后，把结果放在 `user` 消息的 `functionResponse` part 里回传。模型返回的这条消息是这样的：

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

回传时，这条消息要**整条原样放回去**，包括 `thoughtSignature`。如果只用名称和参数自己拼一个 `functionCall`，下一个请求会返回 `400`。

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

- 结果按**名称**对应到调用。调用如果带有 `id`，就把同一个 `id` 一起传回。
- 一次回复里可能有多个 `functionCall` part。每一个都要返回一个 `functionResponse`，放在同一条 `user` 消息里。
- 这个端点里助手的角色叫 `model`，不是 `assistant`。

> **可能调用工具的请求，不要用流式输出**
>
> 请改用 `:generateContent`。用 `:streamGenerateContent` 时，`functionCall` part 可能不带 `thoughtSignature`，下一个请求就会返回 `400`。

## 响应

#### 响应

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

token 数在 `usageMetadata`，`responseId` 是 Gateway 的 id，不是 Google 的。

## 流式输出

`streamGenerateContent` 始终以 Server-Sent Events 返回（`Content-Type: text/event-stream`），加不加 `?alt=sse` 都一样。这一点和 Google 自己的 API 不同：不加 `alt=sse` 时，Google 返回的是一个 JSON 数组。按数组解析的客户端需要改成处理 SSE。Google GenAI SDK 本来就请求 SSE，可以直接使用。

#### 请求

```bash
curl -N "https://api.atptoken.ai/v1beta/models/gemini-3-5-flash-lite:streamGenerateContent?alt=sse" \
  -H "x-goog-api-key: atp-..." \
  -H "Content-Type: application/json" \
  -d '{ "contents": [{ "role": "user", "parts": [{ "text": "Say hi in 3 words" }] }] }'
```

#### 响应

```text
data: {"candidates":[{"content":{"parts":[{"text":"Hello there"}],"role":"model"}}],"usageMetadata":{}}

data: {"candidates":[{"content":{"parts":[{"text":", friend!"}],"role":"model"}}],"usageMetadata":{}}

data: {"candidates":[{"content":{"parts":[{"text":""}],"role":"model"},"finishReason":"STOP"}],"usageMetadata":{"candidatesTokenCount":5,"promptTokenCount":31,"totalTokenCount":36}}
```

每个 `data:` 事件都是一个完整的 `GenerateContentResponse` JSON 对象，不是 OpenAI 那种增量 delta。完整的事件格式、工具调用与计费见 [Gemini SSE](https://atptoken.ai/zh-cn/docs/sse-gemini.md)。

在最后一个数据块之前，`finishReason` 不出现或为 `null`，`usageMetadata` 是空的；两者都在最后一个数据块里。没有 `[DONE]` 行，连接关闭就表示流结束。程序如果一直等 `data: [DONE]`，就会卡住。

## 与 Google API 的差异

| 功能 | Google 的 API | Gateway |
| --- | --- | --- |
| 不加 `?alt=sse` 的 `streamGenerateContent` | 一个 JSON 数组 | Server-Sent Events |

## 错误

- 401 — `token_revoked`：没带密钥，或密钥无效。
- 402 — `insufficient_quota`：余额用完。不要重试，先充值。
- 403 — 项目没有这个模型的权限，或模型不存在。不收费。
- 404 — 你引用了上传到 Gateway 的文件（`an_<ulid>`），这个模型读不到。请改用 `inlineData`。
- 422 — 这个端点不支持这个模型。报错信息会给出正确的端点。
- 429 — 限流，或这个模型当前没有可用容量。按 `Retry-After` 等待后重试。

各状态码的含义与先检查什么，见[错误码](https://atptoken.ai/zh-cn/docs/errors.md)。

## 下一步

- [Google GenAI SDK](https://atptoken.ai/zh-cn/docs/sdk-google.md) — 把 SDK 指向 Gateway，代码不用改
- [验证方式](https://atptoken.ai/zh-cn/docs/auth.md) — 密钥可以放的位置，以及 `401` 代表什么
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 每个状态码先检查什么
