# Browser Compatibility

The player's **Compatibility** panel checks your browser live (HTTPS, Media Source Extensions, native HLS, Widevine L1/L3, PlayReady, FairPlay, ClearKey) and highlights your row below.

| Browser | HLS clear / AES-128 | DASH clear | Widevine (DASH) | PlayReady (DASH) | FairPlay (HLS) |
|---|---|---|---|---|---|
| Chrome (Mac, Windows, Linux) | ✓ hls.js | ✓ Shaka | ✓ L3, software | ✗ | ✗ |
| Edge (Windows) | ✓ hls.js | ✓ Shaka | ✓ L3, software | ✓ SL2000/3000 | ✗ |
| Firefox | ✓ hls.js | ✓ Shaka | ✓ L3, software | ~ varies (see live check) | ✗ |
| Safari (macOS) | ✓ native or hls.js | ✓ Shaka (MSE) | ✗ | ✗ | ✓ native |
| Safari (iPhone, iPad) | ✓ native | ~ Managed MSE only | ✗ | ✗ | ✓ native |
| Chrome (Android) | ✓ hls.js | ✓ Shaka | ✓ L1 or L3 | ✗ | ✗ |

- DRM (EME) only works on **HTTPS** or `localhost`.
- Software Widevine (L3) is often limited to lower resolutions by DRM policies; L1 needs supported hardware.
- In this harness, FairPlay playback (Safari) isn't built yet — see [[DRM Playback]].
