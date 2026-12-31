# ReiyoPool PRO v1.1.0

**Multi-Account Gemini Web & Google AI Studio API Pool Router with Built-In 1-Click Auto-Update** — engineered as the high-speed, anti-ban routing companion for **[ReiyoDubber Studio](https://github.com/reiyo-channa1712/reiyodubber-studio-updates)** and standalone AI video transcription, translation, and multimodal workflows.

![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.1.0-6366F1?style=flat-square)
![Bridge](https://img.shields.io/badge/Local%20Bridge-v2.7%20(Port%203000)-10B981?style=flat-square)
![Auto-Update](https://img.shields.io/badge/Auto--Update-1--Click%20GitHub-8B5CF6?style=flat-square)
![Runtime](https://img.shields.io/badge/Stack-Electron%20%2B%20React%2019%20%2B%20Playwright-F59E0B?style=flat-square)

---

## Key Features

### Unified Hybrid Pool Routing & Smart 429 Failover
- **Auto Smart Pool (Recommended):** Routes requests through official **Google AI Studio API Keys** first with automatic `65s` HTTP 429/quota cooldown failover, then seamlessly overflows to Anti-Ban protected **Gemini Web Gmail** sessions so long dubbing jobs never halt.
- **API Keys Only Mode:** Rotates multiple Google AI Studio API keys with automatic Gemini 2.x / 3.x / 4.x model alias normalization (`Gemini 4 Helium`, `Carbon`, `Neon`, `Hydrogen`, `Argon`, `Titanium`).
- **Gemini Web Only Mode:** Routes through persistent Playwright Chrome Gmail sessions strictly protected by server-enforced token limits, human cooldown + jitter, and circuit-breaker cool-off.

### Built-In 1-Click GitHub Auto-Update
- **Automatic Release Detection:** Silently checks `reiyo-channa1712/reiyopool-pro-releases` on startup and every 6 hours, displaying a live version badge (`v1.1.0`) and update notification indicator directly in the Top Taskbar.
- **Glassmorphic Auto-Update Modal (English + Khmer, Light & Dark):** Inspect version comparison, full release notes, installer size, live download speed (`MB/s` & ETA), SHA-256 & PE signature validation, and **1-Click Download & Install**.
- **Seamless Silent NSIS Upgrade & Auto-Relaunch:** Gracefully terminates the embedded Chrome Bridge and app process, runs an in-place upgrade that preserves all Gmail profiles, API keys, and safety settings, and automatically launches the upgraded build.

### Crash-Safe Atomic Database Engine
- **Serialized Atomic JSON Persistence:** Every database file (`router-pool.json`, `gemini-web-safety.json`, `models-cache.json`, `shared-suite-pass.json`, and the ReiyoSuite discovery beacon) uses serialized write queues with `.tmp` → `.bak` → atomic rename.
- **Automatic Corruption Recovery:** If a sudden power outage or forced shutdown interrupts a write, ReiyoPool PRO automatically restores the clean `.bak` snapshot without losing accounts, keys, or telemetry.
- **Live Database Health API:** Exposes `GET /api/system/database-status` and enriches `GET /api/health` with `appVersion` and `databaseReady`.

### Server-Enforced Gmail Anti-Ban Safety Guard
- **Multi-Layer Rate & Token Protection:** Enforces per-prompt token caps, daily token & request caps, hourly burst limits, single-flight concurrency locks, randomized human pacing jitter, and escalating warning cool-offs (`1× → 2× → 4×`).
- **3 One-Click Safety Presets:** Switch cleanly between **Strict**, **Balanced (Recommended)**, and **Higher Flow** policies at any time.

### Live Telemetry, System Tray & Studio Suite Sync
- **Real-Time Engine Status Bar:** Tracks **Served Requests**, **Avg Latency (ms)**, **Credits Remaining**, **Tokens Used**, and the active **`API` / `WEB` route & recent job feed** persisted across restarts.
- **Zero-Throttling Background System Tray:** Minimizes quietly to the Windows System Tray (`Show`, `Hide to System Tray`, `Quit`) with `disable-renderer-backgrounding` and `disable-background-timer-throttling` so multi-hour ReiyoDubber Studio jobs run at full speed.
- **Zero-Conflict Local Bridge (`Port 3000 / 3002 / 3003`):** Automatically skips port `3001` (reserved for ReiyoDubber Studio), writes a live discovery beacon to `%LOCALAPPDATA%\ReiyoSuite\pool-router.json`, and synchronizes unified Ed25519 `RYR1` / `RPOOL` activation passes automatically.
- **Custom Themes & Live Animated Wallpapers:** Includes curated Dark/Light UI themes and live animated taskbar/wallpaper scenes (Angkor Wat, Royal Apsara, Cambodian Water Festival, Cambodian Countryside, Moonlight Railway, Cyberpunk, Sakura, Ocean, Egypt, Rainbow, Christmas).

---

## What's New & Fixed in v1.1.0

- **Built-In 1-Click GitHub Auto-Update:** Automatic update detection (`reiyo-channa1712/reiyopool-pro-releases`), bilingual EN/KH update modal, SHA-256 + PE validation, silent NSIS upgrade preserving user data, and automatic relaunch.
- **Crash-Safe Atomic Database Engine:** Serialized `.tmp` → `.bak` → atomic rename persistence across all pool, safety, cache, and license stores with automatic corruption recovery.
- **Database Diagnostics Endpoints:** Added `GET /api/system/database-status` and `appVersion` / `databaseReady` fields in `GET /api/health`.
- **Clean Release Packaging & Verification:** Verified zero personal Chrome profiles, cookies, API keys, or runtime JSON stores are bundled into the installer.

---

## Installation (Windows x64)

1. Download **`ReiyoPool-PRO-Setup-1.1.0.exe`** from the [GitHub Releases](https://github.com/reiyo-channa1712/reiyopool-pro-releases/releases/latest) page.
2. Run the NSIS installer *(if Windows SmartScreen prompts, click **More info → Run anyway**)*.
3. Launch **ReiyoPool PRO** and activate your pass (or auto-sync your existing `RYR1` pass from **ReiyoDubber Studio**).
4. Add one or more **Google AI Studio API Keys** (**API** tab) and/or verified **Gmail Accounts** (**Account** tab).
5. Keep **ReiyoPool PRO** open or minimized to the **System Tray** while working in **ReiyoDubber Studio** — Studio detects and connects to the bridge automatically.

---

## Anti-Ban Safety Defaults (Balanced Preset)

| Safeguard | Default Value | Purpose |
| --- | --- | --- |
| **Max Tokens / Prompt** | `8,000` | Prevents oversized prompt payloads on Gemini Web |
| **Daily Token Cap / Gmail** | `120,000` | Keeps daily per-account usage within safe limits |
| **Daily Request Cap / Gmail** | `45 req / day` | Prevents high-volume daily scraping patterns |
| **Hourly Burst Cap / Gmail** | `12 req / hour` | Blocks rapid burst spikes |
| **Min Cooldown + Jitter** | `22s + 0–14s` | Adds natural human pacing between web requests |
| **Warning Cool-Off** | `30m` (`1× → 2× → 4×`) | Auto-pauses any account on 429 / CAPTCHA / login redirect |

---

## Local Bridge API (`127.0.0.1:3000`)

All endpoints bind strictly to `127.0.0.1` (never exposed to external networks):

| Endpoint | Method | Description |
| --- | --- | --- |
| `/api/health` | `GET` | Bridge health, version (`2.7`), `appVersion` (`1.1.0`), active port, `databaseReady`, and Gemini latency |
| `/api/system/database-status` | `GET` | Atomic database store integrity, backup status, and storage directory diagnostics |
| `/api/router/status` | `GET` | Live pool telemetry (API keys, safe/resting Gmail sessions, safety policy, requests/tokens/latency, recent job feed) |
| `/api/router/generate` | `POST` | Unified multimodal generation (text, audio, video, images) |
| `/api/router/transcribe-video` | `POST` | End-to-end video transcription & Khmer/multilingual subtitle generation |
| `/api/router/translate` | `POST` | Batched subtitle translation with automatic 429 failover & cooldown pacing |
| `/api/router/safety-policy` | `POST` | Update live Anti-Ban safety limits or apply presets |
| `/api/router/safety-reset` | `POST` | Reset per-account cooldowns or daily counters |
| `/api/license/shared-pass` | `GET` | Read synced Ed25519 suite license pass |
| `/api/license/verify-ryr1` | `POST` | Verify and persist a unified `RYR1` activation pass |

---

## Development & Building from Source

```bash
# Install dependencies
npm install

# Run the local Chrome Bridge server (http://127.0.0.1:3000)
npm run server

# Run the Vite frontend dev server
npm run dev

# Lint, type-check, and build production bundle
npm run lint && npm run build

# Build the Windows x64 NSIS installer (release/ReiyoPool-PRO-Setup-1.1.0.exe)
npm run electron:build
```

---

## Privacy & Security

- **100% Local Execution:** Chrome sessions, API keys, safety counters, telemetry, and Ed25519 activation passes stay strictly on your local PC under `%APPDATA%` and `%LOCALAPPDATA%`.
- **Clean Release Packaging:** `electron-builder` excludes `server/profiles/`, `server/downloads/`, `server/tmp-uploads/`, `server/router-pool.json`, `server/gemini-web-safety.json`, and `server/models-cache.json` so personal credentials and browser profiles are never packaged.

---

## Installer Verification (v1.1.0)

- **Installer File:** `ReiyoPool-PRO-Setup-1.1.0.exe`
- **Size:** `127.85 MB` (`134,064,873 bytes`)
- **SHA-256:** `BE0A594F60AAB2336760CFB9FFFED2268A25CA0BF6AE78E73218C0826A892D58`

---

## License

Copyright © 2026 **Reiyo**. All rights reserved.
