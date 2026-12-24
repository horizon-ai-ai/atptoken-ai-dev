# 决策模型 API：带类型的问题、概率，以及如何调用 Jev（2026）

> 来源: https://atptoken.ai/zh-cn/blog/decision-model-api-typed-questions-jev/
> 发表于: 2026-12-16 · 作者: hung-chien (技术商务经理)

决策模型 API 用一次同步调用，针对一段文字回答带类型的问题并附上概率。本文说明请求格式、三种问题类型、SDK 设置，以及在 ATP Token 上的计费。

## 重点摘要

- 决策模型 API 收一段文字和一组带类型的问题，每个问题回一个带类型的答案，并附上程序可以拿来设阈值的概率。
- 在 ATP Token 上用 POST /typesafe/v1/systemone 或 TypeSafe SDK 调用 Jev；请求内容照你送的原样交给模型，响应也原样传回。
- 决策调用只按输入 token 计费，能不能调用 Jev 由项目的允许模型清单决定。

决策模型 API 针对一段文字回答带类型的问题，例如是非题的概率、在有标签的选项中选一个，或依评分标准打分数，一次同步调用就完成。你送文字和问题，拿到每个问题一个带类型的答案，每个答案都附概率。ATP Token 上的决策模型 Jev 用 `POST /typesafe/v1/systemone` 调用，决策调用只按输入 token 计费。

本文说明什么时候该用决策模型、请求与响应的格式、三种问题类型，以及怎么在项目上设置。

## 为什么做判断时，聊天模型不是合适的工具

多数分流和审批逻辑需要的是一个值，不是一段文章：这张工单急不急、该由哪个团队处理、这次变更风险多高。聊天模型用文字回答，程序得自己解析回复，还得猜模型有多确定。

决策模型把值和概率放进你自己命名的栏位。程序拿概率和阈值比较就能动作：高于某个值就调用值班工程师，介于两个值之间送去人工复核，低于就忽略。阈值请用你自己流量中的已标注范例来决定，因为合适的数字取决于这个流程里判错一次的代价。

## 一个请求，三种问题类型

请求有 `model`、`state`（要判断的文字或物件）和 `questions` 物件。`questions` 里的每个 key 是你自己取的 id，答案会用同样的 id 传回。

### 是非题

一句要判断的叙述，答案是 0 到 1 之间的数字。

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

### 选择题

把选项放进 `criteria`，每个选项附一句说明。答案会指出选了哪个选项，并附每个选项的概率。

```json
"questions": {
  "team": {
    "type": "choice",
    "instructions": "Which team should handle this message?",
    "criteria": {
      "billing": "Invoices, refunds and payment problems",
      "outage": "The service is down or returning errors"
    }
  }
}
```

### 评分题

把有顺序的评分标准放进 `criteria`，由低到高。答案是这个标准上的分数，每个等级各有概率。

```json
"questions": {
  "severity": {
    "type": "score",
    "instructions": "How severe is the problem for the customer?",
    "criteria": ["No impact", "Degraded", "Cannot do their work"]
  }
}
```

一个请求可以放多个任何类型的问题。模型只读一次 `state`，所以问三个问题的成本大约是读一遍输入的成本。

## 响应长什么样子

```json
{
  "model": "jev-1.14.0",
  "answers": { "is_urgent": { "type": "noul", "noul": 0.99 } },
  "usage": { "input_tokens": 269, "output_tokens": 20 }
}
```

`answers` 的 id 和你的 `questions` 一致，`usage.input_tokens` 是计费量。ATP Token 把请求照你送的原样交给决策模型，响应也原样传回，所以你看到的栏位就是模型自己的栏位。

## 用 TypeSafe SDK 调用

官方 TypeSafe SDK 只要改 base URL 和密钥就能用。把 base URL 设成主机加上 `/typesafe`，SDK 会自己补上 `/v1/systemone`，压缩过的请求内容也接受。

```python
# pip install typesafe-sdk   (Python 3.10+)
import os
from typesafe_sdk import Noul, TypeSafeClient

client = TypeSafeClient(
    api_key=os.environ["ATP_API_KEY"],
    base_url="https://api.atptoken.ai/typesafe",
    model="jev",
)
r = client.system_one(
    state="Every request returns 500 and we cannot take orders.",
    questions={"is_urgent": Noul(instructions="The message conveys urgency")},
)
print(r.nouls["is_urgent"].noul)
```

