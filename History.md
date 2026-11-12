# History

What was removed or rewritten, and why. The reasons are the point: each of these is the kind of thing that comes back if nobody remembers why it went.

## 3.0.0: first-party RFC 8628 browser/Google device authorization, passwordless session pinning, warm/cold TTFB separation, and `dl-a10b` shard isolation

Major version bump marking first-class passwordless & browser/Google authentication alongside demand-driven VFS transport refinements (source-compatible for callers using named arguments; JVM callers passing positional constructor arguments to `PikPakClient` recompile against the extended primary constructor).

- **First-party RFC 8628 device authorization (`startDeviceAuthorization`, `pollDeviceAuthorization`, `awaitDeviceAuthorization`).** Mints native first-party `YNxT9w7GMdWvEOKa` (`scope = "user pan offline"`) sessions via `POST /v1/auth/device/code` + `https://mypikpak.com/auth?type=google&init=1&origin=<double-encoded /drive/qr-login>` in the user's system browser + `POST /v1/auth/token` (`grant_type=urn:ietf:params:oauth:grant-type:device_code`), preserving 100 % transfer quota (`this_client_in_connected_apps = false`, `this_client_in_transfer_subquota = false`), full `/drive/v1` access, and standard `refresh_token` rotation with zero localhost callback ports or custom URI schemes.
- **Session-pinned `AuthClientProfile` & `deviceId`, decoupled `loginUsername`, and passwordless `InteractiveLoginRequiredException`.** `Session` persists `profileId`, `deviceId`, and `scope` (extracting JWT `sub` when omitted from the top-level token JSON). `HttpEngine` applies `ActiveAuthContext(profile, deviceId)` atomically across headers and `captcha/init`. `PikPakClient` accepts `passwordSupplier = null`, `loginUsername`, and `explicitDeviceId` so callers can key `SessionStore` by stable canonical IDs (e.g. `pikpak:<sub>`) without leaking internal keys into password login or `captcha/init`, and throws `InteractiveLoginRequiredException` immediately on missing/expired passwordless sessions while keeping stored refresh tokens intact across transient `429`/`5xx`/network errors.
- **Separate warm vs cold first-byte latency distributions in `HostHealth` and `RecoveryPolicy`.** Multi-exit Android measurements on 2026-11-12 showed cold TCP+TLS handshakes taking `1.45–2.18 s` on US Direct and US IEPL routes where warm pooled requests on the same host answered in `403–468 ms`. Mixing both into one distribution pulled the P90 header deadline below the cold TLS handshake time (cutting off healthy parallel fan-out sockets) and made `RecoveryPolicy` underestimate `T_replace` on unpooled siblings by `>1.3 s`. `HostHealth` now tracks warm (`connectionReused == true`) and cold (`connectionReused == false`) TTFB separately per host and globally; `RangeReader`'s header deadline coroutine observes `ReadTelemetry.connectionFlow` (set by OkHttp's `CdnConnectionListener` before `responseHeadersStart`) as well as live `priorityFlow` promotions, and `RecoveryPolicy` floors unpooled candidate `L_b` by cold P75 TTFB while scaling `RangeReader`'s short rate window (`minShortWindowMs`) with observed TTFB.
- **`dl-a10b-*` excluded from cross-host URL rewriting.** Unlike front-end `dl-z01a-*` edge proxies, the `1500+`-node `dl-a10b-*` cold/archive cluster is content-sharded: rewriting a signed link from `dl-a10b-0263` onto sibling `dl-a10b-1356` returned `HTTP 206` with a `0`-byte body (`EOFException`). `HostHealth.isRewritableCluster` and `PikPakFileHandle` now restrict cross-host candidate rewriting to `dl-z01a-*`.
- **Parallel startup/seek fan-out (`BufferBudget.waitingReadAheadBytes`) and urgent warm concurrency.** Interactive players behind a loopback proxy issue one open-ended `GET` (`Range: bytes=offset-`) and block in `WAITING` before crossing a `256 KiB` boundary. `waitingReadAheadBytes` lets the caller declare an immediate parallel stripe window (e.g. `2.5 MiB` = 10 blocks) during `WAITING` without inflating one-shot probe windows, while `BlockCache.warm()` grants urgent (`WAITING`) prefetches full `readAheadConcurrency` (`4` workers) and allows unclaimed `Required` reads to preempt equal-priority speculative `Want` fetches that have not entered an `inBlockQuantum`.
- **Superseded-epoch ticket isolation (`BlockCache.planLocked()` step `2b`).** When a session advances `TransferDemand.intent.epoch` (seek) while an older loopback socket has not closed yet, `planLocked()` withholds `Required` and `Continuation` claims for tickets from `ticket.epoch < currentEpoch` unless their current block is already actively delivering bytes (`hasDeliveringInFlight(slot)`). This prevents a stale socket on an abandoned offset from spawning new network fetches while preserving the intra-session overlap-seek invariant (finishing an almost-delivered block in 1 HTTP request with zero `Withdrawn` churn).

