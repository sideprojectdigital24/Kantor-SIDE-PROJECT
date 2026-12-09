# AI Virtual Office — Prototype 01

Prototipe kantor 3D low-poly dengan kamera bebas, empat karakter AI contoh, daftar status, progress, dan panel detail.

## Menjalankan

1. Ekstrak folder ini.
2. Buka terminal di folder `ai-virtual-office`.
3. Jalankan server lokal:
   - Windows: `py -m http.server 8000`
   - Alternatif: `python -m http.server 8000`
4. Buka `http://localhost:8000` di browser.

Koneksi internet diperlukan untuk memuat Three.js dari CDN.

## Kontrol
- Drag mouse: putar kamera.
- Scroll: zoom.
- Klik karakter: lihat detail.
- Tombol status di panel detail: ubah status simulasi.

## Tahap berikutnya
Status saat ini adalah data contoh di browser, belum tersambung ke Notion atau agen AI. Tahap integrasi berikutnya membutuhkan endpoint backend lokal yang membaca status dari Notion dan mengirim event ke tampilan 3D. Jangan menaruh token Notion/API di file HTML publik.
