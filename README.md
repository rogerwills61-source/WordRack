# WordRack (v1.0.0)

**WordRack** is an installable, zero-dependency, offline-first Progressive Web App (PWA) for classic 15x15 crossword-tile word play using an open-licence UK English dictionary.

## Features

- **Three Play Modes:** Solo vs. **WordBot** (Casual / Club / Master), flight-ready single-device **Pass-and-Play** (with Hand-Privacy Curtain), and **Multi-Device Online** (2-4 players, any mix of humans and bots).
- **Offline UK English Strict Dictionary:** 48,625 open-licence UK English words pre-cached locally in `dict-uk.js` for instant, zero-server word validation offline.
- **Classic 15x15 Board & Live Score Preview:** Standard 100-tile English distribution, `+50` 7-tile bonus, live projected score pill, Tap-to-Place, Directional Board Cursor + Desktop Keyboard typing, and Physical Touch-Drag with finger-offset lift plus pinch-to-zoom/pan.
- **Near-Real-Time Multi-Device Sync:** Zero-subscription `BroadcastChannel` + parallel 3-broker WSS MQTT + DTLS WebRTC DataChannels, 4-character Room Codes, locally generated ISO QR Codes, camera QR scanner (`BarcodeDetector`), strict empty-seat locking, and session-scoped disconnect recovery.
- **Optional Turn Timer & Appearance Themes:** Untimed default or 1-5 minute per-turn clocks; Dark/Light mode, 4 original board palettes, 4 tactile tile styles, synthesized Web Audio SFX, and mobile haptics.

## Deploy to GitHub Pages

1. Upload `index.html`, `dict-uk.js`, `manifest.json`, `sw.js`, `README.md`, and the `icons/` folder to the root of a GitHub repository.
2. Open **Settings -> Pages**, choose **Deploy from a branch** (`main` / `root`), and save.
3. Open your GitHub Pages URL on Android, iOS, or Desktop and select **Menu -> Install App** to install WordRack as a standalone offline app.
