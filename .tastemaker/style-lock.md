# Style lock — FleetSync

Established: 2026-10-23. Source: reference images in `screenshots/` (5 files: a dark split-fold studio site, a teal map app, a glowing route on a dark map, a white case-study carousel on black, a dim lamp hero). Palette extracted with `extract_palette.py`, contrast verified with `check_contrast.py --matrix`.

## Direction contract
- Thesis: a night-time control room. Near-black blue ground, one teal signal colour for "live", one warm amber for the route line. Calm, cinematic, quiet.
- Surfaces: landing + auth + console all share these tokens. Dark is the default. Light is a bone-paper companion (screenshot 1 backdrop).
- Risk: a glowing route/pin is the one signature visual. Glow is used for live things only (vehicle pin, active nav row, route line). Nothing else glows.

## Palette (dark, default)
- Background: #070d14 (page)
- Surface: #0d1a21 (cards, sidebar) · Surface 2: #112425 (inputs, hover) · Surface 3: #163033
- Border: #1b2f35 (hairline, decorative) · Border 2: #284249 (inputs, strong edges)
- Primary / signal: #2ee6c5 (live, links, primary button fill)
- Warm: #f3b36b (route glow, highlights, never a text fill under 4.5)
- Text: #e8efee (16.7:1 on bg) · Text 2: #a9b9b8 (9.6:1) · Muted: #7d9594 (6.1:1)
- Button label on Primary: #04100f (12.2:1)

## Palette (light companion)
- Background #efe9dd · Surface #f8f4ec · Text #131a1c · Text 2 #3d4c4e · Muted #5b6d6f
- Primary #076b5c (link text and button fill, label #f8f4ec) · Warm #8a5a12 · Border #c9c2b2 (decorative)

## Color contract
- Text-safe (>=4.5), dark: text/bg, text/surface, text/surface2, text2/bg, text2/surface, text2/surface2, muted/bg, muted/surface, muted/surface2, primary/bg, primary/surface, primary/surface2, warm/bg, warm/surface, primary/on-primary (button label).
- UI-safe (>=3.0), dark: muted/border2 for state-carrying edges.
- Decorative (<3.0): border/bg, border/surface (hairlines only), text/primary (never put body text on a teal fill), muted/primary.
- Light companion is verified separately; primary was darkened from #0a7a6b to #076b5c so link text on the bone background clears 4.5.

## Typography
- Display: Playfair Display 400/500 (+ italic for the one emphasised phrase). Used for landing and auth headlines and console page titles only.
- Body/UI: Inter 400-700. Micro labels: Inter 600, 11px, uppercase, +0.14em tracking. Coordinates and IDs: ui-monospace.
- Scale: hero clamp(2.6rem, 6vw, 4.6rem) · section clamp(1.9rem, 3.6vw, 2.9rem) · body 1rem/1.6.

## Shape language
- Radius: 10px controls, 16px cards, 22px large panels, 999px for pills and buttons (landing + auth), 10px buttons inside the console.
- Shadow: no drop shadows on dark. Separation is a 1px hairline plus a slightly lighter surface. Glow only on live things.
- Buttons: landing/auth primary is a solid teal pill with dark label; secondary is a hairline outline pill (screenshot 1 "Send a message").

## Density & spacing
- Scale: 4 8 12 16 24 32 48 64 96 128. Landing sections 96 to 144px apart, pivotal sections (hero, live route, pricing) get the larger value. Console is denser: 16px card padding, 14px table rows.

## Structure
- Landing: Long-Scroll Narrative. Nav N3 (floating pill). Hero H1 statement fold, left-bias, map-art support. Features F2 bento + F4 numbered steps. Proof is honest (mechanism and privacy commitments, no invented customers or metrics). CTA C2. Footer Ft1 masthead.
- Console: app shell. Sidebar with collapsible groups, quiet topbar (search, live dot, bell, account menu).

## Assets
- No stock photography. The visual is a built SVG night map (street grid, river, glowing route, pulsing teal pin) echoing screenshots 2 and 3. Icons: the console's existing Lucide-style inline set (one family).
- Logo: Artemis constellation mark (website/artemis-mark.png, cut from the supplied image, transparent) in a dark tile, wordmark ARTEMIS in uppercase tracked Inter. Product renamed from FleetSync.

## Motion
- Kept the existing dependency-free rAF scroll loop in `landing.js` (it already drives the signature route scrub). No GSAP added.
- Hero: one rise-in sequence (headline, sub, actions, map). Route line draws once. Pin pulses slowly. Everything gated by `prefers-reduced-motion`.
- Console: 120-200ms transitions on colour/opacity/transform only; no `transition: all` on new rules.
