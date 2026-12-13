# SEO setup and remaining manual steps

Everything code-side is in place. The items below are the ones only you can complete.

## What was changed

- **Open Graph / Twitter image** replaced with a real branded `1200×630` card (`public/og-image.jpg`).
- **Metadata** trimmed to a non-truncated description, added `og:locale`, image type/dimensions, `max-snippet`, `rel="me"`.
- **Structured data** upgraded to `WebSite` + `ProfilePage` + `Person`, with `knowsAbout`, `hasOccupation`, `email`, address and `sameAs`.
- **Name visibility**: hero now says "HI, I'M NKEMAZE BLESS" and the hero paragraph starts with "I'm Nkemaze Junior Bless", matching the title and schema.
- **Contact email** switched to `hello@nkemazebless.online` (was a non-resolving `.com` domain).
- **Social links** use a single source of truth (`src/lib/site.mjs`); the placeholder LinkedIn homepage link is gone.
- **Icons**: PNG favicon, `apple-touch-icon`, 192/512 app icons and `site.webmanifest`.
- **Sitemap** now includes `lastmod`.
- **www → apex 301** added in `vercel.json` (Vercel serves both hosts today).
- **Performance**: hero images converted to WebP (394 KB → 52 KB, 53 KB → 15 KB) and given intrinsic `width`/`height`.
- Removed the leftover `public/manus-routes.json`.

## 1. Finish the email setup

`hello@nkemazebless.online` has no mail service yet. Add MX records for the domain, for example:

- Zoho Mail free plan, or
- ImprovMX / Cloudflare Email Routing forwarding to your Gmail.

Then send a test message to it. Until then the contact CTA will not deliver mail.

## 2. Add your LinkedIn profile

1. Create/complete the profile with the exact name **Nkemaze Junior Bless**, headline "Software Developer & Designer", location Yaoundé, Cameroon, and the website `https://nkemazebless.online`.
2. Paste the profile URL in **two places**:
   - `src/lib/site.mjs` → `linkedin: "https://www.linkedin.com/in/your-handle"`
   - the `sameAs` array in `index.html` (JSON-LD)

The footer link appears automatically once `src/lib/site.mjs` is filled in.

## 3. After deploying

- **Google Search Console** → URL Inspection → Request indexing again.
- **Bing Webmaster Tools** → add the site, verify, submit `https://nkemazebless.online/sitemap.xml` (DuckDuckGo uses Bing).
- **Rich Results Test** → `https://search.google.com/test/rich-results` — confirm Person/ProfilePage parse.
- **Schema Validator** → `https://validator.schema.org/`.
- **Social previews** → LinkedIn Post Inspector, X Card Validator, Facebook Sharing Debugger (re-scrape to refresh the old 460×460 cache).
- Confirm the redirect: `curl -I https://www.nkemazebless.online/` should return `301`.

## 4. The biggest remaining lever for name search

Backlinks and consistent profiles. Create or update profiles that all use the same name and link to the site:

- GitHub profile README (bio, full name, website, LinkedIn)
- LinkedIn
- X / Twitter
- Dev.to or Hashnode
- Wellfound / AngelList, Behance or Dribbble if relevant

Add each URL to `sameAs` in `index.html` as you create them.

## 5. Optional later

- Add real `/about` and `/projects` pages (static prerender or a router + Vercel rewrites) for more indexable text.
- Self-host fonts or preload the hero image for a small LCP gain.
- Delete unused root files: `hero.png` (591 KB), `book-fit-*.png`, `__measure.html`, `hero design.html`.
