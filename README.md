# Screen Mirroring by Valko Gaming

**Valko Screen Mirroring v2.6 — Beta**

A Windows USB screen-mirroring project built around scrcpy and ADB, with a WIN/LOSE counter, keyboard shortcuts, audio-source profiles, and an optional composite preview.

> **Status:** Beta / experimental. Audio behavior depends on the Android version, device firmware, and the game. This repository is not a claim of universal compatibility.

## Main features

- USB mirroring from an Android phone to Windows using scrcpy.
- Video presets: 480p (light), 720p (balanced), and 1080p (high).
- Selectable frame-rate target.
- Audio-source profiles:
  - **Game (normal)** — scrcpy default audio behavior.
  - **Game + mic (voice-performance)** — requests the `voice-performance` source.
  - **PUBG Test A — voice-performance** — same audio source, labeled for PUBG testing.
  - **PUBG Test B — playback** — playback capture; does not promise microphone capture.
  - **PUBG Test C — mic voice communication** — requests `mic-voice-communication`; does not promise game audio capture.
- WIN/LOSE counter and global hotkeys:
  - `W` — add WIN
  - `L` — add LOSE
  - `R` — reset counter
  - `Q` / `Esc` — close composite preview
- Optional result OCR support (requires Tesseract OCR for Windows).

## Audio test notes

Reported tests on a POCO C71:
- `voice-performance` was reported working for Mobile Legends.
- PUBG Test B (`playback`) was reported to restore the tested playback audio path.

**Important:** the PUBG Test B result does not establish that teammates' voice or the phone microphone is captured. Playback and microphone capture are different Android audio sources. PUBG and Android may restrict simultaneous capture. See [README_v2.6_AUDIO_MODES.txt](README_v2.6_AUDIO_MODES.txt) before testing.

Stop the current mirroring session before changing the audio profile. Do not run multiple scrcpy sessions at once.

## Windows requirements

- Windows 10 or Windows 11.
- Android phone, USB data cable, and USB debugging enabled.
- Accept the USB debugging authorization prompt on the phone.
- Python 3 for running the Python source and helper scripts.
- Python packages listed in [requirements.txt](requirements.txt).
- Tesseract OCR for Windows only if using OCR features.
- scrcpy and ADB Windows binaries. Keep their folders alongside the application as described in the setup documentation.

## Project files

The project source and helper scripts are being published in stages. The repository's current contents may not yet include every executable or third-party binary from the v2.6 ZIP package. Do not assume a ready-to-run EXE is available until the release/package files are present.

Third-party scrcpy and ADB binaries have their own upstream licenses and notices. Review those terms before redistributing binaries.

## Capture and overlay limitation

The composite preview is intended to combine the mirrored image and WIN/LOSE overlay into one preview window for recording. The workflow still depends on the scrcpy capture window being available and visible. A single-window recording workflow should be tested on the target PC before relying on it for a live stream. The overlay/capture integration is not represented as universally verified.

## Build and testing

Use the Windows batch scripts included with the source package when available. Build scripts require a working Python installation, pip, and PyInstaller in the same Python environment.

The project has not been runtime-tested on every Windows PC, Android device, or game. Syntax checks and archive checks are not substitutes for physical-device testing.

## Licensing and disclaimer

No project-level license is currently granted for the original Valko project code. Public visibility on GitHub does not automatically grant permission to reuse, modify, or redistribute that code. See [PUBLICATION_NOTICE.md](PUBLICATION_NOTICE.md).

This is an independent community project and is not affiliated with, endorsed by, or sponsored by the developers of scrcpy, Mobile Legends, PUBG Mobile, Xiaomi, or POCO. Product and game names are used only to describe testing context.
