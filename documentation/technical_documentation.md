# Technical Documentation

## Project
Klasifikasi Jenis Cacat pada Pelat Baja Berdasarkan Karakteristik Hasil Inspeksi Menggunakan Machine Learning dan Deep Learning.

## Dataset
Steel Plates Faults Dataset dari UCI Machine Learning Repository.

- Jumlah data: 1.941 baris
- Fitur input: 27
- Kelas target: 7

## Preprocessing
- Pemeriksaan missing values dan duplikasi.
- Pemeriksaan outlier menggunakan metode IQR.
- Pembagian data training, validation, dan testing.
- Standardisasi fitur untuk model neural network.

## Models
1. Random Forest
2. Artificial Neural Network
3. Deep Neural Network
4. Deep Neural Network dengan Dropout

## Best Model
Random Forest.

- Test Accuracy: 82,88%
- Test Macro F1-score: 0,8378

## Reproducibility
Kode dan proses eksperimen tersedia pada notebook dan file Python di repository ini.
