<p align="center">
  <img src="docs/screenshots/cover.jpg" alt="Toolshed Home Hardware, a custom Layout for Selldone, on desktop and phone" width="100%">
</p>

<h1 align="center">Toolshed Home Hardware</h1>

<p align="center">
  <b>Tools for the jobs around the house and yard.</b><br>
  A custom Selldone Layout built on the official <a href="https://github.com/selldone/storefront">selldone/storefront</a>.
</p>

<p align="center">
  <a href="https://toolshed.selldone.shop"><img src="https://img.shields.io/badge/live%20shop-toolshed.selldone.shop-2457A6?style=flat-square" alt="Live shop"></a>
  <a href="https://github.com/selldone-custom-layouts/official-toolshed/wiki"><img src="https://img.shields.io/badge/docs-wiki-1C222B?style=flat-square" alt="Wiki"></a>
  <a href="https://github.com/selldone-custom-layouts/official-toolshed/wiki/Install-with-AI"><img src="https://img.shields.io/badge/set%20up-with%20AI-E6EEFA?style=flat-square" alt="Set up with AI"></a>
  <img src="https://img.shields.io/badge/Selldone-Layout-2B2F7A?style=flat-square" alt="Selldone Layout">
  <img src="https://img.shields.io/badge/Vue-3-1fc8a9?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3">
  <img src="https://img.shields.io/badge/languages-en%20·%20ar-26333A?style=flat-square" alt="Languages">
</p>

<p align="center">
  <a href="https://toolshed.selldone.shop"><b>Open the live shop</b></a> ·
  <a href="https://github.com/selldone-custom-layouts/official-toolshed/wiki/Install-with-AI">Set it up with AI</a> ·
  <a href="https://github.com/selldone-custom-layouts/official-toolshed/wiki/Manual-Setup">Manual setup</a> ·
  <a href="https://github.com/selldone-custom-layouts/official-toolshed/wiki/Shop-Requirements">What your shop needs</a> ·
  <a href="https://github.com/selldone-custom-layouts">All Selldone custom layouts</a>
</p>

---

## What it is

**Toolshed Home Hardware** — A friendly home and yard hardware store: the pickup point in the header, a Departments sheet, a rounded photo hero with department chips, pickup, delivery and cash on delivery cards from the live settings, deal and new-in carousels, kit or bare tool tabs, department spotlights, soft cards with one key spec and a full-width Add, pill filters from the real specification, a product page with a buy box that reads the shop's ways, compare and the whole checkout.

- **one colour family**: the palette's hue gives every ground (the white page, its soft tint bands, the plates, the lines, the words, the tint strip and footer) and the one action colour (Workwear blue `#2457a6` by default), so a palette or a custom colour re-tints the whole page;
- Manrope for headings, the wordmark and prices, over Nunito Sans for reading, buttons and the nav, in sentence case;
- **one shape language**: circles for round things, 20 px panels and photos, 12 px inner parts; square only where a band meets the window's edge; focus rings inside the box, one per control;
- photography in every slot (the shop's own photos, with designed fallbacks drawn from the shop's own products);
- flat buttons, hover changes the colour only, no line under any word or icon;
- light by default, with the other mode in the same family; a **Theme** row in the footer on the showcase shop: Workwear blue, Shed teal, Rust, Graphite, a **Custom colour** and Light / Dark;
- it says **cart**; every word it writes is in English and Arabic (right to left).

