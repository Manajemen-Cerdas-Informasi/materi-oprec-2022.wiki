# Perkenalan
## Mengenal Git

Git adalah salah satu sistem pengontrol versi (Version Control System) pada proyek perangkat lunak yang diciptakan oleh Linus Torvalds.

Pengontrol versi bertugas mencatat setiap perubahan pada file proyek yang dikerjakan oleh banyak orang maupun sendiri.

Git dikenal juga dengan distributed revision control (VCS terdistribusi), artinya penyimpanan database Git tidak hanya berada dalam satu tempat saja.

Semua orang yang terlibat dalam pengkodean proyek akan menyimpan database Git, sehingga akan memudahkan dalam mengelola proyek baik online maupun offline.

## Apa yang dilakukan Git

Git sebenarnya akan memantau semua perubahan yang terjadi pada file proyek. Lalu menyimpannya ke dalam database.

Saat kita ingin menyimpan semua perubahan pada file, biasanya kita membuat file baru dengan “save as”. Lalu, file akan menumpuk dalam direktori proyek seperti pada ilustrasi di atas.

Tapi setelah menggunakan Git…

Hanya akan ada satu file dalam proyek dan perubahannya disimpan dalam database.

Git hanya akan menyimpan delta perubahannya saja, dia tidak akan menyimpan seluruh isi file yang akan memakan banyak memori.

Git memungkinkan kita kembali ke versi revisi yang kita inginkan.

## Git Config

Ada beberapa konfigurasi yang harus dupersiapakan sebelum mulai menggunakan Git, seperti name dan email.

Silahkan lakukan konfigurasi dengan perintah berikut ini.

```
git config --global user.name "Camin MCI"
git config --global user.email camin@mci.com
```

Kemudian periksa konfigurasinya dengan perintah:

```
git config --list
```

# Membuat Repositori Baru Dalam Proyek

Repositori (repository) dalam bahasa indonesia artinya gudang. Repositori merupakan istilah yang digunakan untuk direktori proyek yang menggunakan Git.

Jika kita memiliki sebuah direktori dengan nama proyek-01 dan di dalamnya sudah menggunakan git, maka kita sudah punya repositori bernama proyek-01.

## Membuat Repositori

Pembuatan repositori dapat dilakukan dengan perintah git init nama-dir. Contoh:
```
git init proyek-01
```

