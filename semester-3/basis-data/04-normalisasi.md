# Normalisasi Basis Data
**Persona:** Dr. Maya Pradipta, S.Kom., M.T.
**Mata Kuliah:** Analisis dan Desain Basis Data
**SKS:**3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** normalisasi, 1NF, 2NF, 3NF, BCNF, functional dependency, denormalisasi, redundansi, anomali

---

## 1. Pengantar Normalisasi

### 1.1 Apa itu Normalisasi?

Normalisasi adalah proses sistematis untuk mengorganisasi data dalam basis data relasional dengan tujuan mengurangi redundansi data dan meningkatkan integritas data. Proses ini melibatkan pembagian tabel besar menjadi tabel-tabel yang lebih kecil dan mendefinisikan relasi antar tabel tersebut.

```
KONSEP DASAR NORMALISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI NORMALISASI                                                   │
│                                                                         │
│  "Teknik desain database yang mengorganisasi tabel untuk               │
│   meminimalkan redundansi dan ketergantungan data dengan               │
│   membagi tabel besar menjadi tabel-tabel yang lebih kecil"            │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                     TUJUAN NORMALISASI                            │ │
│  │                                                                   │ │
│  │  1. Menghilangkan redundansi data                                 │ │
│  │  2. Memastikan ketergantungan data yang logis                     │ │
│  │  3. Memudahkan pemeliharaan data                                  │ │
│  │  4. Mencegah anomali data (insert, update, delete)                │ │
│  │  5. Mengoptimalkan penggunaan storage                             │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  Dikembangkan oleh Edgar F. Codd (1970-1972)                           │
│  Bapak Model Relasional dan Normalisasi                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Mengapa Perlu Normalisasi?

```
MASALAH TANPA NORMALISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH TABEL TIDAK TERNORMALISASI:                                    │
│                                                                         │
│  PESANAN_LENGKAP                                                        │
│  ┌────────┬───────────┬────────────┬─────────┬───────┬────────┬──────┐ │
│  │Order_ID│Pelanggan  │Alamat      │Produk   │Harga  │Jumlah  │Total │ │
│  ├────────┼───────────┼────────────┼─────────┼───────┼────────┼──────┤ │
│  │ 001    │ Ahmad     │ Jakarta    │ Laptop  │ 10jt  │  1     │ 10jt │ │
│  │ 001    │ Ahmad     │ Jakarta    │ Mouse   │ 200rb │  2     │400rb │ │
│  │ 002    │ Budi      │ Bandung    │ Laptop  │ 10jt  │  1     │ 10jt │ │
│  │ 003    │ Ahmad     │ Jakarta    │ Keyboard│ 500rb │  1     │500rb │ │
│  └────────┴───────────┴────────────┴─────────┴───────┴────────┴──────┘ │
│                                                                         │
│  MASALAH YANG MUNCUL:                                                   │
│                                                                         │
│  1. REDUNDANSI DATA                                                     │
│     • "Ahmad" dan "Jakarta" disimpan berulang kali                     │
│     • "Laptop" dan "10jt" juga berulang                                │
│     • Memboroskan storage dan bandwidth                                 │
│                                                                         │
│  2. INSERT ANOMALY                                                      │
│     • Tidak bisa menambah produk baru tanpa ada pesanan                │
│     • Tidak bisa menambah pelanggan tanpa ada transaksi                │
│                                                                         │
│  3. UPDATE ANOMALY                                                      │
│     • Jika Ahmad pindah alamat, harus update banyak baris              │
│     • Jika harga Laptop berubah, harus update semua baris Laptop       │
│     • Risiko inkonsistensi jika ada yang terlewat                      │
│                                                                         │
│  4. DELETE ANOMALY                                                      │
│     • Jika hapus pesanan 002, data Budi hilang sepenuhnya              │
│     • Kehilangan informasi pelanggan yang masih valid                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Functional Dependency

### 2.1 Konsep Functional Dependency (FD)

Functional Dependency adalah konsep fundamental dalam normalisasi yang menjelaskan hubungan ketergantungan antar atribut dalam sebuah relasi.

