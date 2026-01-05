# Indexing dan Query Optimization
**Persona:** Dr. Maya Pradipta, S.Kom., M.T.
**Mata Kuliah:** Analisis dan Desain Basis Data
**SKS:**3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** index, B-tree, hash index, query optimization, EXPLAIN, execution plan, performance tuning, query plan

---

## 1. Pengantar Indexing

### 1.1 Apa itu Index?

Index adalah struktur data yang mempercepat operasi pencarian data dalam tabel, mirip dengan indeks di belakang buku.

```
KONSEP INDEX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ANALOGI: INDEX SEPERTI INDEKS DI BUKU                                 │
│                                                                         │
│  Tanpa Index:                                                           │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Untuk mencari kata "Database", harus baca dari halaman 1      │    │
│  │  sampai akhir (Full Table Scan)                                │    │
│  │  Waktu: O(n) - linear                                          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  Dengan Index:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Lihat indeks di belakang buku:                                │    │
│  │  "Database .... halaman 45, 78, 123"                           │    │
│  │  Langsung ke halaman yang tepat!                               │    │
│  │  Waktu: O(log n) - logaritmik                                  │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  INDEX = Struktur data terpisah yang menyimpan                   │ │
│  │          pointer ke lokasi data sebenarnya                       │ │
│  │                                                                   │ │
│  │  Trade-off:                                                       │ │
│  │  ✓ SELECT lebih cepat                                            │ │
│  │  ✗ INSERT/UPDATE/DELETE lebih lambat (harus update index)        │ │
│  │  ✗ Membutuhkan storage tambahan                                  │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Kapan Menggunakan Index

```
KAPAN MENGGUNAKAN INDEX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ✓ GUNAKAN INDEX PADA:                                                 │
│  ───────────────────────                                                │
│  • PRIMARY KEY (otomatis ter-index)                                    │
│  • FOREIGN KEY (untuk JOIN yang cepat)                                 │
│  • Kolom yang sering di WHERE clause                                   │
│  • Kolom yang sering di ORDER BY                                       │
│  • Kolom yang sering di JOIN                                           │
│  • Kolom dengan HIGH CARDINALITY (banyak nilai unik)                   │
│    Contoh: email, username, nomor_telepon                              │
│                                                                         │
│  ✗ HINDARI INDEX PADA:                                                 │
│  ─────────────────────────                                             │
│  • Tabel kecil (< 1000 baris) - scan lebih cepat                       │
│  • Kolom yang sering di-UPDATE                                         │
│  • Kolom dengan LOW CARDINALITY (sedikit nilai unik)                   │
│    Contoh: jenis_kelamin (L/P), status (aktif/nonaktif)                │
│  • Kolom dengan banyak NULL                                            │
│  • Tabel yang lebih banyak INSERT daripada SELECT                      │
│                                                                         │
│  RULE OF THUMB:                                                         │
│  • Index kolom yang selectivity-nya tinggi (> 5-10%)                   │
│  • Selectivity = Jumlah nilai unik / Total baris                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Jenis-Jenis Index

### 2.1 B-Tree Index (Default)

