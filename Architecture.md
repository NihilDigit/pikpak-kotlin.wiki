# Architecture

## Principles

- **Atomic endpoints.** Every PikPak operation is one `suspend` extension function on `PikPakClient`. No hidden orchestration: multi-account pools, SQLite replicas, background polling loops, cleanup heuristics and CLIs belong to the caller. The test for a new feature is whether a caller could not reasonably build it on the atomic calls.
- **Hard problems inside.** What every caller would otherwise get wrong the same way — session persistence and refresh, captcha re-authentication, retry, priority-ordered rate limiting, content hashing, OSS signing, atomic connection/signature gates, cold-archive wakeup, link expiry, and warm/cold CDN route recovery — happens inside the client.
- **Measured, not guessed.** Budgets, deadlines, striping steps and routing exclusions come from [[Measurements]]; a number without one is a bug in the documentation.
- **Multiplatform.** `commonMain` depends only on multiplatform libraries: Ktor (`compileOnly` against `3.1.1`), `kotlinx.coroutines`, `kotlinx.serialization`, `kotlinx-io`, `kotlinx-datetime`, `KotlinCrypto`. Platform code is limited to HTTP engine tuning, socket-reuse/response-close guards, DNS fallback wiring, the default session directory, and telling a failure before sending from one after.

## Layers

```
PikPakClient ─────────────── account state: session, captcha token, priority rate limiter, root domain,
   │                          AccountState quota/profile flows, SignedUrlGates (16/8/8),
   │                          TransferScheduler, TransportMemoryBudget, HostHealth, folder memo
   │
   ├── endpoints (extension functions, one file per domain)
   │       └── HttpEngine.request  ── JSON API: priority rate limit, headers, domain rewrite,
   │                                  login on demand, captcha once, 401 once, retry
   │       └── HttpEngine.sendRaw  ── CDN / OSS: no PikPak headers, not rate limited,
   │                                  401/403 → UrlExpiredException, streaming 206 body
   │
   └── playback & VFS transport
           TransferDemand + ReadTicket / PikPakStreamReader
               → PikPakFileCache (BlockCache: 5 ByteClaim kinds + fair-share striping)
               → PikPakFileHandle (GCID identity + candidate URLs + FileReactivationCoordinator)
               → RangeReader (SignedUrlGates + HostHealth + RecoveryPolicy) → sendRaw
```

- **`PikPakClient`** holds configuration and account-wide state: `login`, `logout`, `prewarm`, `startDeviceAuthorization` / `pollDeviceAuthorization` / `awaitDeviceAuthorization` (`AuthClientProfile`), `currentSession`/`sessionFlow`, `quotaFlow`/`transferQuotaFlow`/`userProfileFlow`/`isFreeAccountFlow` (`AccountState`), `domain`, `concurrentAcceleration`/`concurrencyMode`, `downloadLimiter`/`downloadBytesPerSecond`, `transportMemoryBudgetBytes` (`setTransportMemoryBudgetBytes`), `openTransferDemand`, `knownStreamSize`/`rememberStreamSize`, `clearFolderIdCache`, `close`; `probeDomain`, `fetchHighAvailabilityConfig` and `probeGateway204` live alongside `PikPakDomain`.
- **`HttpEngine`** (internal) runs both pipelines over one retry loop. The JSON pipeline rewrites `api-drive.*`, `user.*` and `api-dav.*` under `domain`; the CDN pipeline never rewrites a download link's root, and `UploadEndpoint` / `SubtitleEndpoint` normalise broken `upload-*.pikpakdrive.com` and `subsrelay.{pikpakdrive.com,pikpak.me}` hosts to `.mypikpak.com`.
- **`SignedUrlGates`**, **`HostHealth`** and **`RecoveryPolicy`** (internal) coordinate CDN connections across the account: `SignedUrlGates` enforces atomic account (`16`), file (`8`) and signature (`8`) ceilings with live priority preemption, single-block execution quanta (`inBlockQuantum`) and 1-shot `ReplacementPermitHandoff`; `HostHealth` tracks service-isolated edge speeds and separate warm vs cold TTFB distributions; `RecoveryPolicy` makes pure ETA-based mid-stream switchover and continuation decisions.
- **Endpoints** are grouped by API domain: `Endpoints.kt` (quota, listing, filters), `FolderEndpoints.kt` (paths, CRUD, 500-id task-awaited batches), `SyncEndpoint.kt` (delta watermarks, `consumeFileChanges`, `batchGetFiles`, `batchGetFileDetails`), `SearchEndpoint.kt`, `StarEndpoint.kt`, `EventEndpoint.kt`, `ShareEndpoint.kt`, `ArchiveEndpoint.kt`, `UserEndpoint.kt`, `TransferQuotaEndpoint.kt`, `WebDavEndpoint.kt`, `UploadEndpoint.kt`, `CidEndpoint.kt`, `MagnetResolveEndpoint.kt`, `UrlOfflineEndpoint.kt`, `OfflinePruneEndpoint.kt`, `Tasks.kt`, `VariantEndpoint.kt`, `SubtitleEndpoint.kt`, `RangeStreamEndpoint.kt`, `RangeDownloadEndpoint.kt`.

## Invariants

Break one of these and something fails only under concurrency, only on one platform, or only on high-RTT routes in production.

