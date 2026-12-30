# hustlereno.com

Reno K's personal portfolio. A static site: plain HTML, CSS and JavaScript, no build step.

## Host on Cloudflare Pages
1. Cloudflare dashboard > Workers & Pages > Create > Pages > Connect to Git, and pick this repository.
2. Framework preset: None. Build command: leave empty. Build output directory: `/`.
3. Deploy, then add the custom domain `hustlereno.com` under the project's Custom domains tab.

## Any other host
Upload everything in this folder to the site's root, keeping the folder names (`img/`, `loops/`, `pdf/`). `index.html` is the start page. There is nothing to build or install.

## Edit content
All projects, experience and Fun photos live in one data block near the top of the script in `index.html` (search for `SITE DATA`). Images are in `img/`, card loops in `loops/`.

## Update, 29 Dec 2026 (branch `update-29-dec-2026`)
- Contact email is now `dm@hustlereno.com` everywhere: the page, the résumé PDF and the portfolio PDF.
- Experience list: grey logos in equal boxes (`img/logos/g/`).
- Sabr Space case study: new text, client quote, new thumbnail, reels, website film and screenshots.
- Fun page: new album lines, new photos, tight square grid.

To run it locally: `python3 -m http.server` in this folder, then open http://localhost:8000.
