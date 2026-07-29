# N8N-practices

A practice workspace for building and running [n8n](https://n8n.io/) workflow automations locally. n8n is installed as a project dependency (see `package.json`).

## Cursor Cloud specific instructions

### Services

- **n8n editor/server** — the only service. Start it with `npm start` (alias `npm run dev`), which runs `n8n start`. The editor UI and REST API are served on `http://localhost:5678`. Health check: `curl http://localhost:5678/healthz` returns `{"status":"ok"}`.

### Non-obvious notes

- n8n is pinned to `2.8.0` in `package.json` because it supports Node `>=20.19 <=24.x`, which matches the pre-installed Node (22.x). Newer n8n releases require Node `>=22.16`/`>=22.22`. If you bump n8n, verify the running Node satisfies its `engines.node` first.
- Persistent data (SQLite DB, encryption key, the owner account you create, saved workflows) lives in `~/.n8n/` — outside the repo, so it is **not** reset by `git` operations and survives restarts. It is gitignored anyway. Delete `~/.n8n/` to start fully fresh (you'll be asked to create the owner account again).
- First launch shows a setup screen at `http://localhost:5678/setup` to create the instance owner (email/password). This is required before you can build workflows.
- The env vars used to run locally over plain HTTP: `N8N_SECURE_COOKIE=false` (allows login cookie over http on non-localhost hosts) and `N8N_DIAGNOSTICS_ENABLED=false` (disables telemetry). These are runtime-only; they are not needed for install.
- The "Failed to start Python task runner ... virtual environment is missing" log line is harmless — the JS task runner registers fine and workflows execute normally. Python-based Code nodes are simply unavailable.
