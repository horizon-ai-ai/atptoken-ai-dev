# 验证方式：API 密钥放在哪里

> Source: https://atptoken.ai/zh-cn/docs/auth/

Gateway 可从下列位置读取项目（project）API 密钥。`Authorization: Bearer` 和 `x-api-key` 在每个端点都有效；Google GenAI SDK 发送的 `x-goog-api-key` 也能读取。所以官方 OpenAI、Anthropic、Google GenAI SDK 只要换 base URL 和密钥就能用。Gateway 会在转发请求前移除这把密钥。

## 先拿到密钥

密钥不能通过 API 申请。请登录 [atptoken.ai](https://atptoken.ai)，依次选择或创建组织、工作区和项目，再到项目里创建密钥。一把密钥属于一个项目：能用哪些模型、费用从哪里扣，都由这个项目决定。见[管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys.md)。

## 密钥放在哪里

| 位置 | 适用于 |
|---|---|
| `Authorization: Bearer atp-…` | OpenAI SDK、curl |
| `x-api-key: atp-…` | Anthropic SDK（`api_key=`）、curl |
| `x-goog-api-key: atp-…` | Google GenAI SDK |
| `?key=atp-…` | Gemini REST 客户端。日志会对这个查询参数脱敏，但仍建议优先使用请求头。 |

## 验证失败时

没带密钥，或密钥已停用、已过期、不存在，都返回 `401`，错误码是 `token_revoked`，报错信息是“API key has been revoked or does not exist”。先确认请求头确实发出去了，再检查密钥本身。

另外两种错误看起来很像，但和你的密钥无关：

- `401` 加上 `authentication_error`：模型的服务拒绝了这次调用。换一个模型，并把 `x-request-id` 发给我们。
- `403`：返回 JSON，是项目没有启用这个模型；返回 HTML 页面，是 URL 写错了，通常是 base URL 少了 `/v1`。

完整列表见[错误码](https://atptoken.ai/zh-cn/docs/errors.md)。密钥泄露时，按[管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys.md)的步骤处理。

## 登录控制台

申请密钥、充值、调用控制台 API，都要先由人在浏览器里登录 [atptoken.ai](https://atptoken.ai)。控制台不支持用 API 密钥、服务账号或程序登录。

### 用 Google 或 GitHub 登录

支持 Google 账号（含 Google Workspace）和 GitHub 账号。

不需要提前注册。如果这个 Google 或 GitHub 账号还没有绑定 ATP Token 账号，登录页会请你同意服务条款与隐私政策（有推荐码也可以填），然后自动创建账号并完成绑定。Google 或 GitHub 账号的邮箱必须已经验证。

如果这个邮箱已经有 ATP Token 账号，不会创建新账号，也不会自动合并：请用原来的方式登录，再到账号页连接 Google 或 GitHub。你仍然可以在[注册页](https://atptoken.ai/signup/)用工作邮箱创建账号。

新账号第一次登录时，会要求先设置两步验证（验证器 App），完成后才能使用控制台。

### 创建账号要通过人机验证

创建账号与第一次登录都要通过人机验证，只能在浏览器里完成。没带验证结果的请求返回 `400`，`reason` 是 `captcha_required`；验证未通过的返回 `400`，`reason` 是 `captcha_invalid`。

## 下一步

- [管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys.md) — 创建项目密钥，以及撤销密钥
- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — `401` 代表什么、先检查什么
- [快速开始](https://atptoken.ai/zh-cn/docs/quickstart.md) — 用项目密钥发送第一个请求
