# Transaksi dan Concurrency Control
**Persona:** Dr. Maya Pradipta, S.Kom., M.T.
**Mata Kuliah:** Analisis dan Desain Basis Data
**SKS:**3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** transaksi, ACID, commit, rollback, isolation level, locking, deadlock, concurrency, MVCC

---

## 1. Pengantar Transaksi

### 1.1 Apa itu Transaksi?

Transaksi adalah unit kerja logis yang terdiri dari satu atau lebih operasi database yang harus dieksekusi secara atomik (semua berhasil atau semua gagal).

```
KONSEP TRANSAKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ANALOGI: TRANSFER UANG ANTAR REKENING                                 │
│                                                                         │
│  Transfer Rp 1.000.000 dari rekening A ke rekening B:                  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  START TRANSACTION                                                │ │
│  │                                                                   │ │
│  │  1. Kurangi saldo A sebesar Rp 1.000.000                         │ │
│  │     UPDATE rekening SET saldo = saldo - 1000000 WHERE id = 'A';  │ │
│  │                                                                   │ │
│  │  2. Tambah saldo B sebesar Rp 1.000.000                          │ │
│  │     UPDATE rekening SET saldo = saldo + 1000000 WHERE id = 'B';  │ │
│  │                                                                   │ │
│  │  COMMIT (jika semua berhasil)                                    │ │
│  │  atau                                                             │ │
│  │  ROLLBACK (jika ada yang gagal)                                  │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  MENGAPA PERLU TRANSAKSI?                                              │
│  • Jika sistem crash setelah step 1 tapi sebelum step 2               │
│  • Tanpa transaksi: Uang A berkurang, uang B tidak bertambah!        │
│  • Dengan transaksi: Rollback otomatis, kedua rekening aman           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Properti ACID

```
PROPERTI ACID

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  A - ATOMICITY (Atomisitas)                                            │
│  ─────────────────────────────                                         │
│  "All or Nothing" - Semua operasi berhasil atau semua dibatalkan       │
│                                                                         │
│  • Jika satu operasi gagal, semua operasi di-rollback                 │
│  • Sistem harus bisa kembali ke keadaan sebelum transaksi              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  C - CONSISTENCY (Konsistensi)                                         │
│  ───────────────────────────────                                       │
│  Database harus tetap dalam keadaan konsisten sebelum dan sesudah      │
│  transaksi                                                              │
│                                                                         │
│  • Semua constraint harus terpenuhi                                    │
│  • Contoh: Jika A + B = 1000, setelah transfer tetap A + B = 1000      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  I - ISOLATION (Isolasi)                                               │
│  ─────────────────────────                                              │
│  Transaksi yang berjalan bersamaan tidak saling mempengaruhi           │
│                                                                         │
│  • Transaksi seolah-olah berjalan sendirian                            │
│  • Perubahan tidak terlihat oleh transaksi lain sampai commit          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  D - DURABILITY (Durabilitas)                                          │
│  ───────────────────────────────                                        │
│  Setelah commit, perubahan bersifat permanen                           │
│                                                                         │
│  • Data tetap aman meski terjadi crash, power failure                  │
│  • Biasanya menggunakan write-ahead logging (WAL)                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Perintah Transaksi

### 2.1 Syntax Dasar

```sql
-- MEMULAI TRANSAKSI
START TRANSACTION;
-- atau
BEGIN;
-- atau (MySQL)
BEGIN WORK;

-- MENYIMPAN PERUBAHAN (permanen)
COMMIT;
-- atau
COMMIT WORK;

-- MEMBATALKAN PERUBAHAN
ROLLBACK;
-- atau
ROLLBACK WORK;

-- CONTOH LENGKAP
START TRANSACTION;

UPDATE rekening SET saldo = saldo - 1000000 WHERE id = 'A';
UPDATE rekening SET saldo = saldo + 1000000 WHERE id = 'B';

-- Cek apakah ada error
-- Jika OK:
COMMIT;

-- Jika ada masalah:
-- ROLLBACK;
```

### 2.2 SAVEPOINT

