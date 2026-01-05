# SQL Advanced
**Persona:** Dr. Maya Pradipta, S.Kom., M.T.
**Mata Kuliah:** Analisis dan Desain Basis Data
**SKS:**3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** SQL, aggregate functions, GROUP BY, HAVING, subquery, views, window functions, CTE, set operations

---

## 1. Aggregate Functions

### 1.1 Fungsi Agregat Dasar

Fungsi agregat menghitung nilai dari sekumpulan baris dan mengembalikan satu nilai hasil.

```sql
-- FUNGSI AGREGAT DASAR

-- COUNT: Menghitung jumlah baris
SELECT COUNT(*) FROM mahasiswa;                    -- Semua baris
SELECT COUNT(email) FROM mahasiswa;                -- Baris dengan email tidak NULL
SELECT COUNT(DISTINCT jurusan) FROM mahasiswa;     -- Jumlah jurusan unik

-- SUM: Menjumlahkan nilai
SELECT SUM(sks) FROM mata_kuliah;
SELECT SUM(harga * qty) AS total_penjualan FROM detail_order;

-- AVG: Rata-rata nilai
SELECT AVG(ipk) FROM mahasiswa;
SELECT AVG(nilai_angka) FROM nilai WHERE kode_mk = 'IF101';

-- MIN dan MAX: Nilai minimum dan maksimum
SELECT MIN(ipk), MAX(ipk) FROM mahasiswa;
SELECT MIN(tanggal_lahir) AS tertua, MAX(tanggal_lahir) AS termuda FROM mahasiswa;

-- Kombinasi dalam satu query
SELECT 
    COUNT(*) AS total_mahasiswa,
    AVG(ipk) AS rata_ipk,
    MIN(ipk) AS ipk_terendah,
    MAX(ipk) AS ipk_tertinggi,
    SUM(CASE WHEN ipk >= 3.5 THEN 1 ELSE 0 END) AS cumlaude
FROM mahasiswa
WHERE status = 'aktif';
```

### 1.2 Fungsi Agregat Lanjutan

```sql
-- GROUP_CONCAT (MySQL) / STRING_AGG (PostgreSQL)
-- Menggabungkan nilai menjadi string

-- MySQL
SELECT 
    m.nim,
    m.nama,
    GROUP_CONCAT(mk.nama_mk SEPARATOR ', ') AS mata_kuliah_diambil
FROM mahasiswa m
JOIN nilai n ON m.nim = n.nim
JOIN mata_kuliah mk ON n.kode_mk = mk.kode_mk
GROUP BY m.nim, m.nama;

-- PostgreSQL
SELECT nim, STRING_AGG(nama_mk, ', ') FROM nilai GROUP BY nim;

-- VARIANCE dan STDDEV (Statistik)
SELECT 
    AVG(ipk) AS mean,
    VARIANCE(ipk) AS variance,
    STDDEV(ipk) AS std_deviation
FROM mahasiswa;

-- BIT_AND, BIT_OR (untuk flag)
SELECT BIT_OR(permissions) FROM user_roles WHERE user_id = 1;
```

---

## 2. GROUP BY

### 2.1 Syntax Dasar GROUP BY

```sql
-- GROUP BY: Mengelompokkan baris dengan nilai yang sama

-- Syntax
SELECT kolom, aggregate_function(kolom)
FROM tabel
WHERE kondisi
GROUP BY kolom;

-- Hitung mahasiswa per jurusan
SELECT 
    kode_jurusan,
    COUNT(*) AS jumlah_mahasiswa
FROM mahasiswa
GROUP BY kode_jurusan;

-- Rata-rata IPK per angkatan
SELECT 
    angkatan,
    COUNT(*) AS jumlah,
    AVG(ipk) AS rata_ipk,
    MIN(ipk) AS ipk_min,
    MAX(ipk) AS ipk_max
FROM mahasiswa
GROUP BY angkatan
ORDER BY angkatan DESC;

-- PENTING: Kolom di SELECT harus ada di GROUP BY atau dalam aggregate function
-- SALAH:
SELECT kode_jurusan, nama, COUNT(*) FROM mahasiswa GROUP BY kode_jurusan;
-- BENAR:
SELECT kode_jurusan, COUNT(*) FROM mahasiswa GROUP BY kode_jurusan;
```

