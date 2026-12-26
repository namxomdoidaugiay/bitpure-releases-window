<p align="center">
  <img src="gatefold-1.4-community-portable/branding/app-icon-1x1.png" alt="BitPure Logo" width="96" />
</p>

<h1 align="center">BitPure Audiophile Player</h1>

<p align="center">
  <strong>Trình nghe nhạc Audiophile dành cho Windows</strong> — xây dựng trên nền tảng <strong>foobar2000 v2 (x64)</strong> và giao diện <strong>Gatefold WebView2</strong>.<br />
  Tích hợp <strong>Bit Stream Hi-Res (UPnP/DLNA)</strong>, <strong>Google Drive</strong>, <strong>Phân tích âm thanh chuyên sâu</strong> và <strong>Internet Radio</strong>.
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
    <img src="https://img.shields.io/badge/⬇_TẢI_VỀ_CHO_WINDOWS-BITPURE_SETUP_v1.4.0-e07a2f?style=for-the-badge" alt="Download BitPure Setup" />
  </a>
</p>

<p align="center">
  <a href="README.md">Read in English</a> · <strong>Tiếng Việt</strong>
</p>

> **Lưu ý bản quyền:** BitPure là bản phát triển tùy biến dựa trên mã nguồn mở **Gatefold** (giấy phép **MIT** — xem tệp [`LICENSE`](LICENSE) và [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)).

---

## Tải về (Download)

Tải bản phát hành mới nhất tại trang [**Releases**](https://github.com/namxomdoidaugiay/bitpure-releases-window/releases/latest):

| Tệp tải về | Loại | Mô tả |
| :--- | :--- | :--- |
| **`BitPure-Setup-1.4.0.exe`** | Bộ cài Windows *(Khuyên dùng)* | Cài vào `%LocalAppData%\Programs\BitPure` (không cần quyền Admin). Tự tích hợp **Default Apps** (21 định dạng nhạc) và **menu chuột phải Explorer** (*Phát bằng BitPure* / *Thêm vào danh sách phát BitPure*). |
| **`BitPure-Portable-1.4.0.zip`** | Bản Portable | Giải nén vào ổ cục bộ (tránh thư mục OneDrive) rồi mở `BitPure.exe`. |

---

## Tính năng nổi bật

- **Nền tảng phát nhạc foobar2000 (đa định dạng & bit-perfect):**
  - Chơi mượt hầu hết mọi định dạng âm thanh: Hi-Res & Lossless (**FLAC, WAV, ALAC, AIFF, APE, WavPack**), **DSD / SACD** (**DSF, DFF, ISO**), **CUE sheet**, cùng các định dạng nén (**MP3, AAC, OGG, Opus, WMA**).
  - Hỗ trợ xuất âm thanh chất lượng cao (WASAPI Shared/Exclusive, ASIO) và quản lý thư viện/playlist tốc độ cao.
- **Bit Stream Hi-Res (UPnP/DLNA):**
  - Đẩy luồng âm thanh Hi-Res/Lossless trực tiếp sang Ampli/Streamer hỗ trợ DLNA (Onkyo, …).
  - Duyệt cây thư mục cục bộ đa ổ đĩa tốc độ cao ($O(1)$ RAM index).
  - Tự động proxy ảnh bìa qua `127.0.0.1:3060/api/media/art-proxy` để tránh lỗi CORS.
- **Google Drive Streaming:**
  - Duyệt cây thư mục và phát nhạc trực tiếp từ ổ ảo `H:\`.
  - Đồng bộ cột Định dạng / Thời lượng, ảnh bìa inline `32×32` và chiều cao hàng `48px` giữa Thư viện, Google Drive và Bit Stream.
- **Archive.org & Media Server Streaming:**
  - Nghe trực tiếp FLAC/WAV/DSF/MP3 từ **Archive.org**, **Live Music Archive (`etree`)**, **Musopen**, **Netlabels (CC/FLAC)**, **Đĩa than 78rpm**, **Audius**, **ccMixter**, và **Jamendo Music** (tùy chọn `client_id`), tự lọc mục khóa `403` và đệm trước qua proxy cục bộ chống lag.
  - Kết nối tới **Subsonic / Navidrome / Airsonic / Gonic / Ampache**, **Jellyfin**, **Plex Music**, hoặc **WebDAV** (Synology / QNAP / Nextcloud) với lưu & chuyển nhanh nhiều server, giao diện duyệt kiểu Google Drive, **phát tách bài `.cue`**, chọn nhiều bài *Thêm vào Danh sách phát* và nút *Quét lại*.
- **Phân tích âm thanh & Thuộc tính bài hát:**
  - Kiểm định True Peak, Clipping, Dynamic Range (DR), LUFS, cân bằng pha Stereo.
  - Biểu đồ phổ tần số (Spectrogram) với vòng lặp playhead tối ưu nhẹ GPU.
- **Internet Radio Hub:**
  - Bộ lọc đa dạng (*Việt Nam*, *Nhạc Việt*, *Lossless*, *Quốc tế*, *Thể loại*, tự lưu từ khóa) xếp theo lượt nghe nhiều nhất và đồng bộ 2 chiều với Danh sách phát.
  - Hỗ trợ **Kiểm tra link sống/chết** & **Ẩn đài lỗi** dùng chung giữa tab Radio và Danh sách phát.
- **Giao diện Fluent Glass tối ưu nhẹ GPU:**
  - Màu nền tự động trích xuất từ ảnh bìa (kèm fallback CORS proxy).
  - Lớp nền kính mờ thu nhỏ `25% × 25%` + biểu tượng sóng nhạc 3 cột tĩnh (`~0% GPU` khi nghe nhạc).

---

## Cấu trúc thư mục chính

```text
├── gatefold-1.4-community-portable/
│   ├── BitPure.exe                           # Launcher chính (quản lý foobar2000 & bridges)
│   ├── foobar2000/profile/webview-ui/default/# Mã nguồn giao diện WebView2 (nguồn duy nhất)
│   ├── hires-streamer-bridge/server.js       # Backend Node.js cổng 3060 (DLNA, Media Hub, Radio)
│   └── gdrive-bridge/                        # Cầu nối Google Drive (cổng 18765)
├── tools/
│   ├── verify-and-sync.ps1                   # Kiểm tra cú pháp JS & đồ thị ES Module
│   └── build-portable-dist.ps1               # Đóng gói bản sạch vào dist/BitPure-Portable-Clean
├── docs/
│   └── NHAT-KY-PHIEN.md                      # Nhật ký chi tiết từng phiên phát triển
└── AGENTS.md                                 # Cẩm nang kỹ thuật, quy ước & bẫy hệ thống
```

---

## Khởi chạy & Kiểm chứng

1. Mở ứng dụng bằng **`gatefold-1.4-community-portable/BitPure.exe`** (tự khởi chạy `foobar2000.exe` và các bridge nền cổng `3060` / `18765`).
2. Kiểm tra cú pháp và đồ thị import sau khi chỉnh sửa:
   ```powershell
   powershell -ExecutionPolicy Bypass -File "tools\verify-and-sync.ps1" -NoSync
   ```
3. Đóng gói bản portable sạch:
   ```powershell
   powershell -ExecutionPolicy Bypass -File "tools\build-portable-dist.ps1"
   ```

---

## Ghi nhận & Giấy phép

- Dự án gốc: **Gatefold** (phát hành theo giấy phép **MIT** — giữ nguyên tại [`LICENSE`](LICENSE)).
- Phát triển & tùy biến **BitPure**: [@namxomdoidaugiay](https://github.com/namxomdoidaugiay).
