# Skill Tim Produksi Konten

Kumpulan skill [Claude](https://claude.ai) berbahasa Indonesia untuk membantu satu orang atau tim kecil menjalankan produksi konten dari ujung ke ujung: **riset ide → naskah → cerita → aset gambar → video motion graphics**.

Setiap skill berdiri sendiri, tetapi dirancang supaya keluaran satu skill bisa langsung dipakai skill berikutnya (misalnya aset gambar dari `content-asset-maker` memakai penamaan `gambar1`, `gambar2`, … yang dibaca oleh `motion-graphics-by-nalarka`).

> **Kredit:** skill `motion-graphics-by-nalarka` dibuat berdasarkan skill yang dibagikan oleh **Nalarka** di kanal YouTube-nya, lalu saya modifikasi. Lihat bagian [Kredit](#kredit).

---

## Daftar isi

- [Alur kerja yang disarankan](#alur-kerja-yang-disarankan)
- [Isi repo](#isi-repo)
- [Cara memasang](#cara-memasang)
- [Detail tiap skill](#detail-tiap-skill)
- [Catatan kompatibilitas](#catatan-kompatibilitas)
- [Kredit](#kredit)
- [Lisensi](#lisensi)

---

## Alur kerja yang disarankan

```text
riset_ide_konten
      │  daftar 10–15 ide siap eksekusi
      ▼
menulis_naskah_konten  ◄── psychological_storyteller (teknik cerita & ketegangan)
      │  naskah lengkap + narasi bersih untuk voiceover
      ▼
content-asset-maker
      │  ZIP aset gambar terpisah: gambar1.png, gambar2.png, …
      ▼
motion-graphics-by-nalarka
         video explainer MP4 yang durasinya mengikuti voiceover
```

Tidak harus dipakai berurutan. Kalau sudah punya naskah, langsung mulai dari `content-asset-maker` atau `motion-graphics-by-nalarka`.

---

## Isi repo

Semua skill dikemas dalam format `.skill` (arsip ZIP berisi folder skill dengan `SKILL.md` di dalamnya).

| File | Fungsi singkat | Kelompok |
|---|---|---|
| `riset_ide_konten.skill` | Riset tren, pertanyaan audiens, dan celah kompetitor menjadi daftar ide | Inti |
| `menulis_naskah_konten.skill` | Naskah lengkap dari hook sampai CTA, plus caption dan narasi voiceover | Inti |
| `psychological_storyteller.skill` | Teknik psikologi cerita agar audiens bertahan sampai akhir | Inti |
| `content-asset-maker.skill` | Membuat aset gambar terpisah (karakter, ikon, mockup, dll.) dalam satu ZIP | Inti |
| `motion-graphics-by-nalarka.skill` | Membuat video explainer motion graphics (MP4) dari satu topik | Inti |
| `generate_podcast.skill` | Riset, skrip, dan produksi episode podcast | Pendukung audio |
| `spoken-audio.skill` | Mengubah teks menjadi voice note atau narasi audio | Pendukung audio |
| `transcribe-recordings.skill` | Transkripsi audio/video secara bertahap dan bisa dilanjutkan | Pendukung audio |
| `media-library.skill` | Mencari foto di pustaka atau galeri perangkat pengguna | Pendukung audio |

---

## Cara memasang

1. Unduh file `.skill` yang ingin dipakai dari repo ini (cukup yang kamu butuhkan, tidak harus semuanya).
2. Di Claude, buka pengaturan **Skills** (biasanya di *Settings → Capabilities*; nama menu bisa berbeda tergantung versi aplikasi) lalu unggah file `.skill` tersebut.
3. Aktifkan skill-nya. Setelah itu Claude akan memakainya otomatis saat permintaanmu cocok dengan deskripsi skill, misalnya "buatkan motion graphic tentang …" atau "carikan ide konten untuk niche …".

Kamu juga bisa membuka isi `.skill` dengan program ZIP biasa untuk membaca atau mengedit `SKILL.md` sebelum memasangnya.

---

## Detail tiap skill

### 1. `riset_ide_konten`

Meriset ide konten berbasis tren, pertanyaan audiens, dan celah kompetitor, lalu menyaringnya menjadi daftar yang siap dieksekusi.

- Menanyakan niche, audiens, platform, format, durasi, dan tujuan sebelum mulai.
- Mengumpulkan sinyal dari tren, komentar, forum, dan konten kompetitor, dengan sumber yang dicatat agar bisa dilacak.
- Menilai ide dari relevansi, kebaruan sudut, kemudahan eksekusi, dan potensi interaksi.
- Menyajikan **10–15 ide terbaik** lengkap dengan judul kerja, sudut utama, masalah audiens, janji nilai, contoh hook, dan urutan eksekusi satu minggu.

### 2. `menulis_naskah_konten`

Menulis naskah konten pendek yang siap direkam.

- Patokan panjang: **2,4 kata per detik** untuk Bahasa Indonesia santai.
- Struktur: hook di 3 detik pertama, 3–5 poin dengan contoh konkret, ringkasan, dan satu ajakan bertindak.
- Satu jawaban berisi: judul kerja, hook, isi, penutup, CTA, judul dan deskripsi singkat, **caption dan pinned comment TikTok dan Reels** (dipisah per platform), daftar aset gambar untuk frame, dan **narasi bersih** tanpa tag yang bisa langsung disalin ke alat voiceover.

### 3. `psychological_storyteller`

Membangun cerita dengan teknik psikologi seperti rasa penasaran, identifikasi, dan ketegangan.

- Mulai dari satu emosi utama yang ingin dirasakan audiens di akhir.
- Konflik batin dalam satu kalimat (keinginan, hambatan, taruhan).
- Membuka pertanyaan di awal dan menunda jawabannya, dengan detail sensorik agar audiens merasa terhubung.
- Penutup berupa perubahan yang jelas, satu tindakan kecil, dan pelajaran yang tidak menggurui.

### 4. `content-asset-maker`

Agen pembuat **aset gambar terpisah** (bukan adegan jadi) untuk video, motion graphic, carousel, thumbnail, dan presentasi.

- Satu file = satu subjek, latar transparan secara default, gaya konsisten lewat *style card* (palet, garis, font, ukuran).
- Jenis aset: karakter dengan beragam ekspresi, ikon, emoji, mockup (HP, laptop, browser, chat, dashboard), screenshot halaman web, elemen grafis (panah, badge, callout), dan aset data kecil (grafik, angka besar).
- Dibuat dari kode yang bisa diulang (SVG/HTML → PNG), sehingga revisi seperti "ganti warna jaket" tinggal mengubah satu parameter.
- Alur: bedah naskah menjadi *Asset Manifest* → riset (jika menyebut hal nyata) → produksi per klaster → QA lewat contact sheet → kemas.
- Keluaran: `aset-konten.zip` berisi `gambar1.png`, `gambar2.png`, … dan `daftar-aset.txt`.
- Skrip bantu di folder `scripts/`: `check_env.sh`, `render_asset.py`, `capture_web.py`, `package_assets.py`.
- Batasan yang dijaga: tidak menggambar karakter berhak cipta atau logo merek, tidak membuat tampilan tiruan yang menyamar sebagai yang asli, tidak mengambil foto tokoh publik, dan tidak mengambil screenshot halaman privat.

### 5. `motion-graphics-by-nalarka`

Mengubah satu topik menjadi **video explainer motion graphics yang sudah jadi (MP4)**, bukan sekadar storyboard.

| Parameter | Nilai |
|---|---|
| Durasi | Mengikuti voiceover (+ ±1 detik pembuka, + ±1,5 detik penutup), maksimal **30 menit** |
| Frame rate | 30 fps, constant frame rate |
| Format | MP4, video H.264, audio AAC |
| Resolusi | Mengikuti video referensi; default 1920×1080 (landscape), portrait 1080×1920 |

Alur 7 tahap: tulis naskah voiceover → tawarkan dan kumpulkan aset (`Suara Voiceover`, `gambar1`, `gambar2`, …, `Referensi Motion Graphic`, `Musik Latar`) → cek kesiapan → analisis aset dan kendalikan durasi → rencanakan timeline → produksi dan render → kontrol kualitas.

Hasil render **diverifikasi dari metadata file MP4** (durasi, jumlah frame, codec, resolusi), bukan dari asumsi. Skill ini juga mendukung naskah panjang yang dibagi per bab dengan pemicu perhatian ulang setiap 60–90 detik.

Berkas pendukung: `references/panduan-visual.md` (arah kreatif, tipografi kinetik, transisi, mixing audio) dan `references/render-dan-verifikasi.md` (cek lingkungan, pipeline render, ffmpeg, verifikasi).

### 6–9. Skill pendukung audio dan media

<!-- BAGIAN-PENDUKUNG:mulai -->
Empat skill berikut berbahasa Inggris dan berasal dari perangkat bawaan platform Claude yang saya gunakan. Skill ini **bukan** bagian dari karya Nalarka maupun hasil modifikasi saya, dan sebagian bergantung pada lingkungan platform tersebut (lihat [Catatan kompatibilitas](#catatan-kompatibilitas)).

| Skill | Fungsi |
|---|---|
| `generate_podcast` | Riset, skrip, dan produksi episode podcast dengan satu atau lebih suara. Sudah termasuk panduan casting, bahasa, dan penyimpanan ke Spotify. |
| `spoken-audio` | Membuat voice note, narasi untuk artifact, atau pembacaan teks apa adanya sebagai file audio. Mendukung 25 bahasa termasuk Indonesia. |
| `transcribe-recordings` | Transkripsi rekaman dalam potongan 60 detik dan bisa dilanjutkan jika terputus. |
| `media-library` | Mencari dan memeriksa foto di pustaka unggahan atau galeri perangkat yang terhubung. |
<!-- BAGIAN-PENDUKUNG:selesai -->

---

## Catatan kompatibilitas

- **Lingkungan eksekusi.** `motion-graphics-by-nalarka` membutuhkan `ffmpeg`/`ffprobe`, Python (PIL, NumPy), dan Node.js. `content-asset-maker` memakai Playwright/Chrome untuk screenshot dan render. Kalau lingkungan tidak punya alat tersebut, skill akan memberi tahu keterbatasannya dan bekerja dengan yang tersedia.
- **Suara voiceover.** Skill motion graphics tidak memaksakan TTS. Kalau tidak ada TTS di lingkungan, kamu diminta mengunggah rekaman atau suara AI dari naskah yang sudah disetujui. Tanpa voiceover, hasilnya hanya draf yang diberi label jelas.
- **Rujukan khusus platform.** `riset_ide_konten`, `menulis_naskah_konten`, `psychological_storyteller`, dan keempat skill pendukung berisi rujukan ke konektor dan jalur file bawaan platform tertentu (misalnya konektor Instagram/Threads/Facebook dan jalur `/opt/...`). Di platform lain, bagian itu bisa diabaikan atau disesuaikan, dan inti instruksi tetap bisa dipakai.
- **Skill pelengkap.** `content-asset-maker` menyebut skill `instagram-carousel-creator` sebagai tujuan hilir untuk membuat carousel. Skill tersebut **tidak** disertakan di repo ini.

---

## Kredit

**Nalarka** — skill `motion-graphics-by-nalarka` diadaptasi dari skill motion graphics yang dibagikan Nalarka di video YouTube-nya. Kerangka skill, alur kerja, dan idenya berasal dari beliau; di repo ini saya memakainya dan melakukan penyesuaian sendiri.

- Kanal YouTube: <https://www.youtube.com/@Nalarka>

Terima kasih kepada Nalarka karena sudah berbagi. Kalau kamu menyukai skill ini, tonton dan dukung kanalnya.

Repo ini tidak berafiliasi dengan, dan tidak diendorse oleh, Nalarka. Kalau kamu pemilik karya aslinya dan ingin kredit diubah atau bagian tertentu dihapus, silakan buka *issue*.

**Komponen pihak ketiga lain:** folder `generate_podcast/save-to-spotify/vendor/` hanya berisi catatan rilis (*pin*) yang merujuk ke proyek [spotify/save-to-spotify](https://github.com/spotify/save-to-spotify). Hak ciptanya milik pemiliknya masing-masing.

---

## Lisensi

Belum ditentukan. Sebelum repo dibuat publik, tambahkan berkas `LICENSE` dan perbarui bagian ini. Perhatikan bahwa lisensi apa pun yang kamu pilih hanya berlaku untuk bagian yang memang karyamu; kredit dan hak atas karya Nalarka tetap mengikuti ketentuan dari beliau.