### 2.2 GROUP BY Multiple Columns

```sql
-- Grouping berdasarkan beberapa kolom
SELECT 
    kode_jurusan,
    angkatan,
    jenis_kelamin,
    COUNT(*) AS jumlah
FROM mahasiswa
GROUP BY kode_jurusan, angkatan, jenis_kelamin
ORDER BY kode_jurusan, angkatan;

-- Rata-rata nilai per mata kuliah per semester
SELECT 
    kode_mk,
    semester,
    COUNT(*) AS peserta,
    AVG(nilai_angka) AS rata_nilai,
    COUNT(CASE WHEN nilai_huruf = 'A' THEN 1 END) AS grade_a
FROM nilai
GROUP BY kode_mk, semester
ORDER BY kode_mk, semester;
```

### 2.3 GROUP BY dengan Expressions

```sql
-- Group by tahun dari tanggal
SELECT 
    YEAR(created_at) AS tahun,
    MONTH(created_at) AS bulan,
    COUNT(*) AS jumlah_transaksi,
    SUM(total) AS total_penjualan
FROM pesanan
GROUP BY YEAR(created_at), MONTH(created_at)
ORDER BY tahun, bulan;

-- Group by range (menggunakan CASE)
SELECT 
    CASE 
        WHEN ipk >= 3.5 THEN 'A (3.50-4.00)'
        WHEN ipk >= 3.0 THEN 'B (3.00-3.49)'
        WHEN ipk >= 2.5 THEN 'C (2.50-2.99)'
        WHEN ipk >= 2.0 THEN 'D (2.00-2.49)'
        ELSE 'E (<2.00)'
    END AS kategori_ipk,
    COUNT(*) AS jumlah
FROM mahasiswa
GROUP BY 
    CASE 
        WHEN ipk >= 3.5 THEN 'A (3.50-4.00)'
        WHEN ipk >= 3.0 THEN 'B (3.00-3.49)'
        WHEN ipk >= 2.5 THEN 'C (2.50-2.99)'
        WHEN ipk >= 2.0 THEN 'D (2.00-2.49)'
        ELSE 'E (<2.00)'
    END
ORDER BY kategori_ipk;
```

---

## 3. HAVING

### 3.1 WHERE vs HAVING

```
PERBEDAAN WHERE vs HAVING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────────┐│
│  │                          WHERE                                     ││
│  ├────────────────────────────────────────────────────────────────────┤│
│  │  • Filter SEBELUM grouping                                         ││
│  │  • Bekerja pada baris individual                                   ││
│  │  • Tidak bisa menggunakan aggregate function                       ││
│  │  • Dieksekusi lebih dulu                                           ││
│  └────────────────────────────────────────────────────────────────────┘│
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────────┐│
│  │                          HAVING                                    ││
│  ├────────────────────────────────────────────────────────────────────┤│
│  │  • Filter SESUDAH grouping                                         ││
│  │  • Bekerja pada hasil agregasi (groups)                            ││
│  │  • Bisa menggunakan aggregate function                             ││
│  │  • Dieksekusi setelah GROUP BY                                     ││
│  └────────────────────────────────────────────────────────────────────┘│
│                                                                         │
│  URUTAN EKSEKUSI:                                                       │
│  FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Penggunaan HAVING

```sql
-- HAVING: Filter hasil agregasi

-- Jurusan dengan lebih dari 50 mahasiswa
SELECT 
    kode_jurusan,
    COUNT(*) AS jumlah
FROM mahasiswa
GROUP BY kode_jurusan
HAVING COUNT(*) > 50;

-- Mata kuliah dengan rata-rata nilai di bawah 70
SELECT 
    kode_mk,
    AVG(nilai_angka) AS rata_nilai
FROM nilai
GROUP BY kode_mk
HAVING AVG(nilai_angka) < 70
ORDER BY rata_nilai;

-- Kombinasi WHERE dan HAVING
SELECT 
    kode_jurusan,
    angkatan,
    COUNT(*) AS jumlah,
    AVG(ipk) AS rata_ipk
