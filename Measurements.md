# Measurements

What PikPak was measured to do, with dates. Code may change around a **Fact**; the fact itself stands until measured again. The probes that produced most of these are in `src/jvmTest` and are opt-in; see [[Development]].

## First-party RFC 8628 device authorization vs Connected Apps 25 % transfer subquota, and Google OAuth redirect boundaries (2026-11-12)

Measured against PikPak's production web bundles (`9169.50af8986.js`, `2767.a8db978d.js`, `/auth` `pikpak-ssr-production-11-9-2026`), Windows client (`2.15.5.5917`), Android APK (`com.pikcloud.pikpak` `2.5.0 / 10287`), anonymous endpoint probes, and an end-to-end Google sign-in in the user's default system browser.

- **Fact, 2026-11-12. Connected Apps share a 25 % transfer subquota and cannot substitute for a first-party session.** Third-party Public OAuth clients (`developer.pikpak.ai`, `third_party`), MCP/DCR clients, official CLI tokens (`first_part / cli`), Personal Access Tokens, and WebDAV are all classified by PikPak as **Connected Apps**, sharing **25 % of the account's monthly transfer quota** across cloud download, downstream, and upload plus a daily downstream cap resetting at `00:00 SGT` (*"Connected Apps share 25% of your transfer quota… Your PikPak app continues to work normally"*). Hitting that subquota blocks uploads and new cloud downloads on Connected Apps while first-party clients (`YNxT9w7GMdWvEOKa`, `YvtoWO6GNHiuCl7x`) continue with 100 % of the account's quota and full `/drive/v1` access.
- **Fact, 2026-11-12. PikPak's Google OAuth client (`1016306462377-gacp3qbg1hp8ei82510fnmfgv1ug0oio.apps.googleusercontent.com`) rejects non-`mypikpak.com` callbacks and embedded WebViews.**
  - `GET https://user.mypikpak.com/v1/auth/provider/uri` returns the exact same Google Web client ID for Web (`YUMx5nI8ZU8Ap8pm`), Desktop (`YvtoWO6GNHiuCl7x`), and Android (`YNxT9w7GMdWvEOKa`). Rewriting `redirect_uri` to a localhost loopback callback returns Google HTTP `400 redirect_uri_mismatch`; rewriting it to a custom URI scheme returns Google HTTP `400 invalid_request`.
  - Opening Google sign-in inside an embedded WebView, CEF, or automated browser triggers Google `403 disallowed_useragent`. Browser sign-in must always open the user's system default browser (or Android Custom Tabs) on `https://mypikpak.com/auth`.
- **Fact, 2026-11-12. First-party Android `YNxT9w7GMdWvEOKa` supports RFC 8628 device authorization end to end with native refresh and zero subquota penalty.**
  1. `POST https://user.mypikpak.com/v1/auth/device/code` with `{"client_id":"YNxT9w7GMdWvEOKa","scope":"user pan offline"}` issues `device_code` and `user_code`.
  2. Opening `https://mypikpak.com/auth?type=google&init=1&origin=<double-RFC3986-encoded https://mypikpak.com/drive/qr-login?client_id=YNxT9w7GMdWvEOKa&scope=user%20pan%20offline&user_code=...&platform=Piko>` in the user's default browser jumps straight to Google account selection, signs into `mypikpak.com`, redirects to `/drive/qr-login`, and confirms with one click.
  3. Polling `POST /v1/auth/token` (`grant_type = urn:ietf:params:oauth:grant-type:device_code`) returns pending (`error_code = 4050` / `authorization_pending`) until confirmed, then mints a native first-party session (`jwt_aud = "YNxT9w7GMdWvEOKa"`, `jwt_scope = "user pan offline"`, `expires_in = 7200`) with both `access_token` and `refresh_token`.
  4. Subsequent `POST /v1/auth/token` (`grant_type = refresh_token`) with the existing Android `CLIENT_ID` + `CLIENT_SECRET` returns `200 OK` and rotates `refresh_token` normally; `GET /drive/v1/about`, `GET /v1/user/me` (`providers: [{"id":"google.com",...}]`), `GET /session/v1/clients` (`this_client_in_connected_apps: false`, `this_jti_in_connected_apps: false`), and `GET /vip/v1/quantity/list?type=transfer` (`this_client_in_transfer_subquota: false`) all succeed with full first-party privileges.