```
B-TREE INDEX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  B-Tree = Balanced Tree, struktur index paling umum                    │
│  Default di MySQL (InnoDB), PostgreSQL, Oracle                         │
│                                                                         │
│  STRUKTUR B-TREE:                                                       │
│                                                                         │
│                        ┌───────────────┐                                │
│                        │   50 | 100    │  ← Root Node                  │
│                        └───────────────┘                                │
│                       /       |        \                                │
│              ┌───────┐   ┌───────┐   ┌───────┐                         │
│              │10|25|40│  │60|75|90│  │110|150│  ← Internal Nodes       │
│              └───────┘   └───────┘   └───────┘                         │
│             /  |  |  \    / | | \      / | \                           │
│           ┌─┐┌─┐┌─┐┌─┐ ┌─┐┌─┐┌─┐┌─┐  ┌─┐┌─┐┌─┐  ← Leaf Nodes           │
│           │5││15│...     ... data pointers ...                         │
│                                                                         │
│  KEUNGGULAN B-TREE:                                                    │
│  • Multi-purpose: =, <, >, <=, >=, BETWEEN, LIKE 'abc%'               │
│  • Balanced: O(log n) untuk semua operasi                              │
│  • Ordered: Mendukung ORDER BY tanpa sorting                          │
│  • Range queries: Efisien untuk pencarian range                        │
│                                                                         │
│  CONTOH QUERY YANG EFISIEN:                                            │
│  WHERE id = 100                                                         │
│  WHERE id BETWEEN 50 AND 150                                           │
│  WHERE nama LIKE 'Ahmad%'                                              │
│  ORDER BY id                                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Hash Index

```
HASH INDEX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Hash Index menggunakan fungsi hash untuk mapping                      │
│  Sangat cepat untuk equality search (=)                                │
│                                                                         │
│  CARA KERJA:                                                            │
│                                                                         │
│  Key: "Ahmad"  ──→  hash("Ahmad") = 4  ──→ Bucket[4] ──→ Data          │
│  Key: "Budi"   ──→  hash("Budi") = 7   ──→ Bucket[7] ──→ Data          │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Bucket 0: empty                                               │    │
│  │  Bucket 1: → [id:5, Ahmad] → [id:12, Ali]                      │    │
│  │  Bucket 2: empty                                               │    │
│  │  Bucket 3: → [id:8, Budi]                                      │    │
│  │  ...                                                           │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  KEUNGGULAN:                                                           │
│  • O(1) untuk exact match (sangat cepat)                               │
│  • Ideal untuk lookup by key                                           │
│                                                                         │
│  KETERBATASAN:                                                         │
│  • Hanya untuk operator = (equality)                                   │
│  • TIDAK bisa untuk: <, >, BETWEEN, ORDER BY, LIKE                    │
│  • Tidak support range queries                                         │
│                                                                         │
│  -- MySQL Memory engine                                                 │
│  CREATE INDEX idx_hash ON tabel(kolom) USING HASH;                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Jenis Index Lainnya

```sql
-- FULL-TEXT INDEX
-- Untuk pencarian teks dalam dokumen/artikel

CREATE FULLTEXT INDEX idx_ft_content ON artikel(judul, konten);

SELECT * FROM artikel
WHERE MATCH(judul, konten) AGAINST('database mysql' IN NATURAL LANGUAGE MODE);

-- SPATIAL INDEX (R-Tree)
-- Untuk data geografis/geometri

CREATE SPATIAL INDEX idx_lokasi ON toko(koordinat);

SELECT * FROM toko
WHERE ST_Contains(area_layanan, ST_GeomFromText('POINT(106.8 -6.2)'));

-- BITMAP INDEX (Oracle, PostgreSQL)
-- Untuk kolom dengan low cardinality

CREATE BITMAP INDEX idx_status ON pesanan(status);
-- Efisien untuk: WHERE status = 'pending' AND kategori = 'elektronik'

-- PARTIAL/FILTERED INDEX (PostgreSQL)
-- Index hanya untuk subset data

CREATE INDEX idx_aktif ON mahasiswa(nim) WHERE status = 'aktif';
-- Lebih kecil, lebih cepat untuk query dengan status aktif
```

---

## 3. Membuat dan Mengelola Index

### 3.1 Syntax CREATE INDEX

```sql
-- INDEX DASAR
CREATE INDEX idx_nama ON mahasiswa(nama);

-- UNIQUE INDEX
CREATE UNIQUE INDEX idx_email ON mahasiswa(email);

-- COMPOSITE INDEX (Multi-column)
CREATE INDEX idx_jurusan_angkatan ON mahasiswa(kode_jurusan, angkatan);

-- Index dengan urutan (ASC/DESC)
CREATE INDEX idx_created ON pesanan(created_at DESC);

-- Index dengan prefix (untuk string panjang)
CREATE INDEX idx_alamat ON mahasiswa(alamat(50));  -- 50 karakter pertama

-- Index saat CREATE TABLE
CREATE TABLE mahasiswa (
    nim VARCHAR(10) PRIMARY KEY,
    nama VARCHAR(100),
    email VARCHAR(255),
    kode_jurusan VARCHAR(5),
    angkatan YEAR,
    
    INDEX idx_nama (nama),
    INDEX idx_jurusan_angkatan (kode_jurusan, angkatan),
    UNIQUE INDEX idx_email (email)
);
```

