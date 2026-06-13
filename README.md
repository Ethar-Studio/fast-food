# SMASH — Smash Burgers (Riyadh)

A small static website for **SMASH**, a smash-burger spot in Riyadh, Saudi Arabia.
Plain HTML + inline CSS — no build step, no framework, no dependencies.

## Pages

| Page | File | What's on it |
|------|------|--------------|
| Home | `Smash.dc.html` | Single full-screen hero (no scrolling) — nav, headline, buttons, marquee |
| Menu | `Menu.dc.html` | Full menu — Burgers, Sides, Shakes (prices with the riyal symbol) |
| Find us | `Location.dc.html` | Receipt-style card — live Open/Closed status, address, weekly hours (today highlighted), directions, delivery apps |

All three share the same red/cream **SMASH** branding and a top navigation bar
that links the pages together (`Home` · `Menu` · `Find us`).

The **Home** page is locked to exactly one screen height (`height:100vh` with
`overflow:hidden` on the page), so it never scrolls. The address/links that used to
live in the home footer now live on the Menu and Find us pages.

## Running it

It's static HTML, so just open a page in a browser:

- **Double-click** `Smash.dc.html`, or
- Serve the folder (e.g. VS Code **Live Server**) and visit `http://127.0.0.1:5500/Smash.dc.html`

> Note: the files keep the `.dc.html` extension from the original template, but they
> are now **plain HTML** — the old `support.js` / `{{ }}` templating was removed because
> that runtime wasn't present, which is why prices showed as literal `{{ item.price }}`.

## Editing content

Everything is hand-written HTML — open the file and edit the text directly.

- **Menu items / prices** — in `Menu.dc.html`, each item is a `.row` block:
  ```html
  <div class="row">
    <div class="name"><b>The Original</b><span>...description...</span></div>
    <div class="lead"></div><div class="price"><span class="riyal"></span>28</div>
  </div>
  ```
- **Address / hours / contact** — in `Location.dc.html` (and the Menu/Find us footers).
- **Navigation links** — the `<nav>` block at the top of each page.

## Money

Prices are shown in **Saudi Riyals** using the official 2025 riyal symbol,
rendered from `riyal.svg`. In the markup the symbol is a span:

```html
<div class="price"><span class="riyal"></span>28</div>
```

The `.riyal` class (defined in each page's CSS) draws the SVG via a CSS `mask`,
so the symbol automatically inherits the surrounding text colour (red on the menu).
To resize it, change the `width`/`height` on the `.riyal` rule. `riyal.svg` must
stay in the same folder as the HTML files.

Current pricing:

| Burgers | | Sides | | Shakes | |
|---|---|---|---|---|---|
| The Original | SAR 28 | Fries | SAR 12 | Vanilla | SAR 15 |
| Double Stack | SAR 38 | Cheese Fries | SAR 16 | Chocolate | SAR 15 |
| Bacon Smash | SAR 38 | Onion Rings | SAR 16 | Salted Caramel | SAR 18 |
| Cheese Please | SAR 32 | Slaw | SAR 12 | Strawberry | SAR 18 |
| The Veg | SAR 28 | | | | |

## Location

King Fahd Road, Al Olaya, Riyadh 12333, Saudi Arabia
Open daily, 11am – late · +966 11 555 0142 · hello@smashburgers.sa

> The address, phone, and email are **placeholders** — swap in the real details.

## Find us page (live status)

`Location.dc.html` is a receipt-style card. A small vanilla `<script>` at the bottom
reads the current day/time and:

- shows **OPEN NOW** (green) or **CLOSED** (red) plus "Open until …" / "Opens …",
- highlights today's row in the weekly hours list.

Opening hours live in the `sched` object in that script (`o` = open hour, `c` = close
hour on a 24-hour clock; a value over 24 means past midnight, e.g. `25` = 1am).
Edit those numbers and the matching `.hrow` label text to change the hours.

## To-do / placeholders

- "Deals" and "Order now" links currently point to `#` — wire them up when ready.
- The HungerStation / Jahez links point to the apps' home pages — swap in your
  actual store URLs when you have them.
