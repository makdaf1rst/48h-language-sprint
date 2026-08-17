# AGENTS.md

## Cursor Cloud specific instructions

### What this is
`48H Language Sprint` is a single-file, client-only web app. The entire product (HTML + CSS + vanilla JS) lives in `index.html`. There is no backend, database, package manager, build step, or automated test/lint suite. All state persists in the browser via `localStorage` (keys: `48h_sprint_users`, `48h_sprint_session`, `48h_api_key`).

### Running it
- Serve the repo root over HTTP and open `index.html`. Example: `python3 -m http.server 8080` then browse `http://localhost:8080/index.html`. Prefer HTTP over `file://` to avoid browser quirks.
- There is nothing to install, build, lint, or test — no `package.json`, `Makefile`, or CI. Do not invent lint/test/build commands.
- Editing `index.html` requires only a browser refresh (no hot reload, no watcher).

### External APIs (all optional, user-supplied keys entered in the UI — never hardcode)
- Practice tab calls the Anthropic Messages API directly from the browser (needs a valid `sk-ant-...` key). Everything except Practice works fully offline.
- The `origin/cursor/youtube-import-reconcile-efc8` branch adds a YouTube-transcript Import tab that also uses an optional Google Gemini key. That code is not on `main`.
