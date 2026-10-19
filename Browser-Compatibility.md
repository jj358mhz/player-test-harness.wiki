# Browser Compatibility

The player's **Compatibility** panel checks your browser live (HTTPS, Media Source Extensions, native HLS, Widevine L1/L3, PlayReady, FairPlay, ClearKey) and highlights your row below.

| Browser | HLS clear / AES-128 | DASH clear | Widevine (DASH) | PlayReady (DASH) | FairPlay (HLS) |
|---|---|---|---|---|---|
| Chrome (Mac, Windows, Linux) | ✓ hls.js | ✓ Shaka, dash.js | ✓ L3, software | ✗ | ✗ |
| Edge (Windows) | ✓ hls.js | ✓ Shaka, dash.js | ✓ L3, software | ✓ SL2000/3000 | ✗ |
| Firefox | ✓ hls.js | ✓ Shaka, dash.js | ✓ L3, software | ~ varies (see live check) | ✗ |
| Safari (macOS) | ✓ native or hls.js | ✓ Shaka, dash.js (MSE) | ✗ | ✗ | ✓ native |
| Safari (iPhone, iPad) | ✓ native | ~ Managed MSE only | ✗ | ✗ | ✓ native |
| Chrome (Android) | ✓ hls.js | ✓ Shaka, dash.js | ✓ L1 or L3 | ✗ | ✗ |

- **Native** (the browser's own HLS player) is offered only where the browser says it plays HLS; Chrome may say "maybe" and then refuse every stream, so use hls.js there.
- Uplynk DASH is always **CENC** (Widevine/PlayReady), even on channels without Studio DRM, so DASH needs EME too.
- DRM (EME) only works on **HTTPS** or `localhost`.
- Software Widevine (L3) is often limited to lower resolutions by DRM policies; L1 needs supported hardware.
- In this harness, FairPlay plays in Safari with **DRM → FairPlay** (Native engine) — see [[DRM Playback]].
