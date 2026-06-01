# CLI reference (`scripts/image_gen.py`)

Read this when using the image-gen-api skill's API execution path.

The CLI calls an OpenAI-compatible Images API and resolves provider configuration from explicit arguments, environment variables, or Codex/CC Switch config.

## Commands

- `generate`: create a new image from a prompt
- `edit`: edit one or more existing local images
- `generate-batch`: run many generation jobs from a JSONL file

## Configuration

Resolution order:

1. Explicit args: `--base-url`, `--model`, `--api-key-env`, `--provider`, `--codex-config`
2. Image-specific env vars: `IMAGE_API_BASE_URL`, `IMAGE_API_KEY`, `IMAGE_API_MODEL`, plus `IMAGE_GEN_API_*` aliases
3. OpenAI-compatible env vars: `OPENAI_BASE_URL`, `OPENAI_API_KEY`, `OPENAI_IMAGE_MODEL`
4. Codex config: `${CODEX_HOME:-~/.codex}/config.toml`

If Codex config contains a bare host `base_url`, the CLI appends `/v1` for image API calls. Use `--base-url` to override the exact URL.

Never print API keys or bearer tokens. Dry-runs print only non-secret config sources.

## Quick start

Set a stable path to the installed skill CLI:

```bash
export CODEX_HOME="${CODEX_HOME:-$HOME/.codex}"
export IMAGE_GEN_API="$CODEX_HOME/skills/image-gen-api/scripts/image_gen.py"
```

Dry-run config and payload resolution:

```bash
python "$IMAGE_GEN_API" generate \
  --prompt "Test image" \
  --dry-run
```

Generate:

```bash
python "$IMAGE_GEN_API" generate \
  --prompt "A cozy alpine cabin at dawn" \
  --size 1024x1024 \
  --out output/image-gen-api/alpine-cabin.png
```

Generate with an explicit image model:

```bash
IMAGE_API_MODEL="gpt-image-2" \
python "$IMAGE_GEN_API" generate \
  --prompt "A product thumbnail of a matte ceramic mug on a stone surface" \
  --out output/image-gen-api/mug.png
```

Edit:

```bash
python "$IMAGE_GEN_API" edit \
  --image input.png \
  --prompt "Replace only the background with a warm sunset" \
  --out output/image-gen-api/sunset-edit.png
```

Batch:

```bash
mkdir -p tmp/image-gen-api output/image-gen-api/batch
cat > tmp/image-gen-api/prompts.jsonl << 'EOF'
{"prompt":"Cavernous hangar interior with a compact shuttle parked near the center","use_case":"stylized-concept","composition":"wide-angle, low-angle","lighting":"volumetric light rays through drifting fog","constraints":"no logos or trademarks; no watermark","size":"1536x1024"}
{"prompt":"Minimal catalog photo of a matte black desk lamp","use_case":"product-mockup","composition":"front three-quarter view","constraints":"no logos, no watermark","size":"1024x1024"}
EOF

python "$IMAGE_GEN_API" generate-batch \
  --input tmp/image-gen-api/prompts.jsonl \
  --out-dir output/image-gen-api/batch \
  --concurrency 5
```

## Options

- `--config-source auto|env|codex|none`: choose where config is resolved from. Default: `auto`.
- `--base-url`: exact API base URL. Overrides env/Codex config.
- `--api-key-env`: environment variable name containing the API key.
- `--model`: image model. Overrides env/default model.
- `--provider`: Codex provider table name from `config.toml`.
- `--codex-config`: explicit path to Codex `config.toml`.
- `--size`: provider-specific size such as `1024x1024`.
- `--quality`: provider-specific quality value. Unset by default, so the provider/model default quality is used.
- `--background`: provider-specific background value, such as `transparent`, `opaque`, or `auto`.
- `--output-format`: output format requested from the provider and used for the file extension.
- `--input-fidelity`: edit-only, provider-specific.
- `--downscale-max-dim`: write an additional downscaled copy.

Prefer leaving optional provider controls unset until needed. Some gateways reject unsupported parameters.

The default image model is `gpt-image-2`. This avoids accidentally using the current Codex chat model as an image model.

Live calls default to `--max-attempts 3`. Transient failures such as 429, timeout, 500, 502, 503, and 504 are retried after the provider's `Retry-After`/`retry_after` delay when present, otherwise with a short exponential backoff.

## Output handling

- Default one-off output path: `output/image-gen-api/output.png`
- Use `tmp/image-gen-api/` for scratch JSONL or temporary files.
- Use `output/image-gen-api/` for final outputs unless the user requested another path.
- Reruns fail if a target file already exists unless `--force` is set.
- The CLI accepts both `b64_json` and `url` image API responses.

## Dependencies

Required for live API calls:

```bash
uv pip install openai
```

Required for optional downscaling:

```bash
uv pip install pillow
```
