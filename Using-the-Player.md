# Using the Player

## Load bar
| Control | Notes |
|---|---|
| **Preset** | First in the bar. A saved setup (an optional channel, format, engine and version, DRM, delay, ads, Uplynk params, CMCD) that selects its channel if it names one and sets the controls after it; press **Load** after. See *Presets* below. |
| **Channel or URL** | A synced channel (★ = pinned), a live event, or **Paste a URL…** for anything else. Each account's events come after its channels in their own group, **<account> · Events**, with their phase after the name (`(pre-event)` or `(live)`). A pasted `.mpd` switches to DASH. |
| **Format** | HLS or DASH. Changing it keeps the engine if it plays that format (DASH: Shaka or dash.js; HLS: hls.js, Shaka or Native), otherwise switches to one that does. |
| **Player engine** | hls.js, Shaka Player or dash.js, any version (see below), or **Native** (the browser's own HLS player; listed only where the browser plays HLS itself, i.e. Safari). |
| **Ads** | Server-side ad insertion: the ad configuration to sign as `ad=<name>`, from the channel's account's **Ad servers** list, filled by channel sync or by hand (see [[Uplynk Accounts and Channel Sync]]), shown as `name · type`. Starts at **None** (no ads); nothing picks one for you. This load's own `ad.*` params (e.g. `ad.lib=KOR`) go in **Params**, signed on top of the account's defaults. Disabled for pasted URLs and accounts with no names set up. |
| **Params** | Second row, left; synced channels only. Uplynk customization params signed into this load, joined with `&`, e.g. `expand=ad_01,playback_01&ifo=1`. See *Params* below. |
| **DRM** | None, Widevine (DASH), PlayReady (DASH), FairPlay (HLS, Safari). Choosing Widevine or PlayReady switches to DASH and signs a Preplay session; it uses dash.js if that's the selected engine, otherwise Shaka. FairPlay switches to HLS and the Native engine. 🔒 DRM channels get FairPlay automatically in Safari and Widevine elsewhere. |

### Live events
An event plays from `/event/<id>.mpd` (DASH) or `/event/<id>.m3u8` (HLS), signed with `ct=e`; everything else (engines, Params, Ads, delay, deep links `channel=<id>`, presets, `/compare`) works as for a channel. With DRM, an event goes through Preplay like a channel (`/preplay/event/<id>.json`): **Widevine** and **PlayReady** get their license URLs from it, **FairPlay** its certificate URL. A 🔒 DRM event picks FairPlay automatically in Safari and on iOS, and Widevine elsewhere. If the workspace has no FairPlay certificate set up, Preplay sends no certificate URL. When the player picked FairPlay itself, it then reloads as DASH without DRM and does the same for that account until the page reloads. That plays unencrypted parts, such as pre-event slate; encrypted ones need FairPlay in Safari and on iOS. If you chose FairPlay yourself, the player shows an error instead.

### Presets
A preset is a named setup of an optional channel, format, engine and version, DRM, delay, ads, Uplynk params and CMCD, saved on the server so every browser sees the same list. Pick one in **Preset** and press **Load**: a preset with a channel selects it first; one without applies to whichever channel is selected. Whatever the preset doesn't name goes back to the default (no DRM means the channel's own default).

- **Save as preset…** (second row, with Copy link and Save session) saves the current settings under a name; saving the same name replaces it. **Include channel** (on when a synced channel is selected) saves the channel with it.
- The **Presets** page (site menu, `/presets`) lists every preset in plain words (`DASH · Shaka 5.3.0 · Widevine · delay 30 s`), and adds, edits, renames and deletes them; its **Channel** menu picks a channel (None = any channel), shown first in the list as `▶ <channel>`. **Open in player** opens the player with one applied (`https://player.example.com/player?preset=<id>`) and, when the preset names a channel, plays it.

To save params with a preset, type them in **Params** (e.g. `ad.lib=KOR&ad.kv=genre:news&ad.breakend=chop`, up to 20), then **Save as preset…** → name → **Save**; or fill in **Uplynk params** on the Presets page. Make one preset per variant (e.g. `fw2 KOR`, `fw2 JPN`).
- An engine's default version isn't pinned, so a preset follows the default when it's bumped; choose an exact version to pin it.
- Changing a setting by hand (or picking another channel, for a preset with one) clears the Preset menu, since the settings no longer match it.
- Pasted URLs and rays aren't part of a preset.

