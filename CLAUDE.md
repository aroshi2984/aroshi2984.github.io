# Site rules

Aroshi sends new information (papers, news, jobs, a new CV); update the site to match, then merge to `main` so it goes live.

- Publications: in every group in `index.html` (Conference Proceedings, Under Review, Datasets), first-author papers always come first, then the others, newest first. Mark Aroshi's name with `<strong class="me">` and first-author work with the "First author" badge.
- Contact: show only the official email, aroshiali03.cse@baustkhulna.ac.bd. Never add the personal email to the site.
- CV: `Aroshi-Ali-CV.pdf`. Remove all phone numbers (Aroshi's and the references') from any new CV before adding it; delete the text, don't just cover it.
- Photo: WebP only (`images/aroshi-168.webp`, `images/aroshi-336.webp`).
- Style: keep the existing layout; brand colour is soft green (`--brand-*` variables in `style.css`).
- Before merging: validate the HTML, check light/dark mode and phone width in a browser.
