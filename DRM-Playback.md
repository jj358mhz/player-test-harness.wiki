# DRM Playback

## Studio DRM in one paragraph
A Studio DRM channel is delivered differently per format. **Plain signed HLS is FairPlay** (`METHOD=SAMPLE-AES`, `skd://…/fp-spc/` keys), which only Safari can decrypt. **DASH via Preplay** is **CENC**, decryptable with **Widevine** (`rmt=wv`) or **PlayReady** (`rmt=pr`); the license URL is the session's zone plus `/wv` or `/pr`.

## Playing a DRM channel in Chrome
1. Pick the channel.
2. **DRM → Widevine (DASH)**. Format switches to DASH and the engine to Shaka.
3. **Load.** The server creates a Preplay session with `rmt=wv` and passes its license URL to Shaka.

If you play the channel as HLS in Chrome, the player recognises FairPlay and says so, with a **Play with Widevine (DASH)** button and a **Why?** link to the compatibility panel.

## DRM & keys tab
| Item | Notes |
|---|---|
| Key system, license server | e.g. Widevine, `content-<zone>.uplynk.com/wv` |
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
- **FairPlay in Safari** — issue #21.
- **PlayReady** is wired but untested (Chrome has none; use Edge on Windows).
- A DRM badge on dashboard tiles — issue #22.
