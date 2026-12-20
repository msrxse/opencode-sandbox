# Opencode Sandbox

## Overview
A hands-on sandbox for learning production AI engineering. It pairs a small FastAPI backend (`server/`) with a React + TypeScript frontend (`web/`) and grows alongside the workshop plan in [`docs/outline.md`](docs/outline.md): from a basic `/api/chat` flow to structured outputs, evals in CI, model routing, observability, and guardrails.

## Documentation
- [`docs/`](docs/): all project documentation lives here.
- [`docs/about.md`](docs/about.md): what this workshop is about and what you'll learn.
- [`docs/outline.md`](docs/outline.md): hands-on learning plan and next steps, mapped to the goals in `about.md`.

## What's included
- `.vscode/settings.json`: basic VS Code settings for Python and React/JS/TS (format on save, Prettier/Black defaults, ESLint validation).
- `opencode.jsonc`: project-local OpenCode (V2) config. Includes an example/custom provider entry for NVIDIA (OpenAI-compatible) that can be enabled once you have an API key.

## OpenCode (NVIDIA example)
The NVIDIA provider is configured in `opencode.jsonc` but requires credentials:

1. Set your API key (do not commit it):
   ```bash
   export NVIDIA_API_KEY=...
   ```
2. Select the model in OpenCode: `nvidia/nemotron-3.5-super-vl-120b-a12b`.
3. To make it the project default, uncomment/set in `opencode.jsonc`:
   ```jsonc
   "model": "nvidia/nemotron-3.5-super-vl-120b-a12b"
   ```

Notes:
- If your NVIDIA endpoint differs, update `providers.nvidia.settings.baseURL` in `opencode.jsonc`.
- Config changes reload live in OpenCode; if needed use `/reload` (TUI) or `opencode service restart`.

## Development
- [`docs/outline.md`](docs/outline.md)

## License
Add a license file if/when needed.
