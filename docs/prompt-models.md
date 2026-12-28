# Prompt generation models

> Source: https://atptoken.ai/docs/prompt-models/

`POST /omni/media/v1/prompts/generations/tasks`

Prompt models turn a short description of a scene or an action into a prompt you can feed to an image or video model. They are asynchronous: create a task (`prm_…`), poll until the status is terminal, then read `generated_prompt`.

## Models

| Model id | Input | Notes |
| --- | --- | --- |
| `zimage-1.0-pro-prompt` | `input.payload.text` | Text only. |
| `berry-0.2-pro-prompt` | `input.payload.text` + `input.payload.image` | `image` is required: a public HTTPS first-frame URL. |

## Billing

You're billed for one call per **delivered** task. Failed tasks aren't billed. Rates are on the [pricing page](https://atptoken.ai/pricing/).

## Request

```bash
curl https://api.atptoken.ai/omni/media/v1/prompts/generations/tasks \
  -H "Authorization: Bearer $ATP_API_KEY" -H "Content-Type: application/json" \
  -d '{ "model": "zimage-1.0-pro-prompt", "input": { "payload": { "text": "a cat leaps onto a windowsill at dusk" } } }'
```

Statuses, polling, errors and the full request shape are on [Prompt generation](https://atptoken.ai/docs/prompt.md).

## Next steps

- [Prompt generation](https://atptoken.ai/docs/prompt.md) — Create a task, poll it, and handle errors.
- [Media models](https://atptoken.ai/docs/media.md) — How the media APIs compare.
