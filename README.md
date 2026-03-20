# LicenseUp — Website

Static marketing website for the **LicenseUp** mobile app.

## Pages

| File | Description |
|---|---|
| `index.html` | Landing page |
| `privacy.html` | Privacy Policy (English) |
| `privacy-es.html` | Política de Privacidad (Spanish) |
| `styles.css` | Shared stylesheet |

## Local development

No build step required. Just open `index.html` in your browser, or use any static server:

```bash
npx serve .
# or
python -m http.server 8080
```

## Deploy to Cloudflare Pages

1. Push this repo to GitHub (see below).
2. Go to [Cloudflare Pages](https://pages.cloudflare.com/) → **Create a project** → **Connect to Git**.
3. Select the `licenseup-website` repository.
4. Framework preset: **None**.
5. Build command: *(leave blank)*
6. Build output directory: `/` (root).
7. Click **Save and Deploy**.

Cloudflare will assign a `*.pages.dev` subdomain immediately. You can then add your custom domain (e.g. `licenseup.app`) in the **Custom domains** tab.

## Push to GitHub

```bash
cd licenseup-site
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/licenseup-website.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

---

© 2026 LicenseUp
