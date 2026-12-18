# New York City – The Big Apple

A one-page guide to New York City covering top attractions, the five boroughs, culture, and city facts.

Live site: https://farooqashar.github.io/ny/

## Features

- Hero section with quick city stats (residents, boroughs, languages).
- **Top Attractions** – cards for places like the Statue of Liberty, Central Park, Times Square, the Brooklyn Bridge, the Empire State Building, and Broadway, each with location and hours.
- **The Five Boroughs**, **Culture & Lifestyle**, and **About NYC** sections.
- Nav that highlights the current section as you scroll, plus a scroll-to-top button.

## Tech stack

Static HTML and CSS with a small inline script. No build step or dependencies.

## Project structure

```
index.html      Page content and scroll/nav script
styles.css      Styles
favicon.svg     Site icon
wrangler.jsonc  Cloudflare Workers static-assets config (serves the repo root)
.assetsignore   Allowlist of files wrangler may upload (index.html, styles.css, favicon.svg)
```

## Running locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# then visit http://localhost:8000
```

## Deploying to Cloudflare

`wrangler.jsonc` configures the site as a Cloudflare Workers static-assets project named `ny`. With Wrangler installed and logged in:

```bash
npx wrangler dev      # local preview
npx wrangler deploy   # deploy
```

If you add new assets (images, fonts), add a `!filename` line for each to `.assetsignore`, or they won't be uploaded.
