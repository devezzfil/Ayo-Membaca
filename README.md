# 🦉 Ayo Membaca!

Game edukasi belajar membaca untuk anak TK (usia 4–6 tahun). Bisa dimainkan langsung di browser HP, tablet, atau laptop, tanpa instal aplikasi.

## Permainan

| Mode | Isi |
|---|---|
| 🔤 Kenal Huruf | Sentuh huruf A–Z, dengar bunyinya dan contoh kata bergambar |
| 👂 Cari Huruf | Dengar nama huruf, lalu pilih huruf yang benar |
| 🎵 Suku Kata | Dengar bunyi (ba, bi, bu, …), lalu pilih suku kata yang benar |
| 🖼️ Tebak Gambar | Lihat gambar, pilih tulisan yang cocok |
| 🧩 Susun Kata | Susun suku kata menjadi kata sesuai gambar (BO + LA = BOLA) |

Fitur lain: suara Bahasa Indonesia otomatis, bintang hadiah, pilihan huruf besar/kecil, tombol suara nyala/mati.

## Cara memainkan online (GitHub Pages)

1. Buat akun di https://github.com (gratis).
2. Klik **+** → **New repository** → nama: `ayo-membaca` → pilih **Public** → **Create repository**.
3. Klik **uploading an existing file** → seret `index.html` dan `README.md` → **Commit changes**.
4. Buka **Settings** → **Pages** → Source: **Deploy from a branch** → Branch: **main**, folder **/(root)** → **Save**.
5. Tunggu 1–3 menit, lalu buka: `https://NAMA-AKUN-ANDA.github.io/ayo-membaca/`

## Mengubah isi game

Buka `index.html`, cari bagian `DATA`:

- `LETTERS` — huruf, cara baca, contoh kata, dan gambar (emoji).
- `WORDS` — kata bergambar yang sudah dipecah per suku kata, contoh: `['BO','LA','⚽']`.
- `QUESTIONS_PER_ROUND` — jumlah soal per permainan (bawaan: 10).

Di GitHub: buka file → ikon pensil ✏️ → ubah → **Commit changes**. Situs ikut berubah dalam 1–2 menit.

## Catatan

- Suara memakai fitur text-to-speech bawaan perangkat. Hasil terbaik di Google Chrome (Android/laptop).
- Bintang tersimpan di perangkat masing-masing (tidak perlu login).
