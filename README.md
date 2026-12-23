# GestureSynth by Benyahya

Play music with your hands in front of your webcam. GestureSynth turns hand gestures into chords — no instrument, no controller, just a camera.

## How it works

- **Left hand** picks the chord degree; wrist tilt flips major/minor.
- **Right hand** shapes the voicing — triad, inversion, 7th — and the thumb drops the octave.
- **Hand height** controls volume and filter.

Hand tracking runs on-device in the page with **MediaPipe Hands** (`@mediapipe/hands` 0.4). The camera feed never leaves your device. A touch deck is built in, so it also plays with no camera at all.

## Features

- 5 instruments: Warm synth, Soft pad, Piano, Guitar pluck, and **Rebab**
- Recording — capture a take and preview / share / download it as an audio file
- **Songs mode** — follow-along chord progressions (Close to You, Let It Be, Stand By Me) that advance as you play the right chord
- Full-screen camera stage with compact overlay controls, plus a demo mode

## Live

- GitHub Pages: https://benyahya7.github.io/gesture-synth/
- Custom domain: https://gesture.aitbenyahya.com

## Run it

It's a single self-contained `index.html` — open it in a browser (camera needs HTTPS or localhost) or serve the folder with any static host.

By Soufiane Ait benyahya.
