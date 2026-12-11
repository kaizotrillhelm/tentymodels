# tentymodels.com

Static pre-launch landing page for **Tenty Models**.

Each visit loads one of four interactive, self-contained campsite editions at random (`Three.js 3D`, `JavaScript`, `SVG`, or `CSS`), with a corner randomizer and edition switcher.

## Local Preview

```bash
npx serve -l 8080 .
```

Then open `http://localhost:8080/`.

## GitHub Pages Publishing

1. Push the `main` branch to your GitHub repository.
2. Under **Settings → Pages**, set **Source** to **Deploy from a branch**, **Branch** to `main`, and **Folder** to `/ (root)`.
3. The included `CNAME` (`tentymodels.com`) and `.nojekyll` files configure the custom domain and ensure all static scene assets are served as-is.
