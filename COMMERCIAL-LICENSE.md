# Commercial licensing

`rlibtorrent` is proprietary software owned by **LunarWerx LLC** (All Rights Reserved). It is available under **either**:

1. the free tier in [`LICENSE`](LICENSE), solely for **personal/home non-commercial use** or non-commercial internal use by a **qualified non-profit organization**, or
2. a paid **commercial licence** from LunarWerx LLC for any commercial, business, for-profit, freelance, or government use.

Most individuals running it at home owe nothing.

## Who actually needs the commercial licence

One rule separates them: whether your use is personal/qualified non-profit non-commercial use, or commercial/business/government use.

Under [`LICENSE`](LICENSE), the free tier covers only:

- personal/home use (study, experiment, testing, hobby projects, and private entertainment, with no paid work or commercial advantage); and
- internal non-commercial use by qualified non-profit organizations: registered charities, accredited schools and educational institutions, and non-profit public research institutions.

You do **not** need a commercial licence to:

- compile and run `rlibtorrent`, or embed it in your own personal program, at home for personal non-commercial use;
- study it, experiment with it, test it, or build a non-commercial hobby project on it; or
- run it inside a qualified non-profit charity, school, educational institution, or non-profit public research body for non-commercial purposes.

You **do** need a paid commercial licence for any commercial, business, for-profit, freelance, or government use. The cases that actually come up:

- a seedbox or managed-download provider running it, or a client built on it, for paying customers;
- a company using it as part of how it delivers its own product or service;
- a vendor embedding it in an application, a hardware, NAS, or appliance product that it sells;
- a business running it for its own staff (that is commercial use even though nothing is resold, and it is the case people most often expect to be free — it is not);
- a freelancer or contractor using it for paid work; or
- a government office, agency, or public-sector body.

The same terms cover the Usenet library `rlibusenet`, which this engine depends on and which is licensed the same way in its own repository, and the client `rbittorrent`, which is built on both.

## Why proprietary and not MIT OR Apache-2.0

This repository was `MIT OR Apache-2.0` (ADR-0007) until 2026-09-26. That grant was chosen for adoption, which also meant a permissive engine let anyone build a rival client or paid hosted service on it and owe nothing.

The owner decided (LIC-03, ADR-0047) that the engine takes the product's terms instead: free for personal and qualified non-profit non-commercial use, paid for commercial, business, and government use.

The shift to proprietary licensing landed **before the first release**, while the repository was still private and before any crate was published (ADR-0033), so there is no public release under an earlier grant to keep track of and no version boundary to explain.

## Contributor rights

Dual-tier licensing only works if the project holds sufficient rights to offer the commercial half. Today it does, completely: every line of this repository is LunarWerx LLC's own work, and no outside contribution has ever been merged. Contributor terms must therefore be in place **before the first one is**.

## Contacting us

Commercial terms are not yet published. Until they are, review <https://rlib.lunarwerx.com/business> or contact LunarWerx LLC directly at <https://lunarwerx.com/#contact> (`contact@lunarwerx.com`).

## The standing caution

This is product and engineering reasoning, not legal advice. A software-licensing attorney should review the licence, the contributor agreement, and the dependency set before any public distribution.
