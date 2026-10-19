# DRM Playback

## Studio DRM in one paragraph
A Studio DRM channel is delivered differently per format. **Plain signed HLS is FairPlay** (`METHOD=SAMPLE-AES`, `skd://…/fp-spc/` keys), which only Safari can decrypt. **DASH via Preplay** is **CENC**, decryptable with **Widevine** (`rmt=wv`) or **PlayReady** (`rmt=pr`); the license URL is the session's zone plus `/wv` or `/pr`.

## Playing a DRM channel in Chrome
Channels known to be DRM show **🔒** in the player's channel picker (and a 🔒 DRM badge on the dashboard). Picking one in Chrome, Edge or Firefox selects **DRM → Widevine (DASH)** for you, which switches the format to DASH and the engine to Shaka (or keeps dash.js if you picked it). **Load** creates a Preplay session with `rmt=wv` and passes its license URL to the engine. Picking a clear channel afterwards goes back to HLS and hls.js, unless you set the DRM menu yourself.

A channel not yet known to be DRM is detected on its first play (its HLS media playlist carries FairPlay keys) and replayed as Widevine automatically, with a notice. For a **pasted** HLS URL the player can't re-sign, so it says the stream is FairPlay and offers **Play with Widevine (DASH)** and a **Why?** link to the compatibility panel.

## Playing a DRM channel in Safari
In Safari the same 🔒 channels select **DRM → FairPlay (HLS, Native)**, which uses the **Native** engine (Safari's own player) with Encrypted Media Extensions:

1. **Load** creates a Preplay session with `rmt=fps` (and `pdts=latency`, so latency is real).
2. The player fetches the application certificate from Preplay's `fairplayCertificateURL`.
3. For each `skd://` key URI, Safari produces a license request (SPC). The player posts it to the same URI over `https://` as `{"spc": "<base64>"}`; the key server answers `{"ckc": "<base64>"}`.

Uplynk's FairPlay segments are MPEG-TS, which Safari decrypts only through its older WebKit EME (`com.apple.fps.1_0`); the player uses that for TS and standard EME for fMP4, and the tab's key system says which (**FairPlay (WebKit legacy EME)**).

The certificate and license requests appear in the DRM & keys tab and the Network waterfall. Segment and key timing stay inside Safari, as with any Native playback; robustness doesn't apply to FairPlay. FairPlay needs a synced channel, because a pasted URL has no Preplay response and so no certificate URL. Picking another engine turns FairPlay off.

Links can carry `drm=fps`; opened outside Safari, the player falls back to the channel's default (Widevine for DRM channels).

## DRM & keys tab
| Item | Notes |
|---|---|
| Key system, license server | e.g. Widevine, `content-<zone>.uplynk.com/wv`; FairPlay shows the key server from the `skd://` URI |
| Licenses | Requests that succeeded / failed |
| License time | Average and last, in ms (also on the timeline and in the Network waterfall) |
| Robustness | Chrome desktop uses software Widevine (`SW_SECURE_DECODE` / `SW_SECURE_CRYPTO`, L3) |
| License expires | From the CDM |
| **Key status** | One row per key ID: `usable`, or a problem with an explanation |

Key statuses worth knowing:

| Status | Meaning |
|---|---|
| `usable` | Good |
| `output-restricted` | HDCP / output protection blocked the key — external display, screen capture or VM |
| `output-downscaled` | Output protection forced a lower resolution |
| `expired` | The license expired |
| `internal-error` | The CDM failed on this key |

## Common DRM errors
| Shaka code | What to check |
|---|---|
| 6001 | No usable CDM for the key system — wrong browser, or not HTTPS |
| 6007 | License request failed — license URL, expired token |
| 6008 | License server rejected the request — key system, entitlement, expired token |
| 6012 | No license server configured |
| 6014 | License expired |

## Not yet
- **FairPlay in Safari** (v3.13.0) is built from Uplynk's docs and still being verified in Safari — issue #21.
- **PlayReady** is wired but untested (Chrome has none; use Edge on Windows).