```
FUNCTIONAL DEPENDENCY (FD)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI                                                               │
│                                                                         │
│  X → Y                                                                  │
│  "X secara fungsional menentukan Y"                                    │
│  "Jika nilai X sama, maka nilai Y pasti sama"                          │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  CONTOH:                                                          │ │
│  │                                                                   │ │
│  │  NIM → Nama_Mahasiswa                                             │ │
│  │  (Dari NIM, kita bisa tentukan Nama secara unik)                  │ │
│  │                                                                   │ │
│  │  Kode_MK → Nama_MK, SKS                                           │ │
│  │  (Dari Kode MK, kita tahu Nama MK dan jumlah SKS)                 │ │
│  │                                                                   │ │
│  │  {NIM, Kode_MK} → Nilai                                           │ │
│  │  (Dari kombinasi NIM dan Kode_MK, kita tentukan Nilai)            │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  NOTASI:                                                                │
│  • X disebut DETERMINANT (penentu)                                     │
│  • Y disebut DEPENDENT (yang ditentukan)                               │
│  • X → Y dibaca "X menentukan Y"                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Jenis-Jenis Functional Dependency

```
JENIS FUNCTIONAL DEPENDENCY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FULL FUNCTIONAL DEPENDENCY                                          │
│     Y bergantung sepenuhnya pada seluruh X (bukan sebagian)            │
│                                                                         │
│     {NIM, Kode_MK} → Nilai     ✓ Full FD                               │
│     (Nilai bergantung pada KEDUA atribut, bukan salah satu)            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. PARTIAL FUNCTIONAL DEPENDENCY                                       │
│     Y bergantung pada SEBAGIAN dari X (composite key)                  │
│                                                                         │
│     {NIM, Kode_MK} → Nama_MK   ✗ Partial FD                            │
│     (Nama_MK hanya bergantung pada Kode_MK saja)                       │
│                                                                         │
│     MASALAH: Melanggar 2NF                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. TRANSITIVE FUNCTIONAL DEPENDENCY                                    │
│     X → Y dan Y → Z, maka X → Z secara transitif                       │
│                                                                         │
│     NIM → Kode_Jurusan                                                  │
│     Kode_Jurusan → Nama_Jurusan                                        │
│     ─────────────────────────────                                       │
│     NIM → Nama_Jurusan (Transitif)                                      │
│                                                                         │
│     MASALAH: Melanggar 3NF                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Bentuk Normal Pertama (1NF)

### 3.1 Definisi 1NF

```
FIRST NORMAL FORM (1NF)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ATURAN 1NF:                                                            │
│                                                                         │
│  1. Setiap kolom hanya berisi nilai ATOMIC (tidak dapat dipecah)       │
│  2. Setiap kolom memiliki nama yang unik                               │
│  3. Urutan baris dan kolom tidak penting                               │
│  4. Tidak ada repeating groups (kelompok berulang)                     │
│  5. Setiap baris harus unik (ada primary key)                          │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  INTI 1NF: Semua nilai harus ATOMIC (tunggal)                     │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Penerapan 1NF

```
CONTOH TRANSFORMASI KE 1NF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEBELUM 1NF (Melanggar - Multivalued):                                │
│                                                                         │
│  MAHASISWA                                                              │
│  ┌────────┬───────────┬─────────────────────────────┐                  │
│  │  NIM   │   Nama    │         Telepon             │                  │
│  ├────────┼───────────┼─────────────────────────────┤                  │
│  │  001   │  Ahmad    │ 08123456789, 08111111111    │ ← Tidak atomic   │
│  │  002   │  Budi     │ 08198765432                 │                  │
│  │  003   │  Citra    │ 08155555555, 08166666666,   │ ← Tidak atomic   │
│  │        │           │ 08177777777                 │                  │
│  └────────┴───────────┴─────────────────────────────┘                  │
│                                                                         │
│  SOLUSI 1: Pisahkan ke tabel terpisah                                  │
│  ─────────────────────────────────────                                 │
│                                                                         │
│  MAHASISWA                    TELEPON_MAHASISWA                         │
│  ┌────────┬───────────┐      ┌────────┬─────────────┐                  │
│  │  NIM   │   Nama    │      │  NIM   │   Telepon   │                  │
│  ├────────┼───────────┤      ├────────┼─────────────┤                  │
│  │  001   │  Ahmad    │      │  001   │ 08123456789 │                  │
│  │  002   │  Budi     │      │  001   │ 08111111111 │                  │
│  │  003   │  Citra    │      │  002   │ 08198765432 │                  │
│  └────────┴───────────┘      │  003   │ 08155555555 │                  │
│                              │  003   │ 08166666666 │                  │
│                              │  003   │ 08177777777 │                  │
│                              └────────┴─────────────┘                  │
│                                                                         │
│  SOLUSI 2: Pecah menjadi baris terpisah (jika sedikit)                 │
│  ───────────────────────────────────────────────────                   │
│                                                                         │
│  MAHASISWA                                                              │
│  ┌────────┬───────────┬─────────────┐                                  │
│  │  NIM   │   Nama    │   Telepon   │                                  │
│  ├────────┼───────────┼─────────────┤                                  │
│  │  001   │  Ahmad    │ 08123456789 │                                  │
│  │  001   │  Ahmad    │ 08111111111 │ (PK berubah: NIM + Telepon)      │
│  │  002   │  Budi     │ 08198765432 │                                  │
│  │  ...   │  ...      │  ...        │                                  │
│  └────────┴───────────┴─────────────┘                                  │
│                                                                         │
│  REKOMENDASI: Solusi 1 lebih baik (menghindari redundansi nama)        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Bentuk Normal Kedua (2NF)

