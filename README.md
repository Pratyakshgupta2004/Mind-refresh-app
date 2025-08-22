# 🌿 Mind Refresher (Deployable App)

A tiny React + Vite + Tailwind app to refresh your mind with quotes, a mindful timer, breathing animation, optional background music, daily reminders, dark mode, a journal, and a simple progress tracker.

## 🛠️ Setup

1) Install Node.js (v18+ recommended).
2) Unzip this project.
3) In the project folder, run:

```bash
npm install
npm run dev
```

Open the local URL it prints (usually http://localhost:5173).

## 🚀 Build for Deployment (static files)

```bash
npm run build
npm run preview
```

The production files are in `dist/` and can be hosted on any static host (Netlify, Vercel, GitHub Pages, etc.).

## 📌 Notes
- Browser notification scheduling works while the page is open. For exact-time daily notifications, use a Service Worker + Push (requires a backend or Web Push service).
- Audio playback may require a user interaction due to autoplay policies.
- Notes & sessions are saved in `localStorage` so your data persists on the same browser.
