# SQL DML (Data Manipulation Language)
**Persona:** Dr. Maya Pradipta, S.Kom., M.T.
**Mata Kuliah:** Analisis dan Desain Basis Data
**SKS:**3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Fundamental
**Keywords:** SQL, DML, SELECT, INSERT, UPDATE, DELETE, WHERE, JOIN, query, manipulasi data

---

## 1. Pengantar SQL DML

### 1.1 Apa itu DML?

DML (Data Manipulation Language) adalah subset SQL yang digunakan untuk memanipulasi data dalam tabel database. DML fokus pada operasi CRUD (Create, Read, Update, Delete).

```
OPERASI DML

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                         DML OPERATIONS                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   │   │
│  │   │  INSERT  │   │  SELECT  │   │  UPDATE  │   │  DELETE  │   │   │
│  │   │          │   │          │   │          │   │          │   │   │
│  │   │  Create  │   │   Read   │   │  Update  │   │  Delete  │   │   │
│  │   │    (C)   │   │    (R)   │   │    (U)   │   │    (D)   │   │   │
│  │   └──────────┘   └──────────┘   └──────────┘   └──────────┘   │   │
│  │                                                                 │   │
│  │   Tambah data    Ambil data    Ubah data     Hapus data        │   │
│  │   baru           yang ada      yang ada      yang ada          │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KARAKTERISTIK DML:                                                     │
│  • Bekerja dengan DATA (bukan struktur)                                │
│  • Bisa di-ROLLBACK (dalam transaksi)                                  │
│  • Mempengaruhi isi tabel, bukan skema                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. INSERT - Menambah Data

### 2.1 Syntax Dasar INSERT

```sql
-- INSERT: Menambah baris baru ke tabel

-- Syntax 1: Tentukan semua kolom
INSERT INTO nama_tabel (kolom1, kolom2, kolom3)
VALUES (nilai1, nilai2, nilai3);

-- Syntax 2: Tanpa nama kolom (harus urut sesuai struktur tabel)
INSERT INTO nama_tabel
VALUES (nilai1, nilai2, nilai3, nilai4);

-- Contoh praktis
INSERT INTO mahasiswa (nim, nama, email, angkatan)
VALUES ('12345001', 'Ahmad Fauzi', 'ahmad@email.com', 2024);

-- Insert dengan DEFAULT dan NULL
INSERT INTO mahasiswa (nim, nama, email, angkatan, status)
VALUES ('12345002', 'Siti Aminah', NULL, 2024, DEFAULT);
```

### 2.2 INSERT Multiple Rows

```sql
-- Insert banyak baris sekaligus (lebih efisien)
INSERT INTO mahasiswa (nim, nama, email, angkatan)
VALUES 
    ('12345003', 'Budi Santoso', 'budi@email.com', 2024),
    ('12345004', 'Citra Dewi', 'citra@email.com', 2024),
    ('12345005', 'Dian Permata', 'dian@email.com', 2024),
    ('12345006', 'Eko Prasetyo', 'eko@email.com', 2023);

-- Insert dari SELECT (copy data)
INSERT INTO mahasiswa_backup (nim, nama, email)
SELECT nim, nama, email
FROM mahasiswa
WHERE angkatan = 2024;

-- Insert dengan ON DUPLICATE KEY UPDATE (MySQL)
INSERT INTO produk (id, nama, stok)
VALUES (1, 'Laptop', 10)
ON DUPLICATE KEY UPDATE stok = stok + 10;

-- Insert IGNORE (abaikan error duplikat)
INSERT IGNORE INTO mahasiswa (nim, nama)
VALUES ('12345001', 'Nama Baru');  -- Diabaikan jika nim sudah ada
```

---

## 3. SELECT - Mengambil Data

### 3.1 Syntax Dasar SELECT

```sql
-- SELECT: Mengambil data dari tabel

-- Syntax dasar
SELECT kolom1, kolom2, ...
FROM nama_tabel
WHERE kondisi
ORDER BY kolom
LIMIT jumlah;

-- Mengambil semua kolom
SELECT * FROM mahasiswa;

-- Mengambil kolom tertentu
SELECT nim, nama, email FROM mahasiswa;

