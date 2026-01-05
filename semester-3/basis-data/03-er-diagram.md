# Entity-Relationship Diagram (ERD)
**Persona:** Dr. Maya Pradipta, S.Kom., M.T.
**Mata Kuliah:** Analisis dan Desain Basis Data
**SKS:**3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Fundamental
**Keywords:** ERD, entity, relationship, atribut, cardinality, notasi Chen, Crow's Foot, pemodelan data, diagram konseptual

---

## 1. Pengantar Entity-Relationship Diagram

### 1.1 Apa itu ERD?

Entity-Relationship Diagram (ERD) adalah teknik pemodelan data konseptual yang digunakan untuk menggambarkan struktur data dan hubungan antar entitas dalam suatu sistem basis data. ERD dikembangkan pertama kali oleh Peter Chen pada tahun 1976.

```
KONSEP DASAR ERD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI ERD                                                           │
│                                                                         │
│  "Diagram yang merepresentasikan entitas (objek), atribut              │
│   (properti), dan relationship (hubungan) dalam suatu domain"          │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                    TIGA KOMPONEN UTAMA ERD                        │ │
│  │                                                                   │ │
│  │     ┌─────────┐                                                   │ │
│  │     │ ENTITY  │  → Objek atau konsep yang dapat diidentifikasi   │ │
│  │     └─────────┘    Contoh: Mahasiswa, Dosen, Mata Kuliah         │ │
│  │                                                                   │ │
│  │     ○ ATTRIBUTE   → Properti yang mendeskripsikan entity         │ │
│  │                     Contoh: NIM, Nama, Alamat                    │ │
│  │                                                                   │ │
│  │     ◇ RELATIONSHIP → Hubungan antar entity                       │ │
│  │                      Contoh: Mengambil, Mengajar                 │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Tujuan dan Manfaat ERD

```
MANFAAT ERD DALAM PERANCANGAN DATABASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. KOMUNIKASI                                                  │   │
│  │     • Bahasa visual yang dipahami developer & stakeholder       │   │
│  │     • Menjembatani gap antara kebutuhan bisnis dan teknis       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  2. DOKUMENTASI                                                 │   │
│  │     • Blueprint struktur data sistem                            │   │
│  │     • Referensi untuk maintenance dan pengembangan              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  3. VALIDASI DESAIN                                             │   │
│  │     • Mendeteksi inkonsistensi sebelum implementasi             │   │
│  │     • Memastikan kelengkapan data yang dibutuhkan               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  4. TRANSISI KE SKEMA FISIK                                     │   │
│  │     • Dasar untuk membuat tabel relasional                      │   │
│  │     • Panduan menentukan primary key dan foreign key            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Komponen ERD

### 2.1 Entity (Entitas)

Entity adalah objek atau konsep dalam dunia nyata yang dapat diidentifikasi secara unik dan memiliki eksistensi independen. Entity direpresentasikan dengan **persegi panjang**.

