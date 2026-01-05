# Struktur Percabangan (if, else, switch)
**Persona:** Dr. Rudi Hartono, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 1
**Kode:** 01153
**SKS:** 4
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** percabangan, kondisi, if, else, switch, case, ternary operator, nested if

---

## 1. Pendahuluan

```
STRUKTUR PERCABANGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Percabangan memungkinkan program mengambil KEPUTUSAN berdasarkan      │
│  kondisi tertentu. Ini membuat program menjadi interaktif dan          │
│  mampu menangani berbagai skenario.                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI KEHIDUPAN:                                                    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Jika hujan, bawa payung. Jika tidak, bawa kacamata."          │   │
│  │                                                                  │   │
│  │                     ╱╲                                          │   │
│  │                    ╱  ╲                                          │   │
│  │                   ╱Hujan╲                                        │   │
│  │                   ╲  ?  ╱                                        │   │
│  │                    ╲  ╱                                          │   │
│  │                     ╲╱                                           │   │
│  │                    /  \                                          │   │
│  │              Ya   /    \   Tidak                                 │   │
│  │                  /      \                                        │   │
│  │           ┌─────────┐  ┌─────────┐                               │   │
│  │           │ Payung  │  │Kacamata │                               │   │
│  │           └─────────┘  └─────────┘                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami konsep percabangan dalam algoritma                  │   │
│  │ • Menguasai struktur if, if-else, if-else if-else             │   │
│  │ • Memahami nested if (if bersarang)                            │   │
│  │ • Menguasai struktur switch-case                               │   │
│  │ • Mengenal ternary operator                                    │   │
│  │ • Mampu memilih struktur yang tepat untuk setiap kasus         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Dasar Percabangan

### 2.1 Apa itu Percabangan?

```
KONSEP PERCABANGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERCABANGAN (Selection/Branching) adalah struktur kontrol yang        │
│  memungkinkan eksekusi KONDISIONAL - menjalankan blok kode tertentu    │
│  berdasarkan apakah kondisi terpenuhi atau tidak.                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TANPA PERCABANGAN:                    DENGAN PERCABANGAN:             │
│                                                                         │
│  ┌────────────┐                       ┌────────────┐                   │
│  │ Statement 1│                       │ Statement 1│                   │
│  └─────┬──────┘                       └─────┬──────┘                   │
│        │                                    │                          │
│        ▼                                    ▼                          │
│  ┌────────────┐                           ╱╲                          │
│  │ Statement 2│                          ╱  ╲                          │
│  └─────┬──────┘                         ╱Kondisi╲                      │
│        │                                ╲  ?   ╱                       │
│        ▼                                 ╲  ╱                          │
│  ┌────────────┐                          ╲╱                           │
│  │ Statement 3│                         /  \                           │
│  └────────────┘                   True /    \ False                   │
│                                       /      \                         │
│  Program berjalan                ┌──────┐  ┌──────┐                   │
│  secara linear                   │Blok A│  │Blok B│                   │
│                                  └──┬───┘  └──┬───┘                   │
│                                     └────┬────┘                        │
│                                          ▼                             │
│                                    ┌────────────┐                      │
│                                    │ Statement 3│                      │
│                                    └────────────┘                      │
│                                                                         │
│  Program dapat mengambil jalur berbeda                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Jenis-jenis Percabangan

| Jenis | Deskripsi | Kapan Digunakan |
|-------|-----------|-----------------|
| **if** | Satu kondisi, satu aksi | Validasi sederhana |
| **if-else** | Dua jalur: true atau false | Pilihan biner |
| **if-else if-else** | Multiple kondisi | Banyak kategori |
| **Nested if** | If di dalam if | Kondisi bertingkat |
| **switch-case** | Pilihan berdasarkan nilai | Menu, kategori diskrit |
| **Ternary** | If-else dalam satu baris | Ekspresi singkat |

---

## 3. Struktur IF

### 3.1 IF Sederhana

