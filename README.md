# Machine Learning Bank Transaction Data
---
#### English Version
# Machine Learning Bank Transaction Data
---
### This project consists of two stages:
- Clustering, carried out to group customers based on transaction amount and age so that the appropriate type of service and marketing methods can be determined to encourage sustainable transactions
- Classification, carried out to test data based on the clustering results obtained earlier
---
### Dataset & Data Preparation Stage
The **Dataset** used is titled `bank_transaction_data.csv` with 2,537 rows of data, consisting of 16 features. The dataset characteristics comprise 5 numerical features and 11 categorical features.

The dataset can be accessed at the link:

[BankTransactionData](https://drive.google.com/uc?id=1gnLO9qvEPqv1uBt1928AcsCmdvzqjC5m)

**Clustering Data Preparation** is carried out to prepare the data so it can be processed by the model. Below are the data preparation steps performed:
1. Adjusting the data type to "datetime" for date features
2. Adding a year feature extracted from the "TransactionDate" feature
3. Performing feature scaling
4. Removing features containing IDs and features with no values
5. Filling missing values with "Unknown" in categorical features
6. Performing encoding using label encoding and ordinal encoder methods
7. Filling missing values with the mode and mean in numerical features
8. Removing duplicates
9. Replacing outliers with upper and lower bounds
10. Performing binning to observe age group demographics

**Classification Data Preparation** is carried out to select features and split the data to be processed by the model. Below are the data preparation steps performed:
1. Separating features (X) and target (Y)
2. Splitting the data with an 80% training set and a 20% test set
---
### Model Approach & Architecture
This project uses the following model architecture:

**Clustering**: uses the K-Means model, because after binning the data, groupings based on transaction similarity became apparent

**Classification**: compares three classification models, namely DecisionTree, KNeighbors, and Support Vector Machine (SVM). Below are the reasons for using each model:
1. DecisionTree: used to classify data so the model recognizes classification targets by mapping decision-making into a tree structure.
2. KNeighbors: used to classify data so the model classifies targets based on distance similarity to its nearest neighbors.
3. SVM: used to classify data by separating targets with the widest possible margin.
---
### Evaluation Results
**Clustering**: with K-elbow at 3, it produces a `silhouette_score` of `0.5312888598247376`; after applying PCA with K-elbow at 3, it produces a `silhouette_score` of `1.1214946133455554e-17`.

Based on the `silhouette_score` results, the usable evaluation result is Clustering before PCA is applied.

**Classification**
Below are the evaluation results of the three classification models:

1. Decision Tree

![altdecisiontree](./decisiontree.png)

2. K-Nearest Neighbors

![altKNN](./kneighbours.png)

3. Support Vector Machine

![altSVM](./svm.png)
---
### Tuning
Tuning was performed on the K-Nearest Neighbours classification model across three tuning experiments: Grid Search, Randomized Search, and Bayes Search.

All three tuning experiments produced the same result as shown in the image below:

![altgrid](./grid.png)
---
#### Versi Indonesia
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

