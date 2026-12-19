# Third-party notices

This file records notices for any third-party code, tests, fixtures, or algorithms actually
adapted into this repository.

External dependencies pulled in through Cargo (as opposed to code copied into this repository)
are policed by [`deny.toml`](deny.toml) (licenses, advisories, sources), not here. This file is
specifically for source, tests, or fixtures that were copied or adapted, not for ordinary crate
dependencies.

## Adapted code

| Source project | Original license | Copyright | File(s) in this repository | Modifications | Notes |
|---|---|---|---|---|---|
| _(none in this repository)_ | | | | | The adapted 7z reader (`vendor/sevenz-rust2`) and its fixture moved to [`LunarWerxs/rlibusenet`](https://github.com/LunarWerxs/rlibusenet) with ENG-12 (2026-09-18); its `docs/THIRD_PARTY_NOTICES.md` carries those rows now. |

## Data

| Data | Provider | License | Where it is used |
|---|---|---|---|
| IP to Country Lite database | [DB-IP.com](https://db-ip.com) | [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) | Downloaded at run time (not shipped in this repository) to show each peer's country; the file is `GeoDB/dbip-country-lite.mmdb` under the data directory. Attribution: "IP Geolocation by DB-IP" (https://db-ip.com). |
| Country names | Unicode CLDR English locale data (release 46.1, `common/main/en.xml`) | [Unicode License v3](https://www.unicode.org/license.txt) | The English country names in `crates/rlibtorrent-daemon/src/geoip/names.rs`. |

## Requirement for future entries

Any code, test or fixture adapted from a third-party project must add a row here before it
lands, with:

- The original project and the exact source location (repository, commit, file path).
- The original license text or a precise reference to it.
- The original copyright notice.
- A description of what was adapted and what was changed.

qBittorrent (GPL family) may never be copied into this repository.
libtorrent-rasterbar (BSD 3-Clause) and rqbit (Apache-2.0) may be inspected under their
licenses; adaptation from either still requires an entry here, plus the required
license/attribution/patent conditions each license imposes.
