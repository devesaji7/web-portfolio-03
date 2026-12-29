# Tactile Atelier

An open-source portfolio platform for product, UI/UX and brand designers. Next.js App Router, strict TypeScript, Tailwind CSS, fully static.

## Config Studio

> **[Open Config Studio](https://example.com/)**
> Owner slot: replace this link with your external configurator. The generator lives outside this repository.

## Screenshots

| Light: Warm Gallery Paper | Dark: Obsidian Studio Room |
| --- | --- |
| ![Home, light](docs/screenshots/home-light.jpg) | ![Home, dark](docs/screenshots/home-dark.jpg) |

| Case study | Mobile |
| --- | --- |
| ![Case study](docs/screenshots/case-study.jpg) | ![Mobile home](docs/screenshots/home-mobile.jpg) |

## Deploy

Replace `OWNER/REPO` with your repository.

[![Deploy to GitHub Pages](https://img.shields.io/badge/Deploy-GitHub%20Pages-141413?logo=github)](https://github.com/OWNER/REPO/actions/workflows/deploy.yml)
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/OWNER/REPO)
[![Deploy to Cloudflare Pages](https://img.shields.io/badge/Deploy-Cloudflare%20Pages-F38020?logo=cloudflare)](https://dash.cloudflare.com/?to=/:account/pages/new)

| Target | Settings |
| --- | --- |
| GitHub Pages | Settings, Pages, Source: GitHub Actions. Push to `main`. |
| Vercel | Import the repository. Defaults work. |
| Cloudflare Pages | Build command `npm run build`, output directory `out`. |

## Run locally

```bash
npm ci
cp .env.example .env
npm run dev
```

`npm run build:static` writes the static site to `out/`. A plain `npm run build` produces a Node server build with `/api/health`, used for hosted previews. That route needs `DATABASE_URL`; static export excludes it.

## Make it yours

| File | Controls |
| --- | --- |
| `config/portfolio.config.ts` | Identity, links, section toggles, experience, clients, capabilities, process, uses, shipped URLs, brand archive, testimonials, inquiry routing |
| `config/theme.config.ts` | Palette presets, default mode, mode switch, geometry |
| `config/seo.config.ts` | Canonical URL, titles, descriptions, `llms.txt` and Schema.org fields |

Empty social strings hide their icon. Empty `experience`, `clients`, `testimonials` or `brandArchive` arrays hide their sections.

**All shipped sample names, clients, quotes, metrics and contact details are fictional. Replace them before you publish.** The sample social links point to each network's home page.

### Add a journal essay

Drop a file in `content/journal/`. The file name becomes the URL.

```md
---
title: "Essay title"
thesis: "One line."
date: 2026-02-01
topic: "Craft"
tags: ["Type"]
featured: false
cover: "/images/brand-system-2.jpg"
---
```

GitHub-flavoured tables work. Two images in one paragraph become a side-by-side comparison. Fence a block as `tokens` for a token spec. Start a quote with `> [!NOTE]`, `[!TIP]`, `[!WARNING]` or `[!DECISION]` for a callout.

### Add a case study

Drop a file in `content/work/`. Copy `content/work/ledgerline-payouts.md` as a starting point.

| Field | Purpose |
| --- | --- |
| `categories` | `Product UX`, `Brand Identity`, `Design Systems`, `Redesigns` |
| `featured`, `order`, `showcase` | Home placement; `compare` or `stage` |
| `cover`, `mobile` | 16:10 desktop plate and 390x844 phone screen |
| `beforeImage`, `afterImage` | Enables the comparator; use matching dimensions |
| `critiqueImage`, `hotspots` | `x` and `y` in percent, plus `label`, `rationale`, `impact` |
| `palette`, `typography`, `spacing` | Design DNA strip |
| `gallery` | Extra lightbox plates with `width` and `height` |

### Shipped website URLs

Add entries to `shippedProjects`. On every build the extractor reads each page's title, description, `og:image` and favicon, and stores optimised copies in `public/cache/projects/`. Private, loopback and link-local addresses are refused, requests time out after 5 seconds, and unreachable sites fall back to a local plate. Any `custom*` override wins.

### Images

`npm run plates` regenerates the mockups, social card and monogram from your config. It overwrites files in `public/`, so keep your own artwork under different names.

## Attribution

The creator credit is part of the shell layout and is checked at build time. It appears as a page-source banner and a small `</>` icon in the footer.

## License

MIT
