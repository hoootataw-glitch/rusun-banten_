RUSUN BANTEN — GITHUB PAGES

ISI PAKET
- index.html: aplikasi utama.
- assets/intro.mp4: video pembuka.
- assets/materi-1.mp4 s.d. assets/materi-6.mp4: enam video materi.

Desain, permainan, kuis, gambar, dan konten 3D tertanam dipertahankan. Video dipisahkan menjadi file MP4 agar HTML tidak melewati batas unggah GitHub untuk satu file.

CARA UPLOAD YANG DISARANKAN
1. Ekstrak ZIP ini di komputer.
2. Buka repository GitHub lama menggunakan GitHub Desktop (atau Git di komputer).
3. Salin index.html dan folder assets ke folder utama repository. Jika GitHub menanyakan penggantian index.html, pilih replace; jangan hapus file lain yang tidak terkait.
4. Commit perubahan dan pilih Push origin.
5. Di GitHub buka Settings > Pages. Pastikan Source = Deploy from a branch, Branch = main, Folder = /(root), lalu Save. Jika Pages sudah aktif dengan pengaturan itu, tidak perlu mengubahnya.
6. Tunggu proses deployment selesai dan buka alamat Pages repository.

PENTING
- Jangan upload ZIP ke repository. Ekstrak dahulu dan upload isi paket.
- Struktur harus tetap: index.html dan folder assets berada di level yang sama.
- Salah satu video berukuran lebih dari 25 MB, jadi GitHub Desktop/Git lokal lebih sesuai daripada tombol Upload files di browser. Semua file MP4 di paket masih di bawah 100 MB per file.
- Jangan mengubah nama file MP4 atau nama folder assets.
