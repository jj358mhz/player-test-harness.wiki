# Channels Dashboard

The home page lists every active channel, grouped by Uplynk account.

## Channels | Events tabs
Once any account has **Sync live events** on (see [[Uplynk Accounts and Channel Sync]]), the title becomes two tabs: **Channels** and **Events**, each with its count. **Events** (`/?tab=events`) lists each account's live events, grouped per account like channels, pinned first and then by start time. Filter, chips, collapse, pins, Copy and the batch bar work the same on both tabs.

Each event card shows:
- A phase badge: **Pre-event** (blue, not started yet) or **● Live** (magenta, started and not stopped). Hover for Uplynk's own state. Ended events (an actual stop time) drop off at the next sync (v3.33.1).
- **Start** and **Stop** in your local time: the actual time once it happened, otherwise the scheduled one, marked *(scheduled)*.
- The filter matches `pre` and `live` too.

Health and the DRM check only look at events while they're live; pre-event events get no health badge.

## Finding channels
- **Filter** box: matches name, channel ID, external ID and slicer ID. Type `drm` to list only Studio DRM channels, or `attention`, `stale`, `behind`, `error` to filter by health. `/?q=<text>` opens the dashboard already filtered.
- **Account chips** under the title jump to an account (opening it if collapsed) and highlight the account you're scrolled to.
- **Collapse all / Expand all**, or click an account heading. Collapsed accounts are remembered in your browser.
- **☆ / ★** pins a channel to the top of its account. Pinned cards have a gold border, and a gold double rule with a ★ separates them from the rest of the account's channels (hidden while the filter leaves no pinned card above it or none below).

## Each channel tile
- Thumbnail, name (wraps to two lines; hover for the full name), and full-width **ID / Ext / Slicer** rows (hover for the full value). With `CSL_BASE_URL` set, the slicer is a link to its card in csl-slicer-console.

### From the slicer console
csl-slicer-console (v1.16.0+, with `PLAYER_BASE_URL` set) puts a **▶ Player** link on each slicer card, to `https://player.example.com/channels/by-slicer/<slicer>`:
- One channel uses the slicer → the player opens on it.
- Several → this dashboard, filtered to them.
- None → this dashboard with a note (sync the account first).

With csl-slicer-console v1.18.0+ each slicer card also shows its channel's **health badge** (the worst, if the slicer feeds several channels), linking to the channel's health page here. The console reads it from `/api/health/slicers` with the token both apps share (`CSL_API_TOKEN` here, `PLAYER_API_TOKEN` there); set the console's `PLAYER_API_URL` to where it reaches this app (on the Pi: `http://player-test-harness:5000`).
- **🔒 DRM** badge under the name for Studio DRM channels; their button reads **▶ Play DRM** and opens the player set to Widevine (DASH) in Chrome. See [[DRM Playback]].
- **▶ Play HLS** (green) opens the player on that channel.
- **Copy HLS / Copy DASH** sign a URL and copy it. If Uplynk refuses it (e.g. `Non dash asset`), the button shows `Copied ⚠` and a banner gives the reason.
- **Advanced…** opens the Sign URL page for that channel (Preplay, DRM, extra params, token lifetime), with **← Back to channels**.

## Channel health
Every 10 minutes (`CHANNEL_HEALTH_INTERVAL`) the server fetches each active channel's HLS, signed with `pdts=latency` so segment dates are the encoder's clock, and measures how old the newest segment is. Each tile gets a badge (hover for details and when it was checked):

| Badge | Meaning |
|---|---|
| 🟢 `● 32 s` | At the live edge. About 30 s is normal with the default delay. |
| 🟡 `● 2 m behind` | Newest segment more than 90 s old. |
| 🔴 `● stale 25 m` | More than 5 minutes old, or the playlist has ended: the slicer has likely stopped sending. |
| 🔴 `✕ error` | Uplynk refused the playlist; hover for its reason (e.g. `HTTP 404`). |
| ⚪ `● no dates` | The playlist has no program dates to measure against. |

Under the IDs, a **sparkline** shows the live-edge age over the last 24 hours: a green line, amber and red dots for behind, stale and failed checks, dashed lines at 90 s and 5 minutes, and gaps where nothing was checked. A channel that needs attention says **since** when (your local time). Click the sparkline for the channel's **health page**: the last 24 hours and the whole kept history (`HEALTH_HISTORY_DAYS`, default 7) as larger charts, and every status change with how long it lasted.

The header shows **⚠ N need attention** (click to filter to them) or **✓ all at the live edge**. **Check health** runs the check now. From the Pi:

```bash
docker exec player-test-harness flask --app app check-health [--account LABEL]
```

Each check fetches two playlists per channel from Uplynk; set `CHANNEL_HEALTH_INTERVAL=0` to turn the background check off and use **Check health** only on demand.

## Working with many channels
Tick channels (or **Select all** on an account — it only selects what the filter shows). A bar appears at the bottom:

| Action | What it does |
|---|---|
| **Check HLS & DASH** | Signs both formats for each channel, three at a time, and marks each tile `HLS ✓/✗ DASH ✓/✗` with Uplynk's reason. A 🔒 DRM pill (and the badge) appears for Studio DRM channels. A banner sums up failures and DRM channels. A quick health check for a whole account. |
| **Copy HLS URLs / Copy DASH URLs** | Signed URLs for every selected channel, each under a `# channel name` line |
| **Pin / Unpin** | For all selected channels |

## How the DRM badge is learned
Whenever the harness signs HLS for a channel (Play, Copy, Check), it fetches the first media playlist and looks at its keys: FairPlay keys mean Studio DRM. Some Studio DRM channels list plain AES-128 keys instead; for those the harness asks Uplynk for one content key, and a refusal (`400 DRM disallows raw key request`) means Studio DRM too. A Preplay answer saying DRM is required counts too. The result is saved on the channel, so the badge appears after the first Play or Check. To fill in every channel at once:

```bash
docker exec player-test-harness flask --app app check-encryption [--account LABEL]
```

AES-128 (Uplynk's default encryption) gets no badge; it plays in any browser.

The background health check reads the same playlist, so badges also appear on their own within one check interval.

**Ad breaks don't count.** Uplynk's ads are AES-128 even on Studio DRM channels, so a playlist window that holds only ad slices says nothing and is ignored. Once a channel is marked DRM it stays DRM: Play and the health check never remove the badge. If Studio DRM really is turned off on a channel, run `check-encryption` (above), the only thing that clears it.