```sql
-- SAVEPOINT: Titik pemulihan dalam transaksi

START TRANSACTION;

INSERT INTO pesanan (id, pelanggan_id, total) VALUES (1, 100, 500000);
SAVEPOINT sp1;

INSERT INTO detail_pesanan (pesanan_id, produk_id, qty) VALUES (1, 10, 2);
SAVEPOINT sp2;

INSERT INTO detail_pesanan (pesanan_id, produk_id, qty) VALUES (1, 20, 1);
-- Error! Produk 20 tidak ada

-- Rollback ke savepoint sp2, bukan seluruh transaksi
ROLLBACK TO SAVEPOINT sp2;

-- Atau lanjutkan tanpa produk 20
INSERT INTO detail_pesanan (pesanan_id, produk_id, qty) VALUES (1, 30, 1);

COMMIT;  -- Pesanan dan detail valid tersimpan

-- Menghapus savepoint
RELEASE SAVEPOINT sp1;
```

### 2.3 Autocommit Mode

```sql
-- Melihat status autocommit
SELECT @@autocommit;  -- MySQL
SHOW autocommit;      -- PostgreSQL

-- MySQL: Default autocommit = ON
-- Setiap statement adalah transaksi tersendiri

-- Menonaktifkan autocommit
SET autocommit = 0;
-- atau
SET autocommit = OFF;

-- Sekarang harus explicit COMMIT
INSERT INTO log (message) VALUES ('Action 1');
INSERT INTO log (message) VALUES ('Action 2');
COMMIT;  -- Kedua insert baru tersimpan

-- Mengaktifkan kembali
SET autocommit = 1;

-- Dengan autocommit OFF:
-- Setiap statement masuk transaksi yang sama
-- Harus COMMIT untuk menyimpan
-- Atau ROLLBACK untuk membatalkan
```

---

## 3. Masalah Concurrency

### 3.1 Jenis Masalah Concurrency

```
MASALAH CONCURRENCY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DIRTY READ                                                          │
│  ───────────────                                                        │
│  Membaca data yang belum di-commit oleh transaksi lain                 │
│                                                                         │
│  Transaksi A              Transaksi B                                  │
│  ───────────              ───────────                                  │
│  UPDATE saldo = 500                                                     │
│                           SELECT saldo → 500 (belum commit!)           │
│  ROLLBACK (batal!)                                                      │
│                           Transaksi B punya data yang salah            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. NON-REPEATABLE READ                                                │
│  ────────────────────────                                              │
│  Membaca data yang berubah karena transaksi lain commit                │
│                                                                         │
│  Transaksi A              Transaksi B                                  │
│  ───────────              ───────────                                  │
│  SELECT saldo → 1000                                                    │
│                           UPDATE saldo = 500                            │
│                           COMMIT                                        │
│  SELECT saldo → 500       (Nilai berubah!)                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. PHANTOM READ                                                        │
│  ─────────────────                                                      │
│  Muncul atau hilangnya baris karena INSERT/DELETE transaksi lain       │
│                                                                         │
│  Transaksi A              Transaksi B                                  │
│  ───────────              ───────────                                  │
│  SELECT COUNT(*) → 10                                                   │
│                           INSERT INTO ... (1 baris baru)               │
│                           COMMIT                                        │
│  SELECT COUNT(*) → 11     (Phantom row muncul!)                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. LOST UPDATE                                                         │
│  ───────────────                                                        │
│  Update dari satu transaksi ditimpa oleh transaksi lain                │
│                                                                         │
│  Transaksi A              Transaksi B                                  │
│  ───────────              ───────────                                  │
│  READ stok = 10           READ stok = 10                               │
│  stok = 10 - 5 = 5        stok = 10 - 3 = 7                            │
│  WRITE stok = 5                                                         │
│                           WRITE stok = 7                               │
│                           Update A hilang!                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Isolation Levels

```
ISOLATION LEVELS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Level              │ Dirty │ Non-Rep │ Phantom │ Performance          │
│  ────────────────────────────────────────────────────────────────────   │
│  READ UNCOMMITTED   │  ✗    │   ✗     │   ✗     │ Tercepat             │
│  READ COMMITTED     │  ✓    │   ✗     │   ✗     │ Cepat (Default PG)   │
│  REPEATABLE READ    │  ✓    │   ✓     │   ✗     │ Sedang (Default MySQL)│
│  SERIALIZABLE       │  ✓    │   ✓     │   ✓     │ Terlambat            │
│                                                                         │
│  ✓ = Dicegah       ✗ = Bisa terjadi                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. READ UNCOMMITTED (Paling longgar)                                   │
│     • Bisa baca data yang belum di-commit                              │
│     • Hampir tidak ada locking                                         │
│     • Jarang digunakan                                                  │
│                                                                         │
│  2. READ COMMITTED (Default PostgreSQL, Oracle, SQL Server)            │
│     • Hanya baca data yang sudah di-commit                             │
│     • Setiap SELECT melihat data terbaru                               │
│     • Trade-off yang baik untuk kebanyakan aplikasi                    │
│                                                                         │
│  3. REPEATABLE READ (Default MySQL/InnoDB)                             │
│     • Data yang dibaca tidak berubah selama transaksi                  │
│     • Snapshot diambil saat transaksi dimulai                          │
│     • MySQL/InnoDB juga mencegah phantom dengan gap locking            │
│                                                                         │
│  4. SERIALIZABLE (Paling ketat)                                        │
│     • Transaksi seolah dieksekusi berurutan                            │
│     • Full locking, bisa menyebabkan banyak blocking                   │
│     • Gunakan untuk operasi finansial kritis                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Mengatur Isolation Level

