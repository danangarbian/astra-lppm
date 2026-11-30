# Dashboard LPPM & Portal Akreditasi Multi-Lembaga (ITB Asia Malang)

Versi **Static Web Standalone** (siap di-host langsung di **GitHub Pages** tanpa server/database) yang memuat data nyata audit LPPM (`84` dosen, `813` Penelitian, `257` PkM, `63` referensi `ID-Publikasi`, Kepatuhan Roadmap, & SDGs 1–17).

## Fitur Utama
- **11 Akun Terdedikasi Unit-Locked + Quick User Switcher & Login Manual**:
  - Setiap akun otomatis mengunci tampilan sesuai otoritasnya (Institusi, Fakultas, atau Prodi tanpa dropdown campur unit kecuali `admin_lp2m`).
- **4 Standar Lembaga Akreditasi Otomatis**:
  - `LAM INFOKOM` (S1 Teknik Informatika, S1 Sistem Komputer)
  - `LAM DEPILAR LKPS 1.0` (S1 Desain Komunikasi Visual)
  - `LAMEMBA DKPS 2.0` (S1 Manajemen, S1 Akuntansi, S2 Manajemen)
  - `BAN-PT IAPT 4.1` (Tingkat Institusi ITB Asia Malang)
- **Utak-Atik & Simulasi Komposisi DTPR/DTPS (Comot Dosen Lintas Prodi)**:
  - Include/exclude dosen homebase dan pinjam dosen lintas Prodi (S3 / Lektor Kepala / Profesor), dengan kalkulasi ulang real-time untuk indikator SDM, grafik Tridharma, Roadmap, SDGs 1–17, Publikasi tertaut, dan Matriks LKPS/DKPS.
- **Importer Publikasi SISCA v2.5.0 & Ekspor CSV Aman**:
  - Mendukung impor file `.xls` (HTML table SISCA v2.5.0 16 kolom), `.csv` (RFC-4180), dan `.json`, dilengkapi deduplikasi otomatis serta sanitasi formula CSV.

## Daftar 11 Akun Demo (Role & Unit Terkunci)

| Username | Peran | Cakupan Unit Terkunci | Lembaga Akreditasi |
|---|---|---|---|
| `admin_lp2m` | Admin LP2M | Semua Unit (Institusi, 3 Fakultas, 6 Prodi) | Multi-Lembaga |
| `institusi_asia` | Eksekutif Institusi | ITB Asia Malang | BAN-PT IAPT 4.1 |
| `fakultas_ftd` | Dekan FTD | FTD (TI S1, SK S1, DKV S1) | LAM INFOKOM & LAM DEPILAR |
| `fakultas_feb` | Dekan FEB | FEB (Manajemen S1, Akuntansi S1) | LAMEMBA DKPS 2.0 |
| `fakultas_pasca` | Direktur Pascasarjana | Pascasarjana (Manajemen S2) | LAMEMBA DKPS 2.0 |
| `prodi_ti` | Kaprodi S1 TI | Teknik Informatika (S1) | LAM INFOKOM |
| `prodi_sk` | Kaprodi S1 SK | Sistem Komputer (S1) | LAM INFOKOM |
| `prodi_dkv` | Kaprodi S1 DKV | Desain Komunikasi Visual (S1) | LAM DEPILAR LKPS 1.0 |
| `prodi_manajemen` | Kaprodi S1 Manajemen | Manajemen (S1) | LAMEMBA DKPS 2.0 |
| `prodi_akuntansi` | Kaprodi S1 Akuntansi | Akuntansi (S1) | LAMEMBA DKPS 2.0 |
| `prodi_mm` | Kaprodi S2 Manajemen | Manajemen (S2) | LAMEMBA DKPS 2.0 |

> **Catatan Kredensial Demo**: Tombol **Quick User Switcher** tersedia di bar paling atas untuk berpindah antar 11 akun dalam 1 klik, dan daftar lengkap username/sandi demo ditampilkan langsung di dalam modal **Login Manual** saat membuka `index.html`.
