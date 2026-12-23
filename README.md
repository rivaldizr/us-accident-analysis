# Analisis Pola Spasial dan Temporal Kecelakaan Lalu Lintas di AS

Pipeline big data untuk dataset [US Accidents](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents) (Januari 2016 sampai Maret 2023): ingest ke HDFS, pemeriksaan mutu data, data mart, model prediksi tingkat keparahan, dan dasbor interaktif.

Proyek mata kuliah Analisis Big Data, Kelompok 3.

## Pertanyaan analisis

| Kode | Pertanyaan |
|---|---|
| P1 | Kapan dan di mana kecelakaan berdampak berat (Severity 3-4) sering terjadi, dan bagaimana kaitannya dengan cuaca? |
| P2 | Fitur jalan apa yang berkaitan dengan dampak berat, dan seberapa baik dampak berat dapat diprediksi saat kecelakaan dilaporkan? |
| P3 | Bagaimana tren kecelakaan antarwilayah dari tahun ke tahun? |

## Ringkasan data

| Item | Nilai |
|---|---|
| Jumlah baris | 7.728.394 |
| Ukuran CSV mentah | 3,06 GB |
| Kolom | 46 (mentah), 52 (setelah fitur turunan) |
| Cakupan waktu | 14 Januari 2016 sampai 31 Maret 2023 |
| Negara bagian | 49 |
| Distribusi Severity | 1: 0,87% · 2: 79,67% · 3: 16,81% · 4: 2,65% |

## Arsitektur

```
Kaggle ──stream──> HDFS raw/ ──Spark──> staging/ ──> clean/ ──┬──> mart/ ──> CSV ──> Dasbor
                                                              └──> Random Forest / Logistic Regression ──> model/best
```

Seluruh data besar berada di HDFS di bawah `/user/accidents`. Hanya hasil ringkas yang disalin ke `notebooks/output/`.

**Teknologi:** Docker Compose, Hadoop HDFS 3.4, Apache Spark 3.5.9 (termasuk MLlib), Jupyter, pandas, Plotly, Chart.js.

## Struktur repositori

```
.
├── docker-compose-mhs.yml        # layanan lab big data
├── index.html                    # dasbor web
├── shell-pyspark.txt             # perintah unduh wheel Python (arm64)
├── hadoop-config/                # core-site.xml, hdfs-site.xml
├── jupyter/Dockerfile            # image Jupyter + PySpark + konektor
└── notebooks/
    ├── us_accidents_pipeline.ipynb
    └── output/
        ├── data_mart/            # tabel agregat
        ├── dashboard_interaktif/ # CSV untuk index.html
        ├── dashboard_snapshot.html
        ├── mutu_*.csv            # laporan mutu data
        ├── hasil_model*.csv      # evaluasi model
        └── feature_importance_rf.csv
```

## Cara menjalankan

### Prasyarat
- Docker dan Docker Compose
- Akun Kaggle dan API key, serta sudah menyetujui ketentuan dataset di halaman Kaggle
- RAM dan ruang disk yang cukup: batas memori layanan yang dipakai berjumlah belasan GB, dan CSV mentahnya saja 3,06 GB

### 1. Nyalakan layanan

```bash
git clone https://github.com/rivaldizr/us-accident-analysis.git
cd us-accident-analysis
docker compose -f docker-compose-mhs.yml up -d --build namenode datanode spark-master spark-worker jupyter
```

| Layanan | Alamat |
|---|---|
| Jupyter | http://localhost:8888 (token bawaan: `changeme`) |
| HDFS NameNode UI | http://localhost:9870 |
| Spark Master UI | http://localhost:8080 |

### 2. Jalankan notebook

Buka `notebooks/us_accidents_pipeline.ipynb` di Jupyter.

1. Pasang paket tambahan yang belum ada di image, lalu restart kernel:
   ```python
   %pip install -q hdfs stream-unzip requests plotly ipywidgets pandas pyarrow
   ```
2. Jalankan sel **Pengaturan Bersama**.
3. Jalankan Bagian 1 sampai 5 secara berurutan. Jangan pakai *Run All*, karena Bagian 1 dapat meminta kredensial Kaggle lewat `input()`.

Agar kredensial Kaggle tidak perlu diketik, tambahkan `KAGGLE_USERNAME` dan `KAGGLE_KEY` pada `environment` layanan `jupyter`, lalu isi nilainya di berkas `.env`. Jangan commit berkas `.env`.