```
JENIS-JENIS ENTITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. STRONG ENTITY (Entitas Kuat)                                        │
│     • Dapat diidentifikasi secara mandiri                               │
│     • Memiliki primary key sendiri                                      │
│                                                                         │
│     ┌─────────────────┐                                                 │
│     │   MAHASISWA     │  ← Persegi panjang tunggal                      │
│     └─────────────────┘                                                 │
│                                                                         │
│     Contoh: Mahasiswa, Dosen, Produk, Pelanggan                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. WEAK ENTITY (Entitas Lemah)                                         │
│     • Tidak dapat diidentifikasi sendiri                                │
│     • Bergantung pada strong entity (parent)                            │
│     • Memiliki partial key                                              │
│                                                                         │
│     ╔═════════════════╗                                                 │
│     ║  TANGGUNGAN     ║  ← Persegi panjang ganda                        │
│     ╚═════════════════╝                                                 │
│                                                                         │
│     Contoh: Tanggungan (bergantung pada Karyawan)                       │
│             Detail Pesanan (bergantung pada Pesanan)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Attribute (Atribut)

Atribut adalah properti atau karakteristik yang mendeskripsikan suatu entity. Atribut direpresentasikan dengan **oval/elips**.

```
JENIS-JENIS ATRIBUT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SIMPLE ATTRIBUTE (Atribut Sederhana)                                │
│     • Tidak dapat dipecah lagi                                          │
│     • Contoh: NIM, Nama_Depan, Tanggal_Lahir                            │
│                                                                         │
│         ○ NIM                                                           │
│                                                                         │
│  2. COMPOSITE ATTRIBUTE (Atribut Komposit)                              │
│     • Dapat dipecah menjadi sub-atribut                                 │
│     • Contoh: Alamat → Jalan, Kota, Kode_Pos                            │
│                                                                         │
│              ○ Alamat                                                   │
│             /   |   \                                                   │
│            ○    ○    ○                                                  │
│         Jalan Kota Kode_Pos                                             │
│                                                                         │
│  3. DERIVED ATTRIBUTE (Atribut Turunan)                                 │
│     • Nilainya dihitung dari atribut lain                               │
│     • Contoh: Usia (dihitung dari Tanggal_Lahir)                        │
│                                                                         │
│        - - - - -                                                        │
│       (   Usia  )  ← Oval dengan garis putus-putus                      │
│        - - - - -                                                        │
│                                                                         │
│  4. MULTIVALUED ATTRIBUTE (Atribut Multivalued)                         │
│     • Dapat memiliki lebih dari satu nilai                              │
│     • Contoh: No_Telepon (seseorang bisa punya banyak nomor)            │
│                                                                         │
│        ╭─────────────╮                                                  │
│       ╭│ No_Telepon  │╮ ← Oval ganda                                    │
│        ╰─────────────╯                                                  │
│                                                                         │
│  5. KEY ATTRIBUTE (Atribut Kunci)                                       │
│     • Mengidentifikasi entity secara unik                               │
│     • Contoh: NIM untuk Mahasiswa                                       │
│                                                                         │
│         ○ NIM   ← Dengan garis bawah                                    │
│         ‾‾‾‾‾                                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Relationship (Relasi)

Relationship menggambarkan hubungan atau asosiasi antara dua atau lebih entity. Relationship direpresentasikan dengan **belah ketupat (diamond)**.

