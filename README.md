# Analisis Pola Spasial dan Temporal Kecelakaan Lalu Lintas di AS

Pipeline big data untuk dataset [US Accidents](https://www.kaggle.com/datasets/sobhanmoosavi/us-accidents) (Januari 2016 sampai Maret 2023): ingest ke HDFS, pemeriksaan mutu data, data mart, model prediksi tingkat keparahan, dan dasbor interaktif.

Proyek mata kuliah Analisis Big Data, Kelompok 3.

## Pertanyaan Analisis

| Kode | Pertanyaan |
|---|---|
| P1 | Pada jam, hari, cuaca, dan wilayah mana kecelakaan paling sering terjadi dan paling sering berdampak berat (Severity 3-4)? |
| P2 | Fitur jalan apa yang berkaitan dengan dampak berat, dan seberapa baik dampak dapat diprediksi saat laporan masuk? |
| P3 | Bagaimana perbandingan antarwilayah dan perubahan tahunannya, dan apakah perubahan itu nyata atau akibat pergeseran sumber data? |

## Ringkasan Data

| Item | Nilai |
|---|---|
| Jumlah baris | 7.728.394 |
| Ukuran CSV mentah | 3,06 GB |
| Jumlah kolom | 46 (mentah), 52 (setelah fitur turunan) |
| Cakupan waktu | 14 Januari 2016 sampai 31 Maret 2023 |
| Negara bagian | 49 |
| Severity 1 / 2 / 3 / 4 | 0,87% / 79,67% / 16,81% / 2,65% |

## Arsitektur

```
Kaggle --stream--> HDFS raw/ --Spark--> staging/ --> clean/ --+--> mart/ --> CSV --> Dasbor
                                                              +--> Model --> model/best
```

Data besar disimpan di HDFS di bawah `/user/accidents`. Hanya hasil ringkas yang disalin ke `notebooks/output/`.

**Teknologi:** Docker Compose, Hadoop HDFS 3.4, Apache Spark 3.5.9 (termasuk MLlib), Jupyter, pandas, Plotly, Chart.js.

## Struktur Repositori

```
.
├── docker-compose-mhs.yml
├── index.html                  # dasbor web
├── shell-pyspark.txt           # unduh wheel Python (arm64)
├── hadoop-config/              # core-site.xml, hdfs-site.xml
├── jupyter/Dockerfile
└── notebooks/
    ├── us_accidents_pipeline.ipynb
    └── output/
        ├── data_mart/
        ├── dashboard_interaktif/
        ├── dashboard_snapshot.html
        ├── fakta_dataset.json
        ├── mutu_*.csv
        ├── hasil_model*.csv
        ├── hasil_replay_per_batch.csv
        └── feature_importance_rf.csv
```

## Cara Menjalankan

### Prasyarat

- Docker dan Docker Compose
- Akun dan API key Kaggle, serta sudah menyetujui ketentuan dataset
- RAM dan ruang disk yang cukup (CSV mentah saja 3,06 GB)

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

Buka `notebooks/us_accidents_pipeline.ipynb`, lalu:

1. Pasang paket tambahan dan restart kernel:
   ```python
   %pip install -q hdfs stream-unzip requests plotly ipywidgets pandas pyarrow
   ```
2. Jalankan sel **Pengaturan Bersama**.
3. Jalankan Bagian 1 sampai 5 secara berurutan. Jangan pakai *Run All* karena Bagian 1 dapat meminta kredensial Kaggle.

Kredensial juga bisa diisi lewat `KAGGLE_USERNAME` dan `KAGGLE_KEY` pada `environment` layanan `jupyter`, dengan nilai dari berkas `.env`. Jangan commit `.env`.

| Bagian | Isi | Keluaran |
|---|---|---|
| 1. Ingest dan pemrosesan | Unduh ke HDFS, casting tipe, fitur turunan | `raw/`, `staging/` |
| 2. Mutu data | Nilai kosong, validasi, bias sumber, pembersihan | `clean/`, `mutu_*.csv` |
| 3. Data mart | Enam tabel agregat | `mart/`, `data_mart/` |
| 4. Model | Random Forest, Logistic Regression, baseline | `model/best`, `hasil_*.csv` |
| 5. Dasbor | Filter dan drill-down | `dashboard_snapshot.html`, `dashboard_interaktif/` |

Bagian 5 tidak memakai Spark dan dapat dijalankan sendiri jika `output/data_mart/` sudah ada.

### 3. Buka dasbor web

```bash
python -m http.server 8000
```

Buka http://localhost:8000. Koneksi internet diperlukan untuk memuat Chart.js.

### Konfigurasi

| Variabel | Bawaan | Fungsi |
|---|---|---|
| `HDFS_URL` | `hdfs://namenode:9000` | Alamat NameNode |
| `SPARK_MASTER` | `spark://spark-master:7077` | Gunakan `local[*]` tanpa cluster |

## Data Mart

Salah satu tabel utamanya adalah `fact_wilayah_tahun`, dengan satu baris per negara bagian per tahun.

| Kolom | Arti |
|---|---|
| `state`, `year` | Negara bagian dan tahun |
| `n` | Jumlah kecelakaan |
| `n_berat` | Jumlah kecelakaan Severity 3-4 |
| `dur_sum`, `dur_n` | Total durasi (menit) dan jumlah baris berdurasi valid |
| `pct_berat` | Persentase dampak berat |
| `n_tahun_lalu`, `pct_berat_tahun_lalu` | Nilai tahun sebelumnya |
| `perubahan_n_pct` | Perubahan jumlah kejadian (%) |
| `perubahan_pct_berat_poin` | Perubahan persentase berat (poin) |

Versi di `dashboard_interaktif/` menambahkan `state_nama` dan `state_fips`.

## Mutu Data

- Tidak ada baris yang dibuang dan tidak ada ID ganda.
- Nilai kosong terbanyak: `end_lat`/`end_lng` (44,03%), `precipitation_in` (28,51%), `wind_chill_f` (25,87%).
- 34.981 durasi lebih dari 24 jam dijadikan NULL.
- Nilai cuaca tak wajar dijadikan NULL: tekanan (448), suhu (63), angin (34), visibilitas (15).

## Hasil Model

Model diuji pada 4.751.751 kejadian periode 2020 Q1 sampai 2023 Q1, dengan dua skema: **Statis** (tidak diperbarui) dan **Adaptif** (diperbarui seiring periode).

| Skema | Model | Accuracy | Macro-F1 | Recall Sev3 | Recall Sev4 |
|---|---|---|---|---|---|
| - | Baseline (selalu Severity 2) | 0,876 | 0,233 | 0,000 | 0,000 |
| Statis | Random Forest | 0,701 | 0,256 | 0,332 | 0,015 |
| Statis | Logistic Regression | 0,628 | 0,262 | 0,466 | 0,097 |
| Adaptif | Random Forest | 0,846 | 0,282 | 0,172 | 0,003 |
| Adaptif | Logistic Regression | 0,766 | **0,317** | 0,442 | 0,045 |

Klasifikasi biner dampak berat (PR-AUC acak = 0,110):

| Skema | Model | PR-AUC | ROC-AUC |
|---|---|---|---|
| Statis | Random Forest | 0,144 | 0,610 |
| Statis | Logistic Regression | 0,159 | 0,624 |
| Adaptif | Random Forest | 0,228 | 0,708 |
| Adaptif | Logistic Regression | **0,237** | 0,708 |

**Kesimpulan:** Skema adaptif lebih baik daripada statis pada macro-F1 dan PR-AUC. Logistic Regression adaptif unggul pada kedua metrik itu, tetapi recall Severity 4 hanya 0,045. Model **belum layak** dipakai untuk menentukan prioritas respons secara otomatis.

**Fitur terpenting (Random Forest):**

- Statis: lampu lalu lintas, negara bagian, penyeberangan.
- Adaptif: negara bagian, bulan, lampu lalu lintas.

## Keterbatasan

- **Bias sumber data.** Komposisi sumber berubah antartahun (Source2 tidak ada lagi pada 2023), sehingga tren tahunan tidak boleh langsung dibaca sebagai perubahan nyata.
- **Tahun 2023 hanya sampai Maret**, sehingga penurunan jumlah pada 2023 bukan penurunan yang sebenarnya.
- **Severity mengukur dampak terhadap lalu lintas**, bukan tingkat cedera korban.
- Fitur penting menunjukkan keterkaitan, bukan sebab-akibat.
- Konfigurasi Docker dan Hadoop hanya untuk lab. Ganti token dan kata sandi bawaan sebelum diekspos ke jaringan.

## Privasi

- Nama jalan dan kode pos dibuang pada tahap pembersihan.
- Koordinat pada tabel peta dibulatkan ke 1 desimal (sekitar 11 km).
- Kota dan sel peta dengan kurang dari 10 kejadian tidak dipublikasikan.

## Tim

| Bagian | Penanggung jawab |
|---|---|
| Pemrosesan | Azriel Kevin Alfarizqi |
| Mutu Data | Muhammad Alif Mahbubi |
| Pertanyaan dan Data | Muhammad Dafa Alvian Ramadhani |
| Model | Iqbal Wahyufirmansyah |
| Dashboard dan Temuan | Rivaldi Rizky Taufani |

## Sumber Data

Sobhan Moosavi, *US Accidents*, tersedia di Kaggle. Ikuti ketentuan lisensi dan sitasi pada halaman dataset.
