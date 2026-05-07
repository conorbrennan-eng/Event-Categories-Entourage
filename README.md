# Event Categorisation Tool

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:5173

## Deploy to Vercel

### Option 1 — GitHub (recommended)
1. Create a new GitHub repo and push these files to it.
2. Go to https://vercel.com/new
3. Import the repo. Vercel auto-detects Vite — accept the defaults.
4. Click Deploy.

### Option 2 — Vercel CLI
```bash
npm install -g vercel
vercel
```
Follow the prompts. When asked about settings, accept the defaults — Vercel detects Vite automatically.

## Why you were getting 404

Vercel needs a build configuration to know how to serve your app. A single `.jsx` file isn't enough — it needs `package.json` (declares dependencies), `vite.config.js` (build setup), and `index.html` (entry point). All of that is now included.

## Project structure

```
.
├── index.html              # HTML entry
├── package.json            # Dependencies
├── vite.config.js          # Build config
└── src/
    ├── App.jsx             # The tool itself
    ├── main.jsx            # React mount point
    └── index.css           # Tailwind import
```

To edit the app, only `src/App.jsx` matters.
