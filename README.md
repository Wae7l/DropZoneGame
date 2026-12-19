# Dodge Zone — Cast to TV

## Files
- `index.html` — the game (sender)
- `receiver.html` — the TV receiver page (must be same-origin as index.html)

## Requirements
- **HTTPS hosting** (camera + Presentation API require a secure context). `localhost` works for dev.
- **Chrome desktop or Chrome for Android** for casting (Chromecast / Google TV).
- TV and phone on the **same Wi-Fi**.
- No build step, no npm install — pure static files.

## How to use
1. Put both files on the same HTTPS origin, e.g. `https://yoursite.com/dodge-zone/`.
2. Open `index.html` in Chrome.
3. In the menu, tap **Connect to TV** → choose your Chromecast/TV from Chrome's picker.
4. The TV loads `receiver.html`, reports its native resolution, and the game starts rendering at that resolution.
5. Press **START GAME**. The TV shows the game canvas only (video + zones + players + popups). The phone shows a scaled preview + HUD.

## Notes & limitations
- **Canvas only**: the TV does not show the HUD (timer / scores / turn badge). Those stay on the phone. Popups (+3, HIT) are part of the canvas and do appear on TV.
- **Aspect ratio**: game logic (zone placement, collision, player mapping) uses the TV's native aspect ratio. On the phone, the game is letterboxed to fit.
- **iOS Safari**: no Presentation API. Use AirPlay screen mirroring as fallback (mirrors whole screen, not just canvas).
- **Firefox**: no Presentation API.
- **Frame rate**: ~15 fps JPEG stream (~1024px max dimension). Bandwidth ~3–6 Mbps on LAN.
- Disconnecting mid-match respawns zones at phone dimensions and continues playable on the phone.
