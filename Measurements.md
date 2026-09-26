# Measurements

What PikPak was measured to do, with dates. Code may change around a **Fact**; the fact itself stands until measured again. The probes that produced most of these are in `src/jvmTest` and are opt-in; see [[Development]].

## Connection limits

**Fact.** One signed link accepts **8** concurrent connections and answers the ninth with 503, the excess matching n − 8 exactly. Two different links get 8 each, so the cap is per link or per edge host, not per client. Measured 2026-09-02 and again 2026-09-10.

**Fact.** A second, wider limit applies per **account**, not per host.

- 2026-09-10, a 54-file pack over 12 edge hosts: 16 concurrent connections admitted with no refusal; 32, 64 and 96 requested all settled at exactly 20 admitted. The excess was refused two ways — 503, and a TLS handshake dropped before any status line. Caveat: an earlier run without cooldown between rungs saw 16 refused, because the CDN keeps counting a connection for a while after the client drops it; with 45 s between rungs 16 passed cleanly.
- 2026-09-26, 720P transcodes of 12 files: 8 and 16 requested were all admitted; 24, 32 and 40 requested got 11, 13 and 9, the rest answered 503. Past the limit, asking for more got *fewer* — overshooting costs connections rather than merely wasting requests.

Hence `DEFAULT_ACCOUNT_CONNECTION_BUDGET = 16`: the largest round number under the ceiling, and it splits into playback holding 8 on one file while something else holds 8 on another. The per-link cap already stops one file from taking more than half; priority decides the rest.

## Throughput

**Fact.** Per-connection throughput is bounded by the round trip, not by a server-side rate limit. An Amsterdam host that itself reaches 100 Mbit/s delivered 200 KB/s per connection to a client in China, while a Hong Kong line saturated on one connection — same account, same files. Two independent readings land near a 64 KB window (320 KB/s × 200 ms, 200 KB/s × 250 ms): the no-window-scaling ceiling.

Consequences:

- More connections is the only lever. Larger requests do not help, since the window is the limit; the block size is chosen for latency and memory, not throughput.
- The connection count is **not adaptive**. An earlier draft derived it from the round trip, estimated from the first read's time to first byte — the least reliable sample there is (TLS handshake, cold edge) — and estimating low on a bad link is exactly the failure the fan-out exists to prevent.

**Fact.** On a deliberately throttled link (2026-09-11), alternating one connection against eight on the same file, three rounds: ×4.7, ×4.7, ×5.7 — mean 0.27 MB/s against 1.34 MB/s. A 2 MiB download: 7077 ms against 2228 ms, ×3.2, lower because 2 MiB is too short to amortise the detail lookup and the TLS handshake. Playback on that link: first byte of a cold open 4.18 s, steady state 2.35 MB/s, a seek to mid-file 2.79 s. Alternating matters: single-connection samples on that link ranged 0.18 to 0.95 MB/s within one run.

**Fact.** On a fast route (2026-09-26, through a proxy): one file over 8 connections 6.77 MB/s; the account's total stayed at 6.1–6.8 MB/s however many files shared it — the line, not PikPak, was the limit.

## Edge hosts

**Fact, 2026-09-26.** Each link is signed for an edge host picked anew per mint (`dl-z01a-00xx`, `dl-a10b-xxxx`). A healthy host answers response headers in **300–500 ms**, cold ranges no slower than warm, with eight requests in flight. A host that stops answering does so for every request — a minute later the socket times out — and one that cuts transfers short does it again on retry. The first-response deadline of 2 s is four times the healthy worst case.

## Latency of API calls

- A file detail (`getFile`): about 180 ms. A rebuild from the gcid (create, then detail): about 380 ms.
- `resolveMagnet`: 150–314 ms; learning that PikPak does not know a magnet: 146 ms.
- `instantCreate`: about 200 ms.
- Magnet in, first CDN byte out: 1.0–1.2 s. An offline download of content PikPak already holds: 5–10 s.

## Listing lag

**Fact, 2026-09-27.** A folder listing trails the mutation that changed it. A restored folder took 0.8 s to be listed again; a trash, a move, a rename, a create or a delete showed after 0.1–0.4 s. A listing read immediately after the call can still show the old state, and the live tests poll for it.

## Background requests and playback

**Fact.** On a saturated 50 Mbit/s line across eight connections, background requests of 1 MiB made playback wait up to three seconds for a slot; 512 KiB requests brought the worst wait under one. Priority cannot take back a slot, so request size is what bounds the wait — hence single blocks for a throttled background file.

## Open: the cold open

4.18 s to first byte on the throttled link against a 2.35 MB/s steady state, and 2.79 s for a seek. Roughly one detail round trip, a TLS handshake, then 256 KiB at single-connection speed. In descending order of what they are worth:

- **Warming the link at the call site** (`handle.prewarm()`, or a link passed in from a detail already fetched) removes the detail round trip — the largest part, and it needs no code in the SDK.
- **A smaller first block.** Not expressible as "make the first block small": a slot is `offset / blockSize` and the cache is keyed on it. What would work is a smaller block with more blocks per fetch once settled — a fetch already spans contiguous blocks in one request, so 64 KiB × 4 is the same request as 256 KiB × 1 while a cold 64 KiB is four times quicker to first byte. It costs four times the slots, and the cache's headroom check has to use the new maximum.
- **The rest of that seek.** A seek needs no detail lookup and should reuse a connection, so the arithmetic above explains about a second of it. Nobody has instrumented the gap; do that before touching the block size.