## Multi-exit cold handshake vs pooled RTT, and `dl-a10b` sharded storage (2026-11-12)

Measured on a physical Android device (`PKG110`) streaming real 1080p MKV (`1.4–2.7 GiB`) and 720P TS clips across four network routes: **Direct US**, **US IEPL**, **JP proxy**, and **SG IEPL**.

- **Fact, 2026-11-12. Cold TCP+TLS handshake is 3.5×–5× slower than warm pooled RTT on high-RTT routes.**
  - On **Direct US** and **US IEPL**, opening a fresh TCP+TLS connection to `dl-z01a-*` took **1.45–2.18 s** to first byte, while a warm pooled HTTP/1.1 connection on the exact same host answered in **403–468 ms**.
  - On **SG IEPL**, cold TCP+TLS took **380–500 ms** and warm pooled HTTP/1.1 answered in **128–251 ms** (sustaining **6.13 MiB/s** steady streaming, **1.03 s** seek recovery across a `2.7 GiB` file, and **145–215 ms** first frame on Clips).
  - Consequence: recording warm and cold first-byte latencies into a single `HostHealth` distribution caused two failures on US routes — once warm samples accumulated (`~430 ms`), the combined P90 header deadline (`~1.7 s`) cut off healthy cold TLS handshakes (`1.8–2.18 s`) opened during 4-way fan-out, and `RecoveryPolicy` underestimated `T_replace` on unpooled sibling hosts by ~1.3 s, triggering premature `OptimizedReplacement`. `HostHealth` now separates warm (`connectionReused == true`) and cold (`connectionReused == false`) TTFB samples both per host and account-wide.
- **Fact, 2026-11-12. `dl-a10b-*` (`1500+` nodes) is content-sharded cold/archive storage and cannot be rewritten across sibling hostnames.** Rewriting a signed link minted on `dl-a10b-0263` to an unverified sibling `dl-a10b-1356` returned `HTTP 206` headers followed immediately by a **0-byte body (`EOFException`)**, whereas the original `dl-a10b-0263` host served the full range cleanly. Unlike front-end `dl-z01a-*` edge proxies, each `dl-a10b-*` node holds specific content shards. Cross-host URL rewriting and `HostHealth` candidate harvesting are therefore disabled for `dl-a10b-*`.

## `dl-z01a` burst-then-throttle cliff, `FETCH` vs `batchGet`, and 720P TS anatomy (2026-11-10)

Measured across nine routes (five IEPL lines in SG, HK, JP, US, TW and four Hysteria2 / Cloudflare WS proxy exits) bound directly to the physical interface with DoH resolution on a 318 MiB 1080p MKV (`1837 kbps`, `1420 s`) and its 1080P/720P/480P MPEG-TS transcodes.

- **Fact, 2026-11-10. Congested `dl-z01a-*` media nodes grant a `128–256 KiB` fast initial burst and throttle or stall wider ranges.** On `dl-z01a-0026`, `-0027`, `-0053`, and `-0054`, a single `4 MiB` `Range` request delivered `0 -> 256 KiB` in `0.94–1.12 s` (`1.7–2.6 MiB/s`), collapsed to `83–95 KiB/s` across `256 -> 512 KiB`, and died completely with `SocketTimeoutException` between `0.96 MiB` and `3.4 MiB` (`48–52 s`). Across all nine routes, `4 × 128–256 KiB` parallel stripes succeeded everywhere while `8 × 1 MiB` failed `8/8` on every ordinary proxy exit and `3/8` even on SG IEPL (`dl-z01a-0055`). Non-durable `BlockCache` fetches are therefore capped at `4` slots (`1 MiB`) and ramp progressively (`256 KiB -> 512 KiB -> 1 MiB`).
- **Fact, 2026-11-10. `dl-z01a-*` accepts download, original-media, and transcode signatures interchangeably across the cluster, with a 17×–100× spread between nodes.** Within the same `FileDetail`, `octetStream` consistently landed on `dl-z01a-0041..0050` while `medias` landed on `0026, 0027, 0051..0055, 0063, 0064`. Rewriting an `Origin-media` or `720P` transcode URL from `0026`/`0053` (`21–135 KiB/s`) onto the same detail's `octetStream` host `0042` served identical `206` bytes in `111–395 ms` (`648–2306 KiB/s`).
- **Fact, 2026-11-10. `usage=FETCH` omits `medias`, while `files:batchGet` (`usage=PLAY`) mints 100 full details at `~130 ms` per video.**
  - `getFile(id, usage = "FETCH")` answers in `205–470 ms` with `links["application/octet-stream"]` (`ms=5242880`, or `2097152` on Cloudflare exits) and **`medias = []`**.
  - Single `getFile(id, usage = null)` returns full `Original`, `1080P`, `720P`, and `480P` variants in `1.95–3.60 s`.
  - `GET /drive/v1/files:batchGet` (`batchGetFileDetails(ids, usage = "PLAY")`, up to 100 repeated `ids` per call) returns full `medias` and `links` for 100 videos in **`~13.0 s`** (`~130 ms` per video, 15×–27× faster than single lookups).
  - A prefetched `FETCH` detail must never satisfy an ordinary `getFile(id)` call, or callers misclassify files as having no transcodes.
