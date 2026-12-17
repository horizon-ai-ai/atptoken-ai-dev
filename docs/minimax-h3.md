# MiniMax H3 video generation

> Source: https://atptoken.ai/docs/minimax-h3/

`POST /omni/media/v1/contents/generations/tasks`

The create, poll, download, billing and error rules shared by every video model are on [Video generation](https://atptoken.ai/docs/media-video/).

## Request

`minimax-h3` uses the `content[]` shape:

```
curl https://api.atptoken.ai/omni/media/v1/contents/generations/tasks \
  -H "Authorization: Bearer atp-..." -H "Content-Type: application/json" \
  -H "Idempotency-Key: minimax-job-001" \
  -d '{
    "model": "minimax-h3",
    "content": [{ "type": "text", "text": "a paper boat drifting on still water" }],
    "resolution": "768P",
    "duration": 6
  }'
# → 202 { "id": "cgt_..." }
```

- `resolution` has only two tiers, `768P` and `2K`.

  `480p`, `720p`, `1080p` and `4k` map onto them.
- **Do not send `watermark`.** Both `false` and `"false"` are rejected at create with `400 invalid params, watermark is invalid (2013)`.

## Next steps

- [Video generation](https://atptoken.ai/docs/media-video/) — Create, poll, download, billing and errors for every video model.
- [Seedance](https://atptoken.ai/docs/seedance-2-0/) — The Seedance family.
- [Model discovery](https://atptoken.ai/docs/models/) — List the models this key can use.
