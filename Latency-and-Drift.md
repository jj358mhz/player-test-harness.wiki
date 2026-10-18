# Latency and Drift

Three numbers, measured once a second **at the playhead** (what's on screen, not what was just downloaded):

| Measure | What it is |
|---|---|
| **ID3 wallclock** | The encoder's timestamp in each segment's ID3 `TXXX` frame, carried forward to the frame on screen: `now − (wallclock + (currentTime − sample time))`. Needs `wallclock` enabled on the slicer. |
| **Program date-time (PDT)** | The playhead's wall-clock time from `#EXT-X-PROGRAM-DATE-TIME` (HLS) or the MPD's availability timeline (DASH), compared with now. |
| **Live-edge drift** | Playhead to the live edge of the playlist or MPD. |

The headline **Latency** uses ID3 when the stream has it, otherwise PDT. Wall-clock latency is only measured on live streams (a VOD's dates can be years old).

## Bands
Awesome < 10 s · Good 10–19 · Average 19–25 · Above avg 25–40 · Yuk > 40.

## Reading the timeline
Latency ≈ *how late the stream is at the live edge* + *drift*.

- **Latency and drift rise together** → the player is falling behind the edge (a stall, a background tab, slow downloads). Use **Jump to live**, or turn on **Auto-sync** (jumps when drift passes your limit, at most every 10 s). The player can also jump when you return to the tab.
- **Latency rises, drift stays flat** → the stream itself is arriving later (encoder, packaging or CDN).

## Older Preplay sessions
A DASH Preplay session created long ago can sit far behind real time even at its own live edge (one test read ~835 s latency with ~1 s drift on a 25-minute-old session, versus ~17 s on a fresh one). Pressing **Load** always creates a fresh session. Tracked in the Phase 4 issue.

## Compared with the original player
The original single-file player subtracted timestamps when segments **downloaded**, which ignored the buffer and read higher by roughly its length. Expect lower, steadier numbers now.
