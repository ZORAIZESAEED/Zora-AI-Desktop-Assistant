# Zora AI Desktop Assistant

Zora is a **voice-controlled AI desktop assistant for Windows**, built in Python. You
say **"Hey Zora"**, speak a command, and Zora understands it, performs the action on
your PC, and replies out loud. A futuristic floating **orb UI** (PySide6) reacts in
real time to Zora's state — listening, thinking, speaking, idle, alarm, and error.

The guiding principle: **the AI only *understands* what you meant — Python does the
actual work.** A local LLM turns your words into a small, validated tool-call; it never
executes anything itself and can only choose from a fixed menu of safe actions. This
keeps the assistant predictable and safe.

> This is a **public showcase**. The architecture, screenshots, and a sample
> configuration are shown here; the full source, logs, local paths, and private config
> are kept out of this public repo.

---

## Screenshots

| Listening | Speaking (time) |
|---|---|
| ![Listening mode](screenshots/Listening-mode.png) | ![Speaking the time](screenshots/Speaking-time.png) |

| Speaking (date) | Speaking mode |
|---|---|
| ![Speaking the date](screenshots/Speaking-date.png) | ![Speaking mode](screenshots/Speaking-mode.png) |

---

## Features

* Wake-word voice activation ("Hey Zora")
* Voice input (speech-to-text) and spoken responses (text-to-speech)
* **Local LLM** command understanding via **Ollama** (`qwen2.5:1.5b`)
* Opens applications, websites, and coding projects (VS Code)
* Google and YouTube search
* Opens ChatGPT with a composed prompt
* Reminders and alarms (with background scheduling and audible alerts)
* Desktop automation — screenshots, volume, tabs/windows, lock screen
* PIN-protected system actions (shutdown / restart / sign-out)
* Background startup with Windows
* Futuristic animated PySide6 floating-orb UI
* JSON-based backend-to-frontend state updates
* Backed by an automated test suite (~135 tests)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3 |
| Speech-to-text | SpeechRecognition + PyAudio (Google Web Speech API) |
| Text-to-speech | pyttsx3 (offline Windows SAPI5) |
| AI model | Ollama running `qwen2.5:1.5b` locally (`http://localhost:11434`) |
| Desktop automation | PyAutoGUI, subprocess, webbrowser, winsound, pyperclip |
| GUI | PySide6 (Qt for Python) |
| Storage | JSON files |
| Tests | Python `unittest` |

