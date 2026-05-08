# neptuneday.com

The website for **Neptune Day, LLC** — a small software engineering studio. Maker of [Stardate](https://stardateapp.com).

A static, single-page site. Plain HTML, CSS, and a few lines of JavaScript — no build step, no dependencies to install. Designed to be hosted on GitHub Pages.

## Files

| Path | Purpose |
| ---- | ------- |
| `index.html` | Page markup |
| `styles.css` | All styles |
| `Neptune Day Logo.svg` | Brand mark — used as favicon and in the hero |
| `README.md` | This file |

## Local preview

Open `index.html` directly in a browser, or serve the directory with any static server:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploying to GitHub Pages

1. Push this repository to GitHub.
2. In the repo settings → **Pages**, set the source to the `main` branch, root folder.
3. (Optional, for a custom domain.) Add a file named `CNAME` containing the apex domain (e.g. `neptuneday.com`) and configure DNS with your registrar:
   - `A` records for the apex pointing at GitHub's Pages IPs, or
   - a `CNAME` record from `www` to `<username>.github.io`.

## Design notes

- **Type system**: [Fraunces](https://fonts.google.com/specimen/Fraunces) (variable serif) for display, [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) for body, [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) for technical labels. All loaded from Google Fonts.
- **Palette**: pulled from the logo. Deep navy `#0A0F1F` ground, warm cream `#F2EEE5` text, cyan `#59E6F2` accent.
- **Motion**: a slow orbital ring around the brand mark, a pulsing "live" status dot, and staggered fade-up of hero copy. Respects `prefers-reduced-motion`.

## Editing

- The contact email is `hello@neptuneday.com` — set in `index.html`.
- Founding year and other studio facts live in the `.studio-facts` `<dl>` in `index.html`.
- The "Stardate" timestamp in the hero meta is computed at page load (UTC, day-of-year format).
