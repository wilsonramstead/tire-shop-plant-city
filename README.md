# The Tire Shop Of Plant City — demo site

Single-page demo built for the Wilson's Websites demo-first pitch. Family-run tire shop
that also does RV suspension work.

- **Business:** The Tire Shop Of Plant City
- **Address:** 1604 N Wheeler St, Plant City, FL 33563
- **Phone:** (813) 752-2532 → `tel:+18137522532` / `sms:+18137522532`
- **Rating:** 4.9★ across 415 Google reviews
- **Social today:** Facebook-only (no website yet)
- **Angle:** the husband-and-wife shop the whole town roots for — fair quotes that beat other
  estimates, same-day service, Christmas Eve rescues, free roadside spare swaps, and RV
  suspension (SumoSprings + safe equivalents) most tire shops won't touch.

## Live URL (after deploy)

`https://wilsonramstead.github.io/tire-shop-plant-city/`

(og:url and JSON-LD `url` already point here.)

## Design system

- **Display font:** Bree Serif — **Body font:** Gafata (Google Fonts). Pre-assigned, verified
  unused across all other demos.
- **Palette (unique across the registry + all tire demos):**
  - Cream paper `#fcf4ee`, deeper band `#f7e8de`, card `#ffffff`
  - Plum-brown ink `#26161a`, soft `#4c3439`, muted `#836d72`, line `#ecdacf`
  - Strawberry-red accent `#cc2740`, deep `#a5162f`, tint `#fbe1e2`
  - Strawberry-seed gold `#cf8f26`, deep `#9d6b12`, tint `#f6e7c8`
  - Strawberry-leaf green `#3f7d46` (used sparingly, incl. an inline strawberry SVG nod to
    Plant City, the winter strawberry capital)
  - Distinct from the other tire demos' accents (all-tire garnet `#b41e42`, a-and-a hazard
    `#e2261b`, guns/hoses fire `#d81f27`, speedy magenta `#ff2f7e`, weavers ember, bear moss,
    sonnys frost).

## Images (Unsplash — HTTP 200, viewed for fit, globally unique across all `websites/*/index.html`)

- **Hero:** `https://images.unsplash.com/photo-1752959818576-b0991721789d`
  — dramatic close-up of a tire on a detailed alloy wheel (dark, gold-bronze tones pair with
  the seed-gold palette). Also the og:image / twitter:image (1200×630, absolute URL).
- **RV band:** `https://images.unsplash.com/photo-1626680114529-3f6ffa002b80`
  — white Class-C motorhome on a grassy field under blue sky (supports the RV suspension angle).

Note: tire stock is heavily saturated across the 13+ tire demos — every "tire shop" / "stack
of tires" candidate returned an already-used ID, so the hero uses a fresh wheel close-up and
the RV band carries the second image.

## Domain

`tireshopplantcity.com` is **AVAILABLE** (~$11 at Porkbun/Cloudflare). Register only after the
client says yes. Until then the demo lives at the GitHub Pages URL above. On sale: register the
domain, remove `noindex`, swap in real shop photos, point the domain, send Stripe link.

## Verification (AUTOMATION.md checklist — all pass)

- `noindex` meta + `<!-- DEMO: remove noindex when site goes live -->` comment — present
- All click-to-call/text links are E.164: `tel:+18137522532` / `sms:+18137522532` — no other
  phone digits appear
- `og:url` = `https://wilsonramstead.github.io/tire-shop-plant-city/`; `og:image` absolute
  (`images.unsplash.com/...`); `twitter:card` = `summary_large_image`
- Footer credit "Website by Wilson Innovations" → `https://wilsoninnovations.net`
- JSON-LD `TireShop` with `aggregateRating` 4.9 / 415 and the three real reviews (Harlan,
  ivy murphy, Tina Lacey)
- **No** fixed/bottom call bar (`position:fixed` count = 0; header is `position:sticky`)
- **No** owner-shrine section — company/story framing; Rick named once, Sarah once
- **No** invented facts: no email, no license/insured claim, no 24/7, no founding year;
  hours intentionally not listed (real hours unknown → "call or text and we'll let you know")
- Mobile guardrails: `html,body{overflow-x:clip}`, `min-width:0` on grid/flex children,
  `overflow-wrap:break-word`, longhand `padding-block`/`padding-inline`, brand name wraps at
  `max-width:11em` ≤560px
- Photos: both IDs grep-unique across all `websites/*/index.html` (0 collisions)
- Self-contained `index.html`, inline CSS/JS, works from `file://` and with JS disabled;
  IntersectionObserver fade-ins respect `prefers-reduced-motion`; semantic HTML, alt text,
  focus states, lazy-loaded below-fold images.

## Deploy (do NOT run until Wilson approves — no auto-deploy)

```sh
cd C:/Projects/wilsonswebsites/websites/tire-shop-plant-city
git init
git add -A
git commit -m "The Tire Shop Of Plant City demo site"
gh repo create wilsonramstead/tire-shop-plant-city --public --source . --push
gh api -X POST repos/wilsonramstead/tire-shop-plant-city/pages -f "source[branch]=master" -f "source[path]=/"
```

Live at `https://wilsonramstead.github.io/tire-shop-plant-city/` a minute or two after Pages builds.
