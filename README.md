# Machine Learning Bank Transaction Data
---
### Projek ini terdiri dari dua tahapan, yaitu:
* Clustering yang dilakukan untuk mengelompokkan nasabah berdasarkan besaran transaksi dan umur agar bisa ditentukan jenis pelayanan dan metode marketing yang akan diberikan kepada nasabah untuk dapat bertransaksi berkelanjutan
* Klasifikasi yang dilakukan untuk menguji data berdasarkan clustering yang sudah dilakukan sebelumnya
---
### Data Set & Tahap Persiapan Data
**Data Set** yang digunakan berjudul bank_transaction_data.csv dengan 2537 baris data, yang terdiri dari 16 fitur. Karakteristik data pada data set berupa numerik sebanyak 5 fitur dan kategorik sebanyak 11 fitur.

Data set dapat diakses pada link:

[BankTransactionData](https://drive.google.com/uc?id=1gnLO9qvEPqv1uBt1928AcsCmdvzqjC5m)

**Tahap Persiapan Data Clustering** dilakukan untuk menyiapkan data agar dapat diproses menggunakan model. Berikut tahapan persiapan data yang dilakukan:
1. Menyesuaikan tipe data "datetime" pada fitur tanggal
2. Menambahkan fitur tahun yang diambil dari fitur "TransactionDate"
3. Melakukan feature scaling
4. Menghapus fitur yang mengandung ID dan fitur yang tidak memiliki nilai
5. Mengisi missing value dengan "Unknown" pada fitur kategorik
6. Melakukan encoding dengan metode label encoding dan ordinal encoder
7. Mengisi missing value dengan nilai modus dan nilai mean pada fitur numerik
8. Menghapus duplikat
9. Mengganti outlier dengan batas atas dan batas bawah
10. Melakukan binning untuk melihat demografi kelompok usia

**Tahap Persiapan Data Klasifikasi** dilakukan untuk memilih fitur dan membagi data untuk di proses pada model. Berikut tahapan persiapan data yang dilakukan :
1. Memisahkan fitur (X) dan target (Y)
2. Melakukan splitting dengan porsi data latih sebesar 80% dan data test sebesar 20%
---
### Pendekatan & Arsitektur Model
Projek ini menggunkan arsitektur model:

**Clustering** : menggunakan model K-Means, dikarenakan setelah melakukan binning pada data terlihat pengelompokkan berdasarkan pada kemiripan transaksi

**Klasifikasi** : membandingkan tiga model klasifikasi yaitu DecisionTree, KNeighbors, dan Support Vector Machine (SVM). Berikut alasan penggunaan masing-masing model:
1. DecisionTree : digunakan untuk mengklasifikasi data agar model mengenal target klasifikasi dengan memetakan pengambilan keputusan dalam bentuk struktur pohon.
2. KNeighbors : digunakan untuk mengklasifikasi data agar model mengklasifikasi target berdasarkakn kemiripan jarak dengan tetangga terdekatnya
3. SVM : digunakan untuk mengklasifikasi data dengan memisahkan antar target dengan jarak selebar mungkin
---
### Hasil Evaluasi
**Clustering**: dengan K-elbows 3 menghasilkan `silhouette_score 0.5312888598247376`, setelah dilakukan PCA dengan K-Elbows 3 menghasilkan `silhouette_score  1.1214946133455554e-17`.

Dari hasil silhouette_score maka hasil evaluasi yang bisa digunakan adalah Clustering sebelum dilakukan PCA.

**Klasifikasi**
Berikut hasil evaluasi dari tiga model pada klasifikasi:

1. Decision Tree

![altdecisiontree](./decisiontree.png)

2. K-Nearest Neighbors

![altKNN](./kneighbours.png)

3. Support Vector Machine

![altSVM](./svm.png)
---
### Tuning
Tuning dilakukan pada model klasifikasi K-Nearest Neighbours dengan tiga macam percobaan tuning yaitu Grid Search, Randomized Search, dan Bayes Search.

Dari ketiga tuning yang dilakukan menampilkan hasil yang sama seperti pada gambar di bawah ini

![altgrid](./grid.png)

