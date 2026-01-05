# SQL DDL (Data Definition Language)
**Persona:** Dr. Maya Pradipta, S.Kom., M.T.
**Mata Kuliah:** Analisis dan Desain Basis Data
**SKS:**3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Fundamental
**Keywords:** SQL, DDL, CREATE, ALTER, DROP, constraints, primary key, foreign key, tipe data, database schema

---

## 1. Pengantar SQL DDL

### 1.1 Apa itu SQL?

SQL (Structured Query Language) adalah bahasa standar untuk mengelola dan memanipulasi basis data relasional. SQL terdiri dari beberapa sub-bahasa berdasarkan fungsinya.

```
PEMBAGIAN SQL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                              SQL                                        │
│   ┌─────────────────────────────────────────────────────────────────┐  │
│   │                                                                 │  │
│   │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌───────┐ │  │
│   │  │   DDL   │  │   DML   │  │   DCL   │  │   TCL   │  │  DQL  │ │  │
│   │  │         │  │         │  │         │  │         │  │       │ │  │
│   │  │ CREATE  │  │ SELECT  │  │ GRANT   │  │ COMMIT  │  │SELECT │ │  │
│   │  │ ALTER   │  │ INSERT  │  │ REVOKE  │  │ROLLBACK │  │(query)│ │  │
│   │  │ DROP    │  │ UPDATE  │  │         │  │SAVEPOINT│  │       │ │  │
│   │  │ TRUNCATE│  │ DELETE  │  │         │  │         │  │       │ │  │
│   │  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └───────┘ │  │
│   │                                                                 │  │
│   │  DDL = Data Definition Language (Struktur)                     │  │
│   │  DML = Data Manipulation Language (Data)                       │  │
│   │  DCL = Data Control Language (Hak Akses)                       │  │
│   │  TCL = Transaction Control Language (Transaksi)                │  │
│   │  DQL = Data Query Language (Query)                             │  │
│   │                                                                 │  │
│   └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Fungsi DDL

```
FUNGSI DDL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DDL (Data Definition Language) digunakan untuk:                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  1. MENDEFINISIKAN STRUKTUR DATABASE                              │ │
│  │     • Membuat database dan tabel                                  │ │
│  │     • Menentukan kolom dan tipe data                              │ │
│  │     • Menetapkan constraints                                      │ │
│  │                                                                   │ │
│  │  2. MEMODIFIKASI STRUKTUR                                         │ │
│  │     • Menambah/menghapus kolom                                    │ │
│  │     • Mengubah tipe data                                          │ │
│  │     • Menambah/menghapus constraints                              │ │
│  │                                                                   │ │
│  │  3. MENGHAPUS OBJEK DATABASE                                      │ │
│  │     • Menghapus tabel, index, view                                │ │
│  │     • Menghapus database                                          │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  PERINTAH UTAMA DDL:                                                   │
│  • CREATE  - Membuat objek baru                                        │
│  • ALTER   - Mengubah struktur objek                                   │
│  • DROP    - Menghapus objek                                           │
│  • TRUNCATE - Mengosongkan data tabel                                  │
│  • RENAME  - Mengubah nama objek                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Tipe Data SQL

### 2.1 Tipe Data Numerik

```sql
-- TIPE DATA NUMERIK

-- Integer (Bilangan Bulat)
TINYINT      -- -128 sampai 127 (1 byte)
SMALLINT     -- -32,768 sampai 32,767 (2 bytes)
MEDIUMINT    -- -8,388,608 sampai 8,388,607 (3 bytes)
INT/INTEGER  -- -2,147,483,648 sampai 2,147,483,647 (4 bytes)
BIGINT       -- -9 quintillion sampai 9 quintillion (8 bytes)

-- Unsigned Integer (tanpa negatif)
INT UNSIGNED -- 0 sampai 4,294,967,295

-- Desimal/Pecahan
DECIMAL(p,s) -- Presisi tinggi, p=total digit, s=digit desimal
NUMERIC(p,s) -- Sama dengan DECIMAL
FLOAT        -- Presisi tunggal (4 bytes)
DOUBLE       -- Presisi ganda (8 bytes)
REAL         -- Sama dengan DOUBLE

-- Contoh Penggunaan
CREATE TABLE produk (
    id INT AUTO_INCREMENT PRIMARY KEY,
    stok SMALLINT UNSIGNED DEFAULT 0,
    harga DECIMAL(12,2) NOT NULL,      -- Rp 9,999,999,999.99
    berat FLOAT,
    rating DECIMAL(3,2)                 -- 0.00 - 9.99
);
```

