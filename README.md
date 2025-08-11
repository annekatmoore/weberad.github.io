# Weber International Advisory — GitHub Pages Site

Minimalist, bilingual website (English + German) with a monochrome Palm Beach hero image.

## Files
- `index.html` — English homepage
- `de/index.html` — German homepage (pretty URL at `/de/`)
- `assets/style.css` — Shared styles, hero image set via `--hero` CSS variable

## Publish on GitHub Pages
1. Create a **public** GitHub repository and upload all files in this package to the repository **root**.
2. In **Settings → Pages**, set Source to **Deploy from a branch** (main, root). Save and wait 1–2 minutes.
3. (Optional) Add your custom domain `weberad.com` in **Settings → Pages → Custom domain**.
   - In GoDaddy DNS:
     - **CNAME**: `www` → `YOURUSERNAME.github.io`
     - **A records** for apex (`weberad.com`) to:
       - 185.199.108.153
       - 185.199.109.153
       - 185.199.110.153
       - 185.199.111.153
   - Enable **Enforce HTTPS** once available.

## Change the hero image
Edit `/assets/style.css` and replace:
```css
--hero:url('assets/palm-beach.jpg');
```
Then commit your own file at `/assets/palm-beach.jpg`.

## Contact
Email-only for discretion: `contact@weberad.com`