-- Dengan alias kolom
SELECT 
    nim AS 'NIM Mahasiswa',
    nama AS 'Nama Lengkap',
    angkatan AS 'Tahun Masuk'
FROM mahasiswa;

-- Distinct (nilai unik)
SELECT DISTINCT angkatan FROM mahasiswa;
SELECT DISTINCT jurusan, angkatan FROM mahasiswa;
```

### 3.2 WHERE Clause - Filter Data

```sql
-- WHERE: Filter berdasarkan kondisi

-- Operator perbandingan
SELECT * FROM mahasiswa WHERE angkatan = 2024;
SELECT * FROM mahasiswa WHERE angkatan > 2020;
SELECT * FROM mahasiswa WHERE angkatan >= 2022;
SELECT * FROM mahasiswa WHERE angkatan <> 2023;  -- Tidak sama dengan
SELECT * FROM mahasiswa WHERE angkatan != 2023;  -- Alternatif

-- Operator logika
SELECT * FROM mahasiswa 
WHERE angkatan = 2024 AND jurusan = 'TI';

SELECT * FROM mahasiswa 
WHERE angkatan = 2024 OR angkatan = 2023;

SELECT * FROM mahasiswa 
WHERE NOT status = 'lulus';

-- Kombinasi dengan parentheses
SELECT * FROM mahasiswa 
WHERE (angkatan = 2024 OR angkatan = 2023) 
  AND jurusan = 'TI';

-- BETWEEN (range inklusif)
SELECT * FROM mahasiswa WHERE angkatan BETWEEN 2020 AND 2024;
SELECT * FROM nilai WHERE nilai_angka BETWEEN 70 AND 100;

-- IN (daftar nilai)
SELECT * FROM mahasiswa WHERE angkatan IN (2022, 2023, 2024);
SELECT * FROM mahasiswa WHERE jurusan IN ('TI', 'SI', 'MI');

-- NOT IN
SELECT * FROM mahasiswa WHERE status NOT IN ('lulus', 'do');
```

### 3.3 LIKE dan Pattern Matching

```sql
-- LIKE: Pattern matching untuk string

-- % = 0 atau lebih karakter apapun
SELECT * FROM mahasiswa WHERE nama LIKE 'A%';      -- Mulai dengan A
SELECT * FROM mahasiswa WHERE nama LIKE '%i';       -- Akhiri dengan i
SELECT * FROM mahasiswa WHERE nama LIKE '%mad%';    -- Mengandung 'mad'
SELECT * FROM mahasiswa WHERE email LIKE '%@gmail.com';

-- _ = tepat 1 karakter apapun
SELECT * FROM mahasiswa WHERE nim LIKE '12345___';  -- 12345 + 3 char
SELECT * FROM mahasiswa WHERE nama LIKE '_udi';     -- ?udi (Budi, Rudi, dst)

-- Kombinasi
SELECT * FROM mahasiswa WHERE nama LIKE 'A___%';    -- A + minimal 3 char

-- NOT LIKE
SELECT * FROM mahasiswa WHERE email NOT LIKE '%@yahoo%';

-- ESCAPE character (jika perlu cari % atau _)
SELECT * FROM produk WHERE diskon LIKE '10\%' ESCAPE '\';
```

### 3.4 NULL Handling

```sql
-- IS NULL dan IS NOT NULL

-- Cek NULL (BUKAN = NULL!)
SELECT * FROM mahasiswa WHERE email IS NULL;
SELECT * FROM mahasiswa WHERE alamat IS NULL;

-- Cek NOT NULL
SELECT * FROM mahasiswa WHERE email IS NOT NULL;

-- COALESCE: Nilai default jika NULL
SELECT 
    nama,
    COALESCE(email, 'Tidak ada email') AS email,
    COALESCE(telepon, alamat, 'Tidak ada kontak') AS kontak
FROM mahasiswa;

-- IFNULL (MySQL) / NVL (Oracle)
SELECT nama, IFNULL(email, '-') AS email FROM mahasiswa;

-- NULLIF: Return NULL jika kedua nilai sama
SELECT NULLIF(nilai1, nilai2) FROM tabel;  -- NULL jika nilai1 = nilai2
```

### 3.5 ORDER BY - Pengurutan

```sql
-- ORDER BY: Mengurutkan hasil