- **Fact, 2026-11-10. Cloud `720P` MPEG-TS transcodes use a fixed 250-frame GOP and repeat `PAT/PMT` every ~7.6 KiB.** H.264 High + AAC at `~800 kbps` (`~100 KiB/s`, `8–14 s` per MiB); IDR keyframes every `250` frames (`8.3–10.4 s`, `600 KiB–1 MiB`); `PAT` (`0x0000`) + `PMT` (`0x1000`) every ~41 TS packets (`~7.6 KiB`). Any `188`-byte-aligned `1 MiB` slice (`4 × 256 KiB` stripes) locks onto `PAT/PMT` within `7.6 KiB` and spans at least one IDR keyframe without needing `moov` header/trailer seeks.

## Live pagination watermark (2026-11-10)

The Piko `sync-probe` reused the development session and created only isolated empty folders, all moved to trash afterwards. A request with `limit=2` returned 400 rows; the probe created 403 children to exercise a real page boundary.

The first page contained 400 rows. Its `sync_time` matched the last row's `db_modify_time` (`2026-11-10T00:14:38.891+08:00`). Between pages the probe renamed an already-read row, renamed an unread row, and created another child. The final page contained five rows, including the updated already-read row, with watermark `2026-11-10T00:14:40.469+08:00`. The merged 404 children matched batch details. Replaying from the first watermark returned five rows; replaying from the last returned none. Neither replay lost a tested mutation. A second run used bounded four-way creation, explicitly verified that batch details returned all 404 ids, and reproduced the same counts (`2026-11-10T00:30:59.145+08:00` and `2026-11-10T00:31:02.694+08:00`).

This supports committing the terminal scan watermark after all pages succeed rather than treating `sync_time` as response wall-clock time. Page size is a hint, not a cap; callers must consume every returned row and follow page tokens.

## File delta protocol (2026-11-07)

The official desktop bundle and `IncrementalSyncProbeTest` establish the `parent_id=*`, `with_audit=true`, completed-phase listing protocol (`consumeFileChanges` in [[Delta Sync]]). `modified_time.gt` observes `params.db_modify_time`; it must not be combined with `trashed=false` when consuming removals. Stars appear in `tags`. Permanent deletion also produces trashed rows in this stream, so a trashed row alone does not distinguish recycle-bin trash from permanent deletion. All five batch write endpoints return server task IDs (`500` IDs per call in the official client); awaiting those tasks closes the window where an immediate read saw pending mutations.

## Dead `upload-*.pikpakdrive.com` OSS hostnames (2026-11-02)

**Fact, 2026-11-02.** When `POST /drive/v1/files` is called through `api-drive.pikpakdrive.com`, the gateway rewrites the root domain of `resumable.params.endpoint` to `upload-*.pikpakdrive.com`, which is unpublished in public DNS (`NXDOMAIN` worldwide). The corresponding `upload-*.mypikpak.com` CNAMEs point to the exact same `ap-southeast-1` Aliyun OSS ingress, and OSS v1 `Authorization` signatures do not sign `Host`, so rewriting `.pikpakdrive.com` to `.mypikpak.com` restores multipart initiation, part uploads, and completion transparently.

## Connection limits

