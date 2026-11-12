# Playback

Reading a PikPak file at any offset, fast enough for a player, over links that expire, file objects that vanish, cold archives that wake on demand, and edge hosts that stall or throttle.

## The stack

```
TransferDemand + ReadTicket / PikPakStreamReader   consumer intent, epoch, per-range byte cursor  (one demand per session; one ticket per range)
                        │
PikPakFileCache (BlockCache)                       256 KiB blocks, 5 ByteClaim kinds, striping, store  (one per file)
                        │
PikPakFileHandle                                   gcid identity, candidate links, rebuilds, leases    (one per file)
                        │
RangeReader + SignedUrlGates + HostHealth          16/8/8 gates, warm/cold deadlines, ETA switchover   (replaced on expiry)
                        │
streamRangeFromUrl                                 one HTTP/1.1 206 range request on the CDN client
```

Everything above `RangeReader` talks to the layer below through `RangeSource`: one remote file, readable at any offset, with a priority on each read.

```kotlin
interface RangeSource {
    suspend fun <T> read(start: Long, length: Long, priority: Int = 0, block: suspend (ByteReadChannel) -> T): T
    suspend fun readBytes(start: Long, length: Long, priority: Int = 0): ByteArray   // short at EOF, like a file read
}
```

The file cache and `downloadTo` take a `RangeSource` rather than a `RangeReader` because a handle retires its reader — on expiry and on rebuild — and anything holding an old instance would keep reading through a link the handle has already replaced.

## Quick use

For a sequential single-cursor consumer:

```kotlin
val handle = client.fileHandle(detail, mediaId = null)       // or PikPakFileHandle(client, gcid, size, name, initialFileId = id)
val cache = handle.openCache()                                // one per file
cache.openStream().use { stream ->
    stream.seekTo(position)
    val n = stream.read(buffer, 0, buffer.size)               // returns arrived prefix > 0 immediately; -1 at EOF
}
cache.close()
handle.close()
```

For a media player behind a loopback HTTP proxy (serving overlapping `Range` requests, container index jumps, and seeks under one session budget):

```kotlin
val demand = client.openTransferDemand(
    ConsumerIntent(
        epoch = 0L,
        service = ServiceIntent.WAITING,
        bufferBudget = BufferBudget(
            targetBuffer = 20.seconds,
            maxReadAheadBytes = 32L * 1024 * 1024,
            waitingReadAheadBytes = 10L * 256 * 1024,         // 2.5 MiB parallel startup/seek burst
        ),
    ),
)

// Per incoming HTTP Range request [startOffset, endExclusive):
val ticket = cache.beginRead(demand, startOffset, endExclusive)
try {
    while (true) {
        val n = ticket.readSome(buffer)
        if (n < 0) break
        socket.writeFully(buffer, 0, n)
    }
    ticket.endRead(ReadEndReason.RangeCompleted)
} catch (_: ClientDisconnectedException) {
    ticket.endRead(ReadEndReason.ConsumerClosed)
}
```

`read` / `readSome` and `seekTo` suspend. `endRead` and `close` do not, so a player or proxy can release a ticket or close its session from any lifecycle callback without a coroutine, and closing from another thread immediately wakes any parked read.

## Demand ownership and read tickets

Media players routinely open two or three overlapping HTTP `Range` connections for one playback session — reading `ftyp`, jumping to a trailing `moov` or Matroska `Cues`, and opening a post-seek connection before closing the pre-seek socket. Coupling look-ahead or urgency to individual sockets either multiplied speculative memory per connection or made overlapping reads cancel each other's cursor.

`TransferDemand` (`client.openTransferDemand(...)`) separates **who owns the session's budget and importance** from **which byte ranges are currently open**:

