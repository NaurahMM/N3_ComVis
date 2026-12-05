# Klasifikasi Jenis Kulit Wajah (Kering, Normal, Berminyak)

Proyek Tugas Akhir Computer Vision (**Kelompok 5**) menggunakan pendekatan **Machine Learning Klasik** (ekstraksi fitur citra + klasifikasi) untuk mengklasifikasikan kondisi kulit wajah ke dalam tiga kategori: **Kering (*Dry*)**, **Normal (*Normal*)**, dan **Berminyak (*Oily*)**.

## Alur & Metode
1. **Preprocessing & Resize:** Citra wajah diubah ukurannya menjadi `128x128` piksel.
2. **Ekstraksi Fitur (354 fitur per gambar):**
   - **Warna:** Rata-rata (*mean*) dan standar deviasi (*std*) pada ruang warna **HSV** dan **LAB**.
   - **Tekstur:** Histogram **LBP (*Local Binary Pattern*)**.
   - **Bentuk Tepi:** **HOG (*Histogram of Oriented Gradients*)** pada citra grayscale.
3. **Pelatihan & Evaluasi Model:** Membandingkan tiga algoritma menggunakan *GridSearchCV* (3-fold cross-validation):
   - **Support Vector Machine (SVM)** — *Model terbaik (F1-macro Test: 0.3913)*
   - **Random Forest**
   - **K-Nearest Neighbors (KNN)**

## Struktur Repositori
- `klasifikasi_jenis_kulit.ipynb` : Notebook interaktif Google Colab berisi keseluruhan kode (EDA, ekstraksi fitur, training, evaluasi, dan prediksi gambar baru).
- `model_jenis_kulit.pkl` : File *model weight / artifact* terbaik (SVM) yang telah dilatih.
- `ringkasan_model.csv` : Tabel ringkasan metrik evaluasi perbandingan ketiga model.
- `requirements.txt` : Daftar pustaka (*library*) Python yang dibutuhkan.

## Dataset
Proyek ini menggunakan **Oily, Dry and Normal Skin Types Dataset** (Kaggle) yang terbagi menjadi data `train`, `valid`, dan `test` untuk masing-masing kelas (`dry`, `normal`, `oily`).
- **Link Dataset (Google Drive):** [Unduh Dataset]([https://drive.google.com/drive/folders/17-stPUb-1UvEvOaoIZkjixsFWwRdn2Yq](https://drive.google.com/drive/folders/17-stPUb-1UvEvOaolZkjixsFWwRdn2Yq?usp=sharing))

## Cara Menjalankan
1. **Via Google Colab (Direkomendasikan):**
   - Buka file `klasifikasi_jenis_kulit.ipynb` melalui Google Colab.
   - Hubungkan Google Drive yang berisi dataset dan sesuaikan variabel `PATH_DATASET`.
   - Jalankan seluruh sel kode secara berurutan.
2. **Via Lokal:**
   ```bash
   git clone [https://github.com/NaurahMM/N3_ComVis.git](https://github.com/NaurahMM/N3_ComVis.git)
   cd N3_ComVis
   pip install -r requirements.txt
