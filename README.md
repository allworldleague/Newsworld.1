# News World (`newsworld.life`) — GitHub Pages Deployment Package

This archive is pre-configured for **GitHub Pages** with the custom domain **`newsworld.life`**.

## Why the previous site showed only the CEO profile card
The previous GitHub upload replaced the root `index.html` with a subfolder profile HTML file and missed the `assets/` folder (`/assets/index-Bn9DiJaw.js` and `/assets/index-BxZV5-yF.css` returned `404`).

## Clean Setup Steps (Custom Domain `newsworld.life`)
1. **Remove old broken files** in your GitHub repository root (especially the old `index.html` and old `404.html`).
2. **Extract this ZIP** preserving all folders (`assets/`, `images/`, `icons/`, `data/`, `.github/`).
   - This package contains **only ONE `index.html`** at the root so it cannot be overwritten by mistake.
   - Hidden files `.nojekyll` and `.github/workflows/deploy.yml` plus `CNAME` (`newsworld.life`) are included.
3. **Commit & push** the extracted contents directly to the root of your `main` branch.
4. In GitHub **Settings -> Pages**:
   - Under **Build and deployment**, select **Deploy from a branch -> `main` -> `/ (root)`** (or **GitHub Actions**).
   - Under **Custom domain**, enter **`newsworld.life`**, click **Save**, and enable **Enforce HTTPS**.
5. Wait 1–2 minutes for GitHub Pages to publish, then hard-refresh `https://newsworld.life/`.

## Included Key Files
- `index.html` & `404.html` — Full News World SPA with SEO, Schema.org, 40 Live Games & Spin World
- `CNAME` — `newsworld.life`
- `.nojekyll` — Prevents GitHub Pages from ignoring asset files
- `.github/workflows/deploy.yml` — Automated GitHub Actions deployment with integrity checks
- `assets/` — Compiled JS, CSS, Games Zone engine, and game media
- `images/` — Cover photos for News World & Games Zone
- `sitemap.xml`, `games-sitemap.xml`, `news-sitemap.xml`, `rss.xml`, `robots.txt`
- `ad-*.html`, `adsterra-frame.html`, `adsterra-native.html`, `ads.txt`
