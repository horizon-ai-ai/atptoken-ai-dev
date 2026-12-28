# /v1/messages

> Source: https://atptoken.ai/zh-cn/docs/messages/

`POST /v1/messages`

`POST /v1/messages` 接受 Anthropic Messages 请求。官方 `anthropic` SDK（Python 或 Node）不用改：把 `base_url` 设成 `https://api.atptoken.ai`，`api_key` 直接填 ATP 密钥。SDK 会把密钥放在 `x-api-key` 请求头里，Gateway 支持这种写法。

> **调用这个端点要注意两点**
>
> 1. `max_tokens` 在这里是**必填**，`/v1/chat/completions` 不是。从 OpenAI SDK 迁移过来时最容易漏掉。
> 2. 请求头要带 `anthropic-version`，值见下面的 curl 示例。用 SDK 时会自动带上。

## 请求

填项目已启用的模型 ID。`claude-*` 模型都通过这个端点调用，**不在** `GET /v1/models` 里；完整清单见 [GET /v1/project/models](https://atptoken.ai/zh-cn/docs/models.md)。

```curl
curl https://api.atptoken.ai/v1/messages \
  -H "x-api-key: $ATP_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "<model from GET /v1/project/models>",
    "max_tokens": 256,
    "stream": false,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

```Python
import os
from anthropic import Anthropic

client = Anthropic(base_url="https://api.atptoken.ai", api_key=os.environ["ATP_API_KEY"])
msg = client.messages.create(
    model="<model from GET /v1/project/models>",
    max_tokens=256,
    stream=False,
    messages=[{"role": "user", "content": "hi"}],
)
print(msg.content[0].text)
```

```Node.js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({ baseURL: "https://api.atptoken.ai", apiKey: process.env.ATP_API_KEY });
const msg = await client.messages.create({
  model: "<model from GET /v1/project/models>",
  max_tokens: 256,
  stream: false,
  messages: [{ role: "user", content: "hi" }],
});
console.log(msg.content[0].text);
```

Anthropic SDK 的 `models.list()` 请求的是 `/v1/models`。格式兼容，所以不会报错，但里面没有 `claude-*` 模型。请改用 `GET /v1/project/models`。

## 参数

必填：`model`、`max_tokens`、`messages`。可选字段取决于模型：同一个字段，有的模型接受，有的会拒绝。

| 字段 | 类型 | 说明 |
|---|---|---|
| model | string · 必填 | 项目已启用的模型 ID（见 GET /v1/project/models）。 |
| max_tokens | integer · 必填 | 最大输出 token 数。开启扩展思考（extended thinking）后，思考预算也算在内，设得太低会返回 `200` 但内容为空（见[错误码](https://atptoken.ai/zh-cn/docs/errors.md)）。 |
| messages | array · 必填 | 对话消息，每条为 { role, content }。`content` 可以是字符串，也可以是内容块数组（`text`、`image` 等）。 |
| system | string or array | 系统提示词，可以是字符串或文本块数组。放在请求体顶层，不放在 `messages` 里。 |
| stream | boolean | `true` 返回 SSE；`false` 或不传，返回一个 JSON。 |
| temperature / top_p / top_k | number | 采样参数。`temperature` 范围 0–1。有些模型只接受默认值，传其他值会返回 `400`，不需要就别传。 |
| stop_sequences | array of strings | 停止序列。 |
| tools / tool_choice | array / object | 工具定义用 `input_schema`，不是 OpenAI 的 `function.parameters`。 |
| thinking | object | 扩展思考（extended thinking）。 |
| output_config | object | 例如 `{"effort": "high"}`。 |
| cache_control | object | 放在顶层时，自动作用于最后一个可缓存的内容块。 |
| metadata | object | 自定义元数据。 |
| container | object | 执行环境（代码执行 / Skills）。 |
| diagnostics | object | 缓存诊断。 |
| inference_geo | string | 指定推理地区。 |
| service_tier | string | `auto` 或 `standard_only`。 |

## 工具调用

调用一次工具要发两个请求。第一个请求在 `tools` 里带上工具定义，模型返回 `stop_reason: "tool_use"`。你执行工具后，在第二个请求里把模型的整条回复和执行结果一起传回去，模型再给出答案。

Python 和 Node.js 示例会跑完整个流程，curl 示例只演示第二个请求。

```curl
curl https://api.atptoken.ai/v1/messages \
  -H "x-api-key: $ATP_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-haiku-4-5",
    "max_tokens": 1024,
    "stream": false,
    "tools": [{
      "name": "get_weather",
      "description": "Get the current weather for a city",
      "input_schema": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"]
      }
    }],
    "messages": [
      {"role": "user", "content": "What is the weather in Paris?"},
      {"role": "assistant", "content": [
        {"type": "tool_use", "id": "toolu_abc", "name": "get_weather", "input": {"city": "Paris"}}
      ]},
      {"role": "user", "content": [
        {"type": "tool_result", "tool_use_id": "toolu_abc", "content": "22°C and sunny"}
      ]}
    ]
  }'
```

```Python
import os
from anthropic import Anthropic

client = Anthropic(base_url="https://api.atptoken.ai", api_key=os.environ["ATP_API_KEY"])

tools = [{
    "name": "get_weather",
    "description": "Get the current weather for a city",
    "input_schema": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
    },
}]

