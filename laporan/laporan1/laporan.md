# Laporan Modul 1: Perkenalan Laravel
**Mata Kuliah:** Workshop Web Lanjut   
**Nama:** [Nailis Saputri]
**NIM:** [2024573010109]
**Kelas:** [TI]

---

## Abstrak 
Tuliskan ringkasan singkat tentang isi laporan ini dan tujuan Anda membuat laporan.
Jawab:
Laporan ini membahas langkah-langkah dasar penggunaan Git, dimulai dari membuat repositori lokal, menambahkan file, melakukan commit, mengecek riwayat perubahan, hingga menghubungkan repositori lokal dengan repositori remote di GitHub. Setiap praktikum berisi perintah Git yang dijalankan serta hasil yang diperoleh.
    Tujuan pembuatan laporan
Tujuan dari laporan ini adalah untuk mendokumentasikan hasil praktikum Git & GitHub, sehingga penulis (mahasiswa) dapat memahami dan menguasai konsep version control. Dengan adanya laporan ini, mahasiswa bisa lebih mudah mengingat kembali cara menggunakan Git untuk mengelola proyek, melakukan kolaborasi, dan menyimpan kode secara terstruktur serta aman di GitHub.

---

## 1. Pendahuluan
- Tuliskan teori perkenalan tentang laravel
- Apa itu Laravel?
Laravel adalah salah satu framework PHP yang sangat populer untuk membangun aplikasi web. Framework ini menyediakan berbagai fitur siap pakai yang memudahkan developer dalam membuat aplikasi, seperti routing, autentikasi, database, dan template. Dibandingkan menulis PHP “mentah” (native), Laravel membuat proses pengembangan lebih cepat, rapi, dan terstruktur.

- Karakteristik utama (MVC, opinionated, dsb.)
    MVC (Model–View–Controller)
Laravel mengikuti pola arsitektur MVC, yang memisahkan data (Model), tampilan (View), dan logika aplikasi (Controller). Ini membuat kode lebih terorganisir dan mudah dikelola.
    Opinionated Framework
Laravel memberikan “aturan main” atau cara tertentu dalam menulis kode. Misalnya, struktur folder, cara membuat controller, cara mengatur route, semua sudah ditentukan. Hal ini membantu developer pemula agar lebih cepat mengikuti standar yang baik.
    Fitur Lengkap & Modern
Laravel dilengkapi dengan fitur bawaan seperti Eloquent ORM (untuk database), Blade template engine, sistem autentikasi user, middleware untuk keamanan, hingga Artisan CLI untuk otomatisasi perintah.
    Ekosistem Kuat
Laravel punya ekosistem besar, termasuk paket tambahan seperti Laravel Jetstream, Breeze, Nova, hingga integrasi dengan Vue.js atau React.

- Untuk jenis aplikasi apa Laravel cocok?
Laravel cocok digunakan untuk berbagai jenis aplikasi web, terutama yang membutuhkan pengelolaan data dan fitur kompleks. Contohnya:
    Sistem informasi kampus atau sekolah (misalnya akademik, e-learning, SIAKAD)
    Aplikasi e-commerce (toko online, marketplace)
    Aplikasi manajemen (HRD, inventaris, keuangan, rumah sakit)
    Aplikasi berbasis API untuk mobile apps
    Website perusahaan atau startup dengan fitur custom
Singkatnya, Laravel paling cocok dipakai untuk aplikasi web berskala kecil sampai besar yang butuh struktur jelas, keamanan terjamin, dan bisa dikembangkan oleh tim.


---

## 2. Komponen Utama Laravel (ringkas)
Tuliskan penjelasan singkat (1–3 kalimat) untuk tiap komponen berikut:
- Blade (templating)
    Blade adalah template engine bawaan Laravel yang memudahkan pembuatan tampilan web dengan sintaks sederhana, mendukung inheritance layout, dan bisa disisipi kode PHP dengan aman.
- Eloquent (ORM)
    Eloquent adalah Object Relational Mapper yang mempermudah interaksi dengan database menggunakan model berorientasi objek, sehingga query bisa ditulis lebih ringkas dan mudah dipahami.
- Routing
    Routing mengatur jalur (URL) yang bisa diakses pengguna dan menghubungkannya ke controller atau view, sehingga alur aplikasi lebih terstruktur.
- Controllers
    Controller berfungsi sebagai penghubung antara request pengguna, model, dan view. Di sinilah logika utama aplikasi biasanya ditempatkan.
