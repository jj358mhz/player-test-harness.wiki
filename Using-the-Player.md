# Using the Player

## Load bar
| Control | Notes |
|---|---|
| **Channel or URL** | A synced channel (★ = pinned), or **Paste a URL…** for anything else. A pasted `.mpd` switches to DASH. |
| **Format** | HLS or DASH. DASH uses Shaka Player. |
| **Player engine** | hls.js or Shaka Player, any version (see below). |
| **DRM** | None, Widevine (DASH), PlayReady (DASH). Choosing a DRM switches to DASH + Shaka and signs a Preplay session. Set to Widevine automatically for 🔒 DRM channels outside Safari. FairPlay is coming. |

The address bar keeps `?channel=<id>` or `?src=<url>`, so reloading the page reloads the stream. Tabs can be deep-linked with `#latency`, `#abr`, `#keys`, `#meta`, `#tracks`, `#manifest`, `#network`, `#log`.

### Engine versions
For hls.js and Shaka the menu offers the **latest patch of the last three minor versions** from npm (refreshed daily), plus **custom version…** for any exact release. Engines load from jsDelivr. The defaults are pinned in the code and kept current by Dependabot.

## Status chips
Live/VOD, engine and version, DRM state (e.g. `Widevine · keys usable`), encryption (AES-128, rotating keys), codecs, rays, and time left on the playback token.

## Vitals
| Tile | Meaning |
|---|---|
| **Latency** | How far behind real time the picture is — ID3 wallclock if the stream has it, otherwise program date-time. Coloured by band. See [[Latency and Drift]]. |
| **Live-edge drift** | How far the playhead is behind the live edge of the playlist / MPD. |
| **Buffer** | Seconds buffered ahead. |
| **Ray** | The Uplynk rendition playing (see [[Uplynk Conventions]]). |
| **Rebuffers** | Stalls after playback started, and total stalled time. |
| **Errors** | Fatal player errors and HTTP failures. Recoverable housekeeping (e.g. `bufferSeekOverHole`) is logged as a notice instead. |

## Timeline
The last five minutes: latency (solid) and live-edge drift (dashed) on one seconds scale with their current values at the right, and events underneath — ray switches, key/license loads, SCTE-35 cues, discontinuities and errors. Ad breaks are shaded.

## Tabs
- **Latency** — Current / Average / Max / Min tiles (with times), the three latency measures side by side, a chart, Jump to live, and auto-sync.
- **ABR** — the ray ladder (resolution, fps, profile, bitrate; the playing ray highlighted). Toggle rays and **Re-sign & reload** to play with `rays=…`. Estimated bandwidth, switches, last segment, dropped frames.
- **DRM & keys** — for DRM: key system, license server, license count/time/failures, robustness, expiry, and status of each key. For AES-128 HLS: method, keys and load time. See [[DRM Playback]].
- **Metadata** — ID3 frames, decoded **SCTE-35** (command, event ID, durations, segmentation type, UPID), DASH `emsg`, the Uplynk asset playing and whether it's an ad.
- **Tracks** — audio tracks, captions/subtitles including CEA-608 with live cue text, and an **audio level meter** (L/R dBFS; logs silence over 5 s).
- **Manifest** — HLS: master and current media playlist with target duration, window, sequence range, container. DASH: the MPD with max segment duration, time-shift window, update period, periods (ads counted) and availability start. Signatures are hidden.
- **Network** — segment stats and a **waterfall** of the last 30 seconds (manifests, playlists, init/media segments, keys, licenses); slow segments orange, failures red.
- **Log** — everything above in one stream.

## Compatibility panel
Under the load bar: what this browser supports (checked live), what plays where, and how Uplynk maps onto it. See [[Browser Compatibility]].

## Console
`playerEngine` in the browser console is the live engine, e.g. `playerEngine.drmState()` or, for Shaka, `playerEngine.player.getStats()`.