- **`ConsumerIntent(epoch, service, bufferBudget, playbackSample)`** is published atomically via `submitIntent` or `updateIntent`:
  - `ServiceIntent`: `WAITING` (`100`, startup, seek or stall), `PLAYING` (`50`, steady playback), `PREFETCH` (`8`, off-screen next-item warming), `PAUSED` (`1`, paused or suspended; withdraws speculation).
  - `BufferBudget(targetBuffer, maxReadAheadBytes, waitingReadAheadBytes)`: bounds speculative look-ahead across the entire `TransferDemand` regardless of how many `ReadTicket`s are open on it. `BufferBudget.NONE` (`0` bytes) disables look-ahead completely.
  - `epoch`: monotonic generation incremented on seek or player rebind. Advancing `epoch` immediately withdraws prior-epoch `LookAhead` and `FinishInFlight` claims and drops stale `PlaybackBufferSnapshot`s (`sample.generation != intent.epoch`), without closing the `TransferDemand` or killing open `ReadTicket`s.
  - An idle `TransferDemand` with no active `ReadTicket` and no `prefetch` holds **zero** connections and issues **zero** network requests.
- **`ReadTicket`** (`cache.beginRead(owner, startOffset, endExclusive)`) represents one HTTP `Range` or byte read:
  - `readSome` returns arrived sub-block prefix bytes (`> 0`) as soon as TCP chunks land in the head `256 KiB` slot, without waiting for the rest of the block.
  - `endRead(reason: ReadEndReason)` reports the protocol fact that ended the read: `RangeCompleted`, `ConsumerClosed`, `Repositioned`, `Cancelled`, or `SourceFailed`. When `reason.allowsFinishInFlight` is true (`RangeCompleted` or `ConsumerClosed`) and the ticket's single active `256 KiB` block has already buffered `> 0` bytes on an open non-paused owner at the current speculation revision, that one block transitions to `FinishInFlight` (`0` new requests, `0` retries, `0` extension, `0 ms` preemption) rather than discarding nearly complete bytes and poisoning the HTTP/1.1 connection pool.

## RangeReader, SignedUrlGates, and HostHealth

- **One atomic admission ledger (`SignedUrlGates`).** Every CDN range request — cache workers, bare `RangeReader` reads, `sampleCid` probes, and cold-archive wake requests — acquires a permit across three ceilings at once: the account ceiling (`accountConnectionBudget`, `16`), the file ceiling (`connectionBudget`, `8`), and the normalized URL-signature ceiling (`8` per `path?sortedQuery`, lowered dynamically on `503` or `X-Xos-Err-Desc` concurrency pressure and restored by `1` on clean completions).
  - **Live priority and preemption.** Waiters track live `TransferDemand.priorityFlow` while queued. Among contenders, higher priority wins; at `>= 50`, files take fair foreground turns; ties go to older `RequestOrder`. When a ceiling is full, a challenger in a strictly higher service tier (`>= 100` over `< 100`, or `50..99` over `1..49`) preempts the lowest-priority newest active request (`TransferPreempted`), keeping all prefix bytes already delivered and recording zero route penalty.
  - **Single-block execution quantum (`inBlockQuantum`).** An active single-block `Required` or `Continuation` request cannot be preempted by another request in the *same* tier (`100` vs `100`, `50` vs `50`), preventing two concurrent readers on one file from cancelling each other every `16 KiB` mid-block.
