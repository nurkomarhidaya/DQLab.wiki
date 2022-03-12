# Pengantar Object Oriented Programming
Aku sudah sampai di modul ketiga pembelajaran Python. Kalau modul pertama aku masih bisa bilang lancar-lancar saja dan modul dua kian menantang, di modul ketiga ini aku masih belum punya gambaran.
Kuintip judul pertama pembelajaran modul ketiga berisi “Pengantar Object Oriented Programming”, “Classes & Objects”, “Encapsulation”, hingga “Polymorphism”. Waduh! Nama makhluk apa semua itu?
“Kok diintip aja? Lanjut dong,” celetuk Senja di sebelahku.
“Hehehe, siap. Kalau enggak paham, nanya-nanya boleh dong?”
“Silakan.”
Nah, kalau ada yang siap membimbing bakal semangat nih. Aku mulai membuka isi modul ketiga ini.

# Apa itu Object Oriented Programming?
Pemrograman Berbasis Objek (Object Oriented Programming - OOP) merupakan salah satu paradigma pemrograman yang cukup populer di antara paradigma-paradigma lainnya.

Pada paradigma OOP, struktur dari sebuah program dikemas ke dalam sebuah objek yang memiliki serangkaian properti (properties) dan fungsi (behaviours). Sebagai contoh, aku dapat merepresentasikan seorang karyawan ke dalam sebuah program melalui konsep OOP.

Seorang karyawan dapat memiliki serangkaian properti seperti nama, usia, keahlian, dll. Kemudian, seorang karyawan juga dapat memiliki fungsi-fungsi seperti hadir ke kantor, absen, lembur, tugas dinas, dll.

# Konsep dalam Object Oriented Programming
Sebagai salah satu bahasa pemrograman yang bersifat multi-purposive, Python juga mendukung paradigma Object Oriented (OO).

_Konsep OO pada Python memiliki tujuan untuk menciptakan potongan-potongan kode yang bersifat reusable dan tidak redundan. Konsep ini dikenal dengan istilah konsep DRY_ - Don’t Repeat Yourself (berlawanan dengan konsep WET - Write Everything Twice).

Dalam bahasa pemrograman Python, terdapat 3 konsep utama OO yaitu.

* Encapsulation: Menyembunyikan sebagian detail yang dimiliki oleh sebuah objek terhadap objek-objek lainnya.
* Inheritance: Menurunkan serangkaian fungsi-fungsi yang dimiliki oleh sebuah objek ke sebuah objek baru tanpa mengubah makna dari objek acuan yang digunakan.
* Polymorphism:  Konsep untuk menggunakan fungsi-fungsi dengan nama/tujuan yang sama dengan cara yang berbeda.

# Quiz 1
Paradigma Object Oriented diimplementasikan dengan tujuan untuk menciptakan potongan-potongan kode yang bersifat reusable dan tidak redundan merupakan salah satu penerapan konsep ... pada paradigma OO. JAWABAN - DRY
* DRY
* WET
* WORA
* LOWA
* SOLO

# Quiz 2
Menyembunyikan sebagian detail atribut yang dimiliki oleh sebuah objek merupakan salah satu prinsip ... pada paradigma OO.
JAWABAN - encapsulation
* multi-purposive
* inheritance
* polymorphism
* encapsulation
* behaviours

# Quiz 3
Menurunkan serangkaian fungsionalitas dan atribut yang dimiliki oleh sebuah objek ke objek lainnya merupakan penerapan prinsip ... pada paradigma OO.
JAWABAN - inheritance
* multi-purposive
* inheritance
* polymorphism
* encapsulation
* behaviours

# Class dan Objek dalam Python - Part 1
Setiap objek yang aku representasikan dalam program berbasis OOP merupakan instansi/ bentuk nyata dari sebuah konsep yang disebut dengan class. Oleh karena itu, class dapat juga aku sebutkan sebagai kerangka utama (blueprint) dari objek. Untuk mempermudah pemahaman konsep OO, aku menggunakan contoh berikut:

Asumsikan aku ingin merepresentasikan Diriku dan Senja sebagai karyawan di suatu perusahaan X. Untuk merepresentasikan Diriku dan Senja, aku dapat membuat sebuah class yang nantinya akan mencakup properti-properti yang umumnya dimiliki oleh sebuah karyawan.

Pada bahasa Python aku dapat membuat sebuah class dengan menggunakan syntax berikut.
1. _class Karyawan:_
2. _pass_

Kemudian, dari class yang telah aku definisikan, aku dapat menciptakan objek (Diriku dan Senja) dari sebuah  _class_ dengan menggunakan _syntax_ berikut.
1. _aksara = Karyawan()_
2. _senja = Karyawan()_

# Class dan Objek dalam Python - Part 2
Pada bagian pertama, aku telah berhasil membuat sebuah class dan objek-objek sebagai bentuk realisasi dari sebuah class. Akan tetapi, class yang telah aku definisikan belum memiliki atribut ataupun fungsi-fungsi yang dapat merepresentasikan objek Karyawan dengan baik.

