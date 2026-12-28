# 大模型 token 费用怎么算：公式、五个模型实算、账单怎么看

> 来源: https://atptoken.ai/zh-cn/blog/how-to-read-your-ai-bill/
> 发表于: 2026-07-21 · 作者: Hung Chien (技术商务经理)

大模型 token 费用这样算：输入 token 乘输入单价，加上输出 token 乘输出单价。同一条客服回复在 gpt-5.5 上是 0.01878 美元，在 qwen-3-7-flash 上不到 0.0001 美元，相差 204 倍。

## 重点摘要

- 单次请求的 token 费用 = 输入 token × 输入单价 + 输出 token × 输出单价，单价按每 100 万 token 计。claude-sonnet-4-6（$3 / $15）处理 1,284 个输入与 412 个输出 token，成本是 $0.010032，也就是 ATP Token 的 1.0032 点。
- 同一个请求在 gpt-5.5 上要 $0.01878，在 qwen-3-7-flash 上只要 $0.00009208，相差 204 倍。选哪个模型，对账单的影响比其他任何设置都大。
- 常见模型的输出单价是输入的 2 到 6 倍，推理 token 也按输出计费。看账单时先看项目和模型，再到请求记录里查具体的请求；请求记录只保留 7 天。

大模型 token 费用，就是把模型读入（输入）和写出（输出）的 token 各自乘以单价，再相加；单价按每 100 万 token 计。公式只有三步，账单上比较难懂的是输出、缓存和推理 token，下面分开说明。

以下单价均为各模型页上的 ATP 价格，截至 2026 年 10 月。

## token 费用计算公式

只要是按 token 计价的 API，单次请求的成本都按这三步算：

1. 输入成本 = 输入 token × 输入单价 ÷ 1,000,000
2. 输出成本 = 输出 token × 输出单价 ÷ 1,000,000
3. 请求成本 = 输入成本 + 输出成本