- **Expiry and size validation.** `401`/`403` refreshes the URL once across concurrent callers (`UrlRequest.Expired`). Every `206 Partial Content` validates `Content-Range` offsets and total representation size; if an `is_origin` link reports a total length that disagrees with the expected original `size` (`UrlRequest.SizeMismatch`), the handle switches cleanly to another candidate link.
- **503 and concurrency headers** (`PikPakException.isConcurrencyRestriction`) wait with bounded backoff (up to 30 times) as backpressure rather than counting as transport failures.
- **Truncated bodies** resume seamlessly from `start + delivered`; the caller's `ByteReadChannel` sees a single contiguous byte stream.
- **Cold-archive reactivation (`FileReactivationCoordinator`).** When an archived original file answers with cold-storage headers (`X-Xos-Storage-Class`) or an empty-body disconnect, one leader per `PikPakFileHandle` sends a non-Range wake `GET` and polls `1`-byte ranges (10 s → 60 s intervals, up to `reactivationTimeout = 5.minutes`) while followers await the same wakeup and `handle.isReactivating` / `cache.isReactivating` emits `true`. Neither transport retry counts nor `HostHealth` penalties are spent while waking cold storage.
- **Separate warm vs cold header deadlines.** OkHttp's `CdnConnectionListener` reports via `ReadTelemetry.connectionFlow` whether a socket was reused from the pool (`connectionReused = true`) or dialed fresh (`false`). `HostHealth` tracks warm pooled header waits (`cleanLatencies`) separately from cold TCP+TLS handshakes (`coldLatencies` and per-host `hostColdFirstByteLatencies`):
  - Standard `firstResponseDeadline` is `2 × P90` of recent waits (`2 s`..`15 s`, `5 s` before 8 samples), extended by `2 × coldLatencies P90` (at least `5 s`, at most `15 s`) whenever pooled sockets exist on the account and the target URL has no warm idle socket.
  - `RangeReader`'s reactive `deadline` coroutine wakes on live priority and `connectionFlow` updates to apply `urgentFirstResponseDeadline`: on a proven reused socket (`connectionReused == true`) at `>= 50`, `3 × cleanLatencies P90` (`1.0 s` floor); on a cold handshake at `>= 100`, `3 × coldLatencies P90` (`1.2 s` floor) once at least 4 cold samples exist — so high-RTT trans-Pacific routes (`1.5–2.2 s` cold TLS, `0.4 s` pooled RTT; [[Measurements]]) never suffer false warm-P90 cutoffs during cold startup.
- **Zero-byte body watchdog.** Once headers arrive, a single reused `bodyWatchdog` coroutine per response watches true zero-byte silence (`bodySilenceDeadline`: `2 s` at `>= 100`, `3 s` at `10..99`, and `3 × cleanLatencies median` up to `15 s` below `10` when median RTT `>= 1 s`), subtracting downstream `sinkWait` so consumer backpressure never looks like a dead socket.
- **ETA-based mid-stream switchover (`RecoveryPolicy`).** Fixed rate floors (`24 KiB/s`) and blind wall-clock `ByteDeadline`s are gone. At safe chunk boundaries (after `writeFully + flush` completes at `forwardedOffset` toward a finite urgent `recoveryGoalEndOffset`), `RangeReader` evaluates `RecoveryPolicy.evaluateSameOffsetSwitchover`:
  - Compares `T_keep = remaining / R_a` (using net short-window body rate `R_a` over `max(250 ms, min(cleanTtfbMs, 1000 ms))`) against `T_replace = 50 ms + queueWait + L_b + remaining / R_b` on `HostHealth.bestReplacementCandidate`.
  - When the candidate host has no idle warm socket (`!isWarm(candUrl)`), `L_b` floors at `hostColdFirstByteLatencies` / `coldLatencies` P75 so cold TLS handshake cost is priced honestly.
  - Fires `OptimizedReplacement` at most once per goal revision only after **2 consecutive qualifying observations** where `T_keep - T_replace >= max(500 ms, 0.25 × T_keep)`, handing its active `SignedUrlGates` slot directly to the replacement request via `ReplacementPermitHandoff`.
- **Host steering and `dl-a10b` exclusion** (`steerEdgeHosts = true` by default). Within steerable edge clusters (`dl-z01a-*`), `HostHealth` routes around silent, mid-body stalled (`stalls` / 2-minute `suspects` grace for previously fast hosts), refused, or known-congested primary labels toward proven clean siblings in the same `<family>.<root>|<pool>`. Sharded `dl-a10b-*` storage hosts (`1500+` nodes) are never sibling-steered ([[Original Link Pools]], [[Measurements]]). Clean Pooled RTT shifts (`> 2.5×` or `< 0.4×` and `>= 250 ms` across 3 samples) advance the route `epoch` and clear stale host rates when a user switches networks or proxy exits.

