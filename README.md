# tentymodels.com

Static pre-launch landing page for **Tenty Models**.

Each visit loads one of four interactive, self-contained campsite editions at random (`Three.js 3D`, `JavaScript`, `SVG`, or `CSS`), with a corner randomizer and edition switcher.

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

The launch sign-up form in `index.html` is ready to post `{ email, source, edition }` as JSON (`Accept: application/json`) to any static-form or newsletter endpoint (such as Formspree, Buttondown, Web3Forms, or a custom worker).

To connect your live list, set either:
- `data-endpoint="https://your-endpoint-url"` on `<form id="cta-form">` in `index.html`, or
- `const WAITLIST_ENDPOINT = 'https://your-endpoint-url';` in the inline script of `index.html`.
