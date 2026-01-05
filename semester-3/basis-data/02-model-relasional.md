# Model Relasional
**Persona:** Dr. Siti Rahayu, S.Kom., M.T.
**Mata Kuliah:** Analisis dan Desain Basis Data
**SKS:**3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Fundamental
**Keywords:** model relasional, relasi, tuple, atribut, domain, key, constraint, integrity, aljabar relasional

---

## 1. Pendahuluan Model Relasional

### 1.1 Sejarah Model Relasional

```
SEJARAH MODEL RELASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1970  │ E.F. Codd (IBM) mempublikasikan paper:                        │
│        │ "A Relational Model of Data for Large Shared Data Banks"      │
│        │ ─── KELAHIRAN MODEL RELASIONAL                                │
│        │                                                                │
│  1974  │ IBM mulai mengembangkan System R                               │
│        │ → Prototype RDBMS pertama                                      │
│        │                                                                │
│  1978  │ Oracle (Relational Software Inc.) meluncurkan                  │
│        │ Oracle V2 ─── RDBMS komersial pertama                         │
│        │                                                                │
│  1979  │ SQL menjadi bahasa standar untuk RDBMS                        │
│        │                                                                │
│  1983  │ IBM meluncurkan DB2                                            │
│        │                                                                │
│  1986  │ SQL menjadi standar ANSI/ISO                                   │
│        │                                                                │
│  1990s │ Era kejayaan RDBMS: Oracle, SQL Server, MySQL, PostgreSQL     │
│        │                                                                │
│  2000s │ Munculnya NoSQL sebagai alternatif                             │
│        │                                                                │
│  2010s │ NewSQL: Menggabungkan RDBMS + distributed systems             │
│        │                                                                │
│  NOW   │ RDBMS tetap dominan untuk transaksi bisnis                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Mengapa Model Relasional Dominan?

```markdown
## Keunggulan Model Relasional

| No | Keunggulan | Penjelasan |
|----|------------|------------|
| 1 | **Simpel** | Konsep tabel mudah dipahami |
| 2 | **Fleksibel** | Dapat merepresentasikan berbagai jenis data |
| 3 | **Matematika** | Didasarkan pada teori himpunan dan aljabar relasional |
| 4 | **SQL** | Bahasa query standar yang powerful dan deklaratif |
| 5 | **Data Independence** | Pemisahan logical dan physical view |
| 6 | **Integrity** | Constraint untuk menjaga konsistensi data |
| 7 | **ACID** | Transaksi yang reliable |
| 8 | **Mature** | Teknologi matang dengan tools lengkap |
```

---

## 2. Konsep Dasar Model Relasional

### 2.1 Relasi (Relation/Table)

```
STRUKTUR RELASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RELASI = Tabel dua dimensi yang terdiri dari:                         │
│  ├── Nama relasi (nama tabel)                                          │
│  ├── Atribut (kolom)                                                   │
│  └── Tuple (baris)                                                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                      MAHASISWA                                   │   │
│  │    (Nama Relasi / Table Name)                                   │   │
│  │                                                                  │   │
│  │    ATRIBUT / KOLOM / ATTRIBUTE                                  │   │
│  │    ↓           ↓           ↓           ↓                        │   │
│  │  ┌──────────┬───────────┬──────────┬─────────┐                  │   │
│  │  │   nim    │   nama    │  jurusan │   gpa   │  ← HEADING       │   │
│  │  ├══════════┼═══════════┼══════════┼═════════┤    (Skema)       │   │
│  │  │ 12345001 │Ahmad Fauzi│    TI    │  3.75   │  ← TUPLE 1       │   │
│  │  ├──────────┼───────────┼──────────┼─────────┤                  │   │
│  │  │ 12345002 │Siti Aminah│    SI    │  3.50   │  ← TUPLE 2       │   │
│  │  ├──────────┼───────────┼──────────┼─────────┤                  │   │
│  │  │ 12345003 │Budi Santo │    TI    │  3.25   │  ← TUPLE 3       │   │
│  │  └──────────┴───────────┴──────────┴─────────┘                  │   │
│  │                    ↑                                             │   │
│  │                 BODY                                             │   │
│  │           (Isi/Instance)                                         │   │
│  │                                                                  │   │
│  │  DEGREE = 4 (jumlah atribut)                                    │   │
│  │  CARDINALITY = 3 (jumlah tuple)                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Notasi Formal