**Fact.** One signed link accepts **8** concurrent connections and answers the ninth with 503, the excess matching n − 8 exactly. Two different links get 8 each, so the cap is per link or per edge host, not per client. Measured 2026-09-02 and again 2026-09-10.

**Fact.** A second, wider limit applies per **account**, not per host.

- 2026-09-10, a 54-file pack over 12 edge hosts: 16 concurrent connections admitted with no refusal; 32, 64 and 96 requested all settled at exactly 20 admitted. The excess was refused two ways — 503, and a TLS handshake dropped before any status line. Caveat: an earlier run without cooldown between rungs saw 16 refused, because the CDN keeps counting a connection for a while after the client drops it; with 45 s between rungs 16 passed cleanly.
- 2026-09-26, 720P transcodes of 12 files: 8 and 16 requested were all admitted; 24, 32 and 40 requested got 11, 13 and 9, the rest answered 503. Past the limit, asking for more got *fewer* — overshooting costs connections rather than merely wasting requests.

Hence `DEFAULT_ACCOUNT_CONNECTION_BUDGET = 16`: the largest round number under the ceiling, and it splits into playback holding 8 on one file while something else holds 8 on another. `SignedUrlGates` enforces the 8-connection cap per signed path+signature across all readers on the client.

## Throughput

**Fact.** Per-connection throughput is bounded by the round trip and per-node shaping, not by an account-wide server rate cap. An Amsterdam host that itself reaches 100 Mbit/s delivered 200 KB/s per connection to a client in China, while a Hong Kong line saturated on one connection — same account, same files. Two independent readings land near a 64 KB window (320 KB/s × 200 ms, 200 KB/s × 250 ms): the no-window-scaling ceiling.

Consequences:

- Parallel `256 KiB` stripes across multiple connections (4 for interactive playback read-ahead, up to 8 for durable downloads) are the lever, not multi-megabyte single-connection ranges (see 2026-11-10 above).
- Connection count does **not** run hill-climbing experiments (`4 -> 6 -> 8`): single-connection and short-window samples swing wildly on congested routes, and estimating low from noisy first-byte samples hurts exactly the high-RTT lines fan-out exists to rescue (`ConcurrencyMode.Adaptive` uses the deterministic cap unless `concurrentAcceleration = false` selects `Serial`).

**Fact.** On a deliberately throttled link (2026-09-11), alternating one connection against eight on the same file, three rounds: ×4.7, ×4.7, ×5.7 — mean 0.27 MB/s against 1.34 MB/s. A 2 MiB download: 7077 ms against 2228 ms, ×3.2, lower because 2 MiB is too short to amortise the detail lookup and the TLS handshake. Playback on that link: first byte of a cold open 4.18 s, steady state 2.35 MB/s, a seek to mid-file 2.79 s. Alternating matters: single-connection samples on that link ranged 0.18 to 0.95 MB/s within one run.

**Fact.** On a fast route (2026-09-26, through a proxy): one file over 8 connections 6.77 MB/s; the account's total stayed at 6.1–6.8 MB/s however many files shared it — the line, not PikPak, was the limit.

## Edge hosts

**Fact, 2026-09-26.** Each link names an edge host picked per mint (`dl-z01a-00xx`, `dl-a10b-xxxx`). A healthy host on a nearby route answers response headers in **300–500 ms**, with eight requests in flight. A host that stops answering does so for every request — a minute later the socket times out — and one that cuts transfers short does it again on retry.

The 2026-09-28 measurements below ran on one Windows machine in two ways: through a fake-ip TUN proxy (mihomo, Singapore exit), which re-dials every connection by its SNI, and **direct** on a China Telecom line in Hebei, by binding sockets to the physical interface and resolving over DNS-over-HTTPS, between 16:00 and 18:00 local time. `MirrorProbeTest` reproduces them ([[Development]]).

**Fact, 2026-09-28. A `dl-z01a` link is not bound to its host.** The same path and query sent to another `dl-z01a` host returned the same bytes (SHA-256 compared on a 64 KiB range): 20 of 26 `dl-z01a` hosts through the proxy, 21 direct; the rest failed the TLS handshake or reset the connection (`0059`–`0062` both ways, `0055` through the proxy only). A tampered signature got 403 on the link's own host, so the signature is checked — it just does not cover the host. Changing only the root domain of a link's host (`dl-z01a-0044.mypikpak.net`) also served it: same addresses, same bytes. (For `dl-a10b`, see 2026-10-05 and the 2026-11-12 sharded-storage correction above.)