### 4.1 Definisi 2NF

```
SECOND NORMAL FORM (2NF)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYARAT 2NF:                                                            │
│                                                                         │
│  1. Sudah memenuhi 1NF                                                  │
│  2. Tidak ada PARTIAL DEPENDENCY                                        │
│     (Semua atribut non-key bergantung PENUH pada primary key)          │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  INTI 2NF: Hilangkan ketergantungan pada SEBAGIAN primary key     │ │
│  │  (Khusus untuk tabel dengan COMPOSITE PRIMARY KEY)                │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  CATATAN:                                                               │
│  Jika primary key hanya SATU atribut, tabel 1NF otomatis 2NF           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Penerapan 2NF

```
CONTOH TRANSFORMASI KE 2NF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEBELUM 2NF (1NF tapi ada Partial Dependency):                        │
│                                                                         │
│  NILAI_KULIAH                                                           │
│  ┌────────┬─────────┬───────────┬──────────┬─────┬───────┐             │
│  │  NIM   │ Kode_MK │Nama_Mhs   │ Nama_MK  │ SKS │ Nilai │             │
│  ├────────┼─────────┼───────────┼──────────┼─────┼───────┤             │
│  │  001   │  IF101  │ Ahmad     │ Basis Data│  3 │   A   │             │
│  │  001   │  IF102  │ Ahmad     │ Algoritma│  3 │   B   │             │
│  │  002   │  IF101  │ Budi      │ Basis Data│  3 │   B   │             │
│  └────────┴─────────┴───────────┴──────────┴─────┴───────┘             │
│                                                                         │
│  PRIMARY KEY: {NIM, Kode_MK}                                            │
│                                                                         │
│  FUNCTIONAL DEPENDENCIES:                                               │
│  • {NIM, Kode_MK} → Nilai          ✓ Full FD (OK)                      │
│  • NIM → Nama_Mhs                   ✗ Partial FD (Masalah!)            │
│  • Kode_MK → Nama_MK, SKS          ✗ Partial FD (Masalah!)            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SETELAH 2NF (Dekomposisi):                                            │
│                                                                         │
│  MAHASISWA                MATA_KULIAH              NILAI                │
│  ┌────────┬───────────┐  ┌─────────┬─────────┬───┐ ┌────────┬─────────┬───────┐
│  │  NIM   │ Nama_Mhs  │  │ Kode_MK │ Nama_MK │SKS│ │  NIM   │ Kode_MK │ Nilai │
│  ├────────┼───────────┤  ├─────────┼─────────┼───┤ ├────────┼─────────┼───────┤
│  │  001   │ Ahmad     │  │ IF101   │Basis Data│ 3│ │  001   │  IF101  │   A   │
│  │  002   │ Budi      │  │ IF102   │Algoritma│ 3│ │  001   │  IF102  │   B   │
│  └────────┴───────────┘  └─────────┴─────────┴───┘ │  002   │  IF101  │   B   │
│                                                    └────────┴─────────┴───────┘
│                                                                         │
│  Sekarang:                                                              │
│  • MAHASISWA: NIM → Nama_Mhs (Full FD)                                 │
│  • MATA_KULIAH: Kode_MK → Nama_MK, SKS (Full FD)                       │
│  • NILAI: {NIM, Kode_MK} → Nilai (Full FD)                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Bentuk Normal Ketiga (3NF)

