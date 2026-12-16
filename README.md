# Torah in Motion homepage

Standalone static homepage with unified navigation. No install, build, environment variables, or server are required.

## Deploy to Vercel

1. Import `karmakazi/TiM-homepage` into Vercel. Use the repository root as the Root Directory.
2. Select framework preset **Other**. Leave Build Command empty and set Output Directory to `.`. The included vercel.json also declares these settings.
3. Deploy. Alternatively, run `vercel` from this folder, then `vercel --prod` when ready.

This package has been checked locally; it has not been deployed to your Vercel account.

## Behavior

- The header Search Library link opens https://tim-demo-eta.vercel.app/. The homepage form opens that same filtered library search with the `q` parameter applied.
- All learning, program, registration, travel, account, donation, and newsletter links go to the real Torah in Motion site.
- The homepage uses the plain, single-line sans-serif title and no swirl artwork.
- Navigation supports desktop dropdowns, a mobile menu, keyboard focus, and Escape to dismiss dropdowns.

## Content

Content was refreshed from https://torahinmotion.org/ on December 15, 2026. Includes all four homepage programs, five recordings, five articles, five podcasts, and three tours. This is a static snapshot, not an automatic feed. Current dates and registration availability remain on the source site. `content-snapshot.json` records the source data for reference; edit index.html to change displayed content.

## Files

- index.html: page markup and content
- styles.css: responsive layout and styles
- navigation.js: dropdown, search, and mobile-menu behavior
- vercel.json: Vercel static hosting configuration
- content-snapshot.json: reference content captured from the source

## Local preview

Run `python3 -m http.server 8765` from this folder and open http://localhost:8765.

## Heatmap-informed revision

Class Recordings is now a direct first navigation link. Library groups Articles, Podcasts, Topics, Speakers, and All Learning. Search remains prominent; Browse Class Recordings and Upcoming Programs appear beside it as explicit shortcuts. Recent Class Recordings now precede Upcoming Programs, followed by Articles & Podcasts and Travel. Log in remains visible in the desktop header and mobile menu.
