# Fungsi di SQL
## Pendahuluan
Buat jadi analis data itu belajarnya banyak banget. Kemarin aku baru saja kelar belajar tentang ‘Python’, tapi kata Senja, aku masih perlu tahu soal SQL atau _Structure Query Language_. SQL ini nantinya akan jadi tools yang membantuku dalam menganalisis data perusahaan.

Apalagi, sebentar lagi perusahaan bakal merilis data penjualan tahun lalu. Jadi butuh sekali analis data untuk mengolahnya menjadi data berbentuk agregasi, bukan lagi raw data. Mendengarnya saja aku masih bingung.

“Senja, _I really need your help!_” kataku akhirnya setelah membaca isi modul.

“Oke, jadi kamu bingung di bagian apa? Biar saya bantu jelaskan,” ujar Senja.

Untungnya aku punya mentor sebaik Senja.

## Fungsi Scalar vs Fungsi Aggregate
“Bagian fungsi nih, Nja. Boleh kasih tahu perannya apa dalam pengolahan data?” Aku mulai bertanya.

“Oke, begini Aksara. Fungsi adalah metode yang digunakan untuk melakukan operasi data di database. Operasi ini bisa berupa kalkulasi numerik seperti sum, count, avg, etc; atau operasi non-numerik seperti string concatenations dan sub-strings. SQL Function dapat dibagi ke dalam 2 kategori, yaitufungsi scalar dan fungsi aggregate.”

Penjelasan Senja mengundang pertanyaan baru di benakku.

“Hm, apa aja sih bedanya fungsi skalar dan fungsi aggregate?”

“Fungsi skalar dalam SQL digunakan untuk mengembalikan nilai tunggal (single value) dari suatu nilai input yang diberikan, sedangkan fungsi agregat dalam SQL digunakan untuk melakukan perhitungan pada sekelompok nilai dan kemudian mengembalikan nilai tunggal. Nah, biar lebih mudah dipahami mari kita bahas dan praktekkan fungsi-fungsi dari kedua kategori ini.”

Aku mengangguk. “Oke, Nja. Sejauh ini paham. Aku coba pelajari lagi yah modulnya. Kalau ada yang bingung, boleh kutanya lagi?”

“Silakan

## Fungsi Skalar Matematika
“Nja, ini aku nemu jenis fungsi lain. Fungsi skalar matematika. Ini apa yah?” sahutku sekali lagi.

“Kamu sudah belajar sampai fungsi skalar ya, Aksara. Oke  kalau begitu fungsi skalar pertama yang akan kita bahas adalah fungsi skalar untuk numerik value. Fungsi ini umumnya digunakan jika kita ingin melakukan operasi matematika di SQL secara cepat dan efektif. Di SQL sendiri ada banyak fungsi matematika,” jelas Senja rinci.

“Memangnya fungsi-fungsi apa saja yang bisa dilakukan di SQL?”

“Untuk mengecek fungsi-fungsi apa saja yang bisa dilakukan di SQL, kita bisa membuka dokumentasi fungsi SQL di sini: https://www.postgresql.org/docs/9.5/functions-math.html, untuk postgresql database dan di sini: https://dev.mysql.com/doc/refman/8.0/en/mathematical-functions.html, untuk mysql database. Nah, sebagai bahan praktik kamu agar lebih paham kamu bisa coba beberapa fungsi saja yang umumnya digunakan seperti ini,” ujar Senja sambil mengajakku menyimak isi tampilan layar laptopnya:

Untuk memudahkan pemahaman, aku diberikan Senja tabel dummy berisi nilai siswa semester 1 dan 2 di suatu sekolah. Berikut contoh penggunaan fungsi skalar dengan menggunakan tabel dummy: 

Tabel: **students**

## Fungsi Skalar Matematika - ABS()
Fungsi **ABS( )**

Syntax: 

`SELECT ABS(ColumnName)  `
`FROM TableName; `

`Select StudentID, FirstName, LastName,  Semester1, Semester2, ABS(MarkGrowth) as MarkGrowth FROM students`

### Tugas:
Ketiklah contoh yang diberikan pada baris di atas dengan live code editor.

`Select StudentID, FirstName, LastName,  Semester1, Semester2, ABS(MarkGrowth) as MarkGrowth FROM students`

Output: 

## Fungsi Skalar Matematika - CEILING()
Fungsi **CEILING()**

Syntax:

`SELECT CEILING(ColumnName)  `
`FROM TableName;`

Contoh.
Select StudentID, FirstName, LastName, CEILING(Semester1) as Semester1, CEILING(Semester2) as Semester2, MarkGrowth from students

