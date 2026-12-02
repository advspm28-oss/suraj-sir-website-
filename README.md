# Adv. S. P. Madewad Jamadar & Associates: website

A static website for an advocate's practice in Shivaji Nagar, Pune. No framework and no dependencies.

## Build and preview

```bash
npm run build   # writes the site to dist/
npm run serve   # builds, then serves dist/ at http://localhost:8080
```

## Where things live

| File | What it holds |
|---|---|
| `src/site.mjs` | Name, address, phone numbers, hours, domain. Every page reads from here. |
| `src/practice.mjs` | One entry per practice area: its page and its card in the home page's matter guide. |
| `src/posts.mjs` | Legal guides (blog posts). Add a post by adding an entry. |
| `build.mjs` | Page templates, schema markup, `sitemap.xml`, `robots.txt` and `llms.txt`. |
| `assets/` | Stylesheet, script, favicon and images. |

## Before launch

- Buy the domain, then set it in `src/site.mjs` (`url`) or as the `SITE_URL` environment variable on the host.
- Confirm the address ("Supreme Tower"), PIN code and office hours in `src/site.mjs`.
- When the Google Business Profile is ready, paste its link into `gbpUrl` and its map embed address into `mapEmbedUrl` (see `google-business-profile/README.md`, Step 4).
- Have the advocate review the practice pages, guides and privacy policy.

## Deploying on Cloudflare (domain and hosting)

**A. Account**
1. Sign up at https://dash.cloudflare.com/sign-up and verify the email.
2. Turn on two-step login: **My Profile > Authentication**.

**B. Buy the domain (Cloudflare Registrar, sold at cost)**
1. **Domain Registration > Register Domains**, search for the name and buy it for one year. Pay by card (the card must allow international payments) or PayPal.
2. Fill in the registrant contact details accurately; they stay private.
3. Open the verification email from the registrar and click the link within 15 days, or the domain is suspended.
4. Keep auto-renew on. Indian cards often decline automatic foreign renewals, so also set a reminder to check the renewal date.

**C. Publish the site (Cloudflare Workers, free)**

Cloudflare's current setup flow creates a Worker that serves the built site; `wrangler.jsonc` tells it to serve `dist/`.
1. **Workers & Pages > Create > Import a repository**, sign in to GitHub, allow access to this repository, and select it.
2. Settings:
   - Project name: `suraj-sir-website` (must match `name` in `wrangler.jsonc`)
   - Build command: `node build.mjs`
   - Deploy command: `npx wrangler deploy`
   - **Protect with Cloudflare Access: off** (otherwise the public can't see the site)
   - Advanced settings > Build variables: `SITE_URL` = `https://www.yourdomain.com`
3. **Deploy**. Check the site at its `*.workers.dev` address.
4. In the Worker, **Settings > Domains & Routes > Add > Custom domain**: add `www.yourdomain.com`, then `yourdomain.com`.
5. **Rules > Redirect Rules > Create rule from template > Redirect from Root to WWW** for the domain.
6. **Analytics & Logs > Web Analytics > Add a site**, choose the domain (free, no cookies).

Pages use clean addresses on the live site (`/about`, not `/about.html`). For a local preview with .html files, run `npm run serve`, which builds with `CLEAN_URLS=0`.

**Alternative: Cloudflare Pages**
1. **Workers & Pages > Create > Pages > Connect to Git**, sign in to GitHub, allow Cloudflare access to this repository, and select it.
2. Settings:
   - Production branch: the repository's default branch (the one holding the site)
   - Framework preset: None
   - Build command: `node build.mjs`
   - Build output directory: `dist`
   - Environment variable (Production): `SITE_URL` = `https://www.yourdomain.com`
3. **Save and Deploy**. Check the site at its `*.pages.dev` address.
4. **Custom domains > Set up a domain**: add `www.yourdomain.com`, then `yourdomain.com`. DNS records are created automatically because the domain is on the same account.
5. Send visitors on `yourdomain.com` to `www`: **Rules > Redirect Rules > Create rule from template > Redirect from Root to WWW**.
6. **Metrics > Web Analytics**: enable it (free, no cookies).

**D. After launch**
1. Google Search Console (https://search.google.com/search-console): add a **Domain** property, verify it with Cloudflare when offered, and submit `https://www.yourdomain.com/sitemap.xml`.
2. Optional: **Email > Email Routing** forwards an address such as `office@yourdomain.com` to the firm's Gmail for free.
3. Put the website address on the Google Business Profile (see `google-business-profile/README.md`, Step 4).

Every push to the production branch rebuilds and republishes the site within a minute or two. `_headers` sets basic security headers, and `404.html` is served for missing pages.

`vercel.json` is also included, but Vercel's free Hobby plan is for non-commercial use only, so a law firm would need its paid plan.
