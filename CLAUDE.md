# Gecko Coffee website

Online shop for Gecko Coffee, a specialty coffee micro-roastery in Ciudad del Este, Paraguay. Owner: Patrick.

- Live: https://geckocoffee.com.py (also geckocoffee.vercel.app)
- Hosting: Vercel, deploys automatically from `main` in about a minute
- Plain HTML, CSS and JavaScript. No build step, no framework, no folders: every file sits in the repo root.
- The site is in Spanish (Paraguay), with a full German version under `/de/`. Talk to Patrick in English.

## How Patrick wants to work

- Show the change before it goes live, unless it is a verified one-line fix. Commit only after he says go.
- Preview visual changes on the live pages in the browser pane first. An injected preview vanishes on reload: say so.
- After pushing, check the live site (prices, layout, phone width), not just the code.
- Never change the header's look or the nav without being asked.
- Prices are written `60.000 Gs`: dot as thousands separator, " Gs" after.

## Files

| File | What it is |
| --- | --- |
| `index.html` | Home (redesigned Dec 2026): hero with flower photo, benefits bar, 3 featured coffees (Esencia, Tropical, Imperial; no prices), origin and traceability, how to order, about (roasting), contact form. Keeps the Google Search Console meta tag: do not remove it. Styles are the `.rh-*` classes at the end of `style.css`; motion is CSS only and respects reduced-motion. |
| `cafes.html` | Catalogue. Filter chips (Todos / Micro-lotes / Nano-lotes), two `.catalogue-block` sections (**Micro-lotes** first, then **Nano-lotes**) of `.pc` cards, and a help block at the bottom. Card images are the `*-front.png` label images (Tropical uses `tropical-cuadrado.png`). |
| `producto-*.html` | One page per coffee (see below). |
| `cart.html` | Cart and order form. |
| `guia-del-cafe.html` | Coffee guide: Molienda, Agua, Preparación, Reposo, Conservación. |
| `informacion.html` | Envíos, Tueste, Cambios, Preguntas. |
| `script.js` | Shared on every page: side menu, footer, WhatsApp button, favicon, cart, order email, sale. |
| `style.css` | All styles. |
| `de/*.html` | German twins of every page above (see German version). |
| `sitemap.xml`, `robots.txt` | SEO. Add every new product page (and its `de/` twin) to the sitemap. |

`script.js` injects the side menu, the footer (into the empty `<footer></footer>`), the WhatsApp bubble and the favicon. Never hand-write those into a page.

## German version (`/de/`)

German pages live in `de/` (same file names: `de/index.html`, `de/cafes.html`, `de/producto-*.html` …), served at `geckocoffee.com.py/de/`. Aimed at the German community in Paraguay. Everything is translated except **coffee names** (Encanto, Imperial, …), farms and producers, which stay as is.

- `script.js` and `style.css` are shared. `script.js` reads `<html lang>` and uses the `TEXT` table (`es` / `de`, via `T("key")`) for its own strings: menu, footer, cart, toasts, sale bar, form messages. Images and CSS in `de/` pages use `../` paths.
- Language switch: "Español · Deutsch" in the side menu and the footer (injected by `script.js`). It links to the same page in the other language. The header was not changed.
- Orders from German pages are stored and emailed in Spanish (grind is normalised), with an extra "Idioma: Alemán" line and "(alemán)" in the email subject, so Patrick can reply in German.
- Every page has `hreflang` links (es/de). `sitemap.xml` lists both versions. `vercel.json` redirects `/de` to `/de/`.
- **When a page, price, description or coffee changes, update its `de/` twin too.** Prices and the sale are shared automatically (the HTML keeps the full price in both). New coffee: also add `de/producto-<name>.html` and its card in `de/cafes.html`.
- Tone: informal "du", natural German, "Spezialitätenkaffee", "Micro-Lots / Nano-Lots", SCA score with a comma (92,25).

## Orders