Every HTTP attempt can be observed via `onRangeAttempt` (`RangeAttempt`), carrying `start`, `requested`, `delivered`, `timeToHeaders`, `timeToFirstByte`, `duration`, `sinkWait`, `networkDuration`, `bytesPerSecondAfterFirstByte`, `timeline`, `host`, `outcome` (`Complete`, `Expired`, `Throttled`, `Rejected`, `Failed`, `Cancelled`), and `endReason` (`Withdrawn`, `Preempted`, `BoundaryStop`, `OptimizedReplacement`, `HeaderTimeout`, `BodyStall`, `Truncated`, `HttpStatus`, `TransportError`). Non-fault stops (`Withdrawn`, `Preempted`, `BoundaryStop`, `OptimizedReplacement`) feed clean post-TTFB body rates into `HostHealth` without marking the host bad.

## PikPakFileHandle: the file, not the file object

PikPak stores content by hash. The handle holds the **gcid** as the file's identity and treats the file id as a cache of it:

- **Proactive renewal and expiry** (`DEFAULT_REFRESH_MARGIN = 10.minutes`, matching the official client) → re-read the detail and take a fresh link (`~180 ms` with `FILE_USAGE_FETCH`, `1.9–3.6 s` when minting full `medias`).
- **Rejection or 404** → create a fresh file object from `gcid` (`instantCreate`, falling back to root `""` if `parentId` vanished) and continue (`~380 ms`).
- **Candidate links and fast transcode hosts.** `client.fileHandle(detail, mediaId)` extracts all usable links for the chosen representation, placing host-rewritten `dl-z01a-*` URLs on the detail's fast `octet-stream` nodes (`0041..0050`) ahead of congested transcode nodes (`0026/0027/0051..0055/0063..0064`) while preserving the server-issued URL as fallback.
- **Automatic `streamSize` capture.** Transcodes do not carry exact byte lengths in `FileDetail`. In addition to `streamSize()`'s 1-byte probe, the client's CDN interceptor captures `Content-Range: bytes X-Y/TOTAL` on the very first `206 Partial Content` response and records `knownStreamSize(gcid, mediaId)` automatically.
- **`contentKey`** names what the handle reads (`<GCID>/origin` or `<GCID>/<mediaId>`), surviving link refreshes and file-object rebuilds.

### Leases

A signed link outlives the file object that minted it, permanent deletion included ([[Magnets and Instant Create]]), so content can be read with no object left in the drive:

```kotlin
val detail = client.leaseDetail(resolvedFile, parentId = leaseFolder)     // create, read the detail, delete in the background
val handle = client.fileHandle(detail, leased = true)                      // rebuilds are leased too
```

- When `client.autoLeaseBudget` is `true` (the default), the first `getQuota()` call with a positive storage limit automatically initialises `client.leaseBudget` to **90 %** of remaining storage unless the caller already set one explicitly.
- `LeaseBudget` bounds the storage leased objects occupy simultaneously: later leases wait in FIFO order for earlier deletes rather than failing on a small account; a single file larger than the whole budget still proceeds alone.
- `PikPakClient` deduplicates lease deletes (`claimLeaseDelete`), and a leased handle clears `fileId` once deleted so a future rebuild goes straight to `instantCreate` without paying a guaranteed 404 first.

## The file cache (`PikPakFileCache`)

`PikPakFileCache` holds the bytes of one file for everything reading it: fixed `256 KiB` blocks keyed by slot index, LRU-evicted outside active owners' protected windows under a `64 MiB` per-cache cap and the client's shared `transportMemoryBudgetBytes` (`64 MiB` default), filled by up to `8` workers (`readAheadConcurrency = 4` default for non-durable striping).

All scheduling inside `BlockCache` is a pure projection (`planLocked()`) over **five explicit `ByteClaim` kinds**:

