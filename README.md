# epanipuricart.com (static copy)

A static HTML copy of epanipuricart.com, hosted on Cloudflare Workers (static assets).
It was exported from the live PHP (CodeIgniter 4) site on 2026-12-15.

- 143 pages: home, about, menu, gallery, blogs, contact, policies, `/franchise/`, `/crazy-shots/` and every `/franchise-city/...` page.
- Pages are saved as `name.html` so `/about-us` is served without a trailing-slash redirect (`/franchise/` and `/crazy-shots/` keep their slash, as on the old site).
- No build step. `wrangler.jsonc` tells Cloudflare to serve this folder as it is.
- `_redirects` sends old paths (`/index.php`, `/aboutus`, `/tnc`) to the new ones.
- `_headers` sets the security headers and caches `/public/assets/*` for 30 days.

## Editing content

Edit the HTML here, commit, push, then deploy.

## Deploy

From this folder:

```
npx wrangler deploy
```

This updates the `epanipuricart` Worker, which serves `epanipuricart.com` and `www.epanipuricart.com`.