```
NOTASI FORMAL MODEL RELASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RELASI R didefinisikan sebagai:                                       │
│                                                                         │
│  R(A₁, A₂, A₃, ..., Aₙ)                                                │
│                                                                         │
│  Dimana:                                                                │
│  • R = Nama relasi                                                     │
│  • A₁, A₂, ..., Aₙ = Atribut-atribut                                   │
│  • n = Degree (jumlah atribut)                                         │
│                                                                         │
│  CONTOH:                                                                │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  MAHASISWA(nim, nama, jurusan, gpa)                               │ │
│  │                                                                   │ │
│  │  Degree = 4                                                       │ │
│  │                                                                   │ │
│  │  Domain:                                                          │ │
│  │  • dom(nim) = String(10)                                          │ │
│  │  • dom(nama) = String(100)                                        │ │
│  │  • dom(jurusan) = {'TI', 'SI', 'MI', 'KA'}                        │ │
│  │  • dom(gpa) = Decimal dalam range [0.00, 4.00]                    │ │
│  │                                                                   │ │
│  │  Tuple t:                                                         │ │
│  │  t = <'12345001', 'Ahmad Fauzi', 'TI', 3.75>                      │ │
│  │                                                                   │ │
│  │  Akses nilai:                                                      │ │
│  │  t[nim] = '12345001'                                              │ │
│  │  t[nama] = 'Ahmad Fauzi'                                          │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Domain

```markdown
## Domain

Domain adalah sekumpulan nilai atomik yang valid untuk suatu atribut.

### Jenis Domain

| Jenis | Contoh | Penjelasan |
|-------|--------|------------|
| **Numeric** | INTEGER, DECIMAL, FLOAT | Angka |
| **Character** | CHAR(n), VARCHAR(n), TEXT | Teks |
| **Date/Time** | DATE, TIME, TIMESTAMP | Tanggal dan waktu |
| **Boolean** | TRUE, FALSE | Nilai logika |
| **Binary** | BLOB, BYTEA | Data biner |

### Contoh Domain Spesifik

```sql
-- Domain dengan constraint
CREATE DOMAIN grade_domain AS CHAR(1)
    CHECK (VALUE IN ('A', 'B', 'C', 'D', 'E'));

CREATE DOMAIN gpa_domain AS DECIMAL(3,2)
    CHECK (VALUE >= 0.00 AND VALUE <= 4.00);

CREATE DOMAIN nim_domain AS VARCHAR(10)
    CHECK (VALUE ~ '^[0-9]{10}$');  -- 10 digit angka

-- Penggunaan
CREATE TABLE nilai (
    nim nim_domain,
    grade grade_domain
);
```

### Atomicity
Nilai dalam domain harus atomic (tidak dapat dipecah lagi).

```
ATOMIC vs NON-ATOMIC

✓ ATOMIC (First Normal Form):
┌──────────┬───────────────┬─────────────┐
│   nim    │     nama      │   telepon   │
├──────────┼───────────────┼─────────────┤
│ 001      │ Ahmad         │ 08123456789 │
│ 002      │ Budi          │ 08198765432 │
└──────────┴───────────────┴─────────────┘

✗ NON-ATOMIC (Violates 1NF):
┌──────────┬───────────────┬───────────────────────────┐
│   nim    │     nama      │        telepon            │
├──────────┼───────────────┼───────────────────────────┤
│ 001      │ Ahmad         │ 08123456789, 08111111111  │  ← Multiple values
│ 002      │ Budi          │ 08198765432               │
└──────────┴───────────────┴───────────────────────────┘
```
```

### 2.4 Karakteristik Relasi

```
KARAKTERISTIK RELASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ORDERING OF TUPLES                                                 │
│     ─────────────────────────                                          │
│     Tuple dalam relasi TIDAK memiliki urutan.                          │
│     {t1, t2, t3} = {t3, t1, t2}                                        │
│                                                                         │
│     Implikasi: ORDER BY diperlukan jika ingin hasil terurut            │
│                                                                         │
│  2. ORDERING OF ATTRIBUTES                                             │
│     ─────────────────────────                                          │
│     Secara teori: Urutan atribut tidak penting                         │
│     (nim, nama) ≡ (nama, nim)                                          │
│                                                                         │
│     Praktik (SQL): Urutan atribut sesuai definisi tabel                │
│                                                                         │
│  3. ATOMIC VALUES                                                       │
│     ───────────────                                                    │
│     Setiap nilai harus atomic (first normal form)                      │
│     Tidak boleh: list, set, nested tuple                               │
│                                                                         │
│  4. NULL VALUES                                                         │
│     ────────────                                                       │
│     NULL = nilai tidak diketahui atau tidak applicable                 │
│     NULL ≠ 0, NULL ≠ "", NULL ≠ FALSE                                  │
│     NULL = NULL → UNKNOWN (bukan TRUE)                                  │
│                                                                         │
│  5. NO DUPLICATE TUPLES                                                 │
│     ──────────────────────                                             │
│     Relasi adalah SET, tidak boleh ada tuple duplikat                  │
│     Dijamin oleh PRIMARY KEY atau UNIQUE constraint                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Jenis-jenis Key