### 2.2 Tipe Data String

```sql
-- TIPE DATA STRING/KARAKTER

-- Fixed-length String
CHAR(n)      -- Panjang tetap n karakter (max 255)
             -- Padded dengan spasi jika kurang

-- Variable-length String
VARCHAR(n)   -- Panjang variabel max n karakter (max 65,535)
             -- Lebih hemat storage

-- Text (untuk teks panjang)
TINYTEXT     -- Max 255 bytes
TEXT         -- Max 65,535 bytes (~64 KB)
MEDIUMTEXT   -- Max 16,777,215 bytes (~16 MB)
LONGTEXT     -- Max 4,294,967,295 bytes (~4 GB)

-- Binary
BINARY(n)    -- Fixed-length binary
VARBINARY(n) -- Variable-length binary
BLOB         -- Binary Large Object

-- Contoh Penggunaan
CREATE TABLE mahasiswa (
    nim CHAR(10) PRIMARY KEY,          -- Selalu 10 karakter
    nama VARCHAR(100) NOT NULL,        -- Variabel max 100
    email VARCHAR(255) UNIQUE,
    alamat TEXT,
    foto BLOB
);
```

### 2.3 Tipe Data Tanggal dan Waktu

```sql
-- TIPE DATA DATE/TIME

DATE         -- 'YYYY-MM-DD' (range: 1000-01-01 to 9999-12-31)
TIME         -- 'HH:MM:SS' atau 'HHH:MM:SS'
DATETIME     -- 'YYYY-MM-DD HH:MM:SS'
TIMESTAMP    -- 'YYYY-MM-DD HH:MM:SS' (1970-2038, auto-update)
YEAR         -- 'YYYY' (1901-2155)

-- Contoh Penggunaan
CREATE TABLE transaksi (
    id INT PRIMARY KEY,
    tanggal_order DATE NOT NULL,
    waktu_order TIME,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP 
               ON UPDATE CURRENT_TIMESTAMP,
    tahun_fiscal YEAR
);

-- Fungsi Tanggal Umum
SELECT NOW();                    -- Current datetime
SELECT CURDATE();                -- Current date
SELECT CURTIME();                -- Current time
SELECT DATE_ADD(NOW(), INTERVAL 7 DAY);   -- Tambah 7 hari
SELECT DATEDIFF('2024-12-31', '2024-01-01'); -- Selisih hari
```

### 2.4 Tipe Data Lainnya

```sql
-- TIPE DATA ENUM DAN SET

-- ENUM: Pilihan tunggal dari daftar
CREATE TABLE karyawan (
    id INT PRIMARY KEY,
    nama VARCHAR(100),
    status ENUM('Aktif', 'Cuti', 'Resign') DEFAULT 'Aktif',
    jenis_kelamin ENUM('L', 'P') NOT NULL
);

-- SET: Pilihan multiple dari daftar
CREATE TABLE profil (
    id INT PRIMARY KEY,
    username VARCHAR(50),
    hobi SET('Membaca', 'Olahraga', 'Musik', 'Gaming', 'Traveling')
);

INSERT INTO profil VALUES (1, 'john', 'Membaca,Gaming,Musik');

-- BOOLEAN (disimpan sebagai TINYINT 0/1)
CREATE TABLE artikel (
    id INT PRIMARY KEY,
    judul VARCHAR(200),
    is_published BOOLEAN DEFAULT FALSE,
    is_featured BOOL DEFAULT 0
);

-- JSON (MySQL 5.7+, PostgreSQL)
CREATE TABLE config (
    id INT PRIMARY KEY,
    settings JSON
);

INSERT INTO config VALUES (1, '{"theme": "dark", "lang": "id"}');
SELECT settings->'$.theme' FROM config;  -- Akses JSON
```

---

## 3. CREATE - Membuat Objek

### 3.1 CREATE DATABASE