FROM mahasiswa
WHERE status = 'aktif'           -- Filter sebelum grouping
GROUP BY kode_jurusan, angkatan
HAVING COUNT(*) >= 10            -- Filter setelah grouping
   AND AVG(ipk) >= 3.0
ORDER BY rata_ipk DESC;

-- Mahasiswa yang mengambil lebih dari 5 mata kuliah dengan nilai A
SELECT 
    nim,
    COUNT(*) AS jumlah_a
FROM nilai
WHERE nilai_huruf = 'A'          -- Filter baris dengan nilai A
GROUP BY nim
HAVING COUNT(*) > 5              -- Filter yang punya lebih dari 5
ORDER BY jumlah_a DESC;
```

---

## 4. Advanced Subqueries

### 4.1 Correlated Subquery

```sql
-- Correlated Subquery: Subquery yang mereferensi outer query

-- Mahasiswa dengan IPK di atas rata-rata jurusannya
SELECT m1.nim, m1.nama, m1.ipk, m1.kode_jurusan
FROM mahasiswa m1
WHERE m1.ipk > (
    SELECT AVG(m2.ipk)
    FROM mahasiswa m2
    WHERE m2.kode_jurusan = m1.kode_jurusan  -- Referensi ke outer
);

-- Nilai tertinggi per mata kuliah
SELECT *
FROM nilai n1
WHERE nilai_angka = (
    SELECT MAX(nilai_angka)
    FROM nilai n2
    WHERE n2.kode_mk = n1.kode_mk
);

-- Baris dengan created_at terbaru per kategori
SELECT *
FROM produk p1
WHERE created_at = (
    SELECT MAX(created_at)
    FROM produk p2
    WHERE p2.kategori = p1.kategori
);
```

### 4.2 Subquery di FROM (Derived Table)

```sql
-- Derived Table / Inline View

-- Ranking mahasiswa berdasarkan IPK
SELECT 
    ranked.nim,
    ranked.nama,
    ranked.ipk,
    ranked.ranking
FROM (
    SELECT 
        nim, 
        nama, 
        ipk,
        RANK() OVER (ORDER BY ipk DESC) as ranking
    FROM mahasiswa
    WHERE status = 'aktif'
) AS ranked
WHERE ranked.ranking <= 10;

-- Statistik per jurusan
SELECT 
    j.nama_jurusan,
    stats.jumlah_mhs,
    stats.rata_ipk
FROM jurusan j
JOIN (
    SELECT 
        kode_jurusan,
        COUNT(*) AS jumlah_mhs,
        AVG(ipk) AS rata_ipk
    FROM mahasiswa
    GROUP BY kode_jurusan
) AS stats ON j.kode_jurusan = stats.kode_jurusan
ORDER BY stats.rata_ipk DESC;
```

### 4.3 Scalar Subquery

```sql
-- Scalar Subquery: Mengembalikan tepat 1 nilai

SELECT 
    nim,
    nama,
    ipk,
    (SELECT AVG(ipk) FROM mahasiswa) AS rata_ipk_kampus,
    ipk - (SELECT AVG(ipk) FROM mahasiswa) AS selisih,
    (SELECT COUNT(*) FROM nilai n WHERE n.nim = m.nim) AS total_mk
FROM mahasiswa m
WHERE status = 'aktif';

-- Persentase per kategori
SELECT 
    kategori,
    COUNT(*) AS jumlah,
    ROUND(COUNT(*) * 100.0 / (SELECT COUNT(*) FROM produk), 2) AS persentase
FROM produk
GROUP BY kategori;
```

---

## 5. Common Table Expression (CTE)

### 5.1 Syntax Dasar CTE

```sql
-- CTE: Temporary named result set

-- Syntax
WITH nama_cte AS (
    SELECT ...
)
SELECT * FROM nama_cte;

-- Contoh: Menghitung IPK dan ranking
WITH ipk_data AS (
    SELECT 
        m.nim,
        m.nama,
        m.kode_jurusan,
        SUM(mk.sks * 
            CASE n.nilai_huruf
                WHEN 'A' THEN 4.0
                WHEN 'B' THEN 3.0
                WHEN 'C' THEN 2.0
                WHEN 'D' THEN 1.0
                ELSE 0
            END
        ) / SUM(mk.sks) AS ipk_hitung
    FROM mahasiswa m
    JOIN nilai n ON m.nim = n.nim
    JOIN mata_kuliah mk ON n.kode_mk = mk.kode_mk
    GROUP BY m.nim, m.nama, m.kode_jurusan
)
SELECT 
    nim,
    nama,
    ROUND(ipk_hitung, 2) AS ipk,
    RANK() OVER (ORDER BY ipk_hitung DESC) AS ranking
