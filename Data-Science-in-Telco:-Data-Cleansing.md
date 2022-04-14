# 1. Introduction
## Latar Belakang
DQLab Telco merupakan perusahaan Telco yang sudah mempunyai banyak cabang tersebar dimana-mana. Sejak berdiri pada tahun 2019, DQLab Telco konsisten untuk memperhatikan customer experience-nya sehingga tidak akan ditinggalkan pelanggan.

Walaupun baru berumur 1 tahun lebih sedikit, DQLab Telco sudah mempunyai banyak pelanggan yang beralih langganan ke kompetitor. Pihak management ingin mengurangi jumlah pelanggan yang beralih (churn) dengan menggunakan machine learning.

Oleh karena itu, tim Data Scientist diminta untuk mempersiapkan data sekaligus membuat model prediksi yang tepat untuk menentukan pelanggan akan berhenti berlangganan (churn) atau tidak

## Tugas dan Langkah
Sebagai seorang data scientist, kamu diminta untuk menyiapkan data sebelum dilakukan permodelan.

Pada tugas kali ini, kamu akan melakukan Data Preprocessing (Data Cleansing) bulan lalu, yakni Juni 2020.

Langkah yang akan dilakukan adalah,

1. Mencari ID pelanggan (Nomor telepon) yang valid
2. Mengatasi data-data yang masih kosong (Missing Values)
3. Mengatasi Nilai-Nilai Pencilan (Outlier) dari setiap Variable
4. Menstandardisasi Nilai dari Variable


# 2. Library dan Data yang Digunakan
## Library yang Digunakan
Pada analisis kali ini, akan digunakan beberapa package yang membantu kita dalam melakukan analisis data.

**1. Pandas**

Pandas (Python for Data Analysis) adalah library Python yang fokus untuk proses analisis data seperti manipulasi data, persiapan data, dan pembersihan data.

* _read_csv_() digunakan untuk membaca file csv
* _str.match_() digunakan untuk mencocokan dengan karakter tertentu
* _drop_() digunakan untuk menghapus
* _count_() digunakan untuk menghitung masing-masing variable
* _drop_duplicates_() digunakan untuk menghapus data duplicate rows
* _fillna_() digunakan untuk mengisi dengan nilai tertentu
* _quantile_() digunakan untuk melihat quantile ke tertentu
* _mask_() mengganti nilai tertentu jika kondisi memenuhi
* _astype_() mengubah tipe data
* _value_counts_() digunakan untuk menghitung unik dari kolom
* _sort_values_() digunakan untuk sort values
* _isnull_() digunakan untuk mendeteksi missing values
* _dropna_() digunakan untuk menghapus missing values
* _replace_() digunakan untuk mengganti nilai

**2. Matplotlib**

Matplotlib adalah library Python yang fokus pada visualisasi data seperti membuat plot grafik. Matplotlib dapat digunakan dalam skrip Python, Python dan IPython shell, server aplikasi web, dan beberapa toolkit graphical user interface (GUI) lainnya.

* _figure_() digunakan untuk membuat figure gambar baru

**3. Seaborn**

Seaborn membangun di atas Matplotlib dan memperkenalkan tipe plot tambahan. Ini juga membuat plot Matplotlib tradisional Anda terlihat sedikit lebih cantik.

* _box_plot_() digunakan untuk membuat box plot


## Data yang Digunakan
## Import Library dan Dataset

# 3. Mencari Validitas ID Number Pelanggan
## Memfilter ID Number Pelanggan Format Tertentu
## Memfilter Duplikasi ID Number Pelanggan
## Kesimpulan

# 4. Mengatasi Missing Values
## Mengatasi Missing Value dengan Penghapusan Rows
## Mengatasi Missing Value dengan Pengisian Nilai tertentu
## Kesimpulan

# 5. Mengatasi Outlier
## Mendeteksi adanya Outlier (Boxplot)
## Mengatasi Outlier
## Kesimpulan

# 6. Menstandarisasi Nilai
## Mengatasi Nilai yang tidak Standar
## Menstandarisasi Variabel Kategorik
## Kesimpulan