```
STRUKTUR IF SEDERHANA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  IF kondisi THEN                                                │   │
│  │      // blok kode yang dijalankan jika kondisi TRUE             │   │
│  │  ENDIF                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOWCHART:                                                            │
│                         │                                              │
│                         ▼                                              │
│                       ╱╲                                              │
│                      ╱  ╲                                              │
│                     ╱    ╲                                             │
│                    ╱kondisi╲                                           │
│                    ╲ TRUE? ╱                                           │
│                     ╲    ╱                                             │
│                      ╲  ╱                                              │
│                       ╲╱                                               │
│                      / \                                               │
│               True  /   \  False                                       │
│                    /     \                                             │
│             ┌─────────┐   │                                            │
│             │  Blok   │   │                                            │
│             │  Kode   │   │                                            │
│             └────┬────┘   │                                            │
│                  │        │                                            │
│                  └────┬───┘                                            │
│                       │                                                │
│                       ▼                                                │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Cek apakah nilai lulus                                      │   │
│  │  nilai = 75                                                     │   │
│  │                                                                  │   │
│  │  IF nilai >= 60 THEN                                            │   │
│  │      PRINT "Selamat, Anda LULUS!"                               │   │
│  │  ENDIF                                                          │   │
│  │                                                                  │   │
│  │  PRINT "Terima kasih"  // Selalu dijalankan                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 IF-ELSE

```
STRUKTUR IF-ELSE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  IF kondisi THEN                                                │   │
│  │      // blok jika TRUE                                          │   │
│  │  ELSE                                                           │   │
│  │      // blok jika FALSE                                         │   │
│  │  ENDIF                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOWCHART:                                                            │
│                         │                                              │
│                         ▼                                              │
│                       ╱╲                                              │
│                      ╱  ╲                                              │
│                     ╱    ╲                                             │
│                    ╱kondisi╲                                           │
│                    ╲ TRUE? ╱                                           │
│                     ╲    ╱                                             │
│                      ╲  ╱                                              │
│                       ╲╱                                               │
│                      /  \                                              │
│               True  /    \  False                                      │
│                    /      \                                            │
│             ┌─────────┐  ┌─────────┐                                   │
│             │ Blok IF │  │Blok ELSE│                                   │
│             └────┬────┘  └────┬────┘                                   │
│                  └──────┬─────┘                                        │
│                         ▼                                              │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  nilai = 45                                                     │   │
│  │                                                                  │   │
│  │  IF nilai >= 60 THEN                                            │   │
│  │      PRINT "LULUS"                                              │   │
│  │  ELSE                                                           │   │
│  │      PRINT "TIDAK LULUS"                                        │   │
│  │  ENDIF                                                          │   │
│  │                                                                  │   │
│  │  // Output: TIDAK LULUS                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 IF-ELSE IF-ELSE (Multiple Conditions)

