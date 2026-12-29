# LearnVerseKids

**A 3D gesture-based learning playground for children under 5 — wave your hands, learn your first letters and numbers.**

LearnVerseKids turns a webcam into a magic playground. Kids point, wave, and pinch at floating objects while the app teaches alphabets, numbers, animals, fruits, vegetables, and more. It's a single-page app — no install, no account, and no data leaves the device.

## Features

- **Gesture control** — hand tracking (MediaPipe) lets kids interact by waving, pointing, and pinching.
- **Touch fallback** — tap objects to pop/select them when there's no camera or the child prefers touch.
- **Six learning modules** — Alphabets (A–Z), Numbers (1–100), Animals, Fruits, Vegetables, and more.
- **3D scenes** — animated 3D objects, balloons, and a fullscreen AR mode with the camera as background.
- **Voice + audio feedback** — spoken letters, counts, and cheerful sound effects.
- **Kid-safe by design** — runs entirely client-side; no analytics, no accounts, no network calls beyond loading fonts/assets.

## Run locally

```bash
git clone https://github.com/innovationguruindia-max/LearnVerseKids.git
cd LearnVerseKids
python3 -m http.server 8080
```

Open http://localhost:8080. The camera needs a secure context — `localhost` works, and the deployed site is served over HTTPS (see Deployment).

> No build step: the app is plain HTML/CSS/ES modules. A static file server is all you need.

## How it works

```
index.html        shell, screens (loading, camera permission, welcome)
css/              main, scenes, hud styles
js/config.js      module definitions (letters, numbers, animals, …)
js/main.js        app bootstrap and screen flow
js/game.js        game loop, scoring, interactions
js/scene.js       3D scene setup and object placement
js/handtracker.js camera + hand-tracking integration
js/audio.js       speech synthesis and sound effects
```

1. The camera permission screen asks to enable the camera.
2. `handtracker.js` loads the hand-tracking model and streams landmarks each frame.
3. `game.js` maps gestures to interactions (point = focus, wave = advance, pinch/tap = pop).
4. `scene.js` renders the current module's objects and animates them.
5. `audio.js` speaks the item's name and plays feedback sounds.

## Deployment

Pushes to `main` deploy to GitHub Pages automatically via `.github/workflows/deploy.yml`.

## Limitations

- Hand tracking needs decent lighting and a camera that can see the child's hands; it's tuned for one child at arm's length.
- Very young children may need an adult to hold the device at a comfortable distance.
- Gesture accuracy varies with background clutter and distance from the camera.

## License

[MIT](LICENSE) © 2026 innovationguruindia-max
