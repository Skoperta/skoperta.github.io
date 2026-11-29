# skoperta.github.io

Company website for Skoperta Ltd, served by GitHub Pages from the root of the `main` branch at https://skoperta.com/ (the `CNAME` file holds the custom domain; skoperta.github.io redirects there). Plain HTML and CSS: no build step, no JavaScript, no third-party scripts, no cookies.

## Structure

| Path | Purpose |
|---|---|
| `index.html` | Landing page: what we do, how we work, contact |
| `privacy/index.html` | Privacy notice (website, email, products) |
| `apps/index.html` | List of our apps, linking each app's page, support and privacy pages |
| `apps/<slug>/index.html` | App page: what the app does, screenshots, App Store link (images in `apps/<slug>/images/`) |
| `apps/<slug>/support/index.html`, `apps/<slug>/privacy/index.html` | Support page and privacy policy for each app |
| `templates/app-page.html` | Starting point for a new app page (noindex, disallowed in `robots.txt`) |
| `404.html` | Not-found page (GitHub Pages serves it automatically) |
| `assets/css/style.css` | Design tokens (colours, type, spacing) and layout, shared by every page |
| `assets/hero/hero-scene.svg` | Animated hero scene (pure SVG + CSS, transparent, follows dark mode, still under reduced motion). Hero number is marked `HERO NUMBER` in the file |
| `assets/hero/hero-scene-apps.svg`, `-privacy.svg`, `-404.svg` | Page scenes beside the opening of Apps (Sprout launches the three apps from a phone), Privacy (Sprout guards a "0 cookies" padlock as cookies bounce off a shield) and 404 (Sprout hunts for a lost page with a magnifying glass). Generated: edit `templates/hero-scenes.py` and run `python3 templates/hero-scenes.py`, which also picks up changes to `hero-scene.svg` |
| `assets/hero/hero-poster-light.webp`, `hero-poster-dark.webp` (+ `.png`) | Static poster frames of the hero scene at 2x |
| `assets/why/why-gauge.json` | "Why it matters" detail as Lottie: the S fills a ring gauge to 60 % (`fill` 0-3 s one-shot, then `idle` 3-11 s loop). The page uses an inline SVG twin in `index.html`, animated by scroll in `style.css` (`.why-mark`) |
| `assets/why/why-gauge-poster-dark.webp`, `-light.webp` | Static poster frames of the 60 % state at 2x |
| `assets/work/card-perch.json` | "What we do" detail as Lottie: the S perched on a card edge, reading (10 s loop). The page uses an inline SVG twin on the first card in `index.html`, styled in `style.css` (`.card-mark`) |
| `assets/work/card-perch-poster-dark.webp`, `-light.webp` | Static poster frames at 2x |
| `assets/favicon.svg`, `assets/favicon.png`, `assets/apple-touch-icon.png` | Site icons |
| `robots.txt`, `sitemap.xml` | Crawler permissions and page list |
| `CNAME` | Custom domain, managed by GitHub Pages settings; do not edit by hand |
| `.nojekyll` | Disables Jekyll processing |

## Conventions

- One folder per page with an `index.html` inside, so URLs stay clean (`/privacy/`, `/apps/<slug>/support/`).
- Every page links `/assets/css/style.css` and reuses the header and footer markup from `index.html`. Mark the current page's nav link with `aria-current="page"`.
- Change colours, type and spacing through the custom properties at the top of `style.css`, not in page markup.
- Keep the legal footer (registered name, company number, registered office) on every page.
- Absolute URLs appear only in the `<head>` of each page (canonical, Open Graph, JSON-LD), in `sitemap.xml` and in `robots.txt`. Change them together if the domain ever changes.
- When the privacy notice changes, update its "Last updated" date and the `lastmod` in `sitemap.xml`.

## Adding an app

Create `apps/<slug>/support/index.html` and `apps/<slug>/privacy/index.html`, copying the header, footer and breadcrumb from an existing app (such as `apps/binosha-keyboard/`). For an app page, copy `templates/app-page.html` to `apps/<slug>/index.html` and follow the comment at its top (`apps/mizzle/index.html` is a finished example); screenshots go in `apps/<slug>/images/` as WebP about 600 px wide. Add an `<article>` for the app to `apps/index.html`, and add every new URL to `sitemap.xml`. Search for `APP STORE:` in an app page to find the download links to fill in once the app is live. App store forms then point at stable URLs: `https://skoperta.com/apps/<slug>/privacy/` for the privacy policy and `https://skoperta.com/apps/<slug>/support/` for support.

## Domain

DNS is managed at GoDaddy: four A records on the apex pointing to GitHub Pages (185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153), a CNAME for `www` pointing to `skoperta.github.io`, and a TXT record `_github-pages-challenge-Skoperta` that verifies the domain for the Skoperta GitHub account. The Google Workspace MX records carry the company email and must not be changed. Enforce HTTPS is set in Settings > Pages once GitHub has issued the certificate.

## Company details used on the site

Skoperta Ltd, registered in England and Wales, company number 17570656. Registered office: 71-75 Shelton Street, Covent Garden, London WC2H 9JQ. Contact: dev@skoperta.com.
