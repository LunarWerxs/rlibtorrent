<div align="center">

# rlibtorrent

### Native Rust BitTorrent engine and SDK powering [rbittorrent](https://github.com/LunarWerxs/rbittorrent).

Built from scratch to replace `libtorrent` for desktop, server, NAS, and embedded workloads: fast at 10,000+ torrents with tiny memory usage.

[![Built with Rust](https://img.shields.io/badge/Rust-DEA584?logo=rust&logoColor=222)](https://rlib.lunarwerx.com/)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-0078D6)](https://rlib.lunarwerx.com/)
[![License](https://img.shields.io/badge/license-Proprietary-blue)](#licensing)
[![Stars](https://img.shields.io/github/stars/LunarWerxs/rlibtorrent?color=f6b02e)](https://github.com/LunarWerxs/rlibtorrent/stargazers)
[![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)

[Website](https://rlib.lunarwerx.com/)
· [rbittorrent](https://github.com/LunarWerxs/rbittorrent)
· [Benchmarks](https://rbt.lunarwerx.com/#race)
· [Test method](https://rbt.lunarwerx.com/method)
· [Report an issue](https://github.com/LunarWerxs/rlibtorrent/issues)

</div>

## TL;DR

- **Full BitTorrent protocol stack:** v1/v2 metainfo and magnet parsing, HTTP/HTTPS/UDP trackers, DHT, PeX, LSD, and private-tracker isolation.
- **Transport & encryption:** TCP and uTP with pacing, MSE/PE encryption, and port mapping.
- **Fast storage & verification:** Adaptive write-burst buffering for transient disk stalls, fast resume, and SHA-1/SHA-256 verification tuned for both SSD and spinning disks.
- **10,000+ torrent scale:** Low idle memory and CPU, chunked restore, lazy clock allocation, and single-digit millisecond catalog list queries.
- **SDK & bindings:** Modular Rust crates, qBittorrent-compatible Web API layer, events/metrics/control APIs, and C/C++ bindings.

## Verified Benchmarks

<details>
<summary>Speed and memory, measured</summary>

Measured inside **[rbittorrent](https://github.com/LunarWerxs/rbittorrent)**; full raw CSVs and scripts are published at **[rbt.lunarwerx.com/#race](https://rbt.lunarwerx.com/#race)** ([test method](https://rbt.lunarwerx.com/method)):

- **Linux five-client campaign (Ubuntu 24.04):** Leads **21 of 28** measures vs qBittorrent, Transmission, Deluge, and rTorrent (zero errors/timeouts across all five clients).
  - 10,000-torrent idle memory: **63.6 MiB** · List fetch: **3.1 ms** · 512 MiB seeding goodput: **149.1 MB/s**
- **Windows 10,000-torrent campaign (Windows Server 2025):** Leads **9 of 12** measures vs qBittorrent, Transmission, and Deluge.
  - Idle memory: **74.9 MiB** · List fetch: **2.7 ms** · Full 10k restart: **1.02 s**
- **Windows paired comparisons:** **149 of 150** wins (**140 of 150** targets met), including **2.38×** qBittorrent's median download speed on public swarms.

</details>

## Storefront Note

This repository hosts public documentation, licensing, benchmarks, and the issue tracker for `rlibtorrent`. The engine source code stays private. For end-user installers and web/desktop UI issues, visit **[LunarWerxs/rbittorrent](https://github.com/LunarWerxs/rbittorrent)**.

## Licensing

- **Proprietary, All Rights Reserved** by **LunarWerx LLC**: see [LICENSE](LICENSE).
- Free for personal and qualified non-profit use when run inside official `rbittorrent` builds.
- Commercial SDK, OEM, seedbox, and enterprise licensing: see [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md) and [rbt.lunarwerx.com/business](https://rbt.lunarwerx.com/business).
- Third-party components: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
