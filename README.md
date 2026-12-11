# PDF Reader Pro

A static, installable PDF reader/editor that runs in the browser. Plain HTML, CSS and JavaScript with a service worker, so it works offline once loaded. No build step, no backend.

## What exists

- `index.html` - the main app shell; `js/app.js` is the controller that wires up the modules in `js/modules/`.
- `manifest.json` - makes it installable as a PWA (standalone display).
- `service-worker.js` - caches the shell for offline use.
- `css/` - `main.css`, `components.css`, `themes.css`.
- Three extra entry points from development: `simple.html`, `test.html` and `working.html`.

## Run it

Serve the folder (a service worker needs `http://localhost` or https, not `file://`):

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## What it does not do

- The manifest's icons point at placeholder URLs, so an installed copy gets a generic icon until you add real ones.
- The four HTML entry points are different stages of the same app; `index.html` is the one to use, the others are scratch.
- Nothing is signed or published; there is no store listing.
- Prototype from May 2026. `Pdfcanvas` is the Next.js rebuild of the same idea.