-- Ascending (default)
SELECT * FROM mahasiswa ORDER BY nama;
SELECT * FROM mahasiswa ORDER BY nama ASC;

-- Descending
SELECT * FROM mahasiswa ORDER BY angkatan DESC;

-- Multiple column sorting
SELECT * FROM mahasiswa 
ORDER BY angkatan DESC, nama ASC;

-- Order by column position
SELECT nim, nama, angkatan FROM mahasiswa
ORDER BY 3 DESC, 2 ASC;  -- 3=angkatan, 2=nama

-- Order by expression
SELECT nama, tanggal_lahir,
       YEAR(CURDATE()) - YEAR(tanggal_lahir) AS umur
FROM mahasiswa
ORDER BY umur DESC;

-- NULLS handling
SELECT * FROM mahasiswa ORDER BY email NULLS LAST;   -- PostgreSQL
SELECT * FROM mahasiswa ORDER BY ISNULL(email), email; -- MySQL workaround
```

### 3.6 LIMIT dan OFFSET

```sql
-- LIMIT: Membatasi jumlah hasil

-- Ambil N baris pertama
SELECT * FROM mahasiswa LIMIT 10;

-- OFFSET: Lewati N baris pertama
SELECT * FROM mahasiswa LIMIT 10 OFFSET 20;  -- Skip 20, ambil 10

-- Syntax alternatif MySQL
SELECT * FROM mahasiswa LIMIT 20, 10;  -- LIMIT offset, count

-- Pagination (halaman)
-- Halaman 1 (item 1-10)
SELECT * FROM mahasiswa ORDER BY nim LIMIT 10 OFFSET 0;

-- Halaman 2 (item 11-20)
SELECT * FROM mahasiswa ORDER BY nim LIMIT 10 OFFSET 10;

-- Halaman N
-- OFFSET = (page - 1) * items_per_page
SELECT * FROM mahasiswa 
ORDER BY nim 
LIMIT 10 OFFSET 30;  -- Halaman 4

-- Top N per group (MySQL 8+)
SELECT * FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY jurusan ORDER BY ipk DESC) as rn
    FROM mahasiswa
) ranked
WHERE rn <= 3;  -- Top 3 per jurusan
```

---

## 4. UPDATE - Mengubah Data

### 4.1 Syntax Dasar UPDATE

```sql
-- UPDATE: Mengubah data yang sudah ada

-- Syntax dasar
UPDATE nama_tabel
SET kolom1 = nilai1, kolom2 = nilai2
WHERE kondisi;

-- PENTING: Selalu gunakan WHERE!
-- Tanpa WHERE, SEMUA baris akan ter-update!

-- Contoh update satu kolom
UPDATE mahasiswa
SET email = 'ahmad.new@email.com'
WHERE nim = '12345001';

-- Update multiple kolom
UPDATE mahasiswa
SET 
    email = 'ahmad.fauzi@email.com',
    alamat = 'Jakarta Selatan',
    status = 'aktif'
WHERE nim = '12345001';

-- Update dengan operasi
UPDATE produk
SET stok = stok - 5
WHERE id = 101;

UPDATE produk
SET harga = harga * 1.1  -- Naik 10%
WHERE kategori = 'elektronik';
```

### 4.2 UPDATE dengan Kondisi Kompleks

```sql
-- Update dengan multiple kondisi
UPDATE mahasiswa
SET status = 'lulus'
WHERE angkatan <= 2020 AND ipk >= 2.5;

-- Update dengan IN
UPDATE mahasiswa
SET status = 'cuti'
WHERE nim IN ('12345001', '12345002', '12345003');

-- Update dengan subquery
UPDATE mahasiswa
SET status = 'berprestasi'
WHERE nim IN (
    SELECT nim FROM nilai
    GROUP BY nim
    HAVING AVG(nilai_angka) >= 90
);

-- Update dengan CASE
UPDATE mahasiswa
SET status = CASE
    WHEN ipk >= 3.5 THEN 'cumlaude'
    WHEN ipk >= 3.0 THEN 'sangat memuaskan'
    WHEN ipk >= 2.5 THEN 'memuaskan'
    ELSE 'cukup'
END
WHERE angkatan = 2020;

