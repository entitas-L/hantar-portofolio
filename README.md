<div align="center">

# HANTAR

**Studi Kasus UI/UX & Prototipe Interaktif — Aplikasi Pesan Makanan Harian + Rekap Pengeluaran**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/Dependencies-0-14532D?style=flat-square)
![WCAG Contrast](https://img.shields.io/badge/WCAG_Contrast-0_Errors-22C55E?style=flat-square)

<br>

<img src="assets/hantar-logo-board.png" alt="Eksplorasi Logo Hantar — 3 konsep vektor geometris beserta wordmark" width="880">

<br>

[Pratinjau Live (GitHub Pages)](https://entitas-l.github.io/hantar-portofolio/) · [Layar Inti](#-pratinjau-layar-inti) · [Prototipe Interaktif](#-3-mode-prototipe-interaktif) · [Hasil Audit](#-audit--iterasi-before--after)

</div>

---

## Tentang Proyek

**Hantar** adalah studi kasus UI/UX aplikasi pesan-antar makanan yang menggabungkan dua kebutuhan harian yang jarang disatukan: **alur pemesanan cepat tanpa *login wall*** (*browse-first*) dan **rekap pengeluaran makan mingguan/bulanan** langsung di tab navigasi utama.

Website showcase ini dibangun dengan gaya **Precision Drafting** (sudut siku `0px`, garis `1px`, *crosshair* `+`, toggle **Dark / Light**) menggunakan **HTML, CSS, dan JavaScript murni** tanpa *build step* atau *dependency* eksternal.

---

## Pratinjau Layar Inti

Semua layar dirancang di **FigCraft** dan diekspor pada resolusi `2x` PNG:

| 01. Beranda (*Browse-First*) | 05. Konfirmasi Pesanan | 10. Live Tracking | 13. Rekap Pengeluaran |
| :---: | :---: | :---: | :---: |
| <img src="assets/hantar-home.png" alt="01. Beranda Hantar" width="190"> | <img src="assets/hantar-checkout.png" alt="05. Konfirmasi Pesanan Hantar" width="190"> | <img src="assets/hantar-tracking.png" alt="10. Live Tracking Hantar" width="190"> | <img src="assets/hantar-rekap.png" alt="13. Rekap Pengeluaran Hantar" width="190"> |

---

## Fitur Website Showcase

- **Hero Orbital Canvas:** Cincin dial konsentris dan tile layar yang mengorbit halus 60fps via HTML5 Canvas 2D (otomatis statis pada `prefers-reduced-motion`).
- **60px Calibrated Ruler Rail:** Penggaris vertikal di tepi kanan dengan skala, persentase scroll live (`000%–100%`), dan tombol lompat cepat ke setiap section (`00–05`).
- **Sticky Section Index Bars:** Bar judul tipis (`00 / PROTOTIPE` s/d `05 / KONTAK`) yang menempel di bawah navbar saat membaca, dilengkapi animasi garis pembatas `scaleX`.
- **Sticky Phone Scrollytelling:** Layar HP di kolom kanan terkunci (*sticky*) dan berpindah otomatis mengikuti tahap alur yang sedang di-scroll.
- **Dark / Light Theme Toggle & Lightbox Inspector:** Pergantian tema instan (*Obsidian Dark* ↔ *Drafting Paper Light*) serta pratinjau layar penuh dengan dukungan keyboard (`Esc`, `←`, `→`).

---

## 3 Mode Prototipe Interaktif

Di bagian **`#prototipe`**, pengunjung dapat mencoba **Hantar** melalui 3 mode tab:

1. **Prototipe Lokal (11 Layar):** *Hotspot* klik langsung pada seluruh alur (*Beranda → Pencarian → Detail Resto → Keranjang → Pilih Voucher → Checkout → Pembayaran Berhasil → Live Tracking → Pesan → Rekap → Profil*) lengkap dengan toggle `HOTSPOT: ON/OFF` dan riwayat tombol *Kembali*.
2. **Live Mini-Demo (State Engine):** Simulasi Checkout → Rekap Budget yang benar-benar hidup:
   - Ubah jumlah menu (`+` / `−`) dengan proteksi *empty state*.
   - Pilih voucher (*Diskon Ongkir Rp 10.000* / *Diskon 30% maks. 25rb*) dengan validasi minimal belanja otomatis.
   - Klik **Bayar Sekarang** untuk langsung memperbarui total pengeluaran mingguan, persentase bar anggaran (`Rp 600.000`), dan tinggi batang grafik hari ini secara *real-time*.
3. **Figma Embed (`iframe`):** Siap memuat URL Figma Prototype dari file [Hantar-WireFlow.fig](Hantar-WireFlow.fig).

---

## Audit & Iterasi (Before → After)

Seluruh 21 layar + 2 overlay diaudit terhadap aksesibilitas WCAG, skala tipografi, dan konsistensi tata letak sebelum dipublikasikan:

| Aspek Evaluasi | Sebelum | Sesudah | Ringkasan Perbaikan |
| :--- | :---: | :---: | :--- |
| **Kontras warna WCAG 4.5:1** | 14 gagal | **0 gagal** | Amber `#D97706` → `#B45309` / `#92400E`; teks sekunder `#94A3B8` → `#64748B` |
| **Teks terlalu kecil (`10px`)** | 43 layer | **0 layer** | Seluruh body/meta dinaikkan ke `11px–12px` tanpa terpotong |
| **Grid 4px, radius & border** | 84 temuan | **0 temuan** | Dirapikan ke skala grid 4px dan token radius konsisten |
| **Alur Registrasi & OTP** | Campur 1 layar | **Terpisah** | Input OTP prematur dipisah ke langkah setelah `Kirim Kode OTP` |

---

## Struktur Direktori

```text
hantar-portofolio/
├── index.html             # Halaman utama, 3 mode prototipe, scrollytelling & lightbox
├── styles.css             # Sistem token Dark/Light, drafting grid, ruler rail & mini-demo
├── script.js              # Orbital canvas, ruler rail, hotspot player & live state engine
├── Hantar-WireFlow.fig    # File ekspor .fig dari FigCraft (siap impor ke Figma)
└── assets/                # 12 layar Hantar + papan eksplorasi logo (2x PNG)
```

---

## Menjalankan Lokal

```bash
git clone https://github.com/entitas-L/hantar-portofolio.git
cd hantar-portofolio
python3 -m http.server 8124
```

Lalu buka **`http://localhost:8124`** di browser.

---

## Deploy Gratis

- **GitHub Pages:** Buka **Settings → Pages → Build and deployment**, pilih **Branch: `main`** dan folder **`/ (root)`**, lalu klik **Save**.
- **Vercel / Netlify:** Import repositori ini secara langsung — tidak memerlukan *build command* (output direktori: `.`).
