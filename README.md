# jaspinderkohli.com

Personal site for Jaspinder Singh. Plain HTML and CSS, no build step.

## Files

- `index.html` – the whole page, styles included
- `assets/portrait.jpg` – profile photo (400 × 400)
- `assets/og.jpg` – image shown when the link is shared (1200 × 630)
- `assets/favicon.svg` – browser tab icon
- `assets/schibsted-grotesk-latin-wght-normal.woff2` – self-hosted font
- `CNAME` – custom domain for GitHub Pages
- `service-worker.js` – removes the old React site's cached copy from returning visitors' browsers

## Edit

Open `index.html` and change the text. Colours live at the top of the `<style>` block under `:root`.

To preview locally, open `index.html` in a browser, or run `python3 -m http.server` and visit http://localhost:8000.

## Deploy

GitHub Pages serves the `gh-pages` branch. Copy the files to that branch and push:

```sh
git checkout gh-pages
git checkout main -- index.html assets CNAME .nojekyll service-worker.js
git commit -m "Update site"
git push
git checkout main
```

Or, to skip the second branch, set Settings → Pages → Branch to `main` / `(root)`.
