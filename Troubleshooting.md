# Troubleshooting

| Symptom | Cause / fix |
|---|---|
| **Copy DASH** shows `Non dash asset <id>` | The content playing has no DASH packaging. Use HLS, or a channel/asset packaged for DASH. Studio DRM channels do have DASH (via Preplay). |
| Chrome: "This stream uses FairPlay DRM…" | Studio DRM over HLS is Safari-only. Click **Play with Widevine (DASH)**. Synced channels switch to Widevine automatically once they're known to be DRM. |
| DRM channel stuck on "waiting for license" | Check the DRM & keys tab and Log for a license error; make sure the page is on HTTPS. |
| Key status `output-restricted` | HDCP/output protection: external monitor, screen capture or a VM. |
| Sync shows fewer channels than Uplynk | Fixed in 3.1.1 (40-per-page limit). Upgrade and sync again. |
| Sync `401` / scope error | See [[Uplynk Accounts and Channel Sync]]. |
| Latency far higher than drift explains | The Preplay session may be old; press **Load** for a fresh one ([[Latency and Drift]]). |
| `/player` says "Player not built" | The frontend wasn't built. The Docker image builds it; locally run `npm --prefix frontend ci && npm --prefix frontend run build`. |
| Header shows a commit hash instead of `vX.Y.Z` | That commit isn't tagged; the tag deploy after a release fixes it. |
| hls.js logs `bufferSeekOverHole` | Recoverable housekeeping; logged as a notice, not an error. |

Still stuck? `playerEngine` in the browser console gives you the live engine for inspection.