在 ATP Token 上，这笔费用会以点数从项目余额中扣除，[1 点 = 0.01 美元](https://atptoken.ai/zh-cn/docs/credits)。点数 = 美元成本 × 100。

### 算一个例子：客服机器人的一条回复

客服机器人把 1,284 token 的提示词（系统提示词、检索到的帮助中心片段、客户消息）发给 claude-sonnet-4-6，单价为每 100 万 token 输入 $3、输出 $15，收到 412 token 的回答。

- 输入：1,284 × $3 ÷ 1,000,000 = $0.003852
- 输出：412 × $15 ÷ 1,000,000 = $0.00618
- 合计：$0.010032 = 1.0032 点

每月 10 万条回复就是 $1,003.20。在这个请求里，输出只占 token 数的 24%，却占成本的 61.6%。

### 可以直接复制的 token 费用计算器

SDK 返回的内容本身就带有 token 数。OpenAI 格式的字段是 `usage.prompt_tokens` 与 `usage.completion_tokens`，Anthropic 格式则是 `usage.input_tokens` 与 `usage.output_tokens`。

```python
RATES = {  # 每 100 万 token 美元：(输入, 输出)，ATP 价格
    "gpt-5.5": (5.00, 30.00),
    "claude-sonnet-4-6": (3.00, 15.00),
    "gemini-3-5-flash": (1.50, 9.00),
    "deepseek-v4-flash": (0.20, 0.40),
    "qwen-3-7-flash": (0.03, 0.13),
}

def token_cost(model, input_tokens, output_tokens):
    rate_in, rate_out = RATES[model]
    usd = (input_tokens * rate_in + output_tokens * rate_out) / 1_000_000
    return usd, usd * 100  # (美元, ATP 点数)

print(token_cost("claude-sonnet-4-6", 1284, 412))  # 约 (0.010032, 1.0032)
```

## 同一个请求，5 个模型各要多少钱

还是上面的请求（输入 1,284 token、输出 412 token），换成五个模型分别计算。qwen-3-7-flash 按提示词 32K token 以内那一档的单价计算。

| 模型 | ATP 价格（每 100 万 token 输入 / 输出） | 单次成本 | 单次点数 | 每 10 万次 |
|---|---|---|---|---|
| [gpt-5.5](https://atptoken.ai/zh-cn/models/gpt-5.5/) | $5 / $30 | $0.01878 | 1.878 | $1,878.00 |
| [claude-sonnet-4-6](https://atptoken.ai/zh-cn/models/claude-sonnet-4-6/) | $3 / $15 | $0.010032 | 1.0032 | $1,003.20 |
| [gemini-3-5-flash](https://atptoken.ai/zh-cn/models/gemini-3-5-flash/) | $1.50 / $9 | $0.005634 | 0.5634 | $563.40 |
| [deepseek-v4-flash](https://atptoken.ai/zh-cn/models/deepseek-v4-flash/) | $0.20 / $0.40 | $0.0004216 | 0.04216 | $42.16 |
| [qwen-3-7-flash](https://atptoken.ai/zh-cn/models/qwen-3-7-flash/) | $0.03 / $0.13 | $0.00009208 | 0.009208 | $9.21 |

这张表假设各模型的 token 数相同，只比较单价。实际上每家的 tokenizer 切分方式不同，token 数也会不同。Anthropic 的文档写明，同样的文本用 Claude 4.7 及以后模型的 tokenizer 切分，token 数大约会多 30%（[Anthropic 定价](https://platform.claude.com/docs/en/about-claude/pricing)）。所以同一段 1,284 token 的提示词，在 4.7 及以后的模型上会接近 1,670 token。比较模型前，先用自己的提示词测一遍，回答质量也要对照着看，例如 [DeepSeek vs Claude 对比](https://atptoken.ai/zh-cn/compare/deepseek-vs-claude/)。

## 为什么账单的大头是输出 token

钱主要花在哪里，要看输出单价是输入单价的几倍。

| 模型 | 输出单价 ÷ 输入单价 | 上例中输出占成本比例 |
|---|---|---|
| gpt-5.5 | 6 倍 | 65.8% |
| claude-sonnet-4-6 | 5 倍 | 61.6% |
| deepseek-v4-flash | 2 倍 | 39.1% |

实际影响有两点。第一，在 5 倍或 6 倍的模型上，缩短回答比缩短提示词更省钱：在 claude-sonnet-4-6 上少写 200 个输出 token 能省 $0.003，相当于少发 1,000 个输入 token。第二，需要生成大量文本的工作（起草、生成代码、写报告），估算成本时主要看预计输出多长。

## 缓存输入与推理 token

厂商价目表上还有两种 token，第一次看账单的人容易看不懂。

### 缓存输入：单价由各厂商自己定

有些厂商对命中缓存的重复提示词前缀收较低的单价，具体价格和规则因厂商和模型而异。在 ATP Token 上，部分文本模型的缓存输入价格也较低。做预算时先按完整的输入和输出价格估算（[价格与计费方式](https://atptoken.ai/zh-cn/docs/pricing-model)），缓存省下的部分不要先算进去。

### 推理 token 按输出计费

推理模型回答前会先思考，这些看不见的 token 也要付费。OpenAI 写明推理 token 按输出 token 计费（[OpenAI 推理指南](https://developers.openai.com/api/docs/guides/reasoning)）。Anthropic 也把 extended thinking 的 token 按输出计费（[Claude Code 成本](https://code.claude.com/docs/en/costs)）。如果上面那条客服回复在 claude-sonnet-4-6 上用了 1,500 个 thinking token，就多出 1,500 × $15 ÷ 1,000,000 = $0.0225，单次成本从 $0.010032 变成 $0.032532，约 3.2 倍。

日志里有一种让人困惑的情况也和推理有关：返回 `200`，内容却是空的。`max_tokens` 设得太低时，模型把额度全用在思考上，没有写出文本。在 ATP 上，这类请求的用量通常显示为零，也不扣点数。解决方法是调高 `max_tokens`（[错误码](https://atptoken.ai/zh-cn/docs/errors)）。

## 单次请求记录能看出什么

月度总额只能告诉你花了多少，单次请求记录还能看出是哪个项目、哪个模型、用了多少 token。下面是一条示意记录，列出计算单次成本需要的字段，并不是 ATP 实际的日志格式。

```json
{
  "request_id": "req_example_01",
  "project": "support-bot-prod",
  "model": "claude-sonnet-4-6",
  "input_tokens": 1284,
  "output_tokens": 412,
  "cost_usd": 0.010032,
  "cost_credits": 1.0032
}
```

在 ATP Token 里，这些信息分布在三个地方：

- 请求记录（一次请求可能有好几条，不要相加）：时间、所属工作区与项目、模型、端点、HTTP 状态、供应商结果、输入与输出 token、计费状态与请求 ID。可按时间、工作区或项目、模型、状态或请求 ID 筛选（[用量与记录](https://atptoken.ai/zh-cn/docs/monitoring)）。日志保留 7 天，费用异常要在一周内查。
- 账务事件，也就是逐条的计费明细，控制台可以查看 90 天，可按模型、密钥、计费状态或请求 ID 筛选（[账务与充值](https://atptoken.ai/zh-cn/docs/console-api-billing)）。计费以这份明细为准。
- 用量页，按模型与 API 密钥汇总一段时间内的点数与 token。

每个响应还带有 `x-request-id` 响应头，工程师可以用它把应用日志里的某次调用，对应到控制台里的那条记录。

## 三种账单异常与排查方法

### 某一周费用突然上涨

在用量页按 API 密钥排序。如果密钥和项目一一对应，马上就能看出是哪个项目涨了、该找谁。接着在请求记录里筛选该项目，比较上涨前后每次请求的 token 数。输入从约 1,300 涨到 13,000 token，通常是有人改成了每一轮都发送整份文档。

### 单价没错，总额却对不上

看看各模型的占比有没有变。10 万条客服回复里，只要有 20% 从 claude-sonnet-4-6 换到 gpt-5.5，流量不变，当月费用也会从 $1,003.20 变成 $1,178.16。

### 请求成功却没有文本

在日志里找推理模型返回 `200`、输出 token 却为零的记录，再把 `max_tokens` 调高，让思考和回答都够用。

## 让每笔费用都查得到负责人

1. 每个服务、每个环境各建一个项目，各配一把 `atp-` 密钥。这样在用量页按密钥看，就等于按负责人看。
2. 为每个项目分配点数。每次请求都从这笔额度里扣点，余额用完后会返回 `402`（[创建带预算上限的团队](https://atptoken.ai/zh-cn/docs/cb-budget-caps)）。项目也可以开启自动充值，设置触发阈值与每月上限。
3. 记录每个响应的 `usage` 与模型 ID，每周按项目运行一次上面的计算器。
4. 月底用账务事件对账；最近 7 天的细节，到请求记录里查。

手上已经有一条想查的请求，可以照着[从一次请求到月底对账](https://atptoken.ai/zh-cn/docs/console-reconcile)，从请求记录一路查到扣款明细。

## 延伸阅读

- [大模型成本怎么降](https://atptoken.ai/zh-cn/blog/enterprise-ai-cost-management-guide)
- [大模型上线后账单为什么暴涨](https://atptoken.ai/zh-cn/blog/why-ai-bills-explode-after-go-live)
- [什么是智能体税](https://atptoken.ai/zh-cn/blog/what-is-the-agent-tax)

## 常见问题

### 大模型 token 费用怎么计算？

输入 token 乘以模型的输入单价，输出 token 乘以输出单价；单价按每 100 万 token 计，所以两项都要除以 1,000,000，最后相加。例如 claude-sonnet-4-6（$3 / $15）处理 1,284 个输入与 412 个输出 token，成本是 $0.003852 + $0.00618 = $0.010032。

### 为什么输出 token 比输入 token 贵？

因为厂商对生成内容的定价比读取内容高。按 ATP 价格，gpt-5.5 的输出单价是输入的 6 倍，claude-sonnet-4-6 是 5 倍，deepseek-v4-flash 是 2 倍，所以提示词短、回答长的请求，成本大多在输出上。

### 推理 token 要付费吗？

要。OpenAI 与 Anthropic 都把推理（thinking）token 按输出 token 计费，即使它不会出现在回答里。在 claude-sonnet-4-6 上多用 1,500 个 thinking token，单次请求就多 $0.0225。

### 在 ATP Token 上一次请求会扣多少点数？

1 点 = 0.01 美元，所以点数 = 美元成本 × 100。$0.010032 的请求扣 1.0032 点。余额显示到小数点后四位。

### ATP 的请求记录保留多久？

请求记录保留 7 天，用于排查问题。计费以账务事件（billing events）为准，在控制台可以查看 90 天的明细。

---

Tags: 大模型 token 费用, AI 账务, ATP