### Discarded authentication designs in 3.0.0 (do not re-introduce)

| Discarded | Why it failed in measurement | What replaced it |
| --- | --- | --- |
| PikPak Public OAuth / Connected Apps (`developer.pikpak.ai`, `/api/v1`, MCP/DCR, PAT) | Capped at **25 % of monthly transfer quota** (`Connected Apps share 25% of your transfer quota`) plus daily download caps, and lacks full `/drive/v1` parity | First-party `YNxT9w7GMdWvEOKa` + RFC 8628 device authorization (`this_client_in_connected_apps = false`) |
| Custom localhost or custom-scheme `redirect_uri` on PikPak's Google OAuth client | Rejected by Google with HTTP `400 redirect_uri_mismatch` (loopback) and `400 invalid_request` (custom scheme); Google allowlists `https://mypikpak.com/auth` only | Official web jump `https://mypikpak.com/auth?type=google&init=1&origin=<double-encoded /drive/qr-login>` + device-code polling |
| Embedded WebView / CEF / automated browser for Google sign-in | Blocked by Google with `403 disallowed_useragent` ("This browser or app may not be secure") | User's system default browser (or Android Custom Tabs) |

## 2.5.0 & 2.5.1: demand-owned VFS streaming, `dl-z01a` shared pools, batch media minting, delta sync, and `ActiveResponseGuard`

Breaking on the streaming consumer surface (`TransferDemand` + `ReadTicket` replace `PikPakStreamReader.urgent`, `reportPlaybackBuffer`, and `setReadAhead`), coordinated with Piko.

- **Four-layer demand ownership (`TransferDemand`, `ConsumerIntent`, `ReadTicket`) and 5-kind VFS `ByteClaim` planner (`BlockCache`).** Replaced over twenty coupled boolean flags across proxy, stream cursor, cache, and scheduler with immutable `ConsumerIntent(epoch, service, bufferBudget, playbackSample)` snapshots on `TransferDemand` and explicit `ReadTicket` lifecycles (`beginRead`, `readSome`, `endRead(ReadEndReason)`). `BlockCache.planLocked()` derives five orthogonal claims (`Required`, `Continuation`, `LookAhead`, `FinishInFlight`, `StoreRange`):
  - `Continuation` holds single-block ownership across `11–16 KiB` `readSome` chunk intervals (`0` new requests, `0` retries, hard stop at `(curSlot + 1) * 256 KiB`), eliminating self-inflicted `Withdrawn` cancellation loops while guaranteeing that a probe reading `11 KiB` of `Range: bytes=0-` stops cleanly at `256 KiB`.
  - `LookAhead` advances strictly with real consumer reads (never self-rolling on background fetch completion) and opens progressive fair-share stripes (`256 KiB -> 512 KiB -> 1 MiB`, capped at `4` blocks for non-durable reads) once a `ReadLane` crosses a `256 KiB` block boundary or declares `waitingReadAheadBytes`.
  - `inBlockQuantum` protects an actively delivering block from equal-priority sibling reader ping-pong until the next `256 KiB` boundary, while higher-priority foreground demands preempt speculative or background work in `0 ms` with identical rules in `BlockCache` and `SignedUrlGates`.