- Migrations & Seeders
    Migrations digunakan untuk mengatur struktur database (tabel, kolom, relasi) secara versioning, sedangkan Seeders dipakai untuk mengisi data awal atau dummy data ke database.
- Artisan CLI
    Artisan adalah command line interface bawaan Laravel yang mempermudah berbagai pekerjaan rutin, seperti membuat model, controller, migration, atau menjalankan server lokal.
- Testing (PHPUnit)
    Laravel terintegrasi dengan PHPUnit untuk melakukan pengujian otomatis, sehingga developer bisa memastikan bahwa fitur-fitur aplikasi berjalan sesuai harapan tanpa harus selalu dites manual.



---

## 3. Berikan penjelasan untuk setiap folder dan files yang ada didalam struktur sebuah project laravel.
Jawab:
app/
    Berisi kode inti aplikasi, seperti model, controller, dan middleware.
bootstrap/
    Menyimpan file bootstrap untuk menjalankan framework, termasuk autoload.
config/
    Menyimpan semua file konfigurasi aplikasi (database, mail, cache, dsb).
database/
    Berisi migration, seeder, dan file terkait database.
public/
    Folder yang bisa diakses langsung oleh pengguna, berisi index.php, aset CSS, JS, dan gambar.
resources/
    Menyimpan Blade template (view), file bahasa (lang), dan asset sebelum dikompilasi.
routes/
    Tempat mendefinisikan semua route aplikasi (web.php, api.php, dll).
storage/
    Menyimpan cache, log, session, dan file upload.
tests/
    Berisi file pengujian otomatis menggunakan PHPUnit atau Pest.
vendor/
    Folder berisi semua package/dependency yang di-install lewat Composer.

---

## 4. Diagram MVC dan Cara kerjanya

![alt text](<gambar/cara kerja MVC.webp>)

Cara Kerja MVC

User
Pengguna melakukan interaksi lewat aplikasi (misalnya klik tombol atau isi form). Aksi ini akan dikirimkan ke Controller.

Controller
Controller bertugas sebagai penghubung. Dia menerima permintaan dari user, lalu memutuskan apa yang harus dilakukan. Jika butuh data, controller akan minta ke Model.

Model
Model berhubungan langsung dengan Database. Di sini data disimpan, diolah, atau diambil sesuai perintah dari controller. Setelah itu, hasilnya dikirim balik ke controller.

View
Setelah controller dapat data dari model, data tersebut dikirim ke View. View bertugas menampilkan data dalam bentuk antarmuka yang bisa dilihat user.

Siklus Berulang
User bisa melakukan aksi lain, controller memproses, model mengambil/menyimpan data, dan view menampilkan hasilnya.
---

## 6. Kelebihan & Kekurangan (refleksi singkat)
- Kelebihan Laravel menurut Anda
Menurut saya, kelebihan Laravel itu ada pada kemudahannya. Framework ini sudah menyediakan banyak fitur bawaan, jadi kita tidak perlu bikin semuanya dari awal. Selain itu, Laravel punya struktur yang rapi dengan pola MVC, sehingga kode lebih teratur dan gampang diatur kalau proyeknya makin besar. Komunitasnya juga luas banget, jadi kalau kita bingung biasanya jawabannya mudah ditemukan di internet.

- Hal yang mungkin menjadi tantangan bagi pemula
Menurut saya, tantangan utama saat mulai belajar Laravel adalah banyaknya hal baru yang harus dipahami sekaligus. Struktur foldernya cukup besar, jadi kadang bikin bingung mau mulai dari mana. Selain itu, Laravel punya cara kerja sendiri seperti Artisan, Eloquent, dan migration yang butuh waktu untuk dibiasakan. Jadi, meskipun powerful, di awal pasti terasa agak rumit sebelum benar-benar terbiasa.
---

## 7. Referensi
Cantumkan sumber yang Anda baca (buku, artikel, dokumentasi) — minimal 2 sumber. Gunakan format sederhana (judul — URL).

Apa Itu Laravel? Fitur, Kelebihan dan Kekurangannya -https://www.jagoanhosting.com/blog/framework-laravel/

Apa itu Laravel: fitur utama, contoh penggunaan, dan kelebihannya -https://www.hostinger.com/id/tutorial/apa-itu-laravel

laravel -https://laravel.com/docs/12.x



---
