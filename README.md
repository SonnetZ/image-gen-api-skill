# image-gen-api-skill

`image-gen-api` is a Codex skill for generating and editing images through an OpenAI-compatible Images API, using provider settings already managed by Codex, CC Switch, or environment variables.

It follows the workflow shape of Codex's built-in image generation skill, but routes image requests through a configurable API backend. This is useful when Codex is running with a custom provider, relay, model gateway, or CC Switch-managed configuration.

## Features

- Generate images through `/v1/images/generations`
- Edit images through `/v1/images/edits`
- Use `gpt-image-2` as the default image model
- Read API settings from Codex/CC Switch config or environment variables
- Support single-image and multi-image edit workflows when the provider supports them
- Keep API keys and bearer tokens out of user-facing output

## Install

Clone this repository:

```bash
git clone https://github.com/SonnetZ/image-gen-api-skill.git
```

Then install the skill by copying the repository folder into your Codex skills directory as `image-gen-api`.

Install Python requirements in the environment Codex will use:

```bash
pip install -r requirements.txt
```

After installation, restart Codex or open a new thread so the skill registry can refresh.

## Install With Codex

You can also ask Codex to install it:

```text
Install the Codex skill from https://github.com/SonnetZ/image-gen-api-skill.
Place it in my Codex skills directory as image-gen-api.
Install requirements.txt into the Python environment used to run the skill if needed, then verify that the skill is discoverable.
```

## Configuration

The skill resolves API configuration in this order:

1. Explicit CLI arguments
2. Image-specific environment variables: `IMAGE_API_BASE_URL`, `IMAGE_API_KEY`, `IMAGE_API_MODEL`
3. OpenAI-compatible environment variables: `OPENAI_BASE_URL`, `OPENAI_API_KEY`, `OPENAI_IMAGE_MODEL`
4. Codex config: `${CODEX_HOME:-~/.codex}/config.toml`

The image model defaults to `gpt-image-2`. The skill does not use the current Codex chat model as the default image model, because chat/code models are usually not image-capable.

## Usage

In Codex, ask for image generation through `$image-gen-api`:

```text
Use $image-gen-api to generate a clean product image of a ceramic mug on a white background.
```

For custom style skills that normally call the built-in image generation path, you can ask Codex to keep that skill's style workflow while routing the image execution through `$image-gen-api`.

```text
Use the illustration skill for style and prompt design, but use $image-gen-api instead of the built-in image generation path for the final image call.
```

## License

Apache-2.0
