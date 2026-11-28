# Errors and Retries

## What throws what

- **`PikPakException`** — PikPak itself reported a failure: an error envelope (`errorCode`, `errorMessage`, `errorDescription`), a status the SDK does not recover from, or a response it could not make sense of. `httpStatus`, `headers` and `rawBody` are kept whenever the failure was seen at the HTTP layer; they are how a caller tells a 502 from a 403 from an envelope error.
  - `UrlExpiredException` — a signed CDN or OSS link was refused with 401/403. The CDN answers an expired signature with 403 and an empty body, which only the status tells apart from a deleted file.
  - `FileReactivatingException` — the CDN reported that an archived/cold file is being woken from cold storage (`X-Xos-Storage-Class` / `X-Xos-Err-Desc`). `RangeReader` coordinates cold-file reactivation via `FileReactivationCoordinator` rather than poisoning `HostHealth` or hammering `urlProvider`.
  - `InstantContentUnavailableException` — `instantCreate` on content PikPak does not hold; see [[Magnets and Instant Create]].
  - `FileSyncVersionOutdatedException` — `consumeFileChanges` checkpoint watermark is no longer valid (`file_sync_version_outdated`); drop the checkpoint and establish a fresh baseline ([[Delta Sync]]).
  - `DriveTaskFailedException`, `DriveTasksTimeoutException` — `awaitTasks` (used by `batch*` mutations when `awaitCompletion = true`) observed a failed server task or exceeded the polling timeout.
  - `ShareUnavailableException`, `ArchivePasswordException` — refusals that arrive as an HTTP 200 with a status inside.
  - `InteractiveLoginRequiredException` — a passwordless client (`passwordSupplier == null`) has no cached session (`NO_CREDENTIALS`) or had its refresh token definitively rejected (`REFRESH_EXPIRED`), so the caller must return the user to interactive browser or password sign-in. Thrown before any `captcha/init` call is attempted.
  - `DeviceAuthorizationException` — terminal failure in RFC 8628 device authorization (`reason`: `EXPIRED_TOKEN`, `ACCESS_DENIED`, `INVALID_GRANT`, `ALREADY_POLLING`, or `PROTOCOL_ERROR`). Transient `429`/`5xx` responses and network interruptions during `awaitDeviceAuthorization` back off and keep polling until `expiresAtEpochSeconds`.
  - `AiSubtitleQuotaExceededException` — `getAiSubtitleNode` reported that the account's `subsrelay` AI subtitle quota for the current period is exhausted (carries `node` and `nextResetTime` in `errorDescription`; see [[Subtitles]]).
- **The engine's own IO exception** — a request that got no answer at all: a timeout, a refused connection, a dropped network. It is not wrapped, because callers depend on telling "offline" from "refused": the two call for opposite handling.
- **Whatever a password supplier throws**, unchanged.
- **`CancellationException`** passes through everywhere.

Predicates and headers on `PikPakException`:
- `isCaptchaRequired`: `error_code == 9 && errorMessage.startsWith("captcha")`. Code 9 is not captcha-only — a trashed file's detail and refusals (`file_in_recycle_bin`, `file_move_or_copy_to_cur`, `file_restore_own`) use it too.
- `isRefreshTokenInvalid`: `error_code == 4126`. Definitive refresh rejections (`4126`, `invalid_grant`, `invalid_token`, or HTTP `401`) clear the dead session from memory and the store; when `passwordSupplier` is configured, `login()` falls through to a password sign-in instead of throwing `isRefreshTokenInvalid`, whereas when `passwordSupplier == null` it throws `InteractiveLoginRequiredException(REFRESH_EXPIRED)`. Transient refresh errors (`429`, `5xx`, or transport IO failures) rethrow **without** clearing the stored refresh token so an offline or rate-limited launch never logs the user out ([[Getting Started]]).
- `xosErrorDescription`, `xosStorageClass`, and `isConcurrencyRestriction`: inspect CDN `X-Xos-Err-Desc` and `X-Xos-Storage-Class` headers. When `isConcurrencyRestriction` is true (per-URL / per-user / per-IP connection count restriction or range conflict), `RangeReader` treats the response as backpressure rather than a dead signature or broken host.