```
KONSEP RELATIONSHIP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH RELATIONSHIP                                                    │
│                                                                         │
│  ┌───────────┐         ◇          ┌───────────┐                         │
│  │ MAHASISWA │───────MENGAMBIL────│ MATA_KULIAH│                        │
│  └───────────┘                    └───────────┘                         │
│                                                                         │
│  ┌───────────┐         ◇          ┌───────────┐                         │
│  │   DOSEN   │───────MENGAJAR─────│ MATA_KULIAH│                        │
│  └───────────┘                    └───────────┘                         │
│                                                                         │
│  ┌───────────┐         ◇          ┌───────────┐                         │
│  │ PELANGGAN │───────MEMBELI──────│  PRODUK   │                         │
│  └───────────┘                    └───────────┘                         │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  DEGREE OF RELATIONSHIP (Derajat Relasi)                                │
│                                                                         │
│  1. UNARY (Self-relationship)                                           │
│     • Entity berelasi dengan dirinya sendiri                            │
│     • Contoh: Karyawan MELAPOR_KE Karyawan (supervisor)                 │
│                                                                         │
│         ┌───────────┐                                                   │
│         │ KARYAWAN  │──┐                                                │
│         └───────────┘  │ MELAPOR_KE                                     │
│               ▲        │                                                │
│               └────────┘                                                │
│                                                                         │
│  2. BINARY (Paling umum)                                                │
│     • Hubungan antara 2 entity                                          │
│     • Contoh: Mahasiswa MENGAMBIL Mata_Kuliah                           │
│                                                                         │
│  3. TERNARY                                                             │
│     • Hubungan antara 3 entity                                          │
│     • Contoh: Dosen MENGAJAR Mata_Kuliah di Ruangan                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Cardinality (Kardinalitas)

Cardinality menentukan jumlah instance entity yang dapat berpartisipasi dalam suatu relationship.

### 3.1 Jenis-Jenis Cardinality

```
TIPE CARDINALITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ONE-TO-ONE (1:1)                                                    │
│     • Satu instance entity A berhubungan dengan tepat satu              │
│       instance entity B, dan sebaliknya                                 │
│                                                                         │
│     ┌──────────┐    1         1    ┌──────────┐                         │
│     │ KARYAWAN │────────◇─────────│   KTP    │                          │
│     └──────────┘     MEMILIKI      └──────────┘                         │
│                                                                         │
│     Contoh: Setiap karyawan memiliki tepat satu KTP                     │
│             Setiap KTP dimiliki oleh tepat satu karyawan                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. ONE-TO-MANY (1:N)                                                   │
│     • Satu instance entity A berhubungan dengan banyak                  │
│       instance entity B                                                 │
│                                                                         │
│     ┌──────────┐    1         N    ┌──────────┐                         │
│     │ DEPARTEMEN│────────◇─────────│ KARYAWAN │                         │
│     └──────────┘    MENAUNGI       └──────────┘                         │
│                                                                         │
│     Contoh: Satu departemen menaungi banyak karyawan                    │
│             Satu karyawan hanya di satu departemen                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. MANY-TO-MANY (M:N)                                                  │
│     • Banyak instance entity A berhubungan dengan                       │
│       banyak instance entity B                                          │
│                                                                         │
│     ┌──────────┐    M         N    ┌──────────┐                         │
│     │ MAHASISWA│────────◇─────────│MATA_KULIAH│                         │
│     └──────────┘    MENGAMBIL      └──────────┘                         │
│                                                                         │
│     Contoh: Satu mahasiswa dapat mengambil banyak mata kuliah           │
│             Satu mata kuliah dapat diambil banyak mahasiswa             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Participation Constraint

```
PARTICIPATION CONSTRAINT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. TOTAL PARTICIPATION (Mandatory)                                     │
│     • Setiap instance entity HARUS berpartisipasi dalam relasi          │
│     • Digambarkan dengan garis ganda (=)                                │
│                                                                         │
│     ┌──────────┐               ┌──────────┐                             │
│     │ KARYAWAN │═══════◇───────│DEPARTEMEN│                             │
│     └──────────┘   BEKERJA_DI  └──────────┘                             │
│                                                                         │
│     → Setiap karyawan HARUS bekerja di suatu departemen                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. PARTIAL PARTICIPATION (Optional)                                    │
│     • Instance entity TIDAK WAJIB berpartisipasi dalam relasi           │
│     • Digambarkan dengan garis tunggal (─)                              │
│                                                                         │
│     ┌──────────┐               ┌──────────┐                             │
│     │ KARYAWAN │───────◇───────│  PROYEK  │                             │
│     └──────────┘   MENGELOLA   └──────────┘                             │
│                                                                         │
│     → Tidak semua karyawan mengelola proyek                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Notasi Cardinality (Min, Max)

```
NOTASI (MIN, MAX)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Format: (minimum, maximum)                                             │
│                                                                         │
│  • minimum = 0 → Partial participation                                  │
│  • minimum = 1 → Total participation                                    │
│  • maximum = 1 → One                                                    │
│  • maximum = N → Many                                                   │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                        CONTOH                                    │  │
│  │                                                                  │  │
│  │  ┌──────────┐  (1,1)         (0,N)  ┌──────────┐                 │  │
│  │  │ KARYAWAN │────────◇─────────────│DEPARTEMEN│                 │  │
│  │  └──────────┘    BEKERJA_DI        └──────────┘                 │  │
│  │                                                                  │  │
│  │  Karyawan: (1,1) → Setiap karyawan HARUS bekerja di tepat 1 dept│  │
│  │  Departemen: (0,N) → Dept BISA memiliki 0 atau banyak karyawan  │  │
│  │                                                                  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                  TABEL NOTASI                                    │  │
│  │                                                                  │  │
│  │  Notasi    │ Arti                                                │  │
│  │  ─────────────────────────────────────────────────────────────   │  │
│  │  (0, 1)    │ Optional, maksimal 1 (zero or one)                  │  │
│  │  (1, 1)    │ Wajib, tepat 1 (exactly one)                        │  │
│  │  (0, N)    │ Optional, bisa banyak (zero or many)                │  │
│  │  (1, N)    │ Wajib, minimal 1 (one or many)                      │  │
│  │  (M, N)    │ Minimal M, maksimal N                               │  │
│  │                                                                  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Notasi ERD