```sql
-- Melihat isolation level saat ini
SELECT @@transaction_isolation;           -- MySQL 8.0+
SELECT @@tx_isolation;                    -- MySQL 5.7
SHOW TRANSACTION ISOLATION LEVEL;         -- PostgreSQL

-- Mengatur isolation level untuk session
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;

-- Mengatur untuk transaksi berikutnya saja
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;
-- ... operasi ...
COMMIT;
-- Kembali ke default

-- Mengatur global (untuk semua koneksi baru)
SET GLOBAL TRANSACTION ISOLATION LEVEL REPEATABLE READ;

-- PostgreSQL: Dalam transaksi
BEGIN;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
-- ... operasi ...
COMMIT;
```

---

## 4. Locking Mechanism

### 4.1 Jenis Lock

```
JENIS-JENIS LOCK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BERDASARKAN CAKUPAN:                                                  │
│  ────────────────────                                                  │
│                                                                         │
│  1. ROW-LEVEL LOCK (Paling granular)                                   │
│     • Lock pada baris tertentu                                         │
│     • Concurrency tinggi                                               │
│     • Lebih banyak overhead                                            │
│     • Default di InnoDB, PostgreSQL                                    │
│                                                                         │
│  2. PAGE-LEVEL LOCK                                                     │
│     • Lock pada halaman (block) data                                   │
│     • Kompromi antara row dan table                                    │
│                                                                         │
│  3. TABLE-LEVEL LOCK                                                    │
│     • Lock seluruh tabel                                               │
│     • Concurrency rendah                                               │
│     • Overhead rendah                                                   │
│     • Default di MyISAM                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BERDASARKAN MODE:                                                     │
│  ─────────────────                                                     │
│                                                                         │
│  1. SHARED LOCK (S-Lock / Read Lock)                                   │
│     • Multiple transaksi bisa baca bersamaan                           │
│     • Mencegah exclusive lock                                          │
│     • SELECT ... FOR SHARE                                             │
│                                                                         │
│  2. EXCLUSIVE LOCK (X-Lock / Write Lock)                               │
│     • Hanya satu transaksi yang bisa akses                             │
│     • Mencegah shared dan exclusive lock lain                          │
│     • SELECT ... FOR UPDATE                                            │
│     • UPDATE, DELETE otomatis X-Lock                                   │
│                                                                         │
│  KOMPATIBILITAS:                                                       │
│  ┌──────────┬──────────┬───────────┐                                   │
│  │          │ S-Lock   │ X-Lock    │                                   │
│  ├──────────┼──────────┼───────────┤                                   │
│  │ S-Lock   │ Kompatibel│ Konflik   │                                   │
│  │ X-Lock   │ Konflik  │ Konflik   │                                   │
│  └──────────┴──────────┴───────────┘                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Explicit Locking

```sql
-- SHARED LOCK (Read Lock)
-- Baris bisa dibaca tapi tidak bisa di-update oleh transaksi lain

