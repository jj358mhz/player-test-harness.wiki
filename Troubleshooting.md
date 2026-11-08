# Troubleshooting

| Symptom | Cause / fix |
|---|---|
| **Copy DASH** shows `Non dash asset <id>` | The content playing has no DASH packaging. Use HLS, or a channel/asset packaged for DASH. Studio DRM channels do have DASH (via Preplay). |
| Chrome: "This stream uses FairPlay DRM…" | Studio DRM over HLS is Safari-only. Click **Play with Widevine (DASH)**. Synced channels switch to Widevine automatically once they're known to be DRM. |
| DASH: `403 DRM sig reuse rejected` | Uplynk lets a browser use a signed DASH URL once. Synced channels are re-signed on every **Load**; for a pasted URL, sign a fresh one ([[Signing and Preplay]]). Server-side fetches (the probe, curl) don't use it up. |
| `Preplay request failed: … Temporary failure in name resolution` (or `Request failed: …` from the probe) | The server couldn't reach `content.uplynk.com`: a DNS or network blip on the host, not Uplynk or the signing. Since v3.29.1 it retries once and logs each failure; `docker logs player-test-harness 2>&1 \| grep "connection failed"` shows how often. If it's frequent, fix the host's resolver (or set `dns:` in `docker-compose.yml`). |
| `Preplay returned HTTP 500: Server error, sorry` with ad params | Uplynk's Preplay fails when `ad.preroll=1` is signed (an undocumented param), even for HLS without DRM; a signed manifest URL with the same params plays the preroll. The message lists the `ad.*` params that were signed. Remove `ad.preroll`, or play without DRM (HLS, DRM None) so no Preplay is involved. 🔒 DRM channels always use Preplay, so they can't take a preroll. Check one param at a time on **Sign URL** in Preplay mode. |
| "Preplay returned no FairPlay certificate URL" | The workspace has no FairPlay certificate set up in Uplynk, so Preplay can't send one, even for Studio DRM channels and events. Ask Uplynk or the customer to add one; until then, play as DASH with Widevine in Chrome or Edge. When the player picked FairPlay itself, it falls back to DASH on its own (v3.35.1). |
| Safari: "FairPlay certificate request failed" or "license request failed" | The Log has the HTTP status. *blocked by CORS?* means the host refused the page's request; an HTTP 4xx from the key server usually means an expired token (reload) or Studio DRM/FairPlay not enabled for the channel. |
| Safari FairPlay: `MEDIA_ERR_DECODE` … "Safari never asked for a key" | Safari didn't request a key for the stream. Check the DRM tab's key system and report it with the Log. (Before v3.13.1, TS streams always ended here.) |
| Native: `MEDIA_ERR_SRC_NOT_SUPPORTED` | The browser has no real native HLS (Chrome can claim "maybe" and still refuse). Use hls.js, or Safari for Native. |
| dash.js: "No license server URL" / stuck loading | Uplynk DASH is CENC; the player takes the license URL from the MPD's `ms:laurl`. If the MPD has none, choose **DRM → Widevine** so Preplay supplies one. |
| DRM channel stuck on "waiting for license" | Check the DRM & keys tab and Log for a license error; make sure the page is on HTTPS. |
| Key status `output-restricted` | HDCP/output protection: external monitor, screen capture or a VM. |
| Sync shows fewer channels than Uplynk | Fixed in 3.1.1 (40-per-page limit). Upgrade and sync again. |
| Sync `401` / scope error | See [[Uplynk Accounts and Channel Sync]]. |
| Latency far higher than drift explains | The Preplay session may be old; press **Load** for a fresh one ([[Latency and Drift]]). |
| `/player` says "Player not built" | The frontend wasn't built. The Docker image builds it; locally run `npm --prefix frontend ci && npm --prefix frontend run build`. |
| Login says *Invalid email or password* for the bootstrap admin | The admin is created only on the first start with an empty database; the database volume survives rebuilds, so later `.env` edits change nothing (the log says `BOOTSTRAP_ADMIN_EMAIL/PASSWORD ignored`). Check `docker logs player-test-harness 2>&1 \| grep -i bootstrap`, then reset the password with `flask --app app set-password <email>` ([[Getting Started]]). Before v3.32.4 a mixed-case email couldn't log in. In `.env`, write `$` as `$$`. |
| Pi-hole: `Client <server> has been rate-limited` (1000 queries / 60 s) | Before v3.32.3 the health check opened a new connection, and made a new DNS lookup, for every request (~3 per channel). Upgrade; it now reuses one connection per thread. |
| Behind Authentik, the sign-in page says *You're signed in to Authentik as … which has no player account* | Single sign-on matches by email, and the player's only account is the admin created from `BOOTSTRAP_ADMIN_EMAIL` on first start. Use the same email in Authentik, or sign in with the player's password. See [[Deployment]]. |
| Behind Authentik, **Sign out** shows `502` at `/outpost.goauthentik.io/sign_out` | An Authentik 2025.10.x bug in its forward-auth sign-out; upgrade Authentik to 2026.2 or later. |
| Header shows a commit hash instead of `vX.Y.Z` | That commit isn't tagged; the tag deploy after a release fixes it. |
| hls.js logs `bufferSeekOverHole` | Recoverable housekeeping; logged as a notice, not an error. |

Still stuck? `playerEngine` in the browser console gives you the live engine for inspection.

## `keyLoadError (HTTP 400)` in hls.js
The channel is Studio DRM behind AES-128 keys: Uplynk serves the ad keys but refuses content keys (`DRM disallows raw key request`). Since v3.27.4 the harness detects this on the first Play or health check and switches to Widevine DASH (**▶ Play DRM**). If it still plays as HLS, reload the page after the next health check, or run `flask --app app check-encryption` on the server.
