# Pengantar Database
**Persona:** Dr. Ir. Bambang Susanto, M.T.
**Mata Kuliah:** Pengantar Sistem dan Teknologi Informasi
**Kode:** 01119
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** database, basis data, DBMS, SQL, relational, tabel, query, MySQL, PostgreSQL

---

## 1. Pendahuluan

```
PENGANTAR DATABASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Database (Basis Data) adalah kumpulan data yang terorganisir dan     │
│  disimpan secara sistematis sehingga dapat diakses, dikelola, dan     │
│  diperbarui dengan mudah.                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA DATABASE PENTING?                                             │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ✓ Data Integrity    - Data konsisten dan akurat                │   │
│  │ ✓ Data Security     - Kontrol akses dan enkripsi               │   │
│  │ ✓ Data Sharing      - Banyak user dapat akses bersamaan        │   │
│  │ ✓ Reduced Redundancy - Mengurangi duplikasi data               │   │
│  │ ✓ Easy Retrieval    - Query cepat dan efisien                  │   │
│  │ ✓ Backup & Recovery - Proteksi dari kehilangan data            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PENGGUNAAN DATABASE:                                           │
│  • E-commerce: Produk, order, customer                                │
│  • Perbankan: Nasabah, transaksi, rekening                            │
│  • Sosial media: User, post, comments, likes                          │
│  • Rumah sakit: Pasien, rekam medis, jadwal dokter                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. DBMS (Database Management System)

### 2.1 Pengertian DBMS

```
DBMS - DATABASE MANAGEMENT SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DBMS adalah software yang mengelola database, menyediakan interface  │
│  antara user/aplikasi dengan data yang tersimpan.                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ARSITEKTUR DBMS:                                                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                      USER / APPLICATION                         │   │
│  │              (Web App, Mobile App, Admin Tool)                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                           DBMS                                  │   │
│  │  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐   │   │
│  │  │  Query Engine  │  │  Transaction   │  │    Security    │   │   │
│  │  │  (SQL Parser)  │  │   Manager      │  │    Manager     │   │   │
│  │  └────────────────┘  └────────────────┘  └────────────────┘   │   │
│  │  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐   │   │
│  │  │ Storage Engine │  │  Buffer/Cache  │  │  Backup/       │   │   │
│  │  │                │  │   Manager      │  │  Recovery      │   │   │
│  │  └────────────────┘  └────────────────┘  └────────────────┘   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                              │                                          │
│                              ▼                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                        DATABASE                                 │   │
│  │                   (File di Storage)                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Jenis-Jenis DBMS

| Jenis | Deskripsi | Contoh |
|-------|-----------|--------|
| **Relational (RDBMS)** | Data dalam tabel dengan relasi | MySQL, PostgreSQL, Oracle |
| **NoSQL Document** | Data dalam dokumen (JSON) | MongoDB, CouchDB |
| **NoSQL Key-Value** | Pasangan key-value sederhana | Redis, DynamoDB |
| **NoSQL Column** | Data dalam kolom | Cassandra, HBase |
| **NoSQL Graph** | Data sebagai node dan edges | Neo4j, Amazon Neptune |
| **Time Series** | Data berbasis waktu | InfluxDB, TimescaleDB |

---

## 3. Model Data Relasional

### 3.1 Konsep Dasar

