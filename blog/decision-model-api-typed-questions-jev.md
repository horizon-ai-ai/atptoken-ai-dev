# Decision model API: ask Jev yes/no, multiple-choice and scoring questions

> Source: https://atptoken.ai/blog/decision-model-api-typed-questions-jev/
> Published: 2026-12-16 · By: Hung Chien (Technical Partnerships Manager)

Send Jev a piece of text and a few questions, and get an answer and a probability for each one. You pay for input tokens only. Includes request examples and SDK setup.

## TL;DR

- A decision model API takes a piece of text and a set of typed questions and returns one typed answer per question, each with a probability your code can compare with a threshold.
- On ATP Token you call Jev with POST /typesafe/v1/systemone or the TypeSafe SDK; the body goes to the model as you send it and the response comes back unchanged.
- Decision calls bill on input tokens only, and the project's allowed-model list decides who can call Jev.

A decision model API takes a piece of text and a few questions about it, and answers them in one synchronous call: yes or no, a pick from labeled options, or a score on a rubric, each with a probability. On ATP Token the decision model is Jev. You call it with `POST /typesafe/v1/systemone` and pay for input tokens only.

## When a chat model is the wrong tool for a decision

Most routing and approval logic needs a single value: is this ticket urgent, which team owns it, how risky is this change. A chat model answers in prose, so your code has to parse the reply and guess how sure the model was.

A decision model returns the value and the probability in fields you name yourself. Your code compares the probability with two thresholds and acts: page the on-call engineer above the upper one, queue for review between the two, ignore anything below. Set the thresholds from labeled examples of your own traffic, because the right numbers depend on what a wrong decision costs in your workflow.

## One request, three question types

The request has a `model`, a `state` (the text or object to judge) and a `questions` object. Each key in `questions` is an id you choose, and the answers come back under the same ids.

### Yes/no question

A single statement to judge. The answer is a number between 0 and 1.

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

### Choice question

Give the options as `criteria`, each with a short description. The answer names one option and carries a probability for each.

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

### Score question

Give an ordered rubric as `criteria`, from lowest to highest. The answer is a score on that rubric with a probability per level.

```json
"questions": {
  "severity": {
    "type": "score",
    "instructions": "How severe is the problem for the customer?",
    "criteria": ["No impact", "Degraded", "Cannot do their work"]
  }
}
```

You can put several questions of any type in one request. The model reads `state` once, so asking three questions costs roughly one pass over the input.

## What comes back

```json
{
  "model": "jev-1.14.0",
  "answers": { "is_urgent": { "type": "noul", "noul": 0.99 } },
  "usage": { "input_tokens": 269, "output_tokens": 20 }
}
```

`answers` uses the same ids as your `questions`. The `usage.input_tokens` value is the amount billed. ATP Token passes the request to the decision model as you send it and returns its response unchanged, so the fields you see are the model's own.

## Calling it from the TypeSafe SDK

The official TypeSafe SDKs work once you change the base URL and the key. Set the base URL to the host plus `/typesafe`; the SDK adds `/v1/systemone` itself, and compressed request bodies are accepted.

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

`client.models.list()` also works. It returns the decision models your project may call, by the id you send as `model`. The [decision API reference](https://atptoken.ai/docs/decision) has the Node.js version and every field.

## Give a project access to Jev

Jev follows the same access rules as every other model on the platform: a project can call it only if it's on the project's allowed list, and each key belongs to one project.

1. Open the project in the console and add `jev` to its allowed models. The [model catalog](https://atptoken.ai/models) shows what exists; the allowed list decides what a project can call. [Why a model in the catalog can still return 403](https://atptoken.ai/blog/model-catalog-vs-access-control) explains the difference.
2. Issue a key for that project. One project and one key per workload keeps the spend traceable; [one project, one key](https://atptoken.ai/blog/one-project-one-key) explains why.
3. Send the request above with that key.
4. Open the request log for the project and check the input tokens against the bill.

## Cost and access

Decision calls bill on input tokens only, so the cost follows the length of `state` plus your question text, not the answer. The rate is $0.042 per 1M input tokens, listed on the [Jev model page](https://atptoken.ai/models/jev/). To check a charge, the walk-through in [how to calculate LLM token cost](https://atptoken.ai/blog/how-to-read-your-ai-bill) works for decision calls too, because each one is a request in the project's log with its own input token count.

Because the allowed list is checked per project, you can let one team call Jev while another can't, and a key that leaks can only reach the models of its own project.

## Errors to handle

| Status | Meaning | What to do |
|---|---|---|
| 400 | `model` is missing | Send a decision model id such as `jev` |
| 401 | The API key is missing or invalid | Check the key and its project |
| 402 | The project has no balance left | Allocate more credits to the project |
| 422 | The model is not a decision model your project can call | Add it to the allowed list or fix the id |

Errors from the model itself are returned as it sends them. The full list is in the [error codes reference](https://atptoken.ai/docs/errors).

## Related reading

- [Why a model in the catalog can still return 403](https://atptoken.ai/blog/model-catalog-vs-access-control)
- [One project, one key](https://atptoken.ai/blog/one-project-one-key)
- [How to calculate LLM token cost](https://atptoken.ai/blog/how-to-read-your-ai-bill)

## FAQ

### What is a decision model API?

It is an API that answers typed questions about a piece of text, such as a yes/no probability, a choice among labeled options or a score on a rubric, in one synchronous call. The answers are structured fields with probabilities, so your code can act on them without parsing prose.

### Which question types does the Jev endpoint accept?

Yes/no (type noul), choice and score, which are the shapes the official TypeSafe SDKs build. Each question in the questions object has a type and instructions, and choice and score questions also take criteria.

### How is a Jev call billed on ATP Token?

Only input tokens are billed. The usage.input_tokens field in the response is the billed amount, and the charge goes to the project that owns the API key.

### How do I call Jev from code?

Send POST /typesafe/v1/systemone with a project key, or point the official TypeSafe SDK at https://api.atptoken.ai/typesafe and set the model to jev. The model has to be on the project's allowed list.

---

Tags: decision model API, Jev, typed questions, ATP
