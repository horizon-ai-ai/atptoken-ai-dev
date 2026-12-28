# MiniMax H3 video generation

> Source: https://atptoken.ai/docs/minimax-h3/

`POST /omni/media/v1/contents/generations/tasks`

[Video generation](https://atptoken.ai/docs/media-video.md) covers the rules shared by every video model: creating, polling, downloading, billing, and errors.

## Request

`minimax-h3` uses the `content[]` shape:

```bash
KEY=$(uuidgen)  # one key per task; reuse it only to resend this request
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: $KEY" \
  -d '{
    "model": "minimax-h3",
    "content": [{ "type": "text", "text": "a paper boat drifting on still water" }],
    "resolution": "768P",
    "duration": 6
  }'
# → 202 { "id": "cgt_..." }
```

- `resolution` has only two tiers, `768P` and `2K`. `480p, 720p, 1080p, 4k` are each mapped to one of the two.
- `duration` is 4–15 seconds.
- **Do not send `watermark`.** Both `false` and `"false"` are rejected at create with `400 invalid params, watermark is invalid (2013)`.

## Billing

`minimax-h3` has a fixed price per second of video for each resolution. Two kinds of input add to the cost:

- **Reference video:** its seconds are billed too.
- **Many images:** a task includes a set number of images. Each image beyond that is billed separately.

The prices and the number of included images are on the [`minimax-h3` page](https://atptoken.ai/models/minimax-h3/).

## Next steps

- [Video generation](https://atptoken.ai/docs/media-video.md) — Create, poll, download, billing and errors for every video model.
- [Seedance](https://atptoken.ai/docs/seedance-2-0.md) — The Seedance models.
- [Model discovery](https://atptoken.ai/docs/models.md) — List the models this key can use.
