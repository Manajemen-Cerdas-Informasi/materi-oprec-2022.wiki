# Apa itu Laravel?

Laravel adalah sebuah framework PHP. Untuk bisa memahami ini maka kita harus membahas terlebih dahulu apa yang dimaksud dengan framework. Secara sederhana, framework adalah kumpulan kode program siap pakai dengan aturan penulisan tertentu yang bertujuan untuk memudahkan serta mempercepat pembuatan aplikasi. Lebih spesifik lagi, PHP framework adalah framework yang dibuat menggunakan bahasa pemrograman PHP.

Tujuan utama kenapa menggunakan framework adalah untuk mempercepat pembuatan aplikasi, karena di dalam framework sudah tersedia berbagai fitur siap pakai. Kita tinggal menggunakan fitur ini tanpa perlu membuat semuanya dari nol. Selain itu aturan penulisan di framework akan memaksa kita menggunakan cara penulisan yang baik (mengikuti standar best practice). Dengan menggunakan framework, ibaratnya kita memanfaatkan keahlian ribuan programmer
yang sudah lebih dahulu memikirkan apa yang harus dibuat dan bagaimana cara terbaik untuk membuatnya.

Framework PHP selain Laravel: **Code Igniter**, **Symfony**, **Yii**, **Zend**

## Instalasi Laravel

Beberapa requirement yang dibutuhkan untuk instalasi Laravel:
- **XAMPP**
<img src="https://user-images.githubusercontent.com/37539546/175508808-986e4039-9496-432f-a1a1-e251dcd32c15.png" width=600>

Karena di sini memakai Laravel 8, maka XAMPP yang digunakan harus versi 7.3 ke atas.

- **Composer**
<img src="https://user-images.githubusercontent.com/37539546/175509918-8c81792b-d6f2-4182-8ef4-4f411f363411.png" width=600>

