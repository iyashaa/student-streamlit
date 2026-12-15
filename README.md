# Sistem Deteksi Risiko Dropout Mahasiswa

Proyek akhir untuk membantu **Jaya Jaya Institut** mengenali mahasiswa yang berisiko mengalami dropout. Proyek ini mencakup analisis data, model klasifikasi, aplikasi prediksi berbasis Streamlit, dan dashboard monitoring.

## Demo

- **Aplikasi prediksi:** [Dropout Risk Assessment]([https://dropout-risk-assessment.streamlit.app/](https://student-predapp.streamlit.app/))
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

Gunakan **Python 3.10** agar sesuai dengan lingkungan yang dipakai untuk membuat artefak model.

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

## Menjalankan notebook

Notebook memerlukan dataset lokal dan dependensi analisis tambahan. Dari folder proyek, jalankan:

```bash
python -m pip install -r requirements-notebook.txt
jupyter notebook notebook.ipynb
```

Notebook akan membaca `students_data.csv` dan menghasilkan ulang artefak model serta file CSV untuk inference dan dashboard.

## File utama

| File | Kegunaan |
| --- | --- |
| `app.py` | Antarmuka Streamlit dan proses inference. |
| `student_dropout_model.pkl` | Pipeline preprocessing dan model klasifikasi yang digunakan aplikasi. |
| `requirements.txt` | Dependensi runtime aplikasi Streamlit. |
| `requirements-notebook.txt` | Dependensi tambahan untuk menjalankan notebook analisis. |
| `notebook.ipynb` | Analisis, preprocessing, pelatihan, evaluasi, dan ekspor artefak. |
| `students_data.csv` | Dataset lokal untuk menjalankan notebook. |
| `dashboard_data.csv` | Dataset hasil olahan yang digunakan untuk dashboard. |
| `inference_data.csv` | Dataset hasil preprocessing untuk kebutuhan inference. |
| `encoder.pkl` | Salinan encoder yang diekspor notebook; tidak dimuat terpisah oleh aplikasi. |
| `ghiyyas_abiyasha_winardi_0SqG_Dashboard.png` | Gambar preview dashboard. |

## File minimum untuk deploy Streamlit

Untuk deployment aplikasi saja, unggah file berikut ke root repository:

```text
app.py
student_dropout_model.pkl
requirements.txt
```

Notebook, `students_data.csv`, `inference_data.csv`, `dashboard_data.csv`, dan `encoder.pkl` tidak dibaca oleh aplikasi Streamlit. Sertakan notebook dan `students_data.csv` bila analisis ingin dapat dijalankan ulang dari repository.

Jika README ikut diunggah dan preview dashboard ingin ditampilkan, sertakan juga `ghiyyas_abiyasha_winardi_0SqG_Dashboard.png`.
