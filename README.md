# Checklist Pasangan Batu Gunung Kembali

Aplikasi web checklist 16 segmen pekerjaan Pasangan Batu Gunung Kembali
(PIPA DIA 250 MM) — bisa centang selesai, lampirkan foto, dan export PDF/ZIP.

## Fitur
- Checklist 16 segmen (STA, panjang, volume)
- Toggle selesai (tap lingkaran)
- Lampirkan foto per segmen (galeri/kamera, kompres otomatis)
- Galeri foto proyek (multi-select + hapus)
- Progres total + volume selesai
- Export **PDF laporan** (tabel + status + catatan + tanda tangan)
- Export **ZIP** (data.json + folder foto per segmen)
- Offline (IndexedDB + Service Worker)

## Deploy ke GitHub Pages
1. Buat repo baru di GitHub, misal `checklist-segmen`.
2. Upload semua file: `index.html`, `manifest.webmanifest`, `sw.js`,
   `icon-192.png`, `icon-512.png`, `README.md`.
3. Masuk **Settings → Pages** → Source: `Deploy from a branch` →
   Branch: `main` → Folder: `/ (root)` → Save.
4. Tunggu 1–2 menit, buka `https://<username>.github.io/checklist-segmen/`.
5. Di HP (Chrome/Safari): menu → **Add to Home Screen**.

## Data
Semua data (status, catatan, foto) tersimpan **lokal di HP** via IndexedDB.
Tidak ada server, tidak ada upload ke mana pun.

## Struktur PDF
Segmen diekstrak dari dokumen BQ "PASANGAN GUNUNG KEMBALI".
Total volume: **31,68 M3**.
