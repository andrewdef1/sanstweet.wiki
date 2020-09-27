# PANDUAN INSTALASI SANSTWEET


## I.	Pendahuluan

Produk yang dibuat adalah Sistem yang dapat digunakan untuk memprediksi klasifikasi sentimen masyarakat terhadap suatu topik maupun sebuah prodak di media sosial twitter. dengan menggunakan algoritma Naive Bayes Classifier untuk melakukan proses klasifikasi. Produk ini dibuat secara web-based programming.
1. Instalasi XAMPP, yang berperan sebagai web server sekaligus database server.
2. Import database.
3. Instalasi source source code program.


## II.	Instalasi XAMPP

1. Jalankan XAMPP installer, maka akan tampil kotak dialog berikut :

2. Pilih komponen yang akan digunakan, sebenarnya untuk menggunakan aplikasi SANSTWEET hanya dibutuhkan Apache server dan MySQL server, akan tetapi direkomendasikan untuk memilih semua agar XAMPP dapat digunakan untuk kepentingan lain dimasa yang akan mendatang.

3. Tentukan folder tempat XAMPP tersebut akan disimpan dalam komputer
dengan mengeklik tombol Browse. Selanjutnya Klik tombok Next.

4. Akan tampil beberapa kotak dialog seperti berikut, klik next
 
5. Akan tampil beberapa kotak dialog seperti berikut, klik install

6. Tunggu sampai proses instalasi selesai kemudian tekan finish. Centang opsi seperti gambar dibawah sehingga aplikasi XAMPP berjalan setelah semua proses selesai.

7. Setelah instalasi selesai, dan ketika XAMPP pertama kali dijalankan akan diminta untuk memilih bahasa, pilih English kemudian klik ok. Secara default belum ada service yang berjalan
 
8. Aktifkan service Apache dan MySQL server dengan menekan tombol Start pada tab action, sehingga aka nada status running seperti berikut :


## III.	Instalasi Database

1. Masuk melalui browser ketikkan http://localhost/phpmyadmin
2. Buat Database baru dengan nama “sanstweet” :
3. Import Database
4. Buka folder database yang ada didalam folder SANSTWEET, pilih “sanstweet.sql”


## IV.	Instalasi Source Code

1. Unzip file SANSTWEET yang telah diunduh
2. Copy folder SANSTWEET kedalam folder XAMPP >> htdocs
3. Buka browser, masuk ke http://localhost/sanstweet/dashboard.php
4. Instalasi berhasil
 


# PANDUAN PENGGUNAAN SANSTWEET

## 1. SKEMA TAMPILAN HALAMAN TRAINING / LATIH

• Saat pertama kali mengakses SANSTWEET dengan mengakses localhost/sanstweet/dashboard.php melalui browser, kita akan diarahkan ke halaman home, dihalaman tersebut terdapat side menu pertama kita memilih menu import data training.


### A. Persiapan Data Latih

Berikut merupakan tampilan halaman import data training.

• Kita dapat mengisi data training / latih dengan mengupload file .csv sesuai format, untuk mendownload format klik Download Format (pada demo kali ini data yang digunakan adalah dataset sentiment tweet tentang DC Universe berbahasa Indonesia yang telah diklasifikasikan secara manual dan dibagi menjadi sentiment positif, netral dan negatif)

• Untuk mengimport data training yang sudah disipkan dapat dengan mengklik tombol Preview lalu akan muncul dataset dan pilih import.

• Setelah data training sudah diisi maka halaman training kurang lebih akan menampilkan informasi seperti berikut ini :

• Klik PREPROSES DATA untuk melakukan proses preprocessing.

• Klik RESET DATA untuk mereset atau menghapus semua data training

• Setelah berhasil maka akan muncul hasil dari preprocessing dari masing data. 
 
 
### B.	Hitung Bobot Terms

• Setelah itu, kita berpindah ke halaman bobot terms

• Berikut merupakan tampilan bobot term sebelum bobot dihitung. Untuk menghitung bobot kita dapat menggunakan tombol PROSES BOBOT TERM.
 
• Setelah proses hitung selesai, maka kita akan dibawa ke halaman bobot terms yang sekarang sudah menampilkan informasi bobot yang sudah dihitung.

  
### C.	Hitung Bobot Bayes

• Setelah itu, kita berpindah ke halaman bobot bayes

• Berikut merupakan tampilan bobot bayes sebelum bobot dihitung. Untuk menghitung bobot kita dapat menggunakan tombol PROSES NAIVE BAYES.

• Setelah proses hitung selesai, maka kita akan dibawa ke halaman bobot bayes yang sekarang sudah menampilkan informasi bobot yang sudah dihitung.

• Setelah semua proses sudah dilakukan dengan benar, maka sekarang kita akan beralih ke halaman data testing / uji.
 

## 2.	SKEMA TAMPILAN HALAMAN TESTING / UJI

• Pada halaman uji / testing tersedia fungsi untuk memprediksi sentimen tweet

• Akurasi aplikasi ini tergantung pada kualitas data training

• Ada beberapa tahapan yang harus dilakukan dalam menggunakan menu testing / uji, antara lain :

### A.	Crawling

• Berikut merupakan tampilan dimana belum ada data uji yang tersimpan di database.

• Kita dapat menggunakan tombol PROSES CRAWLING TWEET untuk mendapatkan sejumlah tweet yang dihitung 7 hari kebelakang dimulai dari hari kita menekan tombol tersebut.

• Untuk melakukan crawling dibutuhkan koneksi internet.
 
• Berikut merupakan tampilan halaman dataset testing dimana sudah tersedia data uji yang merupakan hasil dari proses crawling dan disimpan di database
 
### B.	Preprocessing

• Setelah data testing / uji sudah berhasil didapatkan, langkah selanjutnya adalah megakses halaman preprocessing data testing

• Klik tombol PREPROSES DATA untuk melakukan proses preprocessing.
 

### C.	Klasifikasi

• Setelah data testing / uji telah didapatkan dan sudah melalui proses preprocessing maka langkah selanjutnya adalah prediksi sentimen berdasarkan data testing.

• Berikut merupakan halaman klasifikasi data testing.

• Klik tombol PROSES KLASIFIKASI untuk melakukan proses klasifikasi / prediksi sentimen.

• Berikut merupakan tampilan dari halaman data testing – klasifikasi yang merupakan tahapan akhir dari penggunaan aplikasi ini.

• Dari halaman ini, kita dapat menarik kesimpulan bahwa sistem memprediksi sentimen terhadap DC Universe berdasarkan tweet berbahasa Indonesia yang diambil 7 hari kebelakang semenjak proses crawling dilakukan adalah : Tweet Positif : 16, Tweet Netral 17, Tweet Negatif 1.

*• Catatan : Untuk saat ini dalam perhitungan akurasi belum bisa dihitung secara otomatis.

*• Catatan : Kualitas akurasi prediksi klasifikasi akan bergantung pada kualitas data training dan proses preprocessing. 

