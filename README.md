<p align="center">
  <img src="assets/brand/fdm/app-icon.png" width="120" alt="Filicon Download Manager (FDM)">
</p>

<h1 align="center">Filicon Download Manager (FDM)</h1>

<p align="center">
  <b>Fast downloads in a small, flat window.</b><br>
  A free download manager for Windows, macOS and Linux.
</p>

<p align="center">
  <a href="https://github.com/TariqMehmood1004/Filicon-Download-Manager-FDM-Releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/TariqMehmood1004/Filicon-Download-Manager-FDM-Releases?style=flat-square&color=0a6b57"></a>
  <a href="https://github.com/TariqMehmood1004/Filicon-Download-Manager-FDM-Releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/TariqMehmood1004/Filicon-Download-Manager-FDM-Releases/total?style=flat-square&color=0a6b57"></a>
  <a href="LICENSE"><img alt="MPL 2.0 license" src="https://img.shields.io/badge/license-MPL--2.0-2ecc71?style=flat-square"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/Windows%20·%20macOS%20·%20Linux-555?style=flat-square">
</p>

<p align="center">
  <a href="#-download"><b>⬇&nbsp;Download</b></a> ·
  <a href="docs/guide/installation.md">Install&nbsp;guide</a> ·
  <a href="docs/guide/browser-extension.md">Browser&nbsp;extension</a> ·
  <a href="docs/RELEASE_NOTES.md">What's&nbsp;new</a> ·
  <a href="https://github.com/TariqMehmood1004/Filicon-Download-Manager-FDM-Releases/issues">Report&nbsp;a&nbsp;problem</a>
</p>

<p align="center">
  <img src="docs/media/demo.gif" width="860" alt="FDM at work: the download list, a download's 16 connections, the dark theme and the settings">
</p>

---

FDM splits every download into up to **32 parallel connections**, keeps them all busy until
the last byte, and survives crashes, sleep and pulled cables. Click a link in your browser and
FDM takes over; hover a video and grab it as **MP4 in the quality you want — or just the MP3**.
All of it in a compact, flat interface that fits small laptop screens and large monitors, in light and dark.

Free, no ads, no accounts, no telemetry.

## ✨ Why FDM

| | |
|---|---|
| ⚡ **Up to 15× faster** | On servers that throttle each connection, FDM's multi-connection engine is up to 15× faster than a normal browser download ([benchmarks](#-benchmarks)). |
| 🔁 **Never start over** | Pause, close the laptop, lose power — FDM resumes exactly where it stopped and checks that the file on the server hasn't changed. |
| 🌐 **Lives in your browser** | Chrome, Edge, Brave, Opera, Vivaldi and Firefox. Downloads jump into FDM in about a quarter of a second. A **Download** button sits in the top-right corner of videos, pictures and audio players. |
| 🎬 **Video & music** | YouTube and [1,800+ sites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md): MP4 up to 8K/HDR or MP3 only, with subtitles and chapters. |
| 🧲 **Every protocol** | HTTP(S), FTP/FTPS, HLS and DASH streams, BitTorrent and magnet links. |
| 🗂 **Organised** | Categories, queues with schedules and speed limits, "shut down when done", batch downloads, clipboard monitor. |
| 🌍 **Your language** | English, Bengali (বাংলা), Czech, German, Greek, Spanish, French, Armenian (Հայերեն), Italian, Indonesian, Japanese, Polish, Brazilian Portuguese, Russian, Turkish, Vietnamese, Simplified and Traditional Chinese, Arabic and Persian. FDM follows your system's language, or pick one in Settings. |
| 🎨 **Flat and compact** | A Windows 11 look without borders or gradients, light & dark themes, download windows of a single row, and room for more downloads on every screen size. Fast with thousands of them. |

<p align="center">
  <img src="docs/screenshots/details-window.png" width="820" alt="FDM download details: 16 live connections, file map and speed graph">
</p>

## ⬇ Download

