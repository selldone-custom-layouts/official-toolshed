#. 29 Nov: on GitHub (main 8774aae) and the official catalog entry 24 now binds deploy 857 (published in the admin page after the owner typed the authenticator code) |
Toolshed Home Hardware — release notes

**Toolshed Home Hardware** (package `toolshed-home-hardware`) is a Layout of the Selldone shop **Toolino** (xapi `toolino-Nz2AovCw`), built for **toolshed.selldone.shop**. It is a skin of the Layout base (see [`BASE.md`](BASE.md)) with its own header, footer, cards and home; the buy flow underneath (bag, checkout, order, account, sign-in, compare) is the base's.

## Setup

| Area | What is set |
| --- | --- |
| Repo | `toolshed-layout`, branch `main`; remote `upstream` (selldone/storefront, fetch only, push disabled); `origin` = `selldone-custom-layouts/official-toolshed` once published (`scripts/publish-github.sh`) |
| Names | `manifest.json` and `selldone-layout.json` from the skin (`package` is permanent after the first upload; the `description` must be right on the FIRST upload, Selldone keeps it) |
| Dev server | port **9181**, shop `toolino-Nz2AovCw` (`.env`); `npm run serve` (launch entry `toolshed-layout`) |
| Skin | Workwear blue, Shed teal, Rust, Graphite (brand `workwear`), Manrope over Nunito Sans, radius 20 / 12 px, sentence case, basket word "cart" |
| Domain | toolshed.selldone.shop (Selldone domain id 1286; Cloudflare A + TXT made by script; the domain's home is the shop page) |
| Layout id | **56** (domain toolshed.selldone.shop, id 1286: pinned to the exact version, mode private; the shop's default untouched; the domain's home is the shop page; custom loading screen from `scripts/loading/config.json`) |

## What makes it Toolshed

The look follows acmetools.com's structure turned into a friendly home and yard hardware store: light, workwear
blue, soft 20 px panels, Manrope over Nunito Sans, sentence case. The design reference is
`toolino-design/toolshed/*.html` in the workspace. The code started from Depot's (the shared reads: brands, SKU, kit
or bare tool, batteries that fit, a department's filters from its products' own spec) under its own class prefix
`sh-` (the theme switcher already owns `ts-`; the i18n keys and component names keep `ts.` and `Ts`).