### 5.1 Definisi 3NF

```
THIRD NORMAL FORM (3NF)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYARAT 3NF:                                                            │
│                                                                         │
│  1. Sudah memenuhi 2NF                                                  │
│  2. Tidak ada TRANSITIVE DEPENDENCY                                     │
│     (Atribut non-key tidak bergantung pada atribut non-key lain)       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  INTI 3NF: Atribut non-key harus bergantung LANGSUNG pada         │ │
│  │  primary key, bukan melalui atribut non-key lain                  │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  DEFINISI FORMAL:                                                       │
│  Untuk setiap FD: X → A, berlaku salah satu:                           │
│  • X adalah superkey, ATAU                                             │
│  • A adalah bagian dari candidate key (prime attribute)                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Contoh Penerapan 3NF

```
CONTOH TRANSFORMASI KE 3NF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEBELUM 3NF (2NF tapi ada Transitive Dependency):                     │
│                                                                         │
│  MAHASISWA                                                              │
│  ┌────────┬───────────┬─────────────┬───────────────┐                  │
│  │  NIM   │   Nama    │ Kode_Jurusan│ Nama_Jurusan  │                  │
│  ├────────┼───────────┼─────────────┼───────────────┤                  │
│  │  001   │  Ahmad    │     TI      │ Teknik Inform │                  │
│  │  002   │  Budi     │     SI      │ Sistem Inform │                  │
│  │  003   │  Citra    │     TI      │ Teknik Inform │                  │
│  └────────┴───────────┴─────────────┴───────────────┘                  │
│                                                                         │
│  PRIMARY KEY: NIM                                                       │
│                                                                         │
│  FUNCTIONAL DEPENDENCIES:                                               │
│  • NIM → Nama, Kode_Jurusan, Nama_Jurusan                              │
│  • Kode_Jurusan → Nama_Jurusan        ← TRANSITIVE DEPENDENCY!         │
│                                                                         │
│  MASALAH:                                                               │
│  • Nama_Jurusan bergantung pada Kode_Jurusan (bukan PK)               │
│  • Redundansi: "Teknik Inform" disimpan 2 kali                        │
│  • Update anomaly: ganti nama jurusan harus update banyak baris       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SETELAH 3NF (Dekomposisi):                                            │
│                                                                         │
│  MAHASISWA                            JURUSAN                           │
│  ┌────────┬───────────┬─────────────┐ ┌─────────────┬───────────────┐  │
│  │  NIM   │   Nama    │ Kode_Jurusan│ │ Kode_Jurusan│ Nama_Jurusan  │  │
│  ├────────┼───────────┼─────────────┤ ├─────────────┼───────────────┤  │
│  │  001   │  Ahmad    │     TI      │ │     TI      │ Teknik Inform │  │
│  │  002   │  Budi     │     SI      │ │     SI      │ Sistem Inform │  │
│  │  003   │  Citra    │     TI      │ └─────────────┴───────────────┘  │
│  └────────┴───────────┴─────────────┘                                  │
│        FK ─────────────────────────────────────┘                       │
│                                                                         │
│  Sekarang:                                                              │
│  • Tidak ada transitive dependency                                     │
│  • Nama_Jurusan hanya disimpan 1x per jurusan                         │
│  • Update nama jurusan hanya di 1 tempat                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Boyce-Codd Normal Form (BCNF)

### 6.1 Definisi BCNF

