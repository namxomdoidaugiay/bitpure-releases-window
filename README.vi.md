<p align="center">
  <img src="assets/app-icon-1x1.png" alt="BitPure Logo" width="96" />
</p>

<h1 align="center">BitPure Audiophile Player</h1>

<p align="center">
  <strong>Trình nghe nhạc Audiophile dành cho Windows</strong> — xây dựng trên nền tảng <strong>foobar2000 v2 (x64)</strong> và giao diện <strong>Gatefold WebView2</strong>.<br />
  Tích hợp <strong>Bit Stream Hi-Res (UPnP/DLNA)</strong>, <strong>Media Server</strong>, <strong>Google Drive</strong>, <strong>Archive.org</strong>, <strong>Phân tích âm thanh chuyên sâu</strong> và <strong>Internet Radio</strong>.
</p>

<p align="center">
  <a href="https://github.com/namxomdoidaugiay/bitpure-releases-window/releases/latest">
    <img src="https://img.shields.io/badge/release-v1.2.1-e07a2f?style=flat-square" alt="Release v1.2.1" />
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
    <img src="https://img.shields.io/badge/⬇_TẢI_VỀ_CHO_WINDOWS-BITPURE_SETUP_v1.2.1-e07a2f?style=for-the-badge" alt="Download BitPure Setup" />
  </a>
</p>

<p align="center">
  <a href="README.md">Read in English</a> · <strong>Tiếng Việt</strong>
</p>

<p align="center">
  <img src="assets/screenshots/01-now-playing.jpg" alt="BitPure Now Playing & Phân tích âm thanh" width="100%" />
</p>

---

## Hình ảnh giao diện

| Danh sách phát & Phân tích âm thanh | Thư viện Album |
| :---: | :---: |
| ![Danh sách phát](assets/screenshots/02-playlist.jpg) | ![Thư viện Album](assets/screenshots/03-library-albums.jpg) |
| **Phát nhạc từ Google Drive** | **Bit Stream Hi-Res (UPnP/DLNA)** |
| ![Google Drive](assets/screenshots/04-google-drive.jpg) | ![Bit Stream Hi-Res](assets/screenshots/05-bitstream-hires.jpg) |
| **Internet Radio Hub (Lossless / FLAC)** | **Now Playing (Phân tích âm thanh & Spectrogram)** |
| ![Internet Radio Hub](assets/screenshots/06-radio-lossless.jpg) | ![Now Playing](assets/screenshots/01-now-playing.jpg) |
| **Stream Lossless & Bộ sưu tập Archive.org** | **Media Server (Subsonic / Navidrome / Jellyfin)** |
| ![Archive.org Streaming](assets/screenshots/07-archive-org.jpg) | ![Media Server](assets/screenshots/08-media-server.jpg) |

---

## Tải về

