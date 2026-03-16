# Catatan Cara Membuat Aplikasi Tambah Data Mahasiswa

Dalam pembuatan aplikasi tambah data mahasiswa, terdapat beberapa hal yang perlu dipersiapkan terlebih dahulu. Aplikasi ini bertujuan untuk membuat sebuah sistem sederhana yang dapat digunakan untuk menambahkan data mahasiswa ke dalam database. Data yang dimasukkan biasanya berupa NIM, nama mahasiswa, serta program studi.

Pada project ini digunakan beberapa teknologi seperti Node.js, Express.js, Express Handlebars, serta SQLite sebagai database. Dengan menggunakan teknologi tersebut kita dapat membuat aplikasi web sederhana yang dapat menerima input data dari pengguna kemudian menyimpannya ke dalam database.

Artikel tutorial ini dibuat berdasarkan project referensi yang tersedia pada repository berikut:

https://github.com/ti-iv-p1/pertemuan-2

Melalui tutorial ini akan dijelaskan bagaimana langkah-langkah menjalankan project tersebut secara bertahap agar aplikasi dapat digunakan dengan baik.

---

# TUGAS

## Cara Membuat Aplikasi Tambah Data Mahasiswa

Dalam proses pembuatan aplikasi tambah data mahasiswa terdapat beberapa langkah yang harus dilakukan. Langkah-langkah ini dimulai dari mengambil project dari repository, membuka project menggunakan editor, menginstall dependency yang diperlukan, hingga menjalankan aplikasi di browser.

---

## 1. Mengambil Project dari GitHub

Langkah pertama yang perlu dilakukan adalah mengambil project yang telah disediakan pada repository referensi. Repository tersebut berisi contoh project aplikasi tambah data mahasiswa yang sudah memiliki struktur dasar.

Untuk mengambil project tersebut kita dapat membuka repository berikut:

https://github.com/ti-iv-p1/pertemuan-2

Kemudian klik tombol **Code** dan pilih **Download ZIP** untuk mendownload project ke komputer. Selain itu project juga bisa diambil menggunakan perintah clone melalui terminal.

git clone https://github.com/ti-iv-p1/pertemuan-2.git


Setelah proses tersebut selesai, maka seluruh file project akan tersimpan di komputer kita.

---

## 2. Membuka Project Menggunakan Visual Studio Code

Setelah project berhasil didownload, langkah berikutnya adalah membuka folder project tersebut menggunakan **Visual Studio Code** agar kita dapat melihat serta menjalankan kode program yang ada di dalamnya.

Langkah-langkahnya adalah sebagai berikut:

1. Buka aplikasi Visual Studio Code  
2. Klik menu **File**  
3. Pilih **Open Folder**  
4. Pilih folder project yang telah didownload sebelumnya  

Setelah folder dibuka, seluruh file project akan muncul pada sidebar sehingga kita dapat melihat struktur folder yang digunakan pada aplikasi tersebut.

---

## 3. Menginstall Dependency yang Dibutuhkan

Setelah project berhasil dibuka pada Visual Studio Code, langkah selanjutnya adalah menginstall dependency yang dibutuhkan oleh aplikasi. Dependency merupakan library tambahan yang diperlukan agar aplikasi dapat berjalan dengan baik.

Untuk menginstall dependency, buka terminal pada Visual Studio Code kemudian jalankan perintah berikut:

npm install


Perintah tersebut akan menginstall semua package yang tercantum di dalam file **package.json** seperti express, express-handlebars, better-sqlite3, serta nodemon.

---

## Struktur Folder Project

Pada project ini terdapat beberapa folder dan file penting yang memiliki fungsi masing-masing. Struktur folder pada project kurang lebih seperti berikut:
```
pertemuan-2
│
├── database
│   └── database.js
│
├── views
│   ├── layouts
│   │   └── main.handlebars
│   │
│   └── form.handlebars
│
├── app.js
├── package.json
└── README.md
```

Penjelasan dari beberapa folder dan file tersebut adalah sebagai berikut:

- **database**  
  Folder ini digunakan untuk menyimpan file konfigurasi database SQLite yang digunakan dalam aplikasi.

- **views**  
  Folder ini berisi file tampilan yang digunakan untuk menampilkan halaman web kepada pengguna.

- **layouts**  
  Folder ini berisi template utama yang digunakan oleh halaman-halaman lain pada aplikasi.

- **app.js**  
  File utama yang digunakan untuk menjalankan server aplikasi menggunakan Express.

- **package.json**  
  File yang berisi informasi project serta daftar dependency yang digunakan oleh aplikasi.

Dengan adanya struktur folder tersebut, kode program akan menjadi lebih rapi dan mudah untuk dikelola.

---

## 4. Menjalankan Aplikasi

Setelah semua dependency berhasil diinstall, langkah berikutnya adalah menjalankan aplikasi agar dapat diakses melalui browser.

Untuk menjalankan aplikasi, jalankan perintah berikut pada terminal:

Penjelasan dari beberapa folder dan file tersebut adalah sebagai berikut:

- **database**  
  Folder ini digunakan untuk menyimpan file konfigurasi database SQLite yang digunakan dalam aplikasi.

- **views**  
  Folder ini berisi file tampilan yang digunakan untuk menampilkan halaman web kepada pengguna.

- **layouts**  
  Folder ini berisi template utama yang digunakan oleh halaman-halaman lain pada aplikasi.

- **app.js**  
  File utama yang digunakan untuk menjalankan server aplikasi menggunakan Express.

- **package.json**  
  File yang berisi informasi project serta daftar dependency yang digunakan oleh aplikasi.

Dengan adanya struktur folder tersebut, kode program akan menjadi lebih rapi dan mudah untuk dikelola.

---

## 4. Menjalankan Aplikasi

Setelah semua dependency berhasil diinstall, langkah berikutnya adalah menjalankan aplikasi agar dapat diakses melalui browser.

Untuk menjalankan aplikasi, jalankan perintah berikut pada terminal:
npm start

atau bisa juga menggunakan perintah berikut:
nodemon app.js


Jika server berhasil dijalankan, maka aplikasi dapat diakses melalui browser pada alamat berikut:
http://localhost:3000


---

## 5. Menggunakan Form Input Data Mahasiswa

Setelah aplikasi berjalan di browser, akan muncul halaman form yang digunakan untuk menambahkan data mahasiswa. Pada halaman tersebut pengguna dapat memasukkan beberapa informasi seperti NIM, nama mahasiswa, dan program studi.

Setelah semua data diisi kemudian klik tombol submit, maka data tersebut akan disimpan ke dalam database SQLite yang digunakan pada aplikasi.

---

# Kesimpulan

Berdasarkan langkah-langkah di atas dapat disimpulkan bahwa pembuatan aplikasi tambah data mahasiswa dapat dilakukan dengan menggunakan Node.js dan Express sebagai server serta SQLite sebagai database. Dengan memahami cara menjalankan project tersebut, kita dapat mempelajari dasar pembuatan aplikasi web sederhana yang dapat menerima input data dan menyimpannya ke dalam database.