def get_weather(city):
    return f"{city}: 22°C and sunny"

messages = [{"role": "user", "content": "What's the weather in Paris?"}]

while True:
    msg = client.messages.create(
        model="claude-haiku-4-5",
        max_tokens=1024,
        stream=False,
        tools=tools,
        messages=messages,
    )
    if msg.stop_reason != "tool_use":
        break
    # Send the whole reply back, then one tool_result per tool_use block.
    messages.append({"role": "assistant", "content": msg.content})
    messages.append({"role": "user", "content": [
        {"type": "tool_result", "tool_use_id": b.id, "content": get_weather(**b.input)}
        for b in msg.content if b.type == "tool_use"
    ]})

print("".join(b.text for b in msg.content if b.type == "text"))
```

```Node.js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({ baseURL: "https://api.atptoken.ai", apiKey: process.env.ATP_API_KEY });

const tools = [{
  name: "get_weather",
  description: "Get the current weather for a city",
  input_schema: {
    type: "object",
    properties: { city: { type: "string" } },
    required: ["city"],
  },
}];

const getWeather = ({ city }) => `${city}: 22°C and sunny`;

const messages = [{ role: "user", content: "What's the weather in Paris?" }];

let msg;
while (true) {
  msg = await client.messages.create({
    model: "claude-haiku-4-5",
    max_tokens: 1024,
    stream: false,
    tools,
    messages,
  });
  if (msg.stop_reason !== "tool_use") break;
  // Send the whole reply back, then one tool_result per tool_use block.
  messages.push({ role: "assistant", content: msg.content });
  messages.push({
    role: "user",
    content: msg.content
      .filter((b) => b.type === "tool_use")
      .map((b) => ({ type: "tool_result", tool_use_id: b.id, content: getWeather(b.input) })),
  });
}

console.log(msg.content.filter((b) => b.type === "text").map((b) => b.text).join(""));
```

- 结果放在 **`user`** 消息里，用 `tool_result` 内容块回传，不是 `role: "tool"`。每一条都用 `tool_use_id` 对应到那次调用。
- 一条回复里可能有多个 `tool_use` 内容块。每一个都要返回一条 `tool_result`，放在同一条 `user` 消息里。
- `tool_use.input` 是对象，不是字符串。
- 流程中的每个请求都要重新带上 `tools`。

这里不能用 OpenAI 的 `role: "tool"`。有的模型返回 `400`，有的返回 `200`，却忽略这条消息。

## 提示词缓存

很长、又要反复发送的提示词可以缓存，重复的部分直接从缓存读取，不用每次都当作新输入处理。

### 自己指定缓存点

把 `cache_control: {"type": "ephemeral"}` 放在稳定前缀的**最后一个内容块**上；也可以放在请求体顶层，自动作用于最后一个可缓存的内容块。需要 1 小时 TTL 就用 `{"type": "ephemeral", "ttl": "1h"}`。

缓存按前缀匹配，顺序是 `tools` → `system` → `messages`；前缀里任何一个字节变了，后面全部失效。稳定的内容放前面，每次都变的（时间戳、请求 ID）放在最后一个 `cache_control` 之后。

`cache_control` 不能放在 `tool_result.content` 里的内容块上，只能放在 `tool_result` 本身，否则请求会被拒绝。

### 没设 cache_control 时

如果整个请求都没有 `cache_control`，而且提示词很长（Gateway 估算约 1,024 个 token 以上），Gateway 会自动加上缓存点。所以就算你没有要求缓存，也可能看到缓存写入。想自己控制缓存哪些内容，在任意一个内容块上设 `cache_control` 即可，Gateway 就不会再加。

每个模型还有自己的最低长度。提示词短于这个长度时，不管有没有设 `cache_control` 都不会缓存。

### 确认有没有用上缓存

| `usage` 里的字段 | 统计什么 |
|---|---|
| `cache_read_input_tokens` | 从缓存读取的输入。大于 0 就是命中。 |
| `cache_creation_input_tokens` | 这次请求写入缓存的输入。 |
| `input_tokens` | 其余的输入，既没有读取也没有写入缓存。 |

三个字段加起来，才是输入的完整长度。缓存读取和写入各有单价，见[模型目录](https://atptoken.ai/zh-cn/models/)里该模型的页面。

## 计算 token

`POST /v1/messages/count_tokens` 用来在发送前估算提示词有多长。传 `messages`，用到 `system`、`tools` 就一起传，不要传 `model`。不计费，也不支持流式输出。

```curl
curl https://api.atptoken.ai/v1/messages/count_tokens \
  -H "x-api-key: $ATP_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "system": "Be brief.",
    "messages": [{"role": "user", "content": "hi"}]
  }'
# → {"input_tokens": 6}
```

返回的是估算值。实际数量看 `/v1/messages` 响应里的 `usage`：`input_tokens` 加上两个缓存字段。SDK 的 `count_tokens()` 一定会带 `model`，所以请直接用 HTTP 调用这个端点。

## 下一步

- [Anthropic SSE](https://atptoken.ai/zh-cn/docs/sse-anthropic.md) — 带 `stream: true` 时收到的事件序列
- [Anthropic SDK](https://atptoken.ai/zh-cn/docs/sdk-anthropic.md) — 用官方 SDK 调用这个端点
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 每个状态码先检查什么