### 3.1 Konsep Key

```
JENIS-JENIS KEY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KEY = Atribut atau kombinasi atribut yang dapat mengidentifikasi      │
│        tuple secara unik dalam relasi                                  │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  MAHASISWA                                                        │ │
│  │  ┌──────────┬──────────────┬───────────┬──────────┬─────────┐    │ │
│  │  │   nim    │     nama     │   email   │  jurusan │   gpa   │    │ │
│  │  ├──────────┼──────────────┼───────────┼──────────┼─────────┤    │ │
│  │  │ 12345001 │ Ahmad Fauzi  │ ahmad@... │    TI    │  3.75   │    │ │
│  │  │ 12345002 │ Siti Aminah  │ siti@...  │    SI    │  3.50   │    │ │
│  │  │ 12345003 │ Budi Santoso │ budi@...  │    TI    │  3.25   │    │ │
│  │  └──────────┴──────────────┴───────────┴──────────┴─────────┘    │ │
│  │       ↑              ↓           ↑                               │ │
│  │       │              │           │                               │ │
│  │  CANDIDATE      NOT KEY     CANDIDATE                            │ │
│  │    KEY 1        (bisa       KEY 2                                │ │
│  │                 duplikat)                                         │ │
│  │       │                          │                               │ │
│  │       ▼                          │                               │ │
│  │  PRIMARY KEY                     │                               │ │
│  │  (dipilih)                 ALTERNATE KEY                         │ │
│  │                           (tidak dipilih)                        │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Jenis Key Detail

```markdown
## Super Key
Kumpulan atribut yang dapat mengidentifikasi tuple secara unik.
Boleh mengandung atribut yang tidak diperlukan (redundant).

```
Super Keys untuk MAHASISWA:
• {nim}
• {email}
• {nim, nama}
• {nim, email}
• {nim, nama, jurusan}
• {nim, nama, email, jurusan, gpa}  ← semua atribut
```

## Candidate Key
Super key yang minimal (tidak ada atribut redundant).
Jika satu atribut dihapus, tidak lagi unik.

```
Candidate Keys untuk MAHASISWA:
• {nim}      ← minimal, unik
• {email}    ← minimal, unik

Bukan Candidate Key:
• {nim, nama}  ← nim sudah cukup, nama redundant
```

## Primary Key
Candidate key yang dipilih sebagai identifier utama.
Setiap tabel hanya memiliki SATU primary key.

```sql
CREATE TABLE mahasiswa (
    nim VARCHAR(10) PRIMARY KEY,
    nama VARCHAR(100),
    email VARCHAR(100) UNIQUE,  -- alternate key
    jurusan VARCHAR(50),
    gpa DECIMAL(3,2)
);
```

## Alternate Key (Secondary Key)
Candidate key yang tidak dipilih sebagai primary key.

```
Primary Key: nim
Alternate Key: email
```

## Composite Key
Key yang terdiri dari lebih dari satu atribut.

```sql
CREATE TABLE nilai (
    nim VARCHAR(10),
    kode_mk VARCHAR(10),
    semester VARCHAR(10),
    grade CHAR(1),
    PRIMARY KEY (nim, kode_mk, semester)  -- composite key
);
```

## Foreign Key
Atribut yang mereferensi primary key di tabel lain.
Menjaga referential integrity.