### 3.2 Mengelola Index

```sql
-- Melihat index pada tabel
SHOW INDEX FROM mahasiswa;
SHOW INDEXES FROM mahasiswa;

-- PostgreSQL
SELECT * FROM pg_indexes WHERE tablename = 'mahasiswa';

-- Menghapus index
DROP INDEX idx_nama ON mahasiswa;  -- MySQL
DROP INDEX idx_nama;               -- PostgreSQL

-- Rename index (MySQL 5.7+)
ALTER TABLE mahasiswa RENAME INDEX idx_nama TO idx_nama_lengkap;

-- Melihat ukuran index
SELECT 
    table_name,
    index_name,
    ROUND(stat_value * @@innodb_page_size / 1024 / 1024, 2) AS size_mb
FROM mysql.innodb_index_stats 
WHERE stat_name = 'size'
ORDER BY size_mb DESC;

-- Rebuild/Optimize index
OPTIMIZE TABLE mahasiswa;           -- MySQL
REINDEX TABLE mahasiswa;            -- PostgreSQL
ALTER INDEX idx_nama REBUILD;       -- SQL Server
```

### 3.3 Composite Index Strategy

```
COMPOSITE INDEX - URUTAN PENTING!

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CREATE INDEX idx_abc ON tabel(a, b, c);                               │
│                                                                         │
│  INDEX BISA DIGUNAKAN UNTUK:                                           │
│  ✓ WHERE a = ?                                                         │
│  ✓ WHERE a = ? AND b = ?                                               │
│  ✓ WHERE a = ? AND b = ? AND c = ?                                     │
│  ✓ WHERE a = ? AND b > ?                                               │
│  ✓ ORDER BY a                                                          │
│  ✓ ORDER BY a, b                                                       │
│  ✓ ORDER BY a, b, c                                                    │
│                                                                         │
│  INDEX TIDAK BISA DIGUNAKAN UNTUK:                                     │
│  ✗ WHERE b = ?                      (skip kolom pertama)               │
│  ✗ WHERE c = ?                      (skip kolom pertama)               │
│  ✗ WHERE b = ? AND c = ?            (skip kolom pertama)               │
│  ✗ ORDER BY b                       (skip kolom pertama)               │
│  ✗ WHERE a = ? AND c = ?            (skip b, partial use)              │
│                                                                         │
│  ATURAN: LEFT-MOST PREFIX                                              │
│  Index HARUS digunakan dari kiri ke kanan, tidak boleh skip            │
│                                                                         │
│  TIPS URUTAN KOLOM:                                                     │
│  1. Kolom dengan kondisi = (equality) lebih dulu                       │
│  2. Kolom dengan range (<, >, BETWEEN) di akhir                        │
│  3. Kolom dengan selectivity tinggi lebih dulu                         │
│                                                                         │
│  Contoh:                                                                │
│  Query: WHERE status = 'aktif' AND created_at > '2024-01-01'           │
│  Index: (status, created_at) ✓                                         │
│  Bukan: (created_at, status) ✗                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Query Execution Plan

### 4.1 EXPLAIN Statement

```sql
-- EXPLAIN: Melihat bagaimana query dieksekusi

EXPLAIN SELECT * FROM mahasiswa WHERE nim = '12345001';

-- EXPLAIN dengan format yang lebih detail
EXPLAIN FORMAT=JSON SELECT * FROM mahasiswa WHERE nim = '12345001';
EXPLAIN ANALYZE SELECT * FROM mahasiswa WHERE nim = '12345001';  -- MySQL 8.0+

