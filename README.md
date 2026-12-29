# Bunpou · JLPT N1 (sementara)

Aplikasi hafalan bunpou JLPT N1: 130 bunpou, judul berfurigana, arti Indonesia, dan contoh kalimat.

## Isi repo
- `index.html` — aplikasi
- `bunpou.js` — data bunpou (judul, arti, sambung, contoh)
- `bunpou.json` — salinan data yang sama (untuk dicek langsung)
- `sw.js` — cache offline (nama cache `bunpou-n1-v1`)
- `manifest.json`, `icon.svg`, `icon-192.png`, `icon-512.png`

## Status versi ini
- Sudah ada: judul, arti Indonesia, dan 2 contoh kalimat Jepang untuk 73 bunpou (contoh dibaca langsung dari gambar buku).
- Belum lengkap: 57 bunpou belum punya 2 contoh yang aman. Untuk bunpou ini aplikasi menampilkan "Contoh sedang dicek ulang".
- Terjemahan contoh belum ditulis. Aplikasi menampilkan "(terjemahan menyusul)".
- Arti sebagian masih perlu dicek, terutama bunpou 121–130 dan 61–62.
- Kuis pilihan ganda (問題5, 問題7) dan kuis berbintang (問題6) belum dibuat.

## Upload ke GitHub
1. Ekstrak zip, buka folder `bunpou-n1`.
2. Di repo `bunpou-n1`: **Add file → Upload files**, seret **semua isi** folder.
3. Jika nama file sudah ada, pilih **Replace**. Semua file wajib diganti, terutama `sw.js` dan `bunpou.js`.
4. Commit ke `main`.
5. **Settings → Pages → Deploy from a branch → main / (root) → Save**.
6. Tunggu 1–2 menit, lalu buka `https://alditubagus.github.io/bunpou-n1/`.

Jika tampilan lama masih muncul, hapus data situs di browser atau uninstall aplikasi lalu install ulang.
