# Changelog

All notable changes to **SoundCast — Free Multi-Phone PC Audio Broadcaster & Wi-Fi Multimedia Relay** are documented here.

## [v2.0.0] — 2026-12-31
### Clean Focused Release
- **Removed** the experimental Secondary Call / Mic Mix feature to keep SoundCast **100% focused, lag-free, and rock-solid** for streaming PC audio to up to **128 phones** over Wi-Fi.
- Simplified audio device labels cleanly (`Default Speaker` / `System Audio`).
- Kept all proven features: native Windows desktop app, random 4-digit PIN + Eye icon, ordered per-client WebSocket queue, zero-disconnect silence keepalive (`1.5s`), **Test Tone**, **Copy Invite**, **Open in Browser & Mac / Linux**, and **Developed by Prabhat Ranjan**.

## [v1.3.1] — 2026-12-31
### Removed & Improved
- **Removed** unused `windows_mute.py` (which caused harmless `comtypes` GC warnings and couldn't bypass Realtek's hardware loopback mute) and removed the clutter popup button from the top bar.
- **Added one-click `Test Tone` / `Stop Tone` toggle** in the top bar so you can instantly verify audio on all connected phones and jump right back to your previous real speaker!
- **Added one-click `Copy Invite` button** under the QR code (copies ready-to-share Wi-Fi URL + current 4-digit PIN).
- **Added live `Dual Mix` badge** on the Master Output Bus whenever Secondary Call / Mic mixing is active.

## [v1.3.0] — 2026-12-31
### Added
- **Built-in `Silent Laptop Tip` button** explaining how to keep physical laptop speakers 100% silent using a virtual output (**VB-Cable** / software speaker) while phones play at full volume.
### Refactored (Clean Modular Architecture)
- Split the 1,046-line `server.py` into small, focused, maintainable modules:
  - `models.py` (~95 lines) — data models, presets, PIN/LAN/PCM helpers
  - `udp_handler.py` (~180 lines) — UDP audio control & discovery
  - `ws_handlers.py` (~170 lines) — HTTP routes & ordered WebSocket fan-out
  - `windows_mute.py` (~95 lines) — Windows physical speaker mute helper
  - `server.py` (~380 lines) — thin, readable orchestrator

## [v1.2.1] — 2026-12-31
### Fixed (Critical Smoothness Hotfix)
- **Fixed lag/stuttering in both Normal & Call modes!** Replaced the packet-dropping `ws_sending` guard with a **dedicated per-client ordered `asyncio.Queue(maxsize=40)` writer task** — **0% dropped audio frames** during normal Wi-Fi bursts while still isolating slow clients!
- **Fixed mid-song chopping:** Raised silence keepalive threshold from `0.12s` → **`1.5s`** so silent keepalive frames only send when a song has *actually* ended or paused.
- **Smoother phone playback:** Restored generous Wi-Fi burst headroom (`+280ms` upper drift limit instead of `+55ms`), bumped default browser delay to `80ms`, and smoothed chunk sizes (`10ms` / `20ms` / `30ms`) plus `80ms` secondary mixer headroom.

## [v1.2.0] — 2026-12-30
### Fixed
- **Zero-Disconnect Silence Keepalive:** When a song ends, YouTube pauses, or Windows WASAPI loopback goes idle, SoundCast now sends lightweight silent PCM frames automatically and raises the UDP idle timeout from `12s` → `30s`, so connected phones stay **live and ready** for the next song with zero disconnects!
- **Dual Call + Media Mixing Fix:** `SecondaryAudioMixer` now blends **both primary media (YouTube/Spotify) and secondary call audio (WhatsApp/Zoom/Teams)** simultaneously without ever blocking, muting, or falling back to a test chime over your music.
- **Lower, Rock-Steady Buffer:** Cut secondary mixer FIFO cap from `250ms` down to **`40ms`** (auto-trimmed to `20ms` on drift) and tightened the phone receiver drift catcher from `+140ms` down to **`+55ms`**.
### Added
- **Open in Browser & Mac / Linux Section:** Clickable links inside **QR Connect** to launch the host console or receiver player directly in any browser, plus cross-platform Mac/Linux setup instructions (**BlackHole 2ch** tip for macOS system audio).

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
