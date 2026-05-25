# Prediksi Gaji Data Scienctists di USA Menggunakan Machine Learning

## Repository Outline

```
1. README.md                        - Instruksi dan panduan Milestone 2 dari Hacktiv8
2. description.md                   - Deskripsi singkat proyek ini
3. eda_modeling.ipynb               - Notebook utama berisi EDA, preprocessing, training, evaluasi model
4. inference.ipynb                  - Notebook inference untuk mencoba prediksi unseen data
5. eda_data.csv                     - Dataset yang digunakan untuk EDA dan pemodelan
6. url.txt.txt                      - File berisi URL terkait proyek yang sudah dibuat
7. deployment/                      - Folder berisi seluruh file untuk deployment aplikasi
   ├── Dockerfile                   - Konfigurasi Docker untuk containerisasi aplikasi
   ├── requirements.txt             - Daftar library Python yang dibutuhkan
   └── src/
       ├── streamlit_app.py         - Entry point aplikasi Streamlit
       ├── eda.py                   - Halaman EDA interaktif pada aplikasi
       └── prediction.py            - Halaman interaktif prediksi gaji pada aplikasi
```

## Problem Background

Profesi di bidang Data Science saat ini terus berkembang pesat dan menjadi salah satu pekerjaan yang paling banyak dicari. Namun, besaran gaji yang ditawarkan seringkali bervariasi tergantung dari berbagai faktor seperti skills, tingkat senioritas, ukuran perusahaan, lokasi, hingga sektor industri. Variasi ini menyulitkan pencari kerja maupun perusahaan dalam menentukan nilai kompensasi yang wajar dan kompetitif.

Melalui proyek ini, dibangun sebuah *predictive model* yang dapat memprediksi estimasi besaran gaji rata-rata (*average salary*) sebuah posisi Data Science berdasarkan karakteristik pekerjaan dan perusahaan tersebut. Manfaatnya antara lain:

1. **Bagi pencari kerja** (terutama diaspora Indonesia di Amerika Serikat): Membantu mengetahui standar gaji yang relevan dengan spesifikasi yang dimiliki, misalnya penguasaan Python, R, Excel, AWS, dll., sehingga mereka dapat bernegosiasi dan mempersiapkan karir dengan lebih baik.
2. **Bagi perusahaan/rekruiter di Amerika Serikat**: Dapat dijadikan acuan (*benchmark*) untuk menawarkan gaji yang kompetitif di pasar.

## Project Output

Proyek ini menghasilkan dua output utama:
1. **Model Machine Learning** — Model Decision Tree yang telah di-training dan di-tune untuk memprediksi rata-rata gaji tahunan (dalam ribuan USD) posisi Data Science berdasarkan fitur-fitur seperti role, senioritas, lokasi, ukuran perusahaan, sektor industri, revenue, dan skills yang dibutuhkan.
2. **Aplikasi Web Interaktif** — Aplikasi berbasis Streamlit yang di-deploy menggunakan Docker, terdiri dari dua halaman:
   - **Halaman EDA**: Menampilkan eksplorasi data secara interaktif termasuk heatmap korelasi antar fitur.
   - **Halaman Prediction**: Form inputan bagi pengguna untuk memasukkan detail pekerjaan dan mendapatkan estimasi gaji secara langsung.

## Data

- **Sumber Data**: Dataset ini merupakan data lowongan pekerjaan bidang Data Science yang dikumpulkan dari Glassdoor (tersedia di Kaggle).
- **Jumlah Data**: 742 baris × 33 kolom
- **Target Variabel**: `avg_salary` — rata-rata gaji tahunan dalam satuan ribu USD (hasil rata-rata dari `min_salary` dan `max_salary`)
- **Fitur Utama yang Digunakan dalam Model**:
  | Kolom | Tipe | Keterangan |
  |---|---|---|
  | `Rating` | Numerik | Rating perusahaan di Glassdoor (1.0–5.0) |
  | `Size` | Kategorikal | Ukuran perusahaan berdasarkan jumlah karyawan |
  | `Type of ownership` | Kategorikal | Jenis kepemilikan perusahaan (swasta, publik, dll.) |
  | `Sector` | Kategorikal | Sektor industri perusahaan |
  | `Revenue` | Kategorikal | Rentang pendapatan tahunan perusahaan |
  | `job_state` | Kategorikal | Negara bagian lokasi pekerjaan di AS |
  | `seniority` | Kategorikal | Tingkat senioritas (junior, senior, atau tidak ada keterangan) |
  | `job_simp` | Kategorikal | Kategori role pekerjaan (data scientist, analyst, engineer, dll.) |
  | `age` | Numerik | Usia perusahaan (tahun) |
  | `python_yn` | Biner | Apakah Python dibutuhkan |
  | `R_yn` | Biner | Apakah R dibutuhkan |
  | `spark` | Biner | Apakah Spark dibutuhkan |
  | `aws` | Biner | Apakah AWS dibutuhkan |
  | `excel` | Biner | Apakah Excel dibutuhkan |
  | `hourly` | Biner | Apakah gaji berbasis per jam |

## Method

Lima algoritma Supervised Learning (Regression) diuji dan dibandingkan menggunakan metrik **Mean Absolute Error (MAE)**:

| Model | Keterangan |
|---|---|
| K-Nearest Neighbors (KNN) | Model berbasis kedekatan jarak antar data |
| Support Vector Machine (SVM) | Model berbasis hyperplane pemisah |
| Decision Tree | Model berbasis pohon keputusan |
| Random Forest | Ensemble dari banyak Decision Tree secara bersamaan |
| Gradient Boosting (XGBoost) | Metode boosting bertahap |

**Decision Tree** dipilih sebagai best model karena hasil training menghasilkan nilai **MAE terendah** setelah proses *hyperparameter tuning* dibandingkan keempat algoritma lainnya. Model ini kemudian disimpan dan di-deploy pada aplikasi Streamlit.

## Stacks

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Plotly
- Streamlit
- joblib
- pickle
- Docker

## Reference

- [Dataset - Data Science Jobs (Glassdoor) di Kaggle](https://www.kaggle.com/datasets/picklesueat/data-science-jobs-salaries)
- [Deployment App - Hugging Face Spaces](https://huggingface.co/spaces)
- [Streamlit Documentation](https://docs.streamlit.io)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)