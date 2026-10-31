# Uplynk Conventions

What the harness relies on when reading Uplynk streams.

## Rays (renditions)
Uplynk names renditions by **ray letter**, `a` = lowest. The `rays=` playback parameter restricts a session to a set, e.g. `rays=fed`.

| Where | How the ray shows up |
|---|---|
| HLS master | Each variant URI's basename: `…/channel/<id>/e.m3u8` (`ifo.m3u8` is the I-frame playlist) |
| HLS master | `#UPLYNK-MEDIA0:<W>x<H>x<fps>,<profile-level>,<channels>x<rate>` before each variant, e.g. `1280x720x30,high-31,2x48000` |
| DASH MPD | Video `Representation id` in upper case (`A`…`H`); audio is `m` |
| Segment files | Start with the ray letter: `D00003391.m4f`, `F00003391.ts`; DASH audio is `TK_…`; FairPlay HLS segments are `FP_<RAY>…` |

When `#UPLYNK-MEDIA0` isn't available (DASH), the player derives the same profile name from the codec (`avc1.64001f` → `high-31`).

## Assets and ads
- **HLS:** `#UPLYNK-SEGMENT: <asset id>,<segment number>,<kind>` before segments; `kind` is `segment` for content (ads are expected to be `ad`).
- **DASH:** ads are separate **Periods** with `<AssetIdentifier schemeIdUri="urn:com:uplynk:ad-asset-id">`; `InbandEventStream com.uplynk.asset.metadata` carries asset metadata.
- **SCTE-35** arrives in ID3 `PRIV` frames (payload starts `0xFC`) or `#EXT-X-DATERANGE SCTE35-OUT/IN/CMD`.

## Keys and tokens
- **DASH is always CENC**, even without Studio DRM: the MPD carries Widevine/PlayReady `ContentProtection` with the license URL in `<ms:laurl licenseUrl="…">`. Shaka uses it automatically; the harness hands it to dash.js.
- A browser may use a signed DASH URL **once**; a second fetch gets `403 DRM sig reuse rejected`. Re-sign rather than replaying.
- AES-128 key URIs include the ray (`r=a`…); the same key serves every ray, so the player ignores `r=` when counting keys.
- Signed URLs carry `sig=` and session URLs `pbs=`; the player hides both whenever it shows a manifest.

## Clocks and delay
- `delay=<seconds>` (signed) sets how far behind live playback runs; the default (-1) is the channel's latency profile, 60 s unless set. It moves HLS and DASH alike.
- HLS masters carry `#EXT-X-START:TIME-OFFSET=0`: start at the oldest segment.
- Default HLS program dates are per session. `pdts=latency` (signed; Preplay accepts it too) stamps encoder time. `pdts=slicer` is anchored to the slicer session's start and is hours off.
- A live MPD's `availabilityStartTime` is chosen so the newest segment ends at about now; it's the same for every URL of a channel and delay, and ignores `pdts`.
- DASH `$Number$` is the HLS slice number (hex in `#UPLYNK-SEGMENT: <asset>,<slice>,<kind>`) within the Period whose `AssetIdentifier` is that asset.

## APIs
- `GET /api/v4/channels` returns at most **40 items per page**; walk `page=1…` until `total_items`.
- Preplay v2: `/preplay/channel/<id>.json`, `/preplay/<id>.json` and (undocumented) `/preplay/event/<id>.json`; `manifest=` and `rmt=` are part of the signed query. `/event/<id>.json` is not Preplay: it answers with a JSON list of rays.
- Preplay returns `fairplayCertificateURL` (with `rmt=fps`) only when the workspace has a FairPlay certificate set up. Some Studio DRM workspaces have none, so FairPlay can't play their channels or events.
