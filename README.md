# MyPet V1.0 — Pixel Corgi
Windows 10/11, Node.js 22 LTS recommended. Open PowerShell in this folder.

```powershell
npm install
npm run dev
```

Corgi appears near the bottom-right of the primary monitor. Left click to pet; drag to reposition (snaps to the bottom of the current monitor on release). Right click for menu. Tray icon toggles visibility; right click tray to quit. Ctrl+C in the terminal stops development.

Production: `npm run build` then `npm start`. Installer: `npm run dist` (on Windows), output in `release/`. Installer is unsigned. Internet is required for npm install and initial packaging downloads, not normal runtime.

The small transparent window can intercept clicks inside its 144×120 bounds, including transparent pixels. No full-screen overlay. Movement is restricted to the current monitor work area; drag between monitors manually. No feeding, persistence, or AI in this MVP. Original pixel sprites are included. No API keys.

If port 5173 is occupied, stop the other Vite server before starting. If PowerShell blocks npm.ps1, use npm.cmd instead. Windows runtime and installer must be tested on Windows.
