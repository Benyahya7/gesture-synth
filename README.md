# GestureSynth by Benyahya

Play music with your hands in front of your webcam. GestureSynth turns hand gestures into chords — no instrument, no controller, just a camera.

## How it works

- **Left hand** picks the chord degree; wrist tilt flips major/minor.
- **Right hand** shapes the voicing — triad, inversion, 7th — and the thumb drops the octave.
- **Hand height** controls volume and filter.

Hand tracking runs on-device in the page with the **MediaPipe Tasks Vision HandLandmarker** (`@mediapipe/tasks-vision`), with the legacy MediaPipe Hands tracker as an automatic fallback. The camera feed never leaves your device. A touch deck is built in, so it also plays with no camera at all.

## Features

- 5 instruments: Warm synth, Soft pad, Piano, Guitar pluck, and **Rebab**
- **Video recording** — film a performance (camera + hand skeleton + sound) and preview / share / download it; portrait-ready for Reels
- **Audio recording** — capture a take and preview / share / download it as a WAV file
- **MIDI out** — send the chords you play to external music software (Web MIDI, channel 1)
- **Songs mode** — follow-along chord progressions (Close to You, Let It Be, Stand By Me) that advance as you play the right chord
- **Installable PWA** — add it to your home screen; the service worker (`sw.js`) caches the page and the tracking files for offline relaunch after a first visit
- Full-screen camera stage with compact overlay controls, plus a demo mode

## Live

- GitHub Pages: https://benyahya7.github.io/gesture-synth/
- Custom domain: https://gesture.aitbenyahya.com

## Run it

It's a single self-contained `index.html` (plus `sw.js` for offline support) — open it in a browser (camera needs HTTPS or localhost) or serve the folder with any static host. Note: the published `index.html` is a minified build.

## Copyright

Copyright © 2026 Soufiane Ait benyahya (GestureSynth by Benyahya). All rights reserved — see [LICENSE](LICENSE). No permission is granted to copy, modify, or redistribute this project without prior written permission.

By Soufiane Ait benyahya.
