TUGAS MANDIRI
Mata Kuliah : Pemrograman Web (Back-End)
Topik       : Pengenalan Server-Side Scripting & HTTP Request
Teknologi   : PHP (XAMPP)

==================================================

DESKRIPSI
Project ini merupakan aplikasi web sederhana menggunakan PHP
dengan web server Apache (XAMPP). Aplikasi ini memproses data
form menggunakan method POST dan melakukan validasi input
di sisi server.

--------------------------------------------------

STRUKTUR FOLDER
tugas-backend-php-nim
│── readme.txt
│── index.php
│── process.php
│── style.css
└── script.js

--------------------------------------------------

CARA MENJALANKAN APLIKASI
1. Pastikan XAMPP terinstal.
2. Jalankan Apache melalui XAMPP Control Panel.
3. Simpan folder project di:
   C:\xampp\htdocs\
4. Buka browser dan akses:
   http://localhost/tugas-backend-php-nim/

--------------------------------------------------

FITUR APLIKASI
- Form input Nama dan Pesan
- Pengiriman data menggunakan method POST
- Pemrosesan data menggunakan PHP
- Sanitasi input dengan htmlspecialchars() dan trim()

--------------------------------------------------

VALIDASI
- Nama minimal 3 karakter
- Pesan minimal 10 karakter
- Jika data tidak valid, ditampilkan pesan error
  dan link kembali ke form

--------------------------------------------------

KESIMPULAN
Melalui project ini, mahasiswa memahami:
- Alur kerja request dan response di PHP
- Perbedaan GET dan POST
- Pentingnya validasi dan sanitasi input
- Peran Back-End dalam keamanan aplikasi web

==================================================