Composer adalah aplikasi package manager untuk menginstall berbagai file PHP, terutama library dan framework PHP. Kita dapat mengambil file installer dari web resminya di [getcomposer.org](https://getcomposer.org/).

## Arsitektur Laravel

Perlu diketahui Laravel memakai arsitektur **MVC (Model-View-Controller)** sebagai basisnya. MVC adalah sebuah arsitektur perancangan kode program yang tujuannya untuk memecah kode program utama menjadi 3 komponen terpisah dengan tugas yang spesifik. Ketiga komponen tersebut adalah:

1. Pengaksesan database, disebut sebagai **Model**
2. Tampilan design (user interface), disebut sebagai **View**
3. Alur logika program, disebut sebagai **Controller**

<img src="https://user-images.githubusercontent.com/37539546/175512513-867d8d59-8171-483c-b458-f8fa02398437.png" width=600>

- Panah 1: setiap interaksi yang dilakukan user akan ditangani oleh Controller
- Panah 2: pengambilan data dari database (jika diperlukan), Controller akan memanggil Model
- Panah 3: setelah data dari Model diterima kembali oleh Controller, Controller meneruskan ke View
- Panah 4: pemrosesan data sebagai kode HTML & CSS di dalam View

## Folder Instalasi Laravel

Kalian bisa masuk pada folder **xampp** -> **htdocs**. Kemudian buat folder baru berisi project Laravel dengan menggunakan command berikut:

```
composer create-project --prefer-dist laravel/laravel="^8.0" coba01
```

Untuk penamaan folder bisa diganti sesuka hati.

Di folder project Laravel nanti akan ada beberapa sub-folder lagi, yaitu:
1. **App**: berisi berbagai file untuk aplikasi yang akan di bangun. Dalam folder inilah nantinya kita membuat Controller dan Model.
2. **Bootstrap**: berisi file app.php yang berfungsi sebagai bootstrap atau file pengaturan awal dari Laravel. Selain itu terdapat juga folder cache untuk meningkatkan performa aplikasi. Sebagai info tambahan, nama folder ini tidak ada kaitannya dengan framework CSS Bootstrap.
3. **Config**: berisi berbagai file konfigurasi Laravel. Folder ini cukup sering kita akses karena di sinilah berbagai pengaturan Laravel tersimpan.
4. **Database**: berisi folder dan file yang 'mengurusi' database seperti migrations, factories, dan seeds.
5. **Public**: berisi file index.php sebagai file awal dari semua request ke aplikasi Laravel. File index.php inilah yang nanti memanggil berbagai file-file lain. Namun kita tidak akan meng-edit file index.php ini secara langsung.
6. **Resource**: berisi file resource 'mentah' seperti file CSS dan JavaScript. Di sini juga nantinya kita membuat view.
7. **Routes**: berisi file yang akan menangani proses routing.
8. **Storage**: berisi tempat penyimpanan file yang di generate oleh Laraval, seperti file log. Jika kita membuat form upload, file tersebut juga bisa disimpan di sini.
9. **Test**: berisi file untuk proses testing seperti PHPUnit.
10. **Vendor**: berisi berbagai file internal framework Laravel. Di sinilah semua library dependency Laravel berada.

## A. View

Untuk mempermudah perawatan suatu aplikasi, biasanya terdapat pemisahan terhadap bagian logika bisnis dan juga bagian presentasi atau bagian yang ditampilkan ke pengguna. Pada Laravel, untuk bagian presentasi ini ditangani oleh View. Sebenarnya kita bisa saja langsung menuliskan kode HTML pada route ataupun controller, namun hal ini akan membuat perawatan aplikasi menjadi semakin sulit. View pada Laravel ini biasanya disimpan di folder `resource/views`, dan biasanya berisi kode HTML.

Laravel merupakan kerangka kerja berbasis MVC, dimana dalam V dalam MVC tersebut merupakan kependekan dari View. View ini adalah data yang akan ditampilkan kepada pengguna pada browser mereka dan pengguna juga dapat berinteraksi dengan View ini. Pada tutorial di bawah akan dijelaskan cara membuat, menampilkan, dan memberikan data ke dalam View. 

Langkah pertama yaitu membuat view. Untuk membuat view, kita dapat langsung membuat file pada folder `resource/views`. Nama yang diberikan harus diakhiri dengan `.blade.php` untuk dapat menggunakan templating engine Laravel yaitu Blade.

Setelah membuat file view, selanjutnya kita bisa mulai mengisi file tersebut dengan kode HTML dan merender view tersebut dengan menggunakan global `view` helper atau juga dapat menggunakan `View` facade.

Isi dari view yang kita tampilkan bisa saja berubah sesuai dengan data yang diinginkan. Kita dapat memberikan data ke dalam view yang dapat ditampilkan dengan bantuan templating engine Blade.
Untuk mengirimkan data ke view, dapat digunakan beberapa cara :
- Menggunakan Associative Array
```ruby
Route::get('/penulis', function () {
    $authors = [
        [
            "name" => "Joanne Rowling",
            "penname" => "J. K. Rowling or Robert Galbraith",
            "born" => "Gloucestershire, 31 July 1965", 
        ],

        [
            "name" => "Pramoedya Ananta Toer",
            "penname" => "Pramoedya Ananta Toer",
            "born" => "Blora, 6 February 1925",
        ]
    ];

    return view('penulis', [
        "title" => "Penulis",
        "authors" => $authors
    ]);
});
```
- Menggunakan fungsi `with` milik `view` helper
```ruby
Route::get('/', function () {
    $daftar_buku = [
        [
            "judul" => "Harry Potter and the Philosopher's Stone",
            "slug" => "harry-potter-pilosopher-stone",
            "penulis" => "J.K. Rowling",
            "penerbit" => "Bloomsbury",
            "tahun_terbit" => "1997",
            "isbn" => "0-7475-3269-9",
        ],

        [
            "judul" => "Bumi Manusia",
            "slug" => "bumi-manusia",
            "penulis" => "Pramoedya Ananta Toer",
            "penerbit" => "Hasta Mitra",
            "tahun_terbit" => "1980",
            "isbn" => "9799731232",    
        ],
    ];

    return View::make('daftarbuku')
                ->with('title', 'Daftar Buku')
                ->with('books', $daftar_buku);
});
```
- Menggunakan fungsi `compact` PHP

Fungsi ini membuat array yang mengandung variabel dan nilai dari variabel itu.
```ruby
Route::get('lists/{slug}', function($slug) {
    $daftar_buku = [
        [
            "judul" => "Harry Potter and the Philosopher's Stone",
            "slug" => "harry-potter-pilosopher-stone",
            "penulis" => "J.K. Rowling",
            "penerbit" => "Bloomsbury",
            "tahun_terbit" => "1997",
            "isbn" => "0-7475-3269-9",
        ],

        [
            "judul" => "Bumi Manusia",
            "slug" => "bumi-manusia",
            "penulis" => "Pramoedya Ananta Toer",
            "penerbit" => "Hasta Mitra",
            "tahun_terbit" => "1980",
            "isbn" => "9799731232",
        ],
    ];

    $store_book = [];
    
    foreach($daftar_buku as $b) {
        if ($b["slug"] == $slug) {
            $store_book = $b;
        }
    }

    $title = "Detail Buku";
    $book = $store_book;
    
    return view('book.detail', compact('title', 'book'));
});
```