```sql
CREATE TABLE nilai (
    nim VARCHAR(10),
    kode_mk VARCHAR(10),
    grade CHAR(1),
    FOREIGN KEY (nim) REFERENCES mahasiswa(nim),
    FOREIGN KEY (kode_mk) REFERENCES matakuliah(kode)
);
```
```

### 3.3 Diagram Relasi dengan Keys

```
RELASI ANTAR TABEL DENGAN KEYS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│    MAHASISWA                           MATAKULIAH                       │
│    ┌──────────────────────┐           ┌──────────────────────┐         │
│    │ nim      PK          │           │ kode     PK          │         │
│    │ nama                 │           │ nama                 │         │
│    │ email    UNIQUE      │           │ sks                  │         │
│    │ jurusan              │           │ semester             │         │
│    │ gpa                  │           └──────────────────────┘         │
│    └──────────────────────┘                      ▲                      │
│               ▲                                  │                      │
│               │                                  │                      │
│               │                                  │                      │
│               │         NILAI                    │                      │
│               │    ┌──────────────────────┐     │                      │
│               └────│ nim      FK, PK      │─────┘                      │
│                    │ kode_mk  FK, PK      │                            │
│                    │ semester    PK       │                            │
│                    │ grade                │                            │
│                    └──────────────────────┘                            │
│                                                                         │
│    LEGEND:                                                              │
│    PK = Primary Key                                                     │
│    FK = Foreign Key                                                     │
│    UNIQUE = Alternate Key                                               │
│                                                                         │
│    RELASI:                                                              │
│    • MAHASISWA (1) ─────────── (N) NILAI                               │
│    • MATAKULIAH (1) ────────── (N) NILAI                               │
│    • MAHASISWA (M) ─── NILAI ─── (N) MATAKULIAH                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Integrity Constraints

### 4.1 Jenis-jenis Constraint

```
INTEGRITY CONSTRAINTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONSTRAINT = Aturan yang menjaga konsistensi dan kebenaran data       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  1. DOMAIN CONSTRAINT                                            │ │
│  │     └── Nilai harus dalam domain yang valid                      │ │
│  │         Contoh: gpa harus DECIMAL(3,2) antara 0.00-4.00          │ │
│  │                                                                   │ │
│  │  2. KEY CONSTRAINT                                               │ │
│  │     └── Primary key harus unik dan NOT NULL                      │ │
│  │         Contoh: nim tidak boleh duplikat                         │ │
│  │                                                                   │ │
│  │  3. ENTITY INTEGRITY CONSTRAINT                                  │ │
│  │     └── Primary key tidak boleh NULL                             │ │
│  │         Contoh: nim tidak boleh kosong                           │ │
│  │                                                                   │ │
│  │  4. REFERENTIAL INTEGRITY CONSTRAINT                             │ │
│  │     └── Foreign key harus mereferensi nilai yang ada             │ │
│  │         Contoh: nim di NILAI harus ada di MAHASISWA              │ │
│  │                                                                   │ │
│  │  5. SEMANTIC CONSTRAINT (Business Rules)                         │ │
│  │     └── Aturan bisnis yang spesifik                              │ │
│  │         Contoh: Mahasiswa maksimal mengambil 24 SKS              │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Implementasi Constraint dalam SQL

```sql
-- 1. DOMAIN CONSTRAINT
CREATE TABLE mahasiswa (
    nim VARCHAR(10),
    nama VARCHAR(100) NOT NULL,
    gpa DECIMAL(3,2) CHECK (gpa >= 0.00 AND gpa <= 4.00),
    jurusan VARCHAR(50) CHECK (jurusan IN ('TI', 'SI', 'MI', 'KA')),
    angkatan INT CHECK (angkatan >= 2000 AND angkatan <= 2099)
);

-- 2. KEY CONSTRAINT
CREATE TABLE mahasiswa (
    nim VARCHAR(10) PRIMARY KEY,  -- implicit UNIQUE + NOT NULL
    email VARCHAR(100) UNIQUE     -- alternate key
);

-- 3. ENTITY INTEGRITY (otomatis dengan PRIMARY KEY)
CREATE TABLE mahasiswa (
    nim VARCHAR(10) PRIMARY KEY,  -- NOT NULL otomatis
    nama VARCHAR(100) NOT NULL    -- explicit NOT NULL
);

-- 4. REFERENTIAL INTEGRITY
CREATE TABLE nilai (
    nim VARCHAR(10),
    kode_mk VARCHAR(10),
    grade CHAR(1),
    
    -- Foreign key dengan action
    FOREIGN KEY (nim) REFERENCES mahasiswa(nim)
        ON DELETE CASCADE      -- Hapus nilai jika mahasiswa dihapus
        ON UPDATE CASCADE,     -- Update nim jika mahasiswa diupdate
    
    FOREIGN KEY (kode_mk) REFERENCES matakuliah(kode)
        ON DELETE RESTRICT     -- Tidak boleh hapus MK jika ada nilai
        ON UPDATE CASCADE
);

