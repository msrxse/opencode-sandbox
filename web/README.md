# web

React + TypeScript frontend powered by [Vite](https://vite.dev).

## Requirements

- [Bun](https://bun.sh) — this project is **Bun-only**. Running `npm install`, `pnpm install`, or `yarn` will fail because of the `preinstall` guard in `package.json`.

Install Bun if you don't have it:

```bash
curl -fsSL https://bun.sh/install | bash
# or: brew install oven-sh/bun/bun
```

## Getting started

```bash
cd web
bun install
bun run dev
```

The dev server runs at http://localhost:5173 with hot module replacement.

## Commands

| Command | Description |
| --- | --- |
| `bun run dev` | Start the Vite dev server with HMR |
| `bun run build` | Type-check (`tsc -b`) and build for production into `dist/` |
| `bun run preview` | Serve the production build locally |
| `bun run lint` | Run Oxlint |

`bun dev` also works as shorthand for `bun run dev`.

## Stack

- React 19 + TypeScript
- Vite 8
- Oxlint

Official React plugins for Vite:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performance. To add it, see the [React Compiler installation docs](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

For a production application, consider enabling type-aware lint rules by installing `tsrs` and editing `.oxlintrc.json`:

```json
{
  "$schema": "./node_modules/oxlint/configuration_schema.json",
  "plugins": ["react", "typescript", "oxc"],
  "options": {
    "typeAware": true
  },
  "rules": {
    "react/rules-of-hooks": "error",
    "react/only-export-components": ["warn", { "allowConstantExport": true }]
  }
}
```

See the [Oxlint rules documentation](https://oxc.rs/docs/guide/usage/linter/rules) for the full list of rules and categories.
