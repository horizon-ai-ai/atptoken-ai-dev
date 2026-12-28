# /typesafe/v1/systemone

> Source: https://atptoken.ai/docs/decision/

`POST /typesafe/v1/systemone`

Ask typed questions about a piece of text and get answers with probabilities, in one synchronous call. The body is forwarded to the decision model as you send it, and its response comes back unchanged. Decision calls are billed on **input tokens only**.

## Request

`state` is what to judge. `questions` holds one entry per thing you want to know, keyed by your own ids.

```curl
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

```Python
import os
import requests

r = requests.post(
    "https://api.atptoken.ai/typesafe/v1/systemone",
    headers={"Authorization": f"Bearer {os.environ['ATP_API_KEY']}"},
    json={
        "model": "jev",
        "state": "Every request returns 500 and we cannot take orders.",
        "questions": {"is_urgent": {"type": "noul", "instructions": "The message conveys urgency"}},
    },
)
print(r.json()["answers"])
```

```Node.js
const r = await fetch("https://api.atptoken.ai/typesafe/v1/systemone", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.ATP_API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "jev",
    state: "Every request returns 500 and we cannot take orders.",
    questions: { is_urgent: { type: "noul", instructions: "The message conveys urgency" } },
  }),
});
console.log((await r.json()).answers);
```

## TypeSafe SDK

The official TypeSafe SDKs work by changing the base URL and key. Set the base URL to the host plus `/typesafe`: the SDK adds `/v1/systemone`, which is the endpoint above. Compressed request bodies are accepted.

```Python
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

```Node.js
// npm install @typesafe-ai/sdk   (Node.js 22+)
import { TypeSafeClient, noul } from "@typesafe-ai/sdk";

const client = new TypeSafeClient({
  apiKey: process.env.ATP_API_KEY,
  baseURL: "https://api.atptoken.ai/typesafe",
  defaultModel: "jev",
});
const r = await client.systemOne({
  state: "Every request returns 500 and we cannot take orders.",
  questions: { is_urgent: noul("The message conveys urgency") },
});
console.log(r.answers.is_urgent.noul);
```

`client.models.list()` works too: it returns the decision models your project may call, by the id you send as `model`. `description` and `release_date` are empty.

## Parameters

The field names are the TypeSafe API's own.

| Field | Type | Description |
|---|---|---|
| model | string · required | A decision model id on your project's allowed list. |
| state | string or object · required | The content to judge. |
| questions | object · required | Your question ids, each with a `type`, `instructions` and, where the type needs it, `criteria`. |

### Question types

Set `type` on each question. One request can mix types.

| `type` | What it answers | `criteria` | Answer fields |
|---|---|---|---|
| `noul` | How likely a statement is to be true | Optional | `noul`, from 0 to 1 |
| `choice` | Which option fits best | An object: each key is an option name, each value describes it, or is `null` when the name is clear enough | `choice`, `probabilities`, `confidence` |
| `score` | Where the content sits on a scale | An array of level descriptions, lowest first. The first is level 0 | `score`, `probabilities`, `confidence` |

## Response

```json
{
  "model": "jev-1.14.0",
  "answers": { "is_urgent": { "type": "noul", "noul": 0.99 } },
  "usage": { "input_tokens": 269, "output_tokens": 20 }
}
```

- `answers` uses the same ids as your `questions`.
- `usage.input_tokens` is the billed amount.

## Errors

- 400 — `model` is missing.
- 401 — the API key is missing or invalid.
- 402 — the project has no balance left.
- 403 — `permission_error`: the project hasn't enabled this model. Not billed. `GET /typesafe/v1/models` lists the decision models you can call; an empty list means none are enabled.
- 422 — the model is not a decision model your project can call. Errors from the model itself are returned as it sends them.

## Next steps

- [Model discovery](https://atptoken.ai/docs/models.md) — Find the model ids your key can call.
- [Error codes](https://atptoken.ai/docs/errors.md) — What to do for each status.
