# BeachWise

Animasi 3D edukasi keselamatan di pantai untuk tugas akhir 3D Modelling. Lewat cerita bola yang terbawa ombak, penonton diajak mengenali rambu dan memilih tindakan yang aman. Pesan penting disampaikan lewat gambar, teks, dan narasi deskriptif.

![Pratinjau awal pantai dengan pohon kelapa, bangunan kecil, dan ombak](docs/pratinjau.png)

## Mulai bekerja

1. Jalankan `git clone https://github.com/cheskyy/BeachWise.git`, lalu masuk ke folder `BeachWise`. Kalau sudah punya salinan repo, cukup jalankan `git pull --ff-only` sebelum membuka Blender.
2. Buka [Animasi Pantai.blend](Animasi%20Pantai.blend) di Blender 5.1. Tekan **Space** pada Timeline untuk melihat gerakan ombak.
3. Sepakati siapa yang mengedit file utama. Untuk bekerja bersamaan, simpan model terpisah di `assets/models/`. Penanggung jawab adegan dapat menggabungkannya lewat **File → Append**.
4. Simpan perubahan, periksa `git status`, lalu commit dan push hanya berkas yang diperlukan. Git tidak bisa menggabungkan dua versi file Blender secara otomatis.

## Isi proyek

| Lokasi | Isi |
| --- | --- |
| `Animasi Pantai.blend` | Adegan utama dengan pasir, laut, pohon kelapa, dan bangunan awal |
| `assets/models/` | Model terpisah buatan tim dan aset yang boleh dibagikan |
| `assets/textures/` | Tekstur dan gambar rambu |
| `assets/hdri/` | Pencahayaan lingkungan |
| [Catatan aset](docs/aset.md) | Daftar model tim dan kredit aset dari luar |
| `renders/` dan `local/` | Folder lokal untuk render dan berkas kerja yang tidak masuk Git |

Pakai **File → External Data → Make All Paths Relative** setelah menambahkan tekstur. Sebelum membagikan perubahan, periksa **Report Missing Files**.

## Target produksi

- [x] Bentuk awal pantai dan ombak dengan Ocean Modifier.
- [ ] Dokumentasikan sedikitnya lima model berbeda buatan tim.
- [ ] Lengkapi pos penjaga, rambu larangan, bendera, bola, dan pelampung.
- [ ] Susun gerak kamera dan karakter, lalu cek pesan keselamatan bersama sumber resmi setempat.
- [ ] Uji keterbacaan teks tanpa suara dan kejelasan narasi tanpa gambar.
- [ ] Ekspor MP4 minimal 60 detik. Pada 24 fps, durasi ini memerlukan 1.440 frame.

Rentang awal adegan adalah frame 1–250 pada 24 fps. Simpan hasil render di luar riwayat Git.
