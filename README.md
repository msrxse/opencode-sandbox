# Opencode Sandbox

## Overview
This repository is currently a minimal starter setup.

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
- No build/run steps defined yet. Add instructions here as the project grows (e.g., Python env setup, Node/React commands).

## License
Add a license file if/when needed.