START TRANSACTION;
SELECT * FROM produk WHERE id = 1 FOR SHARE;
-- atau (MySQL lama)
SELECT * FROM produk WHERE id = 1 LOCK IN SHARE MODE;
-- Transaksi lain bisa SELECT, tidak bisa UPDATE/DELETE
COMMIT;

-- EXCLUSIVE LOCK (Write Lock)
-- Baris tidak bisa dibaca atau di-update oleh transaksi lain

START TRANSACTION;
SELECT * FROM produk WHERE id = 1 FOR UPDATE;
-- Transaksi lain tidak bisa SELECT FOR UPDATE, UPDATE, atau DELETE
UPDATE produk SET stok = stok - 1 WHERE id = 1;
COMMIT;

-- SKIP LOCKED (MySQL 8.0+)
-- Skip baris yang sudah di-lock, tidak menunggu

SELECT * FROM job_queue 
WHERE status = 'pending' 
FOR UPDATE SKIP LOCKED
LIMIT 1;
-- Berguna untuk job queue / task processing

-- NOWAIT
-- Error langsung jika baris di-lock, tidak menunggu

SELECT * FROM produk WHERE id = 1 FOR UPDATE NOWAIT;
-- Error jika baris sudah di-lock oleh transaksi lain
```

### 4.3 Table Locking

```sql
-- LOCK TABLES (MySQL)
LOCK TABLES produk WRITE;           -- Exclusive lock
LOCK TABLES produk READ;            -- Shared lock
LOCK TABLES produk WRITE, stok READ; -- Multiple tables

-- Melakukan operasi
UPDATE produk SET harga = harga * 1.1;

-- Melepas lock
UNLOCK TABLES;

-- PostgreSQL: LOCK TABLE
BEGIN;
LOCK TABLE produk IN EXCLUSIVE MODE;
-- ... operasi ...
COMMIT;

-- Lock modes di PostgreSQL:
-- ACCESS SHARE (SELECT)
-- ROW SHARE (SELECT FOR UPDATE)
-- ROW EXCLUSIVE (UPDATE, DELETE, INSERT)
-- SHARE UPDATE EXCLUSIVE (VACUUM, some ALTER TABLE)
-- SHARE (CREATE INDEX)
-- SHARE ROW EXCLUSIVE
-- EXCLUSIVE
-- ACCESS EXCLUSIVE (ALTER TABLE, DROP TABLE)
```

---

## 5. Deadlock

### 5.1 Apa itu Deadlock?

```
DEADLOCK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Deadlock terjadi ketika dua atau lebih transaksi saling menunggu      │
│  resource yang di-lock oleh transaksi lainnya                          │
│                                                                         │
│  CONTOH DEADLOCK:                                                       │
│                                                                         │
│  Transaksi A                    Transaksi B                            │
│  ───────────                    ───────────                            │
│  LOCK row 1                                                             │
│                                 LOCK row 2                             │
│  Request LOCK row 2                                                     │
│  (menunggu B melepas)           Request LOCK row 1                     │
│                                 (menunggu A melepas)                   │
│                                                                         │
│       ┌─────────────────────────────────────────────┐                   │
│       │                DEADLOCK!                    │                   │
│       │  A menunggu B, B menunggu A, selamanya...  │                   │
│       └─────────────────────────────────────────────┘                   │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│        Transaksi A ─────── menunggu ──────→ Transaksi B                │
│             ↑                                     │                     │
│             │                                     │                     │
│             └──────────── menunggu ───────────────┘                     │
│                        (Cycle!)                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Mencegah Deadlock

```sql
-- STRATEGI MENCEGAH DEADLOCK

-- 1. Akses resource dalam urutan yang konsisten
-- SALAH:
-- Transaksi A: LOCK table1, LOCK table2
-- Transaksi B: LOCK table2, LOCK table1

-- BENAR:
-- Transaksi A: LOCK table1, LOCK table2
-- Transaksi B: LOCK table1, LOCK table2
-- Selalu akses dalam urutan yang sama!

-- 2. Gunakan transaksi yang pendek
BEGIN;
-- Lakukan operasi secepat mungkin
SELECT * FROM produk WHERE id = 1 FOR UPDATE;
UPDATE produk SET stok = stok - 1 WHERE id = 1;
COMMIT;  -- Jangan hold lock terlalu lama

-- 3. Hindari user interaction dalam transaksi
-- BURUK:
BEGIN;
SELECT * FROM produk FOR UPDATE;
-- ... menunggu user input ... (lock ditahan lama!)
COMMIT;

-- 4. Gunakan NOWAIT atau timeout
SET innodb_lock_wait_timeout = 5;  -- Timeout 5 detik
SELECT * FROM produk WHERE id = 1 FOR UPDATE NOWAIT;

-- 5. Batch processing dengan SKIP LOCKED
SELECT * FROM task_queue 
WHERE status = 'pending' 
FOR UPDATE SKIP LOCKED 
LIMIT 10;
```