### Tugas:
Ketiklah contoh yang diberikan pada baris di atas pada live code editor.

Output: 

## Fungsi Skalar Matematika - FLOOR()
Fungsi FLOOR()

Syntax: 

`SELECT FLOOR(ColumnName)  `
`FROM TableName;`

Contoh.
`Select StudentID, Firstname, LastName, FLOOR(Semester1) as Semester1, FLOOR(Semester2) as Semester2, MarkGrowth from students`

### Tugas:
Ketiklah contoh yang diberikan pada baris di atas pada live code editor.

`Select StudentID, Firstname, LastName, FLOOR(Semester1) as Semester1, FLOOR(Semester2) as Semester2, MarkGrowth from students`

Output: 

## Fungsi Skalar Matematika - ROUND()
Fungsi **ROUND()**

Syntax: 

`SELECT ROUND(ColumnName)  `
`FROM TableName;`

Contoh. 
`Select StudentID , FirstName, LastName, ROUND(Semester1,1) as Semester1, ROUND(Semester2,0) as Semester2, MarkGrowth from students`

Tugas:
Ketiklah contoh yang diberikan pada baris di atas pada live code editor.

`Select StudentID , FirstName, LastName, ROUND(Semester1,1) as Semester1, ROUND(Semester2,0) as Semester2, MarkGrowth from students`

Output

## Fungsi Skalar Matematika - SQRT()
Fungsi SQRT()

Syntax: 

`SELECT SQRT(ColumnName) `
`FROM TableName; `

Contoh: 
`select StudentID, FirstName, LastName, SQRT(Semester1) as Semester1, Semester2, MarkGrowth from students`

### Tugas:
Ketiklah contoh yang diberikan pada baris di atas pada live code editor.
`select StudentID, FirstName, LastName, SQRT(Semester1) as Semester1, Semester2, MarkGrowth from students`
Output:

## Tugas Peraktek
Tugas:
Gunakan fungsi MOD() untuk menghitung nilai sisa jika nilai Semester1 dibagi 2 dan fungsi EXP() untuk menghitung nilai eksponensial dari nilai MarkGrowth. Gunakan kedua fungsi tersebut dalam satu SELECT-Statement. 

`Select StudentID, FirstName, LastName, MOD(Semester1,2) as Semester1, Semester2, EXP(MarkGrowth) from students`

Jika berhasil, berikut output tabel yang diperoleh: 

+-----------+-----------+----------+--------------------+-----------+------------------------+

| StudentID | FirstName | LastName | Semester1          | Semester2 | EXP(MarkGrowth)        |

+-----------+-----------+----------+--------------------+-----------+------------------------+

|         1 | Jose      | Mohit    | 0.5499999999999972 |      72.6 | 0.00031910192248120326 |

|         2 | Lala      | Karlina  | 0.8499999999999943 |     65.35 |     1808.0424144560632 |

|         3 | Sultan    | Hadi     | 1.3200000000000003 |     50.25 |  0.0072265032813764625 |

|         4 | Jaya      | Usman    |  0.730000000000004 |      77.4 |     11271.131485524471 |

|         5 | Anjali    | Wijaya   |               0.25 |     90.75 |     4.4816890703380645 |

+-----------+-----------+----------+--------------------+-----------+------------------------+


# Fungsi Text di SQL
## Fungsi Text
“Aku sudah cukup paham soal fungsi skalar matematika, Nja. Thank you!”

“Sip, tapi jangan senang dulu, karena masih ada fungsi lain. Sekarang kita akan membahas tentang fungsi skalar untuk text/string value. Fungsi ini digunakan jika kita ingin melakukan operasi pada text atau karakter di SQL, misalnya, mengubah huruf kecil ke huruf besar, menghitung jumlah karakter dari text, dll. Fungsi skalar text di SQL juga cukup banyak.”

Aku menarik napas panjang, kukira fungsi skalar hanya tadi saja.

“Jadi, aku bisa cek di mana untuk fungsi skalar text?”

“Sama seperti fungsi skalar matematika, kita juga bisa mengecek fungsi - fungsi skalar text di dokumentasi postgresql: https://www.postgresql.org/docs/9.1/functions-string.html; dan dokumentasi mysql: https://dev.mysql.com/doc/refman/8.0/en/string-functions.html.  Aku kirim ya link ini ke kamu, Aksara.”

Aku segera mengecek kotak masuk emailku.

