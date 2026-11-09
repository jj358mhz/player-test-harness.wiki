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
- **CLI:** `docker exec player-test-harness flask --app app sync-channels [--account <label>]` (exits non-zero on failure; skips paused accounts unless named).
- **Automatic:** every `CHANNEL_SYNC_INTERVAL` minutes (default 60; `0` turns it off). An account syncs when its last successful sync, from any of these, is older than the interval; a failed one is retried after 5 minutes. Activity gets an entry only when channels were added or removed, live events were added, dropped off or went live (v3.34.0), or the sync failed ("Auto-sync: …"). The Uplynk Accounts page shows the interval. One app worker runs it; if that worker restarts, another takes over.

## Pausing an account (v3.37.0)
**Pause** on the Uplynk Accounts page sets an account aside without deleting it, the same as in the slicer console (v1.22.0). While it's paused:
- It isn't synced (Sync is greyed out; **Sync all**, the automatic sync and `sync-channels` skip it) and its channels get no health or encryption checks.
- Its channels and events leave the dashboard, the Events page, the player and compare menus and **Sign**, and the player won't sign a URL for them.
- The slicer console gets no health badges or **▶ Player** links for its slicers.
- Presets that name one of its channels keep it, labelled *(paused)*.

Nothing changes in Uplynk, and the account keeps its channels, pins and ad servers, so **Resume** brings everything back; Sync it to pick up changes made meanwhile. Both are logged in Activity.

## Errors
| Message | Meaning |
|---|---|
| `rejected the credentials (401)` | Wrong workspace ID / API key, or a bad scoped key |
| `lack the required scope` | Scoped key without `video.services.channels:read` |
| `reported N channels but only M came back` | A page went missing mid-sync; run it again |

## Live events (v3.33.0)
Some workspaces run **Live Events** rather than (or as well as) static channels: they're scheduled, go live, end and expire. Tick **Sync live events** on the account form (**Uplynk Accounts → Edit**; off by default) and every sync, manual or automatic, also lists the account's events.

- Read from `GET https://services.uplynk.com/api2/liveevents2/list` with the API key (classic auth; a scoped key isn't used for events). The request's parameters travel inside the signed `msg`, the v2 API way.
- **Window:** events expected to start from `EVENT_SYNC_PAST_HOURS` ago (default 24) to `EVENT_SYNC_AHEAD_DAYS` ahead (default 7). That covers pre-event and live events. An event that started before the window and is still running drops out; raise `EVENT_SYNC_PAST_HOURS` if your events run longer than a day.
- Events Uplynk marks deleted, that have **ended** (an actual stop time, v3.33.1), or that leave the window go **inactive** (hidden); pins are kept.
- If the event list fails, the channel sync still succeeds and its message says why (`live events not synced: …`). The sync message counts events separately (`events: 2 new, 5 updated, 1 gone, 1 went live`).
- Events update with the channel sync, every `CHANNEL_SYNC_INTERVAL` minutes (default 60), so a card can take up to that long to show an event went live or ended; **Sync** updates it now.
- Unticking the box hides the account's events on the next sync.

Events appear on the **Events** page in the header menu ([[Channels Dashboard]]) and in the player as their own group ([[Using the Player]]). They play from `https://content.uplynk.com/event/<event id>.mpd` (or `.m3u8`), signed with `ct=e`.

## Ad servers (SSAI)
Uplynk inserts ads only when the playback URL names an ad configuration: `ad=<name>` (e.g. `ad=fw2`). Without it there are no ads; a name the workspace doesn't have stops playback.

**Sync lists them (v3.25.0).** Every channel sync also reads the account's ad configurations from `GET /api/v4/ads/servers` (undocumented; classic auth, even when the account has a scoped key). Each one's `name` is the CMS's **Ad Configuration Name**, the `ad=` value; its `type` (e.g. a promo carousel type) and `provider` are shown too.
- New names are added.
- Names you already have keep their description and default `ad.*` params, and get the type and provider.
- A name Uplynk stops listing is kept with its params and marked **not listed**; remove it by hand if it's gone for good.
- If the ad server request fails, the channel sync still succeeds and its message says why.

You can still add names by hand: **Uplynk Accounts → Edit → Ad servers**, with an optional description and default `ad.*` params (e.g. `ad.breakend=chop&ad.flex=10`) that are signed whenever that ad server is chosen. Rows from sync show **synced**.

The player's **Ads** menu then offers the names (with their type) for that account's channels. It starts at **None**: nothing picks an ad server for a channel. Deep links and presets carry the choice as `ad=`.