**Fact, 2026-09-28. Minting again does not reach the pool.** Twelve mints of one 1.4 GiB file named only four hosts, the same four in two runs (`dl-z01a-0014`, `-0042`, `-0044`, `-0046`). A slow host outside that set is never escaped by re-minting, nor one inside it reliably.

**Fact, 2026-09-28. Host speed depends on the route, not only the host.** One connection, two passes in opposite order, 3 MiB per sample, capped at 6 s:

| | Most hosts | `dl-z01a-0053`, `-0054` | Eight connections |
| --- | --- | --- | --- |
| Through the proxy | 18 hosts at 3.2–7.2 MB/s | 0.17 MB/s in both passes | 8.84 MB/s on a fast host, 1.28 MB/s on `0053` |
| Direct | 0.03–0.14 MB/s | the two fastest (1.38 then 0.06, 0.27 then 0.07) | 0.69 MB/s on `0053`, 0.30 MB/s on `0041` |

The two hosts slowest through the proxy were among the fastest direct. A hardcoded list of good hosts would be wrong for someone; steering has to measure on the client's own line.

**Fact, 2026-09-28. Steering, end to end.** Eight background reads of 1 MiB, through the proxy, on a link pinned to `dl-z01a-0053`: with steering off, 24–56 MiB in 60 s (0.38 and 0.93 MB/s in two runs), all from `0053`. With steering on, 96 MiB in 29.3 s (3.27 MB/s): 24 MiB from `0053` before moving, the rest from `0014` and `0015`.

The 2026-10-05 measurements below ran on the same machine and line, direct in the same way, between 21:00 and 23:00 local time, the evening peak.

**Fact, 2026-10-05. On the direct line the handshake is the wait, not the host.** TCP connect to a `dl-z01a` host took 0.37 s, one round trip. The TLS handshake after it took 0.8–5 s, and a new connection got its first byte after 1.4–5.8 s with eight opened at once, two in sixteen under 2 s. A pooled connection on the same host answered in 0.4 s. Each connection then carried 20–60 KB/s whether new or pooled, about 250 KB/s for eight. A fixed 2 s first-response deadline cut off most new connections there.

**Fact, 2026-10-05. The deadline, end to end.** 6 MiB in 256 KiB blocks, eight concurrent reads, direct. With the fixed 2 s deadline (2.0.0), two runs: 3.75 MiB delivered in 49 s and 42 s, 72–77 of about 90 attempts cut off, 9 of 24 blocks failed, 12 hosts tried. With the deadline fitted to the line: all 6 MiB in 24 s (256 KB/s), 3 of 27 attempts cut off, none failed, one host. Through the proxy, 16 MiB took 1.9–2.4 s with either and no attempt failed.

**Fact, 2026-10-05.** The edge hosts serve the same signed link over plain HTTP on port 80. Direct, first byte after 0.75 s against 2–6 s over HTTPS, and the same 35 KB/s per connection either way. None of the hosts has an AAAA record, an HTTPS record or an `alt-svc` header: no IPv6, ECH or HTTP/3 to try.

**Fact, 2026-10-05 (superseded for `dl-a10b` sibling rewriting by 2026-11-12 above).** Sending a `dl-z01a` link's path and query to `dl-a10b-0860.mypikpak.net` answered 302 to another `dl-a10b` host, though two early requests returned an empty body; on 2026-11-12, rewriting a native `dl-a10b` link directly across sibling `dl-a10b` hosts consistently returned `206` with a 0-byte body (`EOFException`) whenever the target node did not hold that shard, so `dl-a10b` hosts are never rewritten.

## WebDAV

**Fact, 2026-10-05.** The settings live under `https://api-dav.<root>/webdav/v1` (`applications`, `toggle-enable`, `application`, `renew-password`), on all four roots, and accept the drive API's access token. A premium account had WebDAV on with one client; a free account had it off, and the web client only offers it to premium. Changes that are declined answer 200 with `"success": false`.

