EducaSena — Production Guide

1. Tujuan

Dokumen ini menjadi pedoman teknis untuk mengubah naskah dan storyboard menjadi video edukasi yang siap dipublikasikan.

Pendekatan produksi utama menggunakan:

* Remotion.
* React.
* JavaScript atau TypeScript.
* CSS.
* FFmpeg jika diperlukan.

2. Persiapan Lingkungan

Periksa terlebih dahulu:

* Node.js tersedia.
* npm atau package manager tersedia.
* Remotion dapat dijalankan.
* Dependency proyek terpasang.
* Aset visual tersedia.
* Audio tersedia jika digunakan.

Jangan mengasumsikan lingkungan sudah siap tanpa pemeriksaan.

Jika belum tersedia, siapkan instruksi instalasi sesuai lingkungan yang digunakan.

3. Struktur Proyek

Gunakan struktur modular:

educasena-video/
├── public/
│   ├── logo/
│   ├── mascot/
│   ├── images/
│   ├── icons/
│   └── audio/
├── src/
│   ├── components/
│   ├── scenes/
│   ├── animations/
│   ├── data/
│   ├── styles/
│   ├── Root.jsx
│   └── index.jsx
├── scripts/
├── package.json
└── README.md

Pisahkan komponen, scene, data, dan animasi agar mudah dikembangkan.

4. Arsitektur Remotion

Gunakan Composition sebagai struktur utama video.

Setiap scene dapat dibuat menjadi komponen tersendiri.

Contoh:

* OpeningScene.
* IntroductionScene.
* ExplanationScene.
* DiagramScene.
* ExampleScene.
* SummaryScene.
* ClosingScene.

Gunakan Sequence untuk mengatur waktu kemunculan scene.

Pastikan durasi setiap scene sesuai storyboard.

5. Sistem Animasi

Gunakan animasi berbasis frame.

Fungsi Remotion yang disarankan:

* useCurrentFrame().
* useVideoConfig().
* interpolate().
* spring().
* Sequence.
* AbsoluteFill.

Ketentuan:

* Gunakan interpolasi untuk gerakan halus.
* Gunakan spring untuk animasi yang membutuhkan kesan natural.
* Atur frame awal dan akhir dengan jelas.
* Hindari animasi yang tidak deterministik.
* Pastikan seluruh scene dapat dirender ulang dengan hasil konsisten.

6. Sistem Komponen

Buat komponen reusable untuk:

* Typography.
* Cards.
* Icons.
* Background.
* Transitions.
* Mascot.
* Diagrams.
* Lower thirds.
* Scene titles.

Hindari menulis ulang komponen yang sama pada setiap scene.

7. Audio Production

Audio terdiri dari:

Voice-over

* Jadikan narasi sebagai audio utama.
* Pastikan artikulasi jelas.
* Sesuaikan kecepatan bicara.
* Hindari jeda yang tidak diperlukan.

Background Music

* Pilih musik instrumental yang sesuai.
* Gunakan volume rendah.
* Hindari musik yang mengganggu narasi.
* Pastikan lisensi penggunaan sesuai.

Sound Effects

Gunakan secara selektif untuk:

* Transisi.
* Kemunculan informasi.
* Highlight.
* Interaksi visual.

Pastikan seluruh audio tersinkronisasi dengan timeline.

8. Sinkronisasi Narasi

Jika voice-over tersedia:

1. Periksa durasi audio.
2. Bagi narasi menjadi beberapa bagian.
3. Cocokkan setiap bagian dengan storyboard.
4. Sesuaikan durasi scene.
5. Sinkronkan animasi dengan ucapan.

Jangan memaksakan narasi agar mengikuti durasi scene yang tidak realistis.

9. Rendering

Pengaturan default:

Width: 1080
Height: 1920
FPS: 30
Codec: H.264
Container: MP4
Audio: AAC

Contoh perintah rendering:

npx remotion render src/index.jsx EducaSenaVideo output.mp4

Pastikan ID Composition sesuai dengan yang terdaftar di proyek.

Jika diperlukan, sesuaikan opsi codec dan kualitas berdasarkan kebutuhan publikasi.

10. Quality Control

Lakukan pemeriksaan sebelum menyerahkan hasil:

Visual

* Tidak ada elemen keluar dari frame.
* Tidak ada teks terpotong.
* Tidak ada gambar pecah.
* Tidak ada aset hilang.
* Maskot konsisten.
* Transisi berjalan baik.

Audio

* Voice-over terdengar jelas.
* Musik tidak menutupi narasi.
* Tidak ada suara pecah.
* Tidak ada audio yang terpotong.

Konten

* Informasi akurat.
* Tidak ada kesalahan ejaan.
* Narasi sesuai storyboard.
* Tidak ada informasi penting yang terlewat.

Teknis

* Resolusi sesuai.
* FPS sesuai.
* File MP4 dapat diputar.
* Durasi sesuai.
* Rendering selesai tanpa error.

11. Optimasi

* Gunakan aset dengan ukuran wajar.
* Hindari komponen yang terlalu kompleks.
* Gunakan kembali komponen yang sama.
* Optimalkan gambar dan audio.
* Hindari efek berat yang tidak diperlukan.
* Periksa penggunaan memori selama rendering.

12. Pengelolaan File

Pisahkan hasil produksi:

output/
├── final/
│   └── educasena-video.mp4
├── preview/
├── assets/
├── scripts/
├── storyboard/
└── source/

Jangan mencampur file sementara dengan hasil final.

13. Penyerahan Hasil

Jika lingkungan mendukung, serahkan:

1. Video final MP4.
2. Source project.
3. Naskah voice-over.
4. Storyboard.
5. Referensi materi.

Jika rendering tidak dapat dilakukan, berikan source project dan instruksi menjalankan proyek secara jelas.

Jangan pernah mengklaim file berhasil dibuat atau dirender jika belum diverifikasi.

14. Standar Produksi

Setiap video EducaSena harus:

* Akurat secara edukatif.
* Menarik secara visual.
* Konsisten dengan identitas brand.
* Memiliki animasi yang halus.
* Memiliki audio yang nyaman.
* Terstruktur secara teknis.
* Siap dikembangkan untuk produksi berikutnya.