-- Output EXPLAIN (MySQL):
-- +----+-------------+-----------+-------+---------------+---------+---------+-------+------+-------+
-- | id | select_type | table     | type  | possible_keys | key     | key_len | ref   | rows | Extra |
-- +----+-------------+-----------+-------+---------------+---------+---------+-------+------+-------+
-- |  1 | SIMPLE      | mahasiswa | const | PRIMARY       | PRIMARY | 42      | const |    1 | NULL  |
-- +----+-------------+-----------+-------+---------------+---------+---------+-------+------+-------+
```

### 4.2 Membaca Output EXPLAIN

```
MEMBACA OUTPUT EXPLAIN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TYPE (Access Method) - dari TERBAIK ke TERBURUK:                      │
│  ────────────────────────────────────────────────                      │
│  system     : Tabel hanya 1 baris                                      │
│  const      : Match dengan primary key/unique (1 baris)                │
│  eq_ref     : JOIN dengan primary key (1 baris per join)               │
│  ref        : Match dengan non-unique index (beberapa baris)           │
│  range      : Pencarian range (BETWEEN, <, >)                          │
│  index      : Full index scan (baca semua index)                       │
│  ALL        : Full table scan (TERBURUK!)                              │
│                                                                         │
│  KOLOM PENTING:                                                         │
│  ────────────────                                                       │
│  possible_keys : Index yang mungkin digunakan                          │
│  key          : Index yang benar-benar digunakan                       │
│  key_len      : Panjang key yang digunakan (semakin pendek=efisien)   │
│  rows         : Estimasi baris yang di-scan (semakin sedikit=baik)    │
│  filtered     : Persentase baris yang lolos filter                     │
│                                                                         │
│  EXTRA - Informasi Tambahan:                                           │
│  ──────────────────────────                                            │
│  Using index      : Covering index (data dari index saja)              │
│  Using where      : Filter tambahan setelah index                      │
│  Using filesort   : Perlu sorting (usahakan hindari)                   │
│  Using temporary  : Perlu temp table (usahakan hindari)                │
│  Using index condition : Index condition pushdown                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Contoh Analisis EXPLAIN

```sql
-- Query 1: Full Table Scan (BURUK)
EXPLAIN SELECT * FROM mahasiswa WHERE nama LIKE '%Ahmad%';
-- type: ALL, rows: 10000 (scan semua)
-- Problem: LIKE dengan wildcard di awal tidak bisa pakai index

-- Query 2: Using Index (BAIK)
EXPLAIN SELECT * FROM mahasiswa WHERE nim = '12345001';
-- type: const, rows: 1
-- Optimal: Primary key lookup

-- Query 3: Range Scan (OK)
EXPLAIN SELECT * FROM mahasiswa WHERE angkatan BETWEEN 2020 AND 2024;
-- type: range (jika ada index di angkatan)

-- Query 4: Covering Index (SANGAT BAIK)
CREATE INDEX idx_cover ON mahasiswa(kode_jurusan, nama, angkatan);

EXPLAIN SELECT nama, angkatan FROM mahasiswa WHERE kode_jurusan = 'TI';
-- Extra: Using index
-- Semua data ada di index, tidak perlu akses tabel

-- Query 5: Filesort (perlu optimasi)
EXPLAIN SELECT * FROM mahasiswa ORDER BY nama;
-- Extra: Using filesort
-- Solusi: Tambah index di nama
```

---

## 5. Query Optimization Techniques

### 5.1 Index Optimization

```sql
-- 1. GUNAKAN INDEX YANG TEPAT

-- Buruk: Index tidak digunakan
SELECT * FROM mahasiswa WHERE YEAR(tanggal_lahir) = 2000;
-- Fungsi pada kolom = index tidak digunakan

-- Baik: Index digunakan
SELECT * FROM mahasiswa 
WHERE tanggal_lahir BETWEEN '2000-01-01' AND '2000-12-31';

-- 2. HINDARI SELECT *
-- Buruk
SELECT * FROM mahasiswa WHERE kode_jurusan = 'TI';

-- Baik: Hanya kolom yang diperlukan
SELECT nim, nama, email FROM mahasiswa WHERE kode_jurusan = 'TI';

-- 3. COVERING INDEX
-- Buat index yang mencakup semua kolom yang dibutuhkan
CREATE INDEX idx_cover ON mahasiswa(kode_jurusan, nim, nama, email);

SELECT nim, nama, email FROM mahasiswa WHERE kode_jurusan = 'TI';
-- Using index: tidak perlu akses tabel

-- 4. INDEX untuk ORDER BY
CREATE INDEX idx_created ON pesanan(created_at DESC);

SELECT * FROM pesanan ORDER BY created_at DESC LIMIT 100;
-- Tidak perlu filesort
```

