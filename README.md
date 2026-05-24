# Computer Voice System

A complete voice interaction system for Pi, bundled as a single extension.

## Features

- **TTS (Text-to-Speech)**: espeak-ng with sox reverb/EQ pipeline
- **STT (Speech-to-Text)**: Whisper.cpp with webrtcvad for voice activity detection
- **Wake Word**: Background daemon using VAD + Whisper hybrid detection
- **Background Agents**: Spawn non-blocking pi processes for long tasks
- **Cross-Platform**: Works on Termux/Android and Linux desktop
- **Multi-language**: English RP and French Canadian voice profiles

## Tools

| Tool | Description |
|------|-------------|
| `speak` | TTS with ready/done sound cues |
| `listen` | VAD recording with chime + Whisper transcription |
| `bg_agent` | Spawn background pi agent (non-blocking) |
| `check_agent` | Check status/results of background agent |

## Commands

| Command | Description |
|---------|-------------|
| `/voice-check` | Check all dependencies |
| `/voice-config` | Show current configuration |
| `/voice-profile <name>` | Switch voice profile |
| `/wake-start` | Start wake word daemon |
| `/wake-stop` | Stop wake word daemon |
| `/wake-status` | Check wake word status |

## Structure

```
voice-system/
├── index.ts          # Extension entry point (tools + commands)
├── config.ts         # Platform detection, config management
├── audio.ts          # Audio utilities (play, TTS, VAD, deps)
├── vad_record.py     # Bundled VAD recording script
├── wake_word.py      # Bundled wake word daemon
├── setup.sh          # Dependency check/install script
├── package.json      # Extension metadata
├── config.json       # User config (auto-generated on first run)
├── sounds/           # Bundled sound effects
│   ├── ready.wav
│   ├── done.wav
│   ├── thinking.wav
│   ├── listen.wav
│   ├── success.wav
│   └── error.wav
└── README.md
```

## Setup

### Quick Start

```bash
# Run the setup script
bash ~/.pi/agent/extensions/voice-system/setup.sh

# Then restart pi or /reload
```

### Manual Dependencies

Required:
- `sox` (with `play` and `rec` commands)
- `espeak-ng`
- `python3` with `webrtcvad` (`pip3 install webrtcvad`)
- `whisper-cli` (from [whisper.cpp](https://github.com/ggerganov/whisper.cpp))
- Whisper models: `ggml-base.en.bin` (STT), `ggml-tiny.en.bin` (wake word)

### Termux/Android

```bash
pkg install sox espeak-ng python pulseaudio
pip3 install webrtcvad
```

### Linux Desktop

```bash
sudo apt install sox espeak-ng python3 python3-pip
pip3 install webrtcvad
```

### Whisper Setup

```bash
git clone https://github.com/ggerganov/whisper.cpp.git ~/tmp/whisper.cpp
cd ~/tmp/whisper.cpp && make
./models/download-ggml-model.sh base.en
./models/download-ggml-model.sh tiny.en
```

## Configuration

Config file: `~/.pi/agent/extensions/voice-system/config.json`

```json
{
  "profile": "computer-en",
  "vadAggressiveness": 3,
  "masterVolume": 1.0,
  "ttsVolume": 1.0,
  "volumes": {
    "ready": 0.5,
    "done": 0.45,
    "thinking": 0.35,
    "listen": 0.5,
    "success": 0.4,
    "error": 0.4
  },
  "wakeWord": "computer",
  "wakeEnabled": false
}
```

### Voice Profiles

- `computer-en`: English RP (en-gb-x-rp) - the default Computer voice
- `computer-fr`: French Canadian (fr-ca)

Switch with: `/voice-profile computer-fr`

## Platform Differences

The extension auto-detects the platform and adjusts:

| Aspect | Termux/Android | Linux Desktop |
|--------|---------------|---------------|
| Audio driver | PulseAudio (sox pulseaudio) | PulseAudio/PipeWire/ALSA (auto) |
| Recording | `rec -r 16000 -c 1 ...` | Same (sox abstracts the driver) |
| Package manager | `pkg` | `apt`/`dnf`/`pacman`/`apk` |
| espeak-ng | Standard | Standard |
| Python | system python3 | system python3 |

## Sound Scheme

- **ready** - Ascending tone before Computer speaks
- **done** - Descending tone after Computer finishes
- **thinking** - Processing hum while Computer works
- **listen** - Crisp chime signaling user to speak
- **success** - Pleasant chime on task completion
- **error** - Harsh buzz on failure
