# Pengantar Basis Data
**Persona:** Dr. Siti Rahayu, S.Kom., M.T.
**Mata Kuliah:** Analisis dan Desain Basis Data
**SKS:**3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Fundamental
**Keywords:** basis data, database, DBMS, model data, arsitektur database, SQL, file system, data independence

---

## 1. Pengantar Sistem Basis Data

### 1.1 Apa itu Basis Data?

Basis Data (Database) adalah kumpulan data yang terorganisir, saling terhubung, dan disimpan secara elektronik dalam suatu sistem komputer yang memungkinkan akses, pengelolaan, dan pembaruan data secara efisien.

```
KONSEP DASAR BASIS DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI BASIS DATA                                                    │
│                                                                         │
│  "Kumpulan data yang terorganisir yang dirancang untuk dapat           │
│   diakses, dikelola, dan diperbarui dengan mudah"                      │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                      CONTOH BASIS DATA                            │ │
│  │                                                                   │ │
│  │  Sistem Akademik:                                                 │ │
│  │  ├── Data Mahasiswa (NIM, Nama, Jurusan, Angkatan)               │ │
│  │  ├── Data Mata Kuliah (Kode, Nama, SKS, Semester)                │ │
│  │  ├── Data Dosen (NIP, Nama, Bidang, Email)                       │ │
│  │  ├── Data Nilai (NIM, Kode MK, Semester, Grade)                  │ │
│  │  └── Data Jadwal (Kode MK, Ruang, Hari, Jam)                     │ │
│  │                                                                   │ │
│  │  E-Commerce:                                                      │ │
│  │  ├── Data Produk (ID, Nama, Harga, Stok, Kategori)               │ │
│  │  ├── Data Pelanggan (ID, Nama, Alamat, Email)                    │ │
│  │  ├── Data Pesanan (ID, Tanggal, Status, Total)                   │ │
│  │  └── Data Pembayaran (ID Pesanan, Metode, Status)                │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Karakteristik Basis Data

```markdown
## 5 Karakteristik Utama Basis Data

| No | Karakteristik | Penjelasan | Contoh |
|----|---------------|------------|--------|
| 1 | **Persistent** | Data tersimpan permanen hingga dihapus eksplisit | Data mahasiswa tetap ada setelah sistem mati |
| 2 | **Shared** | Dapat diakses banyak pengguna bersamaan | Admin dan dosen akses data bersamaan |
| 3 | **Interrelated** | Data saling terhubung melalui relasi | Mahasiswa terhubung dengan Nilai dan MK |
| 4 | **Integrated** | Data terpusat, tidak tersebar | Semua data akademik dalam 1 sistem |
| 5 | **Controlled Redundancy** | Duplikasi data diminimalkan | NIM hanya disimpan sekali, direferensi |
```

### 1.3 Data vs Informasi vs Knowledge

```
HIERARKI DIKW (Data - Information - Knowledge - Wisdom)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                           WISDOM                                        │
│                    "Kapan harus mendaftar                               │
│                     ulang berdasarkan                                   │
│                     tren dan pengalaman"                                │
│                             ▲                                           │
│                             │                                           │
│                         KNOWLEDGE                                       │
│                   "Mahasiswa X harus                                    │
│                    mengulang MK Kalkulus                                │
│                    karena 3 kali tidak lulus"                           │
│                             ▲                                           │
│                             │                                           │
│                        INFORMATION                                      │
│                  "Ahmad Fauzi mendapat                                  │
│                   nilai D pada Kalkulus                                 │
│                   di semester gasal 2024"                               │
│                             ▲                                           │
│                             │                                           │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │                         DATA                                │    │
│     │    "12345001", "Ahmad Fauzi", "D", "MAT101", "2024-1"       │    │
│     │                                                             │    │
│     │    • Fakta mentah tanpa konteks                             │    │
│     │    • Belum bermakna                                         │    │
│     │    • Perlu diproses                                         │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Sistem Basis Data

### 2.1 Komponen Sistem Basis Data

