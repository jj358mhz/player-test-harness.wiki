# Latency and Drift

Three numbers, measured once a second **at the playhead** (what's on screen, not what was just downloaded):

| Measure | What it is |
|---|---|
| **Encoder wallclock** | The encoder's time carried in the segments. **DASH** (Shaka, dash.js, v3.16.0+): Uplynk's `com.uplynk.asset.metadata` emsg carries the same ID3 as HLS, so the same `wallclock: 1` rule applies; a `prft` box in the segments would also work, but Uplynk doesn't write one (the Metadata tab's **prft** row says so). **HLS**: the timestamp in each segment's ID3 `TXXX` frame, carried forward to the frame on screen: `now − (wallclock + (currentTime − sample time))`. Needs `wallclock: 1` in the slicer's config; many slicers don't have it. The Latency tab's ID3 row says which case you're in: *no ID3 in the stream yet*, or *ID3 has no wallclock* (the slicer setting is off), and the Metadata tab counts ID3 frames by kind. For slicers in csl-slicer-console (with `CSL_API_TOKEN` set) the row says outright when the slicer has it off. |
| **Program date-time (PDT)** | The playhead's wall-clock time from `#EXT-X-PROGRAM-DATE-TIME` (HLS) or the MPD's availability timeline (DASH, plus the measured offset, below), compared with now. |
| **Live-edge drift** | Playhead to the live edge of the playlist or MPD. |

The headline **Latency** uses the encoder wallclock (ID3 or prft) when the stream has it, otherwise PDT.

On a slicer with `wallclock: 1` the encoder wallclock reads about one slice (≈ 4 s) more than the `pdts=latency` program date, on HLS and DASH alike: Uplynk stamps the two at different points of a slice (most likely capture start vs slice complete). It isn't a player error; the wallclock is the closer to glass-to-glass. Wall-clock latency is only measured on live streams (a VOD's dates can be years old).

## Which clock
A program date is only as good as the clock behind it, and Uplynk's defaults aren't the encoder's. The **Clock** table in the Latency tab says which one you're looking at.

| Label | When | What it means |
|---|---|---|
| **Encoder clock** | HLS from a synced channel (signed with `pdts=latency`), or a pasted URL that has it | Real latency. |
| **Session clock** | Pasted HLS without `pdts=latency` | Uplynk's default: each session stamps its first slice with the time the session started. Reads ~5 s low, and drifts if the session idles (see below). |
| **MPD clock + offset** | DASH from a synced channel | The MPD's clock puts its newest segment at about now, whatever the real delay. The server measures how far it runs ahead when it signs (matching a slice against `pdts=latency` HLS) and the player adds it. |
| **MPD clock** | Pasted DASH | Uncorrected: reads ~30 s low with the default delay. |

### Typical numbers (default delay, one channel)
- **hls.js ~65 s.** Uplynk serves live 60 s behind by default, and the master's `#EXT-X-START:TIME-OFFSET=0` asks players to start at the oldest segment, a whole window (~33 s) behind the newest.
- **dash.js / Shaka ~45–50 s.** The newest segment is ~32 s old; the engine plays `suggestedPresentationDelay` (12.3 s) plus buffer behind it.
- With `delay=20`: ~28 s (hls.js) and ~21 s (DASH).

The newest slice is the same for HLS and DASH; the difference is where each engine starts.

### Delay
**Delay** in the load bar signs Uplynk's `delay=` (seconds behind live; **Default** is the channel's latency profile, 60 s unless set). Synced channels only; it's kept in deep links as `delay=`.

## Bands
Awesome < 10 s · Good 10–19 · Average 19–25 · Above avg 25–40 · Yuk > 40.

## Reading the timeline
Latency ≈ *how late the stream is at the live edge* + *drift*.

- **Latency and drift rise together** → the player is falling behind the edge (a stall, a background tab, slow downloads). Use **Jump to live**, or turn on **Auto-sync** (jumps when drift passes your limit, at most every 10 s). The player can also jump when you return to the tab.
- **Latency rises, drift stays flat** → the stream itself is arriving later (encoder, packaging or CDN).

## Older sessions
Uplynk's default program dates belong to the session, and a session nothing polls seems to pause: when it's polled again it starts behind and catches up at ~2.5× speed (one reopened session read 55–70 s, then settled at its usual 28–30 s). On the session clock that shows up as latency far from reality, such as an old report of ~835 s on a 25-minute-old Preplay session. Synced channels now use the encoder clock, which isn't affected; pressing **Load** always creates a fresh session anyway. The **Session** row in the Clock table shows when the current one was loaded.

## Compared with the original player
The original single-file player subtracted timestamps when segments **downloaded**, which ignored the buffer and read higher by roughly its length. Expect lower, steadier numbers now.