- **Snapshot before the request, not after the failure.** `HttpEngine.request` captures the `Session` and `captchaToken` it sends, builds its headers from those snapshots, and hands them to the refresh on failure; the refresh does nothing if the live value already differs. That collapses `N` concurrent failures into one handshake.
- **Pin `AuthClientProfile` and `deviceId` to the session that minted it, and fail closed without a password.** `HttpEngine` binds `ActiveAuthContext(profile, deviceId)` atomically per request so `X-Client-Id`, `X-Device-Id`, `User-Agent`, and `captcha/init` `meta` (`packageName`, `clientVersion`, `CAPTCHA_SALTS`) never cross client families. Passwordless clients (`passwordSupplier == null` or blank `loginUsername`) throw `InteractiveLoginRequiredException` before calling `captcha/init`, and refresh errors preserve stored tokens unless the server definitively rejects the grant (`4126`, `invalid_grant`, `invalid_token`, or HTTP `401`).
- **Never retry once the response block has started**, and never replay a `POST` whose effect is unknown (`failedBeforeSending`). See [[Errors and Retries]].
- **Every suspending release runs under `NonCancellable`.** `PriorityGate.release()`, `SignedUrlGates` slot/handoff cleanup, `LeaseBudget.release()`, and `ActiveResponseGuard` close paths must complete even when the caller coroutine is cancelled; a leaked permit hangs later reads permanently.
- **Close live OkHttp responses on early cancellation.** Cancelling a Ktor `prepareRequest.execute` coroutine right as headers arrive (before Ktor's body-channel pump starts) can otherwise leak an unclosed OkHttp `ResponseBody`. `ActiveResponseGuard` in `CdnClient.jvmAndroid.kt` registers the raw `Response` inside a network interceptor and closes it idempotently on scope exit (`OkHttpResponseLeakRegressionTest`).
- **One signature, one 8-slot ceiling.** Sibling steering, candidate host rewriting, retries, and direct probes preserve the URL's signed path and query; `SignedUrlGates` keys signature limits on `path?sortedQuery` so moving across hosts never opens a 9th concurrent stream on one signature.
- **Never sibling-steer `dl-a10b-*`.** `dl-z01a-*` is a stateless front-end CDN cluster where sibling hosts serve identical bytes; `dl-a10b-*` (`1500+` nodes) is content-sharded archive storage where sibling hostnames return `0`-byte `206` bodies. Both `HostHealth` and `PikPakFileHandle` exclude `dl-a10b-*` from host rewriting.
- **Keep warm pooled RTT and cold TLS handshake samples separate.** Pooled sockets answer in `1` RTT (`130–460 ms`), while cold TLS handshakes on long routes take `1.5–5.8 s`. Mixing them causes warm samples to pull P90 deadlines and `RecoveryPolicy` candidate TTFBs down to `~400–800 ms`, triggering false `HeaderTimeout` and `OptimizedReplacement` kills on cold sockets.
- **Isolate superseded-epoch tickets unless already delivering.** When `TransferDemand.intent.epoch` advances on a seek, older-epoch tickets must not emit `Required` or `Continuation` claims for unstarted/silent slots (which would spawn `prio=5` fetches stealing gates from the seek), yet must retain `Continuation` for an already-answering mid-block fetch (`hasDeliveringInFlight`) so intra-session chunked reads complete in one HTTP request.
- **`FILE_USAGE_FETCH` is never interchangeable with full `FileDetail`.** `usage=FETCH` omits `medias` completely; prefetch caches and handle refreshes must never satisfy a `usage = null` media lookup with a `FETCH` response.
- **A variant is chosen once (`resolveVariant`) and locked by `mediaId`**, and **the gcid is content identity while `fileId` is a replaceable cache**.

## Shape decisions

- **Demand ownership (`TransferDemand`) is orthogonal to byte cursors (`ReadTicket`).** Look-ahead budgets and service importance belong to the logical consumer; byte positions and protocol end reasons belong to individual range reads.
- **Priorities are integers on one account-wide scale**, driven by `ServiceIntent` (`WAITING` `100`, `PLAYING` `50`, `PREFETCH` `8`, `PAUSED` `1`) and named points (`INDEX` `101`, `MICRO_PROBE` `12`, `READ_AHEAD` `10`, `FAR_READ_AHEAD` `6`, `BACKGROUND_BLOCKING` `5`, `FinishInFlight` `-1`).
- **`close()` and `endRead()` are never suspending**, so players and UI lifecycles can tear down streams synchronously on any thread.
- **The SDK writes nothing to disk on its own**, the session store aside. Byte persistence belongs to the caller's `BlockStore` / `DurableBlockStore`.

## Design review notes

From the 2026-09-27 review and subsequent 2.x iterations (see [[History]] for completed items):

1. ~~**`downloadTo` as a second scheduler**~~ and ~~**`PikPakFileHandle` carrying identity, links and cache**~~ — both resolved in 2.0.0 (`PikPakFileCache` + `DurableBlockStore`).
2. ~~**Scattered boolean urgency/hunger flags across streaming layers**~~ — resolved in 2.5.x–3.0.0 by unifying consumer state under `TransferDemand`, pure 5-kind `ByteClaim` planning in `BlockCache`, atomic `SignedUrlGates`, and ETA-based `RecoveryPolicy`.
3. **Two overlapping file models (`FileStat` and `FileDetail`).** Mitigated in 2.5.x–3.0.0: both expose `dbModifyTime` and `isStarred`, `FileStat` now retains `medias` and `links` when returned by `batchGetFiles`, and `batchGetFileDetails(ids, usage = "PLAY")` fetches full `FileDetail` records in batches of 100. The two classes remain distinct wire models.
4. **Per-endpoint pagination loops.** `SyncEndpoint` guards repeated page tokens (`Repeated file sync page token`); older listing endpoints still run individual `do { page } while (token)` loops.
5. **One captcha token across actions.** Still accepted by PikPak's gateway across all endpoints; key by `captchaAction` only if the server ever binds tokens per action.

Consumers that shaped these choices: [Piko](https://github.com/NihilDigit/piko) and Animeko's PikPak engine.