-- 5. SEMANTIC CONSTRAINT (menggunakan CHECK atau TRIGGER)
CREATE TABLE pendaftaran_krs (
    nim VARCHAR(10),
    semester VARCHAR(10),
    total_sks INT CHECK (total_sks <= 24),  -- max 24 SKS
    
    CONSTRAINT check_semester 
        CHECK (semester ~ '^20[0-9]{2}-[12]$')  -- format: 2024-1
);

-- Constraint kompleks dengan TRIGGER
CREATE OR REPLACE FUNCTION check_max_sks()
RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT SUM(sks) FROM krs k 
        JOIN matakuliah m ON k.kode_mk = m.kode 
        WHERE k.nim = NEW.nim AND k.semester = NEW.semester) > 24 
    THEN
        RAISE EXCEPTION 'Total SKS melebihi 24';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### 4.3 Referential Integrity Actions

```
REFERENTIAL INTEGRITY ACTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Ketika parent row di-DELETE atau di-UPDATE:                           │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  1. CASCADE                                                       │ │
│  │     └── Perubahan di parent diteruskan ke child                  │ │
│  │         DELETE parent → DELETE semua child                       │ │
│  │         UPDATE parent key → UPDATE semua child FK                │ │
│  │                                                                   │ │
│  │  2. RESTRICT (atau NO ACTION)                                    │ │
│  │     └── Tidak boleh jika masih ada child                         │ │
│  │         DELETE parent → ERROR jika ada child                     │ │
│  │         UPDATE parent key → ERROR jika ada child                 │ │
│  │                                                                   │ │
│  │  3. SET NULL                                                      │ │
│  │     └── Child FK diset NULL                                      │ │
│  │         DELETE parent → SET child FK = NULL                      │ │
│  │         (FK harus nullable)                                       │ │
│  │                                                                   │ │
│  │  4. SET DEFAULT                                                   │ │
│  │     └── Child FK diset ke nilai default                          │ │
│  │         DELETE parent → SET child FK = DEFAULT                   │ │
│  │         (FK harus punya default value)                           │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  CONTOH:                                                                │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  MAHASISWA          NILAI                                        │ │
│  │  ┌────────┐        ┌────────┬────────┐                          │ │
│  │  │nim: 001│───────▶│nim: 001│grade: A│                          │ │
│  │  └────────┘        │nim: 001│grade: B│                          │ │
│  │                    └────────┴────────┘                          │ │
│  │                                                                   │ │
│  │  DELETE FROM mahasiswa WHERE nim = '001';                        │ │
│  │                                                                   │ │
│  │  CASCADE    → Semua nilai nim 001 ikut terhapus                  │ │
│  │  RESTRICT   → ERROR: masih ada nilai yang mereferensi            │ │
│  │  SET NULL   → nilai.nim menjadi NULL (jika diizinkan)            │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Skema Relasional

### 5.1 Komponen Skema

```
KOMPONEN SKEMA RELASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATABASE SCHEMA = Deskripsi struktur database                         │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  RELATION SCHEMA                                                  │ │
│  │  R(A₁:D₁, A₂:D₂, ..., Aₙ:Dₙ)                                      │ │
│  │                                                                   │ │
│  │  Contoh:                                                          │ │
│  │  MAHASISWA(nim:VARCHAR(10), nama:VARCHAR(100),                   │ │
│  │            jurusan:VARCHAR(50), gpa:DECIMAL(3,2))                │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  DATABASE SCHEMA                                                  │ │
│  │  S = {R₁, R₂, ..., Rₘ} + CONSTRAINTS                             │ │
│  │                                                                   │ │
│  │  Contoh:                                                          │ │
│  │  AKADEMIK = {                                                     │ │
│  │      MAHASISWA(nim, nama, jurusan, gpa),                         │ │
│  │      MATAKULIAH(kode, nama, sks),                                │ │
│  │      DOSEN(nip, nama, bidang),                                   │ │
│  │      NILAI(nim, kode_mk, semester, grade),                       │ │
│  │      MENGAJAR(nip, kode_mk, semester)                            │ │
│  │  }                                                                │ │
│  │                                                                   │ │
│  │  CONSTRAINTS:                                                     │ │
│  │  • PK(MAHASISWA) = {nim}                                         │ │
│  │  • PK(MATAKULIAH) = {kode}                                       │ │
│  │  • PK(NILAI) = {nim, kode_mk, semester}                          │ │
│  │  • FK(NILAI.nim) → MAHASISWA.nim                                 │ │
│  │  • FK(NILAI.kode_mk) → MATAKULIAH.kode                           │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  RELATION STATE (Instance)                                       │ │
│  │  = Isi aktual dari relasi pada waktu tertentu                    │ │
│  │                                                                   │ │
│  │  MAHASISWA (state pada 2024-12-13):                              │ │
│  │  ┌──────────┬───────────────┬──────────┬─────────┐               │ │
│  │  │   nim    │     nama      │  jurusan │   gpa   │               │ │
│  │  ├──────────┼───────────────┼──────────┼─────────┤               │ │
│  │  │ 12345001 │ Ahmad Fauzi   │    TI    │  3.75   │               │ │
│  │  │ 12345002 │ Siti Aminah   │    SI    │  3.50   │               │ │
│  │  └──────────┴───────────────┴──────────┴─────────┘               │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Contoh Skema Database Lengkap