```
MODEL DATA RELASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Model relasional menyimpan data dalam TABEL (relasi) dengan          │
│  baris (record/tuple) dan kolom (attribute/field).                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH TABEL 'mahasiswa':                                             │
│                                                                         │
│  ┌─────────┬───────────────┬─────────────┬──────────┬──────────────┐  │
│  │   nim   │     nama      │   jurusan   │ semester │    email     │  │
│  │  (PK)   │               │             │          │              │  │
│  ├─────────┼───────────────┼─────────────┼──────────┼──────────────┤  │
│  │ 2401001 │ Ahmad Rizki   │ Informatika │    3     │ ahmad@..     │  │
│  │ 2401002 │ Budi Santoso  │ Sains Data  │    3     │ budi@..      │  │
│  │ 2401003 │ Citra Dewi    │ Informatika │    1     │ citra@..     │  │
│  └─────────┴───────────────┴─────────────┴──────────┴──────────────┘  │
│                                                                         │
│  TERMINOLOGI:                                                          │
│  • Tabel/Relasi = Kumpulan data dengan struktur sama                  │
│  • Record/Tuple/Row = Satu baris data                                 │
│  • Field/Attribute/Column = Satu kolom data                           │
│  • Primary Key (PK) = Identifier unik untuk setiap record            │
│  • Foreign Key (FK) = Referensi ke PK tabel lain                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Tipe Data SQL

| Kategori | Tipe Data | Contoh |
|----------|-----------|--------|
| **Numeric** | INT, BIGINT, DECIMAL, FLOAT | Umur, harga, saldo |
| **String** | VARCHAR, CHAR, TEXT | Nama, alamat, deskripsi |
| **Date/Time** | DATE, TIME, DATETIME, TIMESTAMP | Tanggal lahir, waktu login |
| **Boolean** | BOOLEAN, TINYINT(1) | Status aktif (true/false) |
| **Binary** | BLOB, BINARY | File, gambar |

---

## 4. Relasi Antar Tabel

### 4.1 Jenis Relasi

```
JENIS RELASI DATABASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ONE-TO-ONE (1:1)                                                   │
│     ┌────────────┐         ┌────────────┐                              │
│     │  mahasiswa │─────────│   ktp      │                              │
│     └────────────┘   1:1   └────────────┘                              │
│     Satu mahasiswa memiliki satu KTP                                   │
│                                                                         │
│  2. ONE-TO-MANY (1:N)                                                  │
│     ┌────────────┐         ┌────────────┐                              │
│     │  jurusan   │─────────│ mahasiswa  │                              │
│     └────────────┘   1:N   └────────────┘                              │
│     Satu jurusan memiliki banyak mahasiswa                             │
│                                                                         │
│  3. MANY-TO-MANY (M:N)                                                 │
│     ┌────────────┐         ┌────────────┐                              │
│     │ mahasiswa  │─────────│   matkul   │                              │
│     └────────────┘   M:N   └────────────┘                              │
│     Satu mahasiswa mengambil banyak matkul                             │
│     Satu matkul diambil banyak mahasiswa                               │
│                                                                         │
│     → Butuh tabel perantara (junction/pivot table)                     │
│                                                                         │
│     ┌────────────┐     ┌────────────┐     ┌────────────┐              │
│     │ mahasiswa  │─────│  krs_mhs   │─────│   matkul   │              │
│     └────────────┘ 1:N └────────────┘ N:1 └────────────┘              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Relasi dengan FK

| Tabel | Primary Key | Foreign Key |
|-------|-------------|-------------|
| **jurusan** | id_jurusan | - |
| **mahasiswa** | nim | id_jurusan (→ jurusan) |
| **matkul** | kode_mk | - |
| **krs** | id_krs | nim (→ mahasiswa), kode_mk (→ matkul) |

---

## 5. Pengenalan SQL

### 5.1 Kategori Perintah SQL

```
KATEGORI PERINTAH SQL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DDL (Data Definition Language)                                     │
│     ├── CREATE  - Membuat objek database (table, index)               │
│     ├── ALTER   - Mengubah struktur objek                             │
│     ├── DROP    - Menghapus objek                                     │
│     └── TRUNCATE - Mengosongkan isi tabel                             │
│                                                                         │
│  2. DML (Data Manipulation Language)                                   │
│     ├── SELECT  - Membaca/mengambil data                              │
│     ├── INSERT  - Menambah data baru                                  │
│     ├── UPDATE  - Mengubah data yang ada                              │
│     └── DELETE  - Menghapus data                                      │
│                                                                         │
│  3. DCL (Data Control Language)                                        │
│     ├── GRANT   - Memberikan hak akses                                │
│     └── REVOKE  - Mencabut hak akses                                  │
│                                                                         │
│  4. TCL (Transaction Control Language)                                 │
│     ├── COMMIT  - Menyimpan perubahan                                 │
│     ├── ROLLBACK - Membatalkan perubahan                              │
│     └── SAVEPOINT - Titik checkpoint dalam transaksi                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Contoh Perintah SQL Dasar

```sql
-- DDL: Membuat tabel
CREATE TABLE mahasiswa (
    nim VARCHAR(10) PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    jurusan VARCHAR(50),
    semester INT,
    email VARCHAR(100) UNIQUE
);

-- DML: Menambah data
INSERT INTO mahasiswa (nim, nama, jurusan, semester, email)
VALUES ('2401001', 'Ahmad Rizki', 'Informatika', 3, 'ahmad@univ.ac.id');

-- DML: Membaca data
SELECT nim, nama, jurusan 
FROM mahasiswa 
WHERE semester = 3;

-- DML: Mengubah data
UPDATE mahasiswa 
SET semester = 4 
WHERE nim = '2401001';

