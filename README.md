# ReiyoPool PRO

**Multi-Account Gemini Web & Google AI Studio API Pool Router** — built as the high-speed, anti-ban routing companion for **ReiyoDubber Studio** and standalone AI video transcription & localization workflows.

![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square)
![Version](https://img.shields.io/badge/Version-1.0.0-6366F1?style=flat-square)
![Bridge](https://img.shields.io/badge/Local%20Bridge-v2.7%20(Port%203000)-10B981?style=flat-square)
![Runtime](https://img.shields.io/badge/Stack-Electron%20%2B%20React%20%2B%20Playwright-F59E0B?style=flat-square)

---

## Key Features

- **Unified Hybrid Pool Routing:**
  - **Auto Smart Pool (Recommended):** Routes through official Google AI Studio API keys first (zero Gmail risk), then seamlessly overflows to Anti-Ban protected Gemini Web Gmail sessions.
  - **API Keys Only:** Strictly rotates official Google AI Studio API keys without touching browser sessions.
  - **Gemini Web Only:** Routes through verified Chrome Gmail sessions strictly governed by server-enforced Token Limits, Cooldown + Jitter, and Circuit Breaker protection.
- **Server-Enforced Gemini Web Token Limits & Gmail Anti-Ban Guard:**
  - Per-prompt token cap, daily token cap per Gmail, daily & hourly request caps, single-flight lock, random human pacing jitter, and escalating cool-off (`1x -> 2x -> 4x`) on Google rate-limit/captcha/redirect signals.
  - Built-in safety presets: **Strict Anti-Ban**, **Balanced (Recommended)**, and **Higher Flow**.
- **Warm Headless Chrome Pool & Parallel Multi-Gmail Rotation:**
  - Keeps verified headless Chrome sessions warm between requests for fast turnaround and automatically releases profile locks before manual Chrome launches, account verification, or app exit.
  - Synchronously reserves in-flight Gmail accounts so multi-chunk workloads cleanly split across multiple Gmail accounts in parallel without collisions.
- **Zero-Conflict ReiyoDubber Studio Bridge (`Port 3000`):**
  - Automatically avoids port `3001` (reserved for ReiyoDubber Studio) and publishes a local discovery beacon (`%LOCALAPPDATA%\ReiyoSuite\pool-router.json`) for instant one-click connection.
  - Powers Transcribe, Translate, Read Screen OCR, Video Master, and Voice/Gender Detection directly from ReiyoDubber Studio with zero local Gemini API key required.
- **Unified Suite Licensing:**
  - Supports both hardware-bound `RPOOL-XXXX-XXXX-XXXX` keys and shared Ed25519 `RYR1-...` activation passes synced seamlessly with ReiyoDubber Studio.

---

## Installation (Windows x64)

1. Download **`ReiyoPool-PRO-Setup-1.0.0.exe`** from the [Releases](../../releases/latest) page.
2. Run the installer *(if Windows SmartScreen prompts, click **More info -> Run anyway**)*.
3. Launch **ReiyoPool PRO** and activate your pass (or auto-sync your `RYR1` pass from ReiyoDubber Studio).
4. Add one or more **Google AI Studio API Keys** (under the **API** tab) and/or sign in to verified **Gmail Accounts** (under the **Account** tab).
5. Keep **ReiyoPool PRO** open (or minimized) while working in **ReiyoDubber Studio** — Studio connects automatically on `http://127.0.0.1:3000`.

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
- `GET /api/router/status` — Live pool telemetry (API keys, safe/resting Gmail accounts, safety policy, routed request stats)
- `POST /api/router/generate` — Unified multimodal content generation (text, audio, video, images)
- `POST /api/router/transcribe-video` — End-to-end video transcription & Khmer/multilingual subtitle generation
- `POST /api/router/translate` — Batched subtitle translation with automatic failover & cooldown pacing
- `POST /api/router/safety-policy` / `POST /api/router/safety-reset` — Live Anti-Ban policy management
- `GET /api/license/shared-pass` / `POST /api/license/verify-ryr1` — Unified Ed25519 suite license sync

---

## Development & Building from Source

### Prerequisites
- **Node.js 20+** (LTS recommended)
- **Google Chrome** installed on Windows (for Gemini Web account verification & headless routing)

### Commands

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
- **Clean Release Packaging:** `electron-builder` explicitly excludes `server/profiles/`, `server/router-pool.json`, `server/gemini-web-safety.json`, and `server/models-cache.json` so personal sessions and credentials are never bundled into installers.

---

## License

Copyright (c) 2026 **Reiyo**. All rights reserved.
