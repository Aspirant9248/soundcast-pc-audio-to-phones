# SoundCast — Free Multi-Phone PC Audio Broadcaster & Wi-Fi Multimedia Relay

> **Share Windows PC / laptop sound with multiple phones over Wi-Fi in real time.**  
> A **100% free, open-source, zero-ads AudioRelay alternative** — turn Android phones, iPhones, and tablets into wireless speakers or personal headphones.  
> **Version:** `v1.2.1` • **License:** MIT • **Developed by [Prabhat Ranjan](https://github.com/Aspirant9248)**

![SoundCast Multimedia Audio Relay Banner](feature-graphic-1024x500.png)

---

## Download Latest Release (Direct Link)

Always grabs the newest version from the GitHub **Releases → Assets** section:

- **Windows Desktop App (Standalone, No Install Needed):**  
  **[Download `SoundCastStudio.exe` (Latest v1.2.1)](https://github.com/Aspirant9248/soundcast-pc-audio-to-phones/releases/latest/download/SoundCastStudio.exe)**
- **All Versions & Release Notes:**  
  **[Browse All Releases →](https://github.com/Aspirant9248/soundcast-pc-audio-to-phones/releases)**

### Open in Browser & Mac / Linux Users
- Once SoundCast is running locally, click directly:
  - **Host Console in Browser:** `http://localhost:8765/host`
  - **Phone / Mac / iPad Receiver:** Open the LAN URL shown inside the app (e.g., `http://<PC-IP>:8765/`) — zero install needed!
- **Mac & Linux Hosting:** Download [`SoundCast-Studio-v1.2.0-source.zip`](https://github.com/Aspirant9248/soundcast-pc-audio-to-phones/releases/latest), then run:
  ```bash
  pip install aiohttp numpy sounddevice
  python pc-server/main.py
  ```
  *(On macOS, install free **BlackHole 2ch** to capture system output audio directly.)*

> **Quick Start:** Double-click `SoundCastStudio.exe` → allow Windows Firewall on **Private Networks** → pin to your Taskbar → scan the QR code with any phone camera on the same Wi-Fi → tap **LISTEN**!

---

## Why SoundCast? (Keywords & Use Cases)
Looking for a **free way to stream PC audio to multiple phones over Wi-Fi**, **share laptop movie/music audio with friends**, or an **open-source multimedia audio relay without AudioRelay's paid limits**?

- **Movie Nights & Group Listening:** Stream one laptop's sound to 2, 5, 10, or 32+ phones at once.
- **Wireless Speakers / Personal Headphones:** Turn spare phones into multi-room speakers or quiet headphone receivers.
- **Zero-Install Phone Receiver:** Works on **Android, iPhone, iPad, and laptops** just by scanning the QR code.
- **Native Windows Studio App:** Pins cleanly to your **Taskbar** with its own icon and System Tray menu — no browser tabs required.
- **Privacy-First Security:** Generates a fresh **random 4-digit PIN** on every launch (masked behind `••••` with an **Eye toggle** + **New PIN** button) so strangers on the same Wi-Fi cannot connect.
- **Full Owner Control:** See every connected phone channel (`CH1`, `CH2`, ...), adjust per-phone volume & speaker sync delay (`-100ms` to `+250ms`), mute/unmute, or **Disconnect** anyone anytime.
- **100% Free Forever:** No subscriptions, no ads, no cloud accounts, no tracking — all audio stays locally on your Wi-Fi.

---

## Core Features
- **Windows WASAPI System Audio Loopback** — captures YouTube, Spotify, VLC, Zoom, and games directly with zero virtual cables.
- **Studio Audio Console UI** — warm Plum-Espresso + Coral-Amber & Lavender design with **real stereo oscilloscope**, **dual Left/Right VU meters**, smoothed Buffer/Latency metrics, and session broadcast timer.
- **Auto LAN IP Detection** — switching Wi-Fi or hotspot automatically updates the QR code & connection URL.
- **Optional Multicast Mode** — efficient streaming for 10–50+ simultaneous devices.
- **Auto-Reconnect on Phones** — gracefully recovers from brief Wi-Fi dips.
- **Can it work outside the same Wi-Fi?** Out of the box it runs locally on the same Wi-Fi/hotspot for ultra-low latency (`~25–50ms`) and zero data cost. For different Wi-Fi or 4G/5G, connect your laptop and phones via free **Tailscale** / **ZeroTier**, or turn on **Windows Mobile Hotspot**.

---

## Recommended GitHub Topics (for Google & GitHub Search)
Add these topics on your GitHub repository page (**About → ⚙ gear icon**):
```text
pc-audio, wifi-audio, wireless-speaker, multi-phone-audio, audio-streaming,
audiorelay-alternative, multimedia, wasapi-loopback, windows-app, open-source,
free-software, multi-room-audio, audio-relay, laptop-to-phone-audio
```

---

## Versioning & Publishing Updates
SoundCast follows [Semantic Versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`), tracked in [`VERSION`](VERSION) and [`CHANGELOG.md`](CHANGELOG.md).

Whenever you're ready to publish a new update (for example, `1.1.0`):
```powershell
.\scripts\release.ps1 -Version 1.1.0
```
That automatically updates `VERSION`, commits the bump, creates tag `v1.1.0`, and triggers [`.github/workflows/build-release.yml`](.github/workflows/build-release.yml) — which **builds `SoundCastStudio.exe`, attaches it to the GitHub Release Assets section, and updates the permanent `/releases/latest/download/SoundCastStudio.exe` link automatically!**

---

## Building From Source
```powershell
cd pc-server
pip install -r requirements.txt
pip install PyAudioWPatch pywebview pystray pyinstaller
powershell -ExecutionPolicy Bypass -File ..\scripts\build_windows_exe.ps1
```

### Run Automated Tests
```powershell
cd pc-server
python -m unittest discover -s tests -v
```

---

## Project Structure
| Path | Description |
|---|---|
| `VERSION` / `CHANGELOG.md` | Current app version (`1.0.0`) & update history |
| `pc-server/desktop_app.py` | Native Windows Desktop App (WebView2 + Taskbar ID + System Tray) |
| `pc-server/soundcast/` | WASAPI loopback engine, binary protocol, UDP/WS server, offline SVG QR generator, Studio UI |
| `scripts/build_windows_exe.ps1` | Reproducible single-file `SoundCastStudio.exe` build script |
| `scripts/release.ps1` | One-command version bump + tag + GitHub auto-release script |
| `installer/SoundCastSetup.iss` | Optional Inno Setup installer script (`SoundCastSetup-1.0.0.exe`) |
| `android-app/` | Optional Play Store–ready Kotlin + Jetpack Compose Android source |
| `play-store/` | Store assets, privacy policy, and publishing guides |

---

## Author & License
Created & maintained by **Prabhat Ranjan** ([@Aspirant9248](https://github.com/Aspirant9248)).  
Released under the **[MIT License](LICENSE)** — free for personal and public use forever.