It runs on **[toolshed.selldone.shop](https://toolshed.selldone.shop)**, one domain of the Selldone shop Toolino (Selldone lets each domain of a shop carry its own Layout; the shop's default and its other domains keep theirs).

Everything is read live from the shop: its title (drawn as the wordmark), collections, products, prices and savings, delivery ways with their days, fees and time windows, the pickup point and its hours, the way to pay, the articles. Nothing about Toolino is written in the code, so another shop that imports the Layout gets its own data. Selldone's own bag, checkout, payments and orders keep working underneath.

## The home

| # | Section | Variant | What it shows |
| --- | --- | --- | --- |
| 1 | `ts-hero` | `rounded` | The photo in a rounded frame beside the headline on the tint panel, Shop all tools (and See the deals while offers run) and the busiest departments as chips. No search box on the photo: the header searches. |
| 2 | `ts-depts` | `plates` | Every department with tools in two even rows, its own image on a round plate. |
| 3 | `ts-ways` | `cards` | The pickup point, door delivery and cash on delivery as cards from the live settings, on the tint band. |
| 4 | `ts-deals` | `deals` | Deals on now: the live offers in a carousel, biggest saving first; only with live offers. |
| 5 | `ts-kitbare` | `tabs` | Kit or bare tool? Tool kits and Bare tools in two tabs, read only from the products' own spec. |
| 6 | `ts-spots` | `two` | The two best-selling departments: the department's photo beside its four best sellers. |
| 7 | `ts-new` | `new` | New in: the newest tools in a carousel. |
| 8 | `ts-brands` | `tiles` | The products' brands, each with its best seller. |
| 9 | `ts-guides` | `magazine` | The four newest posts as a magazine grid (Selldone's demo posts left out). |

A section the shop has no data for hides itself; tint bands alternate with white.

## Screenshots

| Desktop | Phone |
| --- | --- |
| ![Home on desktop](docs/screenshots/desktop-home.jpg) | ![Home on a phone](docs/screenshots/phone-home.jpg) |
| ![A collection on desktop](docs/screenshots/desktop-category.jpg) | ![A collection on a phone](docs/screenshots/phone-category.jpg) |
| ![A product on desktop](docs/screenshots/desktop-product.jpg) | ![A product on a phone](docs/screenshots/phone-product.jpg) |
| ![The cart on desktop](docs/screenshots/desktop-cart.jpg) | ![The cart on a phone](docs/screenshots/phone-cart.jpg) |

Take them from the live shop once it is pinned: `node --use-system-ca scripts/doc-shots.cjs` (through `new-shop-kits/pw-lock.sh`).

## Tests

Every check runs one browser at a time against the shop, at 1440px, 1024px and 390px, dark and light, every palette and the custom colours #ffff00, #00ffff and #111111, and Arabic (right to left). Each is delivered at **TOTAL 0**.

<!-- TESTS:START -->
| Version | Where | Result |
| --- | --- | --- |
| 1.0.0 | before the upload | `scripts/release.sh` step 5b: the production bundle through the live shop's own HTML (home, a department, a product, the journal, a post, the bag, the checkout): PROD-CHECK OK; 285 files |
| 1.0.0 | toolshed.selldone.shop | the full fast-check suite TOTAL 0 (ring, card-edge, corner, circle, contrast, cart, currency, box, i18n, text-col, shape, underline, variant), hover-contrast-check TOTAL 0 on 7 pages light and dark, cart-line-check TOTAL 0 at 390 and 360 |
<!-- TESTS:END -->

## Photos

| Slot | File | Size | In the build |
| --- | --- | --- | --- |
| hero | `skins/toolshed/photos/hero.webp` | 2400 × 1029 | yes |
| hero-sq | `skins/toolshed/photos/hero-sq.webp` | 900 × 900 | yes |
| promo-pickup | `skins/toolshed/photos/promo-pickup.webp` | 1280 × 720 | yes |
| promo-delivery | `skins/toolshed/photos/promo-delivery.webp` | 1280 × 720 | yes |
| about | `skins/toolshed/photos/about.webp` | 1440 × 960 | yes |
| each collection | `skins/toolshed/photos/col-<slug of its title>.webp` | 1040 × 780 | 10 file(s); the department spotlights and heads; a department without one shows its own image on its plate |

## Use it on your shop

| You want to… | Read |
| --- | --- |
| Let an AI agent (Claude Code, Codex…) set it up for your shop | [Install with AI](https://github.com/selldone-custom-layouts/official-toolshed/wiki/Install-with-AI) |
| Do it yourself, step by step | [Manual Setup](https://github.com/selldone-custom-layouts/official-toolshed/wiki/Manual-Setup) |
| Know what data your shop needs for the design to look right | [Shop Requirements](https://github.com/selldone-custom-layouts/official-toolshed/wiki/Shop-Requirements) |
| Build, upload and verify a release | [Build and Upload](https://github.com/selldone-custom-layouts/official-toolshed/wiki/Build-and-Upload) |
| Put the Layout live on your shop, or on one domain of it | [Go Live](https://github.com/selldone-custom-layouts/official-toolshed/wiki/Go-Live) |
| Change the name, sections, pages, photos or languages | [Customize](https://github.com/selldone-custom-layouts/official-toolshed/wiki/Customize) |
| Change the colours, dark or light, the visitor switcher | [Theme and colours](https://github.com/selldone-custom-layouts/official-toolshed/wiki/Theme-and-colours) |
| Fix a blank page, a rejected upload or an old version showing | [Troubleshooting](https://github.com/selldone-custom-layouts/official-toolshed/wiki/Troubleshooting) |

## Quick start (developers)

```bash
git clone https://github.com/selldone-custom-layouts/official-toolshed.git
cd official-toolshed
npm run setup            # the six Selldone modules (modules/)
for p in components translate; do git -C modules/$p apply ../../patches/modules-$p.kalio.patch; done
npm install --force
npm run serve            # dev server on http://localhost:9181, reading the shop named in .env
```

The skin is `skins/toolshed/skin.json` (names, palettes, fonts, radius, wordmark, basket word, home sections, photo slots, loading screen) with its photos in `skins/toolshed/photos/`; after a change run `node scripts/skin-apply.mjs`. Releases:

```bash
LAYOUT_ID=<your Layout id> SELLDONE_CLI_SRC=<cli clone> bash scripts/release.sh <new version> desk
```

Leave `LAYOUT_ID` out on the first upload; use the id printed after it from then on. Never reuse a version number. Keep the build at 300 files or fewer (the release script prints the count).

## Where things are

| Area | Files |
| --- | --- |
| The skin (the only file that makes this Layout this Layout) | [`skins/toolshed/skin.json`](skins/toolshed/skin.json), photos in `skins/toolshed/photos/` |
| Generated from the skin (never edit) | `components/ly/skin.gen.ts`, `style/ly-skin.gen.scss`, `manifest.json`, `selldone-layout.json`, `.env`, `scripts/loading/config.json`, `checks/` |
| Your theme (palette, brand colour, mode, switcher) | [`components/ly/ly-theme.settings.ts`](components/ly/ly-theme.settings.ts) |
| The colour family | [`components/ly/ly-family-core.ts`](components/ly/ly-family-core.ts) (maths), [`ly-family.ts`](components/ly/ly-family.ts) (painting) |
| The look | [`style/ly/`](style/ly/) (`base.css`, `pages.css`, `look.css`, `variants.css`), [`style/ly-layout.scss`](style/ly-layout.scss), [`style/ly-sd.scss`](style/ly-sd.scss) |
| Header, cart drawer, footer, splash | [`components/ly/shell/`](components/ly/shell/) |
| Home and its sections | [`components/ly/home/`](components/ly/home/) (`LyHome.vue`, `sections.json`, `sections/`) |
| Words (English and Arabic) | [`components/kalio/i18n/ly.en.ts`](components/kalio/i18n/ly.en.ts), [`ly.ar.ts`](components/kalio/i18n/ly.ar.ts); the skin's own words in `skin.json` "words" |
| Release notes, Layout id, checks of each version | [`LAYOUT.md`](LAYOUT.md) |
| The base this Layout is a skin of | [`BASE.md`](BASE.md) |
| Checks and release tooling | [`scripts/`](scripts/) (`run-checks.sh`, `fast-checks.config.mjs`, `release.sh`, `prod-check.mjs`, `checkout-walk.mjs`, `publish-github.sh`) |
| Selldone storefront's original README | [`README.selldone.md`](README.selldone.md) |

## Credits and license

Built on the official [Selldone Storefront](https://github.com/selldone/storefront) (MIT License, © Selldone); see [`LICENSE.md`](LICENSE.md). The photos were generated with Magnific (Freepik) for Toolino under the owner's plan. Part of **[Selldone Custom Layouts](https://github.com/selldone-custom-layouts)**.
