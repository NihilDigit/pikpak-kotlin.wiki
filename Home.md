# pikpak-kotlin

A Kotlin Multiplatform SDK for [PikPak](https://mypikpak.com/) cloud storage: every endpoint a `suspend` extension function on `PikPakClient`, with session persistence, password and RFC 8628 browser/Google device authorization, token refresh, captcha re-authentication, retry, priority-ordered rate limiting, content hashing, OSS upload signing and account-state projection handled inside, and a demand-driven VFS playback stack that reads a remote file at any offset over as many connections as PikPak allows.

This wiki is the SDK's documentation beyond the README: how the pieces fit, what PikPak was measured to do, and why the code is shaped the way it is. The measurements are the part to keep. Each is dated, and a statement marked **Fact** is a measured property of PikPak — change the code around it freely, but do not contradict it without measuring again.

## Pages

**Using the SDK**

- [[Getting Started]] — installing, building a client, sessions, password & browser/Google device authorization (RFC 8628), budgets, root domains and DNS fallback
- [[Best Practices]] — what works, learned building a real client on it, with the reasons
- [[Playback]] — reading a file: `TransferDemand`, `ReadTicket`, `PikPakFileCache`, handles, leases, prefetch, downloads, disk caching
- [[Original Link Pools]] — original-media preference, CDN service pools, candidate host rewriting and concurrency modes
- [[Subtitles]] — cloud subtitle index (`/oracle/subtitle`) and `subsrelay` real-time AI subtitle WebSocket sessions
- [[Magnets and Instant Create]] — from a magnet to a playable file in about a second, without an offline task
- [[Drive Operations]] — account state flows, files, folders, trash, stars, search, shares, play history, archives
- [[Delta Sync]] — incremental file-change streams, server watermarks, batch task completion and `batchGetFileDetails`
- [[Uploads and Offline Tasks]] — resumable uploads, content hashes, offline downloads and pruning
- [[Errors and Retries]] — what throws what, rate-limiter priorities, and what the client retries on its own

**Understanding it**

- [[Architecture]] — the layers, the request and VFS transport invariants, and the known design debts
- [[Measurements]] — connection limits, throughput, edge hosts, cold vs warm RTT, root domains, delta watermarks, all dated
- [[History]] — features that were removed and designs that were tried, so they are not tried again

**Working on it**

- [[Development]] — tests, deterministic simulations, live probes, platform checks, releasing, keeping this wiki current

## Built with it

**[Piko](https://github.com/NihilDigit/piko)** — a PikPak client for Android, Windows, macOS and Linux, by the same author. Its player streams through this SDK behind a loopback proxy using per-request `ReadTicket`s over a session `TransferDemand`, its random-clip feed prefetches bounded 720P TS slices in play order and keeps clip heads on disk, and it covers SQLite delta indexing, downloads, resumable uploads, magnets and offline packs, shares and archives. Most of [[Best Practices]] was learned there, and its source is a working example of every page here.

## Versions

This wiki describes **3.2.0** (`main`). It is updated as part of every release; a page that disagrees with the code is a bug in the page.
