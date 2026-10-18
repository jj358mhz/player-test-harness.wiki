# Channels Dashboard

The home page lists every active channel, grouped by Uplynk account.

## Finding channels
- **Filter** box: matches name, channel ID, external ID and slicer ID.
- **Account chips** under the title jump to an account (opening it if collapsed) and highlight the account you're scrolled to.
- **Collapse all / Expand all**, or click an account heading. Collapsed accounts are remembered in your browser.
- **☆ / ★** pins a channel to the top of its account.

## Each channel tile
- Thumbnail, name (wraps to two lines; hover for the full name), and full-width **ID / Ext / Slicer** rows (hover for the full value).
- **▶ Play HLS** opens the player on that channel.
- **Copy HLS / Copy DASH** sign a URL and copy it. If Uplynk refuses it (e.g. `Non dash asset`), the button shows `Copied ⚠` and a banner gives the reason.
- **Advanced…** opens the Sign URL page for that channel (Preplay, DRM, extra params, token lifetime), with **← Back to channels**.

## Working with many channels
Tick channels (or **Select all** on an account — it only selects what the filter shows). A bar appears at the bottom:

| Action | What it does |
|---|---|
| **Check HLS & DASH** | Signs both formats for each channel, three at a time, and marks each tile `HLS ✓/✗ DASH ✓/✗` with Uplynk's reason. A banner sums up the failures. A quick health check for a whole account. |
| **Copy HLS URLs / Copy DASH URLs** | Signed URLs for every selected channel, each under a `# channel name` line |
| **Pin / Unpin** | For all selected channels |