- **Safe-point ETA switchover (`RecoveryPolicy`) and one-shot permit handoff (`SignedUrlGates`).** Removed fixed wall-clock `ByteDeadline` / `DemandDeadline` and fixed `24 KiB/s` drip-kill rules, which repeatedly murdered healthy high-RTT streams with `18 KiB` remaining. `RecoveryPolicy` compares `T_keep = (G - F) / R_a` against `T_replace = C + Q_b + L_b + (G - F) / R_b` at downstream flush safe points (`F`), requiring `>= max(500 ms, 0.25 * T_keep)` advantage across two consecutive checks before triggering `OptimizedReplacement` and handing the `SignedUrlGates` permit directly to the replacement attempt.
- **Shared `dl-z01a-*` host pools (`originMediaLink`), fast transcode host rewriting, and `RangeAttempt.EndReason` evidence hygiene.** `FileDetail.originMediaLink` surfaces `medias[category=original]` (`55 MiB/s` link token quota vs `5 MiB/s` on `octetStream`). `HostHealth` merges `dl-z01a-*` download, original-media, and transcode hosts per `<family>.<root>|<pool>`, and `PikPakFileHandle` places transcode URLs rewritten onto healthy `octet-stream` hosts (`dl-z01a-0041..0050`) ahead of congested default media nodes (`0026`, `0027`, `0053`, `0054`). `Complete`, `Withdrawn`, `Preempted`, `BoundaryStop`, and `OptimizedReplacement` record zero failure penalty in `HostHealth`.
- **OkHttp `ActiveResponseGuard` and Ktor body cancellation hygiene.** OkHttp's JVM/Android engine leaked live `okhttp3.Response` sockets when coroutines cancelled mid-body (`connection released` warnings and dead pooled connections). `CdnClient.jvmAndroid.kt` installs `ActiveResponseGuard` to close the underlying `Response` in `finally` on every exit path.
- **Delta sync (`consumeFileChanges`), 500-ID task-awaited batches, `batchGetFileDetails`, `FILE_USAGE_FETCH` isolation, and `AccountState` flows.** Added `consumeFileChanges` (`FileSyncCheckpoint` over `db_modify_time`), `batchGetFiles` and `batchGetFileDetails(ids, usage = "PLAY")` (`~130 ms/video` for 100 videos vs `2–3.6 s` per single `getFile`), `FILE_USAGE_FETCH` cache isolation (`FETCH` omits `medias`), 500-ID batch mutations that await server tasks by default (`submitFileBatch` / `awaitTasks`), `AccountState` optimistic `StateFlow` projections + `autoLeaseBudget`, `ConcurrencyMode`, `fetchHighAvailabilityConfig` / `probeGateway204`, and `normalizeOssEndpoint` for dead `upload-*.pikpakdrive.com` upload hosts.

### Discarded designs in 2.5.x (do not re-introduce)

