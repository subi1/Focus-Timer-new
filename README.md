# Focus Timer — PWA

A beautiful, distraction-free Pomodoro timer for deep work. Installable on iOS/Android as a Progressive Web App.

## Features

- **Pomodoro Timer** — 25/5 default, fully customizable durations
- **Three Modes** — Focus, Short Break, Long Break
- **Auto-start** — Seamless transitions between sessions
- **Statistics** — Track sessions, total minutes, daily streak
- **Offline Ready** — Works without internet after first load
- **Installable** — Add to Home Screen on iOS/Android
- **Notifications** — Alerts when sessions complete
- **Wake Lock** — Keeps screen on during focus
- **Haptic Feedback** — Vibration on session complete (iOS)
- **Sound** — Gentle completion tones
- **Keyboard Shortcuts** — Space to start/pause, → to skip, R to reset

## Quick Start

### Option 1: Local Development (Recommended)

```bash
cd focus-timer
npx serve .
# or
python3 -m http.server 8000
```

Then open `http://localhost:3000` (or 8000) in Safari/Chrome.

### Option 2: Deploy to Netlify/Vercel/GitHub Pages

1. Push this folder to a Git repo
2. Connect to Netlify, Vercel, or GitHub Pages
3. Deploy — HTTPS is automatic

### Option 3: Test Locally with HTTPS (for PWA features)

```bash
# Using mkcert for local HTTPS
mkcert -install
mkcert localhost
npx serve -l 3000 -s . --ssl-cert localhost.pem --ssl-key localhost-key.pem
```

## iOS Installation

1. Open the deployed URL in **Safari** (not Chrome/Firefox)
2. Tap **Share** → **Add to Home Screen**
3. Name it "Focus" → **Add**
4. Launch from Home Screen — runs fullscreen, no browser UI

## Android Installation

1. Open in Chrome
2. Tap menu (⋮) → **Install app** / **Add to Home Screen**
3. Confirm

## Generate Icons

The `icons/` folder contains `icon.svg` and `generate-icons.html`.

**Easy way (no Node.js):**
1. Open `icons/generate-icons.html` in a browser
2. Click "Generate All Icons"
3. Right-click each → "Save Image As..." into the `icons/` folder
4. Or click "Download All as ZIP" → extract → replace `icons/` folder

**With Node.js:**
```bash
cd icons
npm install canvas
node generate-icons.js
```

Required icon files:
- `icon-72.png` through `icon-512.png` (see manifest.json)
- `icon-180.png` (apple-touch-icon)
- `icon-512-maskable.png` (for maskable icon)

## Customization

Edit `index.html` to change:
- Default durations (lines 400-410 in script)
- Colors (CSS variables at top of `<style>`)
- Session counts, sounds, haptics

## Project Structure

```
focus-timer/
├── index.html          # Main app (self-contained)
├── manifest.json       # PWA manifest
├── sw.js              # Service Worker (offline support)
├── icons/
│   ├── icon.svg           # Source icon
│   ├── generate-icons.html # Browser-based PNG generator
│   ├── generate-icons.js   # Node.js PNG generator
│   └── *.png              # Generated icons (you create these)
└── README.md
```

## Browser Support

- iOS Safari 14.3+
- Chrome 80+
- Firefox 78+
- Edge 80+
- Samsung Internet 13+

## Privacy

- No analytics, no tracking, no external requests
- All data stored locally in `localStorage`
- Works completely offline

## License

MIT — Free to use, modify, distribute.