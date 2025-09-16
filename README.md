# FitCoach (ATOS Fit) — Local Development README

This repository is a React + Vite frontend for a fitness coaching app with live pose detection (MediaPipe), workout tracking, an AI food scanner/chat, and local persistence using Dexie (IndexedDB).

This README covers: quick setup, how the app runs, how the wall-sit exercise is counted (and how to tune it), and troubleshooting tips.

## Quick Start

1. Install dependencies

```powershell
npm install
```

2. Run dev server

```powershell
npm run dev
```

Open http://localhost:4028 (port set in `vite.config.mjs`).

3. Build for production

```powershell
npm run build
```

The build output is placed in `build/` (this repo config uses `build` instead of `dist`). `dfx.json` maps `build/` for DFINITY canister deployments if you deploy to Internet Computer.

## Project Layout (high-level)

- `src/` — application source
  - `src/index.jsx` — app bootstrap
  - `src/App.jsx` — root component
  - `src/Routes.jsx` — routing + `AuthProvider`
  - `src/contexts/AuthContext.jsx` — DFINITY Internet Identity auth wrapper
  - `src/pages/` — app pages (dashboard, workouts, AI scanner, etc.)
  - `src/components/` — shared UI components
  - `src/utils/` — utility modules: `poseDetection.js`, `db.js`, `calories.js`, `achievements.js`, `cn.js`
- `public/` — static assets (images, `mediapipe-config.js`, sounds)
- `build/` — production output

## Features

- Live workout screen using camera and MediaPipe pose detection (push-ups, squats, lunges, burpees, mountain climbers, jumping jacks, planks, side plank, wall sit, high knees).
- AI food scanner & chat (requires `VITE_CHATBOT_API_KEY` to use the external generative API).
- Local persistence via Dexie (users, sessions, stats, achievements).
- TailwindCSS + components for responsive UI.

## Wall Sit — counting seconds while holding the pose

The app now treats "Wall Sit" as a time-based exercise (like plank). It uses pose detection to verify the pose is correct, then starts a timer while the pose remains correct.

Detection logic (defaults)
- Knee angle target: ~90° (config `KNEE_TARGET_DEG` = 90).
- Knee angle tolerance: default `KNEE_TOL_DEG` = 12° (adjustable).
- Requires hips roughly near knee vertical level (hip vs knee Y positions).
- Requires short stability across consecutive frames (default `REQUIRED_STABLE_FRAMES` = 3) before the timer starts; the timer pauses when posture becomes incorrect and resumes when corrected.

Where to adjust tuning
- Runtime: open browser Console and set `window.MediaPipeConfig.WALLSIT_CONFIG` (or store it in `localStorage` under key `WALLSIT_CONFIG`).

Example tuning snippet (paste into Console):

```javascript
window.MediaPipeConfig = window.MediaPipeConfig || {};
window.MediaPipeConfig.WALLSIT_CONFIG = {
  KNEE_TARGET_DEG: 90,
  KNEE_TOL_DEG: 14,            // loosen if noisy
  REQUIRED_STABLE_FRAMES: 4,   // require longer stability before timer starts
  MAX_HIP_KNEE_DY: 0.06,       // strictness for hip vs knee vertical gap
  MIN_ANKLE_BELOW_KNEE: 0.0    // ensure feet visible if possible
};
localStorage.setItem('WALLSIT_CONFIG', JSON.stringify(window.MediaPipeConfig.WALLSIT_CONFIG));
```

After setting the config in console or storing it in `localStorage`, reload the workout screen and start the camera. `CameraFeed` reads `WALLSIT_CONFIG` from localStorage on init.

## How the app persists wall sit sessions
- When a wall-sit is performed, the `CameraFeed` / pose detection notifies the workout screen via `onTimeUpdate(sec)` callback.
- The workout screen uses `workoutTime` (accumulated correct seconds) and saves a session item with `durationSec` for the wall sit when the workout is persisted.
- Calories for time-based exercises are estimated using `src/utils/calories.js`.

## Testing & Debugging

1. Camera access
   - Allow camera when prompted. If camera fails, check browser permissions and use a modern browser (Chrome/Edge/Firefox).

2. Verify MediaPipe loads
   - Console should show logs like `MediaPipe Pose initialized successfully`. The pose-detection module loads `@mediapipe/pose` from CDN by default.

3. Debug overlay and diagnostics
   - The pose overlay shows landmarks and a debug box if `window.MediaPipeConfig.SHOW_POSE_DEBUG` is enabled. You can enable it with:

```javascript
window.MediaPipeConfig = window.MediaPipeConfig || {};
window.MediaPipeConfig.SHOW_POSE_DEBUG = true;
```

4. Tuning wall sit
   - Use the `WALLSIT_CONFIG` snippet above and tweak the parameters to match your camera height, subject distance, and angle.
   - Increase `REQUIRED_STABLE_FRAMES` if the timer starts too quickly from jitter; decrease if it takes too long to begin.
   - Increase `KNEE_TOL_DEG` if knee angle computation is noisy for your camera.

## Known caveats & suggestions
- The pose detector is large and loaded dynamically for exercises that need it; ensure you have network access to the CDN.
- If feet are cropped by camera, some wall-sit checks that rely on ankles may be less reliable — use `KNEE_TOL_DEG` and relax `MIN_ANKLE_BELOW_KNEE` or rely on `isWallSitSimple()` fallback.
- Many console logs exist for debugging; Vite build is configured to drop console logs in production.
- Audio warnings use `AudioContext`/`Audio` APIs — some browsers may block autoplay depending on user settings.

## Environment variables
- `VITE_CHATBOT_API_KEY` — API key used by AI food scanner/chat.
- `VITE_INTERNET_IDENTITY_CANISTER_ID` — used by `AuthContext` when running local Internet Identity dev canister.

## Useful files to inspect
- `src/utils/poseDetection.js` — detection logic + tuning
- `src/pages/exercise-workout-screen/components/CameraFeed.jsx` — camera integration and drawing overlay
- `src/pages/exercise-workout-screen/index.jsx` — workout flow and how sessions are persisted
- `src/utils/db.js` — Dexie DB schema and helpers

---
If you want, I can:
- Add a small on-screen tuning panel to tweak a few `WALLSIT_CONFIG` parameters interactively (knee tolerance, required stable frames) and persist them to `localStorage`.
- Add a compact diagnostic overlay specifically for wall-sit (avgKneeAngle, hipKneeDy, stableCount) to make calibration faster.
Which would you like me to implement next?
