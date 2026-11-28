# Toolshed Home Hardware

![Toolshed Home Hardware on desktop and phone](https://raw.githubusercontent.com/selldone-custom-layouts/official-toolshed/main/docs/screenshots/cover.jpg)

**Toolshed Home Hardware** is a custom storefront **Layout** for Selldone shops: a single-seller tool shop dressed as a friendly home and yard hardware store. A light utility strip names the pickup point and the door delivery from the shop's own settings, with order tracking, help and the language and currency; a header with the house mark and the wordmark, a Departments sheet, a rounded search that asks what you are working on, saved tools, the account and the Cart pill; a row of departments with the Deals and Guides pills. Soft cards with one key spec and a full-width Add, a rounded photo hero with department chips, pickup, delivery and cash on delivery cards, deal and new-in carousels, kit or bare tool tabs, department spotlights and guides.

It runs on **[toolshed.selldone.shop](https://toolshed.selldone.shop)**, one domain of the Selldone shop Toolino. The shop's default address and its other domains carry other Layouts; Toolshed is pinned on its own domain only (see [Go Live](Go-Live)). It is built on the official [selldone/storefront](https://github.com/selldone/storefront), so Selldone's basket, checkout, payments and orders keep working underneath a new design.

## Start here

| I want to… | Page |
| --- | --- |
| Have an AI agent set it up on my shop | **[Install with AI](Install-with-AI)** |
| Set it up myself | [Manual Setup](Manual-Setup) |
| Know what my shop's data needs | [Shop Requirements](Shop-Requirements) |
| Build, upload and verify a release | [Build and Upload](Build-and-Upload) |
| Put it live on my shop or one domain | [Go Live](Go-Live) |
| Change the name, sections, pages, photos, languages | [Customize](Customize) |
| Change the colours, dark or light, the visitor switcher | [Theme and colours](Theme-and-colours) |
| Fix a problem | [Troubleshooting](Troubleshooting) |

## How a Selldone Layout works (one minute)

1. A **Layout** is a complete storefront app (Vue 3) that runs on Selldone's own servers instead of the default storefront.
2. You build it, zip it, and **upload** it to your Selldone developer account with the official [selldone-cli](https://github.com/selldone/cli). Each upload is a new **version**.
3. You **attach** a version to your shop, or to one domain of it.
4. Selldone injects **your** shop into the Layout: its title, collections, products, prices, delivery ways, payment methods, articles, languages, currencies and settings. Nothing about Toolino is hard-coded: not the name (the wordmark is your shop's title), not a price, a delivery window or an opening hour. The only shop-specific files are the photos in `skins/toolshed/photos/`; without them every photo slot shows a designed fallback made of drawings and your own products. Another shop that imports the Layout gets its own data.

## The look

| Part | Toolshed |
| --- | --- |
| Grounds | a white page with soft tint bands (`#f7faff`), plates `#edf4ff`, near-black ink `#1c222b`, muted words `#575e69`, lines `#d6e0f1`; the hero's words, the service cards and the help cards sit on the soft tint |
| Action colour | Workwear blue `#2457a6` (white words on it, 7.03:1) on buttons, the Search button, the Cart pill, the Deals pill, the save badge and the chosen state |
| Products | the shop's photos on a soft tinted plate (a light neutral in dark mode), never drawn much wider than their own pixels |
| Type and icons | Manrope for headings, the wordmark and prices; Nunito Sans for reading, buttons and the nav; sentence case everywhere (buttons too); inline line icons (the house mark, cart, grid, battery, box, tag, store, truck and order icons); no faint line drawings |
| Shapes | one shape language: a circle for round things (the house mark, the department plates, pills and buttons), 20 px for panels, cards and photos, 12 px for inner parts |
| Buttons | flat; hover changes the colour only; no line under any word (the one exception is a link inside a post's own text); focus rings inside the box |
| Photos | the hero (wide and square), the pickup and delivery photos of the service cards, About, and one photo per department (`col-<slug>.webp`) for the spotlights and the department heads; a department without one shows its own image on its plate |
| Theme | light by default, dark in the same family; four palettes (Workwear blue, Shed teal, Rust, Graphite) and a custom colour, in the footer's Theme row |
| Languages | English and Arabic (right to left); the language and currency pill in the utility strip |

## What you get

- **Header:** the utility strip on the family tint ("Pickup at <the point>" only with a pickup point, the door delivery line; Track order, Help, language and currency); the header (the house mark and wordmark, the Departments button opening a sheet of every department with its own image, two of its spec keys as quick links and its first tools, the rounded search with suggestions by name, SKU, brand and spec, saved tools, the account, the Cart pill with its count); the department row (the departments that fit, More, the Deals and Guides pills); on a phone the menu button, the wordmark, the account, the cart and the search under them, the menu a panel from the start side.
- **Footer:** help cards on the tint (Track order, Delivery and returns, the pickup point only with one, Contact us), then the wordmark and one line, Shop, Departments, Help and About us, the Theme row and the legal row, all light.
- **Home,** in this order (a section without its data hides itself): the rounded photo hero with "Projects start here", Shop all tools (and See the deals while offers run) and the busiest departments as chips; every department in two even rows; the pickup point, door delivery and cash on delivery as cards; Deals on now (a carousel, only with live offers); Kit or bare tool? (two tabs, only when the spec has both); two department spotlights (the department's photo beside its four best sellers); New in (a carousel); the brands; the guides as a magazine grid.
- **Cards:** the tool on a soft plate with "Save n%" (or Kit / Bare tool, only from the product's own "Battery Included" / "Power Package" rows) and a save heart; the brand, the name, one key spec (the department's first filter key the product has), the price with the was-price and the saving, a full-width Add to cart (then − n + in place) and a Compare tick.
- **Department, search, deals, brand and every tool:** the breadcrumb and head (a department's name, line and photo), department chips, the deals band, a filter sidebar from 1200 px (a side sheet below): departments, brand, kit or bare tool, the department's own spec keys, price bands and boxes, on offer; the sort; five cards a row; the filter choices are soft pills. `?brand=`, `?kit=kit|bare` and `?f=Key:Value` open a filtered listing.
- **Product page:** the gallery; the brand, name, SKU, key specs, the kit note and what is in the box; a sticky buy box (price, saving, stock, how to get it from the shop's ways, Add to cart, Compare, Save, cash on delivery, returns); a section bar for Overview, Specifications, Batteries that fit (a bare tool's own platform and voltage) and Reviews (an honest "No reviews yet" with the shop's rating criteria); similar tools.
- **Compare and quick view:** the picks side by side, "Only differences" and "Copy link"; a quick view from each card.
- **Cart and checkout:** a cart drawer (the lines with "− n +", the receipt, Checkout and View cart, "Often added"); the cart page; the checkout (contact, the delivery ways that reach the address or the pickup point, the address sheet with its map) up to Selldone's payment window.
- **Orders and account:** the order page with its progress and messages, the buyer's orders, addresses and saved tools.
- **Content pages:** Guides (the journal; a post shows its cover once, with its caption), About, Contact, FAQ, Terms, Privacy; Brands, the pickup point (its map, when to collect, the shop's note) and Delivery and returns, all from the shop's own settings, each with an honest empty state.

Toolshed is a skin of the Layout base (`layout-base`: Pralino 1.0.7 made neutral, itself from Domino and Bakini Noir) and keeps that buy flow underneath (Selldone's and the Kalio base's scripts for the bag, checkout, order, account, sign-in and compare); its colours, type, shapes, wordmark, home sections and photos are its skin's (`skins/toolshed/skin.json`).

## Screens

| Desktop | Phone |
| --- | --- |
| ![Home](https://raw.githubusercontent.com/selldone-custom-layouts/official-toolshed/main/docs/screenshots/desktop-home.jpg) | ![Home on a phone](https://raw.githubusercontent.com/selldone-custom-layouts/official-toolshed/main/docs/screenshots/phone-home.jpg) |
| ![A collection](https://raw.githubusercontent.com/selldone-custom-layouts/official-toolshed/main/docs/screenshots/desktop-category.jpg) | ![A collection on a phone](https://raw.githubusercontent.com/selldone-custom-layouts/official-toolshed/main/docs/screenshots/phone-category.jpg) |
| ![A product](https://raw.githubusercontent.com/selldone-custom-layouts/official-toolshed/main/docs/screenshots/desktop-product.jpg) | ![A product on a phone](https://raw.githubusercontent.com/selldone-custom-layouts/official-toolshed/main/docs/screenshots/phone-product.jpg) |
| ![The bag](https://raw.githubusercontent.com/selldone-custom-layouts/official-toolshed/main/docs/screenshots/desktop-cart.jpg) | ![The bag on a phone](https://raw.githubusercontent.com/selldone-custom-layouts/official-toolshed/main/docs/screenshots/phone-cart.jpg) |

The photos were generated with Magnific (Freepik) for Toolino under the owner's plan.

## Tested

Every release is checked before it goes up (the production bundle through the live shop's own HTML) and on the live shop after it is pinned (the full suite, each check at `TOTAL 0`). The table for each version is in the repository's [`README.md`](https://github.com/selldone-custom-layouts/official-toolshed/blob/main/README.md#tests).

## Links

- Live shop: <https://toolshed.selldone.shop>
- Repository: <https://github.com/selldone-custom-layouts/official-toolshed>
- What Toolshed is, how the mockup became the Layout, the colour family, the shape language, photos, data rules, checks and releases: [`LAYOUT.md`](https://github.com/selldone-custom-layouts/official-toolshed/blob/main/LAYOUT.md); the base it is skinned from: [`BASE.md`](https://github.com/selldone-custom-layouts/official-toolshed/blob/main/BASE.md)
- All official custom Layouts: <https://github.com/selldone-custom-layouts>
- Selldone: <https://selldone.com>
