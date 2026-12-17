# jev decision model

> Source: https://atptoken.ai/docs/jev/

`POST /typesafe/v1/systemone`

`jev` is the decision model. You send a piece of text (`state`) and typed `questions`; it answers each one with a probability. The call is synchronous: the body is forwarded as you send it and the response comes back unchanged.

## At a glance

| | |
| --- | --- |
| Model id | `jev` |
| Endpoint | `POST /typesafe/v1/systemone` |
| Input | `state` (what to judge) and `questions` (keyed by your own ids) |
| Billing | **input tokens only**; there is no output meter |

## Request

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

Question types, response fields and errors are on [/typesafe/v1/systemone](https://atptoken.ai/docs/decision/). The official client is the [TypeSafe SDK](https://atptoken.ai/docs/sdk-typesafe/).

## Next steps

- [/typesafe/v1/systemone](https://atptoken.ai/docs/decision/) — Request, response and errors.
- [TypeSafe SDK](https://atptoken.ai/docs/sdk-typesafe/) — The official client.
