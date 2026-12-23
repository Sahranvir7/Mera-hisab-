# MeraHisab — Har rupaye ka seedha jawab

A simple, offline-first expense tracker for Indian households. Type or speak in Hindi / Hinglish — the app figures out the amount, category and payment app itself.

> "1 kilo chawal ₹55" → Grocery, ₹55 · "dhai sau uber gpay" → Travel, ₹250 · "chai 10, samosa 15" → two entries

**Live app:** https://sahranvir7.github.io/merahisab/
**Android APK:** see the [Releases](../../releases) page

## Features

- **Speak or type in Hindi / Hinglish** — works in Devanagari and Latin script, with or without matras
- **Auto category detection** — 11 categories (Grocery, Food, Travel, Shopping, Bills, Accessories, Health, Education, Personal Care, Pooja & Daan, Other) and ~1,500 everyday words, including street food, kirana items, brands, school fees, medicines and pooja saman
- **Number words** — `dhai sau` = 250, `sawa sau` = 125, `paune do sau` = 175, `1.5k` = 1500, `₹2,200` = 2200
- **Multiple entries in one line** — `chai 10, samosa 15, auto 50`
- **Monthly budget** with progress bar and 80% warning
- **Aaj Ka Hisab** — end-of-day summary, copy or share on WhatsApp
- **Full history** — month by month, search, category / payment-app filters, day-wise totals, CSV export
- **Tap any entry** to change its category
- **Daily reminder** notification (APK)
- **Backup & Restore** — one JSON file, so data survives a phone change
- **Light / dark theme**, works fully offline

## Where the data lives

Everything is stored on your own device — the browser's `localStorage` for the web version, and the app's private storage (plus a mirror file) in the Android build. Nothing is uploaded to any server. Use **Backup file** to keep a copy, and **Restore** to bring it back.

## Run locally

```bash
# any static server works
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deploy

The site is plain static files (`index.html`, `tailwind.css`, `manifest.json`, `icons/`) — no build step.

- **GitHub Pages**: Settings → Pages → Branch `main`, folder `/` (already enabled for this repo)
- **Vercel / Netlify**: import the repo, framework "Other", no build command, output directory `/`

## Android build

The APK wraps the same web app in a WebView, served from a fixed local port so storage persists between launches, and adds native speech input, CSV/JSON saving to Downloads, WhatsApp sharing and a daily reminder notification. Source of the Android shell is not in this repo yet.

## Tech

Plain HTML + vanilla JavaScript, [Tailwind CSS](https://tailwindcss.com/) compiled to a single stylesheet, Web App Manifest for install-to-home-screen. No frameworks, no trackers, no analytics.

## License

MIT — see [LICENSE](LICENSE).
