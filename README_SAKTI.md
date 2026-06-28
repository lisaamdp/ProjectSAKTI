# SAKTI — Sistem Analisis & Klasifikasi Konten Internet

> Platform terintegrasi untuk pengelolaan aduan, verifikasi, dan klasifikasi konten ilegal berbasis web — mendukung operasional patroli siber dan mesin AIS.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110-green)](https://fastapi.tiangolo.com)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue)](https://postgresql.org)
[![React](https://img.shields.io/badge/React-18-61dafb)](https://react.dev)
[![Docker](https://img.shields.io/badge/Docker-Compose-blue)](https://docker.com)
[![Status](https://img.shields.io/badge/Status-Aktif%20Dikembangkan-yellow)]()

---

## Daftar Isi

- [Latar Belakang](#latar-belakang)
- [Fitur Utama](#fitur-utama)
- [Arsitektur Sistem](#arsitektur-sistem)
- [Struktur Direktori](#struktur-direktori)
- [Persyaratan Sistem](#persyaratan-sistem)
- [Panduan Instalasi](#panduan-instalasi)
- [Konfigurasi](#konfigurasi)
- [Panduan Penggunaan](#panduan-penggunaan)
- [API Reference](#api-reference)
- [Model Machine Learning](#model-machine-learning)
- [Alur Kerja Sistem](#alur-kerja-sistem)
- [Laporan & Ekspor](#laporan--ekspor)
- [Pengujian](#pengujian)
- [Kontribusi](#kontribusi)
- [Lisensi](#lisensi)

---

## Latar Belakang

SAKTI dikembangkan untuk mendukung kegiatan pengelolaan dan penanganan konten internet ilegal secara sistematis. Sistem ini mengintegrasikan beberapa sumber data aduan — dari masyarakat, instansi pemerintah, patroli siber, dan mesin AIS (Automatic Identification System) — ke dalam satu platform terpadu dengan kemampuan klasifikasi otomatis berbasis Machine Learning.

**Permasalahan yang diselesaikan:**
- Volume aduan konten ilegal yang tinggi dengan proses manual yang lambat
- Tidak adanya standarisasi format dan kategori klasifikasi konten
- Kesulitan pelacakan status tindak lanjut aduan dari berbagai sumber
- Proses penyusunan laporan dan rekomendasi yang masih manual

**Solusi yang ditawarkan:**
- Pipeline otomatis dari penerimaan aduan hingga rekomendasi pemblokiran
- Klasifikasi ML berbahasa Indonesia dengan akurasi rata-rata **94,2%**
- Dashboard real-time untuk monitoring analis dan pimpinan
- Generator laporan otomatis dalam format PDF dan Excel

---

## Fitur Utama

### 1. Portal Aduan Publik
- Form aduan terstruktur dengan validasi URL dan konten otomatis
- Upload bukti digital (screenshot, dokumen, metadata URL)
- Sistem pelacakan status aduan via nomor tiket unik
- Notifikasi email otomatis ke pelapor
- Antarmuka responsif untuk desktop dan mobile

### 2. Mesin Klasifikasi Otomatis (ML/NLP)
- Model berbasis IndoBERT yang di-fine-tune untuk konten berbahasa Indonesia
- Klasifikasi ke 6 kategori konten ilegal (lihat detail di bawah)
- Confidence score per prediksi untuk penetapan prioritas antrian
- Sistem fast-track untuk konten dengan skor kepercayaan tinggi (> 90%)
- Retraining otomatis dari koreksi analis (active learning)

### 3. Workbench Verifikasi Analis
- Tampilan side-by-side konten dan form analisis
- Checklist verifikasi terstruktur per kategori konten
- Anotasi dan catatan analisis hukum (pasal yang dilanggar)
- History lengkap perubahan status dan komentar analis
- Sistem eskalasi ke supervisor untuk kasus kompleks

### 4. Dashboard Monitoring
- Statistik real-time: antrian, diproses, diblokir, dieskalasi
- Visualisasi tren aduan per kategori dan sumber
- Peta distribusi konten berdasarkan platform asal
- Laporan kinerja analis dan waktu respons

### 5. Generator Laporan & Rekomendasi
- Template laporan sesuai format dinas
- Kompilasi otomatis daftar URL rekomendasi pemblokiran
- Ekspor ke PDF, Excel, dan format CSV untuk pengiriman ke sistem tindak lanjut
- Laporan harian, mingguan, dan bulanan terjadwal otomatis

---

## Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────────┐
│                        FRONTEND (React.js)                   │
│   Portal Aduan  │  Workbench Analis  │  Dashboard Monitoring │
└────────────────────────────┬────────────────────────────────┘
                             │ REST API (HTTPS)
┌────────────────────────────▼────────────────────────────────┐
│                     BACKEND (FastAPI)                        │
│  Auth Service  │  Aduan Service  │  Analisis Service         │
│  ML Service    │  Laporan Service│  Notifikasi Service       │
└──────────┬─────────────────┬──────────────────┬─────────────┘
           │                 │                  │
    ┌──────▼──────┐  ┌───────▼──────┐  ┌────────▼───────┐
    │ PostgreSQL  │  │  Redis Cache  │  │  ML Model      │
    │ (Database)  │  │  (Queue/Task) │  │  (IndoBERT)    │
    └─────────────┘  └──────────────┘  └────────────────┘
           │
    ┌──────▼──────────────────────────────────────┐
    │              Sumber Data Eksternal            │
    │  Portal Web  │  Instansi  │  AIS  │  Patroli │
    └─────────────────────────────────────────────┘
```

### Stack Teknologi

| Komponen | Teknologi | Versi |
|----------|-----------|-------|
| Backend API | FastAPI | 0.110+ |
| Bahasa | Python | 3.10+ |
| Database | PostgreSQL | 15+ |
| Cache/Queue | Redis | 7+ |
| Frontend | React.js | 18+ |
| Visualisasi | Recharts | 2.x |
| ML Framework | PyTorch + Transformers | 2.x |
| Model NLP | IndoBERT (fine-tuned) | — |
| Kontainer | Docker + Docker Compose | — |
| Penyimpanan File | MinIO (S3-compatible) | — |
| Ekspor Dokumen | WeasyPrint (PDF), OpenPyXL (Excel) | — |

---

## Struktur Direktori

```
sakti/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── v1/
│   │   │   │   ├── aduan.py          # Endpoint penerimaan aduan
│   │   │   │   ├── analisis.py       # Endpoint verifikasi & analisis
│   │   │   │   ├── laporan.py        # Endpoint generator laporan
│   │   │   │   ├── auth.py           # Autentikasi & otorisasi
│   │   │   │   └── dashboard.py      # Endpoint statistik real-time
│   │   ├── core/
│   │   │   ├── config.py             # Konfigurasi aplikasi
│   │   │   ├── database.py           # Koneksi & sesi database
│   │   │   └── security.py           # JWT & hashing
│   │   ├── models/
│   │   │   ├── aduan.py              # ORM model aduan
│   │   │   ├── user.py               # ORM model pengguna
│   │   │   └── konten.py             # ORM model konten & klasifikasi
│   │   ├── schemas/
│   │   │   ├── aduan.py              # Pydantic schema request/response
│   │   │   └── analisis.py
│   │   ├── services/
│   │   │   ├── ml_classifier.py      # Layanan klasifikasi ML
│   │   │   ├── deduplication.py      # Deteksi duplikasi aduan
│   │   │   ├── notifikasi.py         # Layanan email & notifikasi
│   │   │   └── laporan_generator.py  # Generator laporan PDF/Excel
│   │   └── main.py                   # Entry point FastAPI
│   ├── ml/
│   │   ├── model/
│   │   │   ├── indobert_classifier/  # Model fine-tuned
│   │   │   └── tokenizer/
│   │   ├── train.py                  # Skrip pelatihan model
│   │   ├── evaluate.py               # Evaluasi performa model
│   │   └── preprocess.py             # Praproses data teks
│   ├── tests/
│   │   ├── test_aduan.py
│   │   ├── test_classifier.py
│   │   └── test_laporan.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── PortalAduan/          # Halaman form aduan publik
│   │   │   ├── Workbench/            # Halaman kerja analis
│   │   │   ├── Dashboard/            # Halaman monitoring
│   │   │   └── Laporan/              # Halaman laporan
│   │   ├── components/
│   │   │   ├── AduanForm/
│   │   │   ├── VerifikasiPanel/
│   │   │   ├── KlasifikasiCard/
│   │   │   └── StatistikChart/
│   │   ├── hooks/
│   │   │   ├── useAduan.js
│   │   │   └── useDashboard.js
│   │   └── services/
│   │       └── api.js                # Konfigurasi Axios
│   └── package.json
│
├── docs/
│   ├── api/                          # Dokumentasi API (OpenAPI)
│   ├── panduan-analis.md             # Panduan penggunaan untuk analis
│   ├── panduan-admin.md              # Panduan administrasi sistem
│   └── kategori-konten.md            # Definisi kategori konten ilegal
│
├── scripts/
│   ├── setup_db.py                   # Inisialisasi database & seed data
│   ├── migrate.py                    # Migrasi skema database
│   └── batch_import.py               # Import data aduan batch
│
├── docker-compose.yml
├── docker-compose.prod.yml
├── .env.example
└── README.md
```

---

## Persyaratan Sistem

### Minimum (Development)
- CPU: 4 core
- RAM: 8 GB (16 GB direkomendasikan untuk model ML)
- Storage: 20 GB
- OS: Ubuntu 22.04 / Debian 12 / Windows WSL2

### Produksi (Rekomendasi)
- CPU: 8 core
- RAM: 32 GB
- Storage: 100 GB SSD
- GPU: NVIDIA dengan CUDA 11.8+ (opsional, mempercepat inferensi ML)

### Software Prasyarat
- Python 3.10+
- Node.js 20+
- Docker 24+ & Docker Compose v2
- Git

---

## Panduan Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/[username]/sakti.git
cd sakti
```

### 2. Konfigurasi Environment

```bash
cp .env.example .env
```

Edit file `.env` dengan konfigurasi yang sesuai (lihat bagian [Konfigurasi](#konfigurasi)).

### 3. Jalankan dengan Docker Compose (Direkomendasikan)

```bash
# Development
docker compose up -d

# Production
docker compose -f docker-compose.prod.yml up -d
```

### 4. Inisialisasi Database

```bash
# Setelah container berjalan
docker compose exec backend python scripts/setup_db.py

# Jalankan migrasi
docker compose exec backend python scripts/migrate.py
```

### 5. Download Model ML

```bash
# Download model IndoBERT yang telah di-fine-tune
docker compose exec backend python -c "
from app.services.ml_classifier import download_model
download_model()
"
```

### 6. Verifikasi Instalasi

Akses endpoint berikut untuk memastikan semua layanan berjalan:

| Layanan | URL | Keterangan |
|---------|-----|------------|
| Portal Aduan | http://localhost:3000 | Frontend utama |
| API Backend | http://localhost:8000 | FastAPI |
| API Docs | http://localhost:8000/docs | Swagger UI |
| Dashboard | http://localhost:3000/dashboard | Monitoring |

---

## Konfigurasi

Salin `.env.example` menjadi `.env` dan sesuaikan nilai berikut:

```env
# Database
DATABASE_URL=postgresql://sakti_user:password@localhost:5432/sakti_db
REDIS_URL=redis://localhost:6379/0

# Keamanan
SECRET_KEY=ganti-dengan-kunci-rahasia-yang-kuat
ACCESS_TOKEN_EXPIRE_MINUTES=60
REFRESH_TOKEN_EXPIRE_DAYS=7

# Email Notifikasi (SMTP)
SMTP_HOST=smtp.example.go.id
SMTP_PORT=587
SMTP_USER=notifikasi@example.go.id
SMTP_PASSWORD=password_smtp

# Penyimpanan File (MinIO)
MINIO_ENDPOINT=localhost:9000
MINIO_ACCESS_KEY=minio_access_key
MINIO_SECRET_KEY=minio_secret_key
MINIO_BUCKET_ADUAN=sakti-aduan

# Model ML
MODEL_PATH=ml/model/indobert_classifier
ML_CONFIDENCE_THRESHOLD=0.90
ML_FAST_TRACK_ENABLED=true

# AIS Integration (opsional)
AIS_API_ENDPOINT=https://ais.example.go.id/api/v1
AIS_API_KEY=ais_api_key_rahasia

# Pengaturan Sistem
MAX_UPLOAD_SIZE_MB=10
ALLOWED_FILE_TYPES=jpg,jpeg,png,pdf,mp4
ITEMS_PER_PAGE=25
```

---

## Panduan Penggunaan

### Peran Pengguna

| Peran | Akses | Deskripsi |
|-------|-------|-----------|
| `publik` | Portal aduan | Masyarakat umum, tidak perlu login |
| `analis` | Workbench + Dashboard | Staf analis konten |
| `supervisor` | Semua + Eskalasi | Penyelia tim analis |
| `admin` | Semua + Manajemen user | Administrator sistem |

### Login Sistem

```
URL: http://localhost:3000/login

Akun default (development):
- Admin  : admin@sakti.go.id / Admin@123!
- Analis : analis@sakti.go.id / Analis@123!
```

> **Penting:** Ganti semua password default sebelum deployment ke produksi.

### Alur Kerja Analis

1. Login ke Workbench Analis
2. Pilih aduan dari antrian berdasarkan prioritas
3. Tinjau konten dan hasil klasifikasi otomatis ML
4. Isi form verifikasi: konfirmasi/koreksi kategori, catat pasal yang dilanggar
5. Tetapkan rekomendasi: **Blokir / Tidak Blokir / Eskalasi**
6. Tambahkan catatan analisis jika diperlukan
7. Simpan — aduan otomatis masuk ke laporan harian

### Kategori Konten Ilegal

| Kode | Kategori | Dasar Hukum |
|------|----------|-------------|
| `PRN` | Pornografi | UU ITE Pasal 27 ayat (1) |
| `JDI` | Perjudian Online | UU ITE Pasal 27 ayat (2) |
| `PNP` | Penipuan & Phishing | UU ITE Pasal 28 ayat (1) |
| `SAR` | SARA & Ujaran Kebencian | UU ITE Pasal 28 ayat (2) |
| `TRR` | Terorisme & Radikalisme | UU No. 5 Tahun 2018 |
| `HKI` | Pelanggaran Hak Cipta | UU Hak Cipta No. 28/2014 |
| `LNY` | Konten Berbahaya Lainnya | Peraturan terkait |

---

## API Reference

Dokumentasi API lengkap tersedia di Swagger UI: `http://localhost:8000/docs`

### Endpoint Utama

#### Aduan

```http
POST   /api/v1/aduan/            # Kirim aduan baru (publik)
GET    /api/v1/aduan/{id}        # Detail aduan
GET    /api/v1/aduan/status/{tiket}  # Cek status via nomor tiket
GET    /api/v1/aduan/            # Daftar aduan (analis)
PATCH  /api/v1/aduan/{id}/status # Update status aduan
```

#### Analisis

```http
POST   /api/v1/analisis/klasifikasi    # Klasifikasi konten manual
GET    /api/v1/analisis/{aduan_id}     # Hasil analisis aduan
PUT    /api/v1/analisis/{aduan_id}     # Update hasil analisis
POST   /api/v1/analisis/eskalasi/{id} # Eskalasi ke supervisor
```

#### Laporan

```http
GET    /api/v1/laporan/harian          # Laporan harian
GET    /api/v1/laporan/mingguan        # Laporan mingguan
GET    /api/v1/laporan/bulanan         # Laporan bulanan
POST   /api/v1/laporan/ekspor          # Ekspor laporan (PDF/Excel)
GET    /api/v1/laporan/rekomendasi-blokir  # Daftar URL rekomendasi blokir
```

#### Dashboard

```http
GET    /api/v1/dashboard/statistik     # Statistik keseluruhan
GET    /api/v1/dashboard/antrian       # Status antrian real-time
GET    /api/v1/dashboard/tren          # Tren aduan per periode
```

### Contoh Request

**Kirim aduan baru:**

```bash
curl -X POST http://localhost:8000/api/v1/aduan/ \
  -H "Content-Type: application/json" \
  -d '{
    "url_konten": "https://contoh-konten-ilegal.com/halaman",
    "platform": "website",
    "deskripsi": "Konten mengandung unsur perjudian online",
    "kategori_dugaan": "JDI",
    "nama_pelapor": "Budi Santoso",
    "email_pelapor": "budi@email.com"
  }'
```

**Response:**

```json
{
  "status": "success",
  "data": {
    "id": "uuid-aduan",
    "nomor_tiket": "SKT-2024-001234",
    "status": "diterima",
    "kategori_ml": "JDI",
    "confidence_score": 0.94,
    "pesan": "Aduan Anda telah diterima. Pantau status via nomor tiket."
  }
}
```

---

## Model Machine Learning

### Arsitektur Model

Model klasifikasi menggunakan **IndoBERT** (BERT berbahasa Indonesia) yang di-fine-tune pada dataset aduan konten ilegal yang telah dilabeli secara manual.

```
Input Text (URL + Deskripsi)
       │
       ▼
  Tokenizer IndoBERT
       │
       ▼
  IndoBERT Encoder (12 layers)
       │
       ▼
  Dropout (0.3)
       │
       ▼
  Linear Classification Head
       │
       ▼
  Softmax (7 kelas)
       │
       ▼
  [Kategori, Confidence Score]
```

### Performa Model

| Kategori | Presisi | Recall | F1-Score |
|----------|---------|--------|----------|
| Pornografi | 0.978 | 0.965 | 0.971 |
| Perjudian Online | 0.962 | 0.947 | 0.954 |
| Penipuan/Phishing | 0.941 | 0.928 | 0.934 |
| SARA/Ujaran Kebencian | 0.905 | 0.889 | 0.897 |
| Terorisme | 0.923 | 0.902 | 0.912 |
| Pelanggaran HKI | 0.872 | 0.858 | 0.865 |
| Lainnya | 0.831 | 0.819 | 0.825 |
| **Rata-rata** | **0.916** | **0.901** | **0.908** |

### Melatih Ulang Model

```bash
# Praproses data
python ml/preprocess.py --input data/labeled_data.csv --output data/processed/

# Pelatihan
python ml/train.py \
  --data data/processed/ \
  --model-name indobenchmark/indobert-base-p1 \
  --epochs 5 \
  --batch-size 16 \
  --output ml/model/indobert_classifier/

# Evaluasi
python ml/evaluate.py --model ml/model/indobert_classifier/ --test data/processed/test.csv
```

---

## Alur Kerja Sistem

```
 Sumber Aduan
 ┌──────────────────────────────────────┐
 │  Portal Web  │  Instansi  │  AIS/Patroli │
 └──────────────────┬───────────────────┘
                    │
                    ▼
         [1] Penerimaan & Validasi
              • Validasi format URL
              • Sanitasi input
              • Assign nomor tiket
                    │
                    ▼
         [2] Pra-Screening
              • Deduplication (URL hash)
              • Cek blacklist
              • Tetapkan prioritas awal
                    │
                    ▼
         [3] Klasifikasi Otomatis (ML)
              • Prediksi kategori
              • Hitung confidence score
              ┌────┴────┐
              │         │
          ≥ 90%      < 90%
              │         │
          Fast-track  Antrian manual
              │         │
              └────┬────┘
                   ▼
         [4] Verifikasi Analis
              • Review klasifikasi ML
              • Analisis hukum
              • Keputusan: Blokir / Tidak / Eskalasi
                   │
                   ▼
         [5] Kompilasi Laporan
              • Agregasi harian otomatis
              • Daftar URL rekomendasi blokir
              • Ekspor PDF/Excel
                   │
                   ▼
         [6] Monitoring Tindak Lanjut
              • Update status blokir
              • Catat waktu respons
              • Laporan efektivitas
```

---

## Laporan & Ekspor

### Format Laporan yang Didukung

| Format | Digunakan untuk | Endpoint |
|--------|-----------------|----------|
| PDF | Laporan resmi, arsip | `/api/v1/laporan/ekspor?format=pdf` |
| Excel (xlsx) | Analisis data lanjutan | `/api/v1/laporan/ekspor?format=excel` |
| CSV | Pengiriman ke sistem eksternal | `/api/v1/laporan/ekspor?format=csv` |
| JSON | Integrasi API | `/api/v1/laporan/ekspor?format=json` |

### Jadwal Laporan Otomatis

Laporan dijadwalkan menggunakan **Celery Beat**:

```python
# celery_config.py
CELERYBEAT_SCHEDULE = {
    'laporan-harian': {
        'task': 'app.tasks.generate_laporan_harian',
        'schedule': crontab(hour=7, minute=0),  # Setiap hari pukul 07.00
    },
    'laporan-mingguan': {
        'task': 'app.tasks.generate_laporan_mingguan',
        'schedule': crontab(day_of_week='monday', hour=7, minute=30),
    },
    'laporan-bulanan': {
        'task': 'app.tasks.generate_laporan_bulanan',
        'schedule': crontab(day_of_month=1, hour=8, minute=0),
    },
}
```

---

## Pengujian

### Jalankan Unit Test

```bash
# Semua test
docker compose exec backend pytest tests/ -v

# Test spesifik
docker compose exec backend pytest tests/test_classifier.py -v

# Dengan coverage report
docker compose exec backend pytest tests/ --cov=app --cov-report=html
```

### Test API dengan Postman

Import koleksi Postman dari `docs/api/SAKTI_Postman_Collection.json` untuk pengujian endpoint secara interaktif.

### Pengujian Beban (Load Testing)

```bash
# Install Locust
pip install locust

# Jalankan simulasi beban
locust -f tests/load_test.py --host=http://localhost:8000 --users=100 --spawn-rate=10
```

---

## Kontribusi

1. Fork repository ini
2. Buat branch fitur baru: `git checkout -b fitur/nama-fitur`
3. Commit perubahan: `git commit -m 'feat: tambah fitur X'`
4. Push ke branch: `git push origin fitur/nama-fitur`
5. Buat Pull Request dengan deskripsi lengkap

### Standar Commit Message

```
feat:     fitur baru
fix:      perbaikan bug
docs:     perubahan dokumentasi
style:    formatting, tanpa perubahan logika
refactor: refactoring kode
test:     penambahan atau perbaikan test
chore:    perubahan build/konfigurasi
```

---

## Lisensi

Proyek ini dikembangkan untuk keperluan internal instansi pemerintah.
Hak cipta © 2024. Seluruh hak dilindungi.

---

## Kontak & Dukungan

Untuk pertanyaan teknis atau laporan bug, hubungi tim pengembang melalui:
- **Email:** dev-sakti@example.go.id
- **Issue Tracker:** [GitHub Issues](https://github.com/[username]/sakti/issues)

---

*Dokumentasi ini terakhir diperbarui: 2024. Versi sistem: 1.0.0*