```
KOMPONEN SISTEM BASIS DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                          ┌───────────────┐                              │
│                          │    USERS      │                              │
│                          │  ┌─────────┐  │                              │
│                          │  │End User │  │                              │
│                          │  │   DBA   │  │                              │
│                          │  │Developer│  │                              │
│                          │  └─────────┘  │                              │
│                          └───────┬───────┘                              │
│                                  │                                      │
│                                  ▼                                      │
│                     ┌────────────────────────┐                          │
│                     │   APPLICATION SYSTEM   │                          │
│                     │   ┌────────────────┐   │                          │
│                     │   │ Query Processor│   │                          │
│                     │   │ Forms Generator│   │                          │
│                     │   │ Report Writer  │   │                          │
│                     │   └────────────────┘   │                          │
│                     └───────────┬────────────┘                          │
│                                 │                                       │
│                                 ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    DBMS (SOFTWARE)                                │  │
│  │  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐        │  │
│  │  │ Query          │ │ Transaction    │ │ Storage        │        │  │
│  │  │ Processor      │ │ Manager        │ │ Manager        │        │  │
│  │  └────────────────┘ └────────────────┘ └────────────────┘        │  │
│  │  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐        │  │
│  │  │ Buffer         │ │ Concurrency    │ │ Recovery       │        │  │
│  │  │ Manager        │ │ Control        │ │ Manager        │        │  │
│  │  └────────────────┘ └────────────────┘ └────────────────┘        │  │
│  └──────────────────────────────┬───────────────────────────────────┘  │
│                                 │                                       │
│                                 ▼                                       │
│                     ┌────────────────────────┐                          │
│                     │   DATABASE (STORAGE)   │                          │
│                     │   ┌────────────────┐   │                          │
│                     │   │ Data Files     │   │                          │
│                     │   │ Index Files    │   │                          │
│                     │   │ Log Files      │   │                          │
│                     │   │ System Catalog │   │                          │
│                     │   └────────────────┘   │                          │
│                     └────────────────────────┘                          │
│                                 │                                       │
│                                 ▼                                       │
│                     ┌────────────────────────┐                          │
│                     │   HARDWARE             │                          │
│                     │   HDD/SSD, RAM, CPU    │                          │
│                     └────────────────────────┘                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Pengguna Basis Data

```markdown
## Jenis Pengguna Basis Data

### 1. Database Administrator (DBA)
```
Tanggung Jawab:
├── Instalasi dan konfigurasi DBMS
├── Desain dan implementasi skema database
├── Backup dan recovery
├── Monitoring performa dan tuning
├── Keamanan dan kontrol akses
├── Upgrade dan patching
└── Troubleshooting
```

### 2. Database Designer
```
Tanggung Jawab:
├── Analisis kebutuhan data
├── Desain skema konseptual (ERD)
├── Desain skema logis (tabel, relasi)
├── Normalisasi struktur data
└── Optimasi desain
```

### 3. Application Developer
```
Tanggung Jawab:
├── Menulis query SQL
├── Integrasi database dengan aplikasi
├── Optimasi query
├── Implementasi data access layer
└── Testing database interaction
```

### 4. End User
```
Jenis:
├── Casual User: Akses sesekali melalui aplikasi
├── Naive User: Akses rutin melalui aplikasi standar
├── Sophisticated User: Dapat menulis query sendiri
└── Specialized User: Akses untuk aplikasi khusus
```
```

---

## 3. Database Management System (DBMS)

### 3.1 Apa itu DBMS?

```
APA ITU DBMS?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DBMS (Database Management System)                                     │
│  = Software yang bertindak sebagai perantara antara pengguna           │
│    dan basis data                                                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │     USER/APPLICATION                                              │ │
│  │            │                                                      │ │
│  │            │  SQL Query: SELECT * FROM students WHERE gpa > 3.5   │ │
│  │            │                                                      │ │
│  │            ▼                                                      │ │
│  │  ┌─────────────────────┐                                          │ │
│  │  │       DBMS          │                                          │ │
│  │  │  ┌───────────────┐  │                                          │ │
│  │  │  │ Parse Query   │  │  1. Parsing & Validation                 │ │
│  │  │  │ Optimize      │  │  2. Query Optimization                   │ │
│  │  │  │ Execute       │  │  3. Execution Plan                       │ │
│  │  │  │ Return Result │  │  4. Access Storage                       │ │
│  │  │  └───────────────┘  │  5. Return Result                        │ │
│  │  └─────────────────────┘                                          │ │
│  │            │                                                      │ │
│  │            ▼                                                      │ │
│  │     ┌─────────────┐                                               │ │
│  │     │  DATABASE   │                                               │ │
│  │     │  (Storage)  │                                               │ │
│  │     └─────────────┘                                               │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Fungsi Utama DBMS

```markdown
## 6 Fungsi Utama DBMS

### 1. Data Definition (DDL)
Mendefinisikan struktur data: tabel, kolom, tipe data, constraints

```sql
-- Contoh DDL
CREATE TABLE mahasiswa (
    nim         VARCHAR(10) PRIMARY KEY,
    nama        VARCHAR(100) NOT NULL,
    jurusan     VARCHAR(50),
    angkatan    INT,
    gpa         DECIMAL(3,2)
);