**Fact, 2026-10-05.** Applications connect to `dav.pikpak.ai`, or `dav.mypikpak.com` as the alternative, both in Tencent Cloud Singapore: direct, 0.09 s to connect and 0.3 s to the end of TLS. Reading a file there answers 302 to a signed link on `dl-a10b-*.mypikpak.net`, with "optimized for media playback" on, so the bytes still come from the edge hosts and not over that faster route.

## Root domains

**Fact, 2026-09-28.** `api-drive` and `user` under `mypikpak.com`, `mypikpak.net`, `pikpak.me` and `pikpakdrive.com` all resolve (the last two through a CNAME to the apex) — to different addresses per root within one provider's range (`43.160.x`), while an edge host (`dl-z01a-0047`, `dl-a10b-0861`) resolves to the identical addresses under every root — and present a valid wildcard certificate for their own root. The same access token got identical quota, profile and file details under all four; a refresh-token exchange and a captcha refresh succeeded under `mypikpak.net`. A file detail fetched under a root hands out its link under that root (except `upload-*.pikpakdrive.com` on uploads — see 2026-11-02 above). Unauthenticated, both hosts answer HTTP 401 with `error_code` 16 on every root. PikPak's web client lists exactly these four as its API roots.

**Fact, 2026-09-28.** No speed difference between roots, either way: through the proxy, per-root samples on one host ran 3.2–5.8 MB/s with no root ahead in both rounds, and `probeDomain` found every root's warm request at 84–95 ms; direct, every root ran 0.02–0.07 MB/s.

## API addresses

**Fact, 2026-09-28.** A community list of twelve addresses for `api-drive` and `user`, measured direct with the SNI of each host. Every address that answered presented a valid `*.mypikpak.com` certificate, but that was not enough: `8.222.208.40` served `user` and answered 404 for `api-drive` — another service behind the same certificate — and `149.129.129.1` and `149.129.132.58` did not accept a connection. Authenticated `about`, median of five fresh connections: `43.160.168.77`, the address DNS returned, 90 ms connect, 371 ms connect and TLS, 481 ms total; the best listed address, `8.210.96.68`, 55, 266 and 455 ms; the rest 673 ms to 4.6 s. Through the proxy the question has no answer: the proxy re-dials by SNI, so a connection to `1.1.1.1` with PikPak's SNI came back with PikPak's certificate.

## The region check

**Fact, 2026-09-28.** `https://access.<root>/access_controller/v1/area_accessible` answers `accessible: true` with the country for an address it accepts, and for one in mainland China `accessible: false` with a prompt ("PikPak is currently unable to provide services to users in Mainland China…"). PikPak's web client asks it on every route change, for all four roots at once, and shows its block page unless one answers accessible — or all fail, or none answers within five seconds, in which case it lets the user in. It is only that: from the direct line, which it reports as mainland China, the authenticated drive and user APIs, file details, `captcha/init` and ranged CDN reads all answered normally, with no region error anywhere.

## Latency of API calls

- Ordinary `getFile(id, usage = null)`: `1.95–3.6 s` when minting multi-variant `medias` on cold files, down to `~180 ms` when warm; `getFile(id, usage = "FETCH")` (no `medias`): `205–470 ms`; `batchGetFileDetails(ids, usage = "PLAY")` (100 IDs): `~13.0 s` (`~130 ms` per file).
- `resolveMagnet`: 150–314 ms; learning that PikPak does not know a magnet: 146 ms.
- `instantCreate`: about 200 ms.
- Magnet in, first CDN byte out: 1.0–1.2 s on fast routes (`145–215 ms` on pre-sliced 720P TS clips once detail is cached). An offline download of content PikPak already holds: 5–10 s.

## Listing lag

**Fact, 2026-09-27.** A folder listing trails the mutation that changed it. A restored folder took 0.8 s to be listed again; a trash, a move, a rename, a create or a delete showed after 0.1–0.4 s. A listing read immediately after the call can still show the old state, and the live tests poll for it.

## Background requests and playback

**Fact.** On a saturated 50 Mbit/s line across eight connections, background requests of 1 MiB made playback wait up to three seconds for a slot; 512 KiB requests brought the worst wait under one. `SignedUrlGates` and `BlockCache` now combine `inBlockQuantum` (`256 KiB` quantum for equal-priority peers) with `0 ms` cancellation preemption when a higher-priority foreground demand arrives, while keeping throttled background downloads at `<= 2` single-block workers.
