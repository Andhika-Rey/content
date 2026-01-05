# MySQL Dasar dan Query
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Pemrograman Web 2
**Code:** 01160
**SKS:** 2
**Semester:** 2
**Date:** 2025-12-18
**Level:** Intermediate
**Keywords:** MySQL, database, SQL, query, CRUD, SELECT, INSERT, UPDATE, DELETE, JOIN

---

## 1. Pendahuluan

```
DATABASE - PENYIMPANAN DATA PERMANEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA BUTUH DATABASE?                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sebelumnya:                                                    │   │
│  │  • Session = Data hilang saat browser tutup                    │   │
│  │  • Cookie = Terbatas, tidak aman                               │   │
│  │  • File = Sulit dikelola, tidak efisien                        │   │
│  │                                                                  │   │
│  │  Dengan DATABASE:                                               │   │
│  │  ✓ Data tersimpan PERMANEN                                     │   │
│  │  ✓ Mudah dicari dan dikelola                                   │   │
│  │  ✓ Bisa diakses banyak user                                    │   │
│  │  ✓ Relasi antar data                                           │   │
│  │  ✓ Backup dan recovery                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS DATABASE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  RELATIONAL (SQL):         │  NON-RELATIONAL (NoSQL):          │   │
│  │  • MySQL                   │  • MongoDB (Document)             │   │
│  │  • PostgreSQL              │  • Redis (Key-Value)              │   │
│  │  • SQLite                  │  • Cassandra (Column)             │   │
│  │  • SQL Server              │  • Neo4j (Graph)                  │   │
│  │  • Oracle                  │                                    │   │
│  │                                                                  │   │
│  │  Data terstruktur (tabel)  │  Data fleksibel                  │   │
│  │  Relasi antar tabel        │  Skalabilitas tinggi             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA MySQL?                                                         │
│  • Open source & gratis                                                │
│  • Populer, banyak dokumentasi                                         │
│  • Performa bagus untuk web                                            │
│  • Bagian dari XAMPP (sudah terinstall)                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Struktur Database

```
STRUKTUR DATABASE RELATIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HIERARKI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DATABASE SERVER (MySQL)                                        │   │
│  │  └── DATABASE (contoh: toko_online)                            │   │
│  │      ├── TABLE (contoh: users)                                 │   │
│  │      │   ├── COLUMN (id, nama, email, password)               │   │
│  │      │   └── ROW (data per baris)                             │   │
│  │      ├── TABLE (products)                                      │   │
│  │      └── TABLE (orders)                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH TABEL users:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────┬──────────┬─────────────────┬────────────┐             │   │
│  │  │ id  │ nama     │ email           │ password   │  ← COLUMN   │   │
│  │  ├─────┼──────────┼─────────────────┼────────────┤             │   │
│  │  │ 1   │ Budi     │ budi@mail.com   │ hash123    │  ← ROW 1    │   │
│  │  │ 2   │ Ani      │ ani@mail.com    │ hash456    │  ← ROW 2    │   │
│  │  │ 3   │ Cici     │ cici@mail.com   │ hash789    │  ← ROW 3    │   │
│  │  └─────┴──────────┴─────────────────┴────────────┘             │   │
│  │                                                                  │   │
│  │  Terminologi:                                                   │   │
│  │  • Column = Field = Atribut                                    │   │
│  │  • Row = Record = Tuple = Baris data                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. phpMyAdmin