ALTER TABLE mahasiswa ADD COLUMN email VARCHAR(100);
DROP TABLE mahasiswa;
```

### 2. Data Manipulation (DML)
Menyisipkan, mengubah, menghapus, dan mengambil data

```sql
-- Contoh DML
INSERT INTO mahasiswa VALUES ('123', 'Ahmad', 'TI', 2022, 3.75);
UPDATE mahasiswa SET gpa = 3.80 WHERE nim = '123';
DELETE FROM mahasiswa WHERE angkatan < 2020;
SELECT * FROM mahasiswa WHERE gpa > 3.5;
```

### 3. Data Security
Mengontrol akses dan melindungi data dari akses tidak sah

```sql
-- Contoh Security
CREATE USER 'admin'@'localhost' IDENTIFIED BY 'password';
GRANT SELECT, INSERT ON akademik.mahasiswa TO 'admin';
REVOKE DELETE ON akademik.mahasiswa FROM 'admin';
```

### 4. Data Integrity
Menjaga konsistensi dan kebenaran data dengan constraints

```sql
-- Contoh Integrity Constraints
CREATE TABLE nilai (
    id          INT PRIMARY KEY AUTO_INCREMENT,
    nim         VARCHAR(10) NOT NULL,
    kode_mk     VARCHAR(10) NOT NULL,
    grade       CHAR(1) CHECK (grade IN ('A','B','C','D','E')),
    semester    VARCHAR(10) NOT NULL,
    FOREIGN KEY (nim) REFERENCES mahasiswa(nim),
    FOREIGN KEY (kode_mk) REFERENCES matakuliah(kode),
    UNIQUE (nim, kode_mk, semester)
);
```

### 5. Concurrency Control
Mengelola akses bersamaan oleh banyak pengguna

```
Concurrency Issues:
├── Lost Update: Dua transaksi update bersamaan
├── Dirty Read: Membaca data yang belum commit
├── Unrepeatable Read: Data berubah antar query
└── Phantom Read: Row baru muncul dalam query range

Solutions:
├── Locking (Pessimistic)
├── MVCC (Optimistic)
└── Isolation Levels
```

### 6. Backup & Recovery
Menyediakan pemulihan dari kegagalan sistem

```bash
# MySQL Backup
mysqldump -u root -p akademik > backup.sql

# MySQL Restore
mysql -u root -p akademik < backup.sql

# Point-in-Time Recovery menggunakan binary log
mysqlbinlog mysql-bin.000001 | mysql -u root -p
```
```

### 3.3 DBMS Populer

```
DBMS POPULER DAN PERBANDINGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RELATIONAL DATABASE (RDBMS)                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  MySQL          │ Oracle        │ PostgreSQL    │ SQL Server   │   │
│  │  ───────────────│───────────────│───────────────│─────────────  │   │
│  │  Open source    │ Enterprise    │ Open source   │ Microsoft    │   │
│  │  Web apps       │ Large corp    │ Advanced      │ Windows      │   │
│  │  Simple         │ Feature-rich  │ Extensible    │ .NET stack   │   │
│  │  Fast reads     │ Expensive     │ Standards     │ BI tools     │   │
│  │                                                                 │   │
│  │  SQLite                                                         │   │
│  │  ──────────                                                     │   │
│  │  Embedded, serverless, single file                              │   │
│  │  Mobile apps, desktop apps, testing                             │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NoSQL DATABASE                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  Document       │ Key-Value     │ Column-Family │ Graph        │   │
│  │  ───────────────│───────────────│───────────────│─────────────  │   │
│  │  MongoDB        │ Redis         │ Cassandra     │ Neo4j        │   │
│  │  CouchDB        │ Memcached     │ HBase         │ ArangoDB     │   │
│  │                 │ DynamoDB      │ Scylla        │              │   │
│  │                                                                 │   │
│  │  Use Cases:                                                     │   │
│  │  - Document: Flexible schema, JSON data                        │   │
│  │  - Key-Value: Caching, sessions, simple lookups                │   │
│  │  - Column: Time series, large scale analytics                  │   │
│  │  - Graph: Social networks, recommendations                      │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.4 Keuntungan dan Kerugian DBMS

```markdown
## Keuntungan Menggunakan DBMS

| No | Keuntungan | Penjelasan |
|----|------------|------------|
| 1 | **Mengurangi Redundansi** | Data tidak diduplikasi di banyak tempat |
| 2 | **Konsistensi Data** | Perubahan langsung tercermin di seluruh sistem |
| 3 | **Integritas Data** | Constraints memastikan data valid |
| 4 | **Keamanan** | Kontrol akses berbasis pengguna |
| 5 | **Independensi Data** | Perubahan struktur tidak mempengaruhi aplikasi |
| 6 | **Backup & Recovery** | Pemulihan otomatis dari kegagalan |
| 7 | **Concurrency** | Multi-user access terkontrol |
| 8 | **Standarisasi** | SQL sebagai bahasa query standar |

## Kerugian DBMS

