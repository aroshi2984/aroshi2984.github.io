# Aroshi Ali — Portfolio

A static, single-page portfolio (HTML + CSS + a little JavaScript, no build step).
Layout adapted from [saadbaust.github.io](https://github.com/saadbaust/saadbaust.github.io).

Live site (after enabling GitHub Pages): https://aroshi2984.github.io/aroshiali/

## Editing

- **All content is in `index.html`.** Search for `EDIT ME`, `Your University`, `X.XX` and
  `your.email@example.com` and replace them with your own details.
- **Photo:** put a square photo in `images/` (e.g. `images/me.jpg`) and change
  `src="images/profile.svg"` in `index.html`.
- **CV button:** set `href="#"` on the *View CV* button to a link to your CV (e.g. a Google Drive share link).
- **Social links:** update the LinkedIn, Scholar, ORCID and GitHub URLs in the profile card.
- `style.css` holds the layout and light/dark colours; `main.js` handles the theme toggle,
  mobile menu, section highlighting and back-to-top button.

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

Fonts: Poppins, self-hosted in `fonts/` under the SIL Open Font License (`fonts/OFL.txt`).