```
phpMyAdmin - GUI UNTUK MySQL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  AKSES phpMyAdmin:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Jalankan XAMPP (Apache + MySQL)                            │   │
│  │  2. Buka browser: http://localhost/phpmyadmin                  │   │
│  │  3. Login (default: user=root, password kosong)                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FITUR phpMyAdmin:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Buat/hapus database                                         │   │
│  │  • Buat/edit/hapus tabel                                       │   │
│  │  • Jalankan SQL query                                          │   │
│  │  • Import/Export database                                       │   │
│  │  • Manage user dan privileges                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MEMBUAT DATABASE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Via GUI:                                                       │   │
│  │  1. Klik "New" di sidebar                                      │   │
│  │  2. Isi nama database: "toko_online"                           │   │
│  │  3. Pilih collation: utf8mb4_general_ci                        │   │
│  │  4. Klik "Create"                                              │   │
│  │                                                                  │   │
│  │  Via SQL:                                                       │   │
│  │  CREATE DATABASE toko_online;                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Tipe Data MySQL

```
TIPE DATA MYSQL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NUMERIC:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  INT          : Bilangan bulat (-2B sampai 2B)                 │   │
│  │  TINYINT      : -128 sampai 127                                │   │
│  │  SMALLINT     : -32K sampai 32K                                │   │
│  │  BIGINT       : Angka sangat besar                             │   │
│  │  DECIMAL(M,D) : Desimal presisi (uang)                         │   │
│  │  FLOAT        : Desimal floating point                         │   │
│  │  DOUBLE       : Desimal presisi ganda                          │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • id INT                                                      │   │
│  │  • umur TINYINT UNSIGNED  (0-255)                              │   │
│  │  • harga DECIMAL(10,2)    (99999999.99)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRING:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CHAR(N)      : Fixed length (maks 255)                        │   │
│  │  VARCHAR(N)   : Variable length (maks 65535)                   │   │
│  │  TEXT         : Teks panjang (65K karakter)                    │   │
│  │  MEDIUMTEXT   : Teks sangat panjang (16MB)                     │   │
│  │  LONGTEXT     : Teks super panjang (4GB)                       │   │
│  │  ENUM('a','b'): Pilihan terbatas                               │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • nama VARCHAR(100)                                           │   │
│  │  • deskripsi TEXT                                              │   │
│  │  • gender ENUM('L', 'P')                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATE & TIME:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DATE         : Format YYYY-MM-DD                              │   │
│  │  TIME         : Format HH:MM:SS                                │   │
│  │  DATETIME     : YYYY-MM-DD HH:MM:SS                            │   │
│  │  TIMESTAMP    : Auto update (sering untuk created_at)          │   │
│  │  YEAR         : Tahun saja                                     │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • tanggal_lahir DATE                                          │   │
│  │  • created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Membuat Tabel

