# dulceilustra.com

Personal portfolio website for **@dulceilustra** (Dulce), an illustrator and digital artist based in Barcelona, Spain. Built with [Eleventy (11ty)](https://www.11ty.dev/).

## About

The site showcases Dulce's artwork across four categories: **digital art**, **paintings** (oil on canvas), **drawings** (graphite/charcoal), and **comics**. It is fully bilingual (Spanish/English) with pages for Home, Bio, Gallery, and Contact.

## Tech Stack

| Layer                 | Technology                                                                    |
| --------------------- | ----------------------------------------------------------------------------- |
| Static Site Generator | [Eleventy](https://www.11ty.dev/) v3                                          |
| Templating            | Liquid / HTML                                                                 |
| Markdown              | markdown-it                                                                   |
| CSS                   | Custom CSS + [PostCSS](https://postcss.org/) / [cssnano](https://cssnano.co/) |
| JavaScript            | Vanilla JS                                                                    |
| Fonts                 | Staatliches (headings), Roboto (body)                                         |
| Deployment            | GitHub Pages (`docs/` directory)                                              |

## Directory Structure

```
├── _content/               # Source content (Eleventy input)
│   ├── _data/              # Global data (site metadata, nav, gallery)
│   ├── gallery/            # Artwork items organized by category
│   ├── index.md            # Home page
│   ├── bio.html            # Bio page
│   ├── contact.md          # Contact page
│   └── 404.md              # 404 page
├── _includes/              # Layouts, components, CSS, images, media
│   ├── layouts/            # Page layouts (main, home, gallery, etc.)
│   ├── components/         # Reusable partials (social links)
│   ├── css/                # Stylesheets
│   └── images/             # Site images (logo, bio pic, etc.)
├── docs/                   # Build output (deployed to GitHub Pages)
├── eleventy.config.js      # Eleventy configuration
├── postcss.config.js       # PostCSS/cssnano configuration
└── package.json            # Project manifest
```

## Commands

| Command          | Description                                           |
| ---------------- | ----------------------------------------------------- |
| `npm run dev`    | Start dev server with live reload at `localhost:8080` |
| `npm run build`  | Build static site + minify CSS                        |
| `npm run serve`  | Serve the built site from `docs/` on port 8081        |
| `npm run format` | Format source files with Prettier                     |

## Build

```bash
npm install
npm run build
```

The static output is written to `docs/`, ready for GitHub Pages or any static host.

## Development

```bash
npm run dev
```

Starts the Eleventy dev server with hot reload. Edits to `_content/` and `_includes/` are reflected immediately.

## Deployment

The `docs/` directory is committed to git and deployed via GitHub Pages. The custom domain `dulceilustra.com` is configured via the `CNAME` file.

## License

ISC
