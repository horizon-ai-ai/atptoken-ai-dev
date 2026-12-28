# 供应商路由与故障切换

> Source: https://atptoken.ai/zh-cn/docs/provider-routing/

平台上每个模型背后都有一家或多家供应商。请求里只需要写模型 ID，由 Gateway 为这次请求选一家供应商；某一家出问题时可以切换到另一家，模型照常可用。

## 一个模型 ID，背后有多家供应商

每个模型用哪些供应商、先后顺序怎么排，都由平台设置，不能在单次请求里指定。你的程序只需要写模型 ID（从 `GET /v1/project/models` 查，见[查询 API 密钥能用哪些模型](https://atptoken.ai/zh-cn/docs/models.md)）。实际由哪家供应商处理由 Gateway 决定，每次请求可能不同，你不用改代码。

清单上的模型也可能暂时没有可用的供应商，这时请求会返回下表的错误。

## 故障切换规则

当某家供应商失败或超时，Gateway 会切换到这个模型下一家可用的供应商。你可能看到的状态码：

| 状态码 | 含义 |
|---|---|
| `502` | 供应商连接失败或超时。可以重试。 |
| `503` | 该模型的供应商此刻都无法处理请求。请按 `Retry-After` 等待（60 秒）后再重试。报错是 `no providers configured for this model` 时不用重试：检查端点是否正确，或换一个模型。 |
| `429` | 供应商限流或配额用完，或供应商被短暂停用。响应里有 `Retry-After` 时按它等待。 |

完整清单见[错误码](https://atptoken.ai/zh-cn/docs/errors.md)。每个 API 响应都带 `x-request-id` 响应头，路由异常时把它发给技术支持，排查问题只能靠这个 ID。你自己传的 `x-request-id` 不会被采用。

> **不对外公开的设置**
>
> 供应商的选择顺序、多久检查一次、什么情况会停用，都不公开。可以确定的是：每个模型有一家或多家供应商，会自动故障切换，并返回上表的状态码。

## 下一步

- [错误码](https://atptoken.ai/zh-cn/docs/errors.md) — 完整的状态码清单，包含 `502`、`503` 与 `429`。
- [查询 API 密钥能用哪些模型](https://atptoken.ai/zh-cn/docs/models.md) — 查询请求里可以填的模型 ID。
- [运作方式](https://atptoken.ai/zh-cn/docs/how-it-works.md) — 一次请求怎么经过验证、模型授权、路由和计费。
