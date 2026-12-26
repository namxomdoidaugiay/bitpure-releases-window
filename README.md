<p align="center">
  <img src="gatefold-1.4-community-portable/branding/app-icon-1x1.png" alt="BitPure Logo" width="96" />
</p>

<h1 align="center">BitPure Audiophile Player</h1>

<p align="center">
  <strong>An Audiophile desktop music player for Windows</strong> — built on <strong>foobar2000 v2 (x64)</strong> and the <strong>Gatefold WebView2</strong> interface.<br />
  Featuring <strong>Bit Stream Hi-Res (UPnP/DLNA)</strong>, <strong>Google Drive</strong> streaming, <strong>real-time Audio Analysis</strong>, and <strong>Internet Radio</strong>.
</p>

<p align="center">
  <a href="https://github.com/namxomdoidaugiay/bitpure-releases-window/releases/latest">
    <img src="https://img.shields.io/badge/release-v1.4.0-e07a2f?style=flat-square" alt="Release v1.4.0" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square" alt="Windows 10 | 11" />
  <img src="https://img.shields.io/badge/languages-EN%20%7C%20VI%20%7C%20RU%20%7C%20DE%20%7C%20ES%20%7C%20ZH-4c8bf5?style=flat-square" alt="6 Languages" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-555555?style=flat-square" alt="MIT License" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/namxomdoidaugiay/bitpure-releases-window/releases/latest">
    <img src="https://img.shields.io/badge/⬇_DOWNLOAD_FOR_WINDOWS-BITPURE_SETUP_v1.4.0-e07a2f?style=for-the-badge" alt="Download BitPure Setup" />
  </a>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.vi.md">Tiếng Việt</a>
</p>

> **License & Attribution:** BitPure is a customized build based on the open-source **Gatefold** project (**MIT License** — see [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)).

---

## Download

Get the latest release from the [**Releases**](https://github.com/namxomdoidaugiay/bitpure-releases-window/releases/latest) page:

| File | Type | Description |
| :--- | :--- | :--- |
| **`BitPure-Setup-1.4.0.exe`** | Windows Installer *(Recommended)* | Installs to `%LocalAppData%\Programs\BitPure` (no admin required). Registers **Default Apps** (21 audio formats) and **Explorer context menus** (*Play with BitPure* / *Enqueue in BitPure*), with clean removal on uninstall. |
| **`BitPure-Portable-1.4.0.zip`** | Portable Archive | Extract to a local drive (avoid OneDrive folders) and run `BitPure.exe`. |

---

## Key Features

- **foobar2000 Playback Engine (multi-format & bit-perfect):**
  - Plays virtually all audio formats: Hi-Res & Lossless (**FLAC, WAV, ALAC, AIFF, APE, WavPack**), **DSD / SACD** (**DSF, DFF, ISO**), **CUE sheets**, and lossy formats (**MP3, AAC, OGG, Opus, WMA**).
  - High-precision output support (WASAPI Shared/Exclusive, ASIO) with fast library and playlist management.
- **Bit Stream Hi-Res (UPnP/DLNA):**
  - Stream Hi-Res/Lossless audio directly to DLNA-compatible amplifiers and streamers (e.g., Onkyo).
  - Fast multi-drive local folder browsing ($O(1)$ RAM hierarchy index).
  - Built-in artwork proxy at `127.0.0.1:3060/api/media/art-proxy` to prevent CORS issues.
- **Google Drive Streaming:**
  - Browse folders and stream music directly from a mounted Google Drive virtual disk (`H:\`).
  - Unified Format / Duration columns, `32×32` inline cover thumbnails, and `48px` row spacing across Library, Google Drive, and Bit Stream.
- **Archive.org & Media Server Streaming:**
  - Stream FLAC/WAV/DSF/MP3 directly from **Archive.org**, **Live Music Archive (`etree`)**, **Musopen**, **Netlabels (CC/FLAC)**, **78rpm**, **Audius**, **ccMixter**, and optional **Jamendo Music** (`client_id`) with automatic `403` filtering and local pre-buffering proxy.
  - Connect to **Subsonic / Navidrome / Airsonic / Gonic / Ampache**, **Jellyfin**, **Plex Music**, or **WebDAV** (Synology / QNAP / Nextcloud) with saved multi-server switching, Google Drive-style folder browser, **CUE sheet splitting**, multi-select *Add to Playlist*, and one-click *Rescan*.
- **Audio Analysis & Track Inspector:**
  - Real-time True Peak, Clipping, Dynamic Range (DR), LUFS, and Stereo Phase inspection.
  - Spectrogram view with a throttled, GPU-friendly playhead loop.
- **Internet Radio Hub:**
  - Curated & searchable filters ranked by popularity with two-way Playlist sync.
  - Built-in **Link Health Check** and **Hide Dead Stations** shared between the Radio tab and Playlist view.
- **Lightweight Fluent Glass UI (~0% GPU):**
  - Adaptive color palette extracted from album art (with CORS proxy fallback).
  - Downscaled `25% × 25%` blurred backdrop and static 3-bar equalizer (`~0% GPU` during playback).
- **6 Languages:**
  - Full UI support for **English**, **Vietnamese**, **Russian**, **German**, **Spanish**, and **Chinese** (`Auto` detection falls back to `EN`).

---

## Repository Structure

```text
├── gatefold-1.4-community-portable/
│   ├── BitPure.exe                           # Main launcher (manages foobar2000 & bridges)
│   ├── foobar2000/profile/webview-ui/default/# WebView2 UI source (single source of truth)
│   ├── hires-streamer-bridge/server.js       # Node.js backend on port 3060 (DLNA, Media Hub, Radio)
│   └── gdrive-bridge/                        # Google Drive bridge (port 18765)
├── installer/
│   └── bitpure.iss                           # Inno Setup 6 installer script
├── tools/
│   ├── verify-and-sync.ps1                   # JS syntax & ES module import checker
│   ├── build-portable-dist.ps1               # Clean portable packager -> dist/BitPure-Portable-Clean
│   └── BitPure-Windows-Integration.ps1       # Default Apps & Explorer right-click registration
├── docs/
│   └── NHAT-KY-PHIEN.md                      # Development session log
└── AGENTS.md                                 # Technical handbook & known pitfalls
```

---

## Run & Verify

1. Launch via **`gatefold-1.4-community-portable/BitPure.exe`** (automatically starts `foobar2000.exe` and the background bridges on ports `3060` / `18765`).
2. Verify JavaScript syntax and import graph after edits:
   ```powershell
   powershell -ExecutionPolicy Bypass -File "tools\verify-and-sync.ps1" -NoSync
   ```
3. Build a clean portable package:
   ```powershell
   powershell -ExecutionPolicy Bypass -File "tools\build-portable-dist.ps1"
   ```

---

## Credits & License

- Original project: **Gatefold** (**MIT License** — preserved in [`LICENSE`](LICENSE)).
- **BitPure** development & customization: [@namxomdoidaugiay](https://github.com/namxomdoidaugiay).