### 5.3 Menangani Deadlock

```sql
-- MySQL otomatis mendeteksi deadlock dan rollback salah satu transaksi
-- Transaksi yang di-rollback mendapat error:
-- ERROR 1213 (40001): Deadlock found

-- Aplikasi harus handle error dan retry
-- Pseudo-code:
/*
max_retries = 3
for attempt in range(max_retries):
    try:
        start_transaction()
        # ... operasi ...
        commit()
        break  # Success
    except DeadlockError:
        rollback()
        if attempt == max_retries - 1:
            raise  # Give up
        sleep(random_delay)  # Wait before retry
*/

-- Melihat informasi deadlock terakhir
SHOW ENGINE INNODB STATUS;
-- Section: LATEST DETECTED DEADLOCK

-- Monitor deadlock
SHOW STATUS LIKE 'Innodb_row_lock%';
-- Innodb_row_lock_current_waits: Lock yang sedang ditunggu
-- Innodb_row_lock_waits: Total wait yang terjadi
-- Innodb_row_lock_time: Total waktu tunggu (ms)

-- PostgreSQL: Melihat locks
SELECT * FROM pg_locks WHERE NOT granted;
SELECT * FROM pg_stat_activity WHERE wait_event_type = 'Lock';
```

---

## 6. MVCC (Multi-Version Concurrency Control)

### 6.1 Konsep MVCC

```
MVCC (MULTI-VERSION CONCURRENCY CONTROL)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MVCC = Teknik concurrency control tanpa blocking read                 │
│  Digunakan oleh: PostgreSQL, MySQL/InnoDB, Oracle                      │
│                                                                         │
│  PRINSIP:                                                               │
│  • Setiap transaksi melihat "snapshot" data pada waktu tertentu        │
│  • Write membuat versi baru, tidak menimpa versi lama                  │
│  • Reader tidak block writer, writer tidak block reader                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│  Data: nama = 'Ahmad'                                                   │
│                                                                         │
│  T1 (start: 10:00)           T2 (start: 10:01)                         │
│  ─────────────────           ─────────────────                         │
│  SELECT nama → 'Ahmad'                                                  │
│                              UPDATE nama = 'Budi'                       │
│                              (buat versi baru)                         │
│  SELECT nama → 'Ahmad'       (T1 tetap lihat snapshot lama)            │
│                              COMMIT                                     │
│  SELECT nama → 'Ahmad'       (T1 masih snapshot lama, tergantung       │
│                               isolation level)                         │
│  COMMIT                                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VERSI DATA:                                                            │
│                                                                         │
│  Baris ID=1:                                                            │
│  ┌──────────┬─────────┬───────────┬───────────┐                        │
│  │ Version  │  nama   │ Created   │ Expired   │                        │
│  ├──────────┼─────────┼───────────┼───────────┤                        │
│  │    1     │ 'Ahmad' │   T=5     │   T=15    │                        │
│  │    2     │ 'Budi'  │   T=15    │    -      │ (current)              │
│  └──────────┴─────────┴───────────┴───────────┘                        │
│                                                                         │
│  T1 (mulai T=10) melihat version 1 (Ahmad)                             │
│  T3 (mulai T=20) melihat version 2 (Budi)                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 MVCC di MySQL InnoDB

```sql
-- MySQL InnoDB menggunakan MVCC dengan:
-- - Hidden columns: DB_TRX_ID, DB_ROLL_PTR
-- - Undo log untuk menyimpan versi lama
-- - Read view untuk menentukan visibility

-- Melihat transaksi yang sedang berjalan
SELECT * FROM information_schema.innodb_trx;

-- Melihat undo log usage
SHOW ENGINE INNODB STATUS;
-- Section: TRANSACTIONS - History list length

