# Development

## Layout
```
app/                 Flask app (accounts, sync, signing, pages, API)
  uplynk/            Uplynk logic: auth, channels (paged), playback signing + Preplay + probe, sync
  api/               /api/playback, /api/channels, /api/engines/<pkg>/versions
  engines.py         engine version menu from npm
  vite.py            finds the built player assets
frontend/            the player (TypeScript + Vite)
  src/app.ts         page controller
  src/engines/       PlayerEngine interface; hls.js and Shaka adapters
  src/lib/           pure, unit-tested logic: latency, ID3, SCTE-35, rays, codecs, stats
  src/ui/            DOM helpers, charts, compatibility panel
migrations/          Alembic
tests/               pytest
```
`CLAUDE.md` in the repo has the hard rules, commands and Uplynk facts in detail.

## Commands
```bash
uv sync && uv run pytest -q && uv run ruff check . && uv run ruff format --check .
npm --prefix frontend ci
npm --prefix frontend run dev          # rebuild the player on change
npm --prefix frontend run lint && npm --prefix frontend run typecheck && npm --prefix frontend test
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build   # http://localhost:5051
uv run alembic revision --autogenerate -m "…"   # after model changes
```

## Rules
- **The repo is public.** No API keys, channel/asset IDs, customer or channel names, work emails or internal hostnames in code, tests or docs — they live in the database. Tests use fake values (`chan0001`, `owner123`).
- Uplynk keys never reach the browser; signatures are never stored.
- Keep measurement/parsing logic in `frontend/src/lib/` with tests; engine-specific code behind `PlayerEngine`.
- Every PR bumps the version and the CHANGELOG; tag and release after merging.

## Adding a player engine
Implement `PlayerEngine` (`frontend/src/engines/types.ts`): `load`, async `destroy`, the metric getters (`liveEdgeDrift`, `playingDate`, `bandwidthEstimate`, `currentRendition`, `drmState`) and emit the events the UI listens for (`manifest`, `rendition`, `segment`, `request`, `license`, `keystatus`, `error`, …). `engines/shaka.ts` is the most complete example. Add the npm package to `app/engines.py` for its version menu.
