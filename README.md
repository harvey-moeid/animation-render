# animation-render

Repo publik untuk render dan hasil render Animation Universe: animasi series 3D prosedural (Three.js + Remotion).

## Menjalankan render (jalur utama, bisa dari HP)
1. Buka Actions → `render` → **Run workflow**.
2. Isi composition (mis. `JamAjaibEp1`), quality (`draft`/`standard`/`high`), dan fps.
3. Setelah sukses, unduh `out.mp4` dari [Releases](https://github.com/harvey-moeid/animation-render/releases). Run manual memakai tag `manual-<run id>`.

Source diambil dari repo privat saat run berjalan dan tidak disimpan di sini. `animation-render-studio` tidak diperlukan untuk render.

## Secret
| Nama | Akses token fine-grained | Dipakai |
|---|---|---|
| `SOURCE_TOKEN` | `animation-universe`, Contents: Read | wajib |
| `STUDIO_TOKEN` | `animation-render-studio`, Issues: Read and write | hanya untuk job dari studio |

## Keamanan
Log repo ini bisa dibaca siapa saja. Output dari source privat tidak dicetak; yang tampil hanya status, jumlah core, durasi, dan kategori error. Jangan tambahkan trigger `pull_request` pada workflow yang memakai secret, dan jangan unggah log atau source sebagai artifact.