Grab the file for your system from the **[releases](https://github.com/TariqMehmood1004/Filicon-Download-Manager-FDM-Releases/releases/latest)**:

| System | File |
|---|---|
| **Windows** 10 / 11 | `FDM_<version>_x64-setup.exe` — recommended, no admin rights needed<br>`…_x64_en-US.msi` for all users · `…-windows-x64-portable.zip` for USB sticks |
| **macOS** 11+ Apple Silicon | `FDM_<version>_aarch64.dmg` |
| **macOS** 11+ Intel | `FDM_<version>_x64.dmg` |
| **Ubuntu / Debian / Mint** | `FDM_<version>_amd64.deb` |
| **Fedora / openSUSE** | `FDM-<version>-1.x86_64.rpm` |
| **Any Linux** | `FDM_<version>_amd64.AppImage` |

> **First start:** the installers are not code-signed (certificates cost money).
> Windows: *More info → Run anyway*. macOS: run `xattr -dr com.apple.quarantine "/Applications/Filicon Download Manager (FDM).app"`
> once (or *System Settings → Privacy & Security → Open Anyway*).
> Step-by-step for every system: **[Installation guide](docs/guide/installation.md)**.

## 🌐 Browser extension (1 minute)

The extension hands downloads and videos from the browser to FDM. To add it to Chrome,
Edge, Brave, Opera or Vivaldi:

1. Get the extension folder: download `filicon-chromium.zip` from the
   [latest release](https://github.com/TariqMehmood1004/Filicon-Download-Manager-FDM-Releases/releases/latest) and unzip it.
2. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and pick that folder.
3. Pin the FDM icon and click it: it says **Connected** while the app is running.

FDM shows these steps too, with the folder ready to copy: **Settings → Browser integration**. The
extension isn't in the browser stores yet.

Firefox, troubleshooting and privacy details: **[Browser extension guide](docs/guide/browser-extension.md)**.

## 📸 Screenshots

| | |
|---|---|
| ![FDM's main window, light theme](docs/screenshots/main-light.png) | ![FDM's main window, dark theme](docs/screenshots/main-dark.png) |
| **Light** — the list and the connections of one download | **Dark** — the same window, easy on the eyes |
| ![Scheduler](docs/screenshots/scheduler.png) | ![Browser integration](docs/screenshots/settings-browser-integration.png) |
| **Queues & scheduler** — download at night, then sleep | **Browser integration** — add the extension in four steps |

A download has a window of a single row. The arrow unfolds the rest:

| | |
|---|---|
| ![Download File window](docs/screenshots/download-file-dialog.png) | **Click a link** — FDM asks before it downloads |
| ![Downloading](docs/screenshots/progress-window.png) | **Downloading** — progress, speed and time left |
| ![Download complete](docs/screenshots/complete-dialog.png) | **Done** — open the file or its folder |
| ![Video: MP4 or audio](docs/screenshots/video-dialog.png) | **Grab a video** — the quality you want, only the audio, or just a part |

The pictures show FDM with sample downloads.

## 📊 Benchmarks

Same files, same machine, every result verified by SHA-256
([method & full results](docs/benchmarks.md)). They are earlier measurements of the
same download engine and have not been repeated for this version:

| Scenario | curl (1 connection) | aria2c | **FDM** |
|---|---|---|---|
| 1 GiB from a server that throttles each connection | 4.0 MiB/s | 61.0 MiB/s | **60.9 MiB/s** |
| 2 GiB, no network limit | 672 MiB/s | 324 MiB/s | **1029 MiB/s** |
| Server allows only 4 connections | 2.0 MiB/s | 8.0 MiB/s | **8.0 MiB/s** (max) |
| Server that randomly drops connections | — | ✘ gave up | **37.7 MiB/s** ✔ |
| Real internet, ≈ 200 Mbit/s line | 25.9 MiB/s | 25.2 MiB/s | **25.1 MiB/s** (line speed) |

## 🧠 How it works

* **Dynamic segmentation.** When a connection finishes its part, it takes over half of the
  largest part still remaining — so every connection stays busy until the very end and the
  slow tail gets split down instead of waiting on one slow socket.
* **Server-aware.** FDM notices when a server refuses extra connections, settles on what it
  allows and remembers it per host.
* **Straight to disk.** Data is written directly into the final file (sparse on NTFS,
  pre-allocated on Linux) — no slow "assembling" step at the end.
* **Crash-safe.** Progress is checkpointed only after data is flushed to disk; on resume FDM
  validates size, ETag and Last-Modified with `If-Range`.
* **Rust + Tauri.** A Rust engine (tokio, rustls), a React UI in a native Tauri 2 shell — small,
  fast and memory-friendly.

## ❓ FAQ

<details><summary><b>Is it really free?</b></summary>

Yes. No ads, no trial, no account, no telemetry. The extension talks only to
the app on your own computer.
</details>

<details><summary><b>Windows / macOS says the app is unsafe.</b></summary>

The installers aren't signed with a paid certificate. Every release is built by GitHub Actions, with
`SHA256SUMS.txt` to verify your file.
</details>

<details><summary><b>Can I use it together with IDM or another download manager?</b></summary>

Yes, but disable their browser extension — two extensions fighting over the same download
means neither works reliably.
</details>

<details><summary><b>Which sites can it download video from?</b></summary>

Every site supported by [yt-dlp](https://github.com/yt-dlp/yt-dlp), which FDM installs and
keeps up to date for you (together with ffmpeg). Please download only content you have the
right to download.
</details>

<details><summary><b>Does it work on Linux Flatpak/Snap browsers?</b></summary>

Flatpak browsers can't talk to desktop apps (a sandbox limitation). Use the deb/rpm version of
your browser for full integration.
</details>

## 🤝 Problems and ideas

Something doesn't work, or something is missing? [Open an issue](https://github.com/TariqMehmood1004/Filicon-Download-Manager-FDM-Releases/issues/new/choose).
If FDM saves you time, **a ⭐ on this repo helps more people find it.**

## 💚 Support FDM

FDM is free and has no ads. Need a custom version, a feature sooner, or help for your team? The
maintainer takes on paid work: see [SUPPORT.md](SUPPORT.md).

## 📄 License

FDM comes under the [Mozilla Public License 2.0](LICENSE); see [NOTICE](NOTICE). Bundled and downloaded components
keep their own licenses, listed in [THIRD_PARTY.md](THIRD_PARTY.md). The name Filicon and the logo aren't covered
by the license: see [TRADEMARKS.md](TRADEMARKS.md). Questions about the license or the source code:
[open an issue](https://github.com/TariqMehmood1004/Filicon-Download-Manager-FDM-Releases/issues/new/choose).

This repository has the releases of FDM and its guides.

<sub>FDM is an independent project. It is not affiliated with, endorsed by or derived from
Internet Download Manager or Tonec Inc.; all names are trademarks of their respective owners.</sub>
