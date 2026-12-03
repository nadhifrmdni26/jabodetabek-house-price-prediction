# Analisis dan Prediksi Harga Rumah di Jabodetabek

![Python](https://img.shields.io/badge/Python-3.14-blue)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-Regression-orange)
![Methodology](https://img.shields.io/badge/Methodology-CRISP--DM-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Deskripsi Proyek

Proyek ini merupakan tugas akhir mata kuliah Fundamental Data Analyst (FDA) pada Program Studi S1 Sistem Informasi, Universitas Bina Sarana Informatika.

Penelitian berfokus pada analisis karakteristik fisik dan lokasi geografis serta pemodelan prediktif untuk memperkirakan harga penawaran rumah di wilayah Jabodetabek.

Linear Regression digunakan sebagai model acuan dasar (baseline), sedangkan Random Forest Regressor digunakan sebagai model pembanding.

## Tujuan Penelitian

- Menganalisis distribusi dan karakteristik harga rumah.
- Mengidentifikasi hubungan antara atribut fisik dan harga penawaran rumah.
- Menganalisis variasi harga berdasarkan lokasi dan jenis sertifikat.
- Menerapkan preprocessing dan penyaringan pencilan.
- Membangun serta mengevaluasi model regresi.
- Menyusun rekomendasi bisnis berdasarkan hasil analisis.

## Dataset

Dataset diperoleh dari Kaggle:

[Daftar Harga Rumah Jabodetabek — Nafis Barizki](https://www.kaggle.com/datasets/nafisbarizki/daftar-harga-rumah-jabodetabek)

| Karakteristik | Keterangan |
|---|---|
| Nama file | house_jabodetabek.csv |
| Observasi awal | 3.553 |
| Jumlah atribut awal | 27 |
| Observasi setelah preprocessing | 3.308 |
| Data yang dieliminasi | 245 (6,9%) |
| Variabel target | price_in_rp |
| Wilayah | Jabodetabek |

Dataset merepresentasikan harga penawaran (listing price), bukan harga transaksi aktual.

Dataset tidak didistribusikan ulang dalam repository ini. Silakan mengunduhnya melalui sumber asli Kaggle.

## Metodologi Penelitian

Penelitian menggunakan kerangka kerja CRISP-DM:

1. Business Understanding
2. Data Understanding
3. Data Preparation
4. Modeling
5. Evaluation
6. Deployment

### Data Preprocessing

- Pembersihan format teks pada variabel lokasi.
- Ekstraksi nilai numerik kapasitas daya listrik.
- Imputasi median pada enam variabel numerik.
- Outlier filtering berdasarkan persentil ke-95.
- One-Hot Encoding pada variabel lokasi.

Batas penyaringan data:

- Harga rumah maksimal Rp15,5 miliar.
- Luas bangunan maksimal 550 m².

## Tools dan Teknologi

- Python 3.14
- Visual Studio Code
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Exploratory Data Analysis (EDA)

### Korelasi Pearson terhadap Harga Rumah

| Variabel | Korelasi Pearson |
|---|---:|
| Luas bangunan | 0,82 |
| Daya listrik | 0,63 |
| Jumlah kamar mandi | 0,55 |
| Luas tanah | 0,50 |
| Jumlah kamar tidur | 0,43 |
| Jumlah lantai | 0,39 |

Luas bangunan memiliki korelasi positif tertinggi dengan harga penawaran rumah di antara atribut fisik numerik yang dianalisis.

Korelasi tidak secara langsung menunjukkan hubungan sebab-akibat.

### Median Harga Rumah Berdasarkan Wilayah

| Wilayah | Jumlah Listing | Median Harga |
|---|---:|---:|
| Jakarta Utara | 77 | Rp5,70 miliar |
| Jakarta Selatan | 159 | Rp4,50 miliar |
| Jakarta Barat | 194 | Rp3,05 miliar |
| Tangerang | 807 | Rp2,20 miliar |
| Jakarta Timur | 93 | Rp1,40 miliar |
| Bogor | 848 | Rp1,14 miliar |
| Depok | 526 | Rp995 juta |
| Bekasi | 581 | Rp968 juta |
| Jakarta Pusat | 23 | Rp534 juta |

### Perbandingan Legalitas Sertifikat

| Metrik | SHM | HGB |
|---|---:|---:|
| Jumlah listing | 2.797 | 198 |
| Rata-rata harga per m² | Rp15,16 juta | Rp13,35 juta |
| Median harga per m² | Rp13,69 juta | Rp13,20 juta |

Perbandingan dilakukan secara deskriptif tanpa menguji pengaruh kausal jenis sertifikat terhadap harga rumah.

## Pemodelan dan Evaluasi

Konfigurasi penelitian:

- Training set: 80% (2.646 observasi)
- Testing set: 20% (662 observasi)
- Random state: 42
- Cross Validation: 5-Fold
- Random Forest: 300 trees

### Hasil Evaluasi Model

| Metrik | Linear Regression | Random Forest |
|---|---:|---:|
| R² | 0,6515 | 0,8063 |
| MAE | Rp760.194.143,81 | Rp452.730.613,60 |
| MSE (Rp²) | 1,94 × 10¹⁸ | 1,08 × 10¹⁸ |
| RMSE | Rp1.391.871.078,59 | Rp1.037.502.178,21 |
| MAPE | 43,69% | 24,72% |
| Cross Validation R² | 0,723 ± 0,041 | 0,847 ± 0,027 |

Random Forest Regressor menunjukkan performa prediksi yang lebih baik pada skenario pengujian yang digunakan.

Linear Regression tetap digunakan sebagai model baseline dalam penelitian ini.

## Visualisasi Hasil Penelitian

Hasil visualisasi tersedia dalam folder [Gambar](./Gambar/).

Visualisasi yang dihasilkan meliputi:

1. Median harga rumah dan jumlah listing per kota.
2. Heatmap korelasi Pearson.
3. Scatter plot hubungan luas bangunan dengan harga rumah.
4. Perbandingan harga aktual dan harga prediksi kedua model.

## Struktur Repository

```text
Proyek_Akhir_FDA/
├── Gambar/
├── analisis_rumah.ipynb
├── requirements.txt
└── README.md
```

## Cara Menjalankan Proyek

### 1. Persiapan

Pastikan Python 3.14, Visual Studio Code, serta extension Python dan Jupyter telah tersedia.

### 2. Instalasi Library

Buka terminal pada folder proyek dan jalankan:

```bash
python -m pip install -r requirements.txt
```

### 3. Persiapan Dataset

Unduh dataset dari tautan Kaggle pada bagian Dataset.

Letakkan file `house_jabodetabek.csv` pada folder yang sama dengan `analisis_rumah.ipynb`.

### 4. Menjalankan Notebook

- Buka `analisis_rumah.ipynb` melalui VS Code.
- Pilih kernel Python yang sesuai.
- Klik Run All.
- Periksa hasil analisis dan evaluasi model.

Visualisasi hasil penelitian akan disimpan dalam folder Gambar.

## Kesimpulan

- Luas bangunan memiliki korelasi positif tertinggi dengan harga penawaran rumah.
- Terdapat variasi median harga rumah antarwilayah di Jabodetabek.
- Preprocessing menghasilkan 3.308 observasi yang digunakan dalam pemodelan.
- Random Forest menghasilkan performa prediksi yang lebih baik dibandingkan Linear Regression pada skenario pengujian penelitian.

## Keterbatasan Penelitian

- Dataset menggunakan harga penawaran, bukan harga transaksi aktual.
- Cakupan pemodelan terbatas pada data hasil penyaringan.
- Model belum mempertimbangkan seluruh karakteristik properti.
- Imputasi median sebelum pembagian data memiliki potensi data leakage.
- Hasil prediksi digunakan sebagai acuan awal, bukan dasar tunggal keputusan transaksi properti.

## Tim Pengembang

**Kelompok 3 — Fundamental Data Analyst**

- Nadhif Rahmadani Ikhwan
- Muhammad Adzka Alfiansyah
- Muhamad Arif
- 'Aliyya
- Livia Rahadian Apandi
- Nakila Khoirun Nisa

Program Studi S1 Sistem Informasi  
Fakultas Teknik dan Informatika  
Universitas Bina Sarana Informatika  
2026

---

Proyek ini dikembangkan untuk tujuan akademik dan pembelajaran data analytics serta machine learning.