Agar dapat membuat class Karyawan dengan baik, pertama, aku akan mempelajari cara merepresentasikan atribut/properti dalam sebuah class.  Dalam sebuah class, aku dapat mendefinisikan dua jenis atribut yaitu.
1. **Class Attribute** adalah properti/atribut yang bernilai sama untuk oleh seluruh objek 
2. **Instance Attribute** adalah properti/atribut yang nilainya berbeda-beda untuk setiap objek dari sebuah class.

# Class dan Objek dalam Python - Part 3
Berkaitan dengan kedua jenis atribut yang telah aku pelajari, aku menggunakan contoh berikut untuk memperkuat pemahamanku terkait dengan konsep **class attribute**.

_Class_ Karyawan pada umumnya memiliki beberapa atribut seperti nama, usia, pendapatan serta nama perusahaan di mana karyawan tersebut bekerja. Untuk merepresentasikan diriku dan Senja sebagai karyawan yang bekerja di sebuah perusahaan yang sama (anggap saja perusahan ABC), aku dapat merepresentasikan dengan menggunakan konsep class attribute.

Menggunakan potongan kode di atas, nama_perusahaan sebagai class attribute dapat kita akses dengan menggunakan syntax: akan menghasilkan output: ABC

Kemudian, sesuai dengan konsep yang telah aku pelajari sebelumnya, saat aku mengubah nilai atribut yang merupakan sebuah class attribute, nilai dari atribut akan berubah untuk seluruh objek.

Saat perusahaan berubah nama, misalkan nama perusahaan berubah dari 'ABC' ke 'DEF', dikarenakan atribut nama_perusahaan merupakan sebuah class attribute, aku hanya cukup mengganti nama_perusahaan pada salah satu objek saja (tidak perlu mengganti nama_perusahaan milik seluruh objek). Contohnya:
akan menghasilkan output: DEF

Dengan merubah nama perusahaan, maka nama perusahaan milik objek Senja juga secara otomatis berubah menjadi DEF.

## Tugas:
Aku di minta untuk mengerjakan tutorial sederhana untuk membantu memahami konsep OOP:
1. Definisikan Class Karyawan
2. Inisiasi object yang dinyatakan dalam variabel Aksara dan Senja
3. Cetak Nama Perusahaan melalui penggunaan keyword __class__
4. Ubah Nama Perusahaan menjadi 'DEF' 

