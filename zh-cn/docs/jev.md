# jev 决策模型

> Source: https://atptoken.ai/zh-cn/docs/jev/

`POST /typesafe/v1/systemone`

`jev` 是决策模型。你发送一段文本（`state`）和限定答案类型的 `questions`，它逐题回答，并给出概率。调用是同步的：请求体原样转发，响应原样返回。

## 概览

| | |
| --- | --- |
| 模型 ID | `jev` |
| 端点 | `POST /typesafe/v1/systemone` |
| 输入 | `state`（要判断的内容）与 `questions`（key 用你自己的 id） |
| 计费 | **只按输入 token**，没有输出费用 |

## 请求

```bash
curl https://api.atptoken.ai/typesafe/v1/systemone \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "jev",
    "state": "Every request returns 500 and we cannot take orders.",
    "questions": {
      "is_urgent": { "type": "noul", "instructions": "The message conveys urgency" }
    }
  }'
```

问题类型、响应字段与错误见 [/typesafe/v1/systemone](https://atptoken.ai/zh-cn/docs/decision.md)。官方客户端是 [TypeSafe SDK](https://atptoken.ai/zh-cn/docs/sdk-typesafe.md)。

## 下一步

- [/typesafe/v1/systemone](https://atptoken.ai/zh-cn/docs/decision.md) — 请求、响应与错误。
- [TypeSafe SDK](https://atptoken.ai/zh-cn/docs/sdk-typesafe.md) — 官方客户端。