Everything runs **locally** — the AI model lives on your own machine via Ollama. (The
only cloud dependency is Google's speech-to-text endpoint used for transcription.)

---

## How It Works

Zora listens for a wake word, converts speech to text, and routes the command through a
**rules-first hybrid brain**: fast deterministic rules handle common commands instantly,
and a local LLM (via Ollama) interprets natural phrasing the rules don't cover. The LLM
returns a small JSON **tool-call**, which Python validates against an allow-list before
executing. Responses are spoken via text-to-speech, and a JSON state file drives the
floating orb UI.

```text
User Voice
   ↓
Speech Recognition (speech-to-text)
   ↓
Wake-word check ("Hey Zora")
   ↓
Safety gates (PIN confirmation, dangerous system actions)
   ↓
Command planner  →  deterministic rules + learned memory + local LLM (Ollama)
   ↓
Validated tool-call → e.g. {"tool": "apps.open", "arguments": {"target": "chrome"}}
   ↓
Python automation layer (apps / browser / reminders / alarms / desktop)
   ↓
Spoken response (text-to-speech)  +  PySide6 floating orb UI update
```

**Key idea:** the model can only pick from a fixed set of safe tools and targets — it
cannot invent arbitrary commands. All real actions run in Python.

---

## Architecture

Zora has a clean, layered design:

* **Backend runtime** — the voice loop, command router, reminder/alarm scheduler
  (background threads + audible alerts), PIN safety, and desktop automation.
* **The "single brain" core** — a dedicated package that turns a command into a
  validated plan and executes it:
  * **planner** — decides which tool to run (rules + learned-command memory + LLM)
  * **LLM layer** — calls Ollama and validates the model's JSON output
  * **tool layer** — executes the validated plan
  * **shared config** — the single source of truth for allowed apps/websites/aliases
  * **services** — reminders/alarms and ChatGPT compose
  * **memory & trace log** — JSON memory plus a live, auto-refreshing HTML trace of
    what Zora heard, understood, and did
* **Orb UI** — a separate PySide6 process that only draws the orb. It reads a shared
  JSON state file several times per second and animates accordingly.

```text
          startup launcher
                 │
    ┌────────────┴─────────────┐
 backend runtime         orb GUI (PySide6)
    │  writes state JSON → reads it ~4x/second
    └── Ollama (qwen2.5:1.5b) via localhost:11434
```

### Available tools (the model's fixed menu)
`apps.open`, `websites.open`, `google.search`, `youtube.search`, `chatgpt.compose`,
`reminders.create/list/clear`, `alarms.create/list/clear`, `projects.remember/open`,
`clipboard.copy/read`, `calculator.evaluate`, `desktop.control`,
`conversation.respond`, `clarify`, `none`.

---

## UI States

The frontend reads a local JSON state file and updates the orb animation based on the
assistant's mode. See [`sample/zora_state_example.json`](sample/zora_state_example.json).

Example state:

```json
{
  "mode": "listening",
  "message": "Listening...",
  "updated_at": 1710000000.0
}
```

Supported modes: `idle`, `listening`, `thinking`, `heard`, `speaking`, `alarm`, `error`.

---

## Configuration

A sample configuration is provided in [`sample/sample_config.py`](sample/sample_config.py).
Real credentials, local paths, logs, and private settings are intentionally excluded
from this public showcase.

---

## Safety Features

Safety is enforced by Python, outside the AI model:

* **Allow-lists** — the model can only target pre-approved apps and websites.
* **PIN gate** — shutdown / restart / sign-out require a spoken PIN with a timeout and
  limited attempts; these never pass through the AI.
* **Safe calculator** — arithmetic is evaluated with a restricted parser (no `eval`,
  no code execution).
* **Validation** — every model output is checked against the allow-list before running.

Sensitive files, logs, local paths, and private configuration are excluded from this
public showcase.

---

## Testing

The core "single brain" is covered by ~135 automated `unittest` tests. They use mocks
for all side effects (no real apps launch, no browser opens, no machine actions) and
isolated temporary memory, so they are safe and deterministic — which has allowed the
assistant to be refactored repeatedly without regressions.

---

## Engineering Highlights

This project is also a study in safely evolving a working system. Milestones (each kept
green against the test suite):

* Consolidated an original single-file prototype into a clean, testable "single-brain"
  architecture.
* Unified app/website configuration into one shared source of truth.
* Unified reminders & alarms behind one canonical scheduled-task service.
* Migrated natural-language aliases into the planner (e.g. "launch google chrome" →
  `chrome`) using word-boundary matching to avoid false positives.
* Added ChatGPT-compose as a first-class tool.
* Fixed real bugs (e.g. `"hi"` matching inside `"mac`**`hi`**`ne"`).
* Ran a live evaluation against the local model to measure classification quality and
  confidence reliability.

---

## Project Status

A working prototype under active development. Planned next steps:

* UI control panel and persistent settings
* Offline wake-word detection (dedicated audio model)
* Richer user memory
* A general-conversation / Q&A capability
* Plugin system
* Packaged Windows installer

> Current scope note: Zora understands **commands** and performs **actions**. It is not
> yet a general question-answering assistant — open questions like "explain machine
> learning" currently become a web search rather than a spoken explanation.

---

## Author

Built by **Zoraize Saeed** as a personal AI assistant project to explore local LLMs,
voice interaction, desktop automation, and real-time AI frontend design.
