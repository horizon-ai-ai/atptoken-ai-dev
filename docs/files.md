# /v1/files

> Source: https://atptoken.ai/docs/files/

`POST /v1/files`

Upload a file to the Gateway and reference it in later requests by the returned **`id`** (format `an_<ULID>`). Not every model can use an `id`: GPT models can't, so embed the file in the request for them. **Media tasks (image, video, audio) cannot use an `id` either.**

## Upload a file

```bash
curl https://api.atptoken.ai/v1/files \
  -H "Authorization: Bearer $ATP_API_KEY" \
  -F "file=@./input.pdf" \
  -F "purpose=assistants"
# → 200 { "id": "an_01H...", "object": "file", "bytes": 152340, "expires_at": ..., ... }
```

> **The file ID field is `id`**
>
> The response follows OpenAI Files: the file ID is in **`id`**. Every upload returns a different `id`, even for identical content.

An upload **takes no `model`**. The Gateway sends the file to the providers behind your project's file-capable models, and only a provider that accepted it can use the `id` later.

The Gateway forwards `purpose` and any other form fields to the providers as sent, and adds no default. Accepted values differ by provider. Common ones are `assistants`, `user_data`, `file-extract` and `batch`. A provider that refuses the upload won't have the file.

Use `assistants` for a file you will reference in chat: some providers accept `user_data` at upload, then answer the chat request with `404 Files [file-…] were not found`.

## Reference an uploaded file

On `/v1/messages`, use a `document` block with `source.type` set to `"file"`; an `image` block works the same way:

```json
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 1024,
  "messages": [{ "role": "user", "content": [
    { "type": "document", "source": { "type": "file", "file_id": "an_01JXXXXXXXXXXXXXXXXXXXXX" } },
    { "type": "text", "text": "Summarize the key points of this document." }
  ]}]
}
```

A model that can't use the `id` returns `404` with `file an_… is not available on the upstream serving this model`. Embed the file in the request instead.

A model that usually works can also return this `404` after a particular upload: upload the file again, or embed it. On `/v1/messages`, keep the `document` block and change its `source`:

```json
{ "type": "document", "source": {
  "type": "base64", "media_type": "application/pdf", "data": "JVBERi0x..."
} }
```

## Send a PDF without uploading it

On `/v1/chat/completions`, put the PDF in a `file` part as base64 `file_data`. This is how you send a PDF to a GPT model:

```Python
import base64
import os
from openai import OpenAI

client = OpenAI(base_url="https://api.atptoken.ai/v1", api_key=os.environ["ATP_API_KEY"])
with open("input.pdf", "rb") as f:
    pdf = base64.b64encode(f.read()).decode()

r = client.chat.completions.create(
    model="gpt-5.4",
    stream=False,
    max_completion_tokens=1024,
    messages=[{"role": "user", "content": [
        {"type": "file", "file": {
            "filename": "input.pdf",
            "file_data": f"data:application/pdf;base64,{pdf}",
        }},
        {"type": "text", "text": "Summarize the key points of this document."},
    ]}],
)
print(r.choices[0].message.content)
```

```Node.js
import { readFile } from "node:fs/promises";
import OpenAI from "openai";

const client = new OpenAI({ baseURL: "https://api.atptoken.ai/v1", apiKey: process.env.ATP_API_KEY });
const pdf = await readFile("input.pdf", "base64");

const r = await client.chat.completions.create({
  model: "gpt-5.4",
  stream: false,
  max_completion_tokens: 1024,
  messages: [{ role: "user", content: [
    { type: "file", file: {
      filename: "input.pdf",
      file_data: `data:application/pdf;base64,${pdf}`,
    } },
    { type: "text", text: "Summarize the key points of this document." },
  ] }],
});
console.log(r.choices[0].message.content);
```

Save the Node.js example as an `.mjs` file, such as `pdf.mjs`, and run it with `node pdf.mjs`.

Support is set per model. A model that can't read files may return `400`, or return `200` without having seen the file. Test your model once with a file whose content it can't guess.

## Endpoints

### POST /v1/files
multipart/form-data upload with a `file` part that carries a `Content-Type`. Returns `200`. The Gateway forwards the file to the providers and keeps no copy.
### GET /v1/files/:id
Returns the file's bytes, read back from a provider that holds it, with that provider's `Content-Type`. There is no redirect, and not every provider supports this read. Responses carry `Cache-Control: no-store`.

