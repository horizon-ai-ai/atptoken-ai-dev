# 密钥放在哪里

> Source: https://atptoken.ai/zh-cn/docs/auth/

Gateway 可从下列位置读取项目（project）API 密钥。`Authorization: Bearer` 和 `x-api-key` 在每个端点都有效，所以官方 OpenAI、Anthropic、Google GenAI SDK 都不用改，只要换 base URL。Gateway 会在转送请求前移除这把密钥。

## 先拿到密钥

密钥不是从 API 申请的。到 [atptoken.ai](https://atptoken.ai) 登录，依序选择或建立 组织 → 工作区 → 项目，再到项目里建立密钥。一把密钥属于一个项目：能用哪些模型、费用算在谁头上，都由那个项目决定。见[管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys/)。

## 密钥放在哪里

| 位置 | 使用者 |
|---|---|
| `Authorization: Bearer atp-…` | OpenAI SDK、curl |
| `x-api-key: atp-…` | Anthropic SDK（`api_key=`）、curl |
| `x-goog-api-key: atp-…` | Google GenAI SDK |
| `?key=atp-…` | Gemini REST client。Log 会遮蔽这个 query param——可以的话优先用 header。 |

## 验证失败时

没带、被停用、过期或不存在的密钥，都回 `401`，代码是 `token_revoked`，消息是「API key has been revoked or does not exist」。**完全没送密钥也是同一个错误**，所以先确认 header 真的有送出去，再怀疑密钥本身。

`403` 是另一回事：密钥没问题，但模型不在这个项目的允许清单上。见[错误码](https://atptoken.ai/zh-cn/docs/errors/)。

## 登录控制台

申请密钥、充值、读控制台 API，起点都一样：有一个人在浏览器里到 [atptoken.ai](https://atptoken.ai) 登录。控制台没有 API 密钥、服务账号或机器登录。

### 用 Google 或 GitHub 登录

用 Google（含 Google Workspace 账号）或 GitHub 登录。

不用先有账号。如果这个 Google 或 GitHub 账号还没有绑定任何账号，登录页会请你同意服务条款与隐私政策（有推荐码也可以填），然后替你创建账号并完成绑定。Google 或 GitHub 账号需要有已确认的邮箱。

如果这个邮箱已经有 ATP Token 账号，不会创建新账号，也不会自动合并：请用原本的方式登录，再到账号页连接 Google 或 GitHub。你仍然可以在[注册页](https://atptoken.ai/zh-cn/signup/)用工作邮箱创建账号。

新账号第一次登录时，会要求先设置两步验证（验证器 App），完成后才能使用控制台。

### 创建账号要过人机验证

创建账号与第一次登录都要通过人机验证，而只有浏览器答得出来。没带答案的请求回 `400`，`reason` 是 `captcha_required`；答案验不过的回 `400`，`reason` 是 `captcha_invalid`。

## 下一步

- [管理 API 密钥](https://atptoken.ai/zh-cn/docs/console-keys/) — 建立项目密钥，以及撤销密钥
- [错误码](https://atptoken.ai/zh-cn/docs/errors/) — `401` 代表什么、先检查什么
- [快速开始](https://atptoken.ai/zh-cn/docs/quickstart/) — 用项目密钥送出第一个请求
