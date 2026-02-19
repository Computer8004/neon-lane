# Neon Lane - 3D Racecar (Three.js)

A lightweight mobile-friendly 3D racecar game in a single HTML file.

## Files

- `index.html` - Complete game (HTML, CSS, JavaScript in one file)

## How to run

1. Open `index.html` directly in a modern browser, or serve the folder with a tiny local server.
2. If you use a server, from this folder you can run:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## How to play

- Tap **Start Race**.
- Hold the **left/right on-screen buttons** to steer.
- On desktop, use **Left/Right arrow keys** (or **A/D**).
- Avoid obstacles and survive as speed increases.
- Score is your **distance traveled** in meters.
- Crash to end the run, then tap **Race Again**.

## Mobile controls

- Touch steering buttons are always visible and sized for thumbs.
- Optional tilt support is available via **Enable Tilt** (on compatible devices).
- If iOS asks for motion permission, allow it to use tilt steering.

## Performance notes

- Built for smooth performance on phones:
  - Low geometry count
  - Reused road/obstacle meshes
  - Capped device pixel ratio for GPU stability
  - No expensive shadows/post-processing

## Compatibility

- Works best in latest Chrome, Safari, and Firefox.
- Internet is needed to load Three.js from CDN (`unpkg`).
