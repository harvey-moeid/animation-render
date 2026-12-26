# animation-render

Repo publik hasil render Animation Universe — animasi series 3D prosedural
(Three.js + Remotion) sesuai PRD v1.5.

## Isi repo ini
- MP4 hasil render episode, dipublikasikan sebagai GitHub Release asset (satu Release per job).
- Metadata job tersaring: job ID, composition, quality, dan status validasi.

Repo ini **tidak** berisi source engine, karakter, aset produksi, konfigurasi
rahasia, token, atau log sensitif. Engine dan aset berada di repo privat
`animation-universe`; permintaan render lewat repo publik `animation-render-studio`.

## Status
- Phase 0 GO (uji 5 detik 1080×1920 30fps di GitHub Actions, deterministik).
- Phase 1 + Phase 1 WOW selesai (standar wow mengikat episode berikutnya).
- Phase 2 dispatcher jalan: Release `job-9` dan `job-11` terbit dari issue studio
  #9/#11 (COMPLETED); issue #8 FAILED tanpa MP4. Workflow final menambah label
  akhir + penutupan issue otomatis (disalin pemilik repo).

## Pola hasil render
Satu Release per job render (`job-<nomor issue>`), berisi MP4 H.264 1080×1920
30fps. Hasil lama dapat dihapus manual/terkontrol oleh pemilik repo.
