# OpenAI-compatible Images API notes

Use this reference for provider-specific API behavior when `scripts/image_gen.py` is used.

## Endpoints

The CLI uses the OpenAI SDK against the resolved `base_url`.

- Generation: `/v1/images/generations`
- Editing: `/v1/images/edits`

Not every relay implements both endpoints. If generation or editing fails with a route/capability error, report that the current provider is not image-capable and ask the user to switch provider/model or configure an image-specific model.

## Request shape

Generation payload:

```json
{
  "model": "IMAGE_MODEL",
  "prompt": "PROMPT",
  "n": 1,
  "size": "1024x1024"
}
```

Edit payload adds image files and may include a mask:

```json
{
  "model": "IMAGE_MODEL",
  "prompt": "PROMPT",
  "image": "<file(s)>",
  "mask": "<optional file>",
  "n": 1
}
```

Optional fields are provider-specific:

- `size`
- `quality`
- `background`
- `output_format`
- `output_compression`
- `input_fidelity`
- `moderation`

Prefer omitting optional fields first. Add them only when the provider/model supports them or the user needs the control.

## Response shape

The CLI supports either response style:

```json
{"data":[{"b64_json":"..."}]}
```

```json
{"data":[{"url":"https://..."}]}
```

URL responses are downloaded and written to the requested output path.

## Model selection

Best order:

1. Use `IMAGE_API_MODEL` or `OPENAI_IMAGE_MODEL` for image-specific routing.
2. Use `--model` when the user explicitly names a model.
3. Use the built-in default `gpt-image-2` when no image-specific model is configured.

The CLI intentionally does not default to the current Codex chat model, because CC Switch/Codex models are usually text/code models rather than image models.

## Quality

The CLI does not send a `quality` parameter by default. That means the selected provider/model decides the output quality. Pass `--quality` only when the gateway supports that option and the task benefits from explicit quality control.

## Transparency

Default to chroma-key removal because native transparency support varies by provider.

Use `--background transparent --output-format png` only when the selected provider/model is known to support native transparency or the user explicitly chooses that path. If it fails and transparency is still required, return to the chroma-key workflow.

## Error handling

- `404`, "not found", or "unknown endpoint": current provider likely lacks Images API support.
- `400` mentioning an unsupported parameter: retry without optional fields if that does not violate the user's request.
- `429`, timeout, `500`, `502`, `503`, `504`: transient upstream or gateway errors; the CLI retries live calls up to `--max-attempts` times and respects `Retry-After`/`retry_after` when present.
- `401` or `403`: API key/auth config is wrong or not accepted by the gateway.
- Model errors: set `IMAGE_API_MODEL` or pass `--model` for an image-capable model.
- Network/DNS errors inside Codex: see `references/codex-network.md` and request sandbox/network approval when needed.
