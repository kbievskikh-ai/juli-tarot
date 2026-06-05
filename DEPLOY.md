# Juli Tarot — Deployment Guide

## Project Overview
- **Client:** Juli (Juliia) — tarot reader in Florianópolis, Brazil
- **Site:** Mobile-first landing page with tarot quiz
- **Contact:** WhatsApp +55 48 8863-4141 | Telegram @Iuliia_travel_tur
- **Design:** Burgundy/gold, mobile-first, compact (~2 screens to CTA)

## File Structure
```
~/clawd/projects/juli-tarot-quiz/
├── index.html          # Main site (17KB, single file)
├── images/
│   ├── juli-cards-hands.jpg
│   ├── juli-herbs.jpg
│   ├── juli-reading-room.jpg
│   └── juli-spread-candles.jpg
└── .gitignore
```

## Deployment — Cloudflare Pages

### Step 1: Create GitHub Repository
```bash
cd ~/clawd/projects/juli-tarot-quiz
gh repo create juli-tarot --public --source=. --remote=origin --push
# Or manually on GitHub.com, then:
git add -A && git commit -m "Juli Tarot site"
git remote add origin https://github.com/USERNAME/juli-tarot.git
git push -u origin main
```

### Step 2: Deploy on Cloudflare Pages
1. Go to dash.cloudflare.com → Pages → Create a project
2. Connect to GitHub repository `juli-tarot`
3. Build settings:
   - **Framework preset:** None
   - **Build command:** (leave empty)
   - **Build output directory:** (leave empty — files are at root)
4. Click "Save and Deploy"

### Step 3: Connect Custom Domain
1. In Cloudflare Pages dashboard → Custom domains → Set up a custom domain
2. Enter `julitarot.com.br` (or chosen domain)
3. Cloudflare will automatically configure DNS
4. Wait for propagation (usually minutes, up to 24h)

### Step 4: Register Domain (if not done)
1. Go to registro.br
2. Search for `julitarot.com.br`
3. Register (~R$40/year)
4. Point DNS to Cloudflare nameservers (Cloudflare provides them in step 3)

## How to Make Changes

### Text/Price/Contact Changes
1. Edit `index.html` directly
2. Find the relevant text and replace
3. Commit and push:
```bash
cd ~/clawd/projects/juli-tarot-quiz
git add index.html
git commit -m "updated prices"
git push
```
4. Cloudflare auto-deploys in ~30 seconds

### Adding/Changing Images
1. Replace or add files in `images/` folder
2. Update image references in `index.html`
3. Commit and push

### Making Structural Changes
- Any HTML/CSS/JS changes work the same way
- No build step needed — it's a static HTML file
- Test locally by opening `index.html` in browser

## Current Live URLs
- **Old (Vercel):** juli-tarot-quiz.vercel.app
- **New (Cloudflare):** julitarot.com.br (pending domain registration)

## Important Notes
- **No admin panel** — all changes are done via code edits
- **No database** — everything is static HTML
- **No dependencies** — no npm install, no build tools
- **Any developer or AI agent can make changes** — just edit the HTML file
- **Admin panel code** exists at `~/clawd/projects/juli-tarot-admin/` but is NOT USED