| No | Kerugian | Penjelasan |
|----|----------|------------|
| 1 | **Kompleksitas** | Memerlukan tenaga ahli (DBA) |
| 2 | **Biaya** | Lisensi, hardware, training |
| 3 | **Performance Overhead** | Lapisan abstraksi menambah overhead |
| 4 | **Single Point of Failure** | Database down = sistem down |
| 5 | **Vendor Lock-in** | Sulit migrasi antar DBMS |
```

---

## 4. File System vs DBMS

### 4.1 Pendekatan File System Tradisional

```
PENDEKATAN FILE SYSTEM TRADISIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEPARTEMEN A              DEPARTEMEN B              DEPARTEMEN C       │
│  ┌──────────────┐         ┌──────────────┐         ┌──────────────┐    │
│  │ Program A1   │         │ Program B1   │         │ Program C1   │    │
│  └──────┬───────┘         └──────┬───────┘         └──────┬───────┘    │
│         │                        │                        │             │
│         ▼                        ▼                        ▼             │
│  ┌──────────────┐         ┌──────────────┐         ┌──────────────┐    │
│  │ File A.dat   │         │ File B.dat   │         │ File C.dat   │    │
│  │              │         │              │         │              │    │
│  │ NIM          │         │ NIM          │         │ NIM          │    │
│  │ Nama         │         │ Nama         │         │ Nama         │    │
│  │ Alamat       │         │ Email        │         │ Telepon      │    │
│  │ Jurusan      │         │ IPK          │         │ Alamat       │    │
│  └──────────────┘         └──────────────┘         └──────────────┘    │
│                                                                         │
│  MASALAH:                                                               │
│  ├── Data Redundancy: NIM, Nama tersimpan di banyak file               │
│  ├── Data Inconsistency: Update di satu file tapi tidak di yang lain   │
│  ├── Data Isolation: Data tersebar di berbagai format                  │
│  ├── Integrity Problems: Tidak ada constraint antar file               │
│  ├── Atomicity Problems: Tidak ada transaksi                           │
│  ├── Concurrent Access: Sulit mengatur akses bersamaan                 │
│  └── Security Problems: Kontrol akses per file, bukan per data         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Pendekatan Database

```
PENDEKATAN DBMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEPARTEMEN A          DEPARTEMEN B          DEPARTEMEN C               │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐            │
│  │ Program A1   │     │ Program B1   │     │ Program C1   │            │
│  └──────────────┘     └──────────────┘     └──────────────┘            │
│         │                    │                    │                     │
│         └────────────────────┼────────────────────┘                     │
│                              │                                          │
│                              ▼                                          │
│                     ┌─────────────────┐                                 │
│                     │      DBMS       │                                 │
│                     │  ┌───────────┐  │                                 │
│                     │  │ Security  │  │                                 │
│                     │  │ Integrity │  │                                 │
│                     │  │ Recovery  │  │                                 │
│                     │  └───────────┘  │                                 │
│                     └────────┬────────┘                                 │
│                              │                                          │
│                              ▼                                          │
│                     ┌─────────────────┐                                 │
│                     │    DATABASE     │                                 │
│                     │  ┌───────────┐  │                                 │
│                     │  │ Mahasiswa │  │  NIM, Nama, Alamat, Email,     │
│                     │  ├───────────┤  │  Telepon, Jurusan, IPK         │
│                     │  │ MataKuliah│  │                                 │
│                     │  ├───────────┤  │  DATA TERPUSAT                 │
│                     │  │ Nilai     │  │  TIDAK REDUNDAN                │
│                     │  └───────────┘  │                                 │
│                     └─────────────────┘                                 │
│                                                                         │
│  KEUNTUNGAN:                                                            │
│  ├── Single Source of Truth                                             │
│  ├── Controlled Redundancy                                              │
│  ├── Data Integrity Constraints                                         │
│  ├── ACID Transactions                                                  │
│  ├── Concurrent Access Control                                          │
│  └── Centralized Security                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Perbandingan File System vs DBMS

```markdown
## Perbandingan File System vs DBMS

