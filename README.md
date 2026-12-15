# epanipuricart.com (static copy)

A static HTML copy of epanipuricart.com, hosted on Cloudflare Pages.
It was exported from the live PHP (CodeIgniter 4) site on 2026-12-15.

- 143 pages: home, about, menu, gallery, blogs, contact, policies, `/franchise/`, `/crazy-shots/` and every `/franchise-city/...` page.
- Pages are saved as `name.html` so `/about-us` is served without a trailing-slash redirect (`/franchise/` and `/crazy-shots/` keep their slash, as on the old site).
- No build step. Cloudflare Pages serves this folder as it is (build command: none, output directory: `/`).
- `_redirects` sends old paths (`/index.php`, `/aboutus`, `/tnc`) to the new ones. It also sends `/admin` and `/backend` to the home page.
- `_headers` sets the security headers and caches `/public/assets/*` for 30 days.

## What no longer works

The admin panel, OTP login and blog/menu/gallery editing needed PHP and MySQL, so they are not part of this copy.
To change content, edit the HTML here and push. Cloudflare redeploys on every push to `main`.

## Deploy

1. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git → pick this repo.
2. Framework preset: None. Build command: leave empty. Output directory: `/`.
3. After the first deploy: Custom domains → add `epanipuricart.com` and `www.epanipuricart.com`.
