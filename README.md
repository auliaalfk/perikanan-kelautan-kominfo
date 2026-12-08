
# Perikanan Kelautan Kominfo

Proyek analisis data perikanan dan kelautan untuk membaca, mengintegrasikan, membersihkan, mengeksplorasi, mengelompokkan, serta membangun model regresi dari berbagai sumber data Excel dan CSV. Hasil pengolahan data disajikan melalui dashboard interaktif berbasis Streamlit.

## Struktur Proyek

- `data/raw/`: menyimpan file data mentah dari berbagai sumber.
- `data/processed/`: menyimpan hasil integrasi dan pembersihan data.
- `src/`: kumpulan fungsi utama untuk pengolahan dan analisis data.
- `scripts/`: skrip untuk menjalankan pipeline pengolahan data.
- `notebooks/`: notebook untuk eksplorasi dan pemodelan data.
- `app/`: aplikasi dashboard Streamlit.
- `output/`: menyimpan hasil analisis, model, laporan, dan visualisasi.
- `requirements.txt`: daftar library Python yang dibutuhkan.

## Teknologi yang Digunakan

- Python
- Pandas dan NumPy
- Scikit-learn
- Matplotlib dan Seaborn
- Streamlit
- PostgreSQL
- SQLAlchemy

## Instalasi

Pastikan Python sudah terpasang, kemudian buat virtual environment.

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
```

### Linux/macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Menjalankan Dashboard

Setelah seluruh dependensi terpasang, jalankan perintah:

```bash
python -m streamlit run app/streamlit_app.py
```

Dashboard dapat diakses melalui alamat lokal yang ditampilkan di terminal, biasanya:

```text
http://localhost:8501
```

## Pengolahan dan Analisis Data

Proyek ini mencakup beberapa tahapan utama:

1. Integrasi data dari berbagai sumber.
2. Pembersihan dan standardisasi data.
3. Eksplorasi data dan pemeriksaan kualitas data.
4. Analisis pengelompokan wilayah menggunakan clustering.
5. Analisis regresi untuk melihat pola hubungan antarvariabel dan menyusun proyeksi.
6. Penyajian hasil analisis melalui dashboard interaktif.

## Konfigurasi

Sesuaikan konfigurasi database dan sumber data melalui file konfigurasi yang tersedia di dalam folder `src/`.

Pastikan informasi sensitif seperti password database, API key, dan kredensial lainnya tidak diunggah ke repository publik.

## Catatan

- Data mentah tidak selalu disertakan dalam repository karena ukuran file dan ketentuan sumber data.
- Pastikan struktur folder dan konfigurasi sudah sesuai sebelum menjalankan pipeline.
- Hasil analisis perlu diperiksa dan divalidasi sebelum digunakan sebagai dasar pengambilan keputusan.