### 4.1 Notasi Chen (Original)

```
NOTASI CHEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Dikembangkan oleh Peter Chen (1976)                                    │
│  Notasi akademik paling umum                                            │
│                                                                         │
│  SIMBOL-SIMBOL:                                                         │
│                                                                         │
│  ┌─────────────┐                                                        │
│  │   Entity    │     → Persegi panjang                                  │
│  └─────────────┘                                                        │
│                                                                         │
│  ╔═════════════╗                                                        │
│  ║ Weak Entity ║     → Persegi panjang ganda                            │
│  ╚═════════════╝                                                        │
│                                                                         │
│       ○                                                                 │
│    Attribute         → Oval/Elips                                       │
│                                                                         │
│       ◇                                                                 │
│  Relationship        → Belah ketupat (Diamond)                          │
│                                                                         │
│  ═══════════════                                                        │
│  Total Participation → Garis ganda                                      │
│                                                                         │
│  ───────────────                                                        │
│  Partial Participation → Garis tunggal                                  │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  CONTOH ERD NOTASI CHEN:                                                │
│                                                                         │
│                    ○ NIM     ○ Nama                                     │
│                      \       /                                          │
│                 ○ Alamat ─ ┌───────────┐ ─ ○ Email                      │
│                            │ MAHASISWA │                                │
│                            └─────┬─────┘                                │
│                                  │                                      │
│                              1   │                                      │
│                                  │                                      │
│                             ◇────┴────◇                                 │
│                           MENGAMBIL                                     │
│                                  │                                      │
│                              N   │                                      │
│                                  │                                      │
│                            ┌─────┴─────┐                                │
│                            │ MATA_KULIAH│                               │
│                            └───────────┘                                │
│                           /      |      \                               │
│                   ○ Kode_MK   ○ Nama   ○ SKS                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Notasi Crow's Foot (Martin)

```
NOTASI CROW'S FOOT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Dikembangkan oleh James Martin                                         │
│  Populer di tools CASE dan industri                                     │
│                                                                         │
│  SIMBOL CARDINALITY:                                                    │
│                                                                         │
│  ────────○        Zero or One     (0..1)                                │
│                                                                         │
│  ────────│        Exactly One     (1..1)                                │
│                                                                         │
│  ───────<│        One or Many     (1..N)                                │
│                                                                         │
│  ───────○<        Zero or Many    (0..N)                                │
│                                                                         │
│  PENJELASAN SIMBOL:                                                     │
│  • Ring/Circle (○) = "zero" (optional)                                  │
│  • Dash/Line (│) = "one" (mandatory)                                    │
│  • Crow's Foot (<) = "many"                                             │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  CONTOH ERD NOTASI CROW'S FOOT:                                         │
│                                                                         │
│  ┌────────────────┐                    ┌────────────────┐               │
│  │   DEPARTEMEN   │                    │    KARYAWAN    │               │
│  ├────────────────┤                    ├────────────────┤               │
│  │ PK dept_id     │───────────────────<│ FK dept_id     │               │
│  │    nama        │        │          │ PK karyawan_id │               │
│  │    lokasi      │        │          │    nama        │               │
│  └────────────────┘        │          │    jabatan     │               │
│                            │          └────────────────┘               │
│                            │                                            │
│              Satu departemen memiliki banyak karyawan                   │
│              (One-to-Many)                                              │
│                                                                         │
│  ┌────────────────┐                    ┌────────────────┐               │
│  │   MAHASISWA    │                    │  MATA_KULIAH   │               │
│  ├────────────────┤                    ├────────────────┤               │
│  │ PK nim         │>──────────────────<│ PK kode_mk     │               │
│  │    nama        │                    │    nama        │               │
│  │    jurusan     │                    │    sks         │               │
│  └────────────────┘                    └────────────────┘               │
│                                                                         │
│              Many-to-Many (perlu tabel junction)                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Perbandingan Notasi

