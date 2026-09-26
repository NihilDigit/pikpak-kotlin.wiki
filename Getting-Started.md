# Getting Started

## Installing

```kotlin
repositories { mavenCentral() }
dependencies {
    implementation("io.github.nihildigit:pikpak-kotlin:1.0.0")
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

The primary constructor takes a password *supplier* rather than a password. It is called only when a full sign-in is needed — never on a cached session or a refresh — so an app that keeps the password in a keychain, or asks the user, never holds it for the client's lifetime:

```kotlin
PikPakClient(account, passwordSupplier = { keychain.read(account) ?: askUser() }, sessionStore = store)
```

## Sessions

A session is an access token, a refresh token, the user id and an expiry. It persists through a `SessionStore`:

- `FileSessionStore()` — the default on the JVM and iOS. One JSON file per account under `$XDG_CONFIG_HOME/pikpak-kotlin` or `~/.config/pikpak-kotlin`, named by the MD5 of the account so the file name does not reveal it. Written to a temporary file and moved into place, so a crash cannot leave half a session.
- **Android has no default.** `user.home` is the process root there and not writable; a `PikPakClient` or `FileSessionStore` built with the defaults throws at construction, naming what to pass instead: `FileSessionStore(dir = Path(context.filesDir.absolutePath, "pikpak-kotlin"))`.
- `InMemorySessionStore()` — process lifetime only.
- Your own: three suspend functions, `load`, `save`, `clear`.

Losing the session is not harmless: the refresh token lives nowhere else, and without it the next start signs in with the password. A store that fails to save therefore fails the login, rather than leaving the session in memory only.

`Session.toString()` leaves both tokens out, so a session printed into a log or a crash report does not hand the account over.

## Logging in

`client.login()` is optional: every API call logs in first when it has no usable session. Both go down the same ladder, cheapest first:

1. the in-memory session, if it has not reached its expiry;
2. the stored one — another process sharing the store may have rotated it;
3. a refresh with each refresh token on hand;
4. a password sign-in, once.

A refresh token the server calls dead (`error_code` 4126) is cleared from memory and the store *before* the sign-in, so a sign-in that then fails does not leave a dead token to be retried on every start. What reaches the caller is the sign-in's outcome; `isRefreshTokenInvalid` is never thrown from `login()`.

The expiry is set a few minutes before the server's own when the token arrives, and a request made after it refreshes first, so no request goes out on a token about to lapse. A 401 anyway re-authenticates and retries once. See [[Errors and Retries]] for captcha handling.

`logout()` drops the session from memory and the store, and the captcha token with it.

## Injected HTTP clients

By default the SDK builds two clients: one for the JSON API and one for the CDN and OSS, tuned per platform to allow as many connections per host as the account budget. You may pass your own:

```kotlin
PikPakClient(account, password, httpClient = myApiClient, cdnHttpClient = PikPakClient.tunedCdnClient())
```

A client you pass must not install **ContentNegotiation** (it adds an `Accept: application/json` the CDN answers with 406) or **HttpRequestRetry** (it compounds with the SDK's own retry). App-wide clients usually have both; give the SDK its own. An injected `httpClient` is reused for the CDN unless `cdnHttpClient` is passed too, which costs the per-host tuning — hence `tunedCdnClient()`. You own the lifecycle of clients you pass.

## Tuning

| Parameter | Default | Meaning |
| --- | --- | --- |
| `rateLimiter` | 5 per second, burst 5 | API calls only; the CDN is not rate limited. Share one instance across clients to share a budget. |
| `retryPolicy` | 3 attempts, 200 ms doubling to at most 5 s, no jitter | See [[Errors and Retries]]. |
| `connectionBudget` | 8 | Connections one file reads over. The CDN refuses a ninth on one link. |
| `accountConnectionBudget` | 16 | Connections across every file of the account. See [[Measurements]] before raising it. |

On a slow line, lower `accountConnectionBudget` to about the bandwidth divided by 0.8 MB/s: past what the line carries, more connections only make each one slower, and the slowest ones much slower.
