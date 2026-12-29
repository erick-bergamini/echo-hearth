<h1 align="center">Echo Hearth</h1>

<p align="center">A voice AI companion for DeepSeek Harness: speak to her, hear her reply sentence by sentence, and watch a digital-human window react.</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/erick-bergamini/echo-hearth?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/erick-bergamini/echo-hearth" alt="Last commit">
  <img src="https://img.shields.io/github/issues/erick-bergamini/echo-hearth" alt="Open issues">
  <img src="https://img.shields.io/github/languages/top/erick-bergamini/echo-hearth" alt="Top language">
</p>

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## Introduction

Echo Hearth is a voice companion plugin for DeepSeek Harness (DSH), a Windows-oriented setup built around a Python speech bridge and a TypeScript DSH client plugin. Click the microphone, speak, and the companion transcribes your words, replies through the DSH agent, and reads the answer back in a cloned voice. A side window can show an idle or speaking digital human.

The repository mirrors the upstream project [beiyege-01/dsh-voice-ai-girlfriend](#provenance-and-credits). The README below describes the project as documented upstream and as laid out in this repository.

## What it does

- Captures microphone audio in the DSH web GUI and transcribes it with a local Chinese ASR model.
- Sends the transcript to the DSH agent and receives the reply text.
- Speaks the reply through a local TTS engine with voice cloning, streaming sentence by sentence.
- Optionally generates a lip-synced talking-head video for each reply through a DUIX digital-human container.
- Can push replies to QQ through an NapCatQQ (OneBot) bridge, as text, voice, or images.

## Features

- **Fast replies:** speech recognition and TTS are designed to start speaking quickly after you finish a sentence.
- **Noise gating:** a -35 dB noise gate combined with silero VAD keeps background noise out.
- **Barge-in control:** speaking over the companion interrupts her; a toggle switches to queue mode so replies finish first.
- **Voice cloning:** the TTS voice comes from a reference clip you provide, or from a designed voice.
- **Digital-human window:** idle animations play when she is quiet; DUIX video plays in sync with speech when the digital-human switch is on.
- **Segmented video pipeline:** long replies are split into segments of 10 seconds or less, generated and played in sequence.
- **Runtime toggles:** digital human, QQ push, companion window, and interrupt/queue mode are switched from the tool row.
- **Balance badge:** shows the DSH balance in the composer stats area (DSH 0.2.x).

<details>
<summary>Bridge endpoints (voice_bridge.py, port 8765)</summary>

| Route | Purpose |
|---|---|
| `/api/stt` | Speech-to-text with FunASR |
| `/api/tts` | Voice-cloned speech with OmniVoice |
| `/api/dh/*` | DUIX digital-human pipeline, playback, and enable switch |
| `/api/qq/*` | QQ bridge (send and receive, voice push) |
| `/api/vad` | Interrupt detection with silero VAD, and media assets |

</details>

## Quick start / Installation

The documented setup targets Windows with an NVIDIA GPU. The upstream README recommends at least 16 GB of VRAM and warns that 8 GB is very tight.

### Prerequisites

- Windows 10 or 11 (64-bit) and a current NVIDIA driver (`nvidia-smi` should show your GPU)
- Git, Python 3.10 or newer (with "Add Python to PATH"), and Node.js LTS
- pnpm, installed with `npm install -g pnpm`
- A working DeepSeek Harness (DSH) checkout or `dsh` CLI
- Roughly 30 GB of free disk space

### 1. Clone and create a virtual environment

```powershell
git clone https://github.com/erick-bergamini/echo-hearth.git
cd echo-hearth
python -m venv venv-speech
venv-speech\Scripts\activate
```

### 2. Install Python dependencies

```powershell
pip install -r bridge\requirements.txt
```

This installs PyTorch and related packages, which is a large download.

### 3. Download the STT model

The speech model is stored in `models/funasr/`, which is git-ignored.

```powershell
pip install modelscope
python -c "from modelscope import snapshot_download; snapshot_download('iic/speech_paraformer-large_asr_nat-zh-cn-16k-common-vocab8404-pytorch')"
```

Copy the downloaded model into `models/funasr/` in the project root.

### 4. Install the DSH plugin

The client plugin source lives in [`dsh-plugin/`](dsh-plugin/README.md). Follow that guide to install it into DSH. With DSH 0.2.x, the documented command is:

```bash
dsh plugin --profile <profile> add github:beiyege-01/dsh-voice-ai-girlfriend-plugin
```

Use `web-v021` as the profile for DSH 0.2.1-rc.2.

## Usage

Create your local configuration first (see [Configuration](#configuration)), then start the stack.

**Start everything in one step** (Docker Desktop must already be running):

```powershell
bridge\start-full-stack.cmd
```

**Run the speech stack without DSH:**

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File bridge\start-full-stack.ps1 -NoBrowser
```

**Start only the bridge:**

```powershell
bridge\start-bridge.cmd
```

**Start the bridge and DSH Web together:**

```powershell
bridge\start-all.cmd
```

Useful parameters for `start-full-stack.ps1` include `-NoDsh`, `-V013` (DSH 0.1.3 on port 3080), `-Rc8`, `-Port <port>`, `-Harness <path>`, `-Profile <name>`, `-NoBrowser`, `-WithQQ`, and `-SkipDockerCheck`.

The default DSH Web GUI address is `http://localhost:3092`. The bridge listens on port 8765.

## Configuration

Copy the template and edit it for your machine:

```powershell
copy bridge\bridge-config.example.json bridge\bridge-config.json
```

`bridge/bridge-config.example.json` is the documented template. Fill in your own values for the bridge, including the `DEEPSEEK_API_KEY` used for the balance badge. Keep `bridge-config.json` local.

Custom idle animations go in subfolders of `assets/bg-images/`. Custom voices go in subfolders of `voices/`, one folder per TTS voice.

## Project structure

```text
echo-hearth/
├── bridge/                 # Python/FastAPI speech bridge (runs standalone)
│   ├── voice_bridge.py     # STT, TTS, DUIX, QQ, and VAD endpoints
│   ├── qq_bridge.py
│   ├── bridge-config.example.json
│   ├── requirements.txt
│   ├── start-*.cmd / .ps1  # Launch scripts
│   └── omnivoice/          # OmniVoice TTS server (WSL2)
├── dsh-plugin/             # DSH client plugin (TypeScript)
│   ├── src/client/         # Mic, toggles, companion window, speaker
│   ├── build.mjs
│   └── README.md           # Plugin installation guide
├── assets/                 # Idle animations and optional task videos
├── voices/                 # Voice library (user-created)
├── models/                 # Models (git-ignored)
├── docs/                   # Integration and compatibility logs
├── LICENSE
└── README.md
```

## Development

Build the DSH plugin:

```bash
cd dsh-plugin
node build.mjs
```

Smoke-test the speech components from the project root (with the virtual environment active):

```powershell
python bridge\smoke_stt.py
python bridge\smoke_tts.py
```

Check bridge health and digital-human status while the bridge is running:

```powershell
curl http://localhost:8765/api/dh/status
```

## Contributing

Issues and pull requests are welcome. To propose a change:

```bash
git checkout -b feature/your-change
git add .
git commit -m "Describe your change"
git push origin feature/your-change
```

Then open a pull request against `main` on [erick-bergamini/echo-hearth](https://github.com/erick-bergamini/echo-hearth).

## License

See the [LICENSE](LICENSE) file in this repository for the license terms.

## Provenance and credits

This repository is based on [beiyege-01/dsh-voice-ai-girlfriend](https://github.com/beiyege-01/dsh-voice-ai-girlfriend), which is the upstream project. Credit for the original design, code, and documentation goes to its author, beiyege-01.

The commit history here has been re-authored to this repository's owner, erick-bergamini. It does not reflect the upstream commit history.

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/erick-bergamini/echo-hearth"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/erick-bergamini/echo-hearth/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/erick-bergamini/echo-hearth/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="erick-bergamini/echo-hearth star, fork and clone history" src="https://opensourceads.com/api/widget/erick-bergamini/echo-hearth/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/erick-bergamini/echo-hearth"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/erick-bergamini/echo-hearth/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/erick-bergamini/echo-hearth/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="erick-bergamini/echo-hearth sponsor" src="https://opensourceads.com/api/widget/erick-bergamini/echo-hearth/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/erick-bergamini/echo-hearth/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/erick-bergamini/echo-hearth/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/erick-bergamini/echo-hearth/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