```sql
-- DATABASE SCHEMA: SISTEM_AKADEMIK

-- Relasi MAHASISWA
CREATE TABLE mahasiswa (
    nim VARCHAR(10) PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    jurusan VARCHAR(50) NOT NULL,
    angkatan INT NOT NULL,
    gpa DECIMAL(3,2) DEFAULT 0.00,
    
    CONSTRAINT chk_gpa CHECK (gpa >= 0.00 AND gpa <= 4.00),
    CONSTRAINT chk_angkatan CHECK (angkatan >= 2000)
);

-- Relasi MATAKULIAH
CREATE TABLE matakuliah (
    kode VARCHAR(10) PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    sks INT NOT NULL,
    semester INT,
    
    CONSTRAINT chk_sks CHECK (sks > 0 AND sks <= 6)
);

-- Relasi DOSEN
CREATE TABLE dosen (
    nip VARCHAR(20) PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE,
    bidang VARCHAR(100)
);

-- Relasi NILAI (Junction table untuk M:N)
CREATE TABLE nilai (
    id SERIAL,
    nim VARCHAR(10) NOT NULL,
    kode_mk VARCHAR(10) NOT NULL,
    semester VARCHAR(10) NOT NULL,
    grade CHAR(1),
    
    PRIMARY KEY (nim, kode_mk, semester),
    FOREIGN KEY (nim) REFERENCES mahasiswa(nim) ON DELETE CASCADE,
    FOREIGN KEY (kode_mk) REFERENCES matakuliah(kode) ON DELETE RESTRICT,
    
    CONSTRAINT chk_grade CHECK (grade IN ('A', 'B', 'C', 'D', 'E'))
);

-- Relasi MENGAJAR
CREATE TABLE mengajar (
    nip VARCHAR(20) NOT NULL,
    kode_mk VARCHAR(10) NOT NULL,
    semester VARCHAR(10) NOT NULL,
    kelas CHAR(1),
    
    PRIMARY KEY (nip, kode_mk, semester),
    FOREIGN KEY (nip) REFERENCES dosen(nip) ON DELETE CASCADE,
    FOREIGN KEY (kode_mk) REFERENCES matakuliah(kode) ON DELETE RESTRICT
);

-- Index untuk optimasi query
CREATE INDEX idx_mahasiswa_jurusan ON mahasiswa(jurusan);
CREATE INDEX idx_nilai_semester ON nilai(semester);
CREATE INDEX idx_mengajar_semester ON mengajar(semester);
```

---

## 6. Aljabar Relasional (Pengantar)

### 6.1 Operasi Dasar