| Area | Where | What |
| --- | --- | --- |
| Header | `components/ly/shell/LyHeader.vue` | the utility strip on the family tint ("Pickup at <the point>" only with a pickup point, the door delivery line from the shop's own way; Track order, Help, language & currency); the house glyph and the wordmark; the Departments button (a sheet: every department with its own image and two of its own spec keys as quick links, its first tools); the rounded search "What are you working on?" (suggestions by name, SKU, brand and spec); saved tools, the account, the Cart pill with its count; the department row (the departments that fit, More, then the Deals and Guides pills); the phone menu |
| Footer | `components/ly/shell/LyFooter.vue` | help cards on the tint (Track order, Delivery and returns, the pickup point only with one, Contact us); the wordmark and one line; Shop, Departments, Help, About us; the Theme row; the legal row. The footer is light: the base footer's dark-band names are mapped to the page's own inside `.sh-foot` |
| Card | `components/ly/ui/LyCard.vue` | the soft tile: the tool on a tinted plate with "Save n%" (or Kit / Bare tool from the product's own spec) and the heart; the brand, the name, one key spec (the department's first filter key the product has, kept per department in `ts.ts deptKeys`), the price with the was-price and the saving, a full-width Add to cart, a Compare tick |
| Reads | `components/ly/toolshed/ts.ts` | brands, SKU, kit or bare tool (only the product's own "Battery Included" / "Power Package" rows), batteries that fit (own "Tool Platform" names the brand and voltage), a department's filters from its products' spec, key specs, price bands, way lines |
| Listing | `components/ly/shop/LyListing.vue` | the department's head with its photo, the filter sidebar from the real spec (brand, kit or bare tool, the department's own spec keys, price bands), five cards a row (four under 1300 px) |
| Product | `components/ly/product/LyProductOverview.vue`, `LyProductTabs.vue` | the gallery (never drawn wider than ~1.4 × its own pixels) beside the name, the key specs, the kit note and the box; the buy box (price, saving, how to get it from the shop's ways, add, compare, save, cash on delivery, returns); the sections (overview, specifications, reviews with an honest empty state), buy together, similar tools |
| Journal | `pages/blog/list/…`, `pages/blog/view/…`, `components/ly/toolshed/TsGuideGrid.vue` | "Guides": the newest post large, then every post; a post shows its cover once |
| Pages | `components/ly/toolshed/pages/` | `/brands`, `/pickup-point` (its map, when to collect, cost and the shop's note; an honest empty state without one), `/help/delivery` (the shop's delivery ways, ways to pay, how a return starts) |
| Styles | `style/ly/ts.css` (shell, cards), `style/ly/ts-pages.css` (home, listing, product, journal, pages) | one colour family, 20 / 12 px, buttons in sentence case, no line art |

## Home

1. **ts-hero** (rounded): the photo in a rounded frame beside the words on the tint panel: "Home and yard projects", "Projects start here", the line, Shop all tools (and See the deals while offers run), the five departments with the most tools as chips. No search box on the photo: the header searches, the department filters find (the owner, 25 Nov 2026).
2. **ts-depts** (plates): every department with tools in two even rows, its own image on a round plate (on a phone the two rows scroll sideways).
3. **ts-ways** (cards, tint band): the pickup point (only with one), the door delivery way and cash on delivery (only when the shop takes it), from the live settings.
4. **ts-deals** (carousel): "Deals on now", the live offers with the biggest saving first; hidden without offers.
5. **ts-kitbare** (tabs): Tool kits and Bare tools, five best sellers each; only when the spec has both.
6. **ts-spots** (two): the two best-selling departments, the skin's photo of each beside its four best sellers; the second mirrors.
7. **ts-new** (carousel): "New in", the ten newest tools.
8. **ts-brands** (tiles): the products' brands, each with its best seller.
9. **ts-guides** (magazine): the four newest posts (Selldone's demo posts left out); the last row never ends half empty.

## Photos

| Slot | File | Size | In the build |
| --- | --- | --- | --- |
| hero | `skins/toolshed/photos/hero.webp` | 2400 × 1029 | yes |
| hero-sq | `skins/toolshed/photos/hero-sq.webp` | 900 × 900 | yes |
| promo-pickup | `skins/toolshed/photos/promo-pickup.webp` | 1280 × 720 | yes |
| promo-delivery | `skins/toolshed/photos/promo-delivery.webp` | 1280 × 720 | yes |
| about | `skins/toolshed/photos/about.webp` | 1440 × 960 | yes |
| each collection | `skins/toolshed/photos/col-<slug of its title>.webp` | 1040 × 780 | 10 files: the spotlights and the department heads |

## Checks

<!-- CHECKS:START -->
28 Nov 2026, dev (http://localhost:9181): the full fast-check suite TOTAL 0 after fixes (ring, card-edge, corner, circle, contrast, cart, currency, box, i18n, text-col, shape, underline, variant; the first run found the theme switcher's note and the deals band on the light footer and band, the spotlight scrim's square corners, a ring on a hovered card around a focused Compare tick, and a spec key read as an English word); hover-contrast-check TOTAL 0 on 7 pages, light and dark.
28 Nov 2026, 1.0.0 live on toolshed.selldone.shop: the full fast-check suite TOTAL 0 (ring, card-edge, corner, circle, contrast, cart, currency, box, i18n, text-col, shape, underline, variant; 1440, 1024, 820 and 390, light and dark, every palette and the custom colours, Arabic).
<!-- CHECKS:END -->

## Releases

| Version | Date | Layout | Deploy | What |
| --- | --- | --- | --- | --- |
| 1.0.0 | 2026-11-28 | 56 | 848 | First release: the Toolshed header (utility strip with the pickup point, Departments sheet, rounded search, Cart pill, department row with Deals and Guides), light footer with help cards, soft cards with one key spec and a full-width Add, the home (rounded photo hero with department chips, departments in two rows, pickup / delivery / cash on delivery cards, deals and new-in carousels, kit or bare tabs, two department spotlights, brands, guides), pill filters, brands, pickup point and delivery pages, English and Arabic. Production bundle check OK; server copy verified; pinned on toolshed.selldone.shop only. Live: full suite, hover and cart-line TOTAL 0. Published on GitHub (selldone-custom-layouts/official-toolshed + wiki). 28 Nov: the official catalog entry 24 is published and binds deploy 848 (cover and 13 photos with captions; the first upload tries got `access_denied` from the signed upload URL after an internet outage, a retry a few hours later worked) |
| 1.0.1 | 2026-11-29 | 56 | 857 | Lighter product photos: the shop's photos are now 1600 px (about 520 KB each, were about 30 KB) and Selldone's CDN keeps only 64 and 128 px copies. The product page's gallery thumbnails take the 128 px copy instead of the full photo (about 2 MB less a product page; all 500 of the shop's copies draw). The Departments sheet draws its four product photos only once it has been opened (hidden, it loaded about 2 MB on every page). Every small product photo now carries the srcset of the 128 px copy and the resizer's sizes with its real `sizes`, so a 1x screen takes the 128 px copy; the resized sizes come from the kalio Worker (kalio.selldone.shop/img), which passes the original through while Cloudflare's image transformations fail (seen 29 Nov, every new image, even a 23 KB icon). Server copy verified (js and css match); toolshed.selldone.shop pinned to 1.0.1 |
