# Breath Trainer 🌬️

A free, open-source, self-contained breathwork web app inspired by the Wim Hof Method — built for people who want a distraction-free, ad-free breathing practice tool without installing yet another bloated app from the App Store.

## What it does

- **Guided breathing cycles** — animated circle expands/contracts to guide inhale/exhale rhythm, with optional voice cues ("In" / "Out")
- **Breath-hold timer** — tracks how long you hold your breath after the breathing rounds, with double-tap-anywhere to release (perfect for eyes-closed sessions)
- **Recovery breath phase** — guided 15s recovery hold after each round
- **Ambient background sounds** — Brown noise, White noise, Ocean, Rain (generated in real-time via Web Audio API, no audio files needed)
- **Streak tracking** — saves your daily streak and best breath-hold time locally on your device (no account, no server, no data collection)
- **Night mode** — dark red theme for low-light / bedtime sessions
- **Screen stays on** during sessions (Wake Lock API)
- **Works on silent mode** — special audio unlock trick forces iOS to play sound even when the physical mute switch is on

## Why I built this

Most breathwork apps are either paywalled, full of ads, or require an account just to start a 5-minute breathing session. This is a single HTML file — no backend, no tracking, no build process. Open it, breathe, close it.

## Tech stack

- Vanilla JavaScript (no frameworks)
- Web Audio API (real-time noise generation, tone synthesis)
- Web Speech API (voice guidance)
- Wake Lock API (keep screen on)
- LocalStorage (streak/stats persistence)
- Single-file architecture — fully self-contained, installable as a PWA

## How to use

1. Open the live link (or `index.html` locally)
2. Adjust breaths-per-round and number of rounds if you want
3. Pick your ambient sound
4. Tap **START SESSION** and follow the circle
5. When you feel the urge to breathe, tap the button (or double-tap the screen) to end the hold
6. Repeat for all rounds — streak updates automatically

## Install as an app (PWA)

Open the link in **Safari** (iOS) or **Chrome** (Android) → tap **Share** → **Add to Home Screen**. It'll behave like a native app icon.

---
*Built with vibes, breath, and a bit of vanilla JS. No ads, no tracking, no BS.*
