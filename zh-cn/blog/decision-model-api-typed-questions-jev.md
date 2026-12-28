# 决策模型 API：让 Jev 回答判断题、选择题和评分题

> 来源: https://atptoken.ai/zh-cn/blog/decision-model-api-typed-questions-jev/
> 发表于: 2026-12-16 · 作者: Hung Chien (技术商务经理)

决策模型 API 对一段文本回答判断题、选择题和评分题，每题返回答案和概率，代码可以直接按概率设阈值。以 Jev 为例，只按输入 token 计费，附请求示例和 SDK 设置。

## 重点摘要

- 决策模型 API 接收一段文本和几个限定了答案类型的问题，每题返回一个答案和概率，程序可以直接按概率设阈值。
- 在 ATP Token 上用 POST /typesafe/v1/systemone 或 TypeSafe SDK 调用 Jev；请求内容会原样转给模型，响应也原样返回。
- 决策调用只按输入 token 计费，项目启用了 Jev 才能调用。

决策模型 API 针对一段文本回答问题，每题限定答案类型：判断题给概率，选择题从你列的选项里挑一个，评分题按评分标准打分。一次同步调用就返回每题的答案和概率。ATP Token 上的决策模型 Jev 用 `POST /typesafe/v1/systemone` 调用，只按输入 token 计费。

## 为什么对话模型不适合做判断

分流和审批通常只需要一个明确的值：这张工单急不急、该由哪个团队处理、这次变更风险有多高。对话模型回答的是一段文字，程序得自己解析，还得猜模型有多大把握。

决策模型把值和概率放进你自己命名的字段。程序拿概率和阈值一比，就知道下一步怎么做：高于某个值就通知值班工程师，介于两个值之间转人工复核，更低的就忽略。阈值要用自己业务里标注过的样例来定，多少合适，看这个流程判错一次的代价有多大。

## 一个请求，三种问题类型

请求包含 `model`、`state`（要判断的文本或对象）和 `questions` 对象。`questions` 里的每个 key 是你自己取的 id，答案会用同样的 id 返回。

### 判断题

给出一句要判断的陈述，答案是 0 到 1 之间的数字。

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

把选项放进 `criteria`，每个选项附一句说明。答案会写明选中的选项，并给出每个选项的概率。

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

把评分标准由低到高放进 `criteria`。答案是按这个标准打出的分数，并给出每个等级的概率。

```json
"questions": {
  "severity": {
    "type": "score",
    "instructions": "How severe is the problem for the customer?",
    "criteria": ["No impact", "Degraded", "Cannot do their work"]
  }
}
```

一个请求里可以放多个问题，类型不限。模型只读一次 `state`，所以问三个问题，成本也和读一遍输入差不多。

## 响应格式

```json
{
  "model": "jev-1.14.0",
  "answers": { "is_urgent": { "type": "noul", "noul": 0.99 } },
  "usage": { "input_tokens": 269, "output_tokens": 20 }
}
```

`answers` 的 id 和你的 `questions` 一致，`usage.input_tokens` 是计费量。ATP Token 把请求原样转给决策模型，响应也原样返回，所以你看到的字段就是模型自己的字段。

## 用 TypeSafe SDK 调用

官方 TypeSafe SDK 只要改 base URL 和密钥就能用。把 base URL 设为域名加 `/typesafe`，SDK 会自动补上 `/v1/systemone`；接口也支持压缩过的请求体。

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

`client.models.list()` 也能用，它会返回你的项目可以调用的决策模型，id 就是 `model` 要填的值。[决策 API 参考](https://atptoken.ai/zh-cn/docs/decision)有 Node.js 版本和每个字段的说明。

## 启用 jev，发出第一个请求

Jev 和平台上其他模型用同一套规则：项目启用了它才能调用；一把密钥只属于一个项目。

1. 在控制台打开项目，把 `jev` 加进可用模型；还没有项目，就先按[快速开始](https://atptoken.ai/zh-cn/docs/quickstart)创建一个。[模型目录](https://atptoken.ai/zh-cn/models)列的是平台有哪些模型，项目能调用哪些要看项目自己的设置，两者的区别见[模型目录里有的模型，为什么调用还是返回 403](https://atptoken.ai/zh-cn/blog/model-catalog-vs-access-control)。
2. 给这个项目发一把密钥。每个工作负载用一个项目、一把密钥，才查得到钱花在哪里，原因见[一个项目一把密钥](https://atptoken.ai/zh-cn/blog/one-project-one-key)。
3. 用这把密钥发送上面的请求。
4. 打开项目的请求记录，用输入 token 数核对账单。

## 费用与访问权限

决策调用只按输入 token 计费，所以费用取决于 `state` 和问题文字的长度，和答案长短无关。费率是每百万输入 token 0.042 美元，列在 [Jev 模型页](https://atptoken.ai/zh-cn/models/jev/)。要核对某次费用，照[大模型 token 费用怎么算](https://atptoken.ai/zh-cn/blog/how-to-read-your-ai-bill)里的步骤做：每次决策调用在项目的请求记录里都是单独一条，写明输入 token 数。

模型权限按项目检查，所以可以只让某个团队调用 Jev；密钥万一泄露，也只能调用所属项目的模型。

## 需要处理的错误

| 状态 | 含义 | 怎么处理 |
|---|---|---|
| 400 | 缺少 `model` | 传入决策模型 id，例如 `jev` |
| 401 | API 密钥缺少或无效 | 检查密钥和它所属的项目 |
| 402 | 项目已没有余额 | 再给项目分配点数 |
| 422 | 这个模型不是你的项目可以调用的决策模型 | 在项目里启用该模型，或改正 id |

模型自己返回的错误会原样传给你。完整列表见[错误码](https://atptoken.ai/zh-cn/docs/errors)。

## 延伸阅读

- [模型目录里有的模型，为什么调用还是返回 403](https://atptoken.ai/zh-cn/blog/model-catalog-vs-access-control)
- [一个项目一把密钥](https://atptoken.ai/zh-cn/blog/one-project-one-key)
- [大模型 token 费用怎么算](https://atptoken.ai/zh-cn/blog/how-to-read-your-ai-bill)

## 常见问题

### 什么是决策模型 API？

决策模型 API 针对一段文本回答问题，每题限定答案类型：判断题给出概率，选择题从给定的选项里选一个，评分题按评分标准打分，一次同步调用就能完成。答案是带概率的结构化字段，程序不用解析大段文字就能直接处理。

### Jev 端点支持哪些问题类型？

请求里有一个 questions 对象，每个问题都有 type 和 instructions，选择题和评分题还有 criteria。文中的示例用了判断题（noul）、选择题和评分题，官方 TypeSafe SDK 生成的就是这三种格式。

### 在 ATP Token 上，Jev 的调用怎么计费？

只按输入 token 计费。响应里的 usage.input_tokens 就是计费量，费用记在该 API 密钥所属的项目。

### 怎么用程序调用 Jev？

用项目密钥调用 POST /typesafe/v1/systemone，或把官方 TypeSafe SDK 的 base URL 设为 https://api.atptoken.ai/typesafe 并把 model 设为 jev。项目要先启用这个模型。

---

Tags: 决策模型 API, Jev, 限定答案类型, ATP
