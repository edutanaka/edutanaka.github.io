# CLAUDE.md

Guidance for agents working in this repository.

## Overview

Static HTML site for edutanaka.me (personal / consulting landing page), deployed via GitHub Pages behind Cloudflare. No build system — files are served as-is.

## Deployment

`git push` to `main` deploys automatically via GitHub Pages. The `.nojekyll` file disables Jekyll processing so raw HTML is served directly. The custom domain is configured in `CNAME` (`edutanaka.me`).

## Architecture

Each directory/page is independent:

- **`index.html`** — Main landing page (light Peppermint-inspired studio theme, Sankey “como ajudo”, portfolio, WhatsApp CTA). Styles in `css/site.css`. Self-hosted fonts under `fonts/` (Archivo + Source Code Pro). Logo assets as WebP/PNG under `images/`.
- **`politica-privacidade.html` / `termo-uso.html`** — Legal pages in Portuguese.
- **`robots.txt` / `sitemap.xml`** — Crawl rules and indexable URLs.
- **`whatsapp/`** — Meta WhatsApp Embedded Signup lab page (noindex; not part of the public marketing funnel).

## Analytics & Integrations (production)

Production tracking on `index.html` is **Cloudflare Zaraz only** (edge-injected):

- **GA4**, **Meta Pixel / CAPI**, and **Google Ads** are configured in Zaraz for the `edutanaka.me` zone.
- **`tnk_eid` bootstrap** in `index.html` persists an ID in `localStorage` + cookie and calls `zaraz.set("external_id", …)` for Meta EMQ. Keep this script intact when editing the head.

Lead CTA: WhatsApp `https://wa.me/12086469930` (with prefilled `text` on the landing CTAs). Zaraz click listeners typically match `a[href*="wa.me"]` / Instagram links.

## Notes for edits

- Prefer keeping the visual design of the landing page.
- Staging/lab HTML that is not the main funnel should stay out of `sitemap.xml` and blocked or `noindex`’d.
- Cloudflare / Zaraz configuration changes are outside this repo.
