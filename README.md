# Streamly

A responsive, accessible landing page for **Streamly** — a fictional streaming
service built as a front-end portfolio piece (styled after popular streaming
platforms). Pure HTML + CSS, no build step, no JavaScript framework.

> **Note:** "Streamly" is a placeholder brand created for demo/portfolio
> purposes only and is not a real product.

## Project structure

```
streamly/
├── index.html
├── css/
│   └── style.css
├── images/         
├── README.md
└── LICENSE
```

## Images used in this project

The HTML references the following images, stored in the `images/` folder:

| File                        | Used for                              | Suggested size |
|------------------------------|----------------------------------------|-----------------|
| `hero.png`                   | Hero section background                | 1920×1080       |
| `flat-screen.png`             | "Watch on your TV" feature             | 1200×900        |
| `download-shows.png`          | "Download your shows" feature          | 1200×900        |
| `watch-everywhere.png`        | "Watch everywhere" feature             | 1200×900        |
| `kids-profile.png`            | "Create profiles for kids" feature     | 1200×900        |
| `glass-horizon.png`           | Movie poster — Glass Horizon           | 400×600         |
| `midnight-ledger.png`         | Movie poster — Midnight Ledger         | 400×600         |
| `paper-tide.png`              | Movie poster — Paper Tide              | 400×600         |
| `iron-season.png`             | Movie poster — Iron Season             | 400×600         |
| `static-bloom.png`            | Movie poster — Static Bloom            | 400×600         |
| `road-trip.png`               | Movie poster — Road Trip               | 400×600         |
| `north-line.png`              | Show thumbnail — Northline              | 500×300         |
| `harbor-signal.png`           | Show thumbnail — Harbor Signal          | 500×300         |
| `firebreak.png`               | Show thumbnail — Firebreak              | 500×300         |
| `wednesday.png`               | Show thumbnail — Wednesday              | 500×300         |

All `<img>` tags already have correct `width`/`height`/`alt` attributes and
`loading="lazy"`, so the page works as soon as these files are in place.

## Running locally

No build tools required. Just serve the folder:

```bash
# Python
python3 -m http.server 8000

# Node
npx serve .
```

Then open `http://localhost:8000` in your browser.

## What was fixed / improved in this pass

- **Fixed a real bug:** `html`/`body` referenced an undefined CSS variable
  `--bone`, which silently fell back to the browser default background
  instead of black. Replaced with the existing `--color-bg` token and
  consolidated the duplicate rule into the reset section.
- **Renamed mismatched image files** so filenames match their content
  (e.g. `iron-man.png` → `iron-season.png`, `the-mid-night-ledger.png` →
  `midnight-ledger.png`, `northern-limit-line.png` → `north-line.png`,
  `safe-harbor.png` → `harbor-signal.png`) — avoids confusion and also
  sidesteps any accidental trademark-name collisions (e.g. "Iron Man").
- **Fixed poster/thumbnail cropping:** movie posters and show thumbnails now
  use properly-ratioed source images (2:3 for posters, 5:3 for thumbnails)
  so `object-fit: cover` displays them cleanly without cutting off
  important content like titles or faces.
- **Responsive layout tuning:** moved the hero/newsletter form's
  input-and-button row layout from the `425px` breakpoint to `768px`, since
  many modern phones (e.g. iPhone 14 Pro Max at 430px) are wider than 425px
  and were incorrectly triggering the desktop-style side-by-side layout.
- **Accessibility:**
  - Added `aria-controls`/`aria-expanded` and a matching `id` on the mobile
    nav so the hamburger menu's state is announced to screen readers.
  - Wrapped star ratings so screen readers hear "Rating: 8.4" instead of a
    raw star glyph followed by a bare number.
  - Added a `:focus-visible` rule that also covers the language `<select>`
    wrapped in a `<label>`.
  - Replaced the invisible checkbox hiding technique (`display: none`, which
    removes it from the accessibility tree in some browsers) with an
    off-screen-but-present technique so the toggle stays keyboard/AT
    reachable.
- **Forms:** added `novalidate` + `inputmode="email"` and a subtle
  `:invalid` state so mobile keyboards show the right layout and invalid
  input is visible before submit, without ugly native browser bubbles.
- **Performance:** added `decoding="async"` to all images, and background
  colors behind CSS `background-image` declarations (hero, newsletter,
  movie/show cards) so there's no flash of unstyled background while the
  image loads.
- **SEO / sharing:** added `theme-color` and Open Graph meta tags so the
  page has a proper preview image/title when shared on social platforms.
- **Print stylesheet:** added a minimal `@media print` block that hides the
  nav, forms, and newsletter band and switches to a light background for
  anyone who prints the page.

## Browser support

Uses modern CSS (`clamp()`, `aspect-ratio`, `:has()`, `backdrop-filter`).
Works in current Chrome, Edge, Firefox, and Safari. `:has()` is used only for
a focus-style enhancement and degrades gracefully (no error, just a slightly
less visible focus ring) in older browsers.

## License

MIT — see [LICENSE](./LICENSE). The code is free to use and modify; the
"Streamly" name/branding is a placeholder and not an asset you need to keep.
