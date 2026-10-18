# Signing and Preplay

All signing happens on the server with the account's API key.

## Playback token
Uplynk tokens are query parameters, signed in order:

```
tc=1&exp=<unix>&rn=<random>&ct=<a|c|e|p>&cid=<guid>   (or eid=<external id>&oid=<owner>)
&<your extra params>
&sig=<HMAC-SHA256(api_key, everything before sig)>
```

`exp` must be at least 10 seconds ahead; the default lifetime is `PLAYBACK_TOKEN_TTL` (1 hour). Every parameter before `sig` is covered by the signature, so extra parameters such as `rays=fed` or `delay=10` are tamper-proof.

## URLs
| Content | HLS / DASH |
|---|---|
| Channel | `content.uplynk.com/channel/<id>.m3u8` / `.mpd` |
| Channel by external ID | `/channel/ext/<owner>/<external id>.m3u8` |
| Asset | `/<id>.m3u8` |
| Event | `/event/<id>.m3u8` |

## Preplay v2
For channels and assets (not events), Preplay creates a **session** and returns:
- `playURL` — the session's manifest on a regional zone (e.g. `content-<region>.uplynk.com`),
- `prefix` — that zone,
- `sid` — the session ID,
- `drm` — license / certificate URLs when DRM is requested with `rmt=wv` (Widevine), `rmt=pr` (PlayReady) or `rmt=fps` (FairPlay).

The player uses Preplay automatically when you pick a DRM.

## Manifest check
After signing, the server fetches the manifest once and reports Uplynk's answer: `✓` with timing, or the error text (for example `HTTP 400: Non dash asset <id>` when the content has no DASH packaging). It's shown on the Sign URL page, the dashboard copy buttons and in the player, and stored in **Activity**.

## Sign URL page
For anything that isn't a synced channel — assets, events, external IDs — or to control mode, manifest, DRM, token lifetime and extra params. **Open in player** plays the result.

## API
Session-authenticated JSON (send the page's CSRF token in `X-CSRFToken`):

```jsonc
POST /api/playback
{"channel_id": 12, "manifest": "mpd", "mode": "preplay", "drm": "wv", "params": {"rays": "fed"}}
// → {url, expires_at, mode, manifest, drm, probe, prefix, sid, drm_config, event_id}
```

`GET /api/channels` lists active channels. Signatures are never stored; Activity keeps the base URL and parameters only.