### Params
**Params** signs Uplynk customization params (docs: "Customize Playback via Parameters") into the next load.

- **+ param** lists the documented params for live channels, in three groups: General (`expand`, `ddp`, `ifo`, `maxfps`, subtitles, geoblocking, …), Ads (`ad.breakend`, `ad.flex`, `ad.kv`, `ad.timedmeta`, …) and Studio DRM (`drm_policy_name`, `ck`, `fp.hdcp`, Widevine `rmp.*`, PlayReady `pr.*`). Picking one adds `key=` (with a typical value) to the box and shows a line on what it does.
- **`expand=`** names parameter expansion sets from the CMS **Parameter Expansion** page, comma-separated (`expand=ad_01,playback_01`); Uplynk expands them server-side. No API lists them, so type the names.
- Besides the menu, any `ad.*`, `fp.*` (e.g. `fp.hd.hdcp`), `rmp.*` and `pr.*` key is accepted. `ad.*` needs an ad server in **Ads**, or an `expand=` set (which can carry `ad=`).
- Keys the player sets itself are refused, with where to set them: `ad` (Ads), `rays` (ABR tab), `delay` (Delay), `pdts`, CMCD, `ak` and the token (`tc`, `exp`, `cid`, `sig`, …). Values use plain characters only.

### Deep links
The address bar always describes what's playing and how, so reloading the page or sharing the link gives the same view. **Copy link** (next to Load) copies it.

| Part | Values |
|---|---|
| Source | `channel=<id>` (a synced channel) or `src=<url>` (a pasted URL) |
| `format=` | `dash` (HLS when absent) |
| `engine=` | `hlsjs`, `shaka`, `dashjs` or `native`, optionally `@<version>`, e.g. `dashjs@5.2.1` |
| `drm=` | `wv` or `pr` |
| `rays=` | Ray letters to sign in, e.g. `fed` (synced channels only) |
| `delay=` | Uplynk `delay=` seconds to sign in, e.g. `20` (synced channels only; see [[Latency and Drift]]) |
| `ad=` | SSAI ad server name from the account's list, e.g. `fw2` (synced channels only) |
| Params | That load's Uplynk params, as signed, e.g. `expand=ad_01&ad.lib=KOR&ifo=1` (synced channels only; links using the older `adp=` still work) |
| `cmcd=1` | Send CMCD with every request (see below) |
| Tab | `#latency`, `#abr`, `#keys`, `#meta`, `#tracks`, `#manifest`, `#network`, `#log` |

Example: `https://player.example.com/player?channel=12&format=dash&engine=dashjs@5.2.1&drm=wv&rays=fed#keys`

- Versions must be exact releases (`1.6.15`, `5.0.0-beta.2`); anything else falls back to the default. A version that isn't on the menu loads as a custom version.
- For 🔒 DRM channels the player picks Widevine itself, so `drm=` is only written when you chose it.
- A `src=` link carries the signed URL: it stops working when the token expires, and a DASH URL works once per browser (see [[Troubleshooting]]).

### Engine versions
For hls.js, Shaka and dash.js the menu offers the **latest patch of the last three minor versions** from npm (refreshed daily), plus **custom version…** for any exact release. Engines load from jsDelivr. The defaults are pinned in the code and kept current by Dependabot. dash.js needs 5.0 or later.

### Engines compared
| Engine | Formats | Notes |
|---|---|---|
| hls.js | HLS | The default for HLS. Full request, latency and ID3/SCTE-35 detail. |
| Shaka | HLS, DASH | The default for DASH and DRM. |
| dash.js | DASH | Same panels as Shaka: ray ladder and switches, PDT latency, drift against its target delay, waterfall, license timing and key status. Uses the Widevine license URL in the MPD (`ms:laurl`) when no DRM is chosen. |
| Native | HLS | `video.src`, as Safari plays it. The ladder comes from the harness's own fetch of the master and the current ray is inferred from the picture size; latency from ID3 cues and the program date. Requests show only where the browser reports them (Resource Timing). The Log and the empty waterfall say what the browser hides. |

