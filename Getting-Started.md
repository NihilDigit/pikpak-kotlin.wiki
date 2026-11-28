# Getting Started

## Installing

```kotlin
repositories { mavenCentral() }
dependencies {
    implementation("io.github.nihildigit:pikpak-kotlin:3.1.0")
    implementation("io.ktor:ktor-client-core:<your-ktor-version>")
    implementation("io.ktor:ktor-client-okhttp:<your-ktor-version>")   // or -darwin on iOS, or any engine
}
```

Ktor is `compileOnly` in the SDK so it never changes the Ktor version you pinned; you bring the core and one engine. The SDK is compiled against Ktor 3.1.1, the lowest supported, so its bytecode works against every later 3.x at runtime. It parses JSON itself, so ContentNegotiation is neither needed nor wanted (see [Injected HTTP clients](#injected-http-clients)).

Targets: `jvm`, `android` (AAR, artifactId `pikpak-kotlin-android`), `iosArm64`, `iosSimulatorArm64`.

## A client

```kotlin
val client = PikPakClient(account = "you@example.com", password = "...")
```

One client is one authenticated account. Construction does no I/O and is cheap, so several accounts are several clients; the SDK has no account pool on purpose. Call `close()` when done if the SDK built its own HTTP clients (the default).

The primary constructor takes an optional password *supplier* (`passwordSupplier: (suspend () -> String)? = null`) rather than a raw password string, and separates the local `SessionStore` slot key (`account`) from the optional `loginUsername` sent during password sign-in. The supplier is called only when a full password sign-in is needed — never on a cached session or a refresh — so an app that keeps the password in a keychain, signs in through the browser/Google device flow (`passwordSupplier = null`), or prompts on demand never holds a password for the client's lifetime:

```kotlin
PikPakClient(
    account = storageKey,                      // e.g. "you@example.com" or stable "pikpak:<sub>"
    passwordSupplier = { keychain.read(storageKey) ?: askUser() }, // or null for browser/Google sessions
    sessionStore = store,
    loginUsername = loginHandle,               // optional: defaults to account
    explicitDeviceId = savedDeviceId,          // optional: defaults to session.deviceId or MD5(account)
)
```

## Sessions

A `Session` records the access token, refresh token, `sub` (falling back to the JWT payload's `sub` claim when token responses omit top-level `sub`), expiry, `profileId` (`AuthClientProfile.AndroidDefault.id`), `deviceId`, and OAuth `scope` (`"user pan offline"`). Recording `profileId` and `deviceId` inside the session ensures subsequent token refreshes and `captcha/init` handshakes stay pinned to the exact client identity and device identifier that minted the session. It persists through a `SessionStore`:

- `FileSessionStore()` — the default on the JVM and iOS. One JSON file per account under `$XDG_CONFIG_HOME/pikpak-kotlin` or `~/.config/pikpak-kotlin`, named by the MD5 of the account so the file name does not reveal it. Written to a temporary file and moved into place, so a crash cannot leave half a session.
- **Android has no default.** `user.home` is the process root there and not writable; a `PikPakClient` or `FileSessionStore` built with the defaults throws at construction, naming what to pass instead: `FileSessionStore(dir = Path(context.filesDir.absolutePath, "pikpak-kotlin"))`.
- `InMemorySessionStore()` — process lifetime only.
- Your own: three suspend functions, `load`, `save`, `clear`.

Losing the session is not harmless: the refresh token lives nowhere else, and without it a passwordless session must go back through interactive sign-in while a password session must perform a full sign-in. A store that fails to save therefore fails the login, rather than leaving the session in memory only.

`Session.toString()`, `AuthClientProfile.toString()`, and `DeviceAuthorization.toString()` redact tokens, client secrets, and `device_code` grants so printing any of them into a log or crash report does not hand the account over.

## Logging in

`client.login()` is optional: every API call logs in first when it has no usable session. Both go down the same ladder, cheapest first:

1. the in-memory session, if it has not reached its expiry;
2. the stored one — another process sharing the store may have rotated it;
3. a refresh with each full `Session` candidate on hand (using that session's own `profileId` and `deviceId`);
4. if `passwordSupplier != null` and `loginUsername` is non-blank, a password sign-in once; otherwise `InteractiveLoginRequiredException` (`NO_CREDENTIALS` or `REFRESH_EXPIRED`), thrown immediately without sending `captcha/init`.

A refresh token the server definitively rejects (`error_code` 4126, `invalid_grant`, `invalid_token`, or HTTP 401) is cleared from memory and the store *before* step 4, so a failed fallback never leaves a dead token to be retried on every start; transient refresh failures (`429`, `5xx`, or network IO errors) are rethrown **without** wiping the stored session. When `passwordSupplier` is present, `isRefreshTokenInvalid` is never thrown from `login()`.

The expiry is set a few minutes before the server's own when the token arrives, and a request made after it refreshes first, so no request goes out on a token about to lapse. A 401 anyway re-authenticates and retries once. See [[Errors and Retries]] for captcha handling.

`logout()` drops the session from memory and the store, clears the account-state flows, and discards the captcha token with it.

## Browser and Google sign-in (RFC 8628 device authorization)

Accounts created with **Continue with Google** (which often have no PikPak password) or users signing in through their browser can authenticate via PikPak's first-party RFC 8628 device authorization flow under `AuthClientProfile.AndroidDefault` (`YNxT9w7GMdWvEOKa`, `scope = "user pan offline"`):

```kotlin
val bootstrap = PikPakClient(
    account = "device-bootstrap",
    passwordSupplier = null,
    sessionStore = InMemorySessionStore(),
)
val auth = bootstrap.startDeviceAuthorization(platformName = "Piko")

// Open auth.googleAuthUrl in the user's SYSTEM browser (Desktop.browse / Custom Tabs),
// NEVER inside an embedded WebView or CEF (Google blocks embedded user-agents with 403 disallowed_useragent).
openInSystemBrowser(auth.googleAuthUrl)

// Polls POST /v1/auth/token (grant_type=urn:ietf:params:oauth:grant-type:device_code),
// honouring server interval + RFC 8628 slow_down (+5 s) and surviving transient 429/5xx/network blips.
val session = bootstrap.awaitDeviceAuthorization(auth, commit = true)
val profile = bootstrap.getUserProfile() // verify canonical profile.sub via /v1/user/me
```

- **Why first-party device authorization instead of PikPak Public OAuth / Connected Apps:** PikPak groups third-party Public OAuth clients (`developer.pikpak.ai`), MCP/DCR clients, official CLI tokens, Personal Access Tokens, and WebDAV into **Connected Apps**, which share only **25 % of the account's monthly transfer quota** (plus a daily download cap) and lack `/drive/v1` parity. First-party device authorization under `YNxT9w7GMdWvEOKa` mints a native main-app session (`this_client_in_connected_apps = false`, `this_client_in_transfer_subquota = false`), refreshes natively with the standard `refresh_token` grant, and requires zero localhost callback ports or custom URI schemes ([[Measurements]]).
- **System browser only, anchored on `https://mypikpak.com`:** Google's OAuth client (`1016306462377-...`) allowlists `https://mypikpak.com/auth` exclusively. `auth.googleAuthUrl` jumps straight into Google account selection via `https://mypikpak.com/auth?type=google&init=1&origin=<double-encoded qrLoginUrl>` and lands on `/drive/qr-login` for one-click confirmation; `auth.qrLoginUrl` opens the confirmation screen directly if the browser is already signed into PikPak.
- **Canonical account keying (`sub`):** Call `getUserProfile()` (`GET /v1/user/me`) on the authorized client before persisting the session into your permanent `SessionStore` slot so an account that signs in via both password and Google deduplicates onto one local storage key by `profile.sub`. Pass `commit = false` on `pollDeviceAuthorization` / `awaitDeviceAuthorization` when inspecting or re-keying the minted `Session` before committing it to a client.

## Injected HTTP clients

By default the SDK builds two clients: one for the JSON API and one for the CDN and OSS. On JVM and Android (OkHttp):

- The default API client allows 64 concurrent requests per host and 128 total, retaining HTTP/2 negotiation, with connect, request and socket timeouts of 15, 60 and 30 seconds.
- The default CDN client pins HTTP/1.1 (the CDN offers no HTTP/2), keeps `perHostLimit * 2` idle pooled connections for 5 minutes across seeks, installs a `CdnConnectionListener` to distinguish reused pooled sockets from fresh handshakes, and registers live responses on `ActiveResponseGuard` so coroutine cancellation at header arrival never leaks an OkHttp `ResponseBody`.
- Both OkHttp clients include an explicit TLS 1.2 fallback `ConnectionSpec` (`RESILIENT_CONNECTION_SPECS`) so Android 17+ Conscrypt recovers immediately when a mobile carrier or TUN middlebox drops an oversized TLS 1.3 + ML-KEM `ClientHello` with EOF, and both consult `PikPakOkHttpDns` for static gateway fallback IPs.
- A third WebSocket client (pinned to HTTP/1.1 with no request/socket timeout) is created lazily only when opening a `subsrelay` real-time AI subtitle session ([[Subtitles]]) and closed in `PikPakClient.close()`.

On Apple platforms the per-host connection cap is configured through Darwin. You may pass your own clients:

```kotlin
PikPakClient(account, password, httpClient = myApiClient, cdnHttpClient = PikPakClient.tunedCdnClient())
```

A client you pass must not install **ContentNegotiation** (it adds an `Accept: application/json` the CDN answers with 406) or **HttpRequestRetry** (it compounds with the SDK's own retry). App-wide clients usually have both; give the SDK its own. An injected `httpClient` is reused for the CDN unless `cdnHttpClient` is passed too, which costs the per-host tuning and socket telemetry — hence `tunedCdnClient()`. You own the lifecycle of clients you pass.

## Tuning

| Parameter | Default | Meaning |
| --- | --- | --- |
| `rateLimiter` | 20 per second, burst 24 (`RateLimiter.default()`) | API calls only; the CDN is not rate limited. Supports `withApiPriority(priority)` queue preemption and reserves 8 tokens from background scans. Share one instance across clients to share a budget. |
| `retryPolicy` | 3 attempts, 200 ms doubling to at most 5 s, no jitter | See [[Errors and Retries]]. |
| `connectionBudget` | 8 | Connections one file reads over. The CDN refuses a ninth on one signed link. |
| `accountConnectionBudget` | 16 | Connections across every file of the account. See [[Measurements]] before raising it. |
| `domain` | `PikPakDomain.MYPIKPAK_COM` | Root domain of the API. Also a `var`; see [Root domains and DNS fallback](#root-domains-and-dns-fallback). |
| `steerEdgeHosts` | `true` | Lets reads move off a steerable CDN host measured to be silent, stalled, or slower than a sibling. See [[Playback]] and [[Original Link Pools]]. |
| `concurrentAcceleration` | `true` | Enables multi-connection range reads (`ConcurrencyMode.Adaptive` vs `ConcurrencyMode.Serial`). Also a `var` (`client.concurrentAcceleration` / `client.concurrencyMode`); when `false`, each open file or download uses a single sequential range connection while keeping priorities, rate shaping and host health intact. |
| `downloadLimiter` | `BandwidthLimiter()` (unlimited) | Shared download rate ceiling across caches; also exposed as `client.downloadBytesPerSecond`. |
| `transportMemoryBudgetBytes` | `64 MiB` (`DEFAULT_TRANSPORT_MEMORY_BUDGET_BYTES`) | Shared budget across the client's caches for resident blocks, persistence queues and active pump pages (`transportMemoryUsedBytes`, `transportMemoryPeakBytes`). Adjustable at runtime via `setTransportMemoryBudgetBytes(bytes)`. |

Additional runtime properties on `PikPakClient`:

- `autoLeaseBudget` (`true` by default): sets `leaseBudget` to 90 % of the account's remaining storage the first time `getQuota()` reports a positive limit while `leaseBudget` is null.
- `reconcileAccountStateInBackground` (`true` when the SDK owns `httpClient`): reconciles `quotaFlow` and `transferQuotaFlow` in the background after mutations and transfers once observed.

`RateLimiter()` retains its conservative 5-per-second budget and burst of 5. A caller that has checked its account and workload can opt into `RateLimiter(64, 60.0)` for a burst of 64 and 60 API calls per second. This is not the SDK default or a guaranteed server allowance.

On a slow line, lower `accountConnectionBudget` to about the bandwidth divided by 0.8 MB/s: past what the line carries, more connections only make each one slower, and the slowest ones much slower.

## Root domains and DNS fallback

PikPak's API answers under four roots — `mypikpak.com`, `mypikpak.net`, `pikpak.me`, `pikpakdrive.com` — the same four its own web client knows. They reach the same service and accept the same tokens, and differ only in what a network can see: the name in DNS, the TLS SNI and the Host header, and for the API hosts the address DNS returns. A network that filters or shapes by name or address may treat one root worse than another, so a client may want to switch.

```kotlin
val probe = client.probeDomain(PikPakDomain.MYPIKPAK_NET)   // measures, does not switch
if (probe.usable) client.domain = PikPakDomain.MYPIKPAK_NET  // next API request goes there

client.fetchHighAvailabilityConfig()                         // refreshes static DNS fallback IPs
val reachable = client.probeGateway204()                     // lightweight GET /generate_204 check
```

- **Switching at runtime** takes effect on the next API request. The session carries over. Links already minted keep their root and stay valid until they expire, so a read in progress is not disturbed; links minted afterwards come back under the new root on their own.
- **What moves:** `api-drive.*`, `user.*` and `api-dav.*`, so every API call, token refresh, captcha refresh and WebDAV setting call. The captcha actions keep naming `user.mypikpak.com`: they are strings the server signs, not addresses. Share-link parsing recognises `mypikpak.com` only. OSS upload endpoints returned under `upload-*.pikpakdrive.com` (never published in public DNS) are automatically rewritten to `.mypikpak.com` ([[Uploads and Offline Tasks]]).
- **`probeDomain`** opens a fresh connection to `api-drive.<root>`, sends one request, sends it again on the same connection, then sends one to `user.<root>`. The requests carry no token — no rate-limit token, no captcha, no effect on the session — and the root counts as usable only if both hosts answer the way PikPak's gateway answers an unauthenticated call (HTTP 401, `error_code` 16). A captive portal or another service behind a valid wildcard certificate fails that. `DomainProbe` carries `usable`, `firstRequest` (lookup, TCP, TLS and one exchange), `warmRequest` (one exchange on the open connection) and `failure`.
- **`fetchHighAvailabilityConfig`** queries PikPak's `/config/v1/high_availability` table across the official config origins (`dl.pikpak.io`, `config.mypikpak.com`, `config.mypikpak.net`, `config.pikpak.me`) and updates the process-wide `PikPakDnsFallback` table used by the SDK's OkHttp DNS resolver when system DNS fails (`UnknownHostException`), returns bogon/loopback addresses, or resolves to carrier-blocked gateway IPs.
- **The SDK picks no root automatically.** Nothing runs in the background unless called; choosing a root, and when, is the caller's.

The SDK never asks PikPak's region check (`access.<root>`); see [[Measurements]].