```
STRUKTUR IF-ELSE IF-ELSE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  IF kondisi1 THEN                                               │   │
│  │      // blok 1                                                  │   │
│  │  ELSE IF kondisi2 THEN                                          │   │
│  │      // blok 2                                                  │   │
│  │  ELSE IF kondisi3 THEN                                          │   │
│  │      // blok 3                                                  │   │
│  │  ELSE                                                           │   │
│  │      // blok default                                            │   │
│  │  ENDIF                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOWCHART:                                                            │
│        │                                                               │
│        ▼                                                               │
│      ╱╲                                                               │
│     ╱K1╲──True──▶ [Blok 1] ──┐                                        │
│      ╲╱                       │                                        │
│       │ False                 │                                        │
│       ▼                       │                                        │
│      ╱╲                       │                                        │
│     ╱K2╲──True──▶ [Blok 2] ──┤                                        │
│      ╲╱                       │                                        │
│       │ False                 │                                        │
│       ▼                       │                                        │
│      ╱╲                       │                                        │
│     ╱K3╲──True──▶ [Blok 3] ──┤                                        │
│      ╲╱                       │                                        │
│       │ False                 │                                        │
│       ▼                       │                                        │
│  [Default]                    │                                        │
│       │                       │                                        │
│       └───────────────────────┘                                        │
│                 │                                                      │
│                 ▼                                                      │
│                                                                         │
│  CONTOH: Konversi Nilai ke Grade                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  nilai = 78                                                     │   │
│  │                                                                  │   │
│  │  IF nilai >= 85 THEN                                            │   │
│  │      grade = "A"                                                │   │
│  │  ELSE IF nilai >= 70 THEN                                       │   │
│  │      grade = "B"                                                │   │
│  │  ELSE IF nilai >= 55 THEN                                       │   │
│  │      grade = "C"                                                │   │
│  │  ELSE IF nilai >= 40 THEN                                       │   │
│  │      grade = "D"                                                │   │
│  │  ELSE                                                           │   │
│  │      grade = "E"                                                │   │
│  │  ENDIF                                                          │   │
│  │                                                                  │   │
│  │  PRINT "Grade: " + grade   // Output: Grade: B                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Nested IF (IF Bersarang)

```
NESTED IF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Nested IF adalah struktur IF yang berada di dalam IF lain.            │
│  Digunakan untuk kondisi yang kompleks dan bertingkat.                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Validasi Login                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  username = "admin"                                             │   │
│  │  password = "secret123"                                         │   │
│  │  isActive = true                                                │   │
│  │                                                                  │   │
│  │  IF username == "admin" THEN                                    │   │
│  │      IF password == "secret123" THEN                            │   │
│  │          IF isActive == true THEN                               │   │
│  │              PRINT "Login berhasil!"                            │   │
│  │          ELSE                                                   │   │
│  │              PRINT "Akun tidak aktif"                           │   │
│  │          ENDIF                                                  │   │
│  │      ELSE                                                       │   │
│  │          PRINT "Password salah"                                 │   │
│  │      ENDIF                                                      │   │
│  │  ELSE                                                           │   │
│  │      PRINT "Username tidak ditemukan"                           │   │
│  │  ENDIF                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOWCHART:                                                            │
│                         │                                              │
│                         ▼                                              │
│                       ╱╲                                              │
│                      ╱user╲─── False ──▶ [User tidak ditemukan]       │
│                       ╲╱                                              │
│                        │ True                                          │
│                        ▼                                              │
│                       ╱╲                                              │
│                      ╱pass╲─── False ──▶ [Password salah]             │
│                       ╲╱                                              │
│                        │ True                                          │
│                        ▼                                              │
│                       ╱╲                                              │
│                      ╱aktif╲                                          │
│                       ╲╱                                              │
│                      /   \                                             │
│              True   /     \   False                                    │
│                    /       \                                           │
│           [Login OK]    [Akun tidak aktif]                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ALTERNATIF: Gabungkan dengan AND                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  IF username == "admin" AND password == "secret123" AND         │   │
│  │     isActive == true THEN                                       │   │
│  │      PRINT "Login berhasil!"                                    │   │
│  │  ELSE                                                           │   │
│  │      PRINT "Login gagal"                                        │   │
│  │  ENDIF                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Catatan: Versi AND lebih singkat, tapi tidak bisa memberi pesan      │
│  error yang spesifik.                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Struktur SWITCH-CASE

### 5.1 Konsep Switch-Case

```
SWITCH-CASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Switch-case digunakan ketika kita membandingkan SATU VARIABEL         │
│  dengan BANYAK NILAI TETAP (konstanta).                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SWITCH (ekspresi)                                              │   │
│  │      CASE nilai1:                                               │   │
│  │          // blok 1                                              │   │
│  │          BREAK                                                  │   │
│  │      CASE nilai2:                                               │   │
│  │          // blok 2                                              │   │
│  │          BREAK                                                  │   │
│  │      CASE nilai3:                                               │   │
│  │          // blok 3                                              │   │
│  │          BREAK                                                  │   │
│  │      DEFAULT:                                                   │   │
│  │          // blok default                                        │   │
│  │  ENDSWITCH                                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOWCHART:                                                            │
│            │                                                           │
│            ▼                                                           │
│    ┌───────────────┐                                                   │
│    │   Ekspresi    │                                                   │
│    └───────┬───────┘                                                   │
│            │                                                           │
│         ╱╲                                                            │
│        ╱  ╲                                                            │
│       ╱val1╲── Ya ──▶ [Blok 1] ──▶ BREAK ──┐                          │
│        ╲╱                                    │                         │
│         │ Tidak                              │                         │
│         ▼                                    │                         │
│        ╱╲                                    │                         │
│       ╱val2╲── Ya ──▶ [Blok 2] ──▶ BREAK ──┤                          │
│        ╲╱                                    │                         │
│         │ Tidak                              │                         │
│         ▼                                    │                         │
│        ╱╲                                    │                         │
│       ╱val3╲── Ya ──▶ [Blok 3] ──▶ BREAK ──┤                          │
│        ╲╱                                    │                         │
│         │ Tidak                              │                         │
│         ▼                                    │                         │
│    [Default]                                 │                         │
│         │                                    │                         │
│         └────────────────────────────────────┘                         │
│                         │                                              │
│                         ▼                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Contoh Switch-Case

```
CONTOH SWITCH-CASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Menu Pilihan                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  PRINT "MENU:"                                                  │   │
│  │  PRINT "1. Tambah Data"                                         │   │
│  │  PRINT "2. Edit Data"                                           │   │
│  │  PRINT "3. Hapus Data"                                          │   │
│  │  PRINT "4. Keluar"                                              │   │
│  │  PRINT "Pilihan: "                                              │   │
│  │  READ pilihan                                                   │   │
│  │                                                                  │   │
│  │  SWITCH (pilihan)                                               │   │
│  │      CASE 1:                                                    │   │
│  │          PRINT "Menambah data..."                               │   │
│  │          BREAK                                                  │   │
│  │      CASE 2:                                                    │   │
│  │          PRINT "Mengedit data..."                               │   │
│  │          BREAK                                                  │   │
│  │      CASE 3:                                                    │   │
│  │          PRINT "Menghapus data..."                              │   │
│  │          BREAK                                                  │   │
│  │      CASE 4:                                                    │   │
│  │          PRINT "Terima kasih. Sampai jumpa!"                    │   │
│  │          EXIT                                                   │   │
│  │      DEFAULT:                                                   │   │
│  │          PRINT "Pilihan tidak valid!"                           │   │
│  │  ENDSWITCH                                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Nama Hari                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  nomorHari = 3                                                  │   │
│  │                                                                  │   │
│  │  SWITCH (nomorHari)                                             │   │
│  │      CASE 1:                                                    │   │
│  │          namaHari = "Senin"                                     │   │
│  │          BREAK                                                  │   │
│  │      CASE 2:                                                    │   │
│  │          namaHari = "Selasa"                                    │   │
│  │          BREAK                                                  │   │
│  │      CASE 3:                                                    │   │
│  │          namaHari = "Rabu"                                      │   │
│  │          BREAK                                                  │   │
│  │      // ... dst sampai CASE 7                                   │   │
│  │      DEFAULT:                                                   │   │
│  │          namaHari = "Tidak valid"                               │   │
│  │  ENDSWITCH                                                      │   │
│  │                                                                  │   │
│  │  PRINT namaHari  // Output: Rabu                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Fall-Through dan Multiple Cases