```
BOYCE-CODD NORMAL FORM (BCNF)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BCNF adalah versi lebih ketat dari 3NF                                │
│  Dikembangkan oleh Raymond Boyce dan Edgar Codd (1974)                 │
│                                                                         │
│  SYARAT BCNF:                                                           │
│                                                                         │
│  Untuk setiap functional dependency X → Y:                             │
│  • X HARUS berupa SUPERKEY                                             │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  INTI BCNF: Setiap determinant harus superkey                     │ │
│  │  (Lebih ketat dari 3NF)                                           │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  PERBEDAAN 3NF vs BCNF:                                                │
│  • 3NF mengizinkan A bagian dari candidate key                         │
│  • BCNF tidak mengizinkan pengecualian apapun                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Contoh BCNF

```
CONTOH KASUS BCNF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SKENARIO: Sistem Penjadwalan Kuliah                                   │
│  Aturan Bisnis:                                                         │
│  • Satu mahasiswa bisa punya banyak mata kuliah                        │
│  • Satu dosen hanya mengajar SATU mata kuliah                          │
│  • Satu mata kuliah bisa diajar banyak dosen                           │
│                                                                         │
│  JADWAL_KULIAH (Memenuhi 3NF tapi BUKAN BCNF)                          │
│  ┌────────┬─────────┬───────────┐                                      │
│  │  NIM   │  Dosen  │  Mata_Kuliah │                                   │
│  ├────────┼─────────┼───────────┤                                      │
│  │  001   │ Pak Ali │ Basis Data│                                      │
│  │  001   │ Bu Ani  │ Algoritma │                                      │
│  │  002   │ Pak Ali │ Basis Data│                                      │
│  │  002   │ Pak Budi│ Basis Data│                                      │
│  └────────┴─────────┴───────────┘                                      │
│                                                                         │
│  CANDIDATE KEYS:                                                        │
│  • {NIM, Dosen}                                                        │
│  • {NIM, Mata_Kuliah}                                                  │
│                                                                         │
│  FUNCTIONAL DEPENDENCY:                                                 │
│  • Dosen → Mata_Kuliah (Dosen menentukan Mata Kuliah)                  │
│                                                                         │
│  MASALAH:                                                               │
│  • Dosen bukan superkey!                                               │
│  • Tapi Dosen adalah determinant dalam FD                              │
│  • Ini memenuhi 3NF tapi MELANGGAR BCNF                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SETELAH BCNF (Dekomposisi):                                           │
│                                                                         │
│  DOSEN_MK                          AMBIL_DOSEN                          │
│  ┌─────────┬───────────┐          ┌────────┬─────────┐                 │
│  │  Dosen  │ Mata_Kuliah│          │  NIM   │  Dosen  │                 │
│  ├─────────┼───────────┤          ├────────┼─────────┤                 │
│  │ Pak Ali │ Basis Data│          │  001   │ Pak Ali │                 │
│  │ Bu Ani  │ Algoritma │          │  001   │ Bu Ani  │                 │
│  │ Pak Budi│ Basis Data│          │  002   │ Pak Ali │                 │
│  └─────────┴───────────┘          │  002   │ Pak Budi│                 │
│                                   └────────┴─────────┘                 │
│                                                                         │
│  Sekarang setiap determinant adalah superkey                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Ringkasan Bentuk Normal