-- Update JOIN (MySQL)
UPDATE mahasiswa m
JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan
SET m.fakultas = j.fakultas
WHERE j.fakultas IS NOT NULL;
```

---

## 5. DELETE - Menghapus Data

### 5.1 Syntax Dasar DELETE

```sql
-- DELETE: Menghapus baris dari tabel

-- Syntax dasar
DELETE FROM nama_tabel
WHERE kondisi;

-- PENTING: Selalu gunakan WHERE!
-- Tanpa WHERE, SEMUA data dihapus!

-- Hapus baris tertentu
DELETE FROM mahasiswa WHERE nim = '12345001';

-- Hapus dengan kondisi
DELETE FROM mahasiswa 
WHERE status = 'do' AND angkatan < 2015;

-- Hapus dengan IN
DELETE FROM nilai
WHERE nim IN ('12345001', '12345002');

-- Hapus semua data (hati-hati!)
DELETE FROM log_aktivitas;  -- Hapus semua, tapi struktur tetap

-- Perbedaan DELETE vs TRUNCATE
DELETE FROM tabel;    -- Logged, bisa rollback, trigger jalan
TRUNCATE TABLE tabel; -- Tidak logged, tidak bisa rollback, lebih cepat
```

### 5.2 DELETE dengan Subquery dan JOIN

```sql
-- Delete dengan subquery
DELETE FROM mahasiswa
WHERE nim NOT IN (
    SELECT DISTINCT nim FROM nilai
);  -- Hapus mahasiswa yang tidak punya nilai

-- Delete dengan EXISTS
DELETE FROM mahasiswa m
WHERE NOT EXISTS (
    SELECT 1 FROM nilai n WHERE n.nim = m.nim
);

-- Delete JOIN (MySQL)
DELETE m
FROM mahasiswa m
JOIN alumni a ON m.nim = a.nim
WHERE a.tahun_lulus < 2010;

-- Delete dengan LIMIT (hapus batch)
DELETE FROM log_aktivitas
WHERE created_at < '2023-01-01'
LIMIT 1000;  -- Hapus 1000 baris per batch

-- Safe delete mode (MySQL Workbench)
SET SQL_SAFE_UPDATES = 0;  -- Disable safe mode
DELETE FROM tabel WHERE kondisi;
SET SQL_SAFE_UPDATES = 1;  -- Enable kembali
```

---

## 6. JOIN - Menggabungkan Tabel

### 6.1 Konsep JOIN

```
KONSEP JOIN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JOIN = Menggabungkan data dari 2 atau lebih tabel berdasarkan         │
│         kolom yang berhubungan (biasanya FK-PK)                        │
│                                                                         │
│  MAHASISWA              JURUSAN                                         │
│  ┌────────┬─────────┐   ┌─────────┬──────────────┐                     │
│  │  NIM   │KODE_JUR │   │KODE_JUR │ NAMA_JURUSAN │                     │
│  ├────────┼─────────┤   ├─────────┼──────────────┤                     │
│  │  001   │   TI    │   │   TI    │ Teknik Inform│                     │
│  │  002   │   SI    │   │   SI    │ Sistem Inform│                     │
│  │  003   │   TI    │   │   MI    │ Manaj. Inform│                     │
│  └────────┴─────────┘   └─────────┴──────────────┘                     │
│       │                       │                                         │
│       └───────────JOIN────────┘                                         │
│                   ↓                                                     │
│  HASIL JOIN                                                             │
│  ┌────────┬─────────┬──────────────┐                                   │
│  │  NIM   │KODE_JUR │ NAMA_JURUSAN │                                   │
│  ├────────┼─────────┼──────────────┤                                   │
│  │  001   │   TI    │ Teknik Inform│                                   │
│  │  002   │   SI    │ Sistem Inform│                                   │
│  │  003   │   TI    │ Teknik Inform│                                   │
│  └────────┴─────────┴──────────────┘                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Jenis-Jenis JOIN

