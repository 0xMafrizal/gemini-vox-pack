---
name: gemini-vox-pack
description: Paket skill Vox untuk Gemini. Saat dipanggil, tampilkan pilihan unit di bawah ini, lalu muat hanya folder unit yang dipilih pengguna.
---

# Pilih unit Vox

- vox-style-bible — folder `vox-style-bible/`
- vox-collage — folder `vox-collage/`
- vox-style-slide — folder `vox-style-slide/`
- vox-animations-crime-doc — folder `vox-animations-crime-doc/`

Aturan: tampilkan pilihan di atas, tunggu pilihan pengguna, lalu baca hanya folder unit terpilih. File biner asli tersedia sebagai release assets repo ini; data peta besar ada di ZIP asli release.
## Mode Ringan Neon

- Satu tugas = satu unit skill aktif. Baca hanya folder unit yang dipilih pengguna.
- Baca SKILL.md unit terpilih dulu; buka references hanya saat langkah itu membutuhkannya.
- Jangan baca repo gabungan, release, ZIP besar, frame contoh, atau file data peta kecuali tugas ini memang render peta.
- GeoJSON/JSON peta besar jangan dimuat untuk tugas non-peta. File biner tetap di release; jangan ekstrak semua ZIP.
- Laporan singkat: unit aktif, file yang dibaca, hasil, blocker. Kalau konteks mulai penuh, berhenti dan ringkas state sebelum lanjut.

## Jawaban Cepat

- Pertanyaan ringan dijawab langsung dari picker/README/SKILL.md yang sudah terlihat. Jangan membuka atau membandingkan semua folder/file hanya untuk menjawab pertanyaan sederhana.
- Buka file tambahan hanya bila jawaban memang tidak bisa dipastikan dari konteks yang sudah ada, dan sebutkan file spesifik yang dibuka.
- Targetnya jawaban pertama cepat; jangan membuat pengguna menunggu lama untuk satu jawaban sederhana.

