# BeachWise

Animasi 3D edukasi keselamatan di pantai untuk tugas akhir 3D Modelling. Lewat cerita bola yang terbawa ombak, penonton diajak mengenali rambu dan memilih tindakan yang aman. Pesan penting disampaikan lewat gambar, teks, dan narasi deskriptif.

![Pemandangan pantai dengan pengunjung, pos penjaga, rambu, perahu dan ombak](docs/pantai.png)

**Buka [BeachWise.blend](BeachWise.blend) di Blender 5.1.** Pilih scene di kanan atas jendela Blender.

| Scene | Isi |
| --- | --- |
| `01 - BeachWise` | Adegan pantai dengan 18 paket aset, empat sudut kamera baru, ombak, bendera, dan pengunjung |
| `02 - Alternatif` | [Galeri 15 paket aset](docs/galeri.png) untuk memilih model tambahan |

[Detail rambu dan pos pantai](docs/rambu.png) · [Pantai sebelum penggabungan](docs/pratinjau.png) · [Kredit dan lisensi](docs/kredit-beachwise.md)

## Mulai bekerja

1. Jalankan `git clone https://github.com/cheskyy/BeachWise.git`, lalu masuk ke folder `BeachWise`. Kalau sudah punya salinan repo, cukup jalankan `git pull --ff-only` sebelum membuka Blender.
2. Di scene utama, tekan **Numpad 0** untuk beralih ke tampilan kamera. Tekan **Space** pada Timeline untuk melihat gerakan ombak dan bendera.
3. Sepakati siapa yang mengedit file utama. Untuk bekerja bersamaan, simpan model terpisah di `assets/models/`. Penanggung jawab adegan dapat menggabungkannya lewat **File → Append**.
4. Simpan perubahan, periksa `git status`, lalu commit dan push hanya berkas yang diperlukan. Git tidak bisa menggabungkan dua versi file Blender secara otomatis.

## Isi proyek

| Lokasi | Isi |
| --- | --- |
| `BeachWise.blend` | Proyek gabungan dengan tekstur yang dikemas di dalam file |
| `Animasi Pantai.blend` | Versi awal dengan pasir, laut, pohon kelapa, dan bangunan awal |
| `assets/models/` | Model terpisah buatan tim dan aset yang boleh dibagikan |
| `assets/textures/` | Tekstur dan gambar rambu |
| `assets/hdri/` | Pencahayaan lingkungan |
| [Catatan aset](docs/aset.md) | Daftar model tim dan kredit aset dari luar |
| `renders/` dan `local/` | Folder lokal untuk render dan berkas kerja yang tidak masuk Git |

Pakai **File → External Data → Make All Paths Relative** setelah menambahkan tekstur. Sebelum membagikan perubahan, periksa **Report Missing Files**.

## Target produksi

- [x] Bentuk awal pantai dan ombak dengan Ocean Modifier.
- [ ] Dokumentasikan sedikitnya lima model berbeda buatan tim.
- [x] Tata pos penjaga, rambu larangan, bendera, bola, dan pelampung.
- [ ] Susun gerak kamera dan karakter, lalu cek pesan keselamatan bersama sumber resmi setempat.
- [ ] Uji keterbacaan teks tanpa suara dan kejelasan narasi tanpa gambar.
- [ ] Ekspor MP4 minimal 60 detik. Pada 24 fps, durasi ini memerlukan 1.440 frame.

Rentang awal adegan adalah frame 1–250 pada 24 fps. Simpan urutan frame render di folder lokal `renders/`.
