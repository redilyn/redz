# redz

## CBLM Packages Inventory page

`index.html` is a static, mobile-friendly page that lists every CBLM package in this repo. It reads all its data from **`packages.json`**, so the page itself never needs editing.

### Add a new package
1. Put the Word files in the repo (for example `cblm/<qualification>/`).
2. In `packages.json`, add a unit to an existing qualification's `units` list, or add a new object to `qualifications` with the same fields (`qualification`, `level`, `sector`, `units`, optional `bundles` and `notes`).
3. Each unit lists its files under `documents`, with `type` set to `CBLM`, `CLM`, `Handoff` or `QA`. Paths are relative to the repo root.

### Publish on GitHub Pages
Settings → Pages → Deploy from a branch → `master`, folder `/ (root)`. The page is then at https://redilyn.github.io/redz/. The Open Graph tags in `index.html` and `og-image.png` give the link a preview card on Facebook. If the URL is different, update `og:url` and `og:image` in `index.html`. To refresh Facebook's cached preview, paste the link in the Facebook Sharing Debugger and click "Scrape Again".

To preview locally, run `python3 -m http.server` in the repo folder and open http://localhost:8000 (opening the file directly will not load `packages.json`).
