# TypeSafe SDK

> Source: https://atptoken.ai/docs/sdk-typesafe/

Use the official TypeSafe SDK (`typesafe-sdk` for Python, `@typesafe-ai/sdk` for Node.js) to ask [Jev](https://atptoken.ai/docs/decision.md) typed questions about a piece of text. Set the base URL to the Gateway plus `/typesafe`, pass a project API key, and use the model id `jev`.

## Before you start

- A project API key (`atp-…`) whose project allows `jev`. If the project's allowed list does not include it, calls return `403` and are not billed.
- Python 3.10 or newer, or Node.js 22 or newer.
- Decision calls are billed on input tokens only, to the project that owns the key.

## Configure the client

| Setting | Value |
|---|---|
| Base URL | `https://api.atptoken.ai/typesafe` |
| Auth | your project API key, passed as the SDK's `api_key` |
| Model | `jev` (list yours with `client.models.list()`) |

Give the SDK the host plus `/typesafe` and nothing else: it adds `/v1/systemone` itself, which is the endpoint in [/typesafe/v1/systemone](https://atptoken.ai/docs/decision.md). Compressed request bodies are accepted.

```Python
# pip install typesafe-sdk   (Python 3.10+)
import os
from typesafe_sdk import Noul, TypeSafeClient

client = TypeSafeClient(
    api_key=os.environ["ATP_API_KEY"],
    base_url="https://api.atptoken.ai/typesafe",
    model="jev",
)
```

```Node.js
// npm install @typesafe-ai/sdk   (Node.js 22+)
import { TypeSafeClient, noul } from "@typesafe-ai/sdk";

const client = new TypeSafeClient({
  apiKey: process.env.ATP_API_KEY,
  baseURL: "https://api.atptoken.ai/typesafe",
  defaultModel: "jev",
});
```

## Check that it works

Send one question. A number between 0 and 1 in the answer means the call reached Jev and was billed.

```Python
r = client.system_one(
    state="Every request returns 500 and we cannot take orders.",
    questions={"is_urgent": Noul(instructions="The message conveys urgency")},
)
print(r.nouls["is_urgent"].noul)
```

```Node.js
const r = await client.systemOne({
  state: "Every request returns 500 and we cannot take orders.",
  questions: { is_urgent: noul("The message conveys urgency") },
});
console.log(r.answers.is_urgent.noul);
```

`client.models.list()` returns the decision models your project may call, by the id you send as `model`. `description` and `release_date` are empty.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `401` | The API key is missing or invalid. | Pass a current project key as `api_key`. |
| `403` with a JSON body | The project hasn't enabled `jev`. `client.models.list()` returns an empty list when no decision model is enabled. | Add `jev` to the project's models. The call is not billed. |
| `402` | The project has no balance left. | Top up credits. In a team organization, also allocate credits to the project. |
| `404`, or a `403` with an HTML page | The base URL is wrong: `/typesafe` is missing or misspelled, or `/v1/systemone` is on the end. | Use exactly `https://api.atptoken.ai/typesafe`. |
| `422` | `model` is not a decision model your project can call. | Use an id from `client.models.list()`. |

## Next steps

- [/typesafe/v1/systemone](https://atptoken.ai/docs/decision.md) — The request and response the SDK sends, field by field.
- [Model discovery](https://atptoken.ai/docs/models.md) — Find the model ids your key can call.
- [Error codes](https://atptoken.ai/docs/errors.md) — What to do for each status.