```
FALL-THROUGH DAN MULTIPLE CASES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FALL-THROUGH: Jika BREAK tidak ada, eksekusi lanjut ke case berikut  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  nilai = 2                                                      │   │
│  │                                                                  │   │
│  │  SWITCH (nilai)                                                 │   │
│  │      CASE 1:                                                    │   │
│  │          PRINT "Satu"                                           │   │
│  │          // Tidak ada BREAK!                                    │   │
│  │      CASE 2:                                                    │   │
│  │          PRINT "Dua"                                            │   │
│  │          // Tidak ada BREAK!                                    │   │
│  │      CASE 3:                                                    │   │
│  │          PRINT "Tiga"                                           │   │
│  │          BREAK                                                  │   │
│  │  ENDSWITCH                                                      │   │
│  │                                                                  │   │
│  │  // Output: Dua                                                 │   │
│  │  //         Tiga                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MULTIPLE CASES: Beberapa nilai dengan aksi sama                       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Cek hari kerja atau weekend                                 │   │
│  │  hari = 6                                                       │   │
│  │                                                                  │   │
│  │  SWITCH (hari)                                                  │   │
│  │      CASE 1:                                                    │   │
│  │      CASE 2:                                                    │   │
│  │      CASE 3:                                                    │   │
│  │      CASE 4:                                                    │   │
│  │      CASE 5:                                                    │   │
│  │          PRINT "Hari Kerja"                                     │   │
│  │          BREAK                                                  │   │
│  │      CASE 6:                                                    │   │
│  │      CASE 7:                                                    │   │
│  │          PRINT "Weekend"                                        │   │
│  │          BREAK                                                  │   │
│  │  ENDSWITCH                                                      │   │
│  │                                                                  │   │
│  │  // Output: Weekend                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Ternary Operator

```
TERNARY OPERATOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Ternary operator adalah cara singkat menulis IF-ELSE dalam           │
│  SATU EKSPRESI.                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  hasil = (kondisi) ? nilai_jika_true : nilai_jika_false         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Menggunakan IF-ELSE                                         │   │
│  │  nilai = 75                                                     │   │
│  │  IF nilai >= 60 THEN                                            │   │
│  │      status = "Lulus"                                           │   │
│  │  ELSE                                                           │   │
│  │      status = "Tidak Lulus"                                     │   │
│  │  ENDIF                                                          │   │
│  │                                                                  │   │
│  │  // Menggunakan Ternary                                         │   │
│  │  status = (nilai >= 60) ? "Lulus" : "Tidak Lulus"               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH LAINNYA:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Nilai absolut                                               │   │
│  │  abs = (x < 0) ? -x : x                                         │   │
│  │                                                                  │   │
│  │  // Nilai maksimum                                              │   │
│  │  max = (a > b) ? a : b                                          │   │
│  │                                                                  │   │
│  │  // Ganjil atau genap                                           │   │
│  │  jenis = (n % 2 == 0) ? "Genap" : "Ganjil"                      │   │
│  │                                                                  │   │
│  │  // Diskon                                                      │   │
│  │  harga = (isMember) ? hargaAsli * 0.9 : hargaAsli               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NESTED TERNARY (Hindari jika kompleks!):                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  grade = (nilai >= 85) ? "A" :                                  │   │
│  │          (nilai >= 70) ? "B" :                                  │   │
│  │          (nilai >= 55) ? "C" : "D"                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Perbandingan IF vs SWITCH