```sql
-- MEMBUAT DATABASE

-- Syntax dasar
CREATE DATABASE nama_database;

-- Dengan opsi character set
CREATE DATABASE akademik
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

-- Cek jika belum ada
CREATE DATABASE IF NOT EXISTS akademik;

-- Menampilkan database
SHOW DATABASES;

-- Menggunakan database
USE akademik;

-- Menampilkan database aktif
SELECT DATABASE();
```

### 3.2 CREATE TABLE

```sql
-- MEMBUAT TABEL

-- Syntax dasar
CREATE TABLE nama_tabel (
    kolom1 tipe_data [constraints],
    kolom2 tipe_data [constraints],
    ...
    [table_constraints]
);

-- Contoh: Tabel Mahasiswa
CREATE TABLE mahasiswa (
    nim VARCHAR(10) PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    tanggal_lahir DATE,
    jenis_kelamin ENUM('L', 'P'),
    alamat TEXT,
    ipk DECIMAL(3,2) DEFAULT 0.00,
    angkatan YEAR NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Contoh: Tabel dengan Foreign Key
CREATE TABLE mata_kuliah (
    kode_mk VARCHAR(10) PRIMARY KEY,
    nama_mk VARCHAR(100) NOT NULL,
    sks TINYINT NOT NULL CHECK (sks BETWEEN 1 AND 6),
    semester TINYINT,
    deskripsi TEXT
);

CREATE TABLE nilai (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nim VARCHAR(10) NOT NULL,
    kode_mk VARCHAR(10) NOT NULL,
    semester VARCHAR(10) NOT NULL,
    nilai_angka DECIMAL(5,2),
    nilai_huruf CHAR(2),
    
    -- Foreign Key Constraints
    FOREIGN KEY (nim) REFERENCES mahasiswa(nim)
        ON DELETE CASCADE
        ON UPDATE CASCADE,
    FOREIGN KEY (kode_mk) REFERENCES mata_kuliah(kode_mk)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    
    -- Composite Unique
    UNIQUE KEY unique_nilai (nim, kode_mk, semester)
);
```

### 3.3 CREATE TABLE dengan Engine dan Options

```sql
-- OPSI TABEL (MySQL)

CREATE TABLE log_aktivitas (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    aktivitas VARCHAR(255),
    ip_address VARCHAR(45),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
ENGINE = InnoDB                    -- Storage engine
DEFAULT CHARSET = utf8mb4          -- Character set
COLLATE = utf8mb4_unicode_ci       -- Collation
AUTO_INCREMENT = 1000              -- Mulai dari 1000
COMMENT = 'Tabel log aktivitas pengguna';

-- Storage Engines:
-- InnoDB   : Mendukung transaksi, FK, row-level locking (DEFAULT)
-- MyISAM   : Lebih cepat untuk read-heavy, tidak support FK
-- MEMORY   : Data di RAM, sangat cepat, hilang saat restart
```

### 3.4 CREATE TABLE AS SELECT (CTAS)

```sql
-- MEMBUAT TABEL DARI QUERY

-- Copy struktur dan data
CREATE TABLE mahasiswa_backup AS
SELECT * FROM mahasiswa;

-- Copy hanya struktur (tanpa data)
CREATE TABLE mahasiswa_template AS
SELECT * FROM mahasiswa WHERE 1=0;

-- Copy dengan filter
CREATE TABLE mahasiswa_aktif AS
SELECT nim, nama, email, angkatan
FROM mahasiswa
WHERE angkatan >= 2020;

-- Copy dengan kalkulasi
CREATE TABLE ringkasan_nilai AS
SELECT 
    nim,
    COUNT(*) as total_mk,
    AVG(nilai_angka) as rata_rata
FROM nilai
GROUP BY nim;
```

---

## 4. Constraints (Batasan)

### 4.1 Jenis-Jenis Constraints

```
JENIS CONSTRAINTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONSTRAINT = Aturan yang membatasi data yang masuk ke tabel           │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  1. PRIMARY KEY                                                   │ │
│  │     • Identifikasi unik setiap baris                              │ │
│  │     • Otomatis UNIQUE dan NOT NULL                                │ │
│  │     • Hanya boleh 1 per tabel                                     │ │
│  │                                                                   │ │
│  │  2. FOREIGN KEY                                                   │ │
│  │     • Referensi ke primary key tabel lain                         │ │
│  │     • Menjaga referential integrity                               │ │
│  │                                                                   │ │
│  │  3. UNIQUE                                                        │ │
│  │     • Nilai harus unik (boleh NULL)                               │ │
│  │     • Boleh lebih dari 1 per tabel                                │ │
│  │                                                                   │ │
│  │  4. NOT NULL                                                      │ │
│  │     • Kolom harus diisi, tidak boleh kosong                       │ │
│  │                                                                   │ │
│  │  5. CHECK                                                         │ │
│  │     • Validasi nilai sesuai kondisi tertentu                      │ │
│  │                                                                   │ │
│  │  6. DEFAULT                                                       │ │
│  │     • Nilai otomatis jika tidak diisi                             │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 PRIMARY KEY

```sql
-- PRIMARY KEY

