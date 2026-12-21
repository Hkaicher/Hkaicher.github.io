# hkaicher.github.io — Personal portfolio

Live site: **https://hkaicher.github.io/**

Portfolio of Mohammad Hamdan Kaicher — MIS and Business Intelligence Analyst, Dhaka, Bangladesh.
Static single-page site (HTML + CSS + vanilla JS, no build step), hosted on GitHub Pages from
the `main` branch root.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole site: markup, styles, `PROJECTS` data array and interactions |
| `assets/portrait.webp` | Hero portrait (480×606 WebP) |
| `assets/akij.webp`, `nobayon.webp`, `ligion.webp`, `expo.webp`, `energypac.webp` | Company logos (2× display size, WebP) |
| `assets/og-preview.png` | 1200×630 link-preview card (Open Graph / Twitter) |
| `robots.txt` | Allows search engines and points to the sitemap |
| `sitemap.xml` | Single-URL sitemap |

## Editing

- **Projects / text / links** — edit the `PROJECTS` array near the bottom of `index.html`; cards, filters
  and the details dialog are all rendered from it.
- **Profile / experience / skills** — edit the semantic HTML sections in `index.html`.
- **Contact** — email, phone and WhatsApp links are in the Contact section and the `Person` JSON-LD in
  the `<head>`; keep both in sync.
- **Link preview** — replace `assets/og-preview.png` (1200×630) and keep the `og:image` / `twitter:image`
  URLs pointing at it.

## Publishing

Push to `main`; GitHub Pages redeploys automatically (repo name = `Hkaicher.github.io` → served at the
account root). No dependencies, no workflow needed. Preview locally by opening `index.html` in a browser
or `python -m http.server`.