-- DML: Menghapus data
DELETE FROM mahasiswa 
WHERE nim = '2401001';
```

### 5.3 SELECT dengan Klausa

| Klausa | Fungsi | Contoh |
|--------|--------|--------|
| **WHERE** | Filter data | `WHERE semester > 2` |
| **ORDER BY** | Urutkan hasil | `ORDER BY nama ASC` |
| **GROUP BY** | Kelompokkan data | `GROUP BY jurusan` |
| **HAVING** | Filter hasil GROUP BY | `HAVING COUNT(*) > 5` |
| **LIMIT** | Batasi jumlah hasil | `LIMIT 10` |
| **JOIN** | Gabungkan tabel | `JOIN jurusan ON ...` |

---

## 6. DBMS Populer

### 6.1 Perbandingan RDBMS

| DBMS | Lisensi | Kelebihan | Use Case |
|------|---------|-----------|----------|
| **MySQL** | Open Source | Populer, mudah, cepat | Web app, LAMP stack |
| **PostgreSQL** | Open Source | Fitur lengkap, compliance | Enterprise, GIS |
| **SQLite** | Public Domain | Embedded, ringan | Mobile, IOT, testing |
| **Oracle** | Proprietary | Enterprise-grade, scalable | Large enterprise |
| **SQL Server** | Proprietary | Integrasi Microsoft | .NET ecosystem |
| **MariaDB** | Open Source | Fork MySQL, lebih cepat | Alternative MySQL |

### 6.2 NoSQL Database

| DBMS | Jenis | Kelebihan | Use Case |
|------|-------|-----------|----------|
| **MongoDB** | Document | Fleksibel, scalable | Catalog, content mgmt |
| **Redis** | Key-Value | Sangat cepat, in-memory | Caching, session |
| **Cassandra** | Column | High availability | Time series, IoT |
| **Neo4j** | Graph | Relasi kompleks | Social network, fraud |

---

## 7. Database Design Basics

### 7.1 Normalisasi

```
NORMALISASI DATABASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Normalisasi adalah proses mengorganisasi data untuk mengurangi       │
│  redundansi dan meningkatkan integritas data.                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1NF (First Normal Form):                                              │
│  • Tidak ada repeating groups                                         │
│  • Setiap cell berisi satu nilai                                      │
│                                                                         │
│  2NF (Second Normal Form):                                             │
│  • Sudah 1NF                                                          │
│  • Semua atribut non-key bergantung pada seluruh primary key          │
│                                                                         │
│  3NF (Third Normal Form):                                              │
│  • Sudah 2NF                                                          │
│  • Tidak ada transitive dependency                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                               │
│                                                                         │
│  TIDAK NORMAL:                                                         │
│  | order_id | customer | customer_city | product | qty |               │
│  | 1        | Andi     | Jakarta       | Laptop  | 1   |               │
│  | 1        | Andi     | Jakarta       | Mouse   | 2   |               │
│                                                                         │
│  SETELAH NORMALISASI:                                                  │
│  customers: id, name, city                                             │
│  products: id, name, price                                             │
│  orders: id, customer_id, date                                         │
│  order_items: order_id, product_id, qty                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Rangkuman

```
RINGKASAN PENGANTAR DATABASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DEFINISI                                                           │
│     • Database: Kumpulan data terorganisir                            │
│     • DBMS: Software pengelola database                               │
│                                                                         │
│  2. JENIS DBMS                                                         │
│     • RDBMS: MySQL, PostgreSQL, Oracle                                │
│     • NoSQL: MongoDB, Redis, Cassandra                                │
│                                                                         │
│  3. MODEL RELASIONAL                                                   │
│     • Data dalam tabel (baris dan kolom)                              │
│     • Primary Key, Foreign Key                                        │
│     • Relasi: 1:1, 1:N, M:N                                           │
│                                                                         │
│  4. SQL                                                                │
│     • DDL: CREATE, ALTER, DROP                                        │
│     • DML: SELECT, INSERT, UPDATE, DELETE                             │
│     • DCL: GRANT, REVOKE                                              │
│                                                                         │
│  5. NORMALISASI                                                        │
│     • 1NF, 2NF, 3NF                                                   │
│     • Mengurangi redundansi                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Teori

```
SOAL:

1. Jelaskan perbedaan antara database, DBMS, dan SQL!

2. Apa perbedaan antara Primary Key dan Foreign Key?
   Berikan contoh penggunaannya.

3. Kapan menggunakan RDBMS dan kapan menggunakan NoSQL?
   Berikan contoh kasus untuk masing-masing.
```

### Latihan 2: SQL

```sql
-- Buatlah query SQL untuk:

-- 1. Membuat tabel "products" dengan field:
--    id (INT, PK), name (VARCHAR), price (DECIMAL), 
--    stock (INT), category_id (INT, FK)

-- 2. Menampilkan semua produk dengan harga > 100000

-- 3. Menampilkan jumlah produk per kategori

-- 4. Mengupdate stock produk dengan id = 5 menjadi 100

-- 5. Menghapus produk dengan stock = 0
```

---

## 10. Referensi

1. Elmasri & Navathe. *Fundamentals of Database Systems*. Pearson.
2. Silberschatz, Korth. *Database System Concepts*. McGraw-Hill.
3. MySQL Documentation: https://dev.mysql.com/doc/
4. PostgreSQL Documentation: https://www.postgresql.org/docs/

---

## 11. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Keamanan Informasi Dasar**
- Prinsip keamanan (CIA Triad)
- Ancaman dan serangan cyber
- Metode proteksi dasar
