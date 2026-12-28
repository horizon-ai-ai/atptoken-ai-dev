# fish-s2-pro speech generation

> Source: https://atptoken.ai/docs/fish-s2-pro/

`POST /omni/media/v1/audio/generations/tasks`

`fish-s2-pro` is the text-to-speech model. It is asynchronous: create a task, poll until the status is terminal, then download the signed `audio_url`, which stays valid for 24 hours.

## At a glance

| | |
| --- | --- |
| Model id | `fish-s2-pro` |
| Input | `text`, plus `format` (for example `mp3`) |
| Task id | `aud_…` |
| Result | top-level `audio_url` |
| Billing | per **character** of input text, not per token |

## Request

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/audio/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{ "model": "fish-s2-pro", "text": "Hello from ATP Token.", "format": "mp3" }'
# → 202 { "id": "aud_..." }
```

[Speech generation (TTS)](https://atptoken.ai/docs/media-audio.md) covers polling, the signed URL, errors, and every other parameter.

## Next steps

- [Speech generation (TTS)](https://atptoken.ai/docs/media-audio.md) — Create, poll, download, and errors.
- [Media models](https://atptoken.ai/docs/media.md) — How image, video, and audio models compare.
