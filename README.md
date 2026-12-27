<p align="center">
  <img src="assets/app-icon-1x1.png" alt="BitPure Logo" width="96" />
</p>

<h1 align="center">BitPure Audiophile Player</h1>

<p align="center">
  <strong>An Audiophile desktop music player for Windows</strong> — built on <strong>foobar2000 v2 (x64)</strong> and the <strong>Gatefold WebView2</strong> interface.<br />
  Featuring <strong>Bit Stream Hi-Res (UPnP/DLNA)</strong>, <strong>Media Server</strong>, <strong>Google Drive</strong> &amp; <strong>Archive.org</strong> streaming, <strong>real-time Audio Analysis</strong>, and <strong>Internet Radio</strong>.
</p>

<p align="center">
  <a href="https://github.com/namxomdoidaugiay/bitpure-releases-window/releases/latest">
    <img src="https://img.shields.io/badge/release-v1.4.0-e07a2f?style=flat-square" alt="Release v1.4.0" />
  </a>
  <a href="https://github.com/namxomdoidaugiay/bitpure-releases-window/releases">
    <img src="https://img.shields.io/github/downloads/namxomdoidaugiay/bitpure-releases-window/total?style=flat-square&color=7c3aed" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square" alt="Windows 10 | 11" />
  <img src="https://img.shields.io/badge/languages-EN%20%7C%20VI%20%7C%20RU%20%7C%20DE%20%7C%20ES%20%7C%20ZH-4c8bf5?style=flat-square" alt="6 Languages" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-Proprietary_%2B_MIT-555555?style=flat-square" alt="License" />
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

<p align="center">
  <img src="assets/screenshots/09-turntable-studio.jpg" alt="BitPure Turntable Studio & Dual VU" width="100%" />
</p>

---

## Screenshots

| Photorealistic Turntable & Dual VU | Studer Reel-to-Reel & Spectrum |
| :---: | :---: |
| ![Turntable Studio](assets/screenshots/09-turntable-studio.jpg) | ![Studer Reel-to-Reel](assets/screenshots/10-reel-studer.jpg) |
| **Playlist & Revox Reel-to-Reel** | **Now Playing (Audio Analysis & Spectrogram)** |
| ![Revox Reel-to-Reel](assets/screenshots/11-playlist-reel-revox.jpg) | ![Now Playing](assets/screenshots/01-now-playing.jpg) |
| **Playlist & Audio Analysis** | **Library Albums** |
| ![Playlist & Audio Analysis](assets/screenshots/02-playlist.jpg) | ![Library Albums](assets/screenshots/03-library-albums.jpg) |
| **Google Drive Streaming** | **Bit Stream Hi-Res (UPnP/DLNA)** |
| ![Google Drive Streaming](assets/screenshots/04-google-drive.jpg) | ![Bit Stream Hi-Res](assets/screenshots/05-bitstream-hires.jpg) |
| **Internet Radio Hub (Lossless / FLAC)** | **Archive.org Lossless Streaming & Collections** |
| ![Internet Radio Hub](assets/screenshots/06-radio-lossless.jpg) | ![Archive.org Streaming](assets/screenshots/07-archive-org.jpg) |
| **Media Server (Subsonic / Jellyfin / Plex / WebDAV)** | |
| ![Media Server](assets/screenshots/08-media-server.jpg) | |

---

## Download

