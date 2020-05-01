Nama : Sidiq Muhammad Nurcholis

NIM  : 1700016012

# VISUALISASI INFORMASI gcharts
Bagian terpenting dari visualisasi data adalah menentukan problem statement. Problem statement tersebut merupakan panduan bagi kita untuk menentukan variabel yang diolah lebih lanjut. Problem statement juga menentukan algoritma yang kita gunakan untuk menghasilkan struktur data yang tepat.
fungsi dari visualisasi data adalah:
- Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus.
- Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses.
- Membantu pengguna untuk menentukan keputusan.

hal yang perlu disiapkan
 • Codeigniter v3.1.11 (PHP Framework) 
 • Uikit v3.4.0 (UI Framework)
 • Google Charts (Visualization Framework)

## Apa itu Codeigniter?
Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. Codeigniter dapat diperoleh dengan cara mengunduh di website resminya. disini saya sudah mendowload dan sudah saya ganti nama menjadi visin-gcharts
![ci](https://user-images.githubusercontent.com/43957717/80789428-30f6a280-8bb6-11ea-93e7-113f59b5cd2b.JPG)

## Menentukan Data Row
Data row dapat bersumber dari berbagai macam sumber daya terstruktur misalnya sql, json, excel, csv, atau xml. Data row tersebut harus disesuaikan dengan framework pengembangan yang kita gunakan. Misalnya jika kita menggunakan Codeigniter sebagai framework pengembangan maka data row harus tersedia dalam format array PHP. Sumber data dapat berupa sql database atau JSON file.

Studi kasus ini menggunakan sumber data dalam format file JSON. Oleh sebab itu kita memerlukan prosedur untuk mengkonversi data pada file JSON menjadi data dalam format Array PHP.

## Menyiapkan Data dalam File JSON
Studi kasus ini adalah menggunakan sumber data dari file JSON. Anda dapat memperoleh data tersebut di repostori Github. Untuk menggunakan file JSON tersebut pada project Codeigniter, buat folder pada proyek Codeigniter visin-gcharts/assets dan letakkan file json di dalamnya.

Berdasarkan data row yang sudah kita peroleh, problem statement dapat kita susun. Problem statement yang mungkin diperoleh dari data row terebut diantaranya adalah:

- Bagaimana data penjualan berdasarkan region
- Bagaimana data penjualan berdasdarkan sales
- Bagaimana data penjualan berdasarkan produk
- Bagaimana data penjualan berdasarkan bulan di tahun tertentu

Problem statement tidak terbatas seperti yang dicontohkan diatas. Penentuan problem statement sangat dipengaruhi oleh target pengguna. Oleh sebab itu, sebaiknya kita menentukan target pengguna terlebih dahulu dan juga melakukan wawancara untuk memperoleh problem statement yang tepat.

Data penjualan kita peroleh dari variabel Units untuk setiap item yang terjual. Oleh sebab itu pada tahap berikutnya kita perlu untuk menentukan algoritma agar diperoleh akumasi jumlah units berdasarkan kategori yang kita tentukan.

## VISUALSASI MENGGUNAKAN CI
 untuk mengatur keseluruhan tampilan grafik yang akan kita buat yang pertama harus dilakukan membuat layout yang diletakkan di file view/visin.php

![v5](https://user-images.githubusercontent.com/43957717/80791270-5c2fc080-8bbb-11ea-91e1-6b452a0ebf74.JPG)
![v6layout](https://user-images.githubusercontent.com/43957717/80791203-1115ad80-8bbb-11ea-84f3-5f55efa4520c.JPG)
![v7akhir](https://user-images.githubusercontent.com/43957717/80791278-68b41900-8bbb-11ea-83dc-31e266e2f74e.JPG)

 Jika format data sudah sesuai maka selanjutnya adalah memvisualkan data menggunakan Google Charts. Pertama, pastikan kode pada file controllers/Visin.php adalah seperti berikut:

- pada awal untuk membuat sub funsi dari grafik

![control](https://user-images.githubusercontent.com/43957717/80791489-fa238b00-8bbb-11ea-9fe6-0a1142eff59d.JPG)

-  Data Penjualan Berdasarkan Region
   Format Tabulasi
   Format tabulasi yang kita harapkan adalah:
   Central=n , West = n , East=n

   Algoritma Konversi
   Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. Ikuti 
   algoritma berikut untuk membuatnya:

   1. Buatlah variabel array C.
   2. Lakukan perulangan untuk setiap data.
   3. Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.
   4. Jika terdapat region yang sama dalam C maka jumlahkan unit.

   algoritmanya dikonversikan ke php dan dimasukkan di file controllers/Visin.php

![2region](https://user-images.githubusercontent.com/43957717/80808141-14279280-8be9-11ea-8430-ef81565a3907.JPG)

- Data Penjualan Berdasarkan Sales
  Proses pengolahan data untuk mengerjakan problem statement ini adalah seperti pada visualisasi sebelumnya. Pada bagian 
  ini akan ditampilkan kode-kode yang berkaitan dengan visualisasi yang dimaksud.

 Untuk membuat visualisasi penjualan berdasarkan sales, update file controllers/Visin.php sehigga menjadi seperti berikut:

![3seles](https://user-images.githubusercontent.com/43957717/80808218-40dbaa00-8be9-11ea-9322-f34868d30a28.JPG)

- Data Penjualan Berdasarkan Produk

Update file controllers/Visin.php

![4produk](https://user-images.githubusercontent.com/43957717/80808298-72ed0c00-8be9-11ea-87e4-061a338a66d4.JPG)

- Data Penjualan Berdasarkan Bulan di Tahun Tertentu
Struktur data yang diharapkan untuk menampilkan data penjualan berdasdarkan bulan di tahun tertentu adalah sebagai berikut:

![5bulanan](https://user-images.githubusercontent.com/43957717/80808355-90ba7100-8be9-11ea-8f05-5b0ea3079bce.JPG)

Kemudian untuk menampilkan grafiknya kita perlu mengupdate file views/visin.php

![v1api](https://user-images.githubusercontent.com/43957717/80808518-eabb3680-8be9-11ea-8f82-d345a79174f2.JPG)

![v2](https://user-images.githubusercontent.com/43957717/80808519-eb53cd00-8be9-11ea-8739-41fab81d3e8e.JPG)

![v3](https://user-images.githubusercontent.com/43957717/80808507-e7c04600-8be9-11ea-9fe1-86415156ac85.JPG)

![v4](https://user-images.githubusercontent.com/43957717/80808513-e8f17300-8be9-11ea-8794-b190a78e9159.JPG)


### Hasil visualisasi dan menjalankan browser

![hasil](https://user-images.githubusercontent.com/43957717/80821137-65904b80-8c02-11ea-81da-1ebd82e1245f.JPG)

1. 

![g1region](https://user-images.githubusercontent.com/43957717/80821382-cfa8f080-8c02-11ea-83e0-56b1d3f5961b.JPG)

Disini algoritma konversi yang terjadi adalah jika terdapat region yang sama dalam region maka jumlah units bertambah.


2. 

![g2](https://user-images.githubusercontent.com/43957717/80821384-d0418700-8c02-11ea-9fba-78a6a8fa919e.JPG)

Disini algoritma konversi yang terjadi adalah jika terdapat sales yang sama dalam rep maka jumlah units bertambah.

3. 

![g3](https://user-images.githubusercontent.com/43957717/80821386-d172b400-8c02-11ea-9a41-a0360b41763d.JPG)

Disini algoritma konversi yang terjadi juga sama jika terdapat produk yang sama dalam item maka jumlah units bertambah.

4. 

![g4](https://user-images.githubusercontent.com/43957717/80821381-cddf2d00-8c02-11ea-93ff-936a352ce6a2.JPG)

bar chart yang ini memiliki algoritma fungsi yang sedikit berbeda karena memiliki 2 data yang dibandingkan menjadi 1 variabel



