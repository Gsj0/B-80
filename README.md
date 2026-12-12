# عمارة 80 — Smart Access

A single-page web app that opens the main entrance door of building 80 from a phone.
Arabic-first interface, right to left, one button, nothing else to learn.

## What it does

1. You sign in with an email and password (Firebase Authentication).
2. The dashboard shows whether it can reach the cloud, and the last command time.
3. Pressing **OPEN** writes `true` to `/relay1` in the Firebase Realtime Database.
4. An ESP32 inside the building listens on that path, pulses the relay that releases the door, then writes `false` back.

The page never writes `false` itself. The device owns the reset, which is why the screen shows **OPENING** until the device answers, and falls back to **NO RESPONSE** with a **RETRY** button if it does not answer within 15 seconds.

## Stack

- One file: `index.html`, with the CSS and JavaScript inline.
- Firebase compat SDK 9.6.10 (Auth and Realtime Database).
- Google Fonts: Cairo and Orbitron.
- Installable as a web app through `manifest.json` and the icons. No service worker, so it needs a connection.

## Deploying a change

There is no build step. Edit `index.html`, commit to `main`, and GitHub Pages publishes it about 30 seconds later.

Live app: https://gsj0.github.io/B-80/

## Android

A minimal WebView wrapper that opens this page in full screen lives in [gate-app](https://github.com/Gsj0/gate-app). It is archived, but the source still builds.

## Notes

- The Firebase web config in `index.html` is public by design. What protects the door is the Realtime Database rules, not the API key.
- The door has no sensor, so the app cannot confirm the door physically opened.
