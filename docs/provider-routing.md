# Provider routing & fallbacks

> Source: https://atptoken.ai/docs/provider-routing/

Each model on the platform has one or more providers. You call one model id. The Gateway picks a provider for the request and can switch to another when that one has problems, so the model stays available.

## One model id, several providers behind it

The providers for each model, and their order, are configured on the platform side, not per request. Your client only names the model, using an id from `GET /v1/project/models`, the project's full list (see [List the models your key can use](https://atptoken.ai/docs/models.md)). Which provider serves it is handled for you and can change between requests without any code change on your side.

A listed model can still be temporarily unavailable. If no provider can run it, the request returns an error from the table below.

## Fallback behavior

When a provider fails or times out, the Gateway moves on to the model's next available provider. You may still see these status codes:

| Code | Meaning |
|---|---|
| `502` | A provider connection failed or timed out. Safe to retry. |
| `503` | None of the model's providers can take requests right now. Wait for `Retry-After` (60s), then retry. If the message is `no providers configured for this model`, don't retry: check that you are calling the right endpoint, or use another model. |
| `429` | A provider's rate limit or quota was reached, or a provider is paused for a short time. Wait for `Retry-After` if it is present. |

See [Error codes](https://atptoken.ai/docs/errors.md) for the full list. Every API response carries an `x-request-id` header. Include it when you contact support about a route that behaves unexpectedly. It's the only ID you can use to trace the request; one you send yourself is ignored.

> **Settings that are not public**
>
> The order in which providers are chosen, how often they are checked, and when one is paused are not public. You can rely on one or more providers per model, automatic fallback, and the status codes above.

## Next steps

- [Error codes](https://atptoken.ai/docs/errors.md) — The full list of status codes, including `502`, `503`, and `429`.
- [List the models your key can use](https://atptoken.ai/docs/models.md) — List the model ids you can name in a request.
- [How it works](https://atptoken.ai/docs/how-it-works.md) — Follow one request through auth, model access, routing, and metering.
