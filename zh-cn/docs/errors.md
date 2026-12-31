# 错误码与处理方式

> Source: https://atptoken.ai/zh-cn/docs/errors/

查询 Gateway 返回的状态码代表什么、先检查什么，以及怎么处理。**遇到 4xx，要看报错信息，不要只看状态码。** Gateway 会原样透传模型自己的 4xx，报错信息里通常会直接写明是哪个字段、合法值是什么。

## 状态码

> **联系技术支持时附上 x-request-id**
>
> 每个 API 响应都有 `x-request-id` 响应头，在请求记录里就是靠它找到那次请求，联系技术支持时请附上。自己在请求里传的 request id 不会被采用。

| 状态码 | 含义 | 先检查 | 怎么处理 |
|---|---|---|---|
| `400` | 请求格式错误。媒体请求的常见原因：缺少 `model` 或 prompt、混用不同来源的素材、`asset_not_ready`、`asset_failed` | 报错信息，通常会指出是哪个字段 | 对照该端点的参数表修正后重新发送 |
| `401` | `token_revoked`：密钥有问题。`authentication_error`：你的密钥没问题，是模型的服务拒绝了这次调用 | 响应体里是哪一种 | 密钥有问题，看[验证方式](https://atptoken.ai/zh-cn/docs/auth.md)；其他见[401 的两种原因](#401-的两种原因) |
| `402` | `insufficient_quota`：点数用完 | 控制台“用量”的可用点数 | 这不是临时限流，不要重试。到“账单”充值；团队组织还要到“资源”分配点数 |
| `403` | 返回 JSON：项目没有启用这个模型。返回 HTML 页面：URL 写错了。返回纯文本：客户端被拦截 | 返回的是 JSON、HTML 还是纯文本 | 见[403 的原因](#403-的原因) |
| `404` | 请求里有东西找不到。报错是 `the request could not be processed as sent`，说明路径错了（写错，或 `/v1` 重复）。其他报错会写明是哪个任务或文件 ID，或这个模型读不到你上传的文件 | 报错信息，再看客户端实际请求的完整 URL | 修正路径或 ID。报错说文件不可用时，就把文件内容直接放进请求 |
| `409` | `Idempotency-Key` 已被占用，或媒体任务当前不能取消或删除 | 你是在创建任务，还是在取消任务 | 换新的 key 之前，先看[409 的原因](#409-的原因) |
| `422` | 这个模型不在这个端点提供（报错信息会**给出正确的端点**），或这个素材不能用于你指定的模型 | 报错信息里写的端点 | 改用那个端点，或改传公开 URL，不用素材 |
| `429` | 速率限制（RPM），或这个模型当前没有可用容量 | 响应的 `Retry-After` | 退避：按 `Retry-After` 等待后重试 |
| `502` | 模型的服务返回错误，或连接失败、超时 | — | 可以重试 |
| `503` | 当前没有可用容量、`balance_check_unavailable`，或 `no providers configured for this model` | 报错信息，再看 `Retry-After` | 前两种按 `Retry-After` 等待后重试；`no providers configured` 不用重试。见[503 的原因](#503-的原因) |
| `5xx` | 供应商或 Gateway 错误 | 响应头 `x-request-id` | 在控制台“请求记录”用 request ID 查询；联系技术支持时附上 |

### 401 的两种原因

- **`token_revoked`**：密钥没带、写错、过期或已撤销。先确认请求头真的发出去了，再看密钥是否以 `atp-` 开头、是否仍在启用中；不行就到“API 密钥”页重新创建。密钥放在哪个请求头见[验证方式](https://atptoken.ai/zh-cn/docs/auth.md)。
- **`authentication_error`**：你的密钥没问题，是模型的服务拒绝了这次调用。换一个模型，并把 `x-request-id` 发给我们。

### 403 的原因

- **返回 JSON，且是 `permission_denied`**（`/v1/embeddings` 和决策端点是 `permission_error`）：项目没有启用这个模型，或模型 ID 不存在。先对照 `GET /v1/project/models` 返回的模型 ID，再换一个模型，或请管理员到“资源”给项目启用这个模型。这次请求不收费。
- **返回 HTML 页面**：URL 写错了，通常是 base URL 少了 `/v1`。修正 base URL。这个页面没有进入 API，所以没有 `x-request-id`。
- **返回纯文本 `error code: 1010`**：客户端默认的 `User-Agent` 被拦截，例如 Python 自带的 `urllib`。自己设置一个 `User-Agent` 请求头即可。

### 409 的原因

- **创建视频时，同一个 key 还在处理**：稍等片刻，用**同一个** `Idempotency-Key` 重发。换新的 key 可能会多创建一个任务，也多收一次费用。
- **创建媒体任务时，这个 key 已经属于另一个任务**：换一个新的 key。视频、图像、语音各用各的 key。
- **取消或删除时，任务正在 `running`**：不能取消。
- **取消或删除时，费用还在结算**：稍后再试。

### 503 的原因

- **当前没有可用容量**：按 `Retry-After` 等待后重试。
- **`balance_check_unavailable`**：读取不到余额（**不是**余额不足），请求没有开始，也没有扣款。按 `Retry-After` 等待后重试。
- **`no providers configured for this model`**：常见原因是把图像、视频、语音或向量模型发到了对话端点。不用重试，改用这个模型对应的端点，或换一个模型。
- **取消媒体任务时**：没有取消成功，任务会继续执行并计费。请再取消一次。

### 速率限制的响应头

下面的响应头会告诉你请求上限、剩余次数，以及额度什么时候重置：

- **`/v1/chat/completions`、`/v1/responses` 与 Gemini 端点**：`x-ratelimit-limit-requests`、`x-ratelimit-remaining-requests`、`x-ratelimit-reset-requests`
- **`/v1/messages`**：`anthropic-ratelimit-requests-limit`、`anthropic-ratelimit-requests-remaining`、`anthropic-ratelimit-requests-reset`

`/v1/embeddings` 不返回这些响应头。遇到 `429`，按 `Retry-After` 等待后再重试。没有 `Retry-After` 时，依次等 1、2、4 秒再试，试几次仍不行就停止。

## 错误响应是什么样

响应体跟随你调用的端点格式。下面三段是同一个 `403`。

OpenAI 格式（`/v1/chat/completions`、`/v1/responses`）：

```json
{
  "error": {
    "code": "permission_denied",
    "message": "model not available for this project",
    "type": "permission_denied",
    "request_id": "01J..."
  }
}
```

Anthropic 格式（`/v1/messages`）：

```json
{
  "type": "error",
  "error": {
    "type": "permission_denied",
    "message": "model not available for this project",
    "request_id": "01J..."
  }
}
```

Gemini 格式（`/v1beta`）：

```json
{
  "error": {
    "code": 403,
    "status": "PERMISSION_DENIED",
    "message": "model not available for this project",
    "request_id": "01J..."
  }
}
```

`token_revoked` 在每个端点都一样。这里的 `error` 是字符串，不是对象，两种都要处理：

```json
{
  "error": "token_revoked",
  "message": "API key has been revoked or does not exist."
}
```

收到 HTML 页面而不是 JSON，说明请求没有到达 API。检查路径是否以 `/v1`、`/v1beta`、`/omni`、`/typesafe` 或 `/upload` 开头。

## 控制台登录的错误

这些错误来自控制台（`admin.atptoken.ai`），不是 Gateway。请求 `POST /api/users/login`，或把外部登录方式关联到账号时会遇到：两种操作都要证明你是真人，而人机验证只能在浏览器里完成。见[验证方式](https://atptoken.ai/zh-cn/docs/auth.md)。

- 400 — `captcha_required`：请求里没有人机验证的结果。脚本无法生成，请在浏览器登录。这次请求不计入账号的失败次数。
- 400 — `captcha_invalid`：传了结果但验证不通过，通常是重复使用或已经过期。请回到登录页重新登录。
- 503 — `captcha_unavailable` 或 `captcha_unconfigured`：我们这边的人机验证服务出了问题。你的请求没有问题，请重试。

## 怎么计费

按请求计费，不按尝试次数计费。一次请求在你的记录里可能有好几条，**不要相加**。

请求开始前先预留点数，完成后才实际扣款。`403` 在创建请求时就被拦下，不收费。`503 balance_check_unavailable` 的请求没有开始，也没有扣款。

## 看请求在哪一步被拦下

选一个场景，看请求被哪一道检查拦下、响应是什么样。

**一次请求在 ATP 里的路径**

| 步骤 | 检查 | 拦截时 |
| --- | --- | --- |
| 1. 客户端 | 带项目密钥发出 | — |
| 2. 密钥校验 | 密钥有效且已启用 | 401 |
| 3. 可用模型 | 项目已启用该模型 | 403 |
| 4. 点数 | 项目还有余额 | 402 |
| 5. 限流 | 未超出限制 | 429 |
| 6. 供应商 | 路由与故障切换 | — |
| 7. 记录与计费 | 按点数计量 | — |

| 场景 | 停在 | 状态 | 响应 |
| --- | --- | --- | --- |
| 放行 | 记录与计费 | 200 OK | 响应头：`x-ratelimit-limit-requests`, `x-ratelimit-remaining-requests`, `x-ratelimit-reset-requests` — 响应体由供应商返回，格式与你使用的 SDK 一致。限流响应头告诉你还剩多少额度。 |
| 密钥无效 | 密钥校验 | 401 Unauthorized | `{"message":"API key has been revoked or does not exist.","error":"token_revoked"}` |
| 模型未启用 | 可用模型 | 403 Forbidden | `{"error":{"message":"model not available for this project","type":"permission_denied","request_id":"..."}}` |
| 点数用完 | 点数 | 402 Payment Required | 错误响应体沿用 SDK 的错误格式：钱包或项目余额已用完。充值后恢复；重试没有用。 |
| 被限流 | 限流 | 429 Too Many Requests | 错误响应体沿用 SDK 的错误格式：限流、配额或供应商冷却。退避后重试；有 Retry-After 就按它等。 |

## 返回 200 但内容为空

请求可能返回 `200 OK`，消息却是空的。这不是错误，只是没有生成文本，几乎都和请求参数有关。最常见的原因是推理模型（extended thinking）的 `max_tokens` 设得太低：还没生成可见输出，额度就被内部推理用完了。

在 `/v1/chat/completions`，这时 `finish_reason` 是 `length` 或 `max_output_tokens`，取决于模型；`usage` 里能看到模型用掉的 token。有些模型会把推理内容放在 `message.reasoning_content`。

解决办法：把 `max_tokens` 调到足够覆盖“思考预算 + 预期输出”，或关闭 extended thinking。读取文本之前，先检查 `finish_reason` / `stop_reason`。

返回 `200` 也不代表模型看到了你发送的全部内容。少一条消息的请求依然合法，依然返回 `200`。

不属于这个端点的写法也可能被忽略：把 OpenAI 的 `role: "tool"` 发到 `/v1/messages`，有的模型返回 `400`，有的返回 `200`，却忽略这条消息。在这个端点，工具结果要放在 `user` 消息的 `tool_result` 里。

要确认内容确实送达，可以在消息里放一个模型猜不到的值，再让它回答出来。

## 下一步

- [验证方式](https://atptoken.ai/zh-cn/docs/auth.md) — 密钥放在哪里，以及 `401` 代表什么。
- [管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys.md) — 密钥泄露时怎么处理。
- [/v1/chat/completions](https://atptoken.ai/zh-cn/docs/chat.md) — 设好 `max_tokens`，让推理模型产生可见输出。
- [请求记录](https://atptoken.ai/zh-cn/docs/console-api-logs.md) — 用 request ID 查到失败的那次请求。
