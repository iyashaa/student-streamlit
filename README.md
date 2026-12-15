# Sistem Deteksi Risiko Dropout Mahasiswa

Proyek akhir untuk membantu **Jaya Jaya Institut** mengenali mahasiswa yang berisiko mengalami dropout. Proyek ini mencakup analisis data, model klasifikasi, aplikasi prediksi berbasis Streamlit, dan dashboard monitoring.

## Demo

- **Aplikasi prediksi:** [Dropout Risk Assessment](https://student-predapp.streamlit.app/)
- **Dashboard monitoring:** [Jaya Jaya Institut Student Dashboard](https://datastudio.google.com/reporting/99dee4aa-46c2-4b99-adee-6d624a222f3e/page/QYbtF)

## Preview dashboard

![Preview dashboard Jaya Jaya Institut](ghiyyas_abiyasha_winardi_0SqG_Dashboard.png)

## Fitur proyek

- Analisis eksploratif terhadap data akademik, finansial, dan demografis mahasiswa.
- Pelatihan dan evaluasi model `RandomForestClassifier`.
- Aplikasi Streamlit untuk memasukkan data mahasiswa, melihat probabilitas risiko dropout, dan mengunduh hasil prediksi sebagai CSV.
- Dashboard untuk memantau status mahasiswa dan indikator akademik, finansial, serta demografis.

Aplikasi meminta informasi profil mahasiswa, pendaftaran dan program studi, capaian akademik semester pertama dan kedua, serta indikator finansial dan ekonomi. Ambang prediksi risiko dropout pada aplikasi saat ini adalah **0,5**.

## Hasil model

Model dievaluasi pada data uji berisi 654 baris dan mencapai akurasi **90%**. Model memprediksi dua kelas: **Dropout** dan **Graduate**. Data dengan status `Enrolled` tetap ditampilkan pada dashboard, tetapi dikeluarkan dari pelatihan model prediksi.

Fitur dengan kontribusi model terbesar pada hasil pelatihan terakhir adalah jumlah mata kuliah semester kedua yang disetujui, jumlah mata kuliah semester pertama yang disetujui, dan nilai semester kedua. Kontribusi fitur ini menunjukkan pola pada data model dan tidak membuktikan hubungan sebab-akibat.

## Data

Data berasal dari [dataset performa mahasiswa](https://raw.githubusercontent.com/dicodingacademy/dicoding_dataset/refs/heads/main/students_performance/data.csv). Salinan lokal yang dipakai notebook adalah `students_data.csv` dengan pemisah kolom titik koma. Notebook membaca file tersebut dari folder proyek.

File `dashboard_data.csv`, `inference_data.csv`, `encoder.pkl`, dan `student_dropout_model.pkl` merupakan keluaran proses notebook. Aplikasi Streamlit hanya memerlukan file model `student_dropout_model.pkl`; encoder preprocessing sudah menjadi bagian dari pipeline model tersebut.

## Menjalankan aplikasi Streamlit

Untuk menjalankan notebook dan app secara lokal, gunakan **Python 3.10**, sesuai lingkungan yang dipakai untuk membuat artefak model. Untuk deploy di Streamlit Community Cloud, pilih **Python 3.12** pada Advanced settings. Versi `pandas` dan `scikit-learn` di requirements ini menyediakan dukungan/wheel untuk Python 3.12, tetapi bukan Python 3.14; di Python 3.14 proses deploy dapat mencoba membangun paket dari source.

```bash
python -m venv .venv
```

Aktifkan environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Pasang dependensi aplikasi dan jalankan dari folder proyek:

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

Pastikan `student_dropout_model.pkl` berada satu folder dengan `app.py`. Path model di aplikasi sudah dihitung relatif terhadap lokasi `app.py`, sehingga aplikasi tetap dapat dijalankan dari working directory lain.

Jika app sudah dibuat menggunakan versi Python yang keliru, Community Cloud tidak mengganti versi Python pada app yang sama; buat deployment ulang dengan versi Python yang sesuai. Lihat [panduan versi Python Community Cloud](https://docs.streamlit.io/deploy/streamlit-community-cloud/manage-your-app/upgrade-python).
