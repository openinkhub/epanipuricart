# epanipuricart.com (static copy)

A static HTML copy of epanipuricart.com, hosted on Cloudflare Workers (static assets).
It was exported from the live PHP (CodeIgniter 4) site on 2026-12-15.

- 143 pages: home, about, menu, gallery, blogs, contact, policies, `/franchise/`, `/crazy-shots/` and every `/franchise-city/...` page.
- Pages are saved as `name.html` so `/about-us` is served without a trailing-slash redirect (`/franchise/` and `/crazy-shots/` keep their slash, as on the old site).
- No build step. `wrangler.jsonc` tells Cloudflare to serve this folder as it is.
- `_redirects` sends old paths (`/index.php`, `/aboutus`, `/tnc`) to the new ones.
- `_headers` sets the security headers and caches `/public/assets/*` for 30 days.

## Editing content

Edit the HTML here, commit and push to `main`. Cloudflare builds and deploys it automatically (about 6–7 minutes). `/build.txt` shows which build is live.

## Deploy

Cloudflare Workers Builds is connected to this repo (branch `main`, deploy command `npx wrangler deploy`).
It updates the `epanipuricart` Worker, which serves `epanipuricart.com` and `www.epanipuricart.com`.