```
HIERARKI BENTUK NORMAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                          ┌─────────┐                                    │
│                          │  BCNF   │  ← Paling ketat                   │
│                          └────┬────┘                                    │
│                               │                                         │
│                          ┌────▼────┐                                    │
│                          │   3NF   │  ← Standar praktis                │
│                          └────┬────┘                                    │
│                               │                                         │
│                          ┌────▼────┐                                    │
│                          │   2NF   │                                    │
│                          └────┬────┘                                    │
│                               │                                         │
│                          ┌────▼────┐                                    │
│                          │   1NF   │  ← Minimum requirement            │
│                          └────┬────┘                                    │
│                               │                                         │
│                          ┌────▼────┐                                    │
│                          │ Unnorm  │  ← Tidak ternormalisasi           │
│                          └─────────┘                                    │
│                                                                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  TABEL RINGKASAN                                                        │
│                                                                         │
│  ┌────────┬────────────────────────────────────────────────────────┐   │
│  │ Bentuk │ Persyaratan                                            │   │
│  ├────────┼────────────────────────────────────────────────────────┤   │
│  │  1NF   │ Nilai atomic, tidak ada repeating group                │   │
│  │  2NF   │ 1NF + tidak ada partial dependency                     │   │
│  │  3NF   │ 2NF + tidak ada transitive dependency                  │   │
│  │  BCNF  │ Setiap determinant adalah superkey                     │   │
│  └────────┴────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Denormalisasi

### 8.1 Kapan Denormalisasi Diperlukan?

```
DENORMALISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI                                                               │
│  Proses MENAMBAHKAN redundansi data secara sengaja untuk               │
│  meningkatkan performa query (kebalikan dari normalisasi)              │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                     KAPAN DENORMALISASI?                          │ │
│  │                                                                   │ │
│  │  ✓ Query kompleks dengan banyak JOIN                             │ │
│  │  ✓ Aplikasi read-heavy (lebih banyak SELECT daripada INSERT)     │ │
│  │  ✓ Data warehouse / OLAP systems                                 │ │
│  │  ✓ Reporting dan analytics                                       │ │
│  │  ✓ Caching data yang sering diakses                              │ │
│  │                                                                   │ │
│  │  ✗ HINDARI untuk:                                                │ │
│  │  ✗ Aplikasi OLTP dengan banyak update                            │ │
│  │  ✗ Data yang sering berubah                                      │ │
│  │  ✗ Sistem yang memerlukan konsistensi tinggi                     │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  TEKNIK DENORMALISASI:                                                 │
│  1. Menambahkan kolom redundan                                         │
│  2. Menggabungkan tabel (merge)                                        │
│  3. Menambahkan kolom kalkulasi/derived                                │
│  4. Membuat summary tables                                             │
│  5. Materialized views                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 8.2 Trade-off Normalisasi vs Denormalisasi

```
TRADE-OFF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                    NORMALISASI                                    │ │
│  ├───────────────────────────────────────────────────────────────────┤ │
│  │  ✓ Kelebihan:                                                    │ │
│  │    • Tidak ada redundansi data                                   │ │
│  │    • Tidak ada anomali (insert, update, delete)                  │ │
│  │    • Konsistensi data terjaga                                    │ │
│  │    • Storage lebih efisien                                        │ │
│  │    • Update lebih mudah dan cepat                                │ │
│  │                                                                   │ │
│  │  ✗ Kekurangan:                                                   │ │
│  │    • Banyak tabel (kompleks)                                     │ │
│  │    • Query perlu banyak JOIN                                      │ │
│  │    • Performa query bisa lambat                                  │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                    DENORMALISASI                                  │ │
│  ├───────────────────────────────────────────────────────────────────┤ │
│  │  ✓ Kelebihan:                                                    │ │
│  │    • Query lebih cepat (sedikit JOIN)                            │ │
│  │    • Struktur lebih sederhana                                    │ │
│  │    • Cocok untuk reporting/analytics                             │ │
│  │                                                                   │ │
│  │  ✗ Kekurangan:                                                   │ │
│  │    • Redundansi data                                             │ │
│  │    • Storage lebih banyak                                        │ │
│  │    • Risiko inkonsistensi data                                   │ │
│  │    • Update lebih lambat dan kompleks                            │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  REKOMENDASI:                                                           │
│  • Mulai dengan desain ternormalisasi (minimal 3NF)                   │
│  • Denormalisasi hanya jika ada masalah performa yang terukur         │
│  • Dokumentasikan alasan denormalisasi                                 │
│  • Pertimbangkan materialized views sebagai alternatif                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Langkah Praktis Normalisasi

```
PANDUAN LANGKAH-LANGKAH NORMALISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STEP 1: Identifikasi Atribut dan FD                                   │
│  ────────────────────────────────────                                   │
│  • List semua atribut                                                  │
│  • Tentukan candidate keys                                             │
│  • Identifikasi semua functional dependencies                          │
│                                                                         │
│  STEP 2: Konversi ke 1NF                                               │
│  ────────────────────────                                               │
│  • Pastikan semua nilai atomic                                         │
│  • Pisahkan multivalued attributes ke tabel baru                       │
│  • Tentukan primary key                                                │
│                                                                         │
│  STEP 3: Konversi ke 2NF                                               │
│  ────────────────────────                                               │
│  • Identifikasi partial dependencies                                   │
│  • Dekomposisi: atribut yang partial dependent pindah ke tabel baru   │
│  • Tentukan foreign key                                                │
│                                                                         │
│  STEP 4: Konversi ke 3NF                                               │
│  ────────────────────────                                               │
│  • Identifikasi transitive dependencies                                │
│  • Dekomposisi: atribut transitif pindah ke tabel baru                │
│  • Tambahkan foreign key                                               │
│                                                                         │
│  STEP 5: Konversi ke BCNF (Opsional)                                   │
│  ─────────────────────────────────────                                  │
│  • Periksa apakah semua determinant adalah superkey                   │
│  • Jika tidak, dekomposisi lebih lanjut                                │
│                                                                         │
│  STEP 6: Validasi                                                      │
│  ────────────────────                                                   │
│  • Pastikan lossless join (tidak kehilangan data)                     │
│  • Pastikan dependency preservation                                    │
│  • Review dengan stakeholder                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Identifikasi Bentuk Normal