| Aspek | IF-ELSE IF | SWITCH-CASE |
|-------|------------|-------------|
| **Kondisi** | Bisa kompleks (range, AND, OR) | Hanya nilai tetap (equality) |
| **Tipe Data** | Semua tipe | int, char, enum (bahasa tertentu) |
| **Range** | `if (x >= 1 AND x <= 10)` | Tidak langsung bisa |
| **Readability** | Baik untuk kondisi kompleks | Baik untuk banyak kasus sederhana |
| **Performance** | Linear (O(n)) | Bisa O(1) dengan jump table |
| **Use Case** | Validasi, range checking | Menu, enum, kategori |

```
KAPAN MENGGUNAKAN APA?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GUNAKAN IF-ELSE JIKA:                                                 │
│  • Kondisi melibatkan range (nilai >= 10 AND nilai <= 100)            │
│  • Kondisi melibatkan operasi logika kompleks                          │
│  • Membandingkan dengan berbagai variabel                              │
│  • Tipe data tidak didukung switch (float, object)                    │
│                                                                         │
│  GUNAKAN SWITCH JIKA:                                                  │
│  • Membandingkan SATU variabel dengan banyak nilai tetap              │
│  • Menu pilihan (1, 2, 3, 4, ...)                                     │
│  • Kategori/enum (SENIN, SELASA, RABU, ...)                           │
│  • Kode lebih bersih untuk banyak kasus                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Contoh Aplikasi Lengkap

```
CONTOH: SISTEM GRADING MAHASISWA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  BEGIN                                                          │   │
│  │      PRINT "=== SISTEM GRADING MAHASISWA ==="                   │   │
│  │      PRINT ""                                                   │   │
│  │                                                                  │   │
│  │      // Input nilai                                             │   │
│  │      PRINT "Masukkan nilai UTS (0-100): "                       │   │
│  │      READ uts                                                   │   │
│  │      PRINT "Masukkan nilai UAS (0-100): "                       │   │
│  │      READ uas                                                   │   │
│  │      PRINT "Masukkan nilai Tugas (0-100): "                     │   │
│  │      READ tugas                                                 │   │
│  │                                                                  │   │
│  │      // Validasi input                                          │   │
│  │      IF uts < 0 OR uts > 100 OR                                 │   │
│  │         uas < 0 OR uas > 100 OR                                 │   │
│  │         tugas < 0 OR tugas > 100 THEN                           │   │
│  │          PRINT "Error: Nilai harus antara 0-100!"               │   │
│  │          EXIT                                                   │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Hitung nilai akhir (bobot: UTS 30%, UAS 40%, Tugas 30%)│   │
│  │      nilaiAkhir = (uts * 0.3) + (uas * 0.4) + (tugas * 0.3)     │   │
│  │                                                                  │   │
│  │      // Tentukan grade                                          │   │
│  │      IF nilaiAkhir >= 85 THEN                                   │   │
│  │          grade = "A"                                            │   │
│  │          keterangan = "Sangat Baik"                             │   │
│  │      ELSE IF nilaiAkhir >= 70 THEN                              │   │
│  │          grade = "B"                                            │   │
│  │          keterangan = "Baik"                                    │   │
│  │      ELSE IF nilaiAkhir >= 55 THEN                              │   │
│  │          grade = "C"                                            │   │
│  │          keterangan = "Cukup"                                   │   │
│  │      ELSE IF nilaiAkhir >= 40 THEN                              │   │
│  │          grade = "D"                                            │   │
│  │          keterangan = "Kurang"                                  │   │
│  │      ELSE                                                       │   │
│  │          grade = "E"                                            │   │
│  │          keterangan = "Sangat Kurang"                           │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Tentukan status kelulusan                               │   │
│  │      IF nilaiAkhir >= 55 THEN                                   │   │
│  │          status = "LULUS"                                       │   │
│  │      ELSE                                                       │   │
│  │          status = "TIDAK LULUS"                                 │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Output hasil                                            │   │
│  │      PRINT ""                                                   │   │
│  │      PRINT "=== HASIL ==="                                      │   │
│  │      PRINT "Nilai Akhir : " + nilaiAkhir                        │   │
│  │      PRINT "Grade       : " + grade                             │   │
│  │      PRINT "Keterangan  : " + keterangan                        │   │
│  │      PRINT "Status      : " + status                            │   │
│  │  END                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Common Mistakes