FROM ipk_data
ORDER BY ipk_hitung DESC;
```

### 5.2 Multiple CTEs

```sql
-- Multiple CTEs dalam satu query
WITH 
mahasiswa_aktif AS (
    SELECT nim, nama, kode_jurusan, ipk
    FROM mahasiswa
    WHERE status = 'aktif'
),
rata_jurusan AS (
    SELECT 
        kode_jurusan,
        AVG(ipk) AS rata_ipk
    FROM mahasiswa_aktif
    GROUP BY kode_jurusan
)
SELECT 
    ma.nim,
    ma.nama,
    ma.ipk,
    rj.rata_ipk AS rata_jurusan,
    ma.ipk - rj.rata_ipk AS selisih
FROM mahasiswa_aktif ma
JOIN rata_jurusan rj ON ma.kode_jurusan = rj.kode_jurusan
WHERE ma.ipk > rj.rata_ipk
ORDER BY selisih DESC;
```

### 5.3 Recursive CTE

```sql
-- Recursive CTE: Untuk data hierarki

-- Struktur organisasi
WITH RECURSIVE hierarki AS (
    -- Base case: CEO (tidak punya supervisor)
    SELECT id, nama, supervisor_id, 1 AS level
    FROM karyawan
    WHERE supervisor_id IS NULL
    
    UNION ALL
    
    -- Recursive case
    SELECT k.id, k.nama, k.supervisor_id, h.level + 1
    FROM karyawan k
    JOIN hierarki h ON k.supervisor_id = h.id
)
SELECT 
    REPEAT('  ', level - 1) || nama AS struktur,
    level
FROM hierarki
ORDER BY level, nama;

-- Contoh: Menghitung faktorial
WITH RECURSIVE faktorial AS (
    SELECT 1 AS n, 1 AS fact
    UNION ALL
    SELECT n + 1, fact * (n + 1)
    FROM faktorial
    WHERE n < 10
)
SELECT * FROM faktorial;
```

---

## 6. Window Functions

### 6.1 Konsep Window Functions

```
WINDOW FUNCTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Window Function = Melakukan kalkulasi pada sekumpulan baris           │
│                    yang berhubungan dengan baris current                │
│                                                                         │
│  Berbeda dengan GROUP BY:                                               │
│  • GROUP BY menciutkan baris menjadi satu per group                    │
│  • Window Function tetap mempertahankan semua baris                    │
│                                                                         │
│  Syntax:                                                                │
│  function() OVER (                                                      │
│      [PARTITION BY kolom]                                              │
│      [ORDER BY kolom]                                                   │
│      [frame_clause]                                                    │
│  )                                                                      │
│                                                                         │
│  PARTITION BY = Membagi data menjadi partisi (seperti GROUP BY)        │
│  ORDER BY = Urutan dalam partisi                                       │
│  Frame = Batas baris yang diproses (ROWS/RANGE)                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Ranking Functions

```sql
-- ROW_NUMBER, RANK, DENSE_RANK, NTILE

SELECT 
    nim,
    nama,
    ipk,
    ROW_NUMBER() OVER (ORDER BY ipk DESC) AS row_num,   -- 1,2,3,4,5
    RANK() OVER (ORDER BY ipk DESC) AS rank_val,        -- 1,2,2,4,5 (skip)
    DENSE_RANK() OVER (ORDER BY ipk DESC) AS dense_rank, -- 1,2,2,3,4 (no skip)
    NTILE(4) OVER (ORDER BY ipk DESC) AS quartile       -- Bagi ke 4 bucket
FROM mahasiswa
ORDER BY ipk DESC;

-- Ranking per partisi (per jurusan)
SELECT 
    nim,
    nama,
    kode_jurusan,
    ipk,
    RANK() OVER (PARTITION BY kode_jurusan ORDER BY ipk DESC) AS rank_jurusan
FROM mahasiswa;

-- Top 3 per jurusan
SELECT * FROM (
    SELECT 
        nim, nama, kode_jurusan, ipk,
        ROW_NUMBER() OVER (PARTITION BY kode_jurusan ORDER BY ipk DESC) AS rn
    FROM mahasiswa
) ranked
WHERE rn <= 3;
```

