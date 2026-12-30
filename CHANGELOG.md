# Changelog

All notable changes to **SoundCast — Free Multi-Phone PC Audio Broadcaster & Wi-Fi Multimedia Relay** are documented here.

## [v1.1.0] — 2026-12-30
### Added
- **Expanded capacity to 64 / 128 simultaneous phones** (default `128`, live selector `32` / `64` / `128` inside Audio Routing) with **volume-bucket packet caching** for low-CPU high-density fan-out.
- **Dual-Source Live Audio Mixer (`SecondaryAudioMixer`)** — mix **YouTube/Media speakers** together with a **secondary call/communications speaker or microphone** (fixes WhatsApp, Zoom, and Teams call voice routing!).
- **Smart Windows Output Labels** — distinguishes `Default Speaker` vs `Alt / Call Output` in the device selector so call audio devices are easy to spot.
- **Windows Trust & SmartScreen Docs** — added SignPath.io free open-source code signing guide & automated SHA-256 release checksums in GitHub Actions.
- **Built-in Virtual Speaker Tip** — guidance for optional free **VB-Cable** (`CABLE Output`) if you want a dedicated virtual output device inside Windows Sound settings.

## [v1.0.0] — 2026-12-30
### Added
- Native Windows desktop application **`SoundCastStudio.exe`** (WebView2, zero browser tab needed, pins to Windows Taskbar, System Tray menu).
- Real-time **Windows WASAPI system audio loopback** capture (`PyAudioWPatch`) — streams YouTube, Spotify, movies, games, and any laptop sound with zero virtual cables.
- **Multi-phone Wi-Fi broadcasting** with zero-install browser/PWA receiver (works on Android, iPhone, and tablets).
- **Random 4-digit security PIN** generated on every launch, masked (`••••`) with an **Eye toggle** to reveal/hide and a **New PIN** button.
- **Full owner control** over every connected phone (`CH1`, `CH2`, ...): Disconnect anyone, Mute/Unmute, Volume fader, Speaker Sync Delay (`-100ms` to `+250ms`), Mute All, Reset Delays, and Clear All.
- **Warm Studio Plum-Espresso + Coral-Amber & Lavender UI** with live stereo oscilloscope, dual L/R VU meters, smoothed Buffer & RTT readouts, session timer, and auto LAN IP detection.
- Automated versioning (`VERSION`), GitHub Actions CI/CD release publisher, and one-command release script (`scripts/release.ps1`).
- Optional Play Store–ready native Kotlin/Jetpack Compose Android source (`android-app/`).
- Developed by **Prabhat Ranjan** (MIT License — 100% free, zero ads).