“Untuk  bahan praktik, kita akan mencoba beberapa fungsi saja yang sering digunakan saja, Aksara, yang ini,” tambah Senja sembari menunjuk tabel fungsinya untukku:
* concat() : Menggabungkan semua argumen/input, NULL value akan diabaikan, Contok ( concat('abcde',2, NULL,22), Hasilnya : abcde222 )
* split_part() : Membagi string/text berdasarkan delimiter/pemisahan yang ditentukan, kemudian mengembalikan value berdasrkan posisi string yang diinginkan (hitungan posisi mulai dari 1). Contoh : split_part('abc@def@ghi','@',2) - hailnya : def
* substr() : mengektrak karakter/string yang diinginkan, Contoh : substr('alhabet', 3, 2) - hasilnya : ph
* length() : Menghitung jumlah karakter dalam string/text, Contoh : length('jose') - Hasilnya : 4
* replace() : Mengganti karakter dalam suatu string, COntoh : replace ('abcdefabcdef', 'cd', 'XX') - Hasil : abXXefabXXef
* trim() : Menghapus karakter dalam suatu string, Contoh : 
* upper() : mengubah huruf kecil ke huruf besar , Contoh : upper('tom') - HASIL (TOM)
* lower() : Mengubah huruf besar ke huruf kecil , Contoh : lower ('TOM') - Hasil (tom)

## Fungsi Text - COUNCAT()
Fungsi CONCAT()

Syntax: 

`SELECT CONCAT(ColumnName1, ColumnName2, ColumnNameN)  `
`FROM TableName`; 

Contoh:
`Select StudentID,CONCAT(FirstName, LastName) as Name, Semester1, Semester2, MarkGrowth from students`

## Fungsi Text - SUBSTRING_INDEX()
Syntax: 

`SELECT SUBSTRING_INDEX(column, delimiter, index to return)  `
`FROM TableName; `

Keterangan:
*  column --> merupakan nama kolom yang akan dipecah text-nya,
*  delimiter --> karakter atau gabungan beberapa karakter untuk pemecah text pada kolom bersangkutan,
*  index_to_return --> indeks dari pecahan text yang akan diambil.

Contoh : 
`select StudentID, SUBSTRING_INDEX(email,'@',1) as Name from students`

## Fungsi Text - SUBSTR()
Fungsi Text SUBSTR()

Syntax: 

`SELECT SUBSTR(columnName, Start Index, Number of string to be extract)`
`FROM TableName; `

Keterangan:
* columnName --> nama kolom yang akan dicari substring-nya
* Start Index --> indeks dari text yang dimiliki (dimulai dari 1)
* Number of string to be extract --> jumlah karakter atau beberapa karakter yang akan diambil.

Contoh : 
`Select StudentID, SUBSTR(FirstName,2,3) as Initial from students`

## Fungsi Text - LENGTH()
Syntax: 

`SELECT LENGTH(ColumnName)`
`FROM TableName; `

Contoh : 
`Select StudentID, FirstName, LENGTH(FirstName) as Total_Char from students`


## Fungsi Text - REPLACE()
Syntax: 

SELECT REPLACE(ColumnName, Character/String to be change, New String/Character)
FROM TableName; 
Keterangan:

* ColumnName --> nama kolom yang akan diganti isi tiap record/barisnya berdasarkan string/karakter tertentu
* Character/String to be change --> string/karakter yang dimiliki untuk diganti
* New String/Character --> string/karakter baru pengganti string/karakter sebelumnya

Contoh : 
`select StudentID, Email, REPLACE(Email, 'yahoo', 'gmail')as New_Email from students`

## Tugas Praktek
Gunakan fungsi UPPER() untuk mengubah kolom FirstName menjadi seluruhnya kapital dan gunakan LOWER() untuk mengubah kolom LastName menjadi seluruhnya non-kapital. Gunakan kedua fungsi tersebut dalam satu SELECT-Statement.

Jika berhasil, berikut output tabel yang diperoleh:

Code Editor : 
`SELECT StudentID, UPPER(FirstName) as FirstName, LOWER(LastName)as LastName From students`

# Fungsi Aggregate dan Group By
## Fungsi Aggregate
## Fungsi Aggregate - SUM()
## Fungsi Aggregate - COUNT()
## Fungsi Aggregate - AVG()
## Tugas Praktek
## Pengenalan GROUP BY
## Group by Single Column
## Group by Multiple Column
## Fungsi Aggregate dengan Grouping
## Penggunaan CASE ... WHEN ..
## Tugas Praktek

# Mini Project
## Pendahuluan
## Proyek Pekerjaan - Analisis Penjualan Part1
## Proyek Pekerjaan - Analisis Penjualan Part2
## Hasil Belajarku
## Claim Your Reward