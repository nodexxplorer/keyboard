# AUX/KEYS

A browser app for worship keyboardists. Plug a keyboard into your computer's audio input and it detects what you play, then mirrors it with a synth voice or backs you as a one-man band.

No build step and no framework.

## Features

- Pitch detection (YIN, in an AudioWorklet) and major/minor chord detection, with a key estimate
- Three modes: Mirror, One-Man-Band and Register Split
- Accompaniment styles with fills, sections, transpose and harmony
- Chord looper, saved setups and setlists
- A chord chart that bandmates can follow on the same Wi-Fi
- Installable as a PWA

## Run it

```bash
git clone https://github.com/nodexxplorer/keyboard.git
cd keyboard
python3 server.py
```

Open http://localhost:8000 and allow microphone access.

## Tests

```bash
node --test tests/app-runtime.test.js
python3 -m pytest tests/test_server.py
```

The tests use mocks. Audio timing and detection accuracy still need checking on real hardware.

## Limits

Chord detection covers major and minor triads only. Register Split separates by frequency and does not track individual notes.
