# Player Test Harness

An engineering tool for **triaging Uplynk playback** and measuring live latency. It runs as a small self-hosted web app:

- keeps your **Uplynk workspaces** (API keys encrypted at rest) and syncs their **live channels**;
- **signs playback URLs on the server** (HLS and DASH, Preplay v2 for DRM) — keys never reach the browser;
- plays them in a **monitoring player** (hls.js or Shaka Player, any version) that shows latency, live-edge drift, rays, DRM license and key status, SCTE-35, captions, requests and more.

It's built for one engineer on a LAN or VPN, not for public viewing.

## Start here
| If you want to… | Read |
|---|---|
| Set it up and play your first channel | [[Getting Started]] |
| Understand the player screen | [[Using the Player]] |
| Make sense of latency vs drift | [[Latency and Drift]] |
| Play a Studio DRM channel | [[DRM Playback]] |
| Know what works in which browser | [[Browser Compatibility]] |
| Learn Uplynk's naming (rays, segments, ad periods) | [[Uplynk Conventions]] |
| Fix something that isn't working | [[Troubleshooting]] |
| Run or deploy your own copy | [[Deployment]] · [[Development]] |

## Versions
Releases follow semantic versioning; see the [releases page](https://github.com/jj358mhz/player-test-harness/releases) and `CHANGELOG.md`. The running version is shown next to the title in the app header.