![image](https://user-images.githubusercontent.com/68369091/174569892-089f89aa-3e3a-443e-a0f9-f1b1e7c75400.png)

Perintah tersebut akan membuat direktori bernama proyek-01. Kalau direktorinya sudah ada, maka Git akan melakukan inisialisasi di dalam direktori tersebut.

Perintah git init akan membuat sebuah direktori bernama .git di dalam proyek kita. Direktori ini digunakan Git sebagai database untuk menyimpan perubahan yang kita lakukan.

Hati-hati!

Kalau kita menghapus direktori ini, maka semua rekaman atau catatan yang dilakukan oleh Git akan hilang.

## Cara lain

Perintah berikut ini akan membuat repositori pada direktori saat ini (working directory).
```
git init .
```
Tanda titik (.) artinya kita akan membuat repository pada direktori tempat kita berada saat ini.

Perintah berikut ini akan membuat repositori pada direktori /var/www/html/camin/.
```
git init /var/www/html/camin
```

## .gitignore

.gitignore merupakan sebuah file yang berisi daftar nama-nama file dan direktori yang akan diabaikan oleh Git.

Perubahan apapun yang kita lakukan terhadap file dan direktori yang sudah masuk ke dalam daftar .gitignore tidak akan dicatat oleh Git.

Cara mengunakan .gitignore, buat saja sebuah file bernama .gitignore dalam root direktori proyek/repositori.

```
/cache
test.php
```

Pada contoh file .gitignore di atas, saya memasukan direktori cache dan file test.php. File dan direktori tersebut akan diabaikan oleh Git.

Pembuatan file .gitignore sebaiknya dilakukan di awal pembuatan repositori.

# Simpan Perubahan Revisi dengan Git Commit

Sekarang coba tambahkan sebuah file baru.
Sebagai contoh, saya akan menambahkan dua file HTML kosong.

Setalah ditambahkan, coba ketik perintah ```git status``` untuk melihat status repositorinya.

![image](https://user-images.githubusercontent.com/68369091/174570814-e62970c4-1a80-4602-b040-e986dc3e7bb8.png)

Berdasarkan keterangan di atas, saat ini kita berada cabang (branch) master dan ada dua file yang belum ditambahkan ke Git.

## Tiga Kelompok Kondisi File dalam Git

### Modified
Modified adalah kondisi dimana revisi atau perubahan sudah dilakukan, tetapi belum ditandai dan belum disimpan di version control. Contohnya pada gambar di atas, ada tiga file HTML yang dalam kondisi modified.

### Staged
Staged adalah kondisi dimana revisi sudah ditandai, tetapi belum disimpan di version control. Untuk mengubah kondisi file dari modified ke staged gunakan perintah git add nama_file. Contoh:
```
git add index.html
```
### Commited
Commited adalah kondisi dimana revisi sudah disimpan di version control. perintah untuk mengubah kondisi file dari staged ke commited adalah git commit.

## Melakukan Revisi Pertama

Baiklah, sekarang kita akan sudah tahu kondisi-kondisi file dalam Git. Selanjutnya, silahkan ubah kondisi tiga file HTML tadi menjadi staged dengan perintah git add.
```
git add index.html
git add about.html
git add contact.html
```
Atau kita bisa melakukannya seperti ini:
```
git add index.html about.html contect.html
```
atau:
```
git add *.html
```
Atau seperti ini (semua file dan direktori):
```
git add .
```
Setelah itu, cobalah ketik perintah git status lagi. Kondisi filenya sekarang akan menjadi staged.

![image](https://user-images.githubusercontent.com/68369091/174571528-d4805d30-8b4b-44ae-8f91-301061e230f9.png)

Setelah itu, ubah kondisi file tersebut ke commited agar semua perubahan disimpan oleh Git.
```
git commit -m "Commit pertama"
```
Setelah itu, coba cek dengan perintah git status lagi.

![image](https://user-images.githubusercontent.com/68369091/174571813-3fee8021-ad2f-4fc7-a3a6-fcc83a8aff69.png)

Selamat, revisi pertama sudah kita buat. Selanjutnya cobalah untuk membuat revisi kedua.

## Revisi Kedua

Ceritanya ada perubahan yang akan kita lakukan pada file apa saja. Pada contoh ini, pada file index.html.

Setelah itu ketik lagi perintah git status.

![image](https://user-images.githubusercontent.com/68369091/174572092-5d0c870a-7c3f-49f9-b597-b031a92ab124.png)

Terilhat di sana, file index.html sudah dimodifikasi. Kondisinya skarang berada dalam modified. Lakukan commit lagi seperti revisi pertama.

```
git add index.html
git commit -m "ditambahkan isi"
```

Dengan demikian, revisi kedua sudah disipan oleh Git. Mungkin anda belum tahu maksud dari argumen -m, argumen tersebut untuk menambahkan pesan setiap menyimpan revisi.

Sekarang Git sudah mencatat dua revisi yang sudah kita lakukan. Kita bisa ibaratkan revisi-revisi ini sebagai checkpoint pada Game. Apabila nanti ada kesalahan, kita bisa kembali ke checkpoint ini.

# Melihat Catatan Log Revisi

Git sudah menyediakan perintah git log untuk melihat catatan log perubahan pada respositori. Contoh penggunaannya:
```
git log
```
Maka kita akan melihat log perubahan apa saja yang sudah dilakukan dalam repositori.

## Beberapa opsi lain

Untuk menampilkan log yang lebih pendek, kita bisa menambahkan argumen --oneline.

```
git log --oneline
```

Untuk melihat log pada revisi tertentu, kita bisa memasukan nomer revisi/commit.

```
git log ffdc9c7c44a9aefeea4db0fb7d0cfe8c87a67ac1
```

Untuk melihat revisi pada file tertentu, kita dapat memasukan nama filenya.

```
git log index.html
```

# Melihat Perbandingan Revisi dengan Git Diff

Sekarang kita kan peljari perintah git diff, fungsinya untuk melihat perbedaan perubahan di revisi.

## Melihat Perbandingan Perubahan yang Dilakukan pada Revisi

Gunakan perintah berikut ini untuk melihat perubahan yang dilakukan pada revisi tertentu.
```
git diff ffdc9c7c44a9aefeea4db0fb7d0cfe8c87a67ac1
```
ffdc9c7c44a9aefeea4db0fb7d0cfe8c87a67ac1adalah nomer revisi yang ingin dilihat.

![image](https://user-images.githubusercontent.com/68369091/174573788-76f7222e-00ac-4606-ac25-298e7b23f415.png)

Lihatlah hasil di atas, simbol plus (+) artinya kode yang ditambahkan. Sedangkan kalau ada kode yang dihapus simbolnya akan menggunakan minus (-).

## Melihat Perbandingan pada File

Apa bila kita melakukan banyak perubahan, maka akan banyak sekali tampil output. Karena itu, kita mungkin hanya perlu melihat perubahan untuk file tertentu saja. Untuk melihat perbandingan perubahan pada file tertentu, gunakan perintah berukut.
```
git diff index.html
```
Perintah di atas akan melihat pebedaan perubahan pada file index.html saja.

## Melihat Perbandingan antar Revisi/Commit
Perintah untuk membandingkan perubahan pada revisi dengan revisi yang lain adalah sebagai berikut.

git diff <nomer commit> <nomer commit>
contoh:
```
git diff cf08ca0837cf26f1c595be36bb3a6b815e311be1 06f735af7724558164c87f6b1ce3ca7778eb1c1b
```

## Perbandingan antar cabang
```
git diff <nama cabang> <nama cabang>
```

# Perintah untuk Membatalkan Revisi