| Aspek | File System | DBMS |
|-------|-------------|------|
| **Redundansi** | Tinggi, data duplikat | Minimal, controlled |
| **Konsistensi** | Sulit dijamin | Dijamin dengan constraints |
| **Integritas** | Tidak ada mekanisme | Foreign key, check, unique |
| **Keamanan** | Level file saja | Level tabel, kolom, row |
| **Akses Bersamaan** | No control | Locking, MVCC |
| **Recovery** | Manual backup | Automatic recovery |
| **Query** | Program khusus | SQL universal |
| **Kompleksitas** | Simple | Complex |
| **Biaya** | Rendah | Tinggi |
| **Cocok untuk** | File kecil, desktop | Enterprise, multi-user |
```

---

## 5. Model Data

### 5.1 Tingkat Abstraksi Data

```
TINGKAT ABSTRAKSI DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LEVEL 3: CONCEPTUAL/LOGICAL MODEL                                     │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  "Apa data yang disimpan dan bagaimana hubungannya"               │ │
│  │                                                                   │ │
│  │  Contoh: ERD, UML Class Diagram                                   │ │
│  │                                                                   │ │
│  │  ┌──────────────┐         ┌──────────────┐                       │ │
│  │  │  MAHASISWA   │         │  MATAKULIAH  │                       │ │
│  │  │  ──────────  │   N:M   │  ──────────  │                       │ │
│  │  │  nim         │◄───────►│  kode_mk     │                       │ │
│  │  │  nama        │  NILAI  │  nama_mk     │                       │ │
│  │  │  jurusan     │         │  sks         │                       │ │
│  │  └──────────────┘         └──────────────┘                       │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                              │                                          │
│                              ▼                                          │
│  LEVEL 2: LOGICAL/REPRESENTATION MODEL                                 │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  "Bagaimana data direpresentasikan dalam DBMS"                    │ │
│  │                                                                   │ │
│  │  Contoh: Relational tables, document collections                  │ │
│  │                                                                   │ │
│  │  MAHASISWA                    NILAI                               │ │
│  │  ┌────────┬──────────┬─────┐  ┌────────┬────────┬───────┐        │ │
│  │  │ nim    │ nama     │ jur │  │ nim    │ kode_mk│ grade │        │ │
│  │  ├────────┼──────────┼─────┤  ├────────┼────────┼───────┤        │ │
│  │  │ 001    │ Ahmad    │ TI  │  │ 001    │ IF101  │ A     │        │ │
│  │  │ 002    │ Budi     │ SI  │  │ 001    │ IF102  │ B     │        │ │
│  │  └────────┴──────────┴─────┘  │ 002    │ IF101  │ B     │        │ │
│  │                               └────────┴────────┴───────┘        │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                              │                                          │
│                              ▼                                          │
│  LEVEL 1: PHYSICAL/INTERNAL MODEL                                      │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  "Bagaimana data disimpan secara fisik"                           │ │
│  │                                                                   │ │
│  │  • File organization (heap, sequential, hash, B-tree)            │ │
│  │  • Index structures                                               │ │
│  │  • Block/page layout                                              │ │
│  │  • Compression                                                    │ │
│  │                                                                   │ │
│  │  ┌─────────────────────────────────────────────────────────────┐ │ │
│  │  │ 0x0000: [header][001|Ahmad|TI|3.75][002|Budi|SI|3.50]...    │ │ │
│  │  │ 0x1000: [B-tree index on nim]...                            │ │ │
│  │  └─────────────────────────────────────────────────────────────┘ │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Jenis-jenis Model Data

```markdown
## Model Data Berdasarkan Sejarah

### 1. Hierarchical Model (1960s - IBM IMS)
```
Structure: Tree (parent-child)
Pro: Fast for hierarchical data
Con: No many-to-many, rigid structure

            UNIVERSITAS
               /    \
         FAKULTAS   FAKULTAS
         /    \
    PRODI    PRODI
    /   \
  MHS   MHS
```

### 2. Network Model (1970s - CODASYL)
```
Structure: Graph (multiple parents allowed)
Pro: Supports many-to-many
Con: Complex navigation, hard to maintain

    MAHASISWA ──────► MATAKULIAH
         \          /
          ► NILAI ◄
```

### 3. Relational Model (1970s - E.F. Codd) ⭐ DOMINAN
```
Structure: Tables with rows and columns
Pro: Simple, flexible, SQL, math foundation
Con: Not ideal for hierarchical/graph data

MAHASISWA                 NILAI
┌─────┬───────┬─────┐    ┌─────┬───────┬───────┐
│ nim │ nama  │ jur │    │ nim │ kode  │ grade │
├─────┼───────┼─────┤    ├─────┼───────┼───────┤
│ 001 │ Ahmad │ TI  │    │ 001 │ IF101 │ A     │
│ 002 │ Budi  │ SI  │    │ 002 │ IF101 │ B     │
└─────┴───────┴─────┘    └─────┴───────┴───────┘
```

### 4. Object-Oriented Model (1990s)
```
Structure: Objects with methods
Pro: Complex data types, inheritance
Con: Complex, no standard query language

class Mahasiswa:
    nim: string
    nama: string
    def get_ipk(): float
```

### 5. Object-Relational Model
```
Structure: Relational + object features
Pro: Best of both worlds
Con: More complex than pure relational

CREATE TYPE alamat AS (
    jalan VARCHAR(100),
    kota VARCHAR(50),
    kode_pos VARCHAR(5)
);

CREATE TABLE mahasiswa (
    nim VARCHAR(10),
    nama VARCHAR(100),
    alamat_rumah alamat
);
```
```

### 5.3 Model Relasional (Detail)