-- Parameter penting
SHOW VARIABLES LIKE 'innodb_undo%';

-- Membersihkan old versions (purge)
-- Otomatis oleh background thread
-- Jika history list length terlalu besar, bisa lambat
```

---

## 7. Optimistic vs Pessimistic Locking

### 7.1 Pessimistic Locking

```sql
-- PESSIMISTIC LOCKING
-- Asumsi: Konflik akan terjadi, lock lebih dulu

-- Contoh: Update stok produk

START TRANSACTION;

-- Lock baris yang akan di-update
SELECT stok FROM produk WHERE id = 1 FOR UPDATE;
-- Baris ter-lock sampai COMMIT/ROLLBACK

-- Proses bisnis logic
-- Misal: cek stok cukup, hitung total, dll

-- Update
UPDATE produk SET stok = stok - 1 WHERE id = 1;

COMMIT;  -- Lock dilepas

-- KELEBIHAN:
-- + Aman dari lost update
-- + Cocok untuk high contention

-- KEKURANGAN:
-- - Bisa menyebabkan blocking
-- - Risiko deadlock
-- - Tidak scalable untuk banyak concurrent access
```

### 7.2 Optimistic Locking

```sql
-- OPTIMISTIC LOCKING
-- Asumsi: Konflik jarang terjadi, cek saat update

-- Menggunakan version column
ALTER TABLE produk ADD COLUMN version INT DEFAULT 0;

-- Baca data dengan version
SELECT id, stok, version FROM produk WHERE id = 1;
-- Result: id=1, stok=100, version=5

-- Proses bisnis logic (tanpa lock)
-- ...

-- Update dengan cek version
UPDATE produk 
SET stok = stok - 1, version = version + 1
WHERE id = 1 AND version = 5;

-- Cek apakah update berhasil
-- Jika affected_rows = 0, berarti ada yang mengubah → retry

-- atau menggunakan timestamp
ALTER TABLE produk ADD COLUMN updated_at TIMESTAMP;

UPDATE produk 
SET stok = stok - 1, updated_at = NOW()
WHERE id = 1 AND updated_at = '2024-12-13 10:00:00';

-- KELEBIHAN:
-- + Tidak ada blocking
-- + Scalable
-- + Cocok untuk read-heavy, low contention

-- KEKURANGAN:
-- - Perlu retry logic
-- - Tidak cocok untuk high contention
-- - Bisa banyak retry jika konflik sering
```

---

## 8. Contoh Praktis

### 8.1 Transfer Uang dengan Locking

```sql
-- TRANSFER UANG YANG AMAN

DELIMITER //

CREATE PROCEDURE transfer_uang(
    IN p_dari VARCHAR(20),
    IN p_ke VARCHAR(20),
    IN p_jumlah DECIMAL(15,2),
    OUT p_status VARCHAR(100)
)
BEGIN
    DECLARE v_saldo_dari DECIMAL(15,2);
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        SET p_status = 'ERROR: Terjadi kesalahan';
    END;
    
    START TRANSACTION;
    
    -- Lock kedua rekening (urutan konsisten berdasarkan ID)
    IF p_dari < p_ke THEN
        SELECT saldo INTO v_saldo_dari 
        FROM rekening WHERE id = p_dari FOR UPDATE;
        SELECT saldo INTO @dummy 
        FROM rekening WHERE id = p_ke FOR UPDATE;
    ELSE
        SELECT saldo INTO @dummy 
        FROM rekening WHERE id = p_ke FOR UPDATE;
        SELECT saldo INTO v_saldo_dari 
        FROM rekening WHERE id = p_dari FOR UPDATE;
    END IF;
    
    -- Cek saldo cukup
    IF v_saldo_dari < p_jumlah THEN
        ROLLBACK;
        SET p_status = 'ERROR: Saldo tidak cukup';
    ELSE
        -- Kurangi dari rekening asal
        UPDATE rekening 
        SET saldo = saldo - p_jumlah 
        WHERE id = p_dari;
        
        -- Tambah ke rekening tujuan
        UPDATE rekening 
        SET saldo = saldo + p_jumlah 
        WHERE id = p_ke;
        
        -- Log transaksi
        INSERT INTO log_transfer (dari, ke, jumlah, waktu)
        VALUES (p_dari, p_ke, p_jumlah, NOW());
        
        COMMIT;
        SET p_status = 'SUCCESS';
    END IF;