Tentukan bentuk normal tertinggi untuk tabel berikut:

```
PESANAN(order_id, tanggal, pelanggan_id, nama_pelanggan, 
        alamat_pelanggan, produk_id, nama_produk, 
        harga_produk, qty, total)

FD:
- order_id → tanggal, pelanggan_id
- pelanggan_id → nama_pelanggan, alamat_pelanggan
- produk_id → nama_produk, harga_produk
- {order_id, produk_id} → qty, total
```

### Latihan 2: Normalisasi ke 3NF

Normalisasikan tabel berikut ke 3NF:

```
KARYAWAN(nip, nama, dept_id, nama_dept, lokasi_dept, 
         gaji, pajak_persen, pajak_nominal)

FD:
- nip → nama, dept_id, gaji
- dept_id → nama_dept, lokasi_dept
- gaji → pajak_persen
- {gaji, pajak_persen} → pajak_nominal
```

### Latihan 3: Identifikasi Anomali

Untuk tabel berikut, identifikasi potensi anomali:

```
PERPUSTAKAAN(isbn, judul, penulis, penerbit, alamat_penerbit,
             anggota_id, nama_anggota, tgl_pinjam, tgl_kembali)
```

---

## 11. Ringkasan

```
RINGKASAN MATERI NORMALISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POIN-POIN PENTING                                                      │
│                                                                         │
│  1. Normalisasi mengurangi redundansi dan mencegah anomali             │
│                                                                         │
│  2. Functional Dependency (FD) adalah dasar normalisasi:               │
│     • Full FD: Y bergantung sepenuhnya pada X                          │
│     • Partial FD: Y bergantung sebagian pada X (langgar 2NF)           │
│     • Transitive FD: X→Y→Z (langgar 3NF)                               │
│                                                                         │
│  3. Bentuk Normal:                                                      │
│     • 1NF: Nilai atomic                                                 │
│     • 2NF: 1NF + tidak ada partial dependency                          │
│     • 3NF: 2NF + tidak ada transitive dependency                       │
│     • BCNF: Semua determinant adalah superkey                          │
│                                                                         │
│  4. 3NF adalah standar praktis yang cukup untuk kebanyakan aplikasi   │
│                                                                         │
│  5. Denormalisasi dilakukan untuk optimasi performa (trade-off)        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Elmasri, R. & Navathe, S. "Fundamentals of Database Systems"
2. Codd, E.F. "A Relational Model of Data for Large Shared Data Banks" (1970)
3. Codd, E.F. "Further Normalization of the Data Base Relational Model" (1972)
4. Date, C.J. "An Introduction to Database Systems"
5. Silberschatz, Korth & Sudarshan. "Database System Concepts"