-- Cara 1: Inline (di kolom)
CREATE TABLE mahasiswa (
    nim VARCHAR(10) PRIMARY KEY,
    nama VARCHAR(100)
);

-- Cara 2: Table-level constraint
CREATE TABLE mahasiswa (
    nim VARCHAR(10),
    nama VARCHAR(100),
    PRIMARY KEY (nim)
);

-- Cara 3: Named constraint
CREATE TABLE mahasiswa (
    nim VARCHAR(10),
    nama VARCHAR(100),
    CONSTRAINT pk_mahasiswa PRIMARY KEY (nim)
);

-- Composite Primary Key
CREATE TABLE nilai (
    nim VARCHAR(10),
    kode_mk VARCHAR(10),
    semester VARCHAR(10),
    nilai CHAR(2),
    PRIMARY KEY (nim, kode_mk, semester)
);

-- Auto Increment Primary Key
CREATE TABLE pesanan (
    id INT AUTO_INCREMENT PRIMARY KEY,  -- MySQL
    -- id SERIAL PRIMARY KEY,           -- PostgreSQL
    tanggal DATE NOT NULL
);
```

### 4.3 FOREIGN KEY

```sql
-- FOREIGN KEY

-- Syntax dasar
CREATE TABLE nilai (
    nim VARCHAR(10),
    kode_mk VARCHAR(10),
    FOREIGN KEY (nim) REFERENCES mahasiswa(nim)
);

-- Dengan nama constraint
CREATE TABLE nilai (
    nim VARCHAR(10),
    kode_mk VARCHAR(10),
    CONSTRAINT fk_nilai_mahasiswa 
        FOREIGN KEY (nim) REFERENCES mahasiswa(nim)
);

-- Dengan ON DELETE dan ON UPDATE
CREATE TABLE detail_pesanan (
    id INT PRIMARY KEY,
    pesanan_id INT,
    produk_id INT,
    qty INT,
    
    CONSTRAINT fk_detail_pesanan
        FOREIGN KEY (pesanan_id) REFERENCES pesanan(id)
        ON DELETE CASCADE        -- Hapus detail jika pesanan dihapus
        ON UPDATE CASCADE,       -- Update id jika pesanan di-update
    
    CONSTRAINT fk_detail_produk
        FOREIGN KEY (produk_id) REFERENCES produk(id)
        ON DELETE RESTRICT       -- Tidak boleh hapus produk jika ada detail
        ON UPDATE CASCADE
);

-- Referential Actions:
-- CASCADE     : Ubah/hapus child mengikuti parent
-- RESTRICT    : Cegah ubah/hapus parent jika ada child
-- NO ACTION   : Sama dengan RESTRICT
-- SET NULL    : Set NULL pada child FK
-- SET DEFAULT : Set default value pada child FK
```

### 4.4 UNIQUE, NOT NULL, CHECK, DEFAULT

```sql
-- UNIQUE CONSTRAINT


CREATE TABLE user (
    id INT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,          -- Inline
    email VARCHAR(255),
    phone VARCHAR(20),
    UNIQUE (email),                        -- Table-level
    CONSTRAINT uq_phone UNIQUE (phone)     -- Named
);

-- Composite UNIQUE
CREATE TABLE krs (
    nim VARCHAR(10),
    kode_mk VARCHAR(10),
    semester VARCHAR(10),
    UNIQUE (nim, kode_mk, semester)        -- Kombinasi harus unik
);

-- NOT NULL CONSTRAINT
CREATE TABLE produk (
    id INT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,            -- Wajib diisi
    harga DECIMAL(12,2) NOT NULL,
    deskripsi TEXT                         -- Boleh NULL (default)
);

