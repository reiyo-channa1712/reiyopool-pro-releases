# ReiyoPool PRO

**Multi-Account Gemini Web & Google AI Studio API Pool Router** — built as the high-speed, anti-ban routing companion for **ReiyoDubber Studio** and standalone AI video transcription & localization workflows.

![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.0.0-6366F1?style=flat-square)
![Bridge](https://img.shields.io/badge/Local%20Bridge-v2.7%20(Port%203000)-10B981?style=flat-square)
![Runtime](https://img.shields.io/badge/Stack-Electron%20%2B%20React%20%2B%20Playwright-F59E0B?style=flat-square)

---

## Key Features

- **Unified Hybrid Pool Routing & Smart 429 Failover:**
  - **Auto Smart Pool (Recommended):** Routes through official Google AI Studio API keys first with automatic `65s` 429/quota cooldown failover, then seamlessly overflows to Anti-Ban protected Gemini Web Gmail sessions.
  - **API Keys Only:** Rotates official Google AI Studio API keys with automatic Gemini 3.x / 4.x model alias normalization (`Gemini 4 Helium`, `Carbon`, `Neon`, `Hydrogen`, `Argon`, `Titanium`).
  - **Gemini Web Only:** Routes through verified Chrome Gmail sessions strictly governed by server-enforced Token Limits, Cooldown + Jitter, and Circuit Breaker protection.
- **Live Telemetry & Studio Job Feed:**
  - Real-time bottom **Engine Status Bar** tracks **Served Requests**, **Avg Latency (ms)**, **Credits Remaining**, **Tokens Used**, and the active **`API` / `WEB` route & recent job feed** persisted cleanly across restarts.
- **Background System Tray & Zero-Throttling Mode:**
  - Runs quietly in the Windows System Tray (`Show`, `Hide to System Tray`, `Quit`) with `backgroundThrottling: false`, graceful bridge shutdown with stale-beacon cleanup, and non-fatal crash guards so long **ReiyoDubber Studio** jobs never stall while minimized.
- **Server-Enforced Gmail Anti-Ban Safety Guard:**
  - Per-prompt token cap, daily token & request caps, hourly burst cap, single-flight lock, human pacing jitter, and escalating cool-off (`1x -> 2x -> 4x`) with **Strict**, **Balanced**, and **Higher Flow** presets.
- **Zero-Conflict ReiyoDubber Studio Bridge (`Port 3000 / 3002 / 3003`):**
  - Automatically avoids port `3001` (reserved for ReiyoDubber Studio), publishes a local discovery beacon (`%LOCALAPPDATA%\ReiyoSuite\pool-router.json`), and syncs unified Ed25519 `RYR1` / `RPOOL` activation passes cleanly across multi-port fallbacks.

---

## Installation (Windows x64)

1. Download **`ReiyoPool-PRO-Setup-1.0.0.exe`** from the [Releases](../../releases/latest) page.
2. Run the installer *(if Windows SmartScreen prompts, click **More info -> Run anyway**)*.
3. Launch **ReiyoPool PRO** and activate your pass (or auto-sync your `RYR1` pass from ReiyoDubber Studio).
4. Add one or more **Google AI Studio API Keys** (**API** tab) and/or verified **Gmail Accounts** (**Account** tab).
5. Keep **ReiyoPool PRO** open or minimized to the **System Tray** while working in **ReiyoDubber Studio** — Studio connects automatically.

---

## Anti-Ban Safety Defaults (Balanced Preset)

| Safeguard | Default Value | Purpose |
| --- | --- | --- |
| Max Tokens / Prompt | `8,000` | Prevents oversized prompt payloads on Gemini Web |
| Daily Token Cap / Gmail | `120,000` | Keeps daily per-account volume within safe limits |
| Daily Request Cap / Gmail | `45 req / day` | Prevents high-volume daily scraping patterns |
| Hourly Burst Cap / Gmail | `12 req / hour` | Blocks rapid burst spikes |
| Min Cooldown + Jitter | `22s + 0–14s` | Adds natural human pacing between requests |
| Warning Cool-Off | `30m` (`1x -> 2x -> 4x`) | Auto-pauses any account on 429/captcha/login redirect |

---

## Local Bridge API (`127.0.0.1:3000`)

All endpoints bind strictly to `127.0.0.1` (never exposed to external networks):

- `GET /api/health` — Bridge health, version (`2.7`), active port, and Gemini ping latency
- `GET /api/router/status` — Live pool telemetry (API keys, safe/resting Gmail accounts, safety policy, persisted requests/tokens/latency, recent job feed)
- `POST /api/router/generate` — Unified multimodal content generation (text, audio, video, images)
- `POST /api/router/transcribe-video` — End-to-end video transcription & Khmer/multilingual subtitle generation
- `POST /api/router/translate` — Batched subtitle translation with automatic failover & cooldown pacing
- `POST /api/router/safety-policy` / `POST /api/router/safety-reset` — Live Anti-Ban policy management
- `GET /api/license/shared-pass` / `POST /api/license/verify-ryr1` — Unified Ed25519 suite license sync

---

## Development & Building from Source

```bash
# Install dependencies
npm install

# Run the local bridge server (http://127.0.0.1:3000)
npm run server

# Run the Vite frontend dev server
npm run dev

# Type-check and build production web bundle
npm run build

# Build the Windows NSIS installer (release/ReiyoPool-PRO-Setup-1.0.0.exe)
npm run electron:build
```

---

## Privacy & Security

- **100% Local Execution:** Chrome profiles, API keys, safety counters, and license passes stay strictly on your local PC under `%APPDATA%` / `%LOCALAPPDATA%`.
- **Clean Release Packaging:** `electron-builder` excludes `server/profiles/`, `server/router-pool.json`, `server/gemini-web-safety.json`, and `server/models-cache.json` so personal credentials and sessions are never bundled.

---

## License

Copyright (c) 2026 **Reiyo**. All rights reserved.