### 5.2 Query Rewriting

```sql
-- 1. GUNAKAN EXISTS DARIPADA IN (untuk subquery besar)

-- Kurang optimal
SELECT * FROM mahasiswa
WHERE nim IN (SELECT nim FROM nilai WHERE nilai_huruf = 'A');

-- Lebih optimal
SELECT * FROM mahasiswa m
WHERE EXISTS (
    SELECT 1 FROM nilai n 
    WHERE n.nim = m.nim AND n.nilai_huruf = 'A'
);

-- 2. JOIN vs Subquery

-- Subquery (bisa lebih lambat)
SELECT m.*, 
    (SELECT AVG(nilai_angka) FROM nilai n WHERE n.nim = m.nim) AS avg
FROM mahasiswa m;

-- JOIN (biasanya lebih cepat)
SELECT m.*, AVG(n.nilai_angka) AS avg
FROM mahasiswa m
LEFT JOIN nilai n ON m.nim = n.nim
GROUP BY m.nim;

-- 3. UNION ALL vs UNION
-- UNION: Hapus duplikat (perlu sorting)
-- UNION ALL: Pertahankan semua (lebih cepat)

SELECT nim FROM mahasiswa_2023
UNION ALL  -- Lebih cepat jika tidak perlu hapus duplikat
SELECT nim FROM mahasiswa_2024;

-- 4. LIMIT dengan OFFSET yang besar
-- Buruk: Skip banyak baris
SELECT * FROM pesanan ORDER BY id LIMIT 10 OFFSET 100000;

-- Baik: Gunakan keyset pagination
SELECT * FROM pesanan 
WHERE id > 100000 
ORDER BY id 
LIMIT 10;
```

### 5.3 JOIN Optimization

```sql
-- 1. JOIN ORDER
-- Database optimizer biasanya memilih order terbaik
-- Tapi kadang perlu hint

-- MySQL: STRAIGHT_JOIN untuk force order
SELECT STRAIGHT_JOIN m.*, j.nama_jurusan
FROM mahasiswa m
STRAIGHT_JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan;

-- 2. INDEX pada JOIN columns
-- Pastikan kolom JOIN ter-index
CREATE INDEX idx_kode_jurusan ON mahasiswa(kode_jurusan);

-- 3. Hindari fungsi pada JOIN condition
-- Buruk
SELECT * FROM t1 JOIN t2 ON LOWER(t1.nama) = LOWER(t2.nama);

-- Baik: Normalisasi data atau gunakan generated column
ALTER TABLE t1 ADD nama_lower VARCHAR(100) AS (LOWER(nama)) STORED;
CREATE INDEX idx_nama_lower ON t1(nama_lower);

-- 4. Filter sebelum JOIN (gunakan subquery/CTE)
WITH mahasiswa_aktif AS (
    SELECT * FROM mahasiswa WHERE status = 'aktif'
)
SELECT ma.*, j.nama_jurusan
FROM mahasiswa_aktif ma
JOIN jurusan j ON ma.kode_jurusan = j.kode_jurusan;
```

---

## 6. Database Configuration

### 6.1 MySQL Buffer Pool

```sql
-- Buffer Pool: Cache untuk data dan index
-- Semakin besar, semakin banyak data di memory

-- Lihat konfigurasi saat ini
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';

-- Rekomendasi: 70-80% RAM untuk dedicated database server
-- my.cnf:
-- innodb_buffer_pool_size = 4G

-- Monitor hit ratio
SHOW STATUS LIKE 'Innodb_buffer_pool_read%';
-- Hit ratio = 1 - (reads / read_requests)
-- Target: > 99%

-- Query cache (MySQL 5.7, deprecated di 8.0)
SHOW VARIABLES LIKE 'query_cache%';
```

### 6.2 Connection dan Thread Pool