```
TIPE JOIN VISUALISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Tabel A          Tabel B                                               │
│  ┌─────┐          ┌─────┐                                               │
│  │     │          │     │                                               │
│  │  A  │          │  B  │                                               │
│  │     │          │     │                                               │
│  └─────┘          └─────┘                                               │
│                                                                         │
│  1. INNER JOIN              2. LEFT JOIN             3. RIGHT JOIN      │
│     ┌───┬───┐                  ┌───────┬───┐            ┌───┬───────┐   │
│     │   │███│                  │███████│███│            │███│███████│   │
│     │ A │███│ B                │███ A ███│ B            │ A │███ B ███│   │
│     │   │███│                  │███████│███│            │███│███████│   │
│     └───┴───┘                  └───────┴───┘            └───┴───────┘   │
│     Irisan saja                A + irisan               B + irisan      │
│                                                                         │
│  4. FULL OUTER JOIN         5. CROSS JOIN                               │
│     ┌───────────────┐          A × B                                    │
│     │███████████████│          Semua kombinasi                          │
│     │███ A ███ B ███│          (Cartesian product)                      │
│     │███████████████│                                                   │
│     └───────────────┘                                                   │
│     Semua dari A dan B                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.3 INNER JOIN

```sql
-- INNER JOIN: Hanya baris yang cocok di KEDUA tabel

-- Syntax eksplisit (recommended)
SELECT m.nim, m.nama, j.nama_jurusan
FROM mahasiswa m
INNER JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan;

-- Syntax implisit (old style, hindari)
SELECT m.nim, m.nama, j.nama_jurusan
FROM mahasiswa m, jurusan j
WHERE m.kode_jurusan = j.kode_jurusan;

-- JOIN keyword = INNER JOIN (default)
SELECT m.nim, m.nama, j.nama_jurusan
FROM mahasiswa m
JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan;

-- USING (jika nama kolom sama)
SELECT nim, nama, nama_jurusan
FROM mahasiswa
JOIN jurusan USING (kode_jurusan);

-- Multiple INNER JOIN
SELECT 
    m.nim,
    m.nama,
    mk.nama_mk,
    n.nilai_huruf
FROM nilai n
INNER JOIN mahasiswa m ON n.nim = m.nim
INNER JOIN mata_kuliah mk ON n.kode_mk = mk.kode_mk;
```

### 6.4 LEFT JOIN dan RIGHT JOIN

```sql
-- LEFT JOIN: Semua baris dari tabel KIRI + yang cocok dari kanan

SELECT m.nim, m.nama, n.nilai_huruf
FROM mahasiswa m
LEFT JOIN nilai n ON m.nim = n.nim;
-- Mahasiswa tanpa nilai akan muncul dengan NULL di kolom nilai

-- Mencari yang TIDAK ADA di tabel kanan
SELECT m.nim, m.nama
FROM mahasiswa m
LEFT JOIN nilai n ON m.nim = n.nim
WHERE n.nim IS NULL;  -- Mahasiswa yang belum punya nilai

-- RIGHT JOIN: Semua baris dari tabel KANAN + yang cocok dari kiri
SELECT m.nim, m.nama, j.nama_jurusan
FROM mahasiswa m
RIGHT JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan;
-- Semua jurusan muncul, termasuk yang tidak ada mahasiswanya

-- Catatan: LEFT JOIN lebih umum digunakan
-- RIGHT JOIN bisa ditulis ulang sebagai LEFT JOIN dengan urutan tabel terbalik
```

### 6.5 FULL OUTER JOIN dan CROSS JOIN

```sql
-- FULL OUTER JOIN: Semua baris dari KEDUA tabel
-- (MySQL tidak support langsung, gunakan UNION)

-- PostgreSQL / SQL Server
SELECT m.nim, m.nama, j.nama_jurusan
FROM mahasiswa m
FULL OUTER JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan;

-- MySQL equivalent dengan UNION
SELECT m.nim, m.nama, j.nama_jurusan
FROM mahasiswa m
LEFT JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan
UNION
SELECT m.nim, m.nama, j.nama_jurusan
FROM mahasiswa m
RIGHT JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan;

-- CROSS JOIN: Cartesian Product (semua kombinasi)
SELECT m.nama, mk.nama_mk
FROM mahasiswa m
CROSS JOIN mata_kuliah mk;
-- Jika mahasiswa=100, mk=50 → hasil=5000 baris