Get the latest official release from the [**Releases**](https://github.com/namxomdoidaugiay/bitpure-releases-window/releases/latest) page:

| File | Type | Description |
| :--- | :--- | :--- |
| **`BitPure-Setup-1.4.0.exe`** | Windows Installer *(Recommended)* | Installs to `%LocalAppData%\Programs\BitPure` (no admin required). Registers **Default Apps** (21 audio formats) and **Explorer context menus** (*Play with BitPure* / *Enqueue in BitPure*), with clean removal on uninstall. |
| **`BitPure-Portable-1.4.0.zip`** | Portable Archive | Extract to a local drive (avoid OneDrive folders) and run `BitPure.exe`. |

> **SmartScreen Note:** BitPure is not commercially code-signed yet, so Windows Defender SmartScreen may show *"Windows protected your PC"* on first launch. If downloaded from this official GitHub Releases page, click **More info → Run anyway**. Upgrading over an older version automatically closes running BitPure processes before replacing files.

<details>
<summary><strong>SHA-256 Checksums (v1.4.0)</strong></summary>

- `BitPure-Setup-1.4.0.exe`: `FD6E74CB1221FF95037A36ED24E7F172AE250713038F3F186C2EECBCA641B23E`
- `BitPure-Portable-1.4.0.zip`: `AADBE3F472C77434978297A8B2CC1585F01619D560197839D25A7C7F4E3751CB`

</details>

---

## Key Features

- **Photorealistic Turntable & Studio Reel-to-Reel Decks:**
  - Articulated physical **Turntable** (`Đĩa than`) with smooth `750ms` tonearm swing and spinning platter/label, plus **3 Studio Reel-to-Reel Decks** (**Revox**, **Pioneer**, **Studer**) with live dual-needle VU meters synced to the main VU engine.
  - Quick **FPS selector** (`30 FPS / 60 FPS / Display`) synced across Now Playing, Track Info, and Settings for low GPU usage.
- **foobar2000 Playback Engine (multi-format & bit-perfect):**
  - Plays virtually all audio formats: Hi-Res & Lossless (**FLAC, WAV, ALAC, AIFF, APE, WavPack**), **DSD / SACD** (**DSF, DFF, ISO**), **CUE sheets**, and lossy formats (**MP3, AAC, OGG, Opus, WMA**).
  - High-precision output support (WASAPI Shared/Exclusive, ASIO) with fast library and playlist management.
- **Bit Stream Hi-Res (UPnP/DLNA):**
  - Stream Hi-Res/Lossless audio directly to DLNA-compatible amplifiers and streamers (e.g., Onkyo).
  - Fast multi-drive local folder browsing ($O(1)$ RAM hierarchy index).
  - Built-in artwork proxy to prevent CORS issues.
- **Archive.org Streaming & Collections:**
  - Search and stream free Lossless/FLAC/WAV/DSD/MP3 audio directly from Internet Archive, **Live Music Archive (`etree`)**, **Musopen** (Classical FLAC), **Netlabels (CC/FLAC)**, **78rpm Vinyl**, **Audius**, **ccMixter**, or optional **Jamendo Music** (`client_id`), or paste any `archive.org/details/<id>` URL.
  - Dynamic format selector, pagination (*Load more*), automatic `403` restriction filtering, local pre-buffering proxy to eliminate UI freezes, original **Artwork & Scans** gallery, and one-click **Bit Stream**.
- **Media Server Streaming (Subsonic / Navidrome / Jellyfin / Plex / WebDAV):**
  - Connect to home **Subsonic, Navidrome, Airsonic, Gonic, Ampache**, **Jellyfin**, **Plex Music**, or **WebDAV** (Synology / QNAP / Nextcloud) servers with saved multi-server quick switching and a **Rescan** button.
  - Google Drive-style **WebDAV** folder browser (Grid / List / 2-column Tree + breadcrumb), **`.cue` sheet splitting**, Basic Auth + Range/seek, multi-select *Add to Playlist*, and anti-lag pre-buffering proxy.
- **Google Drive Streaming:**
  - Browse folders and stream music directly from a mounted Google Drive virtual disk.
  - Redesigned 2-column folder browser with a draggable column resizer (`170–480px`), `32×32` inline cover thumbnails, and unified `48px` row height across Library, Google Drive, and Bit Stream.
- **Audio Analysis & Track Inspector:**
  - Real-time True Peak, Clipping, Dynamic Range (DR), LUFS, and Stereo Phase inspection.
  - Spectrogram view with a throttled, GPU-friendly playhead loop.
- **Internet Radio Hub:**
  - Curated & searchable filters ranked by popularity with two-way Playlist sync.
  - Built-in **Link Health Check** and **Hide Dead Stations** shared between the Radio tab and Playlist view.
- **Lightweight Fluent Glass UI (~0% GPU) & 6 Languages:**
  - Full UI support for **English**, **Vietnamese**, **Russian**, **German**, **Spanish**, and **Chinese** (`Auto` detection falls back to `EN`).

---

## Feedback & Support

BitPure is **100% free** and **ad-free**. Suggestions, bug reports, and feature ideas are always welcome:

- **GitHub Issues:** [Report a bug or suggest a feature](https://github.com/namxomdoidaugiay/bitpure-releases-window/issues)
- **Telegram:** [`@nam2904`](https://t.me/nam2904)
- **Email:** `namxomdoidaugiay@gmail.com`
- **Zalo (Vietnam):** `0916290490` ([Chat on Zalo](https://zalo.me/0916290490))

### Buy the author a coffee (optional)

If BitPure brings you a better listening experience and you'd like to support ongoing development:

<p align="center">
  <a href="https://paypal.me/TranCongNamNam">
    <img src="https://img.shields.io/badge/☕_BUY_ME_A_COFFEE-PAYPAL.ME-0070ba?style=for-the-badge&logo=paypal&logoColor=white" alt="Support via PayPal" />
  </a>
</p>

<p align="center">
  <sub><strong>International:</strong> <a href="https://paypal.me/TranCongNamNam">paypal.me/TranCongNamNam</a> · <strong>Vietnam:</strong> Scan the TPBank QR below (VietQR / Napas 247).</sub>
</p>

<p align="center">
  <img src="assets/qr-donate.jpg" alt="TPBank VietQR Donate" width="220" />
</p>

---

## License & Notice

This repository hosts **official binary releases only**.

- The original **Gatefold** base UI is licensed under the **MIT License** (see [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)).
- All original **BitPure** extensions (Bit Stream Hi-Res/DLNA bridge, Google Drive streaming bridge, Internet Radio Hub, custom UI enhancements, 6-language localization, launcher, and Windows installer) are **© 2026 @namxomdoidaugiay — All Rights Reserved**. Source code is maintained privately and may not be copied, modified, or redistributed without prior written permission.

BitPure is provided free of charge for personal use and is not affiliated with foobar2000, Microsoft, or Google.
