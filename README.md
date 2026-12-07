# dulceilustra.com

A bilingual (Spanish/English) portfolio website for **@dulceilustra** (Dulce),
an illustrator and digital artist based in Barcelona. The site showcases her
work across four categories — digital art, paintings, drawings, and comics — and
provides a contact point for commissions, collaborations, and catalogs.

**Live site:** [https://dulceilustra.com/](https://dulceilustra.com/)

## Key Features & Visual Design

- **Editorial, monochrome aesthetic.** An off-white/grey palette with a
  `Staatliches` display face and `Roboto` body text gives the portfolio a clean,
  gallery-like, print-inspired feel.
- **Fully bilingual (ES/EN).** Every heading, label, and body of text ships in
  both languages, rendered side by side or stacked via `lang` attributes.
- **Layered typographic effects.** 3D stacked headings built with layered
  `text-shadow` (no images) for the "New art", "Gallery", and social headings.
- **Custom gallery.** Four categories (digital art, paintings, drawings, comics)
  rendered from 11ty collections, each item opened in a native `<dialog>` modal
  with prev/next navigation that preserves the section hash.
- **Animated media.** A compressed WebM "Colorcitos" animation with custom
  play/pause controls, a poster thumbnail, auto-hiding controls, and a YouTube
  link.
- **Drag/swipe carousel.** A comics carousel supporting button, touch-swipe, and
  mouse-drag navigation with wrap-around.
- **Link prefetching.** A small vanilla-JS prefetch layer warms the gallery page
  on load and prefetches individual artwork on hover, focus, and touch.
- **Typography.** `Staatliches` (headings) and `Roboto` (body), loaded via
  Google Fonts.
- **Optimized media.** WebP images, a compressed WebM video, and a
  poster thumbnail; CSS is minified with cssnano on build.

## Tech Stack & Architecture

| Layer                 | Technology                                                      |
| --------------------- | --------------------------------------------------------------- |
| Static Site Generator | [Eleventy (11ty)](https://www.11ty.dev/) v3                      |
| Templating            | Liquid + HTML                                                   |
| Markdown              | markdown-it (with `markdown-it-attrs`)                          |
| CSS                   | Custom CSS + [PostCSS](https://postcss.org/) / [cssnano](https://cssnano.co/) |
| JavaScript            | Vanilla JS (carousel, video controls, prefetch, gallery nav)    |
| Fonts                 | Staatliches (headings), Roboto (body)                           |
| Deployment            | GitHub Pages (`docs/` directory, custom domain)                 |

The 11ty config defines one collection per gallery category (plus a `Latest`
variant per category and a `newArt` collection for the homepage), each tagged
with a URL hash used to deep-link artwork from the gallery sections.

```
├── _content/               # Eleventy source content
│   ├── _data/              # Global data (site metadata, nav, gallery copy)
│   ├── gallery/            # Artwork items organized by category
│   │   ├── digital-art/  paintings/  drawings/  comics/
│   ├── index.md            # Home page
│   ├── bio.html            # Bio page (bilingual)
│   ├── contact.md          # Contact page (bilingual)
│   └── 404.md              # 404 page
├── _includes/              # Layouts, components, CSS, images, media
│   ├── layouts/            # main, home, contact, gallery, gallery item, 404
│   ├── components/         # Reusable partials (social links)
│   ├── css/                # main.css + SVG icons
│   ├── images/             # Site images (logo, bio pic, decorations)
│   └── media/              # Video animation + poster
├── docs/                   # Build output (deployed to GitHub Pages)
├── eleventy.config.js      # 11ty config (collections, passthrough copy)
├── postcss.config.js       # cssnano minification config
├── rm-build.sh             # Cleans docs/ before a rebuild
├── CNAME                   # Custom domain: dulceilustra.com
├── robots.txt              # Crawler rules
└── package.json            # Project manifest + scripts
```

## Deployment & Hosting

The site is hosted on **GitHub Pages** from the committed `docs/` directory.
There is no CI pipeline — the build runs locally and the `docs/` output is
committed and pushed.

1. `npm run build` produces the static site into `docs/` (cleaning it first and
   minifying the CSS with cssnano).
2. `docs/` is committed to the repository.
3. The custom domain `dulceilustra.com` is configured via the root `CNAME` file
   (which 11ty copies into the build output), pointing DNS to GitHub Pages.

## Local Development

```bash
# Install dependencies
npm install

# Start the Eleventy dev server with live reload
npm run dev

# Build the static site and minify CSS into docs/
npm run build

# Serve the built docs/ folder on http://localhost:8081
npm run serve
```

## License

ISC