```
PERBANDINGAN NOTASI ERD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Aspek          │ Notasi Chen        │ Notasi Crow's Foot               │
│  ───────────────────────────────────────────────────────────────────    │
│  Asal           │ Akademik (1976)    │ Industri (James Martin)          │
│  Penggunaan     │ Pendidikan, teori  │ Tools CASE, praktik              │
│  Entity         │ Persegi panjang    │ Persegi + atribut di dalam       │
│  Atribut        │ Oval terpisah      │ List di dalam entity             │
│  Relationship   │ Diamond terpisah   │ Garis dengan simbol              │
│  Cardinality    │ Angka (1, N, M)    │ Simbol visual (○ │ <)            │
│  Readability    │ Lebih verbose      │ Lebih compact                    │
│  Tools          │ Manual drawing     │ ERwin, Visio, MySQL WB           │
│                                                                         │
│  REKOMENDASI:                                                           │
│  • Gunakan Chen untuk pembelajaran konsep                               │
│  • Gunakan Crow's Foot untuk dokumentasi proyek                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Langkah-Langkah Membuat ERD

### 5.1 Proses Perancangan ERD

```
TAHAPAN MEMBUAT ERD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STEP 1: IDENTIFIKASI ENTITY                                            │
│  ───────────────────────────                                            │
│  • Analisis requirement dokumen                                         │
│  • Cari kata benda (noun) yang signifikan                               │
│  • Tentukan mana yang perlu disimpan                                    │
│                                                                         │
│  Contoh Kasus Perpustakaan:                                             │
│  "Anggota dapat meminjam buku. Setiap buku memiliki                     │
│   pengarang dan kategori."                                              │
│                                                                         │
│  Entity: Anggota, Buku, Pengarang, Kategori                             │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  STEP 2: IDENTIFIKASI ATRIBUT                                           │
│  ───────────────────────────                                            │
│  • Tentukan properti setiap entity                                      │
│  • Identifikasi primary key                                             │
│  • Tentukan tipe atribut (simple, composite, derived, multivalued)      │
│                                                                         │
│  Anggota: id_anggota (PK), nama, alamat, telepon, email                 │
│  Buku: isbn (PK), judul, tahun_terbit, stok                             │
│  Pengarang: id_pengarang (PK), nama, negara                             │
│  Kategori: id_kategori (PK), nama_kategori                              │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  STEP 3: IDENTIFIKASI RELATIONSHIP                                      │
│  ─────────────────────────────────                                      │
│  • Cari kata kerja (verb) yang menghubungkan entity                     │
│  • Tentukan cardinality setiap relationship                             │
│                                                                         │
│  • Anggota MEMINJAM Buku (M:N)                                          │
│  • Buku DITULIS_OLEH Pengarang (M:N)                                    │
│  • Buku TERMASUK Kategori (N:1)                                         │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  STEP 4: GAMBAR ERD                                                     │
│  ──────────────────                                                     │
│  • Gunakan notasi yang konsisten                                        │
│  • Letakkan entity secara logis                                         │
│  • Hubungkan dengan garis relationship                                  │
│  • Tambahkan cardinality                                                │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  STEP 5: VALIDASI & REVIEW                                              │
│  ─────────────────────────                                              │
│  • Periksa kelengkapan entity dan atribut                               │
│  • Validasi cardinality dengan stakeholder                              │
│  • Pastikan tidak ada redundansi                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Studi Kasus: ERD Sistem Akademik

