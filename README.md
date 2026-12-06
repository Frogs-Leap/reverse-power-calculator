# Reverse Power Calculator (Web / PWA)

A small, installable Progressive Web App version of the Reverse Power Calculator.
Enter VSWR and forward power (W, mW or dBm) to get reverse power in mW.

    Γ = (VSWR − 1) / (VSWR + 1)
    Reverse mW = Forward mW × Γ²

## Files

- `index.html`: the whole app (HTML, CSS and JS, no external dependencies)
- `manifest.webmanifest`: install metadata (name, colours, icons)
- `service-worker.js`: precaches every file so the app works offline after the first visit
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon.png`: app icons

## Installing on a phone

The service worker only runs over **https** (or `http://localhost`), so the folder
must be hosted. GitHub Pages, Netlify or any static host will work. Then:

- **Android (Chrome / Samsung Internet):** open the URL, then menu → *Install app* / *Add to Home screen*.
- **iPhone (Safari):** open the URL, then Share → *Add to Home Screen*.

Opening `index.html` directly from disk (`file://`) still works as a calculator, but
it can't be installed or used offline.

## Updating

After you change any file, bump `CACHE_VERSION` in `service-worker.js` so installed
copies download the new version.