### 6.3 Aggregate Window Functions

```sql
-- Aggregate sebagai Window Function

SELECT 
    nim,
    nama,
    kode_jurusan,
    ipk,
    AVG(ipk) OVER () AS rata_semua,                           -- Semua baris
    AVG(ipk) OVER (PARTITION BY kode_jurusan) AS rata_jurusan, -- Per jurusan
    COUNT(*) OVER (PARTITION BY kode_jurusan) AS total_jurusan
FROM mahasiswa;

-- Running total / Cumulative sum
SELECT 
    tanggal,
    total_penjualan,
    SUM(total_penjualan) OVER (ORDER BY tanggal) AS cumulative_total,
    AVG(total_penjualan) OVER (ORDER BY tanggal ROWS 6 PRECEDING) AS avg_7_hari
FROM penjualan_harian;

-- Moving average
SELECT 
    tanggal,
    nilai,
    AVG(nilai) OVER (
        ORDER BY tanggal
        ROWS BETWEEN 2 PRECEDING AND 2 FOLLOWING
    ) AS moving_avg_5
FROM data_harian;
```

### 6.4 LAG dan LEAD

```sql
-- LAG: Akses nilai dari baris sebelumnya
-- LEAD: Akses nilai dari baris berikutnya

SELECT 
    bulan,
    total_penjualan,
    LAG(total_penjualan, 1) OVER (ORDER BY bulan) AS bulan_lalu,
    total_penjualan - LAG(total_penjualan, 1) OVER (ORDER BY bulan) AS selisih,
    LEAD(total_penjualan, 1) OVER (ORDER BY bulan) AS bulan_depan
FROM penjualan_bulanan;

-- Persentase pertumbuhan
SELECT 
    bulan,
    total_penjualan,
    LAG(total_penjualan) OVER (ORDER BY bulan) AS prev,
    ROUND(
        (total_penjualan - LAG(total_penjualan) OVER (ORDER BY bulan)) * 100.0 /
        LAG(total_penjualan) OVER (ORDER BY bulan),
        2
    ) AS growth_pct
FROM penjualan_bulanan;

-- FIRST_VALUE dan LAST_VALUE
SELECT 
    nim,
    kode_jurusan,
    ipk,
    FIRST_VALUE(nama) OVER (PARTITION BY kode_jurusan ORDER BY ipk DESC) AS top_student,
    LAST_VALUE(nama) OVER (
        PARTITION BY kode_jurusan 
        ORDER BY ipk DESC
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS bottom_student
FROM mahasiswa;
```

---

## 7. Set Operations

### 7.1 UNION dan UNION ALL

```sql
-- UNION: Menggabungkan hasil, hapus duplikat
SELECT nim, nama FROM mahasiswa_s1
UNION
SELECT nim, nama FROM mahasiswa_s2;

-- UNION ALL: Menggabungkan hasil, pertahankan duplikat (lebih cepat)
SELECT nim, nama FROM mahasiswa_s1
UNION ALL
SELECT nim, nama FROM mahasiswa_s2;

-- Contoh praktis: Gabungkan log dari beberapa tabel
SELECT id, 'login' AS tipe, created_at FROM log_login
UNION ALL
SELECT id, 'logout' AS tipe, created_at FROM log_logout
UNION ALL
SELECT id, 'access' AS tipe, created_at FROM log_access
ORDER BY created_at DESC;

-- Syarat UNION:
-- 1. Jumlah kolom harus sama
-- 2. Tipe data harus kompatibel
-- 3. Nama kolom diambil dari query pertama
```

### 7.2 INTERSECT dan EXCEPT

