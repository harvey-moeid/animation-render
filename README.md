# animation-render

Repo publik untuk render dan hasil render Animation Universe: animasi series 3D prosedural (Three.js + Remotion).

## Isi repo
- `.github/workflows/render.yml`: render di runner publik. Source diambil dari repo privat saat run berjalan dan tidak disimpan di repo ini.
- MP4 hasil render sebagai GitHub Release asset (satu Release per job).

## Menjalankan render
- Manual: Actions → `render` → Run workflow, isi composition, quality (`draft`/`standard`/`high`), fps.
- Otomatis: `repository_dispatch` tipe `render-job` dari `animation-render-studio`.

## Secret
| Nama | Akses token fine-grained |
|---|---|
| `SOURCE_TOKEN` | `animation-universe`, Contents: Read |
| `STUDIO_TOKEN` | `animation-render-studio`, Issues: Read and write |

## Keamanan
Log repo ini bisa dibaca siapa saja. Output dari source privat tidak dicetak; yang tampil hanya status, jumlah core, durasi, dan kategori error. Jangan tambahkan trigger `pull_request` pada workflow yang memakai secret, dan jangan unggah log atau source sebagai artifact.
