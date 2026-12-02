# HANTAR — UI/UX Case Study & Interactive Prototype

Website showcase studi kasus UI/UX dan prototipe interaktif **Hantar** (aplikasi pesan makanan harian dengan rekap pengeluaran), dibangun dengan estetika *precision drafting* menggunakan HTML, CSS, dan JavaScript murni tanpa dependency.

## Fitur Utama

- **Precision Drafting UI** dengan sudut siku `0px`, garis `1px`, *crosshair* `+`, serta toggle tema **Dark / Light**.
- **Hero Orbital Canvas** (HTML5 Canvas 2D, 60fps) dan **60px Calibrated Ruler Rail** di tepi kanan untuk navigasi scroll `0%–100%`.
- **3 Mode Prototipe Interaktif (`#prototipe`):**
  1. **Prototipe Lokal (11 Layar)** — *hotspot* klik langsung dari Beranda, Detail Resto, Keranjang, Checkout, Voucher, Pembayaran Berhasil, hingga Live Tracking & Rekap.
  2. **Live Mini-Demo** — simulasi *state* nyata Checkout → Rekap Pengeluaran Mingguan & grafik 7 hari.
  3. **Figma Embed (`iframe`)** — siap memuat URL Figma Prototype dari `Hantar-WireFlow.fig`.
- **Sticky Phone Scrollytelling** & **Lightbox Inspector** untuk seluruh layar ekspor FigCraft.

## Menjalankan Lokal

```bash
python3 -m http.server 8124
```

Buka `http://localhost:8124`.

## Deploy ke GitHub Pages

1. Push repositori ini ke GitHub.
2. Buka **Settings → Pages → Build and deployment**.
3. Pilih **Source: Deploy from a branch**, branch **`main`** dan folder **`/ (root)`**, lalu klik **Save**.
