# 🎬 V-Encode - Automated Video Processor

[![Status](https://img.shields.io/badge/Status-Stable-green?style=for-the-badge)](https://github.com/Mindsetmot/Automated-Video-Processor)
[![Engine](https://img.shields.io/badge/Engine-FFmpeg-green?style=for-the-badge)](https://ffmpeg.org/)
[![Platform](https://img.shields.io/badge/Platform-Termux-orange?style=for-the-badge)](https://termux.dev/)

> [!NOTE]
> **Status Proyek**: **Stable**. Ini adalah proyek pribadi; jika menemukan bug, silakan laporkan lewat [Issues](https://github.com/Mindsetmot/Automated-Video-Processor/issues).

🌐 **Bahasa:** [Indonesia](#bahasa-indonesia) | [English](#english)

---

<a id="bahasa-indonesia"></a>

## Bahasa Indonesia

**V-Encode** adalah solusi baris perintah (CLI) untuk mengotomatisasi pengolahan video (Hardsub, Softsub, dan Watermark) di lingkungan **Termux**. Alat ini menyederhanakan kompleksitas FFmpeg menjadi antarmuka yang ramah pengguna.

---

### 🚀 Key Features

* **Smart Automation**: Menggabungkan video dan subtitle tanpa perlu mengetik perintah FFmpeg yang panjang.
* **Dual-Core Mode**: **Hardsub** (burn-in, output MP4) untuk kompatibilitas dan **Softsub** (muxing, output MKV) untuk kecepatan.
* **Hardcode Watermark**: Tempel watermark tanpa subtitle. Input MKV tetap menjadi MKV (audio, softsub, dan font lampiran ikut disalin), format lain menjadi MP4.
* **Watermark Teks atau Gambar PNG**: Pilih salah satu, dengan pengaturan posisi, ukuran, font, opacity, dan durasi (default sepanjang video).
* **Dua Bahasa**: Antarmuka Indonesia atau Inggris, ganti lewat `Tool Setting` → `[08] Bahasa/Language`.
* **Manajemen Font**: Impor font kustom (`.ttf`/`.otf`) dari folder Download atau gunakan font sistem.
* **File Browser**: Daftar file diurutkan secara natural (1, 2, 3 ... 11).
* **Secure Input System**: Proteksi input untuk mencegah *crash* akibat salah ketik.
* **Dukungan Wake-Lock**: Mencegah proses encoding terhenti saat layar mati.

---

### 📥 Installation Steps

Jalankan perintah ini untuk menginstal `V-Encode` (script Bash) beserta semua dependencies:

* **Update & Upgrade Package**
```bash
pkg update -y && pkg upgrade -y
```
Update daftar package dan upgrade semua yang terinstall agar versi terbaru.

* **Install Dependency Utama**
```bash
pkg install ffmpeg jq fontconfig-utils ttf-dejavu python curl -y
```
Install semua kebutuhan: FFmpeg, jq, tools font, font DejaVu, Python, dan curl.

* **Download Script V-Encode**
```bash
curl -fsSL "https://github.com/Mindsetmot/Automated-Video-Processor/raw/main/V-Encode" | tr -d '\r' > "$PREFIX/bin/V-Encode"
```
Download script V-Encode dan simpan ke folder bin agar bisa dijalankan langsung.

* **Beri Izin Eksekusi**
```bash
chmod +x "$PREFIX/bin/V-Encode"
```
Memberikan izin agar script bisa dijalankan.

* **Setup Akses Storage**
```bash
termux-setup-storage
```
Memberikan akses ke penyimpanan internal perangkat.

* **Jalankan Tools**
```bash
V-Encode
```
Menjalankan tools V-Encode.

---

### 📋 Menu Utama

| No | Menu | Fungsi |
|----|------|--------|
| 01 | Start Processing (Muxing Video) | Gabungkan video + subtitle (Hardsub/Softsub) |
| 02 | Hardcode Watermark (No Subtitle) | Tempel watermark ke video |
| 03 | Tool Setting | Font, ukuran subtitle, dan watermark |
| 04 | Download Editor | Unduh aplikasi editor subtitle: [SakuToolbox](https://sakutoolbox.sakuverse.my.id/) |
| 05 | Github | Buka halaman repositori |
| 00 | Exit | Keluar |

---

<a id="english"></a>

## English

**V-Encode** is a command-line tool that automates video processing (hardsub, softsub, and watermarking) in **Termux**. It wraps FFmpeg's complexity in a friendly interactive menu.

> **Tip**: The interface starts in Indonesian. To switch to English, choose `[03] Tool Setting`, then `[08] Bahasa/Language`, then `[00]` to save.

---

### 🚀 Key Features

* **Smart Automation**: Combine video and subtitles without typing long FFmpeg commands.
* **Dual-Core Mode**: **Hardsub** (burn-in, MP4 output) for compatibility and **Softsub** (muxing, MKV output) for speed.
* **Hardcode Watermark**: Add a watermark without subtitles. MKV input stays MKV (audio, soft subtitles, and attached fonts are copied); other formats become MP4.
* **Text or PNG Image Watermark**: Choose one, with position, size, font, opacity, and duration settings (full video by default).
* **Bilingual Interface**: Indonesian (default) or English, switch via `Tool Setting` → `[08] Bahasa/Language`.
* **Font Management**: Import custom fonts (`.ttf`/`.otf`) from your Download folder or use installed fonts.
* **File Browser**: Files are listed in natural order (1, 2, 3 ... 11).
* **Input Protection**: Guards against crashes caused by typing mistakes.
* **Wake-Lock Support**: Keeps encoding running while the screen is off.

---

### 📥 Installation

**1. Update packages**
```bash
pkg update -y && pkg upgrade -y
```

**2. Install dependencies**
```bash
pkg install ffmpeg jq fontconfig-utils ttf-dejavu python curl -y
```

**3. Download the V-Encode Bash script**
```bash
curl -fsSL "https://github.com/Mindsetmot/Automated-Video-Processor/raw/main/V-Encode" | tr -d '\r' > "$PREFIX/bin/V-Encode"
```

**4. Make it executable**
```bash
chmod +x "$PREFIX/bin/V-Encode"
```

**5. Grant storage access**
```bash
termux-setup-storage
```

**6. Run the tool**
```bash
V-Encode
```

---

### 📋 Main Menu

| No | Menu | What it does |
|----|------|--------------|
| 01 | Start Processing (Muxing Video) | Combine video + subtitle (Hardsub/Softsub) |
| 02 | Hardcode Watermark (No Subtitle) | Burn a watermark into a video |
| 03 | Tool Setting | Font, subtitle size, and watermark |
| 04 | Download Editor | Get the subtitle editor app: [SakuToolbox](https://sakutoolbox.sakuverse.my.id/) |
| 05 | Github | Open the repository page |
| 00 | Exit | Quit |
