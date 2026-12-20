# Bidik.
 
**Olahraga menembak sasaran tanpa senjata. Tanganmu yang membidik.**
 
Bidik adalah game web berbasis **pose estimation** untuk olahraga **menembak sasaran** (terinspirasi nomor *air pistol* 10 meter). Kamera laptop membaca tanganmu: telunjuk membidik, jempol menjadi pemicu, dan postur lengan dicek lewat pose badan. Tidak butuh alat tambahan, cukup webcam dan browser.
 
Proyek ini dibuat untuk **UAS Computer Vision** dengan tema *pose estimation pada olahraga*.
 
> Demo: `https://USERNAME.github.io/NAMA-REPO/` (ganti setelah GitHub Pages aktif)
 
<!-- Tambahkan tangkapan layar di folder docs/ lalu hapus tanda komentar di bawah
![Menu](docs/menu.png)
![Permainan 2D](docs/game-2d.png)
![Permainan 3D](docs/game-3d.png)
-->
 
## Fitur
 
**Kontrol**
- **Kamera:** tangan berbentuk pistol jari (pose estimation).
- **Mouse / sentuh:** cadangan kalau tidak ada kamera.
 
**Mode permainan**
 
| Mode | Keterangan |
|---|---|
| Latihan | Satu papan sasaran tetap, seri 10 tembakan, tanpa batas waktu. |
| Waktu 60 detik | Sasaran berpindah setiap kali kena. Kumpulkan poin sebanyak mungkin. |
| Karier | 10 level dengan tantangan makin sulit. Tiap level bernilai 1 sampai 3 bintang. |
| Berdua, satu kamera | Dua penembak bergantian memakai satu kamera (1 sampai 3 seri per penembak). Skor sama? Pemenang ditentukan nilai desimal. |
| Tutorial | 6 langkah interaktif: pegang pistol, postur atlet, membidik, menarik pemicu, isi ulang, siap bertanding. |
 
**Level Karier:** Pemanasan, Sasaran mengecil, Geser pelan, Muncul dan hilang, Dua sasaran, Geser cepat, Kilat, Putaran, Tiga sekaligus, Final.
 
**Tampilan**
- **2D di atas kamera** (seperti AR).
- **3D lapangan** (Three.js), video kamera tampil kecil di pojok.
 
**Lainnya**
- Skor cincin 1 sampai 10 plus nilai desimal (maksimal 10.9), seperti air pistol.
- Magasin 10 peluru, isi ulang dengan gestur.
- Cek **postur atlet** (lengan lurus) dan statistik persentase tembakan dengan postur benar.
- **Statistik, riwayat sesi, dan 15 pencapaian** (disimpan di browser lewat `localStorage`).
- Efek suara dibuat dengan Web Audio (tanpa file audio).
- Pengaturan: sensitivitas bidik, kehalusan bidik (anti getar), kepekaan pemicu, bidik relatif, tampilkan kerangka, efek suara, info teknis.
 
## Cara bermain
 
1. **Pegang pistol:** telunjuk lurus, jempol tegak, tiga jari lain ditekuk.
2. **Bidik:** lingkaran bidik mulai dari tengah layar saat tangan diangkat, lalu mengikuti gerak tangan. Tekan `C` untuk menengahkan lagi.
3. **Tembak:** tekan jempol ke bawah (ke samping jari). Cincin putih di sekitar bidikan terisi, dan saat penuh peluru keluar. Angkat jempol lagi untuk tembakan berikutnya.
4. **Postur atlet:** angkat lengan setinggi bahu dan luruskan ke depan.
5. **Isi ulang:** kepalkan tangan sebentar, atau turunkan lengan ke samping badan.
 
**Tips kamera:** beri jarak 50 sampai 80 cm dari kamera, pastikan bahu, siku, dan tangan terlihat, dan jangan membelakangi jendela atau lampu terang.
 