```
OPERASI ALJABAR RELASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Aljabar Relasional = Bahasa formal untuk memanipulasi relasi          │
│  (Basis teoritis dari SQL)                                             │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  OPERASI UNARY (satu relasi):                                    │ │
│  │                                                                   │ │
│  │  1. SELECT (σ) - Filter baris berdasarkan kondisi                │ │
│  │     σ_gpa>3.5 (MAHASISWA)                                         │ │
│  │     SQL: SELECT * FROM mahasiswa WHERE gpa > 3.5                 │ │
│  │                                                                   │ │
│  │  2. PROJECT (π) - Pilih kolom tertentu                           │ │
│  │     π_nim,nama (MAHASISWA)                                        │ │
│  │     SQL: SELECT nim, nama FROM mahasiswa                         │ │
│  │                                                                   │ │
│  │  3. RENAME (ρ) - Ganti nama relasi/atribut                       │ │
│  │     ρ_S(nim,nm) (MAHASISWA)                                       │ │
│  │     SQL: SELECT nim, nama AS nm FROM mahasiswa AS S              │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  OPERASI BINARY (dua relasi):                                    │ │
│  │                                                                   │ │
│  │  4. UNION (∪) - Gabungkan tuple dari dua relasi                  │ │
│  │     MHS_TI ∪ MHS_SI                                               │ │
│  │     SQL: SELECT * FROM mhs_ti UNION SELECT * FROM mhs_si         │ │
│  │                                                                   │ │
│  │  5. INTERSECTION (∩) - Tuple yang ada di kedua relasi            │ │
│  │     MHS_AKTIF ∩ MHS_BEASISWA                                      │ │
│  │     SQL: SELECT * FROM mhs_aktif INTERSECT SELECT * FROM beasiswa│ │
│  │                                                                   │ │
│  │  6. DIFFERENCE (−) - Tuple di R1 yang tidak ada di R2            │ │
│  │     MHS_AKTIF − MHS_CUTI                                          │ │
│  │     SQL: SELECT * FROM mhs_aktif EXCEPT SELECT * FROM mhs_cuti   │ │
│  │                                                                   │ │
│  │  7. CARTESIAN PRODUCT (×) - Kombinasi semua tuple                │ │
│  │     MAHASISWA × MATAKULIAH                                        │ │
│  │     SQL: SELECT * FROM mahasiswa, matakuliah                     │ │
│  │                                                                   │ │
│  │  8. JOIN (⋈) - Gabung berdasarkan kondisi                        │ │
│  │     MAHASISWA ⋈_nim=nim NILAI                                     │ │
│  │     SQL: SELECT * FROM mahasiswa JOIN nilai USING (nim)          │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Contoh Operasi

```markdown
## Contoh Operasi Aljabar Relasional

### Data Sample

MAHASISWA:
┌──────────┬───────────────┬──────────┬─────────┐
│   nim    │     nama      │  jurusan │   gpa   │
├──────────┼───────────────┼──────────┼─────────┤
│ 001      │ Ahmad         │    TI    │  3.75   │
│ 002      │ Budi          │    SI    │  3.50   │
│ 003      │ Citra         │    TI    │  3.25   │
└──────────┴───────────────┴──────────┴─────────┘

NILAI:
┌──────────┬──────────┬─────────┐
│   nim    │  kode_mk │  grade  │
├──────────┼──────────┼─────────┤
│ 001      │  IF101   │    A    │
│ 001      │  IF102   │    B    │
│ 002      │  IF101   │    B    │
└──────────┴──────────┴─────────┘

### 1. SELECT (σ)
Query: Mahasiswa dengan GPA > 3.5
σ_gpa>3.5 (MAHASISWA)

Result:
┌──────────┬───────────────┬──────────┬─────────┐
│ 001      │ Ahmad         │    TI    │  3.75   │
└──────────┴───────────────┴──────────┴─────────┘

SQL: SELECT * FROM mahasiswa WHERE gpa > 3.5;

### 2. PROJECT (π)
Query: Daftar NIM dan Nama
π_nim,nama (MAHASISWA)

Result:
┌──────────┬───────────────┐
│ 001      │ Ahmad         │
│ 002      │ Budi          │
│ 003      │ Citra         │
└──────────┴───────────────┘

SQL: SELECT nim, nama FROM mahasiswa;

### 3. JOIN (⋈)
Query: Mahasiswa dengan nilainya
MAHASISWA ⋈ NILAI

Result:
┌──────────┬───────────────┬──────────┬─────────┬──────────┬─────────┐
│   nim    │     nama      │  jurusan │   gpa   │  kode_mk │  grade  │
├──────────┼───────────────┼──────────┼─────────┼──────────┼─────────┤
│ 001      │ Ahmad         │    TI    │  3.75   │  IF101   │    A    │
│ 001      │ Ahmad         │    TI    │  3.75   │  IF102   │    B    │
│ 002      │ Budi          │    SI    │  3.50   │  IF101   │    B    │
└──────────┴───────────────┴──────────┴─────────┴──────────┴─────────┘

SQL: SELECT * FROM mahasiswa m JOIN nilai n ON m.nim = n.nim;

### 4. Kombinasi Operasi
Query: Nama mahasiswa TI yang mendapat nilai A
π_nama (σ_jurusan='TI' AND grade='A' (MAHASISWA ⋈ NILAI))

Result:
┌───────────────┐
│ Ahmad         │
└───────────────┘