-- Implicit CROSS JOIN
SELECT m.nama, mk.nama_mk
FROM mahasiswa m, mata_kuliah mk;
```

### 6.6 Self JOIN

```sql
-- SELF JOIN: Tabel join dengan dirinya sendiri

-- Contoh: Hierarki karyawan (supervisor)
CREATE TABLE karyawan (
    id INT PRIMARY KEY,
    nama VARCHAR(100),
    supervisor_id INT
);

-- Cari nama supervisor
SELECT 
    k.nama AS karyawan,
    s.nama AS supervisor
FROM karyawan k
LEFT JOIN karyawan s ON k.supervisor_id = s.id;

-- Contoh: Cari mahasiswa 1 jurusan
SELECT 
    m1.nama AS mahasiswa1,
    m2.nama AS mahasiswa2
FROM mahasiswa m1
JOIN mahasiswa m2 ON m1.kode_jurusan = m2.kode_jurusan
WHERE m1.nim < m2.nim;  -- Hindari duplikat dan self-match
```

---

## 7. Operator dan Fungsi

### 7.1 Operator Aritmatika

```sql
-- Operator aritmatika dalam SELECT
SELECT 
    nama,
    harga,
    qty,
    harga * qty AS total,
    harga * qty * 0.1 AS ppn,
    harga * qty * 1.1 AS grand_total
FROM detail_pesanan;

-- Operator: + - * / % (modulo)
SELECT 10 + 5;   -- 15
SELECT 10 - 5;   -- 5
SELECT 10 * 5;   -- 50
SELECT 10 / 3;   -- 3.3333
SELECT 10 % 3;   -- 1 (sisa bagi)
SELECT 10 DIV 3; -- 3 (pembagian integer, MySQL)
```

### 7.2 Fungsi String

```sql
-- Fungsi manipulasi string
SELECT CONCAT(nama_depan, ' ', nama_belakang) AS nama_lengkap FROM user;
SELECT CONCAT_WS(' ', nama_depan, nama_tengah, nama_belakang) FROM user;

SELECT UPPER(nama) FROM mahasiswa;          -- AHMAD FAUZI
SELECT LOWER(email) FROM mahasiswa;         -- ahmad@email.com
SELECT LENGTH(nama) FROM mahasiswa;         -- Panjang string
SELECT CHAR_LENGTH(nama) FROM mahasiswa;    -- Jumlah karakter

SELECT LEFT(nama, 5) FROM mahasiswa;        -- 5 karakter pertama
SELECT RIGHT(nim, 3) FROM mahasiswa;        -- 3 karakter terakhir
SELECT SUBSTRING(nim, 1, 4) FROM mahasiswa; -- Karakter 1-4
SELECT SUBSTR(nama, 3) FROM mahasiswa;      -- Mulai karakter ke-3

SELECT TRIM('  hello  ');                   -- 'hello'
SELECT LTRIM('  hello');                    -- 'hello'
SELECT RTRIM('hello  ');                    -- 'hello'

SELECT REPLACE(email, '@gmail.com', '@univ.ac.id') FROM mahasiswa;
SELECT REVERSE(nama) FROM mahasiswa;
SELECT REPEAT('*', 5);                      -- '*****'
```

### 7.3 Fungsi Tanggal dan Waktu

```sql
-- Fungsi tanggal/waktu
SELECT NOW();                -- 2024-12-13 14:30:45
SELECT CURDATE();            -- 2024-12-13
SELECT CURTIME();            -- 14:30:45

SELECT YEAR(tanggal_lahir) FROM mahasiswa;
SELECT MONTH(tanggal_lahir) FROM mahasiswa;
SELECT DAY(tanggal_lahir) FROM mahasiswa;
SELECT DAYNAME(tanggal_lahir) FROM mahasiswa;  -- Friday

SELECT DATE_FORMAT(tanggal_lahir, '%d-%m-%Y') FROM mahasiswa;  -- 13-12-2024
SELECT DATE_FORMAT(NOW(), '%W, %d %M %Y');  -- Friday, 13 December 2024