```sql
-- INTERSECT: Baris yang ada di KEDUA query
SELECT nim FROM mahasiswa_beasiswa
INTERSECT
SELECT nim FROM mahasiswa_berprestasi;
-- Mahasiswa yang dapat beasiswa DAN berprestasi

-- EXCEPT (MINUS di Oracle): Baris di query 1 yang TIDAK ADA di query 2
SELECT nim FROM mahasiswa_aktif
EXCEPT
SELECT nim FROM mahasiswa_bayar_ukt;
-- Mahasiswa aktif yang belum bayar UKT

-- Catatan: MySQL tidak support INTERSECT/EXCEPT secara native
-- Alternatif dengan JOIN:

-- INTERSECT equivalent
SELECT DISTINCT a.nim
FROM mahasiswa_beasiswa a
INNER JOIN mahasiswa_berprestasi b ON a.nim = b.nim;

-- EXCEPT equivalent
SELECT a.nim
FROM mahasiswa_aktif a
LEFT JOIN mahasiswa_bayar_ukt b ON a.nim = b.nim
WHERE b.nim IS NULL;
```

---

## 8. Advanced Views

### 8.1 View dengan Logic Kompleks

```sql
-- View dengan kalkulasi IPK
CREATE VIEW v_mahasiswa_ipk AS
SELECT 
    m.nim,
    m.nama,
    m.kode_jurusan,
    j.nama_jurusan,
    COUNT(n.kode_mk) AS total_mk,
    SUM(mk.sks) AS total_sks,
    ROUND(
        SUM(mk.sks * 
            CASE n.nilai_huruf
                WHEN 'A' THEN 4.0
                WHEN 'B' THEN 3.0
                WHEN 'C' THEN 2.0
                WHEN 'D' THEN 1.0
                ELSE 0
            END
        ) / NULLIF(SUM(mk.sks), 0),
        2
    ) AS ipk
FROM mahasiswa m
LEFT JOIN nilai n ON m.nim = n.nim
LEFT JOIN mata_kuliah mk ON n.kode_mk = mk.kode_mk
LEFT JOIN jurusan j ON m.kode_jurusan = j.kode_jurusan
GROUP BY m.nim, m.nama, m.kode_jurusan, j.nama_jurusan;

-- Menggunakan view
SELECT * FROM v_mahasiswa_ipk WHERE ipk >= 3.5;

-- View dengan CTE (jika didukung)
CREATE VIEW v_ranking_mahasiswa AS
WITH ranked AS (
    SELECT 
        nim, nama, ipk,
        RANK() OVER (ORDER BY ipk DESC) AS ranking
    FROM mahasiswa
    WHERE status = 'aktif'
)
SELECT * FROM ranked;
```

### 8.2 Materialized View

```sql
-- Materialized View (PostgreSQL)
-- Data disimpan secara fisik, perlu di-refresh

CREATE MATERIALIZED VIEW mv_statistik_jurusan AS
SELECT 
    kode_jurusan,
    COUNT(*) AS total_mhs,
    AVG(ipk) AS rata_ipk,
    MIN(ipk) AS min_ipk,
    MAX(ipk) AS max_ipk
FROM mahasiswa
WHERE status = 'aktif'
GROUP BY kode_jurusan;

-- Refresh data
REFRESH MATERIALIZED VIEW mv_statistik_jurusan;

-- Refresh dengan CONCURRENTLY (tidak block read)
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_statistik_jurusan;

-- MySQL tidak punya MV native, alternatif:
-- 1. Tabel biasa + scheduled update
-- 2. Trigger untuk update otomatis
```

---

## 9. Contoh Query Kompleks

