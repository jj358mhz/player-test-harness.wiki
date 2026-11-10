# Deployment

The harness is a single Docker container (Flask + gunicorn, SQLite in a volume). The frontend is built inside the image (Node 24 stage), so the host only needs Docker.

## Run your own copy
```bash
git clone https://github.com/jj358mhz/player-test-harness.git
cd player-test-harness
cp .env.example .env      # set SECRET_KEY, FERNET_KEY, BOOTSTRAP_ADMIN_EMAIL / PASSWORD
docker compose -f docker-compose.yml -f docker-compose.local.yml up -d --build
# → http://localhost:5051
```

Generate the secrets with Python's standard library if you like:
```bash
python3 -c 'import secrets;print(secrets.token_urlsafe(32))'                          # SECRET_KEY
python3 -c 'import base64,os;print(base64.urlsafe_b64encode(os.urandom(32)).decode())' # FERNET_KEY
```
**Back up `FERNET_KEY`.** Without it the stored Uplynk keys can't be decrypted.

Every `docker compose` command for this copy needs both `-f` flags (`stop`, `down` and `logs` too). Without them Compose uses the production file alone, which publishes no port, so `curl http://localhost:5051/health` says *Couldn't connect to server*.

### Linking a local console
With a [csl-slicer-console](https://github.com/jj358mhz/csl-slicer-console) also running from its local overlay on the same machine (port 5050), set in this `.env`:
```bash
CSL_BASE_URL=http://localhost:5050
CSL_API_URL=http://host.docker.internal:5050
CSL_API_TOKEN=<token>
```
and in the console's `.env` the same token as `PLAYER_API_TOKEN`, with `PLAYER_BASE_URL=http://localhost:5051` and `PLAYER_API_URL=http://host.docker.internal:5051`. Each overlay has its own Docker network, so the apps reach each other through the host's published ports; the overlays map `host.docker.internal` to the host on Linux as well as Docker Desktop (v3.37.1+). Restart both with `up -d` after editing.

### Moving from a `player_test_harness` clone
Stop the app, back up `.env` and the database (`docker cp player-test-harness:/app/data/player-test-harness.db ~/`), run `down` (never `-v`), rename the folder, `git remote set-url origin https://github.com/jj358mhz/player-test-harness.git`, `git pull`, and start it again. The database volume `player_harness_data` has a fixed name, so it carries over. The README has the full commands.

## Environment
| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Signs session cookies |
| `FERNET_KEY` | Encrypts Uplynk credentials at rest |
| `BOOTSTRAP_ADMIN_EMAIL` / `PASSWORD` | First admin, created only on the first start with an empty database (the email is stored lowercase, v3.32.4); ignored after that. Write a `$` in the password as `$$` |
| `UPLYNK_API_BASE`, `UPLYNK_CONTENT_BASE` | API and playback hosts (defaults are Uplynk's) |
| `PLAYBACK_TOKEN_TTL` | Default token lifetime, seconds (3600) |
| `SESSION_RETENTION_DAYS` | Days to keep recorded sessions (30; `0` = until deleted) |
| `CHANNEL_SYNC_INTERVAL` | Background channel sync in minutes (60; `0` = off) |
| `CHANNEL_HEALTH_INTERVAL` | Background channel health check in minutes (10; `0` = off). See [[Channels Dashboard]]. |
| `HEALTH_HISTORY_DAYS` | Days of health checks kept for the sparklines and health pages (7) |
| `EVENT_SYNC_PAST_HOURS` | Live events sync window: events expected to start from this many hours ago (24) |
| `EVENT_SYNC_AHEAD_DAYS` | Live events sync window: up to this many days ahead (7) |
| `CSL_BASE_URL` | csl-slicer-console URL, e.g. `https://csl.example.com`; turns slicer IDs into links (optional). Set the console's `PLAYER_BASE_URL` for links back. |
| `CSL_API_TOKEN` | Shared secret for the console's settings API; the same value as the console's `PLAYER_API_TOKEN` (v1.17.0+). Turns on the **Slicer wallclock** row (optional). Generate with `python3 -c "import secrets; print(secrets.token_urlsafe(32))"`. |
| `CSL_API_URL` | Where this container reaches the console (default `CSL_BASE_URL`). On a shared Docker network use the service name, e.g. `http://csl-slicer-console:5000`; with both on one machine from their local overlays, `http://host.docker.internal:5050`. |
| `AUTHENTIK_GATE_SECRET` | Single sign-on behind an Authentik forward-auth gate (v3.36.0+, optional): the secret your reverse proxy adds after Authentik lets a request through. See [Single sign-on with Authentik](#single-sign-on-with-authentik). |
| `MAX_RECORDING_BYTES` | Largest recording accepted (8 MiB) |
| `LOG_LEVEL`, `GUNICORN_WORKERS` | Logging and worker count |

## Behind a reverse proxy (HTTPS)
DRM needs HTTPS. The production setup uses Caddy on a shared Docker network, reaching the container by name:
```caddy
player.example.com {
    tls { dns cloudflare {env.CLOUDFLARE_API_TOKEN} }
    reverse_proxy player-test-harness:5000
}
```
For a LAN/VPN-only host behind Pi-hole or another DNS that intercepts port 53, Caddy's own DNS-01 propagation check can read stale answers and time out. `propagation_timeout -1` (not `0`, which means "default") disables it and relies on `propagation_delay`.

## Single sign-on with Authentik
Optional (v3.36.0+). If Caddy gates the player with Authentik's forward auth, the player can sign you in from Authentik instead of asking for its own password. It signs in the **existing, active** player account whose email matches your Authentik account's email; it never creates accounts.

It only believes the email Authentik passes on (`X-Authentik-Email`) when the request also carries `X-Authentik-Gate` holding `AUTHENTIK_GATE_SECRET`, which only the reverse proxy adds. The proxy must also remove any copies of those headers the browser sent:
```caddy
player.example.com {
    route {
        request_header -X-Authentik-Email
        request_header -X-Authentik-Gate
        reverse_proxy /outpost.goauthentik.io/* authentik-server:9000
        forward_auth authentik-server:9000 {
            uri /outpost.goauthentik.io/auth/caddy
            copy_headers X-Authentik-Email X-Authentik-Username
        }
        request_header X-Authentik-Gate {env.AUTHENTIK_GATE_SECRET}
    }
    reverse_proxy player-test-harness:5000
}
```
Set the same value in Caddy's environment and the player's `.env` (generate with `python3 -c "import secrets; print(secrets.token_urlsafe(32))"`), then `docker compose up -d` both. In Authentik, the player needs a Proxy provider in **Forward auth (single application)** mode on the outpost Caddy asks.

- **Sign out** in the player also ends your Authentik session (it goes to `/outpost.goauthentik.io/sign_out`). That page crashes with a 502 on Authentik 2025.10.x; it's fixed from 2026.2.
- An Authentik user with **no matching player account** gets the normal sign-in page with a note, and password sign-in still works.
- Without `AUTHENTIK_GATE_SECRET`, the headers are ignored and nothing changes.

## Continuous deployment
- **CI** (`.github/workflows/ci.yml`) on every PR: ruff + pytest, Biome + tsc + Vitest + Vite build, and a Docker image build.
- **Deploy** (`deploy.yml`) on pushes to `main` and `v*` tags: SSH to the host, fetch with time limits and retries, fast-forward to `origin/main` (a diverged checkout fails the deploy), `docker compose up -d --build`, prune old images. Runs one at a time. Needs repo secrets `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY`.
- **Dependabot** opens weekly npm PRs (player engines grouped separately) and monthly GitHub Actions PRs.

## Releases
Every change bumps the version (`pyproject.toml`) and adds a `CHANGELOG.md` section. After merging, the merge commit is tagged `vX.Y.Z` and a GitHub release is published from that section; the tag deploy makes the header show the clean version.

## Operations
```bash
docker exec player-test-harness flask --app app sync-channels           # sync all accounts
docker exec player-test-harness flask --app app check-encryption        # fill in 🔒 DRM badges
docker exec player-test-harness flask --app app prune-sessions          # delete old recordings (saves prune too)
docker exec -it player-test-harness flask --app app set-password EMAIL  # reset a password
docker logs player-test-harness --tail 50
```

> Settings reach the container only if `docker-compose.yml` lists them. Every setting on this page is listed (from v3.12.0; before that `SESSION_RETENTION_DAYS`, `MAX_RECORDING_BYTES` and `CSL_BASE_URL` were ignored). After editing `.env`, run `docker compose up -d` to apply it.