SELECT DATE_ADD(NOW(), INTERVAL 7 DAY);     -- Tambah 7 hari
SELECT DATE_SUB(NOW(), INTERVAL 1 MONTH);   -- Kurang 1 bulan
SELECT DATEDIFF('2024-12-31', '2024-01-01'); -- Selisih hari (364)
SELECT TIMESTAMPDIFF(YEAR, tanggal_lahir, NOW()) AS umur FROM mahasiswa;
```

### 7.4 Fungsi Kondisional

```sql
-- IF (MySQL)
SELECT nama, IF(ipk >= 3.0, 'Lulus', 'Tidak Lulus') AS status
FROM mahasiswa;

-- CASE WHEN (standar SQL)
SELECT 
    nama,
    ipk,
    CASE 
        WHEN ipk >= 3.5 THEN 'A'
        WHEN ipk >= 3.0 THEN 'B'
        WHEN ipk >= 2.5 THEN 'C'
        WHEN ipk >= 2.0 THEN 'D'
        ELSE 'E'
    END AS grade
FROM mahasiswa;

-- CASE simple form
SELECT 
    nama,
    status,
    CASE status
        WHEN 'aktif' THEN 'Mahasiswa Aktif'
        WHEN 'cuti' THEN 'Sedang Cuti'
        WHEN 'lulus' THEN 'Alumni'
        ELSE 'Status Tidak Diketahui'
    END AS keterangan
FROM mahasiswa;
```

---

## 8. Subquery

### 8.1 Subquery di WHERE

```sql
-- Subquery: Query di dalam query

-- Scalar subquery (hasil 1 nilai)
SELECT * FROM mahasiswa
WHERE ipk > (SELECT AVG(ipk) FROM mahasiswa);

-- Subquery dengan IN
SELECT * FROM mahasiswa
WHERE kode_jurusan IN (
    SELECT kode_jurusan FROM jurusan WHERE fakultas = 'FILKOM'
);

-- Subquery dengan EXISTS
SELECT * FROM mahasiswa m
WHERE EXISTS (
    SELECT 1 FROM nilai n 
    WHERE n.nim = m.nim AND n.nilai_huruf = 'A'
);

-- NOT EXISTS
SELECT * FROM mata_kuliah mk
WHERE NOT EXISTS (
    SELECT 1 FROM nilai n WHERE n.kode_mk = mk.kode_mk
);  -- MK yang belum ada nilainya

-- Subquery dengan comparison operators
SELECT * FROM produk
WHERE harga > ALL (SELECT harga FROM produk WHERE kategori = 'aksesoris');

SELECT * FROM produk
WHERE harga > ANY (SELECT harga FROM produk WHERE kategori = 'aksesoris');
```

### 8.2 Subquery di FROM dan SELECT

```sql
-- Subquery di FROM (Derived Table)
SELECT jurusan, rata_ipk
FROM (
    SELECT kode_jurusan AS jurusan, AVG(ipk) AS rata_ipk
    FROM mahasiswa
    GROUP BY kode_jurusan
) AS summary
WHERE rata_ipk > 3.0;

-- Subquery di SELECT (Scalar Subquery)
SELECT 
    m.nim,
    m.nama,
    (SELECT COUNT(*) FROM nilai n WHERE n.nim = m.nim) AS total_mk,
    (SELECT AVG(nilai_angka) FROM nilai n WHERE n.nim = m.nim) AS rata_nilai
FROM mahasiswa m;

-- Correlated Subquery
SELECT m.nim, m.nama, m.ipk
FROM mahasiswa m
WHERE m.ipk > (
    SELECT AVG(m2.ipk) 
    FROM mahasiswa m2 
    WHERE m2.kode_jurusan = m.kode_jurusan
);  -- IPK di atas rata-rata jurusannya
```

---

## 9. Contoh Query Kompleks

```sql
-- CONTOH QUERY SISTEM AKADEMIK

-- 1. Transkrip nilai mahasiswa
SELECT 
    m.nim,
    m.nama,
    mk.kode_mk,
    mk.nama_mk,
    mk.sks,
    n.nilai_angka,
    n.nilai_huruf,
    CASE n.nilai_huruf
        WHEN 'A' THEN 4.0
        WHEN 'B' THEN 3.0
        WHEN 'C' THEN 2.0
        WHEN 'D' THEN 1.0
        ELSE 0.0
    END * mk.sks AS bobot
