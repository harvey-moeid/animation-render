# animation-render

Repo publik hasil render Animation Universe — animasi series 3D prosedural
(Three.js + Remotion) sesuai PRD v1.5.

## Isi repo ini

- MP4 hasil render episode, dipublikasikan sebagai GitHub Release asset.
- Metadata job yang telah disaring: job ID, episode ID/versi, render preset,
  durasi, FPS, resolusi, dan status validasi.

Repo ini **tidak** berisi source engine, karakter, aset produksi, konfigurasi
rahasia, token, atau log sensitif. Engine dan aset prosedural berada di repo
privat `animation-universe`.

## Status

- **Phase 0 (uji kelayakan render): GO.** Komposisi uji 5 detik, 1080×1920,
  30 fps, berhasil dirender di GitHub Actions (Render MW) dalam 2 menit
  25 detik total; hasil konsisten dengan render lokal dan deterministik
  per frame.
- Ekstrapolasi episode 100 detik: sekitar 18–21 menit di runner GitHub,
  di dalam batas render 45 menit.
- Berikutnya Phase 1: satu scene penuh, set seperti film, QC narasi-visual
  per kalimat.

## Pola hasil render

Satu Release per job render, berisi MP4 (H.264/AAC, 1080×1920, 30 fps)
dan metadata job. Hasil lama dapat dihapus secara manual/terkontrol.
