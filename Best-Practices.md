# Best Practices

What works, learned mostly by building [Piko](https://github.com/NihilDigit/piko) — a PikPak client for Android, Windows, macOS and Linux whose player, random-clip feed, SQLite delta replica, downloads and uploads all run on this SDK. Each item says why, so it can be weighed rather than obeyed.

## Accounts and sessions

**Give the client a store that persists.** The refresh token lives only in the session; without it every cold start is a password sign-in, with a captcha handshake in front. On Android pass a `FileSessionStore` under `context.filesDir` or your own store — there is no default there.

**Pass a password supplier, not a password — or `null` for browser/Google sessions.** When a password is in a keychain or has to be asked for, a supplier is called only for a full sign-in. For accounts signed in via `startDeviceAuthorization` / `awaitDeviceAuthorization`, pass `passwordSupplier = null` and handle `InteractiveLoginRequiredException` by returning the user to the sign-in screen instead of sending `captcha/init`.

**Use first-party RFC 8628 device authorization in the system browser for Google sign-in — never Connected Apps or embedded WebViews.** PikPak caps third-party Public OAuth clients, CLI tokens, PATs, and WebDAV (**Connected Apps**) at **25 % of monthly transfer quota**, whereas `startDeviceAuthorization` (`YNxT9w7GMdWvEOKa`) mints a native 100 %-quota first-party session ([[Measurements]]). Always open `auth.googleAuthUrl` in the user's system default browser or Android Custom Tabs (Google rejects embedded WebViews/CEF with `403 disallowed_useragent`), and verify `getUserProfile().sub` (`GET /v1/user/me`) after sign-in so an account used with both password and Google maps onto a single local storage key without leaking internal `pikpak:<sub>` keys into `loginUsername` or UI fields.

**Do not call `login()` before every request.** Every call logs in by itself when it has to. Call it once at start-up if you want the failure early, on a screen that can show it.

**Do not clear sessions yourself on errors.** The client clears a dead refresh token before it falls back to the password. A caller that also clears on its own guesses — an `IOException` is the network, not the session.

**Tell "offline" from "refused" by type.** `PikPakException` is PikPak saying no; the engine's IO exception is no answer at all. Piko keeps a client whose login failed on the network and retries it with backoff, and signs the user out only on a `PikPakException`.

## Identity

**Persist the gcid, not the file id.** A file id dies when the file is trashed, swept or rebuilt; the gcid names the content forever. Store the gcid, the size, the name, and — for a transcode — the `mediaId` and learned `knownStreamSize`, and build a `PikPakFileHandle` from them later. Keep the file id beside it only to save the handle its first rebuild.

**Store gcids as the SDK hands them out.** Every gcid the SDK returns is upper case — listings, magnet resolution, `gcidByCid`, `PikPakHash` — so `==` is a content comparison.

## Reading files and serving players

**Build handles from the detail you already have, and batch-fetch media details for feeds.** `client.fileHandle(detail, mediaId)` takes its initial candidate links directly from `detail` (`octet-stream` fast nodes included), so the first read makes no detail call. Note that `getFile(id, usage = FILE_USAGE_FETCH)` omits `medias` completely; use `getFile(id)` for a single video or `client.batchGetFileDetails(ids, usage = "PLAY")` (`100` IDs per call, `~130 ms` per video) when preparing a feed or playlist.

**One handle, one cache, one `TransferDemand` per playback session — and one `ReadTicket` per HTTP `Range` request.** Put a media player behind a loopback HTTP proxy (`http://127.0.0.1/...`, with FFmpeg `reconnect=0` on loopback) and map each incoming HTTP `Range` request to `cache.beginRead(demand, startOffset, endExclusive)`, closing it with `ticket.endRead(ReadEndReason.RangeCompleted)` or `ReadEndReason.ConsumerClosed` when the socket disconnects. Overlapping connections — mpv reading trailing `Cues` while streaming the head, or opening a post-seek connection before closing the pre-seek socket — share one `BufferBudget` without cancelling each other or multiplying memory. Keep loopback socket write chunks modest (`16 KiB`) so sub-block prefix arrivals reach the demuxer immediately instead of waiting behind large user-space buffers.

**Drive importance and seek epochs through `TransferDemand`, not per-stream flags.** Publish `ServiceIntent.WAITING` while the user is waiting for a first frame, a seek, or recovery from a buffer stall; switch to `ServiceIntent.PLAYING` once frames are rendering, and `ServiceIntent.PAUSED` (with `BufferBudget.NONE`) when paused or backgrounded. Increment `ConsumerIntent.epoch` on every seek or rebind: `BlockCache` automatically withdraws stale look-ahead and withholds superseded pre-seek tickets from spawning `prio=5` fetches while letting any already-streaming mid-block read finish cleanly.

**Set `waitingReadAheadBytes` only for full playback sessions, never for probes.** By default `BufferBudget.waitingReadAheadBytes` is `0`, keeping `LookAhead` off until a reader proves sequential consumption across a `256 KiB` block boundary — so container header probes download at most one `256 KiB` block. For an active full-screen player, setting `waitingReadAheadBytes = 10L * 256 * 1024` (`2.5 MiB`) lets cold opens and seeks on high-RTT routes (`400 ms` RTT / `1.5–2.2 s` cold TLS) fan out across parallel connections immediately instead of serialising the initial GOP one block at a time.

**Fetch the tail with the head for non-TS containers.** When a full-file playback session starts at offset `0` on MKV or MP4, prefetch the last `512 KiB` at `INDEX_PRIORITY` (`101`) bound to the session's `TransferDemand` (and cancel that prewarm on seek, pause, or close): Matroska `Cues` and trailing MP4 `moov` atoms live there, and the demuxer jumps to them before rendering frame 1.

## Warming what comes next

**Bind each candidate item's preparation to its own `TransferDemand`.** Open a `TransferDemand` at `ServiceIntent.PREFETCH` (`WARM_PRIORITY = 8`) for each upcoming feed item and pass it to both API preparation (`withContext(demand)`) and `cache.prefetch(ranges, owner = demand)`. If the user swipes onto that item while it is still warming, updating its intent to `ServiceIntent.WAITING` (`100`) promotes both its queued API calls and its in-flight signed-URL range requests in place; if the user swipes past it, `demand.close()` withdraws everything in `0 ms`.

**Prefetch bounded 720P MPEG-TS slices for feeds, the original for watching.** A `720P` transcode averages `~800 kbps` (`~100 KiB/s`) with `250`-frame GOPs and `PAT/PMT` tables every `~7.6 KiB` ([[Measurements]]). Rather than opening the whole file and seeking by timestamp (which triggers multi-second HTTP bisection), cut a `188`-byte-aligned slice around the target offset — `4 × 256 KiB = 1 MiB` for instant first-frame readiness — and serve that slice as a bounded virtual file starting at offset `0`.

**Store learned `knownStreamSize` by `(gcid, mediaId)`.** Transcode lengths belong to the content hash and variant, not the file object. Pass `streamSize` into `fileHandle` whenever known; otherwise capture `handle.knownStreamSize` after the first `206 Partial Content` response and persist it in your local metadata table so future opens skip the 1-byte size probe.

## Keeping bytes across restarts

**Store the start, not the stream.** Offer a `BlockStore` to `openCache` and persist only clip heads (or container headers/tails) keyed by `handle.contentKey` (`<GCID>/<mediaId>`). Previously viewed clips then render their first frame from disk in `~150–250 ms` with zero network wait.

**Download through the cache when the file is also played.** `cache.download(ranges)` into a `DurableBlockStore` shares resident blocks with active `ReadTicket`s so nothing is fetched twice. Ask for head and tail ranges first, then the middle, and retry a failed download by calling `download` again — `missing` skips everything already persisted. Use `downloadTo` only for standalone files nobody is playing.

## Observing transfers

**Log anomalous `RangeAttempt`s and pair them with a periodic summary.** Pass `onRangeAttempt` and log attempts that failed or exceeded `1 s` TTFB alongside `host`, `priority`, and `endReason`. Skip normal `Cancelled` outcomes (`Withdrawn`, `Preempted`, `BoundaryStop`) — VFS striping and seeks stop streams intentionally at `256 KiB` boundaries — and aggregate all attempts into a periodic summary (requests, delivered bytes, warm vs cold TTFB percentiles) so a handful of slow cold handshakes do not masquerade as overall link health.

**Do not layer external host switching or shorter read timeouts on top of the SDK.** `HostHealth` and `RecoveryPolicy` already separate cold TLS handshakes from warm pooled RTT, route around silent or congested `dl-z01a` nodes, exclude non-steerable `dl-a10b` shards, and execute atomic permit handoffs on `OptimizedReplacement`. A proxy or player timeout shorter than `15 s` aborts reads while the SDK is legitimately completing a high-RTT cold handshake or switching edges.

## Drive state, sync, and uploads

**Keep local replicas in sync via `consumeFileChanges`, not recursive folder walks.** Persist `checkpoint.syncTime` (`lastSyncTime`) in the same local database transaction as the staged pages, and fall back to a full scan on `FileSyncVersionOutdatedException` ([[Delta Sync]]). Subscribe to `client.quotaFlow`, `transferQuotaFlow`, and `userProfileFlow` so UI quota indicators reflect local optimistic byte deltas immediately across `/drive/v1/about`'s settlement lag.

**Batch mutations await completion by default.** `batchMove`, `batchCopy`, `batchTrash`, `batchUntrash`, and `batchDelete` chunk by `500` IDs and wait for each server task; use `submitFileBatch` + `awaitTasks` when persisting crash-recovery journals.

**Poll tasks with `getTask` or `getTasks`, never with `listOfflineTasks`.** The task listing omits `PENDING` and `COMPLETE` by default and overlays deleted-output errors (`with=reference_resource`) onto finished transfers. Retry a failed offline download by calling `createUrlFile` again with `task.params["url"]`.

**Hash cheaply first when uploading.** Sample `60 KiB` via `XunleiCid` (`sampleCid` for remote sources) and check `gcidByCid`; compute full `PikPakHash` only on a miss, because PikPak accepts unchecked hashes on real uploads. Persist `UploadSession` for large files (`startUpload` / `continueUpload`).

## Budgets and network resilience

**Keep `accountConnectionBudget = 16` on normal links; lower it on narrow lines or toggle `concurrentAcceleration = false` for debugging.** Raising `accountConnectionBudget` past `16` triggers CDN-wide `503` and TLS drops that admit *fewer* connections ([[Measurements]]). To adjust memory pressure dynamically (for example in Android `onTrimMemory`), call `client.setTransportMemoryBudgetBytes(bytes)`.

**Refresh high-availability DNS fallbacks in the background.** Calling `client.fetchHighAvailabilityConfig()` after start-up populates `PikPakDnsFallback` so OkHttp can survive carrier DNS poisoning or unreachable default gateway IPs, and `probeDomain` lets you switch `client.domain` only when another root is measurably healthier.
