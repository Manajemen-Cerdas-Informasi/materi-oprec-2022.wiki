# Membuat VPS di Digital Ocean

## Membuat projek di Digital Ocean

Dalam Digital Ocean, setiap resource dikelompokkan didalam projek. Oleh karena itu perlu dibuat sebuah projek untuk menyimpan resource yang digunakan untuk men-deploy aplikasi laravel.

![DO TUTORIAL](https://raw.githubusercontent.com/Manajemen-Cerdas-Informasi/materi-oprec-2022/main/4-deployment/src/do/do1.PNG)

Setelah projek berhasil dibuat, akan di redirect ke halaman utama projek. Langkah berikutnya adalah membuat vps menggunakan button create di navigasi atas. Pada Digital Ocean, vps memiliki nama `droplets`.

![DO TUTORIAL](https://raw.githubusercontent.com/Manajemen-Cerdas-Informasi/materi-oprec-2022/main/4-deployment/src/do/do2.PNG)

Pada halaman create droplet, terdapat beberapa opsi yang dapat dipilih, pilih opsi sebagai berikut:

Image Distributions : Ubuntu 20 LTS

Plan : Shared CPU Basic

CPU options : Regular with SSD, $5 / month

Datacenter Region : Singapore

Pada bagian authentication, pilih autentikasi menggunakan password dan masukkan password yang akan digunakan untuk mengakses vps dengan root privilege.

Hostname dapat diubah untuk memberikan nama droplets.

![DO TUTORIAL](https://github.com/Manajemen-Cerdas-Informasi/materi-oprec-2022/blob/main/4-deployment/src/do/do3.PNG)

Setelah berhasil membuat droplets, droplets akan muncul dibawah menu `Resources` dan `Droplets (1)` yang menandakan droplets telah berhasil dibuat. Jika nama droplets di tekan, akan muncul informasi mengenai droplets tersebut seperti IPv4 yang digunakan untuk ssh.

![DO TUTORIAL](https://raw.githubusercontent.com/Manajemen-Cerdas-Informasi/materi-oprec-2022/main/4-deployment/src/do/do4.PNG)