# Uplynk Accounts and Channel Sync

## Authentication
Channel sync calls `GET https://services.uplynk.com/api/v4/channels`.

| Mode | Used when | How |
|---|---|---|
| **Scoped key** | A scoped `.env` is stored on the account | ES256 JWT in the `X-Auth-Uplynk-Jwt` header; needs `video.services.channels:read` |
| **Classic** | No scoped key | `msg` (base64 of zlib-compressed JSON `{_owner, _timestamp}`) and `sig` (HMAC-SHA256 of `msg` with the API key) as query parameters |

The account list shows which mode each account uses and whether the scoped key has the channels scope.

## Paging
The channels API returns **at most 40 channels per request** (`page_size` above 40 is ignored) and reports `total_items`. Sync walks `page=1, 2, …` until it has them all. If Uplynk reports more channels than come back, or any page fails, the sync stops with an error instead of saving a partial list.

## What sync does
- Adds new channels and updates names, external IDs, slicer IDs and thumbnails.
- Marks channels that disappeared from Uplynk as **inactive** (hidden) — only after a complete, successful read.
- Keeps your **pins** (favorites) and brings a returning channel back.
- Records the time and any error on the account.
- Lists the account's ad servers too (see *Ad servers* below).

## Running sync
- **UI:** Sync per account, or **⟳ Sync all** on the dashboard.
- **CLI:** `docker exec player-test-harness flask --app app sync-channels [--account <id>]` (exits non-zero on failure).
- **Automatic:** every `CHANNEL_SYNC_INTERVAL` minutes (default 60; `0` turns it off). An account syncs when its last successful sync, from any of these, is older than the interval; a failed one is retried after 5 minutes. Activity gets an entry only when channels were added or removed or the sync failed ("Auto-sync: …"). The Uplynk Accounts page shows the interval. One app worker runs it; if that worker restarts, another takes over.

## Errors
| Message | Meaning |
|---|---|
| `rejected the credentials (401)` | Wrong workspace ID / API key, or a bad scoped key |
| `lack the required scope` | Scoped key without `video.services.channels:read` |
| `reported N channels but only M came back` | A page went missing mid-sync; run it again |

## Ad servers (SSAI)
Uplynk inserts ads only when the playback URL names an ad configuration: `ad=<name>` (e.g. `ad=fw2`). Without it there are no ads; a name the workspace doesn't have stops playback.

**Sync lists them (v3.25.0).** Every channel sync also reads the account's ad configurations from `GET /api/v4/ads/servers` (undocumented; classic auth, even when the account has a scoped key). Each one's `name` is the CMS's **Ad Configuration Name**, the `ad=` value; its `type` (e.g. a promo carousel type) and `provider` are shown too.
- New names are added.
- Names you already have keep their description and default `ad.*` params, and get the type and provider.
- A name Uplynk stops listing is kept with its params and marked **not listed**; remove it by hand if it's gone for good.
- If the ad server request fails, the channel sync still succeeds and its message says why.

You can still add names by hand: **Uplynk Accounts → Edit → Ad servers**, with an optional description and default `ad.*` params (e.g. `ad.breakend=chop&ad.flex=10`) that are signed whenever that ad server is chosen. Rows from sync show **synced**.

The player's **Ads** menu then offers the names (with their type) for that account's channels. It starts at **None**: nothing picks an ad server for a channel. Deep links and presets carry the choice as `ad=`.
