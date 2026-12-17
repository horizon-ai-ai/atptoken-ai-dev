# Model catalog

> Source: https://atptoken.ai/docs/console-api-models/

`GET /api/video/models`

Seven modality-scoped catalog endpoints, each returning the deduplicated, alphabetically sorted list of active `unifiedModelName` values on the platform.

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

These endpoints list what exists **on the platform**. What *your key* can call is the project's allowed-model list — query that on the data plane with `GET https://api.atptoken.ai/v1/models` using your `atp-` key (chat models only). Media models enabled for your project are shown in the console's key wizard.

## Next steps

- [List available models](https://atptoken.ai/docs/models/) — Query model IDs on the data plane with an `atp-` key.
- [Resources & members](https://atptoken.ai/docs/console-api-resources/) — A project's detail view includes its allowed-model list.
- [Media models](https://atptoken.ai/docs/media/) — How image, video, audio and embedding models are billed.
