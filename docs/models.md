# List the models your key can use

> Source: https://atptoken.ai/docs/models/

`GET /v1/project/models`

`GET /v1/project/models` returns every model id your key's project may put in `body.model`: text, image, video, audio, embedding, decision and prompt models, all in one list. The other lists on this page each cover one format only. Use this one to get exact model ids instead of copying names from a marketing page or provider dashboard.

> **Availability is per project**
>
> A key belongs to one project, and that project decides which models the key may call. Another project in the same organization can allow different models. Requests for a model the project doesn't allow return `403`, and you aren't billed.

## Full list: GET /v1/project/models

```curl
curl https://api.atptoken.ai/v1/project/models \
  -H "Authorization: Bearer $ATP_API_KEY"
```

#### Response

```json
{
  "data": [
    { "id": "gpt-5.5" },
    { "id": "claude-opus-4-8" },
    { "id": "seedance-2-0" },
    { "id": "text-embedding-3-small" }
  ]
}
```

- Each entry has only an `id`. The list says **what** you may call, not **where**: a chat model and an asynchronous video model appear side by side, with nothing to tell them apart.
- The project is the key's own. There is no path parameter, so one key cannot ask about another project.
- A project with no models returns `200` with `{"data": []}`.
- Being on the list means your project may call the model. It doesn't guarantee that a provider is available right now; if none is, the request fails with a routing error.

## Which endpoint to call for each model

The list doesn't name an endpoint, so use this table.

| Model | Call it on |
|---|---|
| `claude-*` | [/v1/messages](https://atptoken.ai/docs/messages.md) |
| Gemini text models | [:generateContent and :streamGenerateContent](https://atptoken.ai/docs/gemini.md) |
| Other text models (GPT, DeepSeek, Kimi, GLM, Qwen) | [/v1/chat/completions](https://atptoken.ai/docs/chat.md) or `/v1/responses` |
| Video, image and audio models | [the task endpoints](https://atptoken.ai/docs/media.md) under `/omni/media/v1/` |
| Embedding models | [/v1/embeddings](https://atptoken.ai/docs/embeddings.md) |
| Decision models | [/typesafe/v1/systemone](https://atptoken.ai/docs/decision.md) |
| Prompt models, such as `zimage-1.0-pro-prompt` | [the prompt endpoint](https://atptoken.ai/docs/prompt.md), `/omni/media/v1/prompts/generations/tasks` |

## Lists by API format

The OpenAI and Gemini formats each have their own list endpoint. SDKs and tools that load the model list by themselves read these.

| List | Shows | Shape |
|---|---|---|
| `GET /v1/models` | Text models for `/v1/chat/completions` and `/v1/responses` (OpenAI's list endpoint) | `{"object":"list","data":[{"id":…}]}` |
| `GET /v1beta/models` | Text models for `:generateContent` and `:streamGenerateContent` (Gemini) | `{"models":[{"name":"models/<id>",…}]}` |

Neither list has `claude-*`, media, embedding, decision or prompt models.

The Gateway has no separate list endpoint for the Anthropic format. The Anthropic SDK's `models.list()` calls `/v1/models`; the shape is compatible, so there's no error, but the Claude models aren't on it.

A Gemini client pinned to `apiVersion: "v1"` asks for its list at `/v1/models`, which also carries the Gemini `models` list. See [Gemini](https://atptoken.ai/docs/gemini.md).

#### Response from GET /v1/models

```json
{
  "object": "list",
  "data": [
    { "id": "gpt-5.5", "object": "model", "created": 1700000000, "owned_by": "llm-gateway" },
    { "id": "deepseek-v4-flash", "object": "model", "created": 1700000000, "owned_by": "llm-gateway" }
  ]
}
```

## What you get when a call doesn't match

A text model sent to another text endpoint returns `422`. The message names the right one:

```text
this model is not served on this endpoint; it is available on /v1/messages
```

A media or embedding model sent to a chat endpoint returns `503` with `no providers configured for this model`. Retrying won't help; look up the endpoint in the table above.

A model your project doesn't allow returns `403` at create time and is not billed. Check `GET /v1/project/models`, not the per-format lists: if the model isn't there, a project admin can enable it under Resources in the Console.

## Catalog and project access

[Why a model in the catalog can still return 403](https://atptoken.ai/blog/model-catalog-vs-access-control/) explains how the platform catalog and project allowlists work as separate controls. For a fuller rollout plan, see the [AI governance checklist](https://atptoken.ai/blog/ai-governance-checklist/).

### How model access works

_(Live model list: https://atptoken.ai/models/)_

## Next steps

- [Workspaces & projects](https://atptoken.ai/docs/resources.md) — Enable models for a project under Resources.
- [/v1/chat/completions](https://atptoken.ai/docs/chat.md) — Send a request with a model id your project allows.
- [Model catalog](https://atptoken.ai/docs/console-api-models.md) — Platform-wide model lists per modality from the Console API.