-- CHECK CONSTRAINT
CREATE TABLE karyawan (
    id INT PRIMARY KEY,
    nama VARCHAR(100),
    gaji DECIMAL(15,2) CHECK (gaji > 0),
    umur INT CHECK (umur >= 17 AND umur <= 65),
    email VARCHAR(255) CHECK (email LIKE '%@%.%'),
    
    CONSTRAINT chk_gaji_range CHECK (gaji BETWEEN 1000000 AND 100000000)
);

-- DEFAULT CONSTRAINT
CREATE TABLE artikel (
    id INT PRIMARY KEY,
    judul VARCHAR(200) NOT NULL,
    status ENUM('draft', 'published', 'archived') DEFAULT 'draft',
    views INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

---

## 5. ALTER - Mengubah Struktur

### 5.1 ALTER TABLE - Kolom

```sql
-- ALTER TABLE: OPERASI KOLOM

-- Menambah kolom baru
ALTER TABLE mahasiswa ADD COLUMN no_hp VARCHAR(15);
ALTER TABLE mahasiswa ADD telepon VARCHAR(15) AFTER email;
ALTER TABLE mahasiswa ADD kode_pos CHAR(5) FIRST;

-- Menghapus kolom
ALTER TABLE mahasiswa DROP COLUMN no_hp;

-- Mengubah nama kolom (MySQL 8+)
ALTER TABLE mahasiswa RENAME COLUMN no_hp TO nomor_telepon;

-- Mengubah tipe data kolom
ALTER TABLE mahasiswa MODIFY COLUMN email VARCHAR(320);

-- Mengubah nama dan tipe data (CHANGE)
ALTER TABLE mahasiswa 
    CHANGE COLUMN alamat alamat_lengkap TEXT;

-- Mengubah default value
ALTER TABLE mahasiswa ALTER COLUMN status SET DEFAULT 'aktif';
ALTER TABLE mahasiswa ALTER COLUMN status DROP DEFAULT;

-- Multiple operasi sekaligus
ALTER TABLE mahasiswa
    ADD COLUMN foto VARCHAR(255),
    ADD COLUMN bio TEXT,
    MODIFY COLUMN nama VARCHAR(150),
    DROP COLUMN kode_pos;
```

### 5.2 ALTER TABLE - Constraints

```sql
-- ALTER TABLE: OPERASI CONSTRAINTS

-- Menambah Primary Key
ALTER TABLE produk ADD PRIMARY KEY (id);
ALTER TABLE produk ADD CONSTRAINT pk_produk PRIMARY KEY (id);

-- Menghapus Primary Key
ALTER TABLE produk DROP PRIMARY KEY;

-- Menambah Foreign Key
ALTER TABLE nilai 
    ADD CONSTRAINT fk_nilai_mhs 
    FOREIGN KEY (nim) REFERENCES mahasiswa(nim);

-- Menghapus Foreign Key
ALTER TABLE nilai DROP FOREIGN KEY fk_nilai_mhs;

-- Menambah UNIQUE
ALTER TABLE user ADD UNIQUE (email);
ALTER TABLE user ADD CONSTRAINT uq_email UNIQUE (email);

-- Menghapus UNIQUE (drop index)
ALTER TABLE user DROP INDEX uq_email;

-- Menambah CHECK
ALTER TABLE karyawan ADD CONSTRAINT chk_gaji CHECK (gaji > 0);

-- Menghapus CHECK
ALTER TABLE karyawan DROP CHECK chk_gaji;

-- Disable/Enable Foreign Key Check (sementara)
SET FOREIGN_KEY_CHECKS = 0;
-- ... operasi yang melanggar FK ...
SET FOREIGN_KEY_CHECKS = 1;
```

### 5.3 ALTER TABLE - Operasi Lain

```sql
-- RENAME TABLE
ALTER TABLE mahasiswa RENAME TO students;
-- atau
RENAME TABLE mahasiswa TO students;

-- Rename multiple tables
RENAME TABLE 
    mahasiswa TO students,
    mata_kuliah TO courses,
    nilai TO grades;

-- Mengubah engine (MySQL)
ALTER TABLE log_aktivitas ENGINE = MyISAM;

-- Mengubah charset
ALTER TABLE mahasiswa 
    CONVERT TO CHARACTER SET utf8mb4 
    COLLATE utf8mb4_unicode_ci;

-- Mengubah auto_increment
ALTER TABLE pesanan AUTO_INCREMENT = 10000;

-- Menambah komentar tabel
ALTER TABLE mahasiswa COMMENT = 'Data mahasiswa aktif';
```

---

## 6. DROP dan TRUNCATE

### 6.1 DROP - Menghapus Objek

```sql
-- DROP DATABASE
DROP DATABASE nama_database;
DROP DATABASE IF EXISTS nama_database;

-- DROP TABLE
DROP TABLE nama_tabel;
DROP TABLE IF EXISTS nama_tabel;

-- Drop multiple tables
DROP TABLE IF EXISTS tabel1, tabel2, tabel3;

-- DROP dengan dependensi (PostgreSQL)
DROP TABLE mahasiswa CASCADE;  -- Hapus juga yang mereferensi

-- Catatan penting:
-- 1. DROP TABLE menghapus struktur DAN data
-- 2. DROP tidak bisa di-rollback (permanen)
-- 3. Hati-hati dengan foreign key dependencies
```

### 6.2 TRUNCATE - Mengosongkan Data

```sql
-- TRUNCATE TABLE
TRUNCATE TABLE nama_tabel;
TRUNCATE TABLE log_aktivitas;

-- Perbedaan TRUNCATE vs DELETE

-- TRUNCATE:
-- • Lebih cepat (tidak log per-row)
-- • Reset auto_increment
-- • Tidak bisa WHERE clause
-- • Tidak trigger DELETE trigger
-- • Tidak bisa rollback (DDL)

-- DELETE:
-- • Lebih lambat (log per-row)
-- • Auto_increment tidak reset
-- • Bisa dengan WHERE clause
-- • Trigger DELETE trigger
-- • Bisa rollback (DML)

-- Contoh perbandingan:
TRUNCATE TABLE log_aktivitas;           -- Hapus semua, reset AI
DELETE FROM log_aktivitas;              -- Hapus semua, AI lanjut
DELETE FROM log_aktivitas WHERE id < 100; -- Hapus sebagian
```

---

## 7. INDEX

### 7.1 Membuat Index

```sql
-- INDEX untuk mempercepat query

-- Membuat index saat CREATE TABLE
CREATE TABLE produk (
    id INT PRIMARY KEY,                    -- Otomatis ter-index
    nama VARCHAR(100),
    kategori_id INT,
    harga DECIMAL(12,2),
    INDEX idx_kategori (kategori_id),      -- Single column index
    INDEX idx_harga (harga),
    INDEX idx_kat_harga (kategori_id, harga)  -- Composite index
);

-- Membuat index terpisah
CREATE INDEX idx_nama ON produk(nama);
CREATE INDEX idx_email ON user(email);

-- Unique index
CREATE UNIQUE INDEX idx_uq_email ON user(email);

-- Full-text index (untuk pencarian teks)
CREATE FULLTEXT INDEX idx_ft_deskripsi ON produk(deskripsi);

-- Prefix index (untuk kolom panjang)
CREATE INDEX idx_alamat ON user(alamat(50));  -- Index 50 karakter pertama
```

### 7.2 Mengelola Index

```sql
-- Melihat index
SHOW INDEX FROM produk;
SHOW INDEXES FROM produk;

-- Menghapus index
DROP INDEX idx_nama ON produk;
ALTER TABLE produk DROP INDEX idx_nama;

-- Kapan menggunakan index:
-- ✓ Kolom yang sering di-WHERE
-- ✓ Kolom yang sering di-JOIN
-- ✓ Kolom yang sering di-ORDER BY
-- ✓ Kolom dengan high cardinality (banyak nilai unik)

-- Kapan hindari index:
-- ✗ Tabel kecil
-- ✗ Kolom yang sering di-UPDATE
-- ✗ Kolom dengan low cardinality (nilai sedikit: gender, status)
```

---

## 8. VIEW

### 8.1 Membuat View

```sql
-- VIEW = Virtual table dari query

-- Syntax dasar
CREATE VIEW nama_view AS
SELECT kolom1, kolom2, ...
FROM tabel
WHERE kondisi;

-- Contoh: View mahasiswa aktif
CREATE VIEW v_mahasiswa_aktif AS
SELECT nim, nama, email, angkatan
FROM mahasiswa
WHERE status = 'aktif';

-- View dengan JOIN
CREATE VIEW v_nilai_lengkap AS
SELECT 
    m.nim,
    m.nama,
    mk.nama_mk,
    mk.sks,
    n.nilai_angka,
    n.nilai_huruf
FROM nilai n
JOIN mahasiswa m ON n.nim = m.nim
JOIN mata_kuliah mk ON n.kode_mk = mk.kode_mk;

-- View dengan agregasi
CREATE VIEW v_ringkasan_ipk AS
SELECT 
    nim,
    COUNT(*) as total_mk,
    SUM(sks * nilai_angka) / SUM(sks) as ipk
FROM v_nilai_lengkap
GROUP BY nim;

-- Menggunakan view
SELECT * FROM v_mahasiswa_aktif;
SELECT * FROM v_nilai_lengkap WHERE nim = '001';
```

### 8.2 Mengelola View

```sql
-- Mengubah view
CREATE OR REPLACE VIEW v_mahasiswa_aktif AS
SELECT nim, nama, email, angkatan, jurusan
FROM mahasiswa
WHERE status = 'aktif';

-- Menghapus view
DROP VIEW v_mahasiswa_aktif;
DROP VIEW IF EXISTS v_mahasiswa_aktif;

-- Melihat definisi view
SHOW CREATE VIEW v_mahasiswa_aktif;

-- Updatable View (view yang bisa di-INSERT/UPDATE/DELETE)
-- Syarat: tidak ada JOIN, GROUP BY, DISTINCT, subquery, dll

CREATE VIEW v_mahasiswa_ti AS
SELECT nim, nama, email
FROM mahasiswa
WHERE jurusan = 'TI';

-- Bisa di-update karena simple view
UPDATE v_mahasiswa_ti SET email = 'new@email.com' WHERE nim = '001';
```

---

## 9. Contoh Lengkap: Database Akademik

```sql
-- SKEMA DATABASE AKADEMIK LENGKAP

-- 1. Buat database
CREATE DATABASE IF NOT EXISTS db_akademik
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE db_akademik;

-- 2. Tabel Jurusan
CREATE TABLE jurusan (
    kode_jurusan VARCHAR(5) PRIMARY KEY,
    nama_jurusan VARCHAR(100) NOT NULL,
    fakultas VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 3. Tabel Mahasiswa
CREATE TABLE mahasiswa (
    nim VARCHAR(10) PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    jenis_kelamin ENUM('L', 'P') NOT NULL,
    tanggal_lahir DATE,
    alamat TEXT,
    kode_jurusan VARCHAR(5) NOT NULL,
    angkatan YEAR NOT NULL,
    status ENUM('aktif', 'cuti', 'lulus', 'do') DEFAULT 'aktif',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    CONSTRAINT fk_mhs_jurusan 
        FOREIGN KEY (kode_jurusan) REFERENCES jurusan(kode_jurusan)
        ON DELETE RESTRICT ON UPDATE CASCADE,
    
    INDEX idx_angkatan (angkatan),
    INDEX idx_status (status)
);

-- 4. Tabel Mata Kuliah
CREATE TABLE mata_kuliah (
    kode_mk VARCHAR(10) PRIMARY KEY,
    nama_mk VARCHAR(100) NOT NULL,
    sks TINYINT NOT NULL,
    semester TINYINT,
    kode_jurusan VARCHAR(5),
    
    CONSTRAINT chk_sks CHECK (sks BETWEEN 1 AND 6),
    CONSTRAINT fk_mk_jurusan 
        FOREIGN KEY (kode_jurusan) REFERENCES jurusan(kode_jurusan)
);

-- 5. Tabel Dosen
CREATE TABLE dosen (
    nip VARCHAR(20) PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE,
    kode_jurusan VARCHAR(5),
    
    CONSTRAINT fk_dosen_jurusan 
        FOREIGN KEY (kode_jurusan) REFERENCES jurusan(kode_jurusan)
);

-- 6. Tabel Nilai (Junction Table)
CREATE TABLE nilai (
    id INT AUTO_INCREMENT,
    nim VARCHAR(10) NOT NULL,
    kode_mk VARCHAR(10) NOT NULL,
    semester VARCHAR(10) NOT NULL,
    tahun_ajaran YEAR NOT NULL,
    nilai_angka DECIMAL(5,2),
    nilai_huruf CHAR(2),
    
    PRIMARY KEY (id),
    UNIQUE KEY uq_nilai (nim, kode_mk, semester, tahun_ajaran),
    
    CONSTRAINT fk_nilai_mhs 
        FOREIGN KEY (nim) REFERENCES mahasiswa(nim)
        ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT fk_nilai_mk 
        FOREIGN KEY (kode_mk) REFERENCES mata_kuliah(kode_mk)
        ON DELETE RESTRICT,
    
    CONSTRAINT chk_nilai CHECK (nilai_angka BETWEEN 0 AND 100),
    
    INDEX idx_semester (semester, tahun_ajaran)
);

-- 7. Views
CREATE VIEW v_transkrip AS
SELECT 
    m.nim,
    m.nama AS nama_mahasiswa,
    j.nama_jurusan,
    mk.kode_mk,
    mk.nama_mk,
    mk.sks,
    n.nilai_angka,
    n.nilai_huruf,
    n.semester,
    n.tahun_ajaran
FROM nilai n
JOIN mahasiswa m ON n.nim = m.nim
JOIN mata_kuliah mk ON n.kode_mk = mk.kode_mk
JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan
ORDER BY m.nim, n.semester;

CREATE VIEW v_ipk AS
SELECT 
    nim,
    SUM(sks * nilai_angka) / SUM(sks) / 25 AS ipk,
    COUNT(*) AS total_mk,
    SUM(sks) AS total_sks
FROM v_transkrip
GROUP BY nim;
```

---

## 10. Latihan

### Latihan 1: Membuat Tabel

Buatlah DDL untuk sistem perpustakaan dengan tabel:
- buku (isbn, judul, penulis, penerbit, tahun, stok)
- anggota (id, nama, email, telepon, alamat)
- peminjaman (id, anggota_id, isbn, tgl_pinjam, tgl_kembali, status)

### Latihan 2: Constraints

Tambahkan constraints yang tepat:
1. isbn harus unik
2. email anggota harus unik dan tidak boleh kosong
3. stok minimal 0
4. status peminjaman hanya: 'dipinjam', 'dikembalikan', 'terlambat'

### Latihan 3: ALTER TABLE

1. Tambahkan kolom `denda` (DECIMAL) ke tabel peminjaman
2. Ubah panjang kolom `nama` menjadi 150 karakter
3. Hapus kolom `penerbit` dari tabel buku

---

## 11. Ringkasan

```
RINGKASAN SQL DDL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERINTAH UTAMA DDL                                                     │
│                                                                         │
│  ┌────────────┬─────────────────────────────────────────────────────┐  │
│  │ Perintah   │ Fungsi                                              │  │
│  ├────────────┼─────────────────────────────────────────────────────┤  │
│  │ CREATE     │ Membuat database, tabel, index, view                │  │
│  │ ALTER      │ Mengubah struktur objek yang sudah ada              │  │
│  │ DROP       │ Menghapus objek (struktur + data)                   │  │
│  │ TRUNCATE   │ Mengosongkan data tabel (struktur tetap)            │  │
│  └────────────┴─────────────────────────────────────────────────────┘  │
│                                                                         │
│  CONSTRAINTS                                                            │
│  • PRIMARY KEY - Identifikasi unik, otomatis UNIQUE + NOT NULL         │
│  • FOREIGN KEY - Referensi ke tabel lain, menjaga integritas          │
│  • UNIQUE      - Nilai harus unik dalam kolom                          │
│  • NOT NULL    - Nilai tidak boleh kosong                              │
│  • CHECK       - Validasi kondisi tertentu                             │
│  • DEFAULT     - Nilai otomatis jika tidak diisi                       │
│                                                                         │
│  TIPE DATA UMUM                                                         │
│  • Numerik: INT, DECIMAL, FLOAT                                        │
│  • String: VARCHAR, CHAR, TEXT                                         │
│  • Tanggal: DATE, DATETIME, TIMESTAMP                                  │
│  • Lainnya: ENUM, SET, BOOLEAN, JSON                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. MySQL 8.0 Reference Manual - Data Definition Statements
2. PostgreSQL Documentation - DDL
3. Oracle SQL Language Reference
4. Elmasri & Navathe - Fundamentals of Database Systems
5. W3Schools SQL Tutorial