```
KESALAHAN UMUM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MENGGUNAKAN = BUKAN ==                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // SALAH                              // BENAR                 │   │
│  │  if (x = 5)  // Assignment!            if (x == 5)             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. LUPA BREAK DALAM SWITCH                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Akibatnya: Fall-through ke case berikutnya                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. KONDISI YANG SELALU TRUE/FALSE                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Selalu true (OR dengan semua kemungkinan)                  │   │
│  │  if (x > 0 OR x <= 0)  // Ini SELALU true                      │   │
│  │                                                                  │   │
│  │  // Selalu false (AND dengan kondisi bertentangan)             │   │
│  │  if (x > 10 AND x < 5)  // Ini SELALU false                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. URUTAN KONDISI YANG SALAH                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // SALAH: Kondisi pertama mencakup semua                      │   │
│  │  if (nilai >= 0)       // SELALU masuk sini untuk nilai positif│   │
│  │      grade = "E"                                                │   │
│  │  else if (nilai >= 55)  // Tidak pernah tercapai               │   │
│  │      grade = "C"                                                │   │
│  │                                                                  │   │
│  │  // BENAR: Mulai dari kondisi terbesar                         │   │
│  │  if (nilai >= 85)                                               │   │
│  │      grade = "A"                                                │   │
│  │  else if (nilai >= 70)                                          │   │
│  │      grade = "B"                                                │   │
│  │  // ... dst                                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. NESTED IF TERLALU DALAM                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Hindari nesting lebih dari 3 level                         │   │
│  │  // Gunakan early return atau refactor ke fungsi               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RINGKASAN CHAPTER 3

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERCABANGAN memungkinkan program mengambil keputusan berdasarkan     │
│  kondisi.                                                              │
│                                                                         │
│  JENIS PERCABANGAN:                                                    │
│  • IF        : Eksekusi jika kondisi true                             │
│  • IF-ELSE   : Dua jalur (true/false)                                 │
│  • IF-ELSE IF: Multiple kondisi (bertingkat)                          │
│  • NESTED IF : IF di dalam IF                                         │
│  • SWITCH    : Pilihan berdasarkan nilai tetap                        │
│  • TERNARY   : IF-ELSE dalam satu ekspresi                            │
│                                                                         │
│  TIPS:                                                                 │
│  • Gunakan == untuk perbandingan, bukan =                             │
│  • Jangan lupa BREAK dalam switch                                     │
│  • Urutkan kondisi dari yang paling spesifik                          │
│  • Hindari nesting terlalu dalam                                      │
│  • Pilih IF untuk kondisi kompleks, SWITCH untuk nilai diskrit        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: IF-ELSE
Buatkan algoritma untuk menentukan kategori usia:
- 0-12: Anak-anak
- 13-17: Remaja
- 18-59: Dewasa
- 60+: Lansia

### Latihan 2: Switch-Case
Buatkan program kalkulator sederhana dengan menu:
1. Penjumlahan
2. Pengurangan
3. Perkalian
4. Pembagian

### Latihan 3: Nested IF
Buatkan sistem penentuan tarif parkir:
- Motor: Rp 2.000/jam
- Mobil: Rp 5.000/jam
- Jika lebih dari 3 jam, ada diskon 10%

---

## 12. Referensi

1. Deitel & Deitel. "C How to Program." Pearson.
2. Liang, Y. Daniel. "Introduction to Java Programming."
3. Matthes, Eric. "Python Crash Course."
4. Kernighan & Ritchie. "The C Programming Language."

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Struktur Perulangan (for, while, do-while)**
- Konsep iterasi/looping
- For loop
- While loop
- Do-while loop
- Nested loop
- Break dan continue