```
ERD SISTEM AKADEMIK KAMPUS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                            ┌───────────────┐                            │
│                            │    JURUSAN    │                            │
│                            ├───────────────┤                            │
│                            │ PK kode_jurusan│                           │
│                            │    nama_jurusan│                           │
│                            │    fakultas    │                           │
│                            └───────┬───────┘                            │
│                                    │                                    │
│                                    │ 1                                  │
│                                    │                                    │
│  ┌───────────────┐                 │                 ┌───────────────┐  │
│  │    DOSEN      │                 │                 │  MATA_KULIAH  │  │
│  ├───────────────┤                 │                 ├───────────────┤  │
│  │ PK nip        │                 │                 │ PK kode_mk    │  │
│  │    nama       │                 │                 │    nama_mk    │  │
│  │    email      │                 │                 │    sks        │  │
│  │ FK kode_jurusan│────────────────┤                 │    semester   │  │
│  └───────┬───────┘                 │                 └───────┬───────┘  │
│          │                         │                         │          │
│          │ 1                       │ N                       │ N        │
│          │                         │                         │          │
│          │             ┌───────────┴───────────┐             │          │
│          │             │     MAHASISWA         │             │          │
│          │             ├───────────────────────┤             │          │
│          │             │ PK nim                │             │          │
│          │             │    nama               │             │          │
│          │             │    alamat             │             │          │
│          │             │    tgl_lahir          │             │          │
│          │             │ FK kode_jurusan       │             │          │
│          │             └───────────┬───────────┘             │          │
│          │                         │                         │          │
│          │ N                       │ M                       │          │
│          │                         │                         │          │
│          │             ┌───────────┴───────────┐             │          │
│          └─────────────│      KRS (AMBIL)      │─────────────┘          │
│              MENGAJAR  ├───────────────────────┤    DIAMBIL             │
│                        │ PK FK nim             │                        │
│                        │ PK FK kode_mk         │                        │
│                        │    semester           │                        │
│                        │    tahun_ajaran       │                        │
│                        │    nilai              │                        │
│                        └───────────────────────┘                        │
│                                                                         │
│  PENJELASAN:                                                            │
│  • Mahasiswa N:1 Jurusan (Mahasiswa TERDAFTAR di Jurusan)               │
│  • Dosen N:1 Jurusan (Dosen MENGAJAR di Jurusan)                        │
│  • Mahasiswa M:N Mata_Kuliah via KRS (MENGAMBIL)                        │
│  • Dosen 1:N Mengajar (via tabel terpisah jika diperlukan)              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. ERD to Relational Schema

### 7.1 Aturan Transformasi

```
TRANSFORMASI ERD KE SKEMA RELASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. STRONG ENTITY → TABEL                                               │
│     • Setiap entity menjadi satu tabel                                  │
│     • Atribut entity menjadi kolom                                      │
│     • Key attribute menjadi PRIMARY KEY                                 │
│                                                                         │
│     Entity: MAHASISWA(nim, nama, alamat)                                │
│     Tabel:  mahasiswa(nim PK, nama, alamat)                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. WEAK ENTITY → TABEL dengan COMPOSITE KEY                            │
│     • Partial key + Owner's primary key = Composite PK                  │
│     • Foreign key ke owner entity                                       │
│                                                                         │
│     tanggungan(nama_tanggungan, karyawan_id PK FK, hubungan)            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. RELATIONSHIP 1:1 → FOREIGN KEY                                      │
│     • Tambahkan FK di salah satu tabel (preferably total participation) │
│                                                                         │
│     karyawan(id PK, nama, ktp_id FK UNIQUE)                             │
│     ktp(id PK, nomor, tanggal_terbit)                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. RELATIONSHIP 1:N → FOREIGN KEY                                      │
│     • Tambahkan FK di sisi "Many"                                       │
│                                                                         │
│     departemen(id PK, nama)                                             │
│     karyawan(id PK, nama, departemen_id FK)                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  5. RELATIONSHIP M:N → TABEL JUNCTION                                   │
│     • Buat tabel baru dengan 2 foreign key                              │
│     • Composite primary key dari kedua FK                               │
│     • Atribut relationship masuk ke tabel junction                      │
│                                                                         │
│     mahasiswa(nim PK, nama)                                             │
│     mata_kuliah(kode PK, nama)                                          │
│     krs(nim FK, kode_mk FK, semester, nilai) ← Tabel Junction           │
│         PRIMARY KEY (nim, kode_mk)                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  6. MULTIVALUED ATTRIBUTE → TABEL TERPISAH                              │
│                                                                         │
│     karyawan(id PK, nama)                                               │
│     karyawan_telepon(karyawan_id FK, no_telepon)                        │
│         PRIMARY KEY (karyawan_id, no_telepon)                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Best Practices ERD

