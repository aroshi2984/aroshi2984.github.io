# Aroshi Ali — Portfolio

A static, single-page portfolio (HTML + CSS + a little JavaScript, no build step).
Layout adapted from [saadbaust.github.io](https://github.com/saadbaust/saadbaust.github.io).

Live site (after enabling GitHub Pages): https://aroshi2984.github.io/

## Editing

- **All content is in `index.html`.** Copy an existing block (e.g. an `<article class="pub-card">`) to add a new entry.
- **Publication order:** in every group (Conference Proceedings, Under Review, Datasets), first-author papers always come first, then the others, newest first.
- **Contact:** only the official email (aroshiali03.cse@baustkhulna.ac.bd) appears on the site; do not add the personal email.
- **Photo:** replace `images/aroshi.jpg`, `images/aroshi-168.webp` and `images/aroshi-336.webp` (square images).
- **CV:** replace `Aroshi-Ali-CV.pdf` with a new file of the same name to update the *View CV* button.
- **Social links:** update the LinkedIn, Scholar, ResearchGate and GitHub URLs in the profile card.
- `style.css` holds the layout and light/dark colours; `main.js` handles the theme toggle,
  mobile menu, section highlighting and back-to-top button.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

Fonts: Poppins, self-hosted in `fonts/` under the SIL Open Font License (`fonts/OFL.txt`).