```sql
-- Max connections
SHOW VARIABLES LIKE 'max_connections';
-- SET GLOBAL max_connections = 500;

-- Thread pool (untuk high concurrency)
-- my.cnf:
-- thread_pool_size = 16

-- Monitor connections
SHOW STATUS LIKE 'Threads%';
SHOW PROCESSLIST;

-- Kill slow query
KILL QUERY 12345;  -- Kill query dengan ID 12345
```

---

## 7. Monitoring dan Profiling

### 7.1 Slow Query Log

```sql
-- Aktifkan slow query log
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;  -- Log query > 1 detik
SET GLOBAL slow_query_log_file = '/var/log/mysql/slow.log';

-- Lihat setting
SHOW VARIABLES LIKE 'slow_query%';
SHOW VARIABLES LIKE 'long_query_time';

-- Analisis slow query log
-- $ mysqldumpslow /var/log/mysql/slow.log

-- Performance Schema (MySQL)
SELECT * FROM performance_schema.events_statements_summary_by_digest
ORDER BY SUM_TIMER_WAIT DESC
LIMIT 10;
```

### 7.2 Query Profiling

```sql
-- MySQL Profiling (deprecated, gunakan Performance Schema)
SET profiling = 1;

SELECT * FROM mahasiswa WHERE nama LIKE 'Ahmad%';

SHOW PROFILES;
SHOW PROFILE FOR QUERY 1;
SHOW PROFILE CPU, BLOCK IO FOR QUERY 1;

-- Performance Schema (Modern way)
-- Aktifkan statement digest
UPDATE performance_schema.setup_consumers 
SET enabled = 'YES' 
WHERE name = 'statements_digest';

-- Query paling lambat
SELECT 
    DIGEST_TEXT,
    COUNT_STAR AS exec_count,
    ROUND(AVG_TIMER_WAIT/1000000000, 2) AS avg_ms,
    ROUND(SUM_TIMER_WAIT/1000000000, 2) AS total_ms
FROM performance_schema.events_statements_summary_by_digest
ORDER BY SUM_TIMER_WAIT DESC
LIMIT 10;
```

---

## 8. Best Practices

```
INDEX BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DO (LAKUKAN):                                                          │
│  ─────────────                                                          │
│  ✓ Index PRIMARY KEY dan FOREIGN KEY                                   │
│  ✓ Index kolom di WHERE, JOIN, ORDER BY yang sering digunakan         │
│  ✓ Gunakan EXPLAIN untuk analisis query                                │
│  ✓ Monitor slow query log secara reguler                               │
│  ✓ Pertimbangkan covering index untuk query yang sering dipakai        │
│  ✓ Review dan hapus index yang tidak terpakai                          │
│  ✓ Gunakan composite index dengan urutan yang benar                    │
│                                                                         │
│  DON'T (HINDARI):                                                       │
│  ────────────────                                                       │
│  ✗ Jangan over-indexing (terlalu banyak index)                         │
│  ✗ Jangan index kolom dengan low cardinality                           │
│  ✗ Hindari SELECT *                                                    │
│  ✗ Hindari fungsi pada kolom di WHERE                                  │
│  ✗ Hindari LIKE dengan wildcard di awal '%abc'                         │
│  ✗ Jangan gunakan OR yang bisa diganti IN                              │
│  ✗ Hindari implicit type conversion                                    │
│                                                                         │
│  ANTI-PATTERNS:                                                         │
│  ──────────────                                                         │
│  • WHERE YEAR(date_col) = 2024  → tidak pakai index                    │
│  • WHERE col + 1 = 10           → gunakan WHERE col = 9                │
│  • WHERE LOWER(name) = 'ahmad'  → normalisasi atau generated col       │
│  • SELECT * FROM large_table    → pilih kolom yang dibutuhkan          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Studi Kasus Optimasi

```sql
-- SEBELUM OPTIMASI

-- Query lambat (5 detik)
SELECT 
    m.nim, m.nama, m.email,
    j.nama_jurusan,
    COUNT(n.kode_mk) as total_mk,
    AVG(n.nilai_angka) as rata_nilai
FROM mahasiswa m
LEFT JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan
LEFT JOIN nilai n ON m.nim = n.nim
WHERE m.angkatan >= 2020
  AND m.status = 'aktif'