| Discarded / Removed | Why it failed in measurement | What replaced it |
| --- | --- | --- |
| `PikPakStreamReader.urgent`, `reportPlaybackBuffer`, `setReadAhead` | Scattered mutable flags across proxy, stream, and cache raced on seeks and caused connection storms on probe hits | Immutable `ConsumerIntent` on `TransferDemand` + `ReadTicket` (`beginRead` / `endRead(ReadEndReason)`) |
| Non-durable `r × L × 19` wide streaming ranges (`8 × 1–4 MiB`) | Congested `dl-z01a` nodes (`0026`, `0027`, `0053`, `0054`) pass `128–256 KiB` fast then throttle to `<90 KiB/s` or stall dead past `512 KiB–1 MiB` (`8/8` failures on proxy routes) | `256 KiB` slots with progressive `1 -> 2 -> 4` block fair-share stripes (`1 MiB` max non-durable span); wide spans remain strictly for durable `download()` |
| Adaptive `4 -> 6 -> 8` hill-climbing throughput experiments & static `5,5,1,1,2,2` lane caps | Short-window CDN throughput swings by `5×–10×` on real routes; experimental steps misattributed noise to concurrency and starved foreground recovery | Deterministic `ConcurrencyMode.Adaptive` (`4` stream workers, `8` per signed URL via `SignedUrlGates`) |
| Dual-lane signed URL minting for one stream | Added `2–3.6 s` detail latency without escaping the 4-host mint set, while cross-host `dl-z01a-*` rewriting + `originMediaLink` solved slow nodes in `0` extra API calls | Single active variant URL list with `dl-z01a-*` `octet-stream` host rewriting |
| Fixed wall-clock `ByteDeadline` and `24 KiB/s` drip-kill | Killed healthy high-RTT connections with `10–20 KiB` left to finish a `256 KiB` block, wasting arrived bytes and paying another `1.5 s` handshake | Safe-point ETA comparison (`RecoveryPolicy`) + true zero-byte `bodyWatchdog` |
| Single mixed TTFB distribution in `HostHealth` | Warm pooled RTT (`~430 ms`) dragged P90 deadlines below cold TLS handshake times (`1.45–2.18 s`) on US routes | Separate warm and cold TTFB distributions in `HostHealth` + `CdnConnectionListener` |
| Rewriting `dl-a10b-*` links onto sibling `dl-a10b-*` hosts | `dl-a10b-*` is content-sharded cold storage; sibling hosts answer `206` with `0`-byte `EOFException` bodies | `dl-a10b-*` excluded from `isRewritableCluster` and candidate rewriting |
| Submission-only `batchTrash` / `batchMove` / `batchDelete` defaults (`100` IDs) | Returning before the server task finished made immediate listings and delta checkpoints read stale pre-mutation state | `500`-ID chunks with `awaitCompletion = true` default (`awaitTasks`) |

## 2.4.1: fair-share span ceiling across concurrent workers

Not breaking.

- **Concurrent workers divide remaining demand before widening.** `BlockCache.claimNext()` caps each widened claim by `ceil(remainingDemand / spanWorkers)` so a single worker never claims an entire small file or the whole 32 MiB playback window on its own only to have idle peers repeatedly binary-split its live HTTP stream. Tail splitting remains active for true stragglers.

## 2.4.0: decoupled streaming ranges, shared transport memory budget, tail splitting, and playback head rescue

Not breaking. (Note: non-durable `r × L × 19` spans, `reportPlaybackBuffer`, and `urgent` introduced here were later superseded in `2.5.0` — see the table above.)

- **HTTP range span is decoupled from memory residency and persistence batching.** Durable downloads size spans from observed first-byte overhead and network body rate (`r × L × 19` up to 1 GiB for durable downloads), while memory is charged per live block, queued store write, and active pump page through `transportMemoryBudgetBytes` (`setTransportMemoryBudgetBytes`).
- **Parallel bounded persistence and compact large-file demand.** Durable blocks enter an asynchronous bounded write pipeline as each 256 KiB block arrives rather than waiting for the enclosing HTTP range's `finally`, and `download()` tracks arbitrarily large files (100+ GiB) with compact intervals and completion bitmaps instead of materialising per-slot hash sets.
- **Sub-block partial-prefix delivery.** A reader blocked on its head block receives arrived prefix chunks before the full 256 KiB block finishes.
- **Per-signature 8-connection enforcement and honest network telemetry.** Independent readers, retries, probes, and sibling-steered requests sharing the same path and signature share one 8-slot gate (`SignedUrlGates`). `RangeStreamEndpoint` validates `Content-Range` offsets, lengths, and total-size stability; `RangeAttempt` reports `sinkWait`, `networkDuration`, and `rightCensored`.

## 2.3.0: fresh uploads, API concurrency, playback recovery

Not breaking.

