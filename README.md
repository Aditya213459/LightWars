# Light Wars — AR laser-tag prototype (inspired by the category, original code)
Browser prototype: rear-camera view + HUD (crosshair, ammo, weapon silhouette, hit markers, red damage flash, muzzle flash, VICTORY / summary screen), 3 weapons (Pulse = pistol-like, Rapid = SMG-like, Scatter = shotgun-like) with different fire rate, recoil, magazine and reload, squad rooms with 4-digit codes (2–4 players, FFA or teams), and a camera-free **Simulation Mode** with bots.

## Run
`npm start` → http://localhost:8080 (Node 22+). Simulation Mode works from any static host. Camera + multiplayer need the Node server and HTTPS (or localhost / `adb reverse tcp:8080 tcp:8080`). `npm test` runs 4 server tests.

## Stack choice
Cross-platform browser (getUserMedia + WebSocket) for fast iteration. A shipped product would use ARKit/ARCore for pose/anchors and BLE/UWB or marker calibration for who-shot-whom.

## How hits work (and don't)
Each player gets a marker colour (Cyan/Magenta/Lime/Amber), worn as a card/cloth/LED or shown on a spare device. On fire, the client samples colours in a small crosshair region and sends the matching slot; the **server** validates cooldown, ammo, reload, target alive and team before applying damage, kills, respawns, scoring and match end. There is no person/face detection. The server still trusts the client's colour claim, so it is not cheat-proof; lighting affects accuracy.

## Safety
Clear-area reminder before multiplayer and in Settings, consent-based play, mute toggle, single brief damage flash with a Calm Flashes option (dimmer, rate-limited). Camera starts only after a match begins; nothing is recorded or uploaded.

## Status
Tested: server logic (4 automated tests). NOT tested in a browser/phone: all client UI, Simulation Mode, camera marker detection thresholds, audio, haptics. Expect tuning.
Not included: reconnection, per-weapon spread/pellets, spatial audio, cosmetics/monetisation, highlight clips, AR anchors.