```
MODEL RELASIONAL - TERMINOLOGI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RELATION (Tabel) = MAHASISWA                                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ATTRIBUTE (Kolom)                                              │   │
│  │       │          │           │          │                        │   │
│  │       ▼          ▼           ▼          ▼                        │   │
│  │  ┌─────────┬───────────┬──────────┬─────────┐                   │   │
│  │  │   nim   │   nama    │  jurusan │   gpa   │ ◄── HEADING       │   │
│  │  ├─────────┼───────────┼──────────┼─────────┤     (Skema)       │   │
│  │  │12345001 │Ahmad Fauzi│    TI    │  3.75   │ ◄── TUPLE (Row)   │   │
│  │  ├─────────┼───────────┼──────────┼─────────┤                   │   │
│  │  │12345002 │Siti Aminah│    SI    │  3.50   │ ◄── TUPLE         │   │
│  │  ├─────────┼───────────┼──────────┼─────────┤                   │   │
│  │  │12345003 │Budi Santoso│   TI    │  3.25   │ ◄── TUPLE         │   │
│  │  └─────────┴───────────┴──────────┴─────────┘                   │   │
│  │       │                                                          │   │
│  │       ▼                                                          │   │
│  │  DOMAIN: Set of atomic values                                    │   │
│  │  - nim: VARCHAR(10)                                              │   │
│  │  - nama: VARCHAR(100)                                            │   │
│  │  - jurusan: {TI, SI, MI, KA, ...}                               │   │
│  │  - gpa: DECIMAL(3,2) range 0.00-4.00                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TERMINOLOGI:                                                           │
│  ┌─────────────────┬───────────────────────────────────────────────┐   │
│  │ Relational Term │ File System Term │ Common Term                │   │
│  ├─────────────────┼──────────────────┼────────────────────────────┤   │
│  │ Relation        │ File             │ Table                      │   │
│  │ Tuple           │ Record           │ Row                        │   │
│  │ Attribute       │ Field            │ Column                     │   │
│  │ Domain          │ Data Type        │ Legal values               │   │
│  │ Cardinality     │ -                │ Number of rows             │   │
│  │ Degree          │ -                │ Number of columns          │   │
│  └─────────────────┴──────────────────┴────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Arsitektur Basis Data (Three-Schema)

### 6.1 ANSI/SPARC Three-Schema Architecture

```
ANSI/SPARC THREE-SCHEMA ARCHITECTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                    EXTERNAL LEVEL                                 │ │
│  │              (View Level - User Views)                            │ │
│  │                                                                   │ │
│  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐                 │ │
│  │  │   VIEW 1    │ │   VIEW 2    │ │   VIEW 3    │                 │ │
│  │  │ (Mahasiswa) │ │   (Dosen)   │ │   (Admin)   │                 │ │
│  │  │             │ │             │ │             │                 │ │
│  │  │ nim, nama,  │ │ jadwal,     │ │ semua data  │                 │ │
│  │  │ ipk         │ │ nilai_kelas │ │ + statistik │                 │ │
│  │  └─────────────┘ └─────────────┘ └─────────────┘                 │ │
│  │                                                                   │ │
│  │  Deskripsi: Pandangan data sesuai kebutuhan pengguna             │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                              │                                          │
│                     External/Conceptual Mapping                         │
│                              │                                          │
│                              ▼                                          │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                   CONCEPTUAL LEVEL                                │ │
│  │           (Logical Level - Community View)                        │ │
│  │                                                                   │ │
│  │  ┌─────────────────────────────────────────────────────────────┐ │ │
│  │  │                  CONCEPTUAL SCHEMA                          │ │ │
│  │  │                                                             │ │ │
│  │  │  Tables:                                                    │ │ │
│  │  │  - mahasiswa (nim, nama, alamat, jurusan, angkatan, gpa)   │ │ │
│  │  │  - matakuliah (kode, nama, sks, semester)                   │ │ │
│  │  │  - dosen (nip, nama, email, bidang)                        │ │ │
│  │  │  - nilai (nim, kode_mk, semester, grade)                    │ │ │
│  │  │  - jadwal (kode_mk, ruang, hari, jam_mulai, jam_selesai)   │ │ │
│  │  │                                                             │ │ │
│  │  │  Relationships:                                              │ │ │
│  │  │  - mahasiswa ─── nilai ─── matakuliah                       │ │ │
│  │  │  - dosen ─── mengajar ─── matakuliah                        │ │ │
│  │  │                                                             │ │ │
│  │  │  Constraints:                                                │ │ │
│  │  │  - nim is PRIMARY KEY of mahasiswa                          │ │ │
│  │  │  - nilai.nim REFERENCES mahasiswa.nim                       │ │ │
│  │  │  - gpa BETWEEN 0.00 AND 4.00                                │ │ │
│  │  │                                                             │ │ │
│  │  └─────────────────────────────────────────────────────────────┘ │ │
│  │                                                                   │ │
│  │  Deskripsi: Struktur logis keseluruhan database                  │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                              │                                          │
│                     Conceptual/Internal Mapping                         │
│                              │                                          │
│                              ▼                                          │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                    INTERNAL LEVEL                                 │ │
│  │            (Physical Level - Storage View)                        │ │
│  │                                                                   │ │
│  │  ┌─────────────────────────────────────────────────────────────┐ │ │
│  │  │                   INTERNAL SCHEMA                           │ │ │
│  │  │                                                             │ │ │
│  │  │  Storage:                                                   │ │ │
│  │  │  - mahasiswa: heap file, 8KB pages                          │ │ │
│  │  │  - Index: B+ tree on nim (clustered)                        │ │ │
│  │  │  - Index: Hash on jurusan (secondary)                       │ │ │
│  │  │                                                             │ │ │
│  │  │  Files:                                                     │ │ │
│  │  │  - /var/lib/mysql/akademik/mahasiswa.ibd                   │ │ │
│  │  │  - /var/lib/mysql/akademik/nilai.ibd                       │ │ │
│  │  │                                                             │ │ │
│  │  │  Record Format:                                              │ │ │
│  │  │  - Fixed length: 200 bytes per row                          │ │ │
│  │  │  - Compression: LZ4                                         │ │ │
│  │  │                                                             │ │ │
│  │  └─────────────────────────────────────────────────────────────┘ │ │
│  │                                                                   │ │
│  │  Deskripsi: Cara data disimpan secara fisik                      │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Data Independence

