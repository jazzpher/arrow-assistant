<h1 align="center">Arrow Assistant</h1>

<p align="center">
  A voice-driven, screen-aware AI buddy for Windows. Hold a hotkey, ask anything about whatever app you are looking at, and Arrow talks back and points an arrow at the exact button to click. It points, you click.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT" />
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-0078d4" alt="Windows 10/11" />
  <img src="https://github.com/jazzpher/arrow-assistant/actions/workflows/test.yml/badge.svg" alt="Tests" />
  <img src="https://img.shields.io/badge/stack-free%20tier-brightgreen" alt="Free tier" />
</p>

<p align="center">
  <b>Free-tier stack — no paid APIs required.</b> Gemini / OpenRouter / NVIDIA for vision, Groq Whisper or local Whisper for speech, edge-tts for voice.
</p>

## Demo — 30 seconds

> **Note:** the images below are simulated mockups for now. Replace them with a real recording — script in [docs/DEMO.md](docs/DEMO.md).

| 1. Hold & ask | 2. Arrow points | 3. Ask it to draw |
| --- | --- | --- |
| ![Hold Ctrl+Alt+Space and ask](assets/demo/01-ask.png) | ![Arrow points at Save](assets/demo/02-arrow-points.png) | ![Arrow draws a labelled 3D diagram](assets/demo/03-graphics.png) |
| Hold `Ctrl+Alt+Space`, ask out loud, release. | Arrow flies to the exact button, with a label beside it. | “Draw the jet in 3D” — a labelled visual pops up while it talks. |

**Try it in your browser:** an interactive click-through of the same flow is in the demo page linked from [docs/DEMO.md](docs/DEMO.md).

**Example prompts**

- “Paano ko isi-save ’tong file?”
- “Where’s the export button in this app?”
- “Draw the full jet in 3D and explain the engines”
- “Iguhit mo yung flow”

## Quickstart — no Python needed

1. Download **`ArrowSetup-<version>.exe`** from the latest [Release](../../releases) — or the `ArrowSetup` artifact of the newest *windows-installer* run in Actions.
2. Run it. User-only install, no admin prompt, into `%LOCALAPPDATA%\Programs\Arrow Assistant`. It brings its own Python 3.12.
3. On first start, enter your free **Gemini** and **Groq** keys. They’re saved in Windows Credential Manager. Change them later from the tray icon → *API keys...*
4. Hold `Ctrl+Alt+Space`, ask something, release.

> SmartScreen may warn the first time — the installer isn’t code-signed yet. Click *More info → Run anyway*.

Logs: `%APPDATA%\Arrow\arrow.log` · Settings: `%APPDATA%\Arrow\.env` · Uninstall: *Settings → Apps*.

## What it does

In **teach mode (default)**, Arrow never touches your mouse or keyboard. It shows you where to go, you click, and you learn the app.

- **Per-app memory** — remembers recent questions per app (SQLite + readable markdown in `Documents/Arrow Memory`), so “and then?” works.
- **Knowledge folder** — drop markdown into `Documents/Arrow Wiki/<app>.exe.md` and Arrow becomes an expert in obscure / company-internal software.
- **Real-time graphics** — 2D diagrams or interactive 3D you can rotate/zoom. Follow-ups update the same visual. See [docs/GRAPHICS.md](docs/GRAPHICS.md).
- **Agent mode (opt-in)** — Arrow can *do* short tasks, with approval and a panic key. See [docs/AGENT.md](docs/AGENT.md).

## Free-tier stack

| Layer | Paid original | Arrow Assistant |
| --- | --- | --- |
| Brain (vision LLM) | Claude Sonnet | **Gemini free tier**, or OpenRouter free models, or NVIDIA Build free |
| Speech-to-text | AssemblyAI | **Groq Whisper free tier**, or local faster-whisper (offline) |
| Text-to-speech | Cartesia / ElevenLabs | **edge-tts** (free, no key), or pyttsx3 offline |
| Keys storage | keyring | same (Windows Credential Manager) |

Local speech needs zero speech API keys and is slower. The vision LLM still needs a cloud key.

**Will this cost me money?** Short answer: no, if you keep billing disabled and use free accounts only — Arrow never charges you, and it blocks paid OpenRouter models. Full provider-by-provider detail, limits, and the usage guard: [docs/COSTS.md](docs/COSTS.md).

## Developer setup

Requires 64-bit Python 3.12 on Windows. Python 3.15 isn’t supported yet; 3.13/3.14 have CI checks, but use 3.12.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
copy .env.example .env   # add GEMINI_API_KEY and GROQ_API_KEY
.\.venv\Scripts\python.exe -m arrow_assistant
```

Optional local speech: `pip install -r requirements-local.txt` (downloads a model on first use).

```bash
pip install -r requirements-dev.txt
pytest -q
```

Tests cover the sentence streamer, point-tag parsing, per-monitor routing, memory, KB, provider selection, hotkey state machine, STT/TTS (mocked), and the agent loop with safety gates — no network, screen, or mouse. CI runs them on every push.

## How it works

```mermaid
graph TD
    USER[Hold Ctrl+Alt+Space] --> STT[Groq / local Whisper]
    USER --> CAP[mss multi-monitor capture]
    USER --> MEM[Per-app memory]
    USER --> KB[Arrow Wiki lookup]
    STT & CAP & MEM & KB --> LLM[Gemini / OpenRouter / NVIDIA vision]
    LLM -->|streaming sentences| TTS[edge-tts, prefetch]
    LLM -->|POINT x y label| OVL[PyQt6 click-through overlay]
```

On release, STT, capture, memory, and KB run in parallel. Sentences flush to TTS as soon as a `.!?` boundary lands, so you hear the answer while the rest generates. A `[POINT:x,y:label]` tag flies the cursor to that spot, with the label in a bubble.

Details worth knowing: observe-only hotkey (`pynput`, `suppress=False`), click-through overlay (one transparent QWidget per monitor, mixed-DPI safe), overlay hidden from captures on Windows 10 2004+ (`WDA_EXCLUDEFROMCAPTURE` — set `ARROW_OVERLAY_IN_CAPTURE=1` to record a demo), and a prefetch double-buffer so TTS gaps stay near zero.

**Arrow not pointing?** The overlay only shows when the model emits a usable `[POINT:...]` tag, and clears after 6 seconds. Ask for a specific visible menu/word. Teach-mode diagnostics in `Documents/Arrow Memory/arrow.log` record `teach points: parsed=... invalid=... incomplete=...` — `parsed=0` means no usable tag was found.

## Privacy

- Screenshots and audio go only to the provider whose key you configured.
- Memory and wiki files stay on your machine. No analytics, no proxy, no account.
- Agent mode sends a screenshot to the cloud model on every step — see the warnings in [docs/AGENT.md](docs/AGENT.md). E2E results published by CI contain counts/status only, never screenshots or model text.

## Docs

- [docs/AGENT.md](docs/AGENT.md) — agent mode, approvals, panic key
- [docs/GRAPHICS.md](docs/GRAPHICS.md) — real-time graphics
- [docs/COSTS.md](docs/COSTS.md) — billing, free-tier limits, usage guard
- [docs/DEMO.md](docs/DEMO.md) — 30-second demo recording script

## License

MIT. Inspired by [Clicky Windows](https://github.com/AbhishekVulla/clicky-windows) — implementation here is original.