END //

DELIMITER ;

-- Penggunaan
CALL transfer_uang('A001', 'B002', 1000000, @status);
SELECT @status;
```

### 8.2 Job Queue dengan Skip Locked

```sql
-- JOB QUEUE PROCESSING

-- Struktur tabel
CREATE TABLE job_queue (
    id INT AUTO_INCREMENT PRIMARY KEY,
    payload JSON,
    status ENUM('pending', 'processing', 'completed', 'failed') DEFAULT 'pending',
    attempts INT DEFAULT 0,
    worker_id VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    started_at TIMESTAMP NULL,
    completed_at TIMESTAMP NULL
);

-- Worker mengambil job
START TRANSACTION;

-- Ambil job dan lock, skip yang sudah di-lock worker lain
SELECT id, payload INTO @job_id, @payload
FROM job_queue
WHERE status = 'pending'
ORDER BY created_at
LIMIT 1
FOR UPDATE SKIP LOCKED;

-- Update status
UPDATE job_queue 
SET status = 'processing', 
    worker_id = CONNECTION_ID(),
    started_at = NOW(),
    attempts = attempts + 1
WHERE id = @job_id;

COMMIT;

-- Proses job (di luar transaksi)
-- ...

-- Update setelah selesai
UPDATE job_queue 
SET status = 'completed', completed_at = NOW()
WHERE id = @job_id;

-- atau jika gagal
UPDATE job_queue 
SET status = CASE WHEN attempts >= 3 THEN 'failed' ELSE 'pending' END,
    worker_id = NULL
WHERE id = @job_id;
```

---

## 9. Latihan

### Latihan 1: Transaksi Dasar
Buatlah transaksi untuk:
1. Mengurangi stok produk A sebanyak 5
2. Menambah quantity di tabel keranjang
3. Jika stok < 5, rollback

### Latihan 2: Isolation Level
Simulasikan dan jelaskan perbedaan antara:
1. READ COMMITTED vs REPEATABLE READ
2. Apa yang terjadi pada phantom read?

### Latihan 3: Deadlock Prevention
Diberikan dua transaksi yang sering menyebabkan deadlock:
- T1: Update table A, lalu update table B
- T2: Update table B, lalu update table A

Bagaimana cara mencegah deadlock?

---

## 10. Ringkasan

```
RINGKASAN TRANSAKSI DAN CONCURRENCY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ACID PROPERTIES                                                        │
│  • Atomicity   - All or nothing                                        │
│  • Consistency - Database tetap konsisten                              │
│  • Isolation   - Transaksi tidak saling mengganggu                     │
│  • Durability  - Commit bersifat permanen                              │
│                                                                         │
│  PERINTAH TRANSAKSI                                                     │
│  • START TRANSACTION / BEGIN                                           │
│  • COMMIT - Simpan perubahan                                           │
│  • ROLLBACK - Batalkan perubahan                                       │
│  • SAVEPOINT - Titik pemulihan parsial                                 │
│                                                                         │
│  ISOLATION LEVELS (rendah → tinggi)                                    │
│  READ UNCOMMITTED → READ COMMITTED → REPEATABLE READ → SERIALIZABLE   │
│                                                                         │
│  LOCKING                                                                │
│  • Shared Lock (S) - Multiple reader                                   │
│  • Exclusive Lock (X) - Single writer                                  │
│  • FOR UPDATE, FOR SHARE                                               │
│  • SKIP LOCKED, NOWAIT                                                 │
│                                                                         │
│  DEADLOCK                                                               │
│  • Akses resource dalam urutan konsisten                               │
│  • Gunakan transaksi yang pendek                                       │
│  • Implementasi retry logic                                            │
│                                                                         │
│  MVCC                                                                   │
│  • Reader tidak block writer (dan sebaliknya)                          │
│  • Snapshot-based isolation                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. MySQL 8.0 Reference Manual - InnoDB Locking and Transaction Model
2. PostgreSQL Documentation - Concurrency Control
3. Designing Data-Intensive Applications - Martin Kleppmann
4. Database Internals - Alex Petrov
5. High Performance MySQL, 4th Edition