```
CREATE TABLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYNTAX:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CREATE TABLE nama_tabel (                                      │   │
│  │      kolom1 TIPE_DATA CONSTRAINT,                              │   │
│  │      kolom2 TIPE_DATA CONSTRAINT,                              │   │
│  │      ...                                                        │   │
│  │  );                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH - TABEL users:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CREATE TABLE users (                                           │   │
│  │      id INT AUTO_INCREMENT PRIMARY KEY,                        │   │
│  │      nama VARCHAR(100) NOT NULL,                               │   │
│  │      email VARCHAR(100) NOT NULL UNIQUE,                       │   │
│  │      password VARCHAR(255) NOT NULL,                           │   │
│  │      role ENUM('admin', 'user') DEFAULT 'user',                │   │
│  │      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP            │   │
│  │  );                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH - TABEL products:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CREATE TABLE products (                                        │   │
│  │      id INT AUTO_INCREMENT PRIMARY KEY,                        │   │
│  │      nama VARCHAR(200) NOT NULL,                               │   │
│  │      deskripsi TEXT,                                           │   │
│  │      harga DECIMAL(12,2) NOT NULL,                             │   │
│  │      stok INT DEFAULT 0,                                       │   │
│  │      kategori_id INT,                                          │   │
│  │      gambar VARCHAR(255),                                      │   │
│  │      created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,           │   │
│  │      updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP            │   │
│  │                 ON UPDATE CURRENT_TIMESTAMP                    │   │
│  │  );                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONSTRAINTS:                                                           │
│  • PRIMARY KEY : Identifier unik                                       │
│  • AUTO_INCREMENT : Otomatis +1                                        │
│  • NOT NULL : Wajib diisi                                              │
│  • UNIQUE : Tidak boleh duplikat                                       │
│  • DEFAULT : Nilai default                                             │
│  • FOREIGN KEY : Relasi ke tabel lain                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. INSERT - Menambah Data

```
INSERT INTO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYNTAX:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Insert dengan spesifik kolom                               │   │
│  │  INSERT INTO nama_tabel (kolom1, kolom2, ...)                  │   │
│  │  VALUES (nilai1, nilai2, ...);                                 │   │
│  │                                                                  │   │
│  │  -- Insert semua kolom (sesuai urutan)                         │   │
│  │  INSERT INTO nama_tabel                                        │   │
│  │  VALUES (nilai1, nilai2, ...);                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Insert satu baris                                          │   │
│  │  INSERT INTO users (nama, email, password)                     │   │
│  │  VALUES ('Budi', 'budi@mail.com', 'hash123');                  │   │
│  │                                                                  │   │
│  │  -- Insert multiple baris                                      │   │
│  │  INSERT INTO users (nama, email, password) VALUES              │   │
│  │      ('Ani', 'ani@mail.com', 'hash456'),                       │   │
│  │      ('Cici', 'cici@mail.com', 'hash789'),                     │   │
│  │      ('Dedi', 'dedi@mail.com', 'hash101');                     │   │
│  │                                                                  │   │
│  │  -- Insert products                                            │   │
│  │  INSERT INTO products (nama, harga, stok, deskripsi)           │   │
│  │  VALUES (                                                       │   │
│  │      'Laptop ASUS',                                            │   │
│  │      15000000,                                                 │   │
│  │      10,                                                       │   │
│  │      'Laptop gaming dengan RTX 3060'                           │   │
│  │  );                                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CATATAN:                                                               │
│  • String harus pakai quote (' atau ")                                │
│  • id AUTO_INCREMENT tidak perlu diisi                                 │
│  • Kolom dengan DEFAULT tidak wajib diisi                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. SELECT - Mengambil Data

```
SELECT - QUERY DASAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYNTAX DASAR:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Semua kolom                                                │   │
│  │  SELECT * FROM nama_tabel;                                     │   │
│  │                                                                  │   │
│  │  -- Kolom tertentu                                             │   │
│  │  SELECT kolom1, kolom2 FROM nama_tabel;                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Semua data users                                           │   │
│  │  SELECT * FROM users;                                          │   │
│  │                                                                  │   │
│  │  -- Hanya nama dan email                                       │   │
│  │  SELECT nama, email FROM users;                                │   │
│  │                                                                  │   │
│  │  -- Dengan alias (AS)                                          │   │
│  │  SELECT nama AS "Nama Lengkap",                                │   │
│  │         email AS "Alamat Email"                                │   │
│  │  FROM users;                                                   │   │
│  │                                                                  │   │
│  │  -- Menghilangkan duplikat (DISTINCT)                          │   │
│  │  SELECT DISTINCT kategori FROM products;                       │   │
│  │                                                                  │   │
│  │  -- Hitung jumlah baris                                        │   │
│  │  SELECT COUNT(*) FROM users;                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AGGREGATE FUNCTIONS:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  COUNT(*)     : Hitung jumlah baris                            │   │
│  │  SUM(kolom)   : Total nilai                                    │   │
│  │  AVG(kolom)   : Rata-rata                                      │   │
│  │  MAX(kolom)   : Nilai maksimum                                 │   │
│  │  MIN(kolom)   : Nilai minimum                                  │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  SELECT COUNT(*) AS total,                                     │   │
│  │         SUM(stok) AS total_stok,                               │   │
│  │         AVG(harga) AS rata_harga,                              │   │
│  │         MAX(harga) AS termahal,                                │   │
│  │         MIN(harga) AS termurah                                 │   │
│  │  FROM products;                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. WHERE - Filter Data

```
WHERE CLAUSE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OPERATOR PERBANDINGAN:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  =          : Sama dengan                                      │   │
│  │  != atau <> : Tidak sama dengan                                │   │
│  │  >          : Lebih besar                                      │   │
│  │  <          : Lebih kecil                                      │   │
│  │  >=         : Lebih besar atau sama                            │   │
│  │  <=         : Lebih kecil atau sama                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Cari user dengan id tertentu                               │   │
│  │  SELECT * FROM users WHERE id = 1;                             │   │
│  │                                                                  │   │
│  │  -- Cari produk dengan harga > 1 juta                         │   │
│  │  SELECT * FROM products WHERE harga > 1000000;                 │   │
│  │                                                                  │   │
│  │  -- Cari user dengan email tertentu                            │   │
│  │  SELECT * FROM users WHERE email = 'budi@mail.com';            │   │
│  │                                                                  │   │
│  │  -- Produk dengan stok 0                                       │   │
│  │  SELECT * FROM products WHERE stok = 0;                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERATOR LOGIKA (AND, OR, NOT):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- AND: Semua kondisi harus benar                             │   │
│  │  SELECT * FROM products                                        │   │
│  │  WHERE harga > 1000000 AND stok > 0;                          │   │
│  │                                                                  │   │
│  │  -- OR: Salah satu kondisi benar                               │   │
│  │  SELECT * FROM users                                           │   │
│  │  WHERE role = 'admin' OR role = 'moderator';                   │   │
│  │                                                                  │   │
│  │  -- NOT: Kebalikan                                             │   │
│  │  SELECT * FROM products                                        │   │
│  │  WHERE NOT kategori = 'elektronik';                            │   │
│  │                                                                  │   │
│  │  -- Kombinasi                                                   │   │
│  │  SELECT * FROM products                                        │   │
│  │  WHERE (kategori = 'laptop' OR kategori = 'pc')               │   │
│  │  AND harga < 20000000 AND stok > 0;                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERATOR KHUSUS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- BETWEEN: Range nilai                                       │   │
│  │  SELECT * FROM products                                        │   │
│  │  WHERE harga BETWEEN 1000000 AND 5000000;                     │   │
│  │                                                                  │   │
│  │  -- IN: Salah satu dari list                                   │   │
│  │  SELECT * FROM products                                        │   │
│  │  WHERE kategori IN ('laptop', 'pc', 'monitor');               │   │
│  │                                                                  │   │
│  │  -- LIKE: Pattern matching                                     │   │
│  │  SELECT * FROM users WHERE nama LIKE 'B%';     -- Awalan B    │   │
│  │  SELECT * FROM users WHERE nama LIKE '%di';    -- Akhiran di  │   │
│  │  SELECT * FROM users WHERE nama LIKE '%ud%';   -- Mengandung  │   │
│  │  SELECT * FROM users WHERE nama LIKE 'B___';   -- B + 3 char  │   │
│  │                                                                  │   │
│  │  -- IS NULL / IS NOT NULL                                      │   │
│  │  SELECT * FROM products WHERE gambar IS NULL;                  │   │
│  │  SELECT * FROM products WHERE deskripsi IS NOT NULL;           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. ORDER BY dan LIMIT

```
ORDER BY DAN LIMIT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ORDER BY - Mengurutkan Hasil:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Ascending (A-Z, kecil-besar) - default                     │   │
│  │  SELECT * FROM users ORDER BY nama ASC;                        │   │
│  │                                                                  │   │
│  │  -- Descending (Z-A, besar-kecil)                              │   │
│  │  SELECT * FROM products ORDER BY harga DESC;                   │   │
│  │                                                                  │   │
│  │  -- Multiple column                                            │   │
│  │  SELECT * FROM products                                        │   │
│  │  ORDER BY kategori ASC, harga DESC;                           │   │
│  │                                                                  │   │
│  │  -- Order by created_at (terbaru dulu)                         │   │
│  │  SELECT * FROM users ORDER BY created_at DESC;                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LIMIT - Membatasi Hasil:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Ambil 10 data pertama                                      │   │
│  │  SELECT * FROM products LIMIT 10;                              │   │
│  │                                                                  │   │
│  │  -- Ambil 10 data mulai dari baris ke-5 (offset)               │   │
│  │  SELECT * FROM products LIMIT 5, 10;                           │   │
│  │  -- atau                                                       │   │
│  │  SELECT * FROM products LIMIT 10 OFFSET 5;                     │   │
│  │                                                                  │   │
│  │  -- 5 produk termahal                                          │   │
│  │  SELECT * FROM products                                        │   │
│  │  ORDER BY harga DESC                                           │   │
│  │  LIMIT 5;                                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PAGINATION:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- 10 item per halaman                                        │   │
│  │  Page 1: SELECT * FROM products LIMIT 10 OFFSET 0;             │   │
│  │  Page 2: SELECT * FROM products LIMIT 10 OFFSET 10;            │   │
│  │  Page 3: SELECT * FROM products LIMIT 10 OFFSET 20;            │   │
│  │                                                                  │   │
│  │  Formula: OFFSET = (page_number - 1) * items_per_page          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. UPDATE - Mengubah Data

```
UPDATE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYNTAX:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  UPDATE nama_tabel                                             │   │
│  │  SET kolom1 = nilai1, kolom2 = nilai2, ...                    │   │
│  │  WHERE kondisi;                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Update satu kolom                                          │   │
│  │  UPDATE users                                                  │   │
│  │  SET nama = 'Budi Santoso'                                     │   │
│  │  WHERE id = 1;                                                 │   │
│  │                                                                  │   │
│  │  -- Update multiple kolom                                      │   │
│  │  UPDATE users                                                  │   │
│  │  SET nama = 'Budi Santoso',                                    │   │
│  │      email = 'budisantoso@mail.com',                           │   │
│  │      role = 'admin'                                            │   │
│  │  WHERE id = 1;                                                 │   │
│  │                                                                  │   │
│  │  -- Update stok produk                                         │   │
│  │  UPDATE products                                               │   │
│  │  SET stok = stok - 1                                           │   │
│  │  WHERE id = 5;                                                 │   │
│  │                                                                  │   │
│  │  -- Update harga semua produk kategori tertentu                │   │
│  │  UPDATE products                                               │   │
│  │  SET harga = harga * 1.1   -- naik 10%                        │   │
│  │  WHERE kategori = 'elektronik';                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ⚠️ PERINGATAN:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- BERBAHAYA! Tanpa WHERE akan update SEMUA baris!           │   │
│  │  UPDATE products SET harga = 0;   -- JANGAN!                  │   │
│  │                                                                  │   │
│  │  -- SELALU gunakan WHERE!                                      │   │
│  │  UPDATE products SET harga = 0 WHERE id = 1;                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. DELETE - Menghapus Data

```
DELETE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYNTAX:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DELETE FROM nama_tabel                                        │   │
│  │  WHERE kondisi;                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Hapus user dengan id tertentu                              │   │
│  │  DELETE FROM users WHERE id = 5;                               │   │
│  │                                                                  │   │
│  │  -- Hapus produk dengan stok 0                                 │   │
│  │  DELETE FROM products WHERE stok = 0;                          │   │
│  │                                                                  │   │
│  │  -- Hapus order lama (lebih dari 1 tahun)                     │   │
│  │  DELETE FROM orders                                            │   │
│  │  WHERE created_at < DATE_SUB(NOW(), INTERVAL 1 YEAR);          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ⚠️ PERINGATAN:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- BERBAHAYA! Tanpa WHERE akan hapus SEMUA data!             │   │
│  │  DELETE FROM users;   -- JANGAN! Semua data hilang!           │   │
│  │                                                                  │   │
│  │  -- Untuk hapus semua dan reset AUTO_INCREMENT:                │   │
│  │  TRUNCATE TABLE users;                                         │   │
│  │                                                                  │   │
│  │  -- SELALU gunakan WHERE!                                      │   │
│  │  DELETE FROM users WHERE id = 1;                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOFT DELETE vs HARD DELETE:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Hard Delete: Data benar-benar dihapus                         │   │
│  │  DELETE FROM users WHERE id = 1;                               │   │
│  │                                                                  │   │
│  │  Soft Delete: Tandai sebagai deleted (recommended)             │   │
│  │  UPDATE users SET deleted_at = NOW() WHERE id = 1;             │   │
│  │  -- Query: SELECT * FROM users WHERE deleted_at IS NULL;       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. JOIN - Relasi Antar Tabel

```
JOIN - MENGGABUNGKAN TABEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP RELASI:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  users                          orders                          │   │
│  │  ┌─────┬────────┐              ┌─────┬─────────┬─────────┐     │   │
│  │  │ id  │ nama   │              │ id  │ user_id │ total   │     │   │
│  │  ├─────┼────────┤              ├─────┼─────────┼─────────┤     │   │
│  │  │ 1   │ Budi   │←─────────────│ 1   │ 1       │ 500000  │     │   │
│  │  │ 2   │ Ani    │←─────────────│ 2   │ 1       │ 750000  │     │   │
│  │  │ 3   │ Cici   │  ←───────────│ 3   │ 2       │ 300000  │     │   │
│  │  └─────┴────────┘              └─────┴─────────┴─────────┘     │   │
│  │                                                                  │   │
│  │  users.id = orders.user_id   (Foreign Key relationship)        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS-JENIS JOIN:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     A       B          A ∩ B            A ∪ B                  │   │
│  │    ┌─┐     ┌─┐        ┌───┐           ┌─────┐                 │   │
│  │   (   )   (   )      (  ▓  )         (  ▓▓▓  )                │   │
│  │    └─┘     └─┘        └───┘           └─────┘                 │   │
│  │   LEFT    RIGHT    INNER JOIN       FULL OUTER                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INNER JOIN (paling sering digunakan):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Ambil data yang MATCH di kedua tabel                       │   │
│  │  SELECT users.nama, orders.total                               │   │
│  │  FROM users                                                    │   │
│  │  INNER JOIN orders ON users.id = orders.user_id;               │   │
│  │                                                                  │   │
│  │  -- Hasil:                                                     │   │
│  │  -- Budi | 500000                                              │   │
│  │  -- Budi | 750000                                              │   │
│  │  -- Ani  | 300000                                              │   │
│  │  -- (Cici tidak muncul karena tidak punya order)              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LEFT JOIN:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Semua data dari tabel KIRI, meskipun tidak match          │   │
│  │  SELECT users.nama, orders.total                               │   │
│  │  FROM users                                                    │   │
│  │  LEFT JOIN orders ON users.id = orders.user_id;                │   │
│  │                                                                  │   │
│  │  -- Hasil:                                                     │   │
│  │  -- Budi | 500000                                              │   │
│  │  -- Budi | 750000                                              │   │
│  │  -- Ani  | 300000                                              │   │
│  │  -- Cici | NULL    (muncul meskipun tidak punya order)        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Contoh Query Kompleks

```
QUERY KOMPLEKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH DATABASE E-COMMERCE:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Total order per user                                       │   │
│  │  SELECT users.nama,                                            │   │
│  │         COUNT(orders.id) AS jumlah_order,                      │   │
│  │         SUM(orders.total) AS total_belanja                     │   │
│  │  FROM users                                                    │   │
│  │  LEFT JOIN orders ON users.id = orders.user_id                 │   │
│  │  GROUP BY users.id                                             │   │
│  │  ORDER BY total_belanja DESC;                                  │   │
│  │                                                                  │   │
│  │  -- Produk terlaris                                            │   │
│  │  SELECT p.nama,                                                │   │
│  │         SUM(oi.quantity) AS total_terjual                      │   │
│  │  FROM products p                                               │   │
│  │  JOIN order_items oi ON p.id = oi.product_id                   │   │
│  │  GROUP BY p.id                                                 │   │
│  │  ORDER BY total_terjual DESC                                   │   │
│  │  LIMIT 10;                                                     │   │
│  │                                                                  │   │
│  │  -- Cari produk dengan filter                                  │   │
│  │  SELECT p.*, c.nama AS kategori                                │   │
│  │  FROM products p                                               │   │
│  │  JOIN categories c ON p.kategori_id = c.id                     │   │
│  │  WHERE p.nama LIKE '%laptop%'                                  │   │
│  │    AND p.harga BETWEEN 5000000 AND 15000000                   │   │
│  │    AND p.stok > 0                                              │   │
│  │  ORDER BY p.harga ASC                                          │   │
│  │  LIMIT 20;                                                     │   │
│  │                                                                  │   │
│  │  -- Subquery: User dengan order di atas rata-rata              │   │
│  │  SELECT nama                                                   │   │
│  │  FROM users                                                    │   │
│  │  WHERE id IN (                                                 │   │
│  │      SELECT user_id FROM orders                                │   │
│  │      GROUP BY user_id                                          │   │
│  │      HAVING SUM(total) > (SELECT AVG(total) FROM orders)       │   │
│  │  );                                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 14. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DATABASE STRUCTURE                                                  │
│     • Database → Table → Column & Row                                  │
│     • Relational database menggunakan SQL                              │
│                                                                         │
│  2. TIPE DATA                                                           │
│     • Numeric: INT, DECIMAL, FLOAT                                     │
│     • String: VARCHAR, TEXT, ENUM                                      │
│     • Date/Time: DATE, DATETIME, TIMESTAMP                             │
│                                                                         │
│  3. CRUD OPERATIONS                                                     │
│     • CREATE: INSERT INTO                                              │
│     • READ: SELECT ... WHERE ... ORDER BY ... LIMIT                   │
│     • UPDATE: UPDATE ... SET ... WHERE                                 │
│     • DELETE: DELETE FROM ... WHERE                                    │
│                                                                         │
│  4. WHERE CLAUSE                                                        │
│     • Comparison: =, !=, >, <, >=, <=                                 │
│     • Logical: AND, OR, NOT                                            │
│     • Special: BETWEEN, IN, LIKE, IS NULL                             │
│                                                                         │
│  5. JOIN                                                                │
│     • INNER JOIN: Data yang match di kedua tabel                      │
│     • LEFT JOIN: Semua dari kiri + match dari kanan                   │
│                                                                         │
│  6. BEST PRACTICES                                                      │
│     • Selalu gunakan WHERE pada UPDATE/DELETE                         │
│     • Gunakan LIMIT untuk query besar                                  │
│     • Index untuk kolom yang sering di-search                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 15. Latihan

```
LATIHAN

1. Buat database "perpustakaan" dengan tabel:
   - books (id, judul, penulis, tahun_terbit, stok)
   - members (id, nama, email, tanggal_daftar)
   - peminjaman (id, member_id, book_id, tanggal_pinjam, tanggal_kembali)

2. Insert minimal 5 data untuk setiap tabel.

3. Query berikut:
   a. Tampilkan semua buku yang stoknya > 0
   b. Cari member yang nama mengandung huruf 'a'
   c. Tampilkan 3 buku terbaru berdasarkan tahun
   d. Hitung total buku per penulis

4. Update: Kurangi stok buku saat dipinjam.

5. Join: Tampilkan nama member dan judul buku yang dipinjam.

6. Query kompleks: Tampilkan member yang paling banyak meminjam buku.
```

---

## 16. Referensi

1. MySQL Documentation - https://dev.mysql.com/doc/
2. W3Schools SQL Tutorial - https://www.w3schools.com/sql/
3. SQLZoo Interactive - https://sqlzoo.net/

---

## 17. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Koneksi PHP-MySQL (CRUD)**
- Koneksi ke MySQL dengan PHP
- PDO dan MySQLi
- Menjalankan query dari PHP
- Prepared statements
- Implementasi CRUD lengkap
