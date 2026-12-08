# AP Builders — Civil Engineering & Site Operations Suite

Responsive web & mobile suite featuring:
1. **Client Website** — Company showcase, completed projects, interactive cost estimator, and live quotation enquiry form.
2. **Builders Admin (Web & Mobile)** — Incoming enquiries, building milestone tracking (Agreement to Key Handover), Aadhaar-verified worker registry, engineer task allocation, daily site logs, Cash/UPI/Credit material billing, government approvals, and printable/CSV audit reports.
3. **Site Engineer Mobile App** — Field companion for attendance, daily wages, food/tea/snacks expenses, and raw material bills synced live to Builders Admin.

## Local Development

```bash
npm install
npm run dev
```

## Production Build & GitHub Pages Deployment

All images in `src/assets/images/` are statically imported via `src/data/media.ts` and `vite.config.ts` uses `base: './'`, so built assets work cleanly on GitHub Pages, Vercel, Netlify, or any subpath:

```bash
npm run build
```

Upload the generated `dist/` folder (or configure GitHub Actions with `vite build` deploying `dist/` to `gh-pages`).
