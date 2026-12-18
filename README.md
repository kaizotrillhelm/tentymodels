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

## Email List Endpoint (`/api/waitlist`)

The intake form in `index.html` posts `{ email, sector, note, source, edition }` as JSON (`Accept: application/json`) to `/api/waitlist`, served first-party on `tentymodels.com` and `www.tentymodels.com` by the Cloudflare Worker `tentymodels-waitlist` backed by D1 database `tentymodels-waitlist` (`../tenty-waitlist-worker/`, `0 B` third-party egress).

If a visitor is offline, browsing from `file://`, or the endpoint cannot be reached, the form never writes a fake signup to `localStorage`; instead it keeps the form unlocked and opens a prefilled `mailto:roy@tentymodels.com` fallback containing the visitor's email, sector, hero edition, and notes.
