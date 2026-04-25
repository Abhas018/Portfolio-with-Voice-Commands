# Abhas Shandilya — Personal Portfolio

A multi-page animated personal portfolio website built with pure HTML, CSS, and JavaScript. No frameworks, no build tools — just open and deploy.

## 🚀 Live Demo
> Deploy to Netlify and paste your URL here.

## ✨ Features
- 8 distinct pages: Welcome → About → Experience → Skills → Projects → Achievements → Contact → Outro
- Page transition flash animation
- Click & hover sound effects (Web Audio API)
- Floating particle background
- Dot navigation + keyboard arrow key navigation
- Scroll wheel & touch/swipe support
- Small green cursor dot
- Fully responsive (mobile-friendly)
- Zero dependencies — works offline

## 📁 Project Structure
```
abhas-portfolio/
├── index.html       ← entire site (single file, multi-page SPA)
├── netlify.toml     ← Netlify config
├── _redirects       ← Netlify redirect rules
└── README.md
```

## 🛠️ How to Deploy

### Option 1 — Netlify (Drag & Drop, fastest)
1. Go to [netlify.com](https://netlify.com) and sign in
2. Click **"Add new site" → "Deploy manually"**
3. Drag the entire `abhas-portfolio/` folder onto the page
4. Done — your site is live in seconds!

### Option 2 — Netlify via GitHub (recommended for updates)
1. Push this repo to GitHub (see below)
2. Go to Netlify → **"Add new site" → "Import from Git"**
3. Connect your GitHub account and select this repo
4. Build settings:
   - **Build command:** *(leave empty)*
   - **Publish directory:** `.`
5. Click **Deploy** — every `git push` auto-deploys!

### Option 3 — Netlify CLI
```bash
npm install -g netlify-cli
netlify login
netlify deploy --dir . --prod
```

## 📤 Push to GitHub

```bash
# 1. Initialize git (if not already done)
git init

# 2. Add all files
git add .

# 3. First commit
git commit -m "feat: initial portfolio launch 🚀"

# 4. Create repo on github.com, then:
git remote add origin https://github.com/YOUR_USERNAME/abhas-portfolio.git
git branch -M main
git push -u origin main
```

## 🎨 Customization
All content is in `index.html`. Search for these to update:
- `abhasm59@gmail.com` → your email
- `+91 73487 46908` → your phone
- LinkedIn / GitHub URLs → your actual profile URLs
- Colors: edit CSS variables in `:root` at the top of `<style>`

## 📝 License
Personal use — Abhas Shandilya © 2025