`Code Editor` : [Class dan Objek dalam Python - Part 3](https://codeshare.io/3A3nZB)

# Class dan Objek dalam Python - Part 4
Pada bagian sebelumnya aku telah mempelajari contoh deklarasi class Karyawan; nama, usia dan pendapatan karyawan adalah contoh dari konsep instance attribute. Hal ini dikarenakan setiap karyawan tentunya dapat memiliki nama, usia dan pendapatan yang berbeda.

## Tugas: 
Untuk merepresentasikan instance attribute milik Aksara, aku mengetik potongan kode berikut pada live code editor:

## Penjelasan:
Dari potongan kode di atas, atribut nama, usia dan pendapatan merupakan contoh dari instance variabel. Sebagai tambahan, fungsi **__init__()** di dalam class Karyawan secara khusus disebut sebagai constructor. Melalui sebuah constructor, aku dapat meng-assign (menginisialisasi) atribut-atribut milik sebuah objek.

Pada bahasa pemrograman Python, setiap fungsi (termasuk constructor) akan menerima dirinya sendiri (self) sebagai parameter pertama dari fungsi. Kemudian, aku dapat menambahkan parameter-parameter lain setelah parameter self sesuai dengan kebutuhan. Seperti pada contoh di atas, saat objek dibuat (diinisialisasi), aku dapat melemparkan nama, usia dan pendapatan melalui syntax,

`aksara = Karyawan('Aksara', 25, 8500000)`

Terakhir, aku belajar bahwa objek aksara dan senja diizinkan untuk memiliki nama, usia dan pendapatan yang berbeda. Untuk mengakses instance attribute dalam sebuah class, aku perlu menuliskan sintaks self diikuti dengan tanda titik (.) sebelum nama atribut.

Code Editor : [Class dan Objek dalam Python - Part 4](https://codeshare.io/78Dkpo)

## Quiz 1
Berdasarkan potongan kode berikut.

 `class Karyawan: `

     `nama_perusahaan = 'ABC'`

     `def __init__(self, nama, usia, pendapatan):`

         `self.nama = nama`

         `self.usia = usia`

         `self.pendapatan = pendapatan`

         `if usia > 30:`

             `self.pendapatan += 1500000`

 `karyawan_1 = Karyawan('Budi', 35, 7500000)`

 `karyawan_2 = Karyawan('Didi', 30, 8000000)`

_total_pengeluaran = karyawan_1.pendapatan + karyawan_2.pendapatan _
_print(total_pengeluaran)_

Potongan kode di atas akan menghasilkan output.
JAWABAN : 17000000

* 15500000
* 17000000
* 18500000
* 20000000
* 25000000

## Quiz 2
Potongan kode di bawah ini.

`class Karyawan:`

    `nama_perusahaan = 'ABC'`

    `tunjangan_transportasi = 500000`

    `def __init__(self, nama, usia, pendapatan):`

        `self.nama = nama`

        `self.usia = usia`

        `self.pendapatan = pendapatan`

`karyawan_1 = Karyawan('Budi', 35, 5000000)`

`karyawan_2 = Karyawan('Didi', 30, 5000000)`

`karyawan_1.__class__.nama_perusahaan = 1000000`

`total_pengeluaran = karyawan_1.__class__.tunjangan_transportasi`

`total_pengeluaran += karyawan_2. __class__.tunjangan_transportasi`

`total_pengeluaran += karyawan_1.pendapatan`

`total_pengeluaran += karyawan_2.pendapatan`

`print(total_pengeluaran)` 

Akan menghasilkan output. JAWABAN . 11000000
* 10000000
* 11000000
* 11500000
* 12000000
* 9000000

# Behavior pada Class
Selain dapat mendefinisikan atribut, dalam sebuah class, aku diperbolehkan untuk mendefinisikan fungsi-fungsi (behavior) dari sebuah class.

Dari potongan kode yang telah aku gunakan, aku dapat menambahkan fungsi-fungsi berkaitan dengan class Karyawan. Sebagai contoh, seorang karyawan tentunya mungkin saja memiliki pendapatan tambahan berdasarkan banyaknya kerja lembur dan jumlah proyek yang telah diselesaikan.

## Tugas:
Untuk menghitung pendapatan tambahan dari jumlah kerja lembur  dan jumlah proyek yang diselesaikan oleh seorang karyawan dan mengakses pendapatan total dari seorang karyawan, aku dapat menuliskan potongan kode berikut

untuk menambahkan pendapatan lembur diriku, aku dapat menggunakan fungsi lembur() pada objek aksara.

untuk menambahkan pendapatan tambahan proyek pada senja, aku dapat mengakses fungsi tambahan_proyek() pada objek senja

Selanjutnya, aku dapat menghitung total pendapatanku dan Senja

Layaknya proses pendefinisian fungsi pada Python, fungsi-fungsi dalam sebuah class juga dapat memiliki parameter (seperti fungsi tambahan_proyek dalam contoh) ataupun mengembalikan sebuah nilai (seperti fungsi total_pendapatan dalam contoh).

[Code Editor - Behavior pada Class](https://codeshare.io/BAD1Pd)

## TUGAS PERAKTEK
# Definisikan class Karyawan
class Karyawan:
    def ___(self, nama, usia, pendapatan, insentif_lembur): 
        self.nama = ___
        self.usia = ___
        self.pendapatan = ___ 
        self.pendapatan_tambahan = 0
        self.insentif_lembur = ___ 
    def lembur(self):
        self.pendapatan_tambahan += ___ 
    def tambahan_proyek(self, jumlah_tambahan):
        self.pendapatan_tambahan += ___ 
    def total_pendapatan(self):
        return ___ 
# Definisikan class Perusahaan
1. class Perusahaan:
1.     def ___(self, nama, alamat, nomor_telepon): 
1.         self.nama = ___
1.         self.alamat = ___ 
1.         self.nomor_telepon = ___
1.         self.list_karyawan = ___
1.     def aktifkan_karyawan(self, karyawan): 
1.         self.list_karyawan.___(___)
1.     def nonaktifkan_karyawan(self, nama_karyawan): 
1.         karyawan_nonaktif = None
1.         for karyawan in ___:
1.             if karyawan.nama == ___: 
1.                 karyawan_nonaktif = ___ 
1.                 break
1.         if karyawan_nonaktif is not None: 
1.             self.list_karyawan.___(___)


#Definisikan class Karyawan
class Karyawan:
    def __init__(self, nama, usia, pendapatan, insentif_lembur): 
        self.nama = nama
        self.usia = usia
        self.pendapatan = pendapatan 
        self.pendapatan_tambahan = 0
        self.insentif_lembur = insentif_lembur
    def lembur(self):
        self.pendapatan_tambahan += self.insentif_lembur 
    def tambahan_proyek(self, jumlah_tambahan):
        self.pendapatan_tambahan += jumlah_tambahan 
    def total_pendapatan(self):
        return self.pendapatan + self.pendapatan_tambahan
#Definisikan class Perusahaan
class Perusahaan:
    def __init__(self, nama, alamat, nomor_telepon): 
        self.nama = nama
        self.alamat = alamat 
        self.nomor_telepon = nomor_telepon
        self.list_karyawan = []
    def aktifkan_karyawan(self, karyawan): 
        self.list_karyawan.append(karyawan)
    def nonaktifkan_karyawan(self, nama_karyawan): 
        karyawan_nonaktif = None
        for karyawan in self.list_karyawan:
            if karyawan.nama == nama_karyawan: 
                karyawan_nonaktif = karyawan 
                break
        if karyawan_nonaktif is not None: 
            self.list_karyawan.remove(karyawan_nonaktif)

