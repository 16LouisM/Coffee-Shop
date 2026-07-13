# ☕ The Coffee Shop

A warm, artisan-style website for a neighborhood coffee shop, built with plain HTML5 and CSS3 — no frameworks, no build tools, no dependencies.

## Features

- Four-page site: Home, Menu, Events, Contact
- Crossfading hero image slider on the homepage
- Responsive card-based events gallery
- Styled, zebra-striped menu table
- Contact form with a coffee-themed, accessible design
- Sticky navigation with an animated underline on hover
- Fully responsive, from mobile up to desktop
- Respects `prefers-reduced-motion` and includes visible keyboard focus states

## Tech Stack

- **HTML5**
- **CSS3** — custom properties, Flexbox, Grid, keyframe animations
- **Fonts** — [Fraunces](https://fonts.google.com/specimen/Fraunces) (display) + [Work Sans](https://fonts.google.com/specimen/Work+Sans) (body), loaded via Google Fonts
- No JavaScript, no package.json, no build step

## Project Structure

```
Coffee-Shop/
├── index.html      # Home — hero slider, promo banner, location
├── menu.html       # Menu — categorized price table
├── events.html     # Events — card gallery
├── contact.html    # Contact — form + social links
├── styles.css      # Shared stylesheet for all pages
└── images/         # Photography, logo, and promo graphics
```

## Getting Started

This is a static site, so there's nothing to install.

**Option 1 — Open directly**
Double-click `index.html` or open it in your browser.

**Option 2 — Local server (recommended)**
Fonts and some layout features behave more reliably when served over `http://` rather than `file://`:

```bash
# Python 3
python3 -m http.server 8000

# Node (if installed)
npx serve .
```

Then visit `http://localhost:8000`.

**Option 3 — Deploy for free**
Since there's no backend, this repo is a good fit for [GitHub Pages](https://pages.github.com/): Settings → Pages → set the source branch to `main` and the folder to `/root`.

## Pages

| Page    | File           | Description                                              |
|---------|----------------|-----------------------------------------------------------|
| Home    | `index.html`   | Hero slider, welcome message, promo banner, location       |
| Menu    | `menu.html`    | Coffee, tea, pastries, breakfast, and dessert menu with prices |
| Events  | `events.html`  | Baking workshops, coffee tastings, and barista demos       |
| Contact | `contact.html` | Contact form plus email and Instagram links                |

## Design System

Colors and type are defined once as CSS custom properties at the top of `styles.css`, so the whole site can be re-themed from a single place.

| Token          | Value     | Used for                            |
|----------------|-----------|--------------------------------------|
| `--espresso`   | `#2e1c12` | Headings, footer background          |
| `--coffee`     | `#6f4e37` | Header/nav background, buttons       |
| `--cream`      | `#faf6ee` | Page background                      |
| `--parchment`  | `#efe4d2` | Card and table backgrounds           |
| `--gold`       | `#b8873f` | Accents, focus rings, hover underline|
| `--sage`       | `#6b7a54` | Secondary accent                     |

## Customizing

- **Menu items** — edit the rows inside `<table class="menu-table">` in `menu.html`
- **Events** — copy an existing `.event-card` block in `events.html` and swap the image, title, and text
- **Colors or fonts** — change the variables in the `:root` block at the top of `styles.css`
- **Slider images** — add or remove `<img class="slide">` elements inside `.slider` in `index.html`; if you change the count, update the matching `.slide:nth-child(n)` delays in `styles.css` so the crossfade timing still lines up

## Notes

- The contact form (`contact.html`) currently submits to `action="#"`, so it's front-end only. To make it actually send messages, wire it up to a backend endpoint or a form service such as [Formspree](https://formspree.io/) or [Netlify Forms](https://www.netlify.com/platform/core/forms/).

## License

No license has been added yet. If you plan to share or reuse this project, consider adding one (e.g. [MIT](https://choosealicense.com/licenses/mit/)).