FROM mahasiswa m
JOIN nilai n ON m.nim = n.nim
JOIN mata_kuliah mk ON n.kode_mk = mk.kode_mk
WHERE m.nim = '12345001'
ORDER BY mk.semester, mk.kode_mk;

-- 2. Hitung IPK
SELECT 
    m.nim,
    m.nama,
    SUM(mk.sks) AS total_sks,
    SUM(
        CASE n.nilai_huruf
            WHEN 'A' THEN 4.0
            WHEN 'B' THEN 3.0
            WHEN 'C' THEN 2.0
            WHEN 'D' THEN 1.0
            ELSE 0.0
        END * mk.sks
    ) / SUM(mk.sks) AS ipk
FROM mahasiswa m
JOIN nilai n ON m.nim = n.nim
JOIN mata_kuliah mk ON n.kode_mk = mk.kode_mk
GROUP BY m.nim, m.nama
ORDER BY ipk DESC;

-- 3. Mahasiswa terbaik per jurusan
WITH ranked AS (
    SELECT 
        m.nim,
        m.nama,
        j.nama_jurusan,
        m.ipk,
        RANK() OVER (PARTITION BY m.kode_jurusan ORDER BY m.ipk DESC) as rn
    FROM mahasiswa m
    JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan
    WHERE m.status = 'aktif'
)
SELECT nim, nama, nama_jurusan, ipk
FROM ranked
WHERE rn = 1;
```

---

## 10. Latihan

### Latihan 1: SELECT Dasar
Tulis query untuk:
1. Tampilkan semua mahasiswa angkatan 2024
2. Tampilkan nama dan email mahasiswa yang emailnya mengandung "gmail"
3. Tampilkan 5 mahasiswa dengan IPK tertinggi

### Latihan 2: JOIN
Tulis query untuk:
1. Tampilkan nama mahasiswa beserta nama jurusannya
2. Tampilkan daftar mata kuliah yang belum ada nilainya
3. Tampilkan transkrip nilai lengkap untuk NIM tertentu

### Latihan 3: INSERT, UPDATE, DELETE
1. Tambahkan 3 mahasiswa baru
2. Update status menjadi 'lulus' untuk angkatan <= 2020 dengan IPK >= 2.5
3. Hapus nilai dengan grade 'E'

---

## 11. Ringkasan

```
RINGKASAN SQL DML

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OPERASI DML                                                            │
│  ┌──────────┬─────────────────────────────────────────────────────┐    │
│  │ INSERT   │ Menambah data baru ke tabel                         │    │
│  │ SELECT   │ Mengambil/membaca data dari tabel                   │    │
│  │ UPDATE   │ Mengubah data yang sudah ada                        │    │
│  │ DELETE   │ Menghapus data dari tabel                           │    │
│  └──────────┴─────────────────────────────────────────────────────┘    │
│                                                                         │
│  KLAUSA PENTING SELECT                                                 │
│  • WHERE    - Filter baris berdasarkan kondisi                         │
│  • ORDER BY - Mengurutkan hasil (ASC/DESC)                            │
│  • LIMIT    - Membatasi jumlah hasil                                  │
│  • GROUP BY - Mengelompokkan untuk agregasi                           │
│  • HAVING   - Filter setelah agregasi                                 │
│                                                                         │
│  JENIS JOIN                                                            │
│  • INNER JOIN - Hanya baris yang cocok di kedua tabel                 │
│  • LEFT JOIN  - Semua dari kiri + yang cocok dari kanan               │
│  • RIGHT JOIN - Semua dari kanan + yang cocok dari kiri               │
│  • FULL JOIN  - Semua dari kedua tabel                                │
│  • CROSS JOIN - Semua kombinasi (Cartesian product)                   │
│                                                                         │
│  TIPS PENTING                                                          │
│  • Selalu gunakan WHERE pada UPDATE dan DELETE                        │
│  • Gunakan alias untuk readability                                    │
│  • Prefer explicit JOIN syntax                                        │
│  • Test query dengan SELECT sebelum UPDATE/DELETE                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. MySQL 8.0 Reference Manual - Data Manipulation Statements
2. PostgreSQL Documentation - Queries
3. W3Schools SQL Tutorial
4. SQLZoo - Interactive SQL Tutorial
5. LeetCode Database Problems
