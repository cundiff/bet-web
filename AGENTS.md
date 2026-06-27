# AGENTS.md

## Cursor Cloud specific instructions

`bet-web` is a standalone Next.js 15 (App Router, React 19) app using Bun and the shadcn/ui component library. It currently renders the default `create-next-app` starter page and is not wired to any backend. Dependency install (`bun install`) is handled by the VM snapshot / startup update script.

Standard scripts (see `package.json`):
- `bun run dev` — dev server with Turbopack on http://localhost:3000.
- `bun run build` — production build.
- `bun run lint` — ESLint (Next.js config).

Notes:
- Runs on port `3000`. The separate `probo` repo deliberately runs its api on `4000` to avoid colliding with this app.
- No environment variables or external services are required to run or test this app.