GROUP BY m.nim
ORDER BY rata_nilai DESC
LIMIT 100;

-- LANGKAH OPTIMASI:

-- 1. Analisis dengan EXPLAIN
EXPLAIN SELECT ...;
-- Ditemukan: type=ALL untuk tabel mahasiswa (full scan)

-- 2. Tambah index untuk WHERE clause
CREATE INDEX idx_mhs_status_angkatan ON mahasiswa(status, angkatan);

-- 3. Tambah index untuk JOIN
CREATE INDEX idx_nilai_nim ON nilai(nim);

-- 4. Buat covering index jika perlu
CREATE INDEX idx_mhs_cover ON mahasiswa(
    status, angkatan, nim, nama, email, kode_jurusan
);

-- 5. Optimasi query
SELECT 
    m.nim, m.nama, m.email,
    j.nama_jurusan,
    stats.total_mk,
    stats.rata_nilai
FROM mahasiswa m
JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan
JOIN (
    SELECT nim, COUNT(*) as total_mk, AVG(nilai_angka) as rata_nilai
    FROM nilai
    GROUP BY nim
) stats ON m.nim = stats.nim
WHERE m.status = 'aktif' AND m.angkatan >= 2020
ORDER BY stats.rata_nilai DESC
LIMIT 100;

-- SETELAH OPTIMASI: 50ms (100x lebih cepat)
```

---

## 10. Latihan

### Latihan 1: Analisis Index
Untuk tabel berikut, tentukan index yang diperlukan:
```sql
CREATE TABLE pesanan (
    id INT PRIMARY KEY,
    pelanggan_id INT,
    tanggal DATE,
    status ENUM('pending', 'processing', 'shipped', 'delivered'),
    total DECIMAL(12,2)
);

-- Query yang sering dijalankan:
-- 1. SELECT * FROM pesanan WHERE pelanggan_id = ? ORDER BY tanggal DESC;
-- 2. SELECT * FROM pesanan WHERE status = 'pending' AND tanggal > ?;
-- 3. SELECT pelanggan_id, SUM(total) FROM pesanan GROUP BY pelanggan_id;
```

### Latihan 2: Query Optimization
Optimasi query berikut:
```sql
SELECT * FROM produk 
WHERE UPPER(nama) = 'LAPTOP' 
AND YEAR(created_at) = 2024;
```

### Latihan 3: EXPLAIN Analysis
Jalankan EXPLAIN pada query dan identifikasi masalahnya:
```sql
SELECT * FROM mahasiswa m
JOIN nilai n ON m.nim = n.nim
WHERE m.nama LIKE '%ahmad%';
```

---

## 11. Ringkasan

```
RINGKASAN INDEXING & OPTIMIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS INDEX                                                            │
│  • B-Tree    : Default, multi-purpose (=, <, >, BETWEEN, LIKE 'x%')   │
│  • Hash      : Hanya equality (=), O(1)                                │
│  • Full-text : Pencarian teks                                          │
│  • Spatial   : Data geografis                                          │
│                                                                         │
│  EXPLAIN OUTPUT                                                         │
│  • type: const > eq_ref > ref > range > index > ALL                   │
│  • key: Index yang digunakan                                           │
│  • rows: Estimasi baris yang discan                                    │
│  • Extra: Using index (baik), Using filesort (optimasi)               │
│                                                                         │
│  OPTIMASI KUNCI                                                         │
│  • Index kolom di WHERE, JOIN, ORDER BY                                │
│  • Composite index: urutan dari equality → range                       │
│  • Hindari fungsi pada kolom dalam WHERE                               │
│  • Covering index untuk query yang sangat sering                       │
│  • Gunakan EXPLAIN untuk analisis                                       │
│                                                                         │
│  MONITORING                                                             │
│  • Slow query log                                                       │
│  • Performance Schema                                                   │
│  • Regular index review                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. MySQL 8.0 Reference Manual - Optimization
2. High Performance MySQL, 4th Edition - O'Reilly
3. Use The Index, Luke - https://use-the-index-luke.com/
4. PostgreSQL Documentation - Performance Tips
5. Percona Blog - Database Performance
