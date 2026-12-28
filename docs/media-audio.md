# Speech generation (TTS)

> Source: https://atptoken.ai/docs/media-audio/

`POST /omni/media/v1/audio/generations/tasks`

Text-to-speech is **asynchronous**, with no synchronous version. Like image and video, it takes three steps: create a task (`202` + an `aud_…` task id), poll until the status is terminal, then download the **top-level `audio_url`** within 24 hours. Same base URL and `atp-` key as image generation.

- **Output is a signed URL (`https://media-<env>.atptoken.ai/v/...`) valid for 24 hours**, never inline base64. Download it if you need to keep it.
- Requests are refused with `402 insufficient_quota` when the project balance is ≤ 0.
- `callback_url` is accepted but **no webhook is ever sent**. You must poll.

Speech is asynchronous because no audio is sent until the whole clip is synthesized, so a request with long text would hit the connection's idle timeout. With a queued task, long text works.

## Create a task

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/audio/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{ "model": "fish-s2-pro", "text": "Hello from ATP Token.", "format": "mp3" }'
# → 202 { "id": "aud_..." }
```

A `202` means **synthesis hasn't started yet**. You get a task id to poll.

Start with `fish-s2-pro`. To see which speech models your key can use, call `GET /v1/project/models`; `GET /v1/models` lists only chat models, so speech models aren't on it. A model you're not authorized for returns `403` when you create the task, and you aren't billed.

**Only two fields are required: `model` and `text`.** The field is `text`, not `input` or `prompt`.

The table below is the full parameter set. Each model uses the subset that applies to it and its own defaults for the rest. **A field can be ignored without an error**, so compare the output to confirm it took effect.

| Field | Type | Notes |
|---|---|---|
| model | string · Req | speech model name |
| text | string · Req | text to speak |
| format | string | `mp3` (default) / `wav` / `pcm` / `opus`. Sets the file extension and content-type; an invalid value returns `400` |
| reference_id | string / array | voice model id; an array for multi-speaker |
| references | array | inline voice samples `{audio, text}` (clip + transcript); nested arrays for multi-speaker |
| sample_rate | integer | Hz; omit for the format default |
| mp3_bitrate | integer | `64` / `128` (default) / `192`, only with `format=mp3` |
| opus_bitrate | integer | `-1000` (auto, default) / `24000` / `32000` / `48000` / `64000`, only with `format=opus` |
| temperature | number | expressiveness, 0–1 (default `0.7`) |
| top_p | number | diversity, 0–1 (default `0.7`) |
| prosody | object | `{ "speed": 1, "volume": 0, "normalize_loudness": true }`: speed multiplier 0.5–2.0, volume adjustment in dB, loudness normalization |
| chunk_length | integer | text chunk size, 100–300 (default `300`) |
| min_chunk_length | integer | minimum characters before a new chunk, 0–100 (default `50`) |
| max_new_tokens | integer | maximum audio tokens per chunk (default `1024`) |
| normalize | boolean | text normalization, so numbers are read consistently (default `true`) |
| condition_on_previous_chunks | boolean | use earlier audio to keep the voice consistent (default `true`) |
| latency | string | `low` / `balanced` / `normal` (default). Sets the trade-off between latency and quality |
| repetition_penalty | number | above 1 reduces repetition (default `1.2`) |
| early_stop_threshold | number | batch early-stop threshold, 0–1 (default `1`) |

**To use a specific voice**, either pass `reference_id` (a registered voice model id) or `references` (an inline sample clip with its transcript). Both accept arrays for multi-speaker.

**Idempotency:** reuse the same `Idempotency-Key` when retrying a create after a network failure. Image, video and audio each need their own keys: a key already used on another media endpoint returns `409`.

## Poll until terminal

```bash
curl https://api.atptoken.ai/omni/media/v1/audio/generations/tasks/aud_... \
  -H "Authorization: Bearer atp-..."
# → { "id": "aud_...", "status": "succeeded", "audio_url": "https://media-prod.atptoken.ai/v/audio/aud_....mp3?exp=...&sig=..." }
```

- Statuses: `queued`, `running`, `succeeded`, `failed`, `expired`, `cancelled`. The last four are terminal, so **exit the loop on all four**.
- **The result is the top-level `audio_url`**, not `content.audio_url` or `data[].url`.
- **`succeeded` does not guarantee a file.** After 24 hours the status is still `succeeded`, but `audio_url` becomes `null` and `expired: true` appears.

  After checking `succeeded`, check that `audio_url` is not `null`.
- A `failed` task carries `error: { code, message }`.
- A task is visible as soon as it's created; a task that doesn't exist or isn't your project's returns `404`.

Full create + poll + download:

```bash
TASK=$(curl -s https://api.atptoken.ai/omni/media/v1/audio/generations/tasks \
  -H "Authorization: Bearer $ATP_API_KEY" -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{ "model": "fish-s2-pro", "text": "Hello from ATP Token.", "format": "mp3" }' | jq -r '.id')

while true; do
  RESP=$(curl -s https://api.atptoken.ai/omni/media/v1/audio/generations/tasks/$TASK \
    -H "Authorization: Bearer $ATP_API_KEY")
  S=$(echo "$RESP" | jq -r '.status')
  case "$S" in
    succeeded) break ;;
    failed|expired|cancelled) echo "$RESP" | jq '.error'; exit 1 ;;
  esac
  sleep 3
done

URL=$(echo "$RESP" | jq -r '.audio_url')
[ "$URL" = "null" ] && { echo "expired"; exit 1; }
curl -s -o out.mp3 "$URL"
```

| Method | Path | Action |
| --- | --- | --- |
| POST | /omni/media/v1/audio/generations/tasks | create |
| GET | /omni/media/v1/audio/generations/tasks/{id} | poll |
| GET | /omni/media/v1/audio/generations/tasks | list this project's tasks |
| DELETE | /omni/media/v1/audio/generations/tasks/{id} | `queued` is canceled; terminal deletes the record; `running` returns `409` |

A `503` on cancel means the cancellation **did not get through**: the task will still run and be billed. Retry the cancel; don't treat it as canceled.

## Errors

- 400 — missing `model` or `text`, or an invalid `format`. Read the message.
- 401 — `token_revoked`: the key is invalid, or **no key was sent at all**. Check that the header actually went out.
- 402 — `insufficient_quota`: the project balance is exhausted. This is not a transient rate limit, so **don't retry** until you top up.
- 403 — `permission_denied`: the model is restricted and your project is not on its allowed list. Not a key or balance problem. Not billed.
- 404 — when polling: the task doesn't exist or isn't your project's.
- 409 — this `Idempotency-Key` already belongs to a task on another media endpoint (use a new key), or you tried to cancel a task that is `running` or whose charge is still being settled (retry later).
- 422 — the model has no available capacity. Switch models.
- 503 — the task couldn't be queued, or `balance_check_unavailable` (**the balance couldn't be read, which doesn't mean it is too low**; nothing started, nothing charged). Both are retryable.

## Next steps

- [Media models](https://atptoken.ai/docs/media.md) — Which image, video and audio models are in the catalog.
- [Image generation](https://atptoken.ai/docs/media-image.md) — Generate images with the same base URL and key.
- [Error codes](https://atptoken.ai/docs/errors.md) — What each status code means and what to check first.