| Bagian | Isi | Keluaran |
|---|---|---|
| 1. Ingest & pemrosesan | Unduh ke HDFS, casting tipe, fitur turunan | `raw/`, `staging/` |
| 2. Mutu data | Nilai kosong, aturan validasi, bias sumber, pembersihan | `clean/`, `mutu_*.csv` |
| 3. Data mart | Enam tabel agregat | `mart/`, `data_mart/` |
| 4. Model | Random Forest, Logistic Regression, baseline | `model/best`, `hasil_model*.csv` |
| 5. Dasbor | Filter dan drill-down | `dashboard_snapshot.html`, `dashboard_interaktif/` |

Bagian 5 tidak memakai Spark dan dapat dijalankan sendiri jika `output/data_mart/` sudah ada.

### 3. Buka dasbor web

Dasbor harus dibuka lewat server, bukan diklik dua kali. Dari folder utama repositori:

```bash
python -m http.server 8000
```

Lalu buka http://localhost:8000. Data dimuat dari `notebooks/output/dashboard_interaktif/`, dan koneksi internet diperlukan untuk memuat Chart.js.

### Konfigurasi

| Variabel | Bawaan | Fungsi |
|---|---|---|
| `HDFS_URL` | `hdfs://namenode:9000` | Alamat NameNode |
| `SPARK_MASTER` | `spark://spark-master:7077` | Gunakan `local[*]` tanpa cluster |
| `SAMPLE_FRAC` | `0.05` | Porsi data untuk pelatihan model |
| `NUM_TREES` | `20` | Jumlah pohon Random Forest |
| `MAX_DEPTH` | `6` | Kedalaman maksimum pohon |

## Mutu data

- Tidak ada baris yang dibuang dan tidak ditemukan ID ganda.
- Kolom dengan nilai kosong terbanyak: `end_lat`/`end_lng` (44,03%), `precipitation_in` (28,51%), `wind_chill_f` (25,87%).
- 34.981 baris berdurasi lebih dari 24 jam; durasinya dijadikan NULL.
- Nilai cuaca yang tidak wajar dijadikan NULL, dan imputasi dilakukan di pipeline model.

## Hasil model

Dilatih pada sampel 5% data (308.695 baris latih, 77.162 baris uji). Fitur yang baru diketahui setelah kejadian, seperti durasi dan jarak dampak, tidak dipakai.

| Model | Accuracy | Macro-F1 | PR-AUC (berat) | ROC-AUC (berat) |
|---|---|---|---|---|
| Baseline (selalu Severity 2) | 0,797 | 0,222 | 0,194 (acak) | - |
| Random Forest | 0,326 | 0,233 | 0,271 | 0,614 |
| Logistic Regression | 0,349 | 0,244 | 0,312 | 0,663 |

**Kesimpulan:** Logistic Regression memiliki macro-F1 tertinggi, tetapi hanya 0,022 di atas baseline, dengan precision yang sangat rendah pada Severity 1 (0,027) dan 4 (0,060). Model ini **belum layak** dipakai untuk menentukan prioritas respons secara otomatis.

Fitur terpenting pada Random Forest: bulan, lampu lalu lintas, negara bagian, suhu, dan tekanan udara.

## Keterbatasan

- **Bias sumber data.** Komposisi sumber berubah antartahun dan proporsi Severity 3-4 berbeda jauh antar sumber, sehingga tren tahunan tidak boleh langsung dibaca sebagai perubahan kejadian nyata.
- **Tahun 2023 tidak penuh** (sampai Maret).
- **Severity mengukur dampak terhadap lalu lintas**, bukan tingkat cedera korban.
- Hasil model berasal dari sampel 5% dan belum diuji pada data penuh.
- Konfigurasi Docker dan Hadoop hanya untuk lab. Ganti token dan kata sandi bawaan sebelum layanan diekspos ke jaringan.

## Privasi

- Nama jalan dan kode pos dibuang pada tahap pembersihan.
- Koordinat pada tabel peta dibulatkan ke 1 desimal (sel sekitar 11 km).
- Kota dan sel peta dengan kurang dari 10 kejadian tidak dipublikasikan.

## Tim

| Bagian | Penanggung jawab |
|---|---|
| Pemrosesan | Rivaldi Rizky Taufani |
| Mutu Data | Muhammad Alif Mahbubi |
| Pertanyaan dan Data | Muhammad Dafa Alvian Ramadhani |
| Model | Iqbal Wahyufirmansyah |
| Dashboard dan Temuan | Azriel Kevin Alfarizqi |

## Sumber data

Sobhan Moosavi, *US Accidents*, tersedia di Kaggle. Ikuti ketentuan lisensi dan sitasi pada halaman dataset tersebut.