```markdown
## Data Independence

### Logical Data Independence
Kemampuan mengubah conceptual schema tanpa mengubah external schema (view).

```
Contoh:
- Menambah kolom baru ke tabel → View yang tidak pakai kolom itu tetap bekerja
- Memecah tabel menjadi dua → View dapat dibuat untuk menggabungkan kembali

SEBELUM:
mahasiswa(nim, nama, alamat, telepon, email, jurusan)

SESUDAH:
mahasiswa(nim, nama, jurusan)
kontak(nim, alamat, telepon, email)

VIEW (tidak berubah bagi user):
CREATE VIEW v_mahasiswa_lengkap AS
SELECT m.nim, m.nama, k.alamat, k.telepon, k.email, m.jurusan
FROM mahasiswa m JOIN kontak k ON m.nim = k.nim;
```

### Physical Data Independence
Kemampuan mengubah internal schema tanpa mengubah conceptual schema.

```
Contoh:
- Mengubah metode penyimpanan (heap → B-tree)
- Menambah index baru
- Mengubah lokasi file
- Mengubah block size
- Migrasi ke storage baru

SEBELUM:
mahasiswa stored as HEAP file

SESUDAH:
mahasiswa stored as B-TREE clustered by nim
+ Secondary index on jurusan

→ SQL tetap sama: SELECT * FROM mahasiswa WHERE nim = '123';
→ Aplikasi tidak perlu diubah
```

### Pentingnya Data Independence

| Jenis | Memisahkan | Manfaat |
|-------|------------|---------|
| Logical | External ↔ Conceptual | Aplikasi terisolasi dari perubahan struktur |
| Physical | Conceptual ↔ Internal | Struktur logis terisolasi dari perubahan storage |
```

---

## 7. Bahasa dalam DBMS

### 7.1 Jenis-jenis Bahasa

```markdown
## Bahasa dalam DBMS

### DDL (Data Definition Language)
Untuk mendefinisikan struktur database

```sql
-- CREATE: Membuat objek baru
CREATE DATABASE akademik;
CREATE TABLE mahasiswa (
    nim VARCHAR(10) PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    jurusan VARCHAR(50),
    gpa DECIMAL(3,2) DEFAULT 0.00
);

-- ALTER: Mengubah struktur
ALTER TABLE mahasiswa ADD COLUMN email VARCHAR(100);
ALTER TABLE mahasiswa MODIFY COLUMN nama VARCHAR(150);
ALTER TABLE mahasiswa DROP COLUMN email;

-- DROP: Menghapus objek
DROP TABLE mahasiswa;
DROP DATABASE akademik;

-- TRUNCATE: Menghapus semua data (lebih cepat dari DELETE)
TRUNCATE TABLE mahasiswa;
```

### DML (Data Manipulation Language)
Untuk memanipulasi data

```sql
-- INSERT: Menyisipkan data
INSERT INTO mahasiswa (nim, nama, jurusan, gpa)
VALUES ('12345001', 'Ahmad Fauzi', 'Teknik Informatika', 3.75);

INSERT INTO mahasiswa VALUES
('12345002', 'Siti Aminah', 'Sistem Informasi', 3.50),
('12345003', 'Budi Santoso', 'Teknik Informatika', 3.25);

-- UPDATE: Mengubah data
UPDATE mahasiswa SET gpa = 3.80 WHERE nim = '12345001';
UPDATE mahasiswa SET jurusan = 'TI' WHERE jurusan = 'Teknik Informatika';

-- DELETE: Menghapus data
DELETE FROM mahasiswa WHERE nim = '12345003';
DELETE FROM mahasiswa WHERE gpa < 2.00;

-- SELECT: Mengambil data
SELECT * FROM mahasiswa;
SELECT nim, nama FROM mahasiswa WHERE gpa > 3.5 ORDER BY gpa DESC;
```

### DCL (Data Control Language)
Untuk mengontrol akses

```sql
-- GRANT: Memberikan hak akses
GRANT SELECT ON akademik.mahasiswa TO 'user1'@'localhost';
GRANT INSERT, UPDATE ON akademik.* TO 'staff'@'%';
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost';