```
TIPS DAN BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ✓ DO (LAKUKAN)                                                         │
│  ──────────────                                                         │
│  • Gunakan nama entity dalam bentuk SINGULAR (Mahasiswa, bukan          │
│    Mahasiswa_List)                                                      │
│  • Berikan nama yang jelas dan deskriptif                               │
│  • Konsisten dalam penggunaan notasi                                    │
│  • Validasi dengan domain expert/stakeholder                            │
│  • Dokumentasikan asumsi dan business rules                             │
│  • Review untuk redundansi data                                         │
│  • Mulai dari entity utama, lalu tambah detail                          │
│                                                                         │
│  ✗ DON'T (HINDARI)                                                      │
│  ─────────────────                                                      │
│  • Jangan buat entity untuk derived attribute                           │
│  • Jangan masukkan atribut yang tidak relevan                           │
│  • Hindari relationship tanpa verb yang jelas                           │
│  • Jangan abaikan cardinality constraints                               │
│  • Hindari circular dependencies yang tidak perlu                       │
│  • Jangan terlalu detail di tahap konseptual                            │
│                                                                         │
│  CHECKLIST VALIDASI ERD                                                 │
│  ───────────────────────                                                │
│  □ Setiap entity punya primary key?                                     │
│  □ Semua relationship punya cardinality?                                │
│  □ Participation constraints sudah ditentukan?                          │
│  □ Tidak ada atribut yang seharusnya jadi entity?                       │
│  □ Nama entity dan relationship sudah jelas?                            │
│  □ Semua requirement sudah ter-cover?                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Tools untuk Membuat ERD

```
TOOLS ERD POPULER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GRATIS / OPEN SOURCE                                                   │
│  ─────────────────────                                                  │
│  • Draw.io (diagrams.net) - Web-based, mudah digunakan                  │
│  • MySQL Workbench - Terintegrasi dengan MySQL                          │
│  • pgModeler - Khusus PostgreSQL                                        │
│  • DBeaver - Database tool dengan ERD viewer                            │
│  • Lucidchart (Free tier) - Web-based, kolaboratif                      │
│                                                                         │
│  BERBAYAR / ENTERPRISE                                                  │
│  ───────────────────────                                                │
│  • ERwin Data Modeler - Standar industri                                │
│  • Microsoft Visio - Integrasi Office                                   │
│  • Oracle SQL Developer Data Modeler                                    │
│  • IBM InfoSphere Data Architect                                        │
│  • Sparx Enterprise Architect                                           │
│                                                                         │
│  REKOMENDASI UNTUK MAHASISWA                                            │
│  ─────────────────────────────                                          │
│  1. Draw.io → Untuk tugas dan presentasi                                │
│  2. MySQL Workbench → Untuk praktikum dengan MySQL                      │
│  3. Lucidchart → Untuk kolaborasi tim                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Identifikasi Komponen

