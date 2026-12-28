# Model catalog

> Source: https://atptoken.ai/docs/console-api-models/

`GET /api/video/models`

List every active model on the platform with seven endpoints, one per modality. Each returns unique `unifiedModelName` values in alphabetical order.

## Endpoints by modality

| Endpoint | Modality |
|---|---|
| `GET /api/chat/models` | Chat / text |
| `GET /api/image/models` | Image generation |
| `GET /api/video/models` | Video generation |
| `GET /api/audio/models` | Speech (TTS) |
| `GET /api/embedding/models` | Embeddings |
| `GET /api/decision/models` | Decision |
| `GET /api/prompt/models` | Prompt generation |

## Platform catalog vs. your project's models

These endpoints list what exists **on the platform**. What *your key* can call is the project's allowed-model list. Query that on the data plane with [`GET https://api.atptoken.ai/v1/project/models`](https://atptoken.ai/docs/models.md) using your `atp-` key. It returns every model the project may call, media models included.

## Next steps

- [List the models your key can use](https://atptoken.ai/docs/models.md) — Query model IDs on the data plane with an `atp-` key.
- [Resources & members](https://atptoken.ai/docs/console-api-resources.md) — A project's detail view includes its allowed-model list.
- [Media models](https://atptoken.ai/docs/media.md) — How image, video, audio and embedding models are billed.
