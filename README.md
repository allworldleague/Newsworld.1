# News World (`newsworld.life`) — Self-Contained GitHub Pages Package

## Guaranteed 1-File Fix for Android Chrome GitHub Uploads
`index.html` and `404.html` are now **100% self-contained** (all app JavaScript, all 40 games, Spin World, Write a Post, and all CSS styles are bundled directly inside `index.html`).

Even if Android Chrome's GitHub uploader skips `.js` files, uploading **`index.html` and `404.html`** directly to the root of your `main` branch makes `https://newsworld.life/` load completely with zero missing-script errors.

## Full Flat-Root Upload (Recommended)
1. Delete the old broken `index.html` and `404.html` from your GitHub repository root.
2. Upload the extracted files from this ZIP directly to the root of `main` (zero subfolders required for the site to work).
   - Game cover images (`.jpg`), ad frames (`ad-*.html`), `CNAME`, `.nojekyll`, `ads.txt`, `sitemap.xml`, `games-sitemap.xml`, and `robots.txt` sit directly at the root.
3. In **Settings -> Pages**, keep **Deploy from a branch -> `main` -> `/ (root)`** and custom domain **`newsworld.life`**.
