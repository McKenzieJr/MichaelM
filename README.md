# Michael McKenzie Jr — Website (Next.js + Tailwind, ready for Vercel)

## Quick start
```bash
# 1) Install deps
npm install

# 2) Run locally
npm run dev

# 3) Deploy to Vercel
# (install vercel CLI if needed: npm i -g vercel)
vercel
```

## Update your info
Edit `site.config.ts`:
- `email`, `phone`, social links
- Replace YouTube `id` values with your real video IDs
- Swap placeholder SVGs in `/public` with real photos (use same filenames or update imports)

## Pages
- `/` Home — hero, CTA, featured video
- `/bio` Bio — long bio, at-a-glance, downloads
- `/music` Music/Video — embedded videos + repertoire blurb
- `/photos` Photos — simple gallery
- `/epk` EPK — one-screen quick scan for bookers (videos, press photos, stage plot, booking)
- `/contact` Contact/Booking — mailto form + direct contact

## Notes
- Stage plot and press photos are placeholder SVGs; replace with real assets.
- The contact form opens the user's email client (no backend needed).
- Tailwind is set up; tweak styles in `app/globals.css`.
- After deploying, update `metadataBase` in `app/layout.tsx` and `base` in `app/sitemap.ts` to your real domain.
