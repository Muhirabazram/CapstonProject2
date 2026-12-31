# SIASMA — Sistem Administrasi Surat Mahasiswa

**Proyek Capstone 2 · STMIK Bandung**

SIASMA adalah aplikasi web untuk mendigitalkan dan mengotomatiskan alur persuratan akademik mahasiswa di lingkungan STMIK Bandung: mulai dari pengajuan surat dengan formulir dinamis, unggah berkas persyaratan dan tanda tangan digital, verifikasi admin, penomoran surat otomatis, hingga penerbitan dan pengunduhan surat resmi `.docx`.

> **Proyek kampus ini dikerjakan secara berkelompok oleh 2 orang dalam 1 tim.**

## Anggota tim

| Nama | NIM |
|---|---|
| Berlina Shobirah | 1224008 |
| Muhammad Irfan Abdul Aziz Ramdani | 1224014 |

---

## Fitur utama

### Role Mahasiswa

- Dashboard ringkasan pengajuan: total, diproses, selesai, dan ditolak.
- Formulir pengajuan dinamis berdasarkan kategori surat.
- Unggah berkas persyaratan dan tanda tangan digital.
- Timeline status pengajuan dan riwayat lengkap.
- Pengajuan ulang (*re-apply*) untuk surat yang ditolak.
- Pratinjau dan unduh lembar permohonan serta surat pengantar/resmi.

### Role Administrator

- Dashboard statistik dan status pengajuan masuk.
- Kelola data mahasiswa: tambah, edit, reset password, dan **impor Excel/CSV**.
- Kelola kategori surat, variabel dinamis, dan template dokumen.
- Verifikasi, proses, tolak (dengan alasan), dan terbitkan surat.
- Penomoran surat resmi otomatis (format `{nomor}/STMIK-BDG/{PRODI|WK-3}/E/{bulan romawi}/{tahun}`).
- Unduh template kosong untuk permohonan maupun pengantar.

### Pendukung

- Autentikasi & otorisasi per peran (`admin`, `mahasiswa`) dengan Laravel Sanctum.
- Notifikasi status via email dan *notification bell*.
- Pratinjau dokumen terintegrasi di modal.
- Tema terang dan gelap (*light / dark mode*).
- Bahasa antarmuka Bahasa Indonesia.

---

## Teknologi

| Bagian | Stack |
|---|---|
| Backend | Laravel 12/13, PHP 8.3, REST API, Laravel Sanctum |
| Database | SQLite/MySQL (lihat `.env.example` dan `adm_surat_db.sql`) |
| Dokumen | PHPWord (`TemplateProcessor`), DomPDF, Maatwebsite Excel |
| Frontend | React 18, Vite, Tailwind CSS, Axios, React Router, Lucide Icons |
| Lainnya | Template surat `.docx`, Manual Book PDF |

---

## Struktur repositori

```text
.
├── Backend/                 # Laravel REST API, migrasi, seeder, generator dokumen
├── Frontend/                # React + Vite + Tailwind (SIASMA-stmik)
├── Manual book/
│   └── Manual Book Sistem Administrasi Surat.pdf
├── Template surat/          # Template .docx permohonan & pengantar
├── adm_surat_db.sql         # Dump database contoh
└── README.md
```

Panduan operasional lengkap untuk mahasiswa dan administrator tersedia di **[Manual Book Sistem Administrasi Surat](Manual%20book/Manual%20Book%20Sistem%20Administrasi%20Surat.pdf)**. Kredensial akun demo/default juga tercantum di dalam manual book tersebut.

---

## Menjalankan secara lokal

### Backend

```bash
cd Backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```

Atur koneksi database, mail, dan penyimpanan di `.env` sesuai lingkungan Anda. Impor `adm_surat_db.sql` bila ingin memakai data contoh.

### Frontend

```bash
cd Frontend
npm install
npm run dev
```

Frontend akan memanggil API backend sesuai konfigurasi `Frontend/src/api/axios.js`.

---

## Catatan

Proyek ini dibuat untuk keperluan akademik / Capstone 2 di STMIK Bandung. Sebelum dipakai di lingkungan produksi nyata, periksa kembali konfigurasi keamanan, kredensial, izin berkas, dan lisensi aset/dokumen yang digunakan.

---

## English overview

**SIASMA (Student Letter Administration System)** is a Capstone 2 web application for STMIK Bandung that digitizes student letter requests: dynamic forms, requirement and digital signature uploads, admin verification, automatic official letter numbering, and `.docx` generation.

It was built by a **two-person team**: **Berlina Shobirah (1224008)** and **Muhammad Irfan Abdul Aziz Ramdani (1224014)**.

Backend: Laravel REST API + Sanctum + PHPWord + Maatwebsite Excel. Frontend: React 18 + Vite + Tailwind CSS. See the [Manual Book](Manual%20book/Manual%20Book%20Sistem%20Administrasi%20Surat.pdf) for full user guides and demo accounts.