A pasted DASH URL can be loaded only once per browser (see [[Troubleshooting]]); re-sign it before trying another engine. Synced channels are re-signed on every **Load**.

### CMCD
Tick **CMCD** in the load bar (or add `cmcd=1` to a link) and hls.js, Shaka and dash.js add a `CMCD=` query param to every request: object type, bitrate, buffer length, measured throughput, a session id and a content id (CTA-5004). Find the session id in the Network tab (or the recording) and search CDN logs for it.
- A new session id each load; the content id is the Uplynk channel id (a pasted URL's manifest name).
- Query mode only: Uplynk's hosts don't allow CMCD headers in CORS preflights, so header mode would stop playback.
- The native engine (Safari) can't send CMCD.
- A **CMCD** chip shows it's on. With `CSL_BASE_URL` set there's also a chip linking to the channel's slicer in csl-slicer-console.

## Recorded sessions
**Save session** (next to Load) keeps what the current load measured and copies a link to it, e.g. `https://player.example.com/sessions/Ab12Cd34Ef56`. Use it to hand someone a problem you just saw.

The recording page shows, over the **whole session** (not just five minutes):
- summary tiles: average latency, drift, ray switches, rebuffers, errors, segments
- latency and drift over time, with ray switches, key/license loads, SCTE-35, errors and ad breaks
- latency stats per source (ID3, PDT, drift), the ray ladder
- requests by kind (count, failed, average and p95 time, MB) and the last 400 requests
- DRM: licenses, license server, robustness, key status
- the log (filterable; ID3 entries left out), the source URL and the browser

Buttons: **Open live** (synced channels: opens the same view in the player with a fresh signature), **Download JSON**, **Delete**. The **Sessions** page in the header lists every recording with its latency, rebuffers, errors and expiry.

Nothing that could replay the stream is stored: signatures (`sig=`), session tokens (`pbs=`), the session part of Preplay play URLs and license URL queries are removed in the browser and again on the server. A pasted URL is saved without an **Open live** link.

Recordings are kept for 30 days by default ([[Deployment]]: `SESSION_RETENTION_DAYS`).

## Side-by-side compare
**Compare** in the nav (`/compare`) puts two players next to each other. Pick a **Channel** and a **Compare** preset, then **Load both**:

| Preset | A | B |
|---|---|---|
| HLS vs DASH | hls.js | Shaka, DASH |
| hls.js vs Shaka | hls.js | Shaka, HLS |
| Shaka vs dash.js | Shaka, DASH | dash.js, DASH |
| Default vs 20 s delay | hls.js | hls.js, `delay=20` |

Each pane is the full player with its own load bar, so you can also change the engine version, DRM, rays, delay or paste a URL in either one.

The table at the top updates every second and shows both panes plus **B − A**:
- latency (now, average, min/max) and which clock it's on
- live-edge drift and buffer
- ray and bitrate, and the bandwidth estimate
- **startup** (engine load to first frame)
- rebuffers, errors, ray switches and segment time

The chart beside it draws both latency lines on one axis. Synced channels are on the encoder clock in both formats (see [[Latency and Drift]]), so HLS and DASH numbers compare directly.

- **Copy link** gives `https://player.example.com/compare?a=<player query>&b=<player query>`, where each side is a normal player deep link.
- **Save both** saves each pane as a recorded session and copies both links.
- Each pane signs its own URL: a DASH URL can only be fetched once per browser.

## Status chips
Live/VOD, engine and version, DRM state (e.g. `Widevine · keys usable`), encryption (AES-128, rotating keys), codecs, rays, and time left on the playback token.

## Vitals
| Tile | Meaning |
|---|---|
| **Latency** | How far behind real time the picture is — the encoder wallclock (HLS ID3, DASH prft) if the stream has it, otherwise program date-time. Coloured by band. See [[Latency and Drift]]. |
| **Live-edge drift** | How far the playhead is behind the live edge of the playlist / MPD. |
| **Buffer** | Seconds buffered ahead. |
| **Ray** | The Uplynk rendition playing (see [[Uplynk Conventions]]). |
| **Rebuffers** | Stalls after playback started, and total stalled time. |

In the **Log**, each stall shows as `REBUFFER` and `RESUMED … after N s stalled`. If the playhead moves without playing through, the Log says why: `GAP JUMP` (the engine skipped a hole after a stall, with the seconds of content skipped; also marked on the timeline), `JUMP TO LIVE` (Jump to live, auto-sync, tab return) or `SEEK`. On DASH, a stall also logs `MPD @ STALL`: the newest two Periods (ad or content, start–end, how far their listed video segments reach) and whether the playhead has run past the last listed segment, repeated whenever an MPD refresh changes that during the stall. It tells a player that ignored available segments from a stream that hadn't published them.
| **Errors** | Fatal player errors and HTTP failures. Recoverable housekeeping (e.g. `bufferSeekOverHole`) is logged as a notice instead. |

## Timeline
The last five minutes: latency (solid) and live-edge drift (dashed) on one seconds scale with their current values at the right, and events underneath — ray switches, key/license loads, SCTE-35 cues, discontinuities and errors. Ad breaks are shaded.

Under it, **Buffer & bandwidth** on the same time axis: forward buffer (seconds, filled) and the player's bandwidth estimate (line, scaled to its peak), with stalls shaded red and ad breaks purple. A buffer that drains to zero before a stall means segments weren't arriving; a stall with buffer left means the player didn't move on. The **Now** strip below names the Uplynk asset on screen (ad or content), how long it has played, which ad of the break it is and how far into the break. Saved sessions keep the buffer, bandwidth and stalls (v3.31.0), and the replay page draws the same chart.

## Tabs
- **Latency** — Current / Average / Max / Min tiles (with times), the three latency measures side by side, a chart, Jump to live, and auto-sync.
- **ABR** — the ray ladder (resolution, fps, profile, bitrate; the playing ray highlighted). Toggle rays and **Re-sign & reload** to play with `rays=…`. Estimated bandwidth, switches, last segment, dropped frames.
- **DRM & keys** — for DRM: key system, license server, license count/time/failures, robustness, expiry, and status of each key. For AES-128 HLS: method, keys and load time. See [[DRM Playback]].
- **Metadata** — ID3 frames (tallied by kind, with a count of wallclock timestamps; with `CSL_API_TOKEN` set, **Slicer wallclock** shows whether csl-slicer-console's stored config has `wallclock: 1`, or *unknown* for slicers it doesn't have, such as on-prem), decoded **SCTE-35** (command, event ID, durations, segmentation type, UPID), DASH `prft` count and `emsg` boxes (with their payload as text or hex), the Uplynk asset playing and whether it's an ad (on DASH from the ID3 in each segment's emsg, with its slice and ray; an asset is an ad when it's in one of the MPD's SSAI ad Periods, marked `urn:com:uplynk:ad-asset-id`. The log shows **MPD ADS** when ad Periods appear and **AD CHECK** if a new asset isn't one of them).
- **Tracks** — audio tracks, captions/subtitles including CEA-608 with live cue text, and an **audio level meter** (L/R dBFS; logs silence over 5 s).
- **Manifest** — HLS: master and current media playlist with target duration, window, sequence range, container. DASH: the MPD (indented, one element per line) with max segment duration, time-shift window, update period, periods (ads counted) and availability start. Signatures are hidden.
- **Network** — segment stats and a **waterfall** of the last 30 seconds (manifests, playlists, init/media segments, keys, licenses); slow segments orange, failures red. With CMCD on: the session and content ids, how many requests carried CMCD and the last one decoded. **Click a request** for its detail: URL (tokens redacted), host, status, size, total time, first byte vs download (split bar), throughput, a segment's media duration and the share of it the load took, protocol and the CMCD it sent. The list holds still while the pointer is over it. First byte comes from hls.js and dash.js only: Shaka and native don't report it, and Uplynk's hosts send no `Timing-Allow-Origin`. Cache hit/miss isn't available (the CDN doesn't expose `X-Cache` to pages).
- **Log** — everything above in one stream.

## Compatibility panel
Under the load bar: what this browser supports (checked live), what plays where, and how Uplynk maps onto it. See [[Browser Compatibility]].

## Console
`playerEngine` in the browser console is the live engine, e.g. `playerEngine.drmState()` or `playerEngine.player.getStats()` (Shaka) / `playerEngine.player.getDashMetrics()` (dash.js).