- **Fresh upload sessions skip the OSS part listing.** Before any parts have been sent, `continueUpload(session, open = ::openSourceAt, freshSession = true)` starts with an empty part map; `upload()` uses this automatically. Resumed sessions still list existing parts. See [[Uploads and Offline Tasks]].
- **Pruning reports IDs as well as paths.** `PruneResult.deletedIds` contains the file and folder IDs submitted for permanent deletion, without enumerating descendants of a deleted folder. `touchedFolderIds` contains their parent folders so callers can invalidate listings.
- **The default API budget is 20 calls per second with a burst of 24**, through `RateLimiter.default()`. `RateLimiter()` still means 5 per second with a burst of 5. Separately, the OkHttp API client allows 64 concurrent requests per host and 128 total, retaining HTTP/2 negotiation; Darwin configures the per-host connection cap on Apple platforms. See [[Getting Started]].
- **Cold connections get handshake time without lengthening body-silence waits**, and **non-durable prefetches can span two adjacent 256 KiB blocks** when the account is not hungry (superseded by progressive striping and warm/cold TTFB distributions in `2.5.x`).

## 2.2.0: streaming multi-slot fetches, transfer scheduler, pooled connection reuse, flat drive indexing

Added, not breaking (recompilation required for JVM callers of `PikPakClient` or `ResolvedFile.copy` due to new optional parameters):

- **Streaming slot publication in `BlockCache`.** Cache slots stay 256 KiB, while a single `Fetch` publishes each 256 KiB slot into `cache` (waking parked readers) as soon as those 256 KiB arrive from `RangeSource.read`. Mid-stream cancellations and failures keep the already-published prefix in `cache`.
- **Zero-hardcoding CDN host discovery and sticky cluster preferred host.** Removed static `SEED_HOSTS`; `HostHealth.observe(detail)` harvests `<cluster>-<number>.<root>` candidates dynamically from every `FileDetail`. `HostHealth.route` sticky-routes unmeasured sibling links in the same cluster to the proven warm host (`preferredByCluster`) so consecutive files share OkHttp's per-host connection pool.
- **Client-level `downloadLimiter` (`client.downloadBytesPerSecond`).** `PikPakClient` owns a `BandwidthLimiter` that paces durable `PikPakFileCache.download()` fetches before network I/O.
- **HTTP/1.1 connection-pool retention and bounded tail draining.** `RangeReader.read()` joins `pump` briefly on completed ranges and drains `<128 KiB` tails for up to `80 ms` under `NonCancellable` inside `withSlot` on cancelled reads so sockets return cleanly to OkHttp's `ConnectionPool` without exceeding the 8-connection budget.
- **Browse and control-plane primitives.** Added `imageThumbnailUrlOf(gcid, large)` and `videoThumbnailUrlOf(gcid, large)`, parallel 3-window `sampleCid`, `ResolvedFile.mimeType` and `thumbnailLink`, `emptyTrash()`, flat `parent_id = "*"` full-drive indexing (`listAllDriveFolders`, `listAllDriveEntriesFlow`, `searchDriveFlat`), and priority-ordered `RateLimiter` (`withApiPriority`).
- **`RangeReader` implements `RangeSource` directly.** `RangeReader.asRangeSource()` is deprecated as a no-op returning `this`.

## 2.1.0: a deadline that follows the line, WebDAV

Not breaking.

- **The first-response deadline is no longer a fixed 2 s.** It was set at four times the 300–500 ms a healthy host took on the line it was measured on. On a direct line from mainland China a new connection's TLS handshake alone takes 1–5 s, so the deadline cut off most new connections, marked their hosts silent, and the host change after each opened another connection it cut off in turn. It is now fitted to the account's own waits ([[Playback]]).
- **Leaving a silent host no longer mints a link when a measured sibling can take the read.** On a leased handle each mint is an instant create charged 15 % of the file's size; the same log had 59 in ten minutes for one 594 MB file. A failed mint is not retried by every read at once.
- **A leased handle no longer looks up the object it deleted**, which was a sure 404 before every create, nor deletes the object of `leaseDetail` a second time.
- **WebDAV settings**: `getWebDav`, `setWebDavEnabled` and the client calls ([[Drive Operations]]).

## 2.0.0: the cache leaves the handle

Breaking, on purpose, with its only two consumers (Piko and Animeko) moving in step.

