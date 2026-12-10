# Flake Lab — one-page site · v4 (designer rebrand)

Static site rebuilt on the **Flake Lab Brand Guidelines v1 (02.12.2026, prepared by Ishika Madhogaria)** and the designer's offboarding files (logos, stickers, illustrations, flyer, menu, fonts).

`index.html` + `assets/` is the whole site. No build step, no dependencies.

---

## What changed from v3

| | v3 (old) | v4 (now) |
| --- | --- | --- |
| Palette | #2A3BD0 / #D6DC4E / #A9552A / #D8342B / #14140F / #F2EDE1 | Slap Cobalt #344092 · Chutney Lime #DBE15E · Chilli Red #CD3529 · Golden Crust #D68B42 · Tamarind Plum #2F000F · Dairy Cream #FAF9F0 |
| Type | Bungee + Space Grotesk (Google Fonts) | Typesauce (titles, lowercase only) · Fraunces SemiBold / SemiBold Italic (headings) · Space Grotesk Medium/SemiBold (body, sub-heads) · Fraunces Regular (captions). Self-hosted woff2 in `assets/fonts/`. |
| Logos | Old wordmark exports | Designer's primary, horizontal and subtag logos, used **unchanged** (only resized + converted to WebP) |
| Illustrations | Hand-coded SVG doodles | Designer's four product illustrations (paneer, chicken, aloo, egg), unchanged |
| Stickers | Old sticker set | Designer's four stickers + subtag sticker logo, unchanged, rotation kept within ±8° |
| Products | Doodles only | Product cut-outs from the designer's menu and flyer, plus the guideline's lab-style photography |
| Copy | "Baked Sundays", 3 puffs, "prices on the store" | Flyer + menu copy: "Flake the ordinary", "Freshly baked everyday", 6 puffs with menu prices, Build-your-own puff box, Oshawa & Durham Region, 416 706 1616 |

Colour roles follow the guideline: cobalt for hero / key moments, lime for supporting blocks, red + golden for CTAs and accents, plum for type and grounding, cream as background. Logo-on-colour combinations follow the "Acceptable colour combinations" page.

## Sections

Hero (flyer composition) → ticker → The Flake Lineup (menu p1) → Build Your Own Puff Box (menu p2) → Welcome to the Lab (photography art direction) → Sticker board (drag to rearrange) → 1974 heritage → Events / Wholesale / Instagram → footer.

## Content owners

| What | Where |
| --- | --- |
| Order CTAs | `https://store.flakelab.ca`, opened in the **same tab** (deliberate: keeps ordering continuous) |
| Phone | `tel:+14167061616` (416 706 1616, from the flyer) |
| Email | Contact form at `#contact-form` → `/api/contact` → `info@flakelab.ca`. Footer also links `mailto:info@flakelab.ca` |
| Instagram + QR | `@flakelab.ca` — QR recoloured to the new palette, same encoded URL |
| Ordering status pill | One line at the top of the `<script>`: `const STATUS = "Ordering open now";` |
| Prices | Hard-coded from MENU FLAKE LAB.pdf — update in the six `.price` spans if the menu changes |
| Puff box | Marked **Coming soon**. Remove the `.soon` pill in `.box-head` and reword the `.order-tile` when the builder goes live |
| Lineup cards | Tap, click, Enter or Space swaps the product photo for the illustration. Cards with no illustration (noodle, choco) simply don't swap |

## Deploy

Same as before: GitHub → Vercel, Framework "Other", no build/output/install command. `vercel.json` already caches `png|jpg|svg|webp|woff2`. Do not touch `store.flakelab.ca` DNS.

## Open items

- **Bake schedule:** v3 said "baked Sundays, gone by Sunday"; the designer's flyer says "Freshly baked everyday". v4 follows the flyer. Confirm which is true.
- **Lab photography:** the six lab photos are lifted from the guideline PDF (≈500–900 px). They look fine at their display size, but ask the designer/photographer for full-res originals.
- **Typesauce licence:** CC BY-SA 4.0 (MaxiGamer, based on a Vinesauce logo by Evan Hogan). Web use is fine; keep attribution in this README.
- **Fonts:** Fraunces and Space Grotesk are SIL OFL.
- **Year:** everything now reads Estd. 1974 (the designer's subtag seal says "Estd. 1974, Anand"), which resolves the old 1975 seal conflict.

---

## Contact backend (`api/`) — carried over from v3, unchanged

`api/contact.js` and `api/_email/` stay in the repo and stay deployed. They are Node built-ins only, no packages, and Vercel picks the function up automatically.

The contact section carries a form (`#contact-form`) that posts to `/api/contact`. Enquiries reach `MAIL_TO` with Reply-To set to the visitor, and the visitor gets a confirmation from `MAIL_FROM`.

The "Plan an order" and "Email us" buttons on the Events and Wholesale cards scroll to that form and preselect the matching topic, instead of opening a mail client. The topic is prefixed to the message body, so `api/contact.js` needs no change. `info@flakelab.ca` also appears as a plain `mailto:` in the footer as a fallback.

Environment variables (Vercel → Settings → Environment Variables, Production + Preview). Never commit the values.

| Name | Required | Value |
| --- | --- | --- |
| `SMTP_USER` | yes | Brevo SMTP login (Brevo → SMTP & API → SMTP tab), e.g. `…@smtp-brevo.com` |
| `SMTP_PASS` | yes | A Brevo SMTP key, starts with `xsmtpsib-` |
| `SMTP_HOST` | no | Default `smtp-relay.brevo.com` |
| `SMTP_PORT` | no | Default `465` |
| `MAIL_FROM` | no | Default `no-reply@flakelab.ca` |
| `MAIL_TO` | no | Default `info@flakelab.ca` |

DNS at Spaceship already carries the Brevo verification code, DKIM (`brevo1`/`brevo2._domainkey`) and DMARC.
