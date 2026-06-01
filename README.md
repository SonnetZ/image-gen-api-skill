# image-gen-api

Codex skill for generating and editing images through an OpenAI-compatible Images API using the provider configuration already managed by Codex or CC Switch.

This skill is based on Codex's built-in `imagegen` workflow shape, but uses a local CLI backend instead of the built-in `image_gen` tool. It is intended for sessions where Codex is running through a custom provider, relay, or model gateway.

## What It Does

- Uses `gpt-image-2` as the default image model.
- Reads API key and base URL from local environment variables or Codex/CC Switch config.
- Calls `/v1/images/generations` and `/v1/images/edits` through the OpenAI SDK.
- Retries transient gateway failures such as 429, 500, 502, 503, 504, timeouts, and Cloudflare bad-gateway responses.
- Supports `b64_json` and URL image responses.
- Keeps API keys out of logs and dry-run output.

## Install

Copy this folder to your Codex skills directory:

```powershell
Copy-Item -Recurse . $env:USERPROFILE\.codex\skills\image-gen-api
```

Restart Codex or open a new thread so the skill registry is refreshed.

## Configuration

Resolution order:

1. Explicit CLI args: `--base-url`, `--model`, `--api-key-env`, `--provider`, `--codex-config`
2. Image-specific env vars: `IMAGE_API_BASE_URL`, `IMAGE_API_KEY`, `IMAGE_API_MODEL`
3. OpenAI-compatible env vars: `OPENAI_BASE_URL`, `OPENAI_API_KEY`, `OPENAI_IMAGE_MODEL`
4. Codex config: `${CODEX_HOME:-~/.codex}/config.toml`

The skill intentionally does not use the current Codex chat model as the image model. If no image model is configured, it defaults to `gpt-image-2`.

## Dry Run

```powershell
python .\scripts\image_gen.py generate --prompt "Test" --dry-run
```

Dry-run output includes non-secret config sources, model, base URL, endpoint, prompt, and output path. It never prints API keys or bearer tokens.

## Dependencies

Required for live API calls:

```powershell
pip install openai
```

Required for optional downscaling:

```powershell
pip install pillow
```

## Notes

If your gateway returns HTTP 502, it usually means a bad gateway/upstream failure: the relay or Cloudflare edge reached the origin, but the origin returned an invalid, incomplete, overloaded, or misconfigured response. This skill treats 502 as retryable and honors `Retry-After`/`retry_after` when present.
