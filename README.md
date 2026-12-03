# Verdemare: website redesign (round 2)

The design for the new Verdemare site (Flavio Verde, in-water surf photo and video, Peniche). It's a static mockup: plain HTML, one file per page, no build step.

Live preview: https://yyyyyyyyuri.github.io/verdemare-round2/

## For Claude (or any developer) taking this over

You are applying this design to the real Verdemare site (Hugo, https://verdemare-site.pages.dev/). Treat these files as the reference for how every page should look and behave.

### Keep

- **The user experience and layout:**
  - Image-led heroes.
  - The long story scroll.
  - Photos before prices.
  - The order of sections on each page.
  - Mobile first, with a separate desktop layout for each page.
- **The flows:**
  - "Build your quote" on Solo, Couple and Friends: two cards, Photos and Videos. Opening one shows its options, the extras and the total.
  - The 5-step booking form with a live summary.
  - The gift voucher form.
  - The grouped menu.
- **The identity:**
  - Fonts: Unbounded 800/900 for display and prices, Barlow for text, Barlow Semi Condensed for small labels.
  - Colours: the greens below plus orange `#e6782a`.
  - Orange bands with rounded top corners.
  - The octopus logo and the spinning badge.
- **No small labels above headings.** Prices are always set in Unbounded.

### Open to change

- Copy, photos, prices.
- Exact spacing.
- The surf report: its data is example data. Wire it to a live source such as the Open-Meteo marine API, or drop it.
- WhatsApp, Instagram and email links: they are `#` placeholders here.

### Palette

| Role | Hex |
|------|-----|
| Page background | `#143a2d` |
| Footer / darker | `#0f2e24` |
| Cards / panels | `#194636` |
| Feature panels | `#226843` |
| Secondary text, lines | `#a3c9bf` |
| Body text | `#d6e2da` |
| Headings, main text | `#eef3ef` |
| Accent, prices, buttons | `#e6782a` |
| Text on orange | `#0e2b22` |

### Files

| Page | Mobile | Desktop |
|------|--------|---------|
| Home | `home.html` | `desktop.html` |
| Solo / Couple / Friends sessions | `solo.html`, `couple.html`, `friends.html` | `d-solo.html`, `d-couple.html`, `d-friends.html` |
| Prices | `prices.html` | `d-prices.html` |
| Booking | `booking.html` | `d-booking.html` |
| Gift a session | `gift.html` | `d-gift.html` |
| Work / portfolio | `work.html` | `d-work.html` |
| Video reels | `reels.html` | `d-reels.html` |
| Find your photos | `photos.html` | `d-photos.html` |
| About Flavio | `about.html` | `d-about.html` |
| Surf weddings | `weddings.html` | `d-weddings.html` |
| Hotels & surf houses | `hotels.html` | `d-hotels.html` |
| Work with me | `work-with-me.html` | `d-work-with-me.html` |

On the real site, each mobile/desktop pair should become one responsive page.

How the pages work:
- Each page picks the version for the screen width. Add `?m=1` to force mobile or `?d=1` to force desktop.
- All images and videos are in `assets/`.
- The water effects are small WebGL shaders inside each page's script and are switched off under `prefers-reduced-motion`:
  - `VM_REVEAL`: a soft cross-fade between hero photos.
  - `VM_CAUSTIC`: moving light on the orange bands.

Photography and film © Flavio Verde.