- **`PikPakFileCache`.** The block cache used to belong to `PikPakFileHandle`, which made the handle carry the file's identity, its links and its bytes at once ([[Architecture]], review item 4), and every new thing done with the bytes had to go through the object minting links. Now `handle.openCache(blockStore, coroutineContext)` or `client.fileCache(source, size, storeKey, ...)` builds the cache, and streams, prefetches and downloads are opened on it.
- **Downloads through the cache.** `PikPakFileCache.download(ranges)` into a `DurableBlockStore`: the store's held blocks are skipped, blocks are fetched in the order asked and written before the job completes, and blocks a stream has in memory are written from there.
- **A download on a watched account keeps to two single-block requests**, the file being played included.
- **`close()` makes the report a handle still owes**, in the client's background.
- **`contentKey`** is public: the key a store files a handle's blocks under, which a caller now passes to `fileCache` itself.

| Removed | Why | Instead |
| --- | --- | --- |
| `PikPakFileHandle.openStream`, `.prefetch` | The cache left the handle | `handle.openCache()`, then `openStream` / `prefetch` on it |
| `blockStore`, `coroutineContext` on `PikPakFileHandle` and `fileHandle` | Configured the cache | `openCache(blockStore, coroutineContext)` |
| `PikPakFileHandle.closeAndReport` | `close()` makes the report | `close()` |
| `PikPakStreamReader(source, size, ...)` public constructor | A private cache per reader is the shape 1.0.0 moved away from | `client.fileCache(source, size).openStream()` |

## 1.3.0: leases, account tier

Added, not breaking: `leaseDetail`, `fileHandle(leased = true)` and `LeaseBudget` ([[Playback]]); the daily cloud-download count and the account tier on `getQuota` and `getTransferQuota`; `gcidByCid` sampling helpers and a gcid's thumbnail URL.

## 1.2.0: urgent reads

Added `PikPakStreamReader.urgent` and `STREAMING_PRIORITY` (50) (later replaced by `TransferDemand` / `ServiceIntent` in 2.5.0).

## 1.1.0: edge hosts, root domains, a download ceiling

Added:

- **Edge-host steering** (`steerEdgeHosts`, on by default).
- **Root domains** (`PikPakDomain`, `PikPakClient.domain`, a `var`) and **`probeDomain`**.
- **`BandwidthLimiter`**, and `limiter` on `downloadTo`.

Considered and not done:

- **Pinning API addresses.** Best community IP was ~25 ms faster than DNS (inside noise), one served `user` only and 404'd `api-drive`, two refused connections, and fake-ip TUN proxies re-dial by SNI anyway.
- **Choosing a root automatically.** No speed difference between roots was measured, so the caller probes and decides.
- **The region check.** `access.<root>` is a gate in PikPak's own clients, not in the API.

## 1.0.0: one cache, many readers

Separated `BlockCache` (one per handle) from `PikPakStreamReader` (a cursor on it), unified the authentication ladder, stopped blind POST replays on multipart upload completion, renamed `OfflineTask` to `DriveTask` (with typealias), normalised all GCIDs to upper case, and removed unused `0.x` helpers (`CdnConnectionStats`, `downloadSingleConnection*`, `downloadFromUrl`, `retryOfflineTask`, `restoredFileIds`, `getVipInfo`, `searchFilesRecursiveList`).

## The stream reader before 1.0

- **A read-ahead that never reached its depth**: read-ahead and memory cap both defaulted to 64 MiB while eviction exempted the read-ahead window, collapsing read-ahead to one block at a time; fixed by sizing read-ahead below `maxMemoryBytes` with worker headroom.
- **`runBlocking` out of common code**: made `read` and `seekTo` suspending while keeping `close()` non-suspending by parenting fetch completions to the cache scope.

## 0.6.0 and earlier

- **0.6.0**: collapsed three whole-file download modes into a single sliding-window `downloadTo`.
- **`PikPakFileDownloader`**: moved back to Animeko so retry lives in one layer.
- **`indexMagnet` and `FileRelocator`**: removed once `resolveMagnet` + `instantCreate` provided direct GCID resolution and self-rebuilding handles.