SQL: 
SELECT DISTINCT m.nama 
FROM mahasiswa m 
JOIN nilai n ON m.nim = n.nim 
WHERE m.jurusan = 'TI' AND n.grade = 'A';
```

---

## 7. Latihan

### Soal 1: Identifikasi Key
Diberikan relasi PEGAWAI dengan atribut:
- NIP (Nomor Induk Pegawai)
- Nama
- Email
- NoKTP
- NoHP
- Departemen
- Gaji

a) Identifikasi semua candidate key
b) Tentukan primary key dan alternate key
c) Apakah {Nama, Departemen} bisa menjadi key? Jelaskan!

### Soal 2: Constraint
Tuliskan perintah SQL untuk membuat tabel PESANAN dengan aturan:
- id_pesanan: primary key, auto increment
- id_pelanggan: foreign key ke PELANGGAN(id)
- tanggal: tidak boleh kosong, default hari ini
- total: harus positif
- status: hanya boleh 'pending', 'diproses', 'selesai', 'batal'
- Jika pelanggan dihapus, pesanan juga terhapus

### Soal 3: Referential Integrity
Diberikan skema:
```
DEPARTEMEN(kode_dept PK, nama, lokasi)
PEGAWAI(nip PK, nama, kode_dept FK, gaji)
```

Jelaskan apa yang terjadi pada tabel PEGAWAI jika:
a) ON DELETE CASCADE dan departemen 'IT' dihapus
b) ON DELETE RESTRICT dan departemen 'IT' dihapus (ada pegawai di IT)
c) ON DELETE SET NULL dan departemen 'IT' dihapus

### Soal 4: Aljabar Relasional
Tuliskan ekspresi aljabar relasional dan SQL untuk:
a) Semua mahasiswa jurusan 'TI'
b) NIM dan nama mahasiswa yang IPK-nya di atas 3.5
c) Nama mahasiswa yang mengambil mata kuliah 'IF101'

---

## 8. Ringkasan

```
RINGKASAN MODEL RELASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP DASAR:                                                          │
│  ├── Relasi = Tabel (baris = tuple, kolom = atribut)                   │
│  ├── Domain = Kumpulan nilai valid untuk atribut                       │
│  ├── Degree = Jumlah atribut                                           │
│  └── Cardinality = Jumlah tuple                                        │
│                                                                         │
│  JENIS KEY:                                                             │
│  ├── Super Key = Atribut yang mengidentifikasi tuple                   │
│  ├── Candidate Key = Super key minimal                                 │
│  ├── Primary Key = Candidate key terpilih                              │
│  ├── Alternate Key = Candidate key tidak terpilih                      │
│  ├── Composite Key = Key dengan >1 atribut                             │
│  └── Foreign Key = Referensi ke PK di tabel lain                       │
│                                                                         │
│  INTEGRITY CONSTRAINTS:                                                 │
│  ├── Domain Constraint = Nilai harus dalam domain                      │
│  ├── Key Constraint = PK harus unik                                    │
│  ├── Entity Integrity = PK tidak boleh NULL                            │
│  ├── Referential Integrity = FK harus mereferensi nilai valid          │
│  └── Semantic Constraint = Aturan bisnis                               │
│                                                                         │
│  REFERENTIAL ACTIONS:                                                   │
│  ├── CASCADE = Perubahan diteruskan ke child                           │
│  ├── RESTRICT = Tidak boleh jika ada child                             │
│  ├── SET NULL = Child FK diset NULL                                    │
│  └── SET DEFAULT = Child FK diset default                              │
│                                                                         │
│  ALJABAR RELASIONAL:                                                    │
│  ├── SELECT (σ) = Filter baris                                         │
│  ├── PROJECT (π) = Pilih kolom                                         │
│  ├── UNION (∪) = Gabung relasi                                         │
│  ├── DIFFERENCE (−) = Selisih relasi                                   │
│  └── JOIN (⋈) = Gabung berdasarkan kondisi                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Elmasri, R., & Navathe, S. B. (2015). *Fundamentals of Database Systems* (7th ed.). Pearson. Chapter 3-5.
2. Silberschatz, A., Korth, H. F., & Sudarshan, S. (2019). *Database System Concepts* (7th ed.). McGraw-Hill. Chapter 2, 6.
3. Codd, E. F. (1970). "A Relational Model of Data for Large Shared Data Banks". *Communications of the ACM*, 13(6), 377-387.
4. Date, C. J. (2003). *An Introduction to Database Systems* (8th ed.). Addison-Wesley.

---

**Rujukan Internal:**
- [Sumber: data/raw/dosen/semester-3/basis-data/02-model-relasional.md]
