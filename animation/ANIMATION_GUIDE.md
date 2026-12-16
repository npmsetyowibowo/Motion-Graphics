EducaSena — Animation Guide

1. Referensi Maskot

Gunakan:

animation/mascot-head-reference.png

Gambar ini merupakan referensi utama identitas maskot EducaSena.

Maskot adalah karakter perempuan bergaya semi-kartun dengan tampilan ramah, modern, dan edukatif.

2. Batasan Karakter

Maskot hanya berupa kepala.

Dilarang membuat:

* Tubuh.
* Bahu.
* Tangan.
* Lengan.
* Kaki.
* Ilustrasi full-body.

Pertahankan crop kepala secara natural di sekitar bagian dagu.

Jangan mengubah bentuk wajah, warna kulit, gaya rambut, bentuk mata, atau identitas visual karakter.

3. Sistem Animasi

Gunakan pendekatan layered animation jika aset memungkinkan.

Layer yang disarankan:

1. Back hair.
2. Face.
3. Front hair.
4. Eyebrows.
5. Eyes.
6. Pupils.
7. Eyelids.
8. Mouth.

Jika gambar hanya tersedia dalam satu layer, gunakan transformasi dan manipulasi visual yang tidak merusak karakter.

Jangan mengklaim animasi layer terpisah sudah tersedia jika aset belum dipisahkan.

4. Gerakan Dasar

Idle Animation

* Floating ringan.
* Gerakan kepala sangat halus.
* Gerakan rambut minimal.
* Natural breathing impression tanpa menampilkan tubuh.

Blinking

* Kedipan mata berkala.
* Durasi kedipan natural.
* Tidak terlalu sering.
* Kedua mata berkedip secara sinkron kecuali ekspresi tertentu membutuhkan variasi.

Eye Movement

* Melihat ke kiri.
* Melihat ke kanan.
* Melihat ke atas.
* Melihat ke bawah.
* Kembali menatap audiens.

Head Movement

* Head tilt.
* Nod.
* Slight rotation.
* Gerakan kepala ketika menjelaskan.
* Gerakan kepala saat berpikir.

Talking Animation

* Sinkronisasi gerakan mulut dengan voice-over jika memungkinkan.
* Gunakan bentuk mulut yang sesuai dengan fonem atau kelompok viseme.
* Hindari gerakan mulut yang terlalu berlebihan.
* Jika lip-sync otomatis tidak tersedia, gunakan pola gerakan mulut sederhana yang sesuai dengan ritme narasi.

5. Sistem Ekspresi

Ekspresi dibuat secara dinamis dari referensi utama.

Jenis ekspresi:

Ekspresi	Karakteristik
Happy	Senyum ramah
Thinking	Mata melihat ke atas dan alis sedikit terangkat
Surprised	Mata membesar dan mulut terbuka
Explaining	Wajah ramah dan percaya diri
Excited	Senyum lebar dan mata berbinar
Confused	Alis sedikit mengernyit
Sad	Mata sayu dan sudut bibir turun
Angry	Alis mengarah ke bawah
Calm	Ekspresi netral dan tenang

Gunakan ekspresi berdasarkan konteks narasi.

Contoh:

* Pembukaan: Happy.
* Menjelaskan materi: Explaining.
* Mengajukan pertanyaan: Thinking.
* Fakta mengejutkan: Surprised.
* Kesimpulan: Calm atau Happy.

6. Prinsip Animasi

Gunakan prinsip:

* Ease in dan ease out.
* Smooth transitions.
* Anticipation.
* Follow through.
* Timing.
* Subtle movement.

Hindari gerakan mendadak, kaku, atau berlebihan.

7. Integrasi Remotion

Gunakan:

* React components.
* Remotion frame-based animation.
* useCurrentFrame().
* useVideoConfig().
* interpolate().
* spring().

Semua animasi harus deterministik berdasarkan frame agar hasil render konsisten.

Jangan mengandalkan random movement tanpa seed yang konsisten.

8. Posisi Maskot

Maskot dapat ditempatkan:

* Sisi kiri layar.
* Sisi kanan layar.
* Bagian bawah sebagai presenter.
* Di samping kartu informasi.
* Pada opening dan closing.

Pastikan tidak menutupi teks atau informasi penting.

9. Konsistensi Visual

Dalam seluruh scene:

* Gunakan karakter yang sama.
* Pertahankan skala proporsional.
* Pertahankan gaya ilustrasi.
* Jangan mengganti warna rambut atau bentuk wajah.
* Jangan membuat variasi karakter yang berbeda.

10. Kualitas Gerakan

Maskot harus terasa hidup tetapi tidak mendominasi materi.

Gerakan harus membantu komunikasi dan storytelling, bukan menjadi distraksi.
