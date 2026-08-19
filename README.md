# Neha Soni — Website

A static website (HTML/CSS/JS, no build step required).

## Files
- `index.html` — all page markup/sections
- `style.css` — all styling
- `script.js` — starfield background, nav highlighting, back-to-top, scroll reveal
- `images/` — all photos and logo used on the site
- `vercel.json` — deployment config

## Deploy to Vercel (free) — no coding needed

**Option A: Drag & drop (easiest)**
1. Go to https://vercel.com and sign up / log in (free).
2. Click **"Add New" → "Project"**.
3. Choose **"Deploy" via the drag-and-drop option** (or click "Browse" under the import screen) and drop this entire project folder in.
4. Vercel will detect it as a static site automatically — click **Deploy**.
5. You'll get a live URL like `your-project.vercel.app` in under a minute.

**Option B: Vercel CLI**
```bash
npm install -g vercel
cd neha-soni-site
vercel
```
Follow the prompts (login, confirm project name, deploy). Then run `vercel --prod` to push to production.

**Option C: GitHub + Vercel**
1. Push this folder to a new GitHub repository.
2. On https://vercel.com, click **"Add New" → "Project"** → **Import Git Repository**.
3. Select the repo, leave settings as default (no framework/build command needed — it's static), click **Deploy**.

No environment variables, build commands, or backend are required — it's a pure static site.
