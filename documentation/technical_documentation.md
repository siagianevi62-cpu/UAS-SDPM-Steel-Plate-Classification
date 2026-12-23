# Technical Documentation

## 1. Project Overview
**Project Title:** Klasifikasi Jenis Cacat pada Pelat Baja Berdasarkan Karakteristik Hasil Inspeksi Menggunakan Machine Learning dan Deep Learning.

Proyek ini bertujuan mengembangkan model klasifikasi untuk mengidentifikasi jenis cacat pada pelat baja berdasarkan karakteristik hasil inspeksi menggunakan algoritma Machine Learning dan Deep Learning.

## 2. Dataset
Dataset yang digunakan adalah Steel Plates Faults Dataset dari UCI Machine Learning Repository.

- Jumlah data: 1.941 baris.
- Jumlah fitur input: 27 fitur.
- Jumlah kelas target: 7 kelas.
- Kelas: Pastry, Z-Scratch, K-Scratch, Stains, Dirtiness, Bumps, dan Other_Faults.

## 3. Data Preprocessing
Tahapan preprocessing meliputi:
- Pemeriksaan missing values dan data duplikat.
- Pemeriksaan outlier menggunakan metode Interquartile Range (IQR).
- Pembagian data secara stratified menjadi training set (70%), validation set (15%), dan testing set (15%).
- Standardisasi fitur menggunakan StandardScaler untuk model Neural Network. Scaler hanya di-fit pada data training.

## 4. Model Development
Model yang dikembangkan dan dievaluasi:
1. Random Forest Classifier.
2. Artificial Neural Network (ANN).
3. Deep Neural Network (DNN).
4. Deep Neural Network dengan Dropout.

## 5. Model Evaluation
Evaluasi menggunakan Accuracy dan Macro F1-score.

Random Forest memperoleh hasil terbaik pada data testing:
- Test Accuracy: 82,88%.
- Macro F1-score: 0,8378.

Dengan demikian, Random Forest dipilih sebagai model terbaik berdasarkan hasil evaluasi pada data testing.

## 6. Model Artifact
Model Random Forest yang telah dilatih disimpan menggunakan format Joblib dengan nama `random_forest_model.joblib`.

Untuk memuat model kembali:

```python
import joblib

rf_model = joblib.load('random_forest_model.joblib')
```

Model dapat digunakan untuk memprediksi data baru yang memiliki 27 fitur input dengan urutan fitur yang sama seperti saat pelatihan.

## 7. Reproducibility
Seluruh proses pengolahan data, pelatihan model, eksperimen, dan evaluasi didokumentasikan dalam notebook Jupyter (`.ipynb`) dan file Python (`.py`).

Library yang diperlukan tercantum dalam file `requirements.txt`.

## 8. Project Files
- Notebook: file `.ipynb`.
- Python script: file `.py`.
- Model artifact: `random_forest_model.joblib`.
- Dashboard workbook: `Dashboard_Workbook_UAS_SDPM.xlsx`.
- Dependencies: `requirements.txt`.
- Technical documentation: `technical_documentation.md`.

## 9. Limitations
Model dikembangkan berdasarkan dataset Steel Plates Faults yang digunakan dalam penelitian ini. Hasil prediksi merupakan alat bantu identifikasi awal dan tetap memerlukan verifikasi melalui proses inspeksi yang sesuai.
