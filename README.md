# Zora AI Desktop Assistant

Zora is a voice-controlled Windows desktop assistant built with Python. It can run in the background, respond to a wake word, speak back to the user, open apps and websites, search Google and YouTube, set reminders and alarms, and perform selected desktop actions.

The project also includes a futuristic floating orb interface built with PySide6. The UI reacts to Zora’s live state, including listening, thinking, speaking, idle, alarm, and error modes.

## Features

* Wake-word voice activation
* Voice input and text-to-speech responses
* Local LLM command processing with Ollama
* Windows desktop automation
* Google and YouTube search automation
* Reminders and alarms
* PIN-protected system actions
* Background startup with Windows
* Futuristic animated PySide6 orb UI
* JSON-based backend-to-frontend state updates

## Tech Stack

* Python
* SpeechRecognition
* PyAudio
* pyttsx3
* PyAutoGUI
* PySide6
* Ollama
* JSON state management
* Windows automation

## How It Works

Zora listens for a wake word and converts speech into text. The command is processed through a Python command layer and, where needed, a local LLM through Ollama. The assistant can perform safe desktop actions, respond using text-to-speech, and update a JSON state file used by the floating UI.

Basic flow:

```text
User Voice
   ↓
Speech Recognition
   ↓
Command Parser + Local LLM
   ↓
Python Automation Layer
   ↓
Windows Apps / Browser / Reminders / Alarms
   ↓
PySide6 Floating Orb UI
```

## UI States

The frontend reads a local JSON state file and updates the orb animation based on the assistant mode.

Example state:

```json
{
  "mode": "listening",
  "message": "Listening...",
  "updated_at": 1710000000.0
}
```

Supported modes:

* idle
* listening
* thinking
* heard
* speaking
* alarm
* error

## Safety Features

Dangerous system actions such as shutdown, restart, and sign-out are protected with PIN confirmation. Sensitive files, logs, local paths, and private configuration are excluded from this public showcase.

## Demo

A short demo video will be added soon showing:

* Wake-word activation
* Voice response
* Opening websites
* Setting reminders and alarms
* Floating orb UI state changes
* PIN-protected system action flow

## Project Status

This is an early working prototype. I am continuing to improve:

* UI control panel
* Persistent settings
* Better offline wake-word detection
* User memory
* Plugin system
* Packaged Windows installer

## Author

Built by Zoraize Saeed as a personal AI assistant project to explore local LLMs, voice interaction, desktop automation, and real-time AI frontend design.
