# 1. Penggabungan Tabel dari Relasi Kolom
## Pendahuluan
Aku terlonjak kaget ketika merasakan sentuhan tangan di balik pundakku. Ternyata Senja. Dahinya mengernyit, menatapku penuh tanya. “Kamu tampak kebingungan, Aksara. Ada masalah?”

Hening sejenak. Aku menimbang-nimbang apakah akan menyampaikan kegelisahanku pada Senja. Kutengok jam dinding di seberang meja, sudah setengah jam aku berkutat sendiri dalam ketidaktahuan. Lebih baik bertanya.

“Ini, Nja. Aku dapet laporan mengenai transaksi penjualan produk kotak pensil dan flashdisk 32 GB cabang X. Sudah aku coba utak-atik dan lihat, aku nemuin kalau tabel data penjualannya enggak berisi kolom nama produk, jadi aku benar-benar bingung untuk mengidentifikasi tiap kategori produknya,” curhatku akhirnya.

Aku melihat Senja tersenyum dan mendorong bangku yang teronggok di pojok ke sebelahku. “Kalau kamu sudah mahir SQL ini akan mudah. Untuk mendapatkan kolom nama produk, kamu hanya perlu menggabungkan tabel data penjualan dengan tabel lain di database yang berisi detail produk termasuk nama_produk, mekanisme penggabungan ini disebut JOIN,” jelas Senja sembari mengarahkanku.

“Dengan JOIN, beberapa tabel pada suatu database bisa digabungkan satu sama lain. Kemampuan inilah sebenarnya ciri khas dan kekuatan yang membedakan RDMS dengan sistem database lain. Sudah dapat gambarannya, Aksara?” lanjut Senja.

Kepala mengangguk sedikit. Aku perlu mempraktikkan sendiri agar lebih jelas. Seperti tahu keinginan dan maksudku, Senja mengajakku untuk menyelesaikan studi kasus lebih sederhana.

“Oke, mari kita coba praktikkan penggunaannya lebih konkrit dengan dua contoh tabel sederhana, yaitu ms_item_warna dan ms_item_category, sehingga kita dapat dengan mudah memahami penggunaan JOIN. Jadi, kamu juga lebih mudah menyelesaikan kasus tadi.”

“Siap!” Mataku berbinar.

## Tabel pertama:ms_item_warna
“Oke, contoh tabel pertama yang akan kita gunakan sebagai bahan latihan adalah tabel **ms_item_warna** seperti terlihat berikut ini,” bimbing Senja sambil memperlihatkan layar laptopnya padaku:

“Tabel ini terdiri dari dua kolom yang berisi informasi nama buah atau sayuran dengan warnanya, dan memiliki delapan baris data,” ujar Senja.

“Lalu, bagaimana langkah selanjutnya?” tanyaku menunggu.

“Selanjutnya, jika permasalahan kita adalah ingin mengetahui informasi tidak hanya mengenai warna tetapi juga jenis/kategori dari setiap nama barang apakah tergolong sayuran atau buah, maka kita tidak dapat memperoleh informasi tersebut jika hanya berdasarkan tablel ms_item_warna. Oleh karena itu, kita perlu menghubungkan tabel tersebut dengan tabel lain yang berisi informasi tersebut, yaitu tabel **ms_item_kategori**.”


## Tabel kedua:ms_item_kategori
“Perhatikan kembali ya, Aksara. Kalau ini contoh tabel kedua, yakni tabel **ms_item_kategori** seperti terlihat berikut ini.”

Tabel ini terdiri dari dua kolom yang berisi informasi nama tumbuhan dengan kategorinya, dan memiliki delapan baris data.

“Nah, sekarang kita telah memiliki tabel kedua yaitu tabel ms_item_kategori yang memiliki delapan baris data dan berisi informasi mengenai nama tumbuhan dengan kategorinya. Sama seperti permasalahan di tabel sebelumnya, jika kita hanya memiliki tabel ms_item_kategori maka kita tidak dapat memperoleh informasi mengenai nama dan warna tumbuhan. Oleh karena itu, kita bisa menggabungkan kedua tabel tersebut menjadi satu tabel baru yang berisi informasi lengkap mengenai nama, warna dan kategori setiap barang/item, “ tambah Senja.

Aku mengangguk paham.

“Kalau sudah cukup mengerti contoh dua tabel tadi, kamu bisa kerjakan tugas praktik dan kuisnya. Saya akan memperhatikan.”

Aku pun kembali mengambil alih laptop

## Tugas Peraktek
Cobalah ketik query pada code editor untuk melihat keseluruhan isi dari kolom tabel ms_item_kategori dan ms_item_warna.

Jika berjalan dengan benar query-nya dan kemudian berjalan dengan lancar maka akan mendapatkan hasil berikut:


## Quiz: Mana kolom dari kedua tabel yang memiliki kecocokan data ?
## Quiz: Mana data dari pasangan key column yang cocok ?

## Key Columns
## Menggabungkan Tebel dengan Key Column
## Penjelasan Query Penggabungan Tabel
## Penjelasan Hasil Penggabungan Tabel
## Penjelasan Proses Penggabungan Tabel
## Quiz:Mana Query Penggabungan Tebel yang benar?
## Quiz: Mana Penjelasan Hasil Penggabungan yang benar?

## Bagaimana Jika urutan Tabel diubah?
## Menggunakan Prefix Nama Tabel
## Penggabungan Tanpa Kondisi
## Quiz: Berapa Jumlah Baris Hasil "Join Tanpa Kondisi" Berikur ?
## Kesimpulan
------------------
# 2. INNER JOIN
## Pendahuluan
## Syntax INNER JOIN
## Tugas Praktek: Menggunakan INNER JOIN (1/3)
## tabel tr_penjualan dan tabel ms_produk
## QUIZ: Mengidentifikasi Key Column tebel tr_penjualan dan ms_produk
## Tugas Praktek: Menggunakan INNER JOIN (2/3)
## Memahami Proses dan Hasil Query dengan INNER JOIN
## Syntax INNER JOIN - Memilih Beberapa Kolom Untuk Ditampilkan
## Tugas Praktek: Menggunakan INNER JOIN (3/3)
## Kesimpulan
-------------------
# 3. UNION
## Pendahuluan
## Penggabungan hasil SELECT secara "Vertikal"
## Tabel yang Akan Digabungkan
## Menggunakan UNION
## Menggunakan UNION dengan Klausa WHERE
## Menyelaraskan (Conforming) Kolom
## Menggunakan UNION dan menyelaraskan Kolom-Kolomnya
## Perbedaan antara UNION dan JOIN
## Quis
## Kesimpulan
------------------------
# 4. Mini Project
## Pendahuluan
## Project INNER JOIN
## Poject UNION
## Hasil Belajarku