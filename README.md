# BirrBook · ብርቡክ

> **Your money's diary.** Telebirr-integrated personal finance mini-app.
> Built by Medkana Solutions PLC, Addis Ababa, Ethiopia.

## What this is

The entire app is **one HTML file**. No build step. No `npm install`. No node_modules.

React, Tailwind, Recharts, and lucide-react all load from CDN at runtime. Saves data to your browser's localStorage.

## Files

```
birrbook/
└── index.html       Everything. Open it in a browser, it works.
```

That's it. One file.

## Run locally

Just open `index.html` in a browser. No server needed for development.

If your browser blocks ES modules from `file://` URLs (some do), serve it with:

```bash
# Python (most computers have it)
python3 -m http.server 8000

# OR Node
npx serve

# OR PHP
php -S localhost:8000
```

Then visit `http://localhost:8000`.

## Deploy to Vercel via GitHub

```bash
# 1. Push to GitHub
git init
git add .
git commit -m "BirrBook v1.0"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/birrbook.git
git push -u origin main
```

```
2. Go to vercel.com/new
3. Import the birrbook repo
4. Click Deploy (no settings to change — Vercel sees index.html and serves it)
```

Done. Live URL in ~10 seconds.

## Deploy alternatives

- **Netlify:** drag-and-drop the folder onto netlify.com/drop
- **GitHub Pages:** Settings → Pages → deploy from main branch / root
- **Cloudflare Pages:** connect repo, build command empty, output `/`
- **Any static host:** upload `index.html` anywhere

All of these work because there's nothing to build.

## What's inside

- **Lime green brand color** (`#8dc63f`) — Telebirr-aligned
- **3 views:** Home (dashboard), Reports, Settings
- **Bilingual** English + Amharic, instant toggle
- **11 expense categories** with colorful icons
- **30-day cashflow chart** with lime gradient
- **PDF export** for reports (uses browser print)
- **Persists data** in browser localStorage (key: `birrbook:state:v3`)
- **Mobile-first** PWA-ready, max-width 28rem on desktop

## Technical notes

CDN dependencies (loaded at runtime):
- React 18.3.1 — `https://esm.sh/react@18.3.1`
- Tailwind CSS — `https://cdn.tailwindcss.com`
- Recharts 2.13 — `https://esm.sh/recharts@2.13.0`
- lucide-react 0.460 — `https://esm.sh/lucide-react@0.460.0`

Fonts (Google Fonts + Fontshare):
- Cabinet Grotesk (display)
- Inter (body)
- JetBrains Mono (numbers)

If users open this with no internet, the page won't render — it needs the CDN. For an offline-capable PWA you'd add a service worker, but that's a v2 concern.

---

© 2026 Medkana Solutions PLC. Confidential.
