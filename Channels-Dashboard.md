# Channels Dashboard

The home page lists every active channel, grouped by Uplynk account.

## Finding channels
- **Filter** box: matches name, channel ID, external ID and slicer ID. Type `drm` to list only Studio DRM channels. `/?q=<text>` opens the dashboard already filtered.
- **Account chips** under the title jump to an account (opening it if collapsed) and highlight the account you're scrolled to.
- **Collapse all / Expand all**, or click an account heading. Collapsed accounts are remembered in your browser.
- **☆ / ★** pins a channel to the top of its account.

## Each channel tile
- Thumbnail, name (wraps to two lines; hover for the full name), and full-width **ID / Ext / Slicer** rows (hover for the full value). With `CSL_BASE_URL` set, the slicer is a link to its card in csl-slicer-console.

### From the slicer console
csl-slicer-console (v1.16.0+, with `PLAYER_BASE_URL` set) puts a **▶ Player** link on each slicer card, to `https://player.example.com/channels/by-slicer/<slicer>`:
- One channel uses the slicer → the player opens on it.
- Several → this dashboard, filtered to them.
- None → this dashboard with a note (sync the account first).
- **🔒 DRM** badge under the name for Studio DRM channels; their button reads **▶ Play DRM** and opens the player set to Widevine (DASH) in Chrome. See [[DRM Playback]].
- **▶ Play HLS** opens the player on that channel.
- **Copy HLS / Copy DASH** sign a URL and copy it. If Uplynk refuses it (e.g. `Non dash asset`), the button shows `Copied ⚠` and a banner gives the reason.
- **Advanced…** opens the Sign URL page for that channel (Preplay, DRM, extra params, token lifetime), with **← Back to channels**.

## Working with many channels
Tick channels (or **Select all** on an account — it only selects what the filter shows). A bar appears at the bottom:

| Action | What it does |
|---|---|
| **Check HLS & DASH** | Signs both formats for each channel, three at a time, and marks each tile `HLS ✓/✗ DASH ✓/✗` with Uplynk's reason. A 🔒 DRM pill (and the badge) appears for Studio DRM channels. A banner sums up failures and DRM channels. A quick health check for a whole account. |
| **Copy HLS URLs / Copy DASH URLs** | Signed URLs for every selected channel, each under a `# channel name` line |
| **Pin / Unpin** | For all selected channels |

## How the DRM badge is learned
Whenever the harness signs HLS for a channel (Play, Copy, Check), it fetches the first media playlist and looks at its keys: FairPlay keys mean Studio DRM. A Preplay answer saying DRM is required counts too. The result is saved on the channel, so the badge appears after the first Play or Check. To fill in every channel at once:

```bash
docker exec player-test-harness flask --app app check-encryption [--account LABEL]
```

AES-128 (Uplynk's default encryption) gets no badge; it plays in any browser.
