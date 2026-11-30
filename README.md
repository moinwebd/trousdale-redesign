# Trousdale Comfort Heat & Air, LLC — Redesign Concept (MoinWeb)

**Unsolicited redesign concept by MoinWeb — not the official website of Trousdale Comfort Heat & Air, LLC.**
Concept site: `https://moinweb.info` · Official site: https://www.trousdalecomfortair.com/

## What this is

A 3-page modern rebuild (index / about / contact) of a Hartsville, Tennessee HVAC +
plumbing + electrical company whose live website is a decade-old template: pages are
mostly images/icons plus one paragraph, the footer still reads "Copyright © 2015", and
the service list on `/product-services.html` is numbered 2–5 with no item 1.

## Visual direction

Warm "Tennessee workshop" editorial — deliberately different from the other demos:
- **Palette:** warm paper `#F6F1E7`, ink `#201B14`, deep pine green `#1E3A2C`, ember orange `#E4572E` (heat). No gradients, no glassmorphism.
- **Type:** Fraunces (display serif) + Public Sans (body) + JetBrains Mono (eyebrow labels like `01 // SERVICES`).
- **Layout:** asymmetric hero with an SVG thermostat-dial card, numbered service rows (not a card grid), a rotated town marquee, a pine-green "why us" ledger, quoted reviews, county-chip service area, FAQ accordion, ember CTA band.
- **Motion:** staggered IntersectionObserver reveals, hover lift/underline/fill states, smooth FAQ accordion, marquee strip; `prefers-reduced-motion` respected.
- **Icons/imagery:** custom SVG line icons only, zero emoji. No photos — none were used or hotlinked from the business's site (copyright); visuals are type, shape and SVG.

## Facts used (verified live 30 Nov 2026)

| Fact | Source |
|---|---|
| Phone (615) 374-3320 | Official site header/footer, BBB, Birdeye, BuildZoom |
| Shop: 207 Broadway, Hartsville, TN 37074-1303 | BBB profile, Birdeye, BestProsInTown |
| Mailing: PO Box 224, Hartsville, TN 37074-0224 | BBB (2nd location), BuildZoom |
| Hours Mon–Fri 7:00 AM–4:00 PM, closed Sat/Sun | BBB, Birdeye, BestProsInTown |
| Services: HVAC sales/install/repair/maintenance (all brands), electrical service & installation, plumbing installation; new homes & commercial buildings a specialty | Official site `/product-services.html` |
| Licensed, insured & bonded | Official site `/product-services.html` |
| Service towns: Hartsville, Gallatin, Lebanon, Lafayette, Carthage + surrounding areas | Official site homepage + services page |
| Service counties: Davidson, Macon, Smith, Sumner, Trousdale, Wilson | BBB service-area listing |
| BBB Accredited, rating A+ | BBB profile: https://www.bbb.org/us/tn/hartsville/profile/heating-and-air-conditioning/trousdale-comfort-heat-air-llc-0573-37014708/ |
| Founded / established 1999 | Birdeye ("Established in 1999"); Cybo ("Incorporated 1999 (TN)") |
| Owner: Robert Atwood III | BuildZoom ("Owned by: Robert Atwood Iii") |
| TN licence 57124, verified active as of April 2026 | BuildZoom |
| Footer "Copyright © 2015"; service list numbered 2–5 (no item 1) | Official site, checked live 30 Nov 2026 |
| No email address anywhere on the site — only a contact form | Official site (both pages checked) |
| Review quotes (2, short, verbatim, attributed) | Birdeye profile (95° AC story); BestProsInTown, Oct 2023 ("three years now…") |
| Ratings shown, labelled by source: 4.6★ / 37 reviews (Birdeye); 4.8★ / 34 reviews (BestProsInTown) | Search results, 30 Nov 2026 |

## Deliberately left out / unverified

- **Email address:** none published by the business — the contact page says so plainly, and the demo form does **not** send (JS intercepts submit and shows a "demo only" notice; no `mailto:` was invented because there is no address to send to).
- **No single "overall rating":** Birdeye (4.6★/37), BestProsInTown (4.8★/34) and Cybo (4.5★/71) disagree, so each figure is shown with its source instead of an invented aggregate. No `aggregateRating` in the JSON-LD for the same reason.
- **No testimonials beyond the two quoted:** a negative Birdeye review also exists (bonus-room electrical work) — not hidden from Moin, just not quoted in the demo; the demo does not claim "all customers love us".
- **No prices, no emergency/24-hour claims, no staff names beyond the owner:** none are published on the official site. The "1999" founding date is directory-sourced (Birdeye/Cybo), not stated on the company's own site — flagged here, and shown on the demo as "since 1999" with the About page noting the source.
- **No Facebook link:** the official site has a Facebook icon but the destination URL could not be verified from the fetched page text, so no social link is included.
- **No LinkedIn:** none found for the business or owner.
- **No photos:** the business's own images were not copied or hotlinked; all visuals are original type/SVG.
- **Cybo's modelled revenue/employee figures** were ignored (modelled estimates, not facts).

## Files

- `index.html` — hero + services + why-us + reviews + service area + FAQ + CTA
- `about.html` — story, company facts, timeline (1999 / 2015 / 2026), working rules, "what this redesign changes"
- `contact.html` — NAP rail + demo form (does not send) + "what happens next" steps
- `netlify.toml` — `publish = "."`
- `README.md` — this file

## Pre-publish self-review (skill checklist)

- [x] No generic AI-template section; distinct direction per skill §2
- [x] Zero emoji; all icons custom SVG, consistent stroke
- [x] Copy specific and real; no invented numbers, reviews or prices
- [x] Staggered reveals, hover states, reduced-motion respected
- [x] Display/body/mono type pairing, visible scale
- [x] Mobile-first CSS (360px / 640px / 900px breakpoints), no horizontal scroll expected
- [x] One h1 per page, semantic HTML5, labels on all form fields, focus states, aria on nav/accordion
- [x] Unique title/meta/OG + JSON-LD (HVACBusiness / AboutPage / ContactPage) per page
- [x] Disclaimer banner + footer on every page, linking https://moinweb.info
- [x] No copied photos/text blocks; marketing copy rewritten; only two short review quotes, attributed

## Deployment

Local files only — no GitHub repo created, nothing pushed, Netlify untouched (per task).
To publish: create a repo, upload these 5 files, connect to Netlify (publish dir `.`).
Suggested name: `trousdale-redesign` → `https://trousdale-redesign.netlify.app/`