**Pintasan keyboard**
 
| Tombol | Fungsi |
|---|---|
| `R` | Isi ulang |
| `C` | Tengahkan bidikan |
| `Spasi` | Tembak (mode mouse) |
| `Esc` | Hentikan sesi |
 
Mode mouse: gerakkan kursor untuk membidik, klik kiri atau ketuk layar untuk menembak, klik kanan untuk isi ulang.
 
## Teknologi
 
| Bagian | Yang dipakai |
|---|---|
| Deteksi tangan dan badan | [MediaPipe Tasks Vision](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) (Hand Landmarker dan Pose Landmarker) |
| Tampilan 3D | [Three.js](https://threejs.org/) 0.160.0 (dimuat hanya saat tampilan 3D dipilih) |
| Bahasa | HTML, CSS, JavaScript (satu file `index.html`, tanpa server dan tanpa build) |
| Penyimpanan | `localStorage` browser |
 
Semua pemrosesan kamera terjadi **di browser**. Video tidak dikirim ke server mana pun.
 
## Cara kerja sistem
 
```
Kamera -> Hand Landmarker (tiap frame) + Pose Landmarker (tiap 3 frame)
       -> deteksi gestur pistol -> titik bidik -> pemicu -> hit test cincin -> skor
                                \-> cek postur lengan (sudut siku)
```
 
1. **Gestur pistol.** Kelurusan tiap jari dihitung dari koordinat 3D dunia (`worldLandmarks`, satuan meter): jarak pangkal ke ujung jari dibagi total panjang tiga ruas jari. Jari lurus bernilai sekitar 0.95, jari mengepal sekitar 0.3 sampai 0.6. Cara ini tidak bergantung pada arah tangan atau jarak ke kamera. Pistol terdeteksi bila telunjuk lurus dan jari lain menekuk.
2. **Titik bidik.** Dihitung dari ujung telunjuk (landmark 8) yang diperpanjang sedikit searah pangkal telunjuk (landmark 5), dicerminkan agar sama dengan video. Mode *bidik relatif* menjadikan posisi tangan saat pistol pertama terbentuk sebagai tengah layar. Hasilnya dihaluskan dengan **One Euro Filter** agar bidikan tidak bergetar.
3. **Pemicu.** Nilai jempol = jarak ujung jempol (landmark 4) ke ruas tengah telunjuk atau jari tengah, dibagi panjang telapak. Tembakan terhitung bila jempol turun cukup jauh, terbaca turun di 2 frame berturut-turut, melewati jeda antar tembakan, dan tangan tidak sedang diayun cepat. Posisi bidik dikunci saat jempol mulai turun supaya gerak jempol tidak menggeser bidikan.
4. **Postur lengan.** Sudut siku dihitung dari pose 3D (bahu, siku, pergelangan). Lengan dianggap lurus bila sudutnya minimal 150 derajat.
5. **Penilaian.** Jarak titik tembak ke pusat papan menentukan cincin 1 sampai 10 beserta nilai desimalnya.
6. **Isi ulang.** Kepalan tangan ditahan 400 ms atau lengan turun ditahan 600 ms memicu animasi isi ulang.
 
Parameter gestur ada di objek `PARAMS` di dalam `index.html` dan bisa disesuaikan:
 
| Parameter | Fungsi |
|---|---|
| `STRAIGHT_T`, `CURL_T` | Batas jari dianggap lurus atau menekuk |
| `THUMB_MIN`, `MIN_DROP`, `CONFIRM_FRAMES` | Kepekaan pemicu jempol |
| `COOLDOWN` | Jeda minimal antar tembakan (350 ms) |
| `MAX_AIM_SPEED` | Pemicu diabaikan saat tangan diayun cepat |
| `ELBOW_OK` | Batas sudut siku untuk postur benar (150 derajat) |
| `POSE_EVERY` | Model pose dijalankan tiap N frame supaya FPS tinggi |
| `MAG`, `RELOAD_TIME`, `TIME_LIMIT` | Isi magasin, lama isi ulang, durasi mode Waktu |
 
## Menjalankan di komputer sendiri
 
Kamera hanya bisa dipakai lewat `http://localhost` atau `https`, **bukan** dengan membuka file langsung (`file://`).
 
1. Unduh atau *clone* repositori ini.
2. Pastikan struktur foldernya seperti ini:
   ```
   bidik/
   ├── index.html
   ├── README.md
   └── models/
       ├── pose_landmarker_lite.task
       └── hand_landmarker.task
   ```
3. Buka folder di **VS Code**, pasang ekstensi **Live Server**, lalu klik kanan `index.html` > **Open with Live Server**. Alternatif lain, jalankan `python -m http.server 5500` di folder proyek lalu buka `http://localhost:5500`.
4. Buka alamatnya di **Edge atau Chrome** (bukan browser mini di dalam VS Code), klik **Mulai**, lalu izinkan akses kamera.
 
**File model** (jika folder `models` belum ada):
- Pose: `https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_lite/float16/1/pose_landmarker_lite.task`
- Tangan: `https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task`
 
Kode mencari model di folder `models` dulu, baru ke internet.
 
## Menayangkan lewat GitHub Pages
 
1. Unggah semua file (termasuk folder `models`) ke repositori GitHub.
2. Buka **Settings > Pages**, pilih *Deploy from a branch*, cabang `main`, folder `/ (root)`, lalu **Save**.
3. Tunggu beberapa menit. Alamatnya berbentuk `https://USERNAME.github.io/NAMA-REPO/`. GitHub Pages memakai HTTPS, jadi kamera langsung bisa dipakai.
 
## Pemecahan masalah
 
| Masalah | Solusi |
|---|---|
| "Izin kamera ditolak" | Klik ikon kamera atau gembok di address bar, pilih Izinkan, lalu coba lagi. Pastikan tidak ada aplikasi lain (misalnya Zoom) yang memakai kamera. |
| Kamera tidak mau menyala | Pastikan dibuka lewat `localhost` atau `https`, bukan `file://`, dan bukan lewat pratinjau di dalam VS Code atau chat. |
| Model gagal dimuat | Cek folder `models` (nama file harus persis, ukuran sekitar 5 sampai 8 MB per file) atau koneksi internet. Muat ulang paksa dengan `Ctrl + Shift + R`. |
| Error `dbg is not a function` | Jangan memakai `id` bernama `dbg`, `err`, `out`, atau `Module` di HTML, karena bentrok dengan kode WebAssembly MediaPipe. Kamu juga bisa mencoba versi lain, misalnya `index.html?v=0.10.18`. |
| Gestur tidak terbaca | Perbaiki pencahayaan, atur jarak 50 sampai 80 cm, dan buka **Pengaturan > Info teknis** untuk melihat nilai jempol dan sudut siku. |
| Bidikan terlalu sensitif atau kurang menjangkau | Atur **Sensitivitas bidik** dan **Kehalusan bidik** di Pengaturan. |
 
## Batasan
 
- Akurasi bergantung pada pencahayaan dan kualitas webcam.
- Dirancang untuk satu pemain di depan kamera. Mode berdua dimainkan bergantian, bukan bersamaan.
- Belum ada permainan online antar perangkat.
 
## Pengembang
 
| | |
|---|---|
| Nama | Suci Yanti |
| NIM | 24090620025 |
| Program studi | Elektronika |
| Universitas | Universitas Negeri Yogyakarta |
| Mata kuliah | Computer Vision (UAS) |
 
## Referensi dan inspirasi
 
- Contoh dari dosen: [Telapak, tenis meja tanpa bat](https://taufiqmus.github.io/telapak/)
- [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) dan [Pose Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker)
- [Three.js](https://threejs.org/)
 
