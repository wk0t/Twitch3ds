<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Twitch 3DS — Live Twitch homebrew client for New 3DS / New 2DS" src="assets/banner-dark.svg" width="100%">
</picture>

<br/>

[![Release](https://img.shields.io/github/v/release/wk0t/Twitch3ds?style=flat-square&labelColor=0d1117&color=a855f7)](https://github.com/wk0t/Twitch3ds/releases/latest)
[![Console](https://img.shields.io/badge/console-New%203DS%20%2F%202DS-0d1117?style=flat-square&labelColor=0d1117&color=22d3ee)](#new-3ds-hardware-optimization)
[![Decoder](https://img.shields.io/badge/video-H.264%20MVD-0d1117?style=flat-square&labelColor=0d1117&color=6366f1)](#technical-architecture)
[![Audio](https://img.shields.io/badge/audio-AAC--LC%20(Helix)-0d1117?style=flat-square&labelColor=0d1117&color=34d399)](#technical-architecture)
[![License: MIT](https://img.shields.io/badge/license-MIT-0d1117?style=flat-square&labelColor=0d1117&color=22c55e)](LICENSE)

<p>
  <a href="#features">Features</a> &nbsp;&middot;&nbsp;
  <a href="#installation">Install</a> &nbsp;&middot;&nbsp;
  <a href="#controls">Controls</a> &nbsp;&middot;&nbsp;
  <a href="#signing-in-to-write-in-chat">Sign In</a> &nbsp;&middot;&nbsp;
  <a href="#technical-architecture">Architecture</a> &nbsp;&middot;&nbsp;
  <a href="#building-from-source">Build</a> &nbsp;&middot;&nbsp;
  <a href="#troubleshooting">Troubleshooting</a>
</p>

</div>

---

Native **Twitch homebrew client** for **New Nintendo 3DS / New 2DS**: browse top live streams, search channels and games, watch **live video decoded in hardware (H.264 via MVD)** with AAC audio, and interact in **live IRC chat** on the bottom touch screen.

## Features

| Feature | Details |
| :--- | :--- |
| **Browse &amp; Search** | Top live streams &amp; channel/game search via Twitch GQL API with JPEG thumbnails |
| **Hardware Video (New 3DS/2DS)** | Live `160p` / `360p` / `480p` H.264 playback decoded by the hardware **MVD** chip + fixed-point AAC audio |
| **Old 3DS / 2DS Fallback** | Automatic **audio-only** mode (Old 3DS/2DS hardware lacks the MVD video chip) |
| **Dual-Screen UI** | Widescreen video on top; touch navigation &amp; live Twitch chat on bottom |
| **Live Chat** | Instant anonymous reading; send messages after signing in with Twitch's official device flow |
| **In-App Updater** | Checks [GitHub Releases](https://github.com/wk0t/Twitch3ds/releases) at startup — press **`R`** to download and update `.3dsx` in place |

## Installation

1. Prepare a console with **Homebrew Launcher** (**Luma3DS + boot9strap** recommended).
2. Download `twitch3ds.3dsx` from the [**latest release**](https://github.com/wk0t/Twitch3ds/releases/latest) and copy it to **`sd:/3ds/`**.
3. **For audio**: ensure **`sd:/3ds/dspfirm.cdc`** exists. If missing, run [**DSP1**](https://github.com/zoogie/DSP1) once (*Dump DSP firmware*) — without it, streams play silent.
4. Enable Wi-Fi and launch **Twitch 3DS** from the Homebrew Launcher.

## Controls

| Screen | Input | Action |
| :--- | :--- | :--- |
| **List** | `D-Pad` Up / Down | Navigate streams |
| **List** | `A` | Play selected stream |
| **List** | `X` | Refresh stream list |
| **List** | `Y` | Search (on-screen keyboard) |
| **List** | `SELECT` | Sign in to Twitch account (device code) |
| **List** | `R` | Install available update |
| **Player** | `B` | Return to stream list |
| **Player** | `SELECT` | Toggle overlay (quality, buffer info) |
| **Player** | Touch **"Write"** | Send a chat message |
| **Lists** | `START` | Quit to Homebrew Launcher |

## Signing In (to write in chat)

Reading chat requires no account. To send messages, sign in using Twitch's official **device authorization** flow:

1. On the home screen, press **`SELECT`**.
2. Note the short **code** displayed on screen (e.g. `GNSLNMLF`).
3. On your phone or PC, open **`twitch.tv/activate`**, sign in (including **2FA**, handled directly by Twitch), and enter the code.
4. Twitch 3DS detects the authorization and saves your session — the **"Write"** button unlocks automatically.

> [!NOTE]
> Your password and 2FA **never** pass through the console. The app only stores a chat-scoped OAuth token (`chat:read` + `chat:edit`) in `sd:/3ds/twitch3ds/config.ini`.

<details>
<summary><strong>Manual <code>config.ini</code> reference (optional)</strong></summary>

<br/>

Path: `sd:/3ds/twitch3ds/config.ini`

```ini
username=YourTwitchName
oauth=oauth:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
quality=160p
volume=100
```

`quality` accepts `160p` (default, most reliable on weak Wi-Fi), `360p`, `480p` (requires strong Wi-Fi), or `audio_only`.

</details>

## Technical Architecture

```mermaid
flowchart LR
    NET["net_http.c\nlibcurl + mbedtls"] --> TW["twitch.c + hls.c\nGQL API & HLS Playlist"]
    TW --> DEMUX["ts_demux.c\nMPEG-TS (Core 2)"]
    DEMUX -->|H.264 AU| MVD["video_mvd.c\nHardware MVDSTD"]
    DEMUX -->|ADTS AAC| AAC["audio_aac.c\nHelix Fixed-Point"]
    MVD --> TOP["Top Screen\ncitro2d (60 fps UI)"]
    AAC -->|Master A/V clock| NDSP["ndsp Audio Ring"]
    IRC["irc.c\nIRCv3 Chat"] --> BOT["Bottom Screen\nTouch UI & Chat"]
```

| Module | Role |
| :--- | :--- |
| `source/net_http.c` | HTTPS via `libcurl` + `mbedtls` (Mozilla CA bundle embedded in `romfs`) |
| `source/twitch.c` | Unofficial GQL API (web player public `client-id`) + Usher HLS |
| `source/hls.c` | Live media playlist parser |
| `source/ts_demux.c` | MPEG-TS demuxer (dynamic PAT/PMT, PES &rarr; H.264 AU + ADTS AAC) |
| `source/video_mvd.c` | Hardware H.264 decoding (`MVDSTD`) &rarr; `citro2d` texture (New 3DS) |
| `source/audio_aac.c` | AAC-LC decoding (Helix, fixed-point ARM) &rarr; `ndsp`; master A/V clock |
| `source/player.c` | Orchestration: worker thread on New 3DS **Core 2** + audio clock sync |
| `source/irc.c` | IRC chat (IRCv3 tags, `PING`/`PONG`, reconnect) |
| `source/ui/` | `citro2d` scenes (home, search, player) |

### New 3DS Hardware Optimization

- Enables **804 MHz** CPU clock (`osSetSpeedupEnable`).
- Offloads H.264 decoding to the dedicated **MVD hardware block** (zero CPU video decode load).
- Pins the heavy pipeline (HTTP download + MPEG-TS demux + AAC decode) to the New 3DS's exclusive **Core 2**, leaving the app core dedicated to the 60 fps UI.

## Building from Source

Requires [**devkitPro**](https://devkitpro.org/wiki/Getting_Started) (`devkitARM`, `libctru`, `citro2d`/`citro3d`, and portlibs):

```bash
pacman -S 3ds-dev 3ds-curl 3ds-mbedtls 3ds-zlib 3ds-libjpeg-turbo
make
```

Outputs `twitch3ds.3dsx` at the repository root.

## Troubleshooting

<details>
<summary><strong>Common errors &amp; network error code reference</strong></summary>

<br/>

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `Network error (...)` on home screen | Wi-Fi off or network failure | Check Wi-Fi and inspect code below |
| Error mentioning `SSL` / `certificate` | **Console date/time is wrong** | Set correct date in *System Settings &rarr; Other Settings &rarr; Date and Time* |
| Mute video (picture OK, no sound) | `sd:/3ds/dspfirm.cdc` missing | Run [DSP1](https://github.com/zoogie/DSP1) once to dump DSP firmware |
| No picture, only name + `"Playing..."` | Old 3DS / 2DS (no MVD) or MVD busy | Expected on Old 3DS/2DS; retry on New 3DS/2DS |
| Freezes or cuts after a few seconds | Wi-Fi too slow for quality | Set `quality=160p` in `config.ini` |
| Stuttering / video lagging behind audio | `480p` too heavy for link / decoder | Switch to `160p` or `360p` |
| Chat loops *Connecting* / *Disconnected* | Port `6667` (IRC) blocked (e.g. mobile hotspot) | Try another Wi-Fi network |
| `"Read-only"` button in chat | Not signed in or expired token | Press **`SELECT`** on home screen to sign in |
| `"Stream ended / offline"` | Channel is not live | Pick an active live stream |
| Login: `"Code expired"` | Authorization took too long | Press **`SELECT`** again and approve faster |
| Login: `"login not found"` | Transient token validation error | Retry |
| Update: `"Update download failed"` | Connection dropped mid-download | Retry or copy `.3dsx` manually from [Releases](https://github.com/wk0t/Twitch3ds/releases) |
| Invisible text / no video on emulator | Missing system font; MVD not emulated | Use real hardware (video requires physical MVD) |

**Network error codes:**
- **`-6` / `-7`** — DNS or connection failed (check Wi-Fi)
- **`-28`** — Timeout (slow network)
- **`-35` / `-60`** — TLS / certificate rejected (almost always **wrong console date**)
- **`-403` / `-429`** — Rate-limited or refused by Twitch (retry later)

</details>

### Known Limitations

- Chat emotes render as text (no emote images).
- Live streams only (no VODs or clips).
- Old 3DS / 2DS runs in audio-only mode.
- Initial channel tune-in takes a few seconds (token + playlist + ring buffer).

## Credits & License

- **AAC decoder**: [Helix AAC](https://en.wikipedia.org/wiki/Helix_Universal_Server) (RealNetworks, RPSL) via [ESP8266Audio](https://github.com/earlephilhower/ESP8266Audio)
- **JSON**: [cJSON](https://github.com/DaveGamble/cJSON) (MIT)
- **CA bundle**: Mozilla extract via [curl.se](https://curl.se/docs/caextract.html)
- **Toolchain**: [devkitPro](https://devkitpro.org) (`libctru`, `citro2d`, portlibs)
- **Changelog**: see [`CHANGELOG.md`](CHANGELOG.md)

Licensed under [MIT](LICENSE). Not affiliated with Twitch / Amazon or Nintendo.
