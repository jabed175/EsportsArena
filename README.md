# Elite Gaming Tournament 2024

A modern esports tournament landing page featuring 5 popular games with registration links.

## Featured Games
- **FC25** - Football Championship ($10,000 Pool)
- **eFootball** - Pro Evolution Soccer ($8,000 Pool) 
- **Clash Royale** - Strategy Card Battle ($12,000 Pool)
- **PUBG** - Battle Royale ($15,000 Pool)
- **Free Fire** - Survival Shooter ($5,000 Pool)

## 🚀 Easy Vercel Deployment

This project is optimized for seamless Vercel deployment:

### Method 1: One-Click Deploy
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/yourusername/elite-gaming-tournament)

### Method 2: Manual Deploy
1. Fork/clone this repository
2. Go to [vercel.com](https://vercel.com) and sign in
3. Click "New Project" → Import your repository
4. Vercel will auto-detect the settings:
   - **Framework**: Vite
   - **Build Command**: `vite build --config vite.config.simple.ts`
   - **Output Directory**: `dist`
5. Click "Deploy"

### Method 3: Vercel CLI
```bash
npm i -g vercel
vercel
```

## 🔧 Environment Variables (Optional)
Add these in Vercel dashboard → Settings → Environment Variables:

```
VITE_FC25_FORM_URL=https://forms.google.com/your-fc25-form
VITE_EFOOTBALL_FORM_URL=https://forms.google.com/your-efootball-form
VITE_CLASH_ROYALE_FORM_URL=https://forms.google.com/your-clash-royale-form
VITE_PUBG_FORM_URL=https://forms.google.com/your-pubg-form
VITE_FREE_FIRE_FORM_URL=https://forms.google.com/your-free-fire-form
```

## 💻 Local Development
```bash
npm install
npm run dev
```

## 🏗️ Build
```bash
npm run build
```

## Features
- ✅ Responsive design
- ✅ Game cards with hover effects
- ✅ Tournament statistics
- ✅ Google Forms integration
- ✅ SEO optimized
- ✅ Fast loading with Vite
- ✅ Vercel-ready configuration

## Tech Stack
- React 18
- TypeScript
- Tailwind CSS
- Vite
- Vercel (deployment)