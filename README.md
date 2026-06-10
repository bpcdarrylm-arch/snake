# 🐍 Viper's Path

A 3D first-person survival game built with Three.js. Walk through a dense jungle and identify snakes by appearance alone — kill the venomous ones, spare the harmless ones. Score 50 to escape.

## Gameplay
- **WASD** / Arrow keys to walk
- **Mouse** to look around (click canvas to capture mouse)
- When a snake appears, read the description and visual clues
- **Kill it** if venomous — **Ignore & pass** if harmless
- Wrong choice = lose a life (3 lives total)
- Score 50 points to win

## Deploy to Vercel

### Option 1: Vercel CLI
```bash
npm install -g vercel
npm install
vercel
```

### Option 2: GitHub + Vercel Dashboard
1. Push this folder to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → New Project
3. Import your repo
4. Vercel auto-detects Vite — click Deploy

### Option 3: Drag & Drop
```bash
npm install
npm run build
```
Then drag the `dist/` folder to [vercel.com/new](https://vercel.com/new)

## Local Development
```bash
npm install
npm run dev
```
Open http://localhost:5173

## Tech Stack
- [Three.js](https://threejs.org) — 3D rendering
- [Vite](https://vitejs.dev) — build tool
- Vanilla JS — no framework needed
