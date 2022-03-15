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
## Fungsi Text - COUNCAT()
## Fungsi Text - SUBSTRING_INDEX()
## Fungsi Text - SUBSTR()
## Fungsi Text - LENGTH()
## Fungsi Text - REPLACE()
## Tugas Praktek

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