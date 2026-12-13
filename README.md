# cafe-website

A one-page site for Fernleaf Cafe, a small neighbourhood cafe. It's plain static HTML with no build step, so it deploys to Vercel as is.

## Files

- `index.html`: the whole page (hero with name and hours, weekday-mornings band, menu grid, footer with address)
- `favicon.svg`: the leaf mark used as the browser icon
- `vercel.json`: clean URLs and a few response headers

## Deploy on Vercel

1. In Vercel, choose **Add New → Project** and import `Molytan/cafe-website`.
2. Leave **Framework Preset** as **Other**, with no build command and the output directory left empty (the repo root).
3. Click **Deploy**. Every push to `main` redeploys the site.

Or from the command line: `npx vercel` (preview) and `npx vercel --prod` (production).

## Preview locally

```sh
npx serve .
```

## Before going live

Replace the placeholders in `index.html`:

- `[PRICE]` on each menu card
- `[STREET ADDRESS]` and `[SUBURB, POSTCODE]` in the footer
- the cafe name, hours and the "free refills before 10am" offer, if they differ
