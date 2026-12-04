# 🦉 Ayo Membaca!

Game edukasi belajar membaca untuk anak TK (usia 4–6 tahun). Bisa dimainkan langsung di browser HP, tablet, atau laptop, tanpa instal aplikasi.

## 🗺️ Petualangan Membaca (baca tanpa mengeja)

Jalur utama dengan 12 level yang terbuka bertahap. Anak tidak menghafal nama huruf; bunyi dikenalkan lewat tokoh dongeng, lalu digabung menjadi kata, kalimat, dan cerita.

| Tahap | Level | Isi |
|---|---|---|
| 🎭 Dongeng Bunyi | 5 | 15 tokoh dengan bunyinya (Bayi Mimi "ma", Kelinci Tata "ta", …), lalu bunyi digabung jadi kata: mata, kaki, buku, sapi, kuda |
| 🖼️ Kata Utuh | 2 | Kata keluarga & benda di rumah, dikenali utuh dengan gambar |
| 💬 Kalimat | 2 | "ini bola" sampai "adik minum susu", pilih gambar yang cocok |
| 📚 Cerita Mini | 3 | Bola Adik, Pus Lapar, Ayah dan Hujan — dibacakan dengan kata disorot, lalu pertanyaan |

- Level berikutnya terbuka jika minimal 60% jawaban benar pada percobaan pertama.
- Setiap anak punya profil sendiri (nama, bintang, kemajuan). Tekan nama pemain untuk ganti/tambah.
- **Mode guru** (di layar pemain) membuka semua level.
- Semua tokoh dan cerita adalah karya orisinal. Isi bisa diubah di bagian `SOUNDS` dan `STAGES` dalam `index.html`.

## Latihan lainnya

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
- developed by devezzfil :)
  
