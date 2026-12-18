# Aroshi Ali — Portfolio

A static, single-page portfolio (HTML + CSS + a little JavaScript, no build step).
Layout adapted from [saadbaust.github.io](https://github.com/saadbaust/saadbaust.github.io).

Live site (after enabling GitHub Pages): https://aroshi2984.github.io/

## Editing

- **All content is in `index.html`.** Copy an existing block (e.g. an `<article class="pub-card">`) to add a new entry.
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