## What the client retries

**Transport and 5xx/429, before the response is handed over.** The HTTP layer retries a request per `retryPolicy` (3 attempts, 200 ms doubling to 5 s) and honours `Retry-After` up to 30 s. It never retries once the caller's block has started reading the response: the block may already have written bytes somewhere. On the last attempt a 5xx is handed to the block, which is where a range read sees a 503 as backpressure.

**A POST only when the server cannot have acted on it.** A 429 or 503 refuses the request; a failure before any byte was sent — no connection, no route, a name that did not resolve, a TLS handshake that was cut — never reached the server. Those are replayed. A read timeout, a connection reset after the body went out, a 502 from a gateway whose backend committed: the effect is unknown, and replaying a folder creation, an offline task or a multipart completion would make a duplicate, charge quota twice, or find the upload already done and report it gone. They are thrown instead. GET, DELETE, PATCH and PUT are replayed on all of them. "Before sending" is recognised by the platform's own exception types; on iOS only a connect timeout is, so fewer POSTs are replayed there.

**Captcha, once.** An API call made with a `captchaAction` that comes back `error_code` 9 naming a captcha gets a fresh captcha token for that action and is sent once more. Concurrent failures on the same token produce one refresh: the token each request was sent with is captured before sending and passed in, and a refresh finds the current token already changed and reuses it.

**401, once.** A token the server refuses before its own expiry sends the request through the login ladder again, passing over the refused token, and retries once. Concurrent 401s on the same token produce one re-authentication, the same way.

**Range reads** add their own transport recovery layer on top — `UrlExpiredException` (`UrlRequest.Expired`), `Content-Range` total-size mismatch (`UrlRequest.SizeMismatch`), 503/concurrency-restriction backoff, cold-storage reactivation (`UrlRequest.Reactivate`), warm-vs-cold first-byte deadlines, body watchdog timeouts, and safe-point ETA switchover (`OptimizedReplacement`) — described in [[Playback]] and [[Original Link Pools]]. An attempt sent to a rewritten sibling host (`dl-z01a-*`) that fails with 403, 404, a refused handshake, or silence records its failure against that `attemptUrl` only, sets the sibling aside, does not refresh the underlying signed URL, and retries on the link's original host without spending the read's retry budget. Each block claim in `BlockCache` allows up to 3 failed fetch attempts before failing waiting readers. Durable `download()` does not loop beyond that: calling `download` again resumes from the `DurableBlockStore` bitmap.

## Rate limiting and API priorities

`PikPakClient` defaults to `RateLimiter.default()`: **20 calls per second with a burst of 24**, reserving `backgroundReserve = 8` tokens so `ApiRequestPriority.BACKGROUND` (`-10`) scans never drain the bucket dry ahead of `DEFAULT` (`0`) or `INTERACTIVE` (`10`) calls. (The bare constructor `RateLimiter()` retains its conservative `5/s`, burst `5` signature.)

```kotlin
withApiPriority(ApiRequestPriority.BACKGROUND) {
    client.listFiles(folderId)
}
```

- Queued waiters are ordered by priority (FIFO within a priority). When a request is bound to a live `TransferDemand` (`withDemand`), its queue position updates reactively if the owner promotes from `PREFETCH` to `WAITING`/`PLAYING` or cancels if the demand closes.
- Cancelling a queued coroutine refunds its token reservation immediately so cancelled background scans leave zero artificial delay for the next foreground action.
- CDN byte requests do not pass through `RateLimiter`; download throughput is paced separately via `client.downloadBytesPerSecond` (`BandwidthLimiter`).

## Timeouts

The SDK-built API client connects within 15 s, reads with at most 30 s of silence, and gives a whole call 60 s: it carries JSON only, and sign-in runs under the client's auth lock, where a stalled request would hold every other login behind it. The CDN client connects within 15 s and allows a minute of socket silence with no overall call timeout; `RangeReader` enforces much tighter warm/cold header deadlines and body watchdogs per request ([[Playback]]).