-- REVOKE: Mencabut hak akses
REVOKE DELETE ON akademik.mahasiswa FROM 'user1'@'localhost';
REVOKE ALL PRIVILEGES ON *.* FROM 'staff'@'%';
```

### TCL (Transaction Control Language)
Untuk mengontrol transaksi

```sql
-- BEGIN/START: Memulai transaksi
START TRANSACTION;
-- atau
BEGIN;

-- COMMIT: Menyimpan perubahan
INSERT INTO mahasiswa VALUES ('12345004', 'Diana', 'TI', 3.60);
UPDATE mahasiswa SET gpa = gpa + 0.1 WHERE nim = '12345004';
COMMIT;

-- ROLLBACK: Membatalkan perubahan
START TRANSACTION;
DELETE FROM mahasiswa WHERE gpa < 2.00;
-- Oops, salah!
ROLLBACK;

-- SAVEPOINT: Checkpoint dalam transaksi
START TRANSACTION;
INSERT INTO mahasiswa VALUES ('001', 'A', 'TI', 3.0);
SAVEPOINT sp1;
INSERT INTO mahasiswa VALUES ('002', 'B', 'SI', 3.5);
ROLLBACK TO sp1;  -- Rollback hanya insert kedua
COMMIT;
```
```

---

## 8. Latihan

### Soal 1: Pemahaman Konsep
Jelaskan perbedaan antara:
a) Data dan Informasi
b) File System dan DBMS
c) DDL dan DML

### Soal 2: Analisis Kasus
Sebuah rumah sakit ingin membangun sistem informasi pasien. Identifikasi:
a) Data apa saja yang perlu disimpan (minimal 5 entitas)?
b) Siapa saja pengguna sistem dan apa kebutuhannya?
c) Fungsi DBMS apa yang paling penting untuk rumah sakit? Jelaskan!

### Soal 3: Three-Schema
Gambarkan three-schema architecture untuk sistem perpustakaan dengan:
- External: View untuk Anggota, Petugas, dan Manajer
- Conceptual: Minimal 4 tabel dengan relasi
- Internal: Jelaskan index apa yang diperlukan

### Soal 4: SQL Dasar
Tuliskan perintah SQL untuk:
a) Membuat tabel BUKU dengan kolom: isbn, judul, pengarang, tahun, stok
b) Menyisipkan 3 data buku
c) Menampilkan semua buku yang terbit setelah tahun 2020
d) Mengupdate stok buku dengan isbn tertentu
e) Menghapus buku dengan stok = 0

---

## 9. Ringkasan

```
RINGKASAN PENGANTAR BASIS DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KEY CONCEPTS:                                                          │
│                                                                         │
│  1. BASIS DATA = Kumpulan data terorganisir yang saling terhubung      │
│                                                                         │
│  2. DBMS = Software pengelola database dengan 6 fungsi:                │
│     ├── Data Definition (DDL)                                          │
│     ├── Data Manipulation (DML)                                        │
│     ├── Data Security                                                  │
│     ├── Data Integrity                                                 │
│     ├── Concurrency Control                                            │
│     └── Backup & Recovery                                              │
│                                                                         │
│  3. MODEL DATA:                                                         │
│     ├── Hierarchical (tree)                                            │
│     ├── Network (graph)                                                │
│     ├── Relational (table) ← DOMINAN                                   │
│     ├── Object-Oriented                                                │
│     └── NoSQL (document, key-value, column, graph)                     │
│                                                                         │
│  4. THREE-SCHEMA ARCHITECTURE:                                          │
│     ├── External Level (User Views)                                    │
│     ├── Conceptual Level (Logical Structure)                           │
│     └── Internal Level (Physical Storage)                              │
│                                                                         │
│  5. DATA INDEPENDENCE:                                                  │
│     ├── Logical: Ubah conceptual tanpa ubah external                   │
│     └── Physical: Ubah internal tanpa ubah conceptual                  │
│                                                                         │
│  6. BAHASA DBMS:                                                        │
│     ├── DDL: CREATE, ALTER, DROP                                       │
│     ├── DML: SELECT, INSERT, UPDATE, DELETE                            │
│     ├── DCL: GRANT, REVOKE                                             │
│     └── TCL: BEGIN, COMMIT, ROLLBACK                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Elmasri, R., & Navathe, S. B. (2015). *Fundamentals of Database Systems* (7th ed.). Pearson.
2. Silberschatz, A., Korth, H. F., & Sudarshan, S. (2019). *Database System Concepts* (7th ed.). McGraw-Hill.
3. Connolly, T., & Begg, C. (2014). *Database Systems: A Practical Approach to Design, Implementation, and Management* (6th ed.). Pearson.
4. Date, C. J. (2003). *An Introduction to Database Systems* (8th ed.). Addison-Wesley.
5. Codd, E. F. (1970). "A Relational Model of Data for Large Shared Data Banks". *Communications of the ACM*.

---

**Rujukan Internal:**
- [Sumber: data/raw/dosen/semester-3/basis-data/01-pengantar-basis-data.md]