Dari deskripsi berikut, identifikasi entity, atribut, dan relationship:

"Sebuah toko online menjual berbagai produk. Setiap produk memiliki kode, nama, harga, dan stok. Pelanggan dapat memesan produk. Setiap pesanan mencatat tanggal dan status pengiriman. Pelanggan memiliki informasi nama, email, dan alamat pengiriman."

### Latihan 2: Tentukan Cardinality

Tentukan cardinality untuk setiap relationship berikut:
1. Siswa dan Kelas (siswa terdaftar di kelas)
2. Buku dan Pengarang
3. Pasien dan Kamar (rawat inap)
4. Karyawan dan Komputer (perusahaan IT)

### Latihan 3: Gambar ERD

Buatlah ERD lengkap (notasi Chen atau Crow's Foot) untuk sistem berikut:
"Sistem reservasi hotel. Tamu dapat memesan kamar. Setiap kamar memiliki tipe (single, double, suite) dengan harga berbeda. Tamu memiliki data nama, no_identitas, dan telepon. Reservasi mencatat tanggal check-in, check-out, dan status pembayaran."

### Latihan 4: Transformasi ke Skema

Ubah ERD dari Latihan 3 menjadi skema relasional dengan menentukan:
- Nama tabel
- Kolom dan tipe data
- Primary key dan foreign key
- Constraints

---

## 11. Ringkasan

```
RINGKASAN MATERI ERD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POIN-POIN PENTING                                                      │
│                                                                         │
│  1. ERD adalah tool pemodelan konseptual untuk mendesain database       │
│                                                                         │
│  2. Tiga komponen utama:                                                │
│     • Entity (persegi panjang) - objek/konsep                           │
│     • Attribute (oval) - properti entity                                │
│     • Relationship (diamond) - hubungan antar entity                    │
│                                                                         │
│  3. Cardinality: 1:1, 1:N, M:N                                          │
│                                                                         │
│  4. Participation: Total (wajib) vs Partial (opsional)                  │
│                                                                         │
│  5. Dua notasi populer: Chen (akademik) dan Crow's Foot (industri)      │
│                                                                         │
│  6. Langkah membuat ERD:                                                │
│     Identifikasi Entity → Atribut → Relationship → Gambar → Validasi    │
│                                                                         │
│  7. Transformasi ke skema relasional mengikuti aturan standar           │
│                                                                         │
│  8. Validasi ERD dengan stakeholder sebelum implementasi                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

### Sumber Internal
- [01-pengantar-basis-data.md](./01-pengantar-basis-data.md)
- [02-model-relasional.md](./02-model-relasional.md)

### Sumber Eksternal
1. Elmasri, R. & Navathe, S.B. (2016). *Fundamentals of Database Systems* (7th ed.). Pearson. Chapter 3: Data Modeling Using the Entity-Relationship Model
2. Connolly, T. & Begg, C. (2015). *Database Systems: A Practical Approach to Design, Implementation, and Management* (6th ed.). Pearson. Chapter 11: Entity-Relationship Modelling
3. Chen, P.P.S. (1976). *The Entity-Relationship Model—Toward a Unified View of Data*. ACM Transactions on Database Systems.
4. Silberschatz, A., Korth, H.F., & Sudarshan, S. (2019). *Database System Concepts* (7th ed.). McGraw-Hill. Chapter 6: Entity-Relationship Model
5. Draw.io Documentation: https://www.diagrams.net/doc/
6. MySQL Workbench ERD Tutorial: https://dev.mysql.com/doc/workbench/en/wb-data-modeling.html