```sql
-- ANALISIS DATA AKADEMIK

-- 1. Dashboard statistik per jurusan dengan ranking
WITH stats AS (
    SELECT 
        j.kode_jurusan,
        j.nama_jurusan,
        COUNT(m.nim) AS total_mhs,
        AVG(m.ipk) AS rata_ipk,
        SUM(CASE WHEN m.ipk >= 3.5 THEN 1 ELSE 0 END) AS cumlaude,
        SUM(CASE WHEN m.status = 'lulus' THEN 1 ELSE 0 END) AS sudah_lulus
    FROM jurusan j
    LEFT JOIN mahasiswa m ON j.kode_jurusan = m.kode_jurusan
    GROUP BY j.kode_jurusan, j.nama_jurusan
)
SELECT 
    *,
    RANK() OVER (ORDER BY rata_ipk DESC) AS rank_ipk,
    ROUND(cumlaude * 100.0 / NULLIF(total_mhs, 0), 2) AS pct_cumlaude
FROM stats
ORDER BY rata_ipk DESC;

-- 2. Trend pendaftaran per tahun
SELECT 
    angkatan,
    COUNT(*) AS pendaftar,
    COUNT(*) - LAG(COUNT(*)) OVER (ORDER BY angkatan) AS selisih,
    ROUND(
        (COUNT(*) - LAG(COUNT(*)) OVER (ORDER BY angkatan)) * 100.0 /
        NULLIF(LAG(COUNT(*)) OVER (ORDER BY angkatan), 0),
        2
    ) AS growth_pct
FROM mahasiswa
GROUP BY angkatan
ORDER BY angkatan;

-- 3. Analisis mata kuliah sulit (nilai rendah)
SELECT 
    mk.kode_mk,
    mk.nama_mk,
    COUNT(n.nim) AS peserta,
    ROUND(AVG(n.nilai_angka), 2) AS rata_nilai,
    SUM(CASE WHEN n.nilai_huruf IN ('D', 'E') THEN 1 ELSE 0 END) AS gagal,
    ROUND(
        SUM(CASE WHEN n.nilai_huruf IN ('D', 'E') THEN 1 ELSE 0 END) * 100.0 / COUNT(*),
        2
    ) AS pct_gagal
FROM mata_kuliah mk
JOIN nilai n ON mk.kode_mk = n.kode_mk
GROUP BY mk.kode_mk, mk.nama_mk
HAVING COUNT(*) >= 30
ORDER BY pct_gagal DESC
LIMIT 10;
```

---

## 10. Latihan

### Latihan 1: Aggregate dan GROUP BY
1. Hitung total mahasiswa per angkatan dan jenis kelamin
2. Tampilkan 5 mata kuliah dengan rata-rata nilai tertinggi
3. Hitung persentase mahasiswa lulus per jurusan

### Latihan 2: Subquery dan CTE
1. Tampilkan mahasiswa dengan IPK di atas rata-rata angkatannya
2. Gunakan CTE untuk menghitung IPK dan ranking
3. Cari mata kuliah yang tidak pernah diambil mahasiswa

### Latihan 3: Window Functions
1. Buat ranking mahasiswa per jurusan berdasarkan IPK
2. Hitung pertumbuhan jumlah pendaftar year-over-year
3. Tampilkan running average nilai per semester

---

## 11. Ringkasan

```
RINGKASAN SQL ADVANCED

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  AGGREGATE FUNCTIONS                                                    │
│  COUNT, SUM, AVG, MIN, MAX, GROUP_CONCAT                               │
│                                                                         │
│  GROUP BY & HAVING                                                      │
│  • GROUP BY: Mengelompokkan baris                                      │
│  • HAVING: Filter setelah agregasi (bisa pakai aggregate function)    │
│  • WHERE: Filter sebelum agregasi                                      │
│                                                                         │
│  SUBQUERY                                                               │
│  • Scalar: Mengembalikan 1 nilai                                       │
│  • Correlated: Referensi ke outer query                                │
│  • Derived Table: Subquery di FROM                                     │
│                                                                         │
│  CTE (Common Table Expression)                                         │
│  • WITH clause untuk query temporary                                   │
│  • Recursive CTE untuk hierarki                                        │
│                                                                         │
│  WINDOW FUNCTIONS                                                       │
│  • ROW_NUMBER, RANK, DENSE_RANK, NTILE                                │
│  • LAG, LEAD, FIRST_VALUE, LAST_VALUE                                 │
│  • Aggregate OVER (PARTITION BY ... ORDER BY ...)                     │
│                                                                         │
│  SET OPERATIONS                                                         │
│  • UNION / UNION ALL                                                   │
│  • INTERSECT                                                           │
│  • EXCEPT (MINUS)                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. MySQL 8.0 Reference Manual - Window Functions
2. PostgreSQL Documentation - Advanced SQL
3. Oracle SQL Tutorial - Analytic Functions
4. Modern SQL - A lot has changed since SQL-92
5. Use The Index, Luke - SQL Performance Explained
