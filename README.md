# Aroshi Ali — Portfolio

A static, single-page academic portfolio (HTML, CSS and a little JavaScript; no build step).
Layout adapted from [saadbaust.github.io](https://github.com/saadbaust/saadbaust.github.io).

Live site: https://aroshi2984.github.io/ (GitHub Pages, deployed from `main`).

## Editing

- **All content is in `index.html`.** Copy an existing block (e.g. an `<article class="pub-card">`) to add a new entry; comments mark each section.
- **Publication order:** in every group (Conference Proceedings, Under Review, Datasets), first-author papers always come first, then the others, newest first.
- **Contact:** only the official email (aroshiali03.cse@baustkhulna.ac.bd) appears on the site; do not add the personal email.
- **Photo:** WebP only. Replace `images/aroshi-168.webp` and `images/aroshi-336.webp` (the same square photo at 168 px and 336 px).
- **CV:** replace `Aroshi-Ali-CV.pdf` with a new file of the same name. Remove phone numbers before uploading.
- **Social links:** update the LinkedIn, Scholar, ResearchGate and GitHub URLs in the profile card.
- **Colours:** the brand green is the `--brand-*` variables near the top of `style.css` (light and dark mode).
- `main.js` handles the theme toggle, mobile menu, section highlighting and back-to-top button.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | All page content and metadata |
| `style.css` | Layout, colours, light/dark mode, self-hosted fonts |
| `main.js` | Theme toggle, mobile menu, scroll highlighting, back-to-top |
| `images/` | Profile photo (WebP) |
| `fonts/` | Poppins 400/500/600 (SIL Open Font License, `fonts/OFL.txt`) |
| `Aroshi-Ali-CV.pdf` | CV linked from the *View CV* button |
| `robots.txt`, `sitemap.xml` | Search engine hints |

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
