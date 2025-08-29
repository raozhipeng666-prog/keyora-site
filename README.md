# KEYORA Static Site (EN/中文)

This is a **pure static** bilingual site—no backend required. The contact form opens the visitor's email client via `mailto:`. Email is lightly obfuscated inside the code.

## Files
- `index.html` — bilingual single page (Tailwind via CDN)
- `favicon.svg` — site icon
- `robots.txt` — allow all
- `CNAME` — optional, set to your domain `www.yourdomain.com`

## Deploy (pick one)

### GitHub Pages (free)
1. Create a repo and upload all files in this folder.
2. Repo **Settings → Pages** → Source: `Deploy from a branch`; Branch: `main`; Folder: `/ (root)`.
3. (Optional) Custom domain:
   - DNS CNAME: `www.yourdomain.com` → `username.github.io`
   - Put `CNAME` file in repo root with content `www.yourdomain.com`.

### Vercel (free tier)
1. Import the repo.
2. Framework: `Other`; Output: `/`.
3. Add domain: CNAME `www` → `cname.vercel-dns.com`.

### Netlify (free tier)
1. Import repo; Build command: (empty); Publish dir: `/`.

## Notes
- Change email: search `SUPPORT_MAIL` inside `index.html` and edit split parts.
- Anti-abuse: honeypot + min submit interval (15s).
- For multi-page SEO per language, later create `/en/index.html` and `/zh/index.html`.
