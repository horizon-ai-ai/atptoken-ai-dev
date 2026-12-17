# jev 决策模型

> Source: https://atptoken.ai/zh-cn/docs/jev/

`POST /typesafe/v1/systemone`

`jev` 是决策模型。你送一段文字（`state`）和有型别的 `questions`，它对每个问题回答一个机率。呼叫是同步的：body 照你送的转发，回应原样回来。

## 一览

| | |
| --- | --- |
| 模型 ID | `jev` |
| 端点 | `POST /typesafe/v1/systemone` |
| 输入 | `state`（要判断的内容）与 `questions`（以你自己的 id 当 key） |
| 计费 | **只按 input tokens**；没有 output 计量 |

## 请求

```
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

问题型别、回应栏位与错误见 [/typesafe/v1/systemone](https://atptoken.ai/zh-cn/docs/decision/)。官方客户端是 [TypeSafe SDK](https://atptoken.ai/zh-cn/docs/sdk-typesafe/)。

## 下一步

- [/typesafe/v1/systemone](https://atptoken.ai/zh-cn/docs/decision/) — 请求、回应与错误。
- [TypeSafe SDK](https://atptoken.ai/zh-cn/docs/sdk-typesafe/) — 官方客户端。