Tải bản phát hành chính thức mới nhất tại trang [**Releases**](https://github.com/namxomdoidaugiay/bitpure-releases-window/releases/latest):

| Tệp tải về | Loại | Mô tả |
| :--- | :--- | :--- |
| **`BitPure-Setup-1.2.1.exe`** | Bộ cài Windows *(Khuyên dùng)* | Cài vào `%LocalAppData%\Programs\BitPure` (không cần quyền Admin). Tự tích hợp **Default Apps** (21 định dạng nhạc) và **menu chuột phải Explorer** (*Phát bằng BitPure* / *Thêm vào danh sách phát BitPure*). |
| **`BitPure-Portable-1.2.1.zip`** | Bản Portable | Giải nén vào ổ cục bộ (tránh thư mục OneDrive) rồi mở `BitPure.exe`. |

> **Lưu ý SmartScreen:** Bộ cài chưa có chữ ký số thương mại nên Windows có thể hiện cảnh báo *"Windows bảo vệ máy tính của bạn"* khi mở lần đầu. Nếu bạn tải trực tiếp từ trang GitHub Releases chính chủ này, hãy nhấn **Thông tin thêm → Chạy dù thế nào đi nữa**. Khi cài đè lên bản cũ, bộ cài sẽ tự động đóng sạch các tiến trình BitPure đang chạy.

<details>
<summary><strong>Mã kiểm tra SHA-256 (v1.2.1)</strong></summary>

- `BitPure-Setup-1.2.1.exe`: `7E85F25B423CE323008FEB38B5E9729812C4CC543ABA02FFD525176C78D72CB0`
- `BitPure-Portable-1.2.1.zip`: `0167926F7D4D5E71E6FB60F9D89C6333CD6044F5ADB12517615313ED0224F8A9`

</details>

---

## Tính năng nổi bật

- **Nền tảng phát nhạc foobar2000 (đa định dạng & bit-perfect):** FLAC, WAV, ALAC, AIFF, APE, WavPack, DSD/SACD (DSF, DFF, ISO), CUE sheet, MP3, AAC, OGG, Opus, WMA; hỗ trợ WASAPI Shared/Exclusive & ASIO.
- **Bit Stream Hi-Res (UPnP/DLNA):** Đẩy nhạc trực tiếp sang Ampli/Streamer DLNA (Onkyo, …), duyệt thư mục đa ổ đĩa siêu nhanh và tự proxy ảnh bìa.
- **Archive.org Streaming & Bộ sưu tập cá nhân:** Tìm kiếm và nghe trực tiếp Lossless/FLAC/WAV/DSD/MP3 miễn phí từ Internet Archive, **Live Music Archive (`etree`)**, **Musopen** (Cổ điển FLAC), tùy chọn **Jamendo Music** (`client_id`) hoặc dán thẳng link `archive.org/details/<id>`, chọn định dạng động khi nghe & tải, tải ảnh bìa/booklet scan gốc, tự tạo bộ sưu tập/lọc từ khóa và bấm **Bit Stream** thẳng sang Ampli/DAC.
- **Media Server (Subsonic / Navidrome / Jellyfin):** Kết nối trực tiếp vào máy chủ nhạc tại nhà (**Subsonic, Navidrome, Airsonic, Gonic, Ampache**, **Jellyfin**) qua mạng với đầy đủ ảnh bìa, Thông tin bài hát, phát ngay (Play-First) và giữ nguyên thông tin khi chuyển **Bit Stream**.
- **Google Drive & Duyệt 2 cột đồng nhất:** Duyệt thư mục và phát nhạc trực tiếp từ ổ ảo Google Drive; giao diện 2 cột có thanh kéo đổi độ rộng (`170–480px`), ảnh bìa inline `32×32` và chiều cao hàng **`48px`** đồng bộ giữa Thư viện, Google Drive và Bit Stream.
- **Phân tích âm thanh & Thuộc tính bài hát:** True Peak, Clipping, DR, LUFS, Stereo Phase, Spectrogram tối ưu nhẹ GPU.
- **Internet Radio Hub:** Bộ lọc xếp theo lượt nghe, kiểm tra link sống/chết, ẩn đài lỗi và đồng bộ 2 chiều với Danh sách phát.
- **Giao diện Fluent Glass nhẹ GPU (`~0% GPU` khi nghe nhạc)** & hỗ trợ đầy đủ **6 ngôn ngữ** (EN / VI / RU / DE / ES / ZH).

---

## Góp ý & Mời cà phê

BitPure hoàn toàn **MIỄN PHÍ** và **không quảng cáo**. Mọi góp ý, báo lỗi hoặc đề xuất tính năng đều rất được hoan nghênh:

- **GitHub Issues:** [Gửi góp ý / báo lỗi công khai](https://github.com/namxomdoidaugiay/bitpure-releases-window/issues)
- **Telegram:** [`@nam2904`](https://t.me/nam2904)
- **Email:** `namxomdoidaugiay@gmail.com`
- **Zalo:** `0916290490` ([Nhắn tin Zalo](https://zalo.me/0916290490))

### Mời tác giả ly cà phê (tùy tâm)

Nếu bạn yêu thích BitPure và muốn tiếp sức cho tác giả duy trì, cập nhật thêm tính năng mới:

<p align="center">
  <a href="https://paypal.me/TranCongNamNam">
    <img src="https://img.shields.io/badge/☕_MỜI_TÁC_GIẢ_CÀ_PHÊ-PAYPAL.ME-0070ba?style=for-the-badge&logo=paypal&logoColor=white" alt="Ủng hộ qua PayPal" />
  </a>
</p>

<p align="center">
  <sub><strong>Quốc tế:</strong> <a href="https://paypal.me/TranCongNamNam">paypal.me/TranCongNamNam</a> · <strong>Việt Nam:</strong> Quét mã TPBank bên dưới (VietQR / Napas 247).</sub>
</p>

<p align="center">
  <img src="assets/qr-donate.jpg" alt="Mã QR TPBank ủng hộ" width="220" />
</p>

---

## Bản quyền & Lưu ý

Kho lưu trữ này chỉ cung cấp **bản cài đặt chính thức** (không công khai mã nguồn).

- Phần giao diện nền gốc **Gatefold** tuân theo giấy phép **MIT** (xem [`LICENSE`](LICENSE) và [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)).
- Toàn bộ tính năng mở rộng do **BitPure** phát triển (Bit Stream DLNA, cầu nối Google Drive, Radio Hub, tối ưu giao diện, bộ 6 ngôn ngữ, Launcher và trình cài đặt Windows) thuộc bản quyền **© 2026 @namxomdoidaugiay — All Rights Reserved**. Không được sao chép, chỉnh sửa hoặc phân phối lại khi chưa có sự cho phép bằng văn bản.
