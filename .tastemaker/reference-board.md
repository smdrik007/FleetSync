# Reference board — FleetSync

Design read: product landing + auth + operations console. Audience: institution admins (schools, care homes, logistics), their drivers, passengers and guardians. Visitor mode: evaluating, wants to know what it is, what it costs and whether it is safe. Lane: dark cinematic map. Dials: variance 6, motion 5 (landing) / 2 (console), density 4 (landing) / 7 (console), art direction 7.

## User references (screenshots/, studied for DNA, not copied)
1. Dark split fold, serif headline, small sans sub, one hairline pill button, tiny tracked footer labels. Takeaway: serif display against a quiet sans, one outlined pill action.
2. Teal map sidebar: near-black, teal active row with left edge bar, thin line icons, uppercase micro group labels, one glowing pin. Takeaway: the console sidebar and the "glow means live" rule.
3. Destination map: warm glowing route between two rings on a deep teal map, tiny labelled controls, huge light uppercase title. Takeaway: the hero and live-route visual.
4. White carousel card on black grain, numbered pill label, big rounded card, round arrow buttons. Takeaway: numbered section pills, large radius cards, round controls.
5. Dim lamp hero, numbered 01/02/03 strip, tracked uppercase nav. Takeaway: numbered steps, extreme restraint, tracked uppercase nav.

## Content references (fetched 2026-10-23, content ideas only, no layout or visual borrowing)
- Samsara home: hero with prominent pricing action, a feature spotlight on fuel cost, a proof stats band, capability areas, customer stories, closing "talk to sales" CTA. Idea kept: a cost/fuel spotlight (we have real trip distance and fuel cost features) and a closing CTA.
- Geotab home: product list by job (tracking, maintenance, fuel, routing), industry-specific sections, partner ecosystem, support, demo, FAQ. Idea kept: "who it is for" by industry and a real FAQ.
- Vendor pricing pages seen in search (UniteGPS, Software Advice listings): billed per vehicle per month, tiers split by feature depth, a free trial with no card. Idea kept: per-tracked-item monthly pricing, free trial first.
- Blocked (403/404): Fleetio pricing, Samsara product page, Life360 home. No content taken from them.

## Anti-references
- Indigo-to-violet gradient hero, three identical feature cards, fake dashboard-in-a-browser mockups, "trusted by 10,000+ teams" with invented logos.

## System decision
- Keep the repo's own no-build HTML/CSS/ES-module stack. No registry components, no framework, no new runtime dependency. Fonts via the existing Google Fonts import.
