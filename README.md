# tentymodels.com

Static pre-launch landing page for **Tenty Models** — off-grid, zero-rent, cryptographically verified local AI.

Each visit scans standard browser device and network hints locally (`0 B` external egress) to select an adaptive load tier (`Saver`, `Mobile / Light`, `Balanced`, or `Full Desktop`) so the hero paints immediately from its lightweight poster before loading a matching campsite edition (`Three.js 3D`, `JavaScript`, `SVG`, or `CSS`). All four editions remain selectable on demand via the corner switcher.

## Live URL

- **GitHub Pages:** `https://kaizotrillhelm.github.io/tentymodels/`

## Local Preview

```bash
npx serve -l 8080 .
```

Then open `http://localhost:8080/`.

## Custom Domain Cutover (`tentymodels.com`)

1. Point apex `A` records at your DNS provider to GitHub Pages:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
2. Point `www` `CNAME` to `kaizotrillhelm.github.io`.
3. Add a `CNAME` file containing `tentymodels.com` at the repository root (or set the Custom Domain under **Settings → Pages**).

## Email List Endpoint

The intake form in `index.html` posts `{ email, sector, note, source, edition }` as JSON (`Accept: application/json`) to any static-form or newsletter endpoint (such as Formspree, Buttondown, Web3Forms, or Supabase Edge Functions).

To connect your live list, set either:
- `data-endpoint="https://your-endpoint-url"` on `<form id="cta-form">` in `index.html`, or
- `const WAITLIST_ENDPOINT = 'https://your-endpoint-url';` in the inline script of `index.html`.