## Uploading with the Gemini SDK

Give the file a name, or the upload returns `503`. In the Python SDK, pass `config={"display_name": "input.pdf"}` to `client.files.upload`. Over HTTP, send `{"file": {"display_name": "input.pdf"}}` as the body of step 1.

The `google-genai` SDK uploads in two steps through `/upload/v1beta/files`:

1. `POST https://api.atptoken.ai/upload/v1beta/files` declares the upload; it doesn't carry the file's bytes. **`x-goog-upload-header-content-type` is required**: without it you get `400`. An `x-goog-upload-header-content-length` over 20 MB gets `413`. The URL for step two is in the `x-goog-upload-url` response header.
2. `POST` or `PUT` the bytes to that URL. The token is spent once the upload completes; replaying it returns `404`.
3. The response's `file.uri` is an `an_<ulid>` too, under the same rules as `POST /v1/files`.

Starting from `/upload/v1/files` also works; the step-two URL keeps the version you used.

> **Gemini models can't use uploaded files**
>
> Models on the Gemini endpoint (`:generateContent`) **cannot use an `an_<ulid>`**, even one uploaded through the Gemini SDK. Referencing it returns an error. To give a file to a Gemini model, send it inline with `inline_data`.

## Use files in media tasks

Media tasks cannot use a `/v1/files` upload. The `id` is not an `asset://` reference, the media endpoints cannot fetch a file by `id`, and `GET /v1/files/{id}` returns the file's bytes rather than a URL a provider can fetch.

Putting an `an_<ulid>` or `https://api.atptoken.ai/v1/files/{id}` in `image_url.url` returns `400 The parameter content[1].image_url specified in the request is not valid`. Pass one of these instead:

| Input | Accepted by | How to get it |
| --- | --- | --- |
| public `https://` URL | image and video endpoints | Host the file where the provider can fetch it without authentication. |
| `asset://` URI | some video models (e.g. Seedance; not `seedance-2-0-fast`) | Register a public URL through the asset API; see [video generation](https://atptoken.ai/docs/media-video.md). |
| `data:` URI | image and video endpoints, for images | Encode the image as base64; see [image generation](https://atptoken.ai/docs/media-image.md) or [video generation](https://atptoken.ai/docs/media-video.md). If a video model answers `invalid_parameters`, use a public URL. |

## Errors

A refused upload returns `502` with a message that starts with `no provider accepted this file:`, followed by the providers' own status and message (up to three distinct reasons), e.g. `files_api not supported in your workspace.` or `'purpose' must be one of ['file-extract', 'batch']`. A refused read returns the provider's own status code, with its message after `upstream refused to return this file:`, so you can tell "file not there" from "read not supported".

- 400 — on upload: the file part is missing, has no Content-Type, or no model in this project supports file uploads (the message says so). On read: the file was uploaded with a `purpose` that can't be read back.
- 404 — on read: the ID has expired, does not exist, or belongs to another organization (all three give the same answer). In a chat or messages request: this model can't use the `id`; embed the file instead.
- 413 — on upload: the file exceeds 20 MB.
- 500 — on upload: an internal error such as failing to read the uploaded bytes.
- 502 — on upload: the providers refused the upload; see the message. On read: could not connect.
- 503 — no provider could complete the request. Retry later.

## Limits

- **Lifetime:** an `id` lasts one hour; the response gives the time in `expires_at`. The Gateway keeps no copy, so after that you have to upload the file again.
- **Size:** 20 MB per file, for images, documents and audio alike.
- **Audio formats:** `audio/wav, audio/mpeg, audio/mp4, audio/flac, audio/ogg, audio/webm, audio/opus, audio/aac, audio/x-m4a, audio/pcm`.
- **GPT models:** these cannot use an `id`. Send the file as base64 `file_data`.
- **Gemini models:** these cannot use an `id`. Send the file inline with `inline_data`.

## Next steps

- [Video generation](https://atptoken.ai/docs/media-video.md) — Pass a public URL, or an asset URI, as a frame or reference image.
- [Image generation](https://atptoken.ai/docs/media-image.md) — Use a public URL as an input image for edit-style models.
- [/v1/messages](https://atptoken.ai/docs/messages.md) — Send requests that reference your uploaded file.
- [/v1/chat/completions](https://atptoken.ai/docs/chat.md) — Send images and PDFs to GPT models.
