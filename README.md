# ai-web-apps

Small single-purpose AI-built web apps, served via GitHub Pages from `docs/`.

## Apps

- **Guitar Tuner** — chromatic guitar tuner (autocorrelation pitch detection), installable PWA, works offline. `docs/guitar-tuner/`
- **Compass** — magnetic compass (DeviceOrientation), installable PWA, works offline. `docs/compass/`
- **Bubble Level** — bullseye bubble level (DeviceOrientation), installable PWA, works offline. `docs/level/`
- **Flashlight** — camera-flash torch (getUserMedia `torch` constraint), installable PWA. `docs/flashlight/`
- **ROS Topics** — list ROS 2 topics and live-echo messages as JSON. Needs `rosbridge_server` (WebSocket) running on the robot. `docs/ros-topics/`

## Adding an app

1. Create a directory under `docs/<app-name>/` with an `index.html` entry point.
2. For installable apps, include a `manifest.webmanifest`, icons, and a service worker.
3. Add a link in `docs/index.html`.
4. Push to `main` — Pages builds automatically.