`client.models.list()` 也能用，它会回传你的项目可以调用的决策模型，id 就是你放进 `model` 的值。[决策 API 参考](https://atptoken.ai/zh-cn/docs/decision)有 Node.js 版本和每个栏位的说明。

## 在 ATP Token 上设置

Jev 和平台上其他模型一样受治理：项目的允许清单有列它，项目才调用得到，而且一把密钥只属于一个项目。

1. 在控制台打开项目，把 `jev` 加进允许的模型。[模型目录](https://atptoken.ai/zh-cn/models)列出有哪些模型，项目实际能调用哪些由允许清单决定，这个区分在[模型目录与存取控制](https://atptoken.ai/zh-cn/blog/model-catalog-vs-access-control)有详细说明。
2. 替这个项目发一把密钥。每个工作负载一个项目、一把密钥，花费才追得到来源，道理写在[一项目一密钥](https://atptoken.ai/zh-cn/blog/one-project-one-key)。
3. 用这把密钥送上面的请求。
4. 打开项目的请求记录，拿输入 token 对照账单。

[阅读决策 API 参考](https://atptoken.ai/zh-cn/docs/decision)

## 费用与存取

决策调用只按输入 token 计费，所以费用跟著 `state` 加上问题文字的长度走，和答案长度无关。jev 的费率尚未公布，[价格页](https://atptoken.ai/zh-cn/pricing)目前标示为即将公布。要核对一笔费用，[怎么看懂 AI 账单](https://atptoken.ai/zh-cn/blog/how-to-read-your-ai-bill)的逐步方法同样适用，因为每次决策调用都是项目请求记录里的一笔，有自己的输入 token 数。

允许清单是逐项目检查的，所以你可以让一个团队调用 Jev、另一个团队不能，密钥外泄时也只能碰到所属项目的模型。

## 需要处理的错误

| 状态 | 意思 | 该怎么做 |
|---|---|---|
| 400 | 缺少 `model` | 送决策模型 id，例如 `jev` |
| 401 | API 密钥缺少或无效 | 检查密钥和它所属的项目 |
| 402 | 项目已没有余额 | 为项目充值点数 |
| 422 | 这个模型不是你的项目可以调用的决策模型 | 加进允许清单，或修正 id |

模型本身的错误会照它送出的原样传回。完整清单在[错误码参考](https://atptoken.ai/zh-cn/docs/errors)。

[建立项目密钥并送出第一个决策请求](https://atptoken.ai/zh-cn/docs/quickstart)

## 延伸阅读

- [模型目录与存取控制](https://atptoken.ai/zh-cn/blog/model-catalog-vs-access-control)
- [一项目一密钥](https://atptoken.ai/zh-cn/blog/one-project-one-key)
- [怎么看懂 AI 账单](https://atptoken.ai/zh-cn/blog/how-to-read-your-ai-bill)

## 常见问题

### 什么是决策模型 API？

它是针对一段文字回答带类型问题的 API，例如是非题的概率、在有标签的选项中选一个，或依评分标准打分数，一次同步调用就完成。答案是附有概率的结构化栏位，程序不用解析文章就能直接处理。

### Jev 端点支持哪些问题类型？

请求带一个 questions 物件，每个问题有 type、instructions，选择题和评分题另外有 criteria。本文的范例用是非题（noul）、选择题和评分题，这三种是官方 TypeSafe SDK 会组出来的格式。

### 在 ATP Token 上，Jev 的调用怎么计费？

只按输入 token 计费。响应里的 usage.input_tokens 就是计费量，费用记在拥有该 API 密钥的项目。

### 怎么用程序调用 Jev？

用项目密钥送 POST /typesafe/v1/systemone，或把官方 TypeSafe SDK 的 base URL 指到 https://api.atptoken.ai/typesafe 并把 model 设为 jev。这个模型必须在项目的允许清单内。

---

Tags: 决策模型 API, Jev, 带类型问题, ATP
