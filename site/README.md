# Kashi Math Namana — static site

Single-page searchable archive of all 70 Namana stotras (Kannada + English Roman transliteration), archived Dec 27, 2026 from app.kashimoolamath.org.

- `index.html` — the whole site (no build step; works from `file://` and GitHub Pages)
- `data.js` — generated from `../stotras/*.md`; texts exactly as archived. Regenerate rather than hand-edit.

To launch on GitHub Pages: push this folder's contents to a repo, then Settings → Pages → deploy from branch (root). Deep links work as `#<number>` (e.g. `#57`).