There is no payment gateway yet (card payment with Bancard vPOS is planned: Patrick needs to apply for it first). `submitOrder()` posts the cart to FormSubmit, which emails geckocoffees@gmail.com; Patrick follows up on WhatsApp (+595 981 197 868). The cart lives in `localStorage` under `geckoOrder`. `addToOrder(product, grind, size, unitPrice, quantity)` is what product pages call.

## Product pages

Adding or changing a coffee: follow the `gecko-nuevo-cafe` skill. The essentials:

- Template: copy `producto-tropical.html`.
- The carousel's thumbnails call `showProductImage(0)`, `(1)`, `(2)` … contiguous from 0, in the same order as the `productImages` array. Skipping a number breaks it.
- Image filenames must match the repo exactly, including spaces and case (`java -01.png` has a space).
- A price lives in five places, which must agree: the size button's `data-price`, `#selected-price`, `let selectedSizePrice` and `let selectedSize` in the page script, and the card on `cafes.html` (`data-price250` and `data-price1k` on the `<article class="coffee-card pc">`, plus the two numbers in the card's size menu and the first price shown, both written by `script.js` on load but kept in the HTML for no-JS). The card shows 250 g first and a small arrow opens a menu with 250 g and 1 kg.
- Sizes are 250 g and 1 kg (Tropical: 250 g only).
- Presentation: "En granos" is preselected. "Molido" (German "Gemahlen") reveals a "Molido para" row: Espresso, Moka, Filtro, Prensa francesa. The price is the same as whole beans. The cart stores it as `Molido · <method>` (always Spanish); `grindName()` in `script.js` translates it for German pages and the order email. Adding to the cart is blocked until a method is chosen. Copy the grind block (HTML + `selectGrind`, `selectMethod`, `currentGrind`, `updateSelectionMessage`) from an existing product page.

Current full prices (250 g / 1 kg, Gs):

| Coffee | Section | 250 g | 1 kg |
| --- | --- | --- | --- |
| Encanto | Micro-lotes | 60.000 | 220.000 |
| Imperial | Micro-lotes | 70.000 | 260.000 |
| Paraíso | Micro-lotes | 60.000 | 220.000 |
| Dorado | Micro-lotes | 50.000 | 180.000 |
| Regio | Micro-lotes | 75.000 | 280.000 |
| Esencia | Nano-lotes | 90.000 | 340.000 |
| Tropical | Nano-lotes | 120.000 | — |

Update this table when a price changes.

## Sales

`SALE` at the top of the sale section in `script.js` sets the name, percent, start and end (Paraguay time, UTC−3). While it is active, the script shows the old price crossed out with the new one on cards and product pages, adds a "−20%" badge, puts a bar on the home page, and tags cart items. The HTML always keeps the **full** price; the discount is worked out on page load, so a sale needs no revert. To run another sale, edit `SALE`.

Black Friday 2026: 20% off, 19–30 November (ended).

**Single-coffee discounts:** `PRODUCT_DISCOUNTS` in `script.js` (key = file name without `producto-`/`.html`). Tropical has a permanent 10% (since Dec 2026): "−10%" badge on cards, crossed-out price on cards and product page, tag in the cart. The HTML keeps the full price. Remove the line to end it. If a store-wide sale is also active, the bigger percent wins.

## Motion

Home motion is decoration only and respects reduced-motion: CSS hero zoom, fade-up and scroll reveals; `initHomeMotion()` in `script.js` (gold lines in "Cómo pedir"; the origin section has no motion, Patrick did not like it); `bumpCart()` bounces the cart button when something is added. On phones the 3 featured coffees stay in one row (label and name only).

## Design

- Colors: background `#fbf9f5`, header cream `#f5f1e8`, text `#24211d`, gold `#b68235`, dark gold `#7d5411`, footer `#1d1b18`.
- Fonts: Cormorant Garamond for headings, Lora for body (Google Fonts).
- Buttons: 2px radius, gold outline; primary filled `#7d5411`.
- Section label + line: `.catalogue-label-row` / `.catalogue-label` / `.catalogue-rule`.

## Known loose ends

- (Fixed with the German version: the sitemap now lists all product pages.)
- The footer's Facebook link points to `https://www.facebook.com`, not a Gecko Coffee page.