1. **`Required`**: a caller currently parked inside `readSome` (`ReadWaiter`). Starts new HTTP requests, retries failures (up to 3 cache-level block attempts, each carrying `RangeReader`'s own retries), and sets a finite `recoveryGoalEndOffset` on urgent foreground slots so `RangeReader` can run ETA-based switchover.
2. **`Continuation`**: an open, unended `ReadTicket` between `readSome` calls on its current `256 KiB` slot. Starts **zero** new HTTP requests, performs **zero** retries, and stops cleanly at `(curSlot + 1) * 256 KiB` (`BoundaryStop`) if no further claim exists. This prevents chunked readers (`11–16 KiB` per call) from self-cancelling mid-block while guaranteeing that an open-ended `Range: bytes=0-` probe that stops reading after `11 KiB` downloads at most one `256 KiB` block rather than streaming to EOF.
3. **`LookAhead`**: sequential read-ahead advancing **only** from actual consumer byte reads (never self-rolling as background fetches finish). To keep format probes (`ftyp`, `EBML`, `moov` header checks) strictly single-block, a `ReadLane` keeps `LookAhead` at `0` until sequential reads cross a `256 KiB` block boundary (`crossedBlockBoundary || contiguousBytesRead >= 256 KiB`) — **unless** the caller explicitly sets `BufferBudget.waitingReadAheadBytes > 0` while in `ServiceIntent.WAITING`, which fans out `256 KiB` stripes across that startup/seek burst window immediately so high-RTT connections establish and fetch the first GOP in parallel.
4. **`FinishInFlight`**: up to `4` slots per owner at priority `-1` completing partially buffered single blocks after `RangeCompleted` or `ConsumerClosed`, preemptible in `0 ms` by any real demand.
5. **`StoreRange`**: explicit `prefetch` warms and `DurableBlockStore` `download`s.

Two key scheduling behaviors prevent seek and congestion pathologies:

- **Superseded-epoch ticket isolation.** When a player seeks by opening a new `ReadTicket` at `epoch = N` before closing its old socket from `epoch < N`, `BlockCache` withholds `Required` and `Continuation` claims from the superseded ticket unless its slot already has an answering fetch in flight (`hasDeliveringInFlight`). Orphaned pre-seek connections therefore never issue `prio=5` fetches that steal connection slots during a seek, while an intra-session seek whose current block is already streaming finishes cleanly in one HTTP request.
- **Progressive fair-share striping (`256 KiB → 512 KiB → 1 MiB`).** Congested PikPak edge nodes pass `128–256 KiB` at burst speed and throttle or stall `1–4 MiB` ranges ([[Measurements]]). Non-durable fetches therefore start at `1` block (`256 KiB`, 4 workers in parallel = `1 MiB` window), step to `2` blocks (`512 KiB`) once the urgent head block is cached or in flight, and step to `4` blocks (`1 MiB`) once the near comfort window is ready, dividing contiguous gaps evenly across available workers. Durable downloads can span up to `1 GiB` on fast links while charging `transportMemoryBudgetBytes` only for resident blocks, bounded write queues, and active `64 KiB` pump buffers.

Observability counters on `PikPakFileCache`: `deliveredBytes` (completed block bytes from the CDN), `receivedBytes` (monotonic chunk-level network bytes including in-flight partial blocks), and `wastedBytes` (blocks evicted before any consumer read them).

### Priorities

| Priority | Constant | What asks for it |
| ---: | --- | --- |
| 101 | `INDEX_PRIORITY` | A container index the demuxer needs before any frame: Matroska Cues, trailing MP4 `moov` |
| 100 | `BLOCKING_PRIORITY` | `ServiceIntent.WAITING`: first frame, seek recovery, or buffer underrun |
| 50 | `STREAMING_PRIORITY` | `ServiceIntent.PLAYING`: steady active playback head |
| 12 | `MICRO_PROBE_PRIORITY` | Direct range reads `<= 64 KiB` (such as `sampleCid`) with no explicit priority |
| 10 | `READ_AHEAD_PRIORITY` | Foreground near look-ahead |
| 8 | `WARM_PRIORITY` | `ServiceIntent.PREFETCH`: foreground next-item preparation |
| 6 | `FAR_READ_AHEAD_PRIORITY` | Foreground far look-ahead once the near comfort window is continuously cached |
| 5 | `BACKGROUND_BLOCKING_PRIORITY` | Blocking read on a `BACKGROUND` stream or superseded-epoch fallback |
| 1 | `BACKGROUND_READ_AHEAD_PRIORITY` | `ServiceIntent.PAUSED`, background look-ahead, and durable downloads |
| -1 | *(internal `FinishInFlight`)* | Idle completion of an already-started single block after `RangeCompleted` / `ConsumerClosed` |

### Prefetching

```kotlin
val job = cache.prefetch(listOf(0L until headBytes), owner = clipDemand)     // tracks owner's live priority & close()
val tail = cache.prefetch(listOf(size - 512 * 1024 until size), StreamRole.FOREGROUND, PikPakStreamReader.INDEX_PRIORITY)
job.await()      // completes when cached; fails if a block exhausts retries
job.cancel()     // withdraws the claim; fetches nothing else claims are cancelled in 0 ms
```

A prefetch claims byte ranges without a cursor position, so seeks do not cancel it. Binding a prefetch to a `TransferDemand` (`cache.prefetch(ranges, owner = demand)`) makes its blocks promote or demote instantaneously if that item becomes the active screen (`WAITING`) or is swiped past (`close()`). Urgent foreground prefetches (`priority >= BLOCKING_PRIORITY`) use the cache's full worker concurrency so multi-slot clip heads stripe in parallel rather than queuing two blocks at a time.

### Keeping blocks on disk (`BlockStore`) and downloading through the cache (`DurableBlockStore`)

```kotlin
interface BlockStore {
    suspend fun read(file: String, offset: Long, length: Int): ByteArray?
    suspend fun write(file: String, offset: Long, bytes: ByteArray)
}

interface DurableBlockStore : BlockStore {
    suspend fun missing(file: String, ranges: List<LongRange>): List<LongRange>
}

val cache = handle.openCache(blockStore = myDurableStore)
cache.download(listOf(0L until head, size - tail until size, head until size - tail)).await()
```

- **Opportunistic `BlockStore`:** asked before the network and offered completed blocks through a bounded 16-block drop-on-full queue so a slow disk never stalls playback or grows memory.
- **`DurableBlockStore` (`cache.download`):** shares live blocks with active playback streams so a watched episode is never downloaded twice. `missing` is queried once per call; completed `256 KiB` blocks stream into a bounded async persistence pipeline with backpressure if disk writes fall behind, tracking arbitrarily large files (`100+ GiB`) via compact intervals and completion bitmaps. While any foreground owner on the account is active, background downloads yield to at most `2` workers and truncate multi-block fetches at the next `256 KiB` boundary.

## Transcoded variants

A video exists as the uploaded original and, once PikPak has transcoded it, as MPEG-TS variants at `1080P`, `720P` and `480P` (`250`-frame GOPs, `PAT/PMT` repeated every `~7.6 KiB`, `188`-byte packet alignment).

```kotlin
val v = detail.resolveVariant(VariantPreference.Resolution("720P"))   // falls back to the original
val handle = client.fileHandle(detail, mediaId = v.mediaId)
handle.variants()                                                     // what PikPak holds for this content
```

`resolveVariant` is the only place a missing or still-transcoding variant falls back to the original. After that the choice is locked by `mediaId`: refreshing never switches variants under committed byte offsets. Persist `gcid`, `mediaId`, and `knownStreamSize` (once learned) rather than `fileId`.

## Standalone downloads (`downloadTo`) and `BandwidthLimiter`

```kotlin
val limiter = BandwidthLimiter(bytesPerSecond = 2L * 1024 * 1024)
client.fileHandle(detail).use { it.downloadTo(dest, totalSize = detail.sizeBytes, limiter = limiter) }
```

`downloadTo` fetches over `concurrency` connections (`4` by default) and appends strictly in order so the file on disk is always a valid prefix and its byte length is its resume offset; it shares no blocks with `PikPakFileCache`. `PikPakClient.downloadLimiter` (`client.downloadBytesPerSecond`) paces cache `download()` workers before network I/O and can also be passed to `downloadTo` so all downloads share one live ceiling without throttling active playback reads.

## A bare RangeReader

```kotlin
val reader = client.rangeReader(fileId, mediaId = null)     // refreshes through getFile(fileId)
reader.readBytes(0, 64 * 1024)
```

For short-lived reads by file id. It does not survive the file id dying; `PikPakFileHandle` does.
