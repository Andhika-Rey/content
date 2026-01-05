# Struktur Perulangan (for, while, do-while)
**Persona:** Dr. Rudi Hartono, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 1
**Kode:** 01153
**SKS:** 4
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** perulangan, loop, iterasi, for, while, do-while, nested loop, break, continue

---

## 1. Pendahuluan

```
STRUKTUR PERULANGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Perulangan (Loop) memungkinkan eksekusi blok kode BERULANG KALI      │
│  selama kondisi tertentu terpenuhi. Ini menghindari penulisan         │
│  kode yang sama secara berulang-ulang.                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TANPA LOOP:                     DENGAN LOOP:                          │
│  ┌─────────────────────┐        ┌─────────────────────┐               │
│  │ PRINT "Baris 1"     │        │ FOR i = 1 TO 10     │               │
│  │ PRINT "Baris 2"     │        │     PRINT "Baris "+i│               │
│  │ PRINT "Baris 3"     │        │ ENDFOR              │               │
│  │ PRINT "Baris 4"     │        └─────────────────────┘               │
│  │ PRINT "Baris 5"     │        3 baris saja!                         │
│  │ PRINT "Baris 6"     │                                              │
│  │ PRINT "Baris 7"     │                                              │
│  │ PRINT "Baris 8"     │                                              │
│  │ PRINT "Baris 9"     │                                              │
│  │ PRINT "Baris 10"    │                                              │
│  └─────────────────────┘                                              │
│  10 baris repetitif                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami konsep iterasi/perulangan                           │   │
│  │ • Menguasai struktur FOR loop                                  │   │
│  │ • Menguasai struktur WHILE loop                                │   │
│  │ • Menguasai struktur DO-WHILE loop                             │   │
│  │ • Memahami perbedaan dan kapan menggunakan masing-masing       │   │
│  │ • Menguasai nested loop (loop bersarang)                       │   │
│  │ • Memahami penggunaan BREAK dan CONTINUE                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Dasar Perulangan

### 2.1 Komponen Loop

```
KOMPONEN PERULANGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Setiap loop memiliki 4 komponen utama:                                │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. INISIALISASI                                                │   │
│  │     Menetapkan nilai awal variabel counter                      │   │
│  │     Contoh: i = 0, counter = 1                                  │   │
│  │                                                                  │   │
│  │  2. KONDISI                                                     │   │
│  │     Ekspresi boolean yang dievaluasi setiap iterasi            │   │
│  │     Loop berhenti ketika kondisi FALSE                         │   │
│  │     Contoh: i < 10, counter <= n                                │   │
│  │                                                                  │   │
│  │  3. BODY (Blok Kode)                                            │   │
│  │     Kode yang dieksekusi setiap iterasi                         │   │
│  │     Contoh: PRINT i, sum = sum + i                              │   │
│  │                                                                  │   │
│  │  4. UPDATE/INCREMENT                                            │   │
│  │     Mengubah variabel counter                                   │   │
│  │     Contoh: i++, counter = counter + 1                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOWCHART UMUM:                                                       │
│                                                                         │
│           ┌──────────────────┐                                         │
│           │  Inisialisasi    │                                         │
│           └────────┬─────────┘                                         │
│                    │                                                    │
│                    ▼                                                    │
│              ┌───────────┐                                             │
│              │           │◀─────────────────┐                          │
│              ▼           │                  │                          │
│            ╱╲            │                  │                          │
│           ╱  ╲           │                  │                          │
│          ╱ Kon-╲         │                  │                          │
│         ╱  disi ╲        │                  │                          │
│         ╲ TRUE? ╱        │                  │                          │
│          ╲    ╱          │                  │                          │
│           ╲  ╱           │                  │                          │
│            ╲╱            │                  │                          │
│           /  \           │                  │                          │
│    False /    \ True     │                  │                          │
│         /      \         │                  │                          │
│        ▼        ▼        │                  │                          │
│    [EXIT]   ┌────────┐   │                  │                          │
│             │  Body  │───┼──▶ ┌──────────┐  │                          │
│             └────────┘   │    │  Update  │──┘                          │
│                          │    └──────────┘                             │
│                          │                                              │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Jenis Loop

| Jenis | Karakteristik | Kapan Digunakan |
|-------|---------------|-----------------|
| **FOR** | Counter-controlled, jumlah iterasi diketahui | Iterasi array, range tertentu |
| **WHILE** | Condition-controlled, cek dulu | Ketika kondisi berhenti tidak pasti |
| **DO-WHILE** | Condition-controlled, eksekusi dulu | Minimal harus jalan 1x (misal: menu) |

---

## 3. FOR Loop

### 3.1 Struktur FOR Loop

```
FOR LOOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYNTAX PSEUDOCODE:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FOR counter = start TO end [STEP step]                         │   │
│  │      // blok kode                                               │   │
│  │  ENDFOR                                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SYNTAX UMUM (C-style):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  for (inisialisasi; kondisi; update) {                          │   │
│  │      // blok kode                                               │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH DASAR:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Cetak angka 1-5                                             │   │
│  │  FOR i = 1 TO 5                                                 │   │
│  │      PRINT i                                                    │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  // Output: 1 2 3 4 5                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOWCHART:                                                            │
│                                                                         │
│       ┌──────────┐                                                     │
│       │  i = 1   │ ◀── Inisialisasi                                   │
│       └────┬─────┘                                                     │
│            │                                                           │
│            ▼                                                           │
│          ╱╲                                                           │
│         ╱  ╲                                                           │
│        ╱i<=5╲── False ──▶ [EXIT]                                      │
│         ╲  ╱                                                           │
│          ╲╱                                                            │
│           │ True                                                       │
│           ▼                                                            │
│     ┌──────────┐                                                       │
│     │ PRINT i  │                                                       │
│     └────┬─────┘                                                       │
│          │                                                             │
│          ▼                                                             │
│     ┌──────────┐                                                       │
│     │  i++     │ ◀── Update                                           │
│     └────┬─────┘                                                       │
│          │                                                             │
│          └─────────▶ (kembali ke kondisi)                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Variasi FOR Loop

```
VARIASI FOR LOOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. COUNTING UP (Naik)                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FOR i = 1 TO 10                                                │   │
│  │      PRINT i                                                    │   │
│  │  ENDFOR                                                         │   │
│  │  // Output: 1 2 3 4 5 6 7 8 9 10                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. COUNTING DOWN (Turun)                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FOR i = 10 TO 1 STEP -1                                        │   │
│  │      PRINT i                                                    │   │
│  │  ENDFOR                                                         │   │
│  │  // Output: 10 9 8 7 6 5 4 3 2 1                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. STEP LEBIH DARI 1                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Cetak bilangan genap                                        │   │
│  │  FOR i = 2 TO 10 STEP 2                                         │   │
│  │      PRINT i                                                    │   │
│  │  ENDFOR                                                         │   │
│  │  // Output: 2 4 6 8 10                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. MENGAKSES ARRAY                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  nilai = [85, 90, 78, 92, 88]                                   │   │
│  │                                                                  │   │
│  │  FOR i = 0 TO 4                                                 │   │
│  │      PRINT "Nilai ke-" + (i+1) + ": " + nilai[i]               │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  // Output:                                                     │   │
│  │  // Nilai ke-1: 85                                              │   │
│  │  // Nilai ke-2: 90                                              │   │
│  │  // Nilai ke-3: 78                                              │   │
│  │  // Nilai ke-4: 92                                              │   │
│  │  // Nilai ke-5: 88                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Contoh Penggunaan FOR

```
CONTOH FOR LOOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Menghitung Total                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Hitung 1 + 2 + 3 + ... + 100                                │   │
│  │  total = 0                                                      │   │
│  │  FOR i = 1 TO 100                                               │   │
│  │      total = total + i                                          │   │
│  │  ENDFOR                                                         │   │
│  │  PRINT "Total: " + total    // Output: 5050                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Menghitung Faktorial                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Hitung 5! = 5 × 4 × 3 × 2 × 1                               │   │
│  │  n = 5                                                          │   │
│  │  faktorial = 1                                                  │   │
│  │  FOR i = 1 TO n                                                 │   │
│  │      faktorial = faktorial * i                                  │   │
│  │  ENDFOR                                                         │   │
│  │  PRINT n + "! = " + faktorial   // Output: 5! = 120            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 3: Mencari Nilai Maksimum                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  nilai = [45, 78, 92, 56, 88]                                   │   │
│  │  max = nilai[0]                                                 │   │
│  │                                                                  │   │
│  │  FOR i = 1 TO 4                                                 │   │
│  │      IF nilai[i] > max THEN                                     │   │
│  │          max = nilai[i]                                         │   │
│  │      ENDIF                                                      │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  PRINT "Nilai maksimum: " + max   // Output: 92                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. WHILE Loop

### 4.1 Struktur WHILE Loop

```
WHILE LOOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHILE loop mengecek kondisi TERLEBIH DAHULU sebelum eksekusi.         │
│  Jika kondisi awal FALSE, body TIDAK PERNAH dieksekusi.                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  WHILE kondisi DO                                               │   │
│  │      // blok kode                                               │   │
│  │  ENDWHILE                                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOWCHART:                                                            │
│                                                                         │
│            │                                                           │
│            ▼                                                           │
│          ╱╲                                                           │
│         ╱  ╲                                                           │
│        ╱Kon-╲                                                          │
│       ╱ disi ╲── False ──▶ [EXIT]                                     │
│       ╲ TRUE?╱                                                         │
│        ╲    ╱                                                          │
│         ╲  ╱                                                           │
│          ╲╱                                                            │
│           │ True                                                       │
│           ▼                                                            │
│     ┌──────────┐                                                       │
│     │  Body    │                                                       │
│     └────┬─────┘                                                       │
│          │                                                             │
│          └─────────▶ (kembali ke kondisi)                             │
│                                                                         │
│  CONTOH DASAR:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Cetak angka 1-5 dengan WHILE                                │   │
│  │  i = 1                                                          │   │
│  │  WHILE i <= 5 DO                                                │   │
│  │      PRINT i                                                    │   │
│  │      i = i + 1                                                  │   │
│  │  ENDWHILE                                                       │   │
│  │                                                                  │   │
│  │  // Output: 1 2 3 4 5                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Penggunaan WHILE

```
CONTOH WHILE LOOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Input Validasi                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Minta input sampai valid                                    │   │
│  │  PRINT "Masukkan nilai (1-100): "                               │   │
│  │  READ nilai                                                     │   │
│  │                                                                  │   │
│  │  WHILE nilai < 1 OR nilai > 100 DO                              │   │
│  │      PRINT "Nilai tidak valid! Masukkan lagi: "                 │   │
│  │      READ nilai                                                 │   │
│  │  ENDWHILE                                                       │   │
│  │                                                                  │   │
│  │  PRINT "Nilai valid: " + nilai                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Menghitung Digit                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Hitung jumlah digit dalam bilangan                          │   │
│  │  n = 12345                                                      │   │
│  │  jumlahDigit = 0                                                │   │
│  │                                                                  │   │
│  │  WHILE n > 0 DO                                                 │   │
│  │      jumlahDigit = jumlahDigit + 1                              │   │
│  │      n = n / 10   // Hapus digit terakhir                       │   │
│  │  ENDWHILE                                                       │   │
│  │                                                                  │   │
│  │  PRINT "Jumlah digit: " + jumlahDigit   // Output: 5           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 3: Fibonacci                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Cetak deret Fibonacci sampai < 100                          │   │
│  │  a = 0                                                          │   │
│  │  b = 1                                                          │   │
│  │                                                                  │   │
│  │  WHILE a < 100 DO                                               │   │
│  │      PRINT a                                                    │   │
│  │      temp = a                                                   │   │
│  │      a = b                                                      │   │
│  │      b = temp + b                                               │   │
│  │  ENDWHILE                                                       │   │
│  │                                                                  │   │
│  │  // Output: 0 1 1 2 3 5 8 13 21 34 55 89                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. DO-WHILE Loop

### 5.1 Struktur DO-WHILE Loop

```
DO-WHILE LOOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DO-WHILE loop mengeksekusi body TERLEBIH DAHULU, baru cek kondisi.   │
│  Body selalu dieksekusi MINIMAL 1 KALI.                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SYNTAX:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  DO                                                             │   │
│  │      // blok kode                                               │   │
│  │  WHILE kondisi                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOWCHART:                                                            │
│                                                                         │
│            │                                                           │
│            ▼                                                           │
│     ┌──────────┐                                                       │
│     │  Body    │ ◀───────────┐                                        │
│     └────┬─────┘             │                                        │
│          │                   │                                        │
│          ▼                   │                                        │
│        ╱╲                    │                                        │
│       ╱  ╲                   │                                        │
│      ╱Kon-╲                  │                                        │
│     ╱ disi ╲── True ─────────┘                                        │
│     ╲ TRUE?╱                                                           │
│      ╲    ╱                                                            │
│       ╲  ╱                                                             │
│        ╲╱                                                              │
│         │ False                                                        │
│         ▼                                                              │
│      [EXIT]                                                            │
│                                                                         │
│  CONTOH DASAR:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Cetak angka 1-5 dengan DO-WHILE                             │   │
│  │  i = 1                                                          │   │
│  │  DO                                                             │   │
│  │      PRINT i                                                    │   │
│  │      i = i + 1                                                  │   │
│  │  WHILE i <= 5                                                   │   │
│  │                                                                  │   │
│  │  // Output: 1 2 3 4 5                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Perbedaan WHILE vs DO-WHILE

```
PERBEDAAN WHILE DAN DO-WHILE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KASUS: Kondisi awal FALSE                                             │
│                                                                         │
│  WHILE:                          DO-WHILE:                             │
│  ┌─────────────────────┐        ┌─────────────────────┐               │
│  │ i = 6               │        │ i = 6               │               │
│  │ WHILE i <= 5 DO     │        │ DO                  │               │
│  │     PRINT i         │        │     PRINT i         │               │
│  │     i = i + 1       │        │     i = i + 1       │               │
│  │ ENDWHILE            │        │ WHILE i <= 5        │               │
│  └─────────────────────┘        └─────────────────────┘               │
│                                                                         │
│  Output: (tidak ada)            Output: 6                              │
│  Body tidak dieksekusi          Body dieksekusi 1x                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  USE CASE DO-WHILE:                                                    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Menu harus ditampilkan minimal 1x                           │   │
│  │  DO                                                             │   │
│  │      PRINT "=== MENU ==="                                       │   │
│  │      PRINT "1. Tambah"                                          │   │
│  │      PRINT "2. Edit"                                            │   │
│  │      PRINT "3. Hapus"                                           │   │
│  │      PRINT "4. Keluar"                                          │   │
│  │      PRINT "Pilihan: "                                          │   │
│  │      READ pilihan                                               │   │
│  │                                                                  │   │
│  │      SWITCH (pilihan)                                           │   │
│  │          CASE 1: CALL tambahData()                              │   │
│  │          CASE 2: CALL editData()                                │   │
│  │          CASE 3: CALL hapusData()                               │   │
│  │          CASE 4: PRINT "Sampai jumpa!"                          │   │
│  │          DEFAULT: PRINT "Pilihan tidak valid"                   │   │
│  │      ENDSWITCH                                                  │   │
│  │  WHILE pilihan != 4                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Nested Loop (Loop Bersarang)

```
NESTED LOOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Nested loop adalah loop di dalam loop lain.                           │
│  Outer loop mengontrol baris, inner loop mengontrol kolom.             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH 1: Tabel Perkalian                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FOR i = 1 TO 3                                                 │   │
│  │      FOR j = 1 TO 3                                             │   │
│  │          PRINT i * j + " "                                      │   │
│  │      ENDFOR                                                     │   │
│  │      PRINT newline                                              │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  Output:                                                        │   │
│  │  1 2 3                                                          │   │
│  │  2 4 6                                                          │   │
│  │  3 6 9                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRACE:                                                                │
│  ┌───────┬───────┬─────────┬─────────┐                                │
│  │   i   │   j   │  i * j  │ Output  │                                │
│  ├───────┼───────┼─────────┼─────────┤                                │
│  │   1   │   1   │    1    │ 1       │                                │
│  │   1   │   2   │    2    │ 2       │                                │
│  │   1   │   3   │    3    │ 3       │                                │
│  │       │       │         │ newline │                                │
│  │   2   │   1   │    2    │ 2       │                                │
│  │   2   │   2   │    4    │ 4       │                                │
│  │   2   │   3   │    6    │ 6       │                                │
│  │       │       │         │ newline │                                │
│  │   3   │   1   │    3    │ 3       │                                │
│  │   3   │   2   │    6    │ 6       │                                │
│  │   3   │   3   │    9    │ 9       │                                │
│  └───────┴───────┴─────────┴─────────┘                                │
│                                                                         │
│  CONTOH 2: Pola Segitiga                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FOR i = 1 TO 5                                                 │   │
│  │      FOR j = 1 TO i                                             │   │
│  │          PRINT "* "                                             │   │
│  │      ENDFOR                                                     │   │
│  │      PRINT newline                                              │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  Output:                                                        │   │
│  │  *                                                              │   │
│  │  * *                                                            │   │
│  │  * * *                                                          │   │
│  │  * * * *                                                        │   │
│  │  * * * * *                                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 3: Pola Segitiga Terbalik                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FOR i = 5 TO 1 STEP -1                                         │   │
│  │      FOR j = 1 TO i                                             │   │
│  │          PRINT "* "                                             │   │
│  │      ENDFOR                                                     │   │
│  │      PRINT newline                                              │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  Output:                                                        │   │
│  │  * * * * *                                                      │   │
│  │  * * * *                                                        │   │
│  │  * * *                                                          │   │
│  │  * *                                                            │   │
│  │  *                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. BREAK dan CONTINUE

```
BREAK DAN CONTINUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BREAK: Keluar dari loop SEPENUHNYA                                    │
│  CONTINUE: Skip iterasi SAAT INI, lanjut ke iterasi berikutnya        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BREAK:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Cari angka 5 dalam array                                    │   │
│  │  data = [1, 3, 5, 7, 9]                                         │   │
│  │                                                                  │   │
│  │  FOR i = 0 TO 4                                                 │   │
│  │      IF data[i] == 5 THEN                                       │   │
│  │          PRINT "Ditemukan di index " + i                        │   │
│  │          BREAK   // Keluar dari loop                            │   │
│  │      ENDIF                                                      │   │
│  │      PRINT "Cek index " + i                                     │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  // Output:                                                     │   │
│  │  // Cek index 0                                                 │   │
│  │  // Cek index 1                                                 │   │
│  │  // Ditemukan di index 2                                        │   │
│  │  // (loop berhenti, index 3-4 tidak dicek)                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTINUE:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Cetak angka ganjil saja (skip genap)                        │   │
│  │  FOR i = 1 TO 10                                                │   │
│  │      IF i % 2 == 0 THEN                                         │   │
│  │          CONTINUE   // Skip ke iterasi berikutnya              │   │
│  │      ENDIF                                                      │   │
│  │      PRINT i                                                    │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  // Output: 1 3 5 7 9                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOWCHART BREAK:              FLOWCHART CONTINUE:                     │
│       ╱╲                            ╱╲                                │
│      ╱  ╲                          ╱  ╲                                │
│     ╱Kon-╲                        ╱Kon-╲                               │
│    ╱ disi ╲                      ╱ disi ╲                              │
│    ╲BREAK?╱                      ╲CONT? ╱                              │
│     ╲    ╱                        ╲    ╱                               │
│      ╲  ╱                          ╲  ╱                                │
│       ╲╱                            ╲╱                                 │
│      /  \                          /  \                                │
│  Yes/    \No                   Yes/    \No                             │
│    │      │                      │      │                              │
│    ▼      ▼                      │      ▼                              │
│ [EXIT]  [Body]                   │   [Body]                           │
│                                  │      │                              │
│                                  └──────▶ [Update]                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Perbandingan FOR, WHILE, DO-WHILE

| Aspek | FOR | WHILE | DO-WHILE |
|-------|-----|-------|----------|
| **Cek Kondisi** | Sebelum body | Sebelum body | Setelah body |
| **Min. Eksekusi** | 0 kali | 0 kali | 1 kali |
| **Counter** | Built-in | Manual | Manual |
| **Use Case** | Jumlah iterasi diketahui | Kondisi berhenti tidak pasti | Perlu jalan minimal 1x |
| **Contoh** | Iterasi array | Input validation | Menu interaktif |

---

## 9. Infinite Loop (Loop Tak Terbatas)

```
INFINITE LOOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Infinite loop terjadi ketika kondisi loop SELALU TRUE,                │
│  menyebabkan program tidak pernah berhenti.                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH KESALAHAN:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Lupa update counter                                         │   │
│  │  i = 1                                                          │   │
│  │  WHILE i <= 5 DO                                                │   │
│  │      PRINT i                                                    │   │
│  │      // i = i + 1  ← LUPA!                                      │   │
│  │  ENDWHILE     // i selalu 1, kondisi selalu true               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Update ke arah yang salah                                   │   │
│  │  i = 10                                                         │   │
│  │  WHILE i > 0 DO                                                 │   │
│  │      PRINT i                                                    │   │
│  │      i = i + 1   // Harusnya i = i - 1                         │   │
│  │  ENDWHILE                                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INFINITE LOOP YANG DISENGAJA:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Game loop, server loop                                      │   │
│  │  WHILE true DO                                                  │   │
│  │      processInput()                                             │   │
│  │      updateGame()                                               │   │
│  │      render()                                                   │   │
│  │      IF userQuit THEN                                           │   │
│  │          BREAK                                                  │   │
│  │      ENDIF                                                      │   │
│  │  ENDWHILE                                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RINGKASAN CHAPTER 4

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERULANGAN memungkinkan eksekusi berulang suatu blok kode.           │
│                                                                         │
│  JENIS LOOP:                                                           │
│  • FOR: Counter-controlled, jumlah iterasi diketahui                  │
│  • WHILE: Cek kondisi dulu, minimal 0x eksekusi                       │
│  • DO-WHILE: Eksekusi dulu, minimal 1x eksekusi                       │
│                                                                         │
│  KOMPONEN LOOP:                                                        │
│  1. Inisialisasi - set nilai awal                                     │
│  2. Kondisi - kapan berhenti                                          │
│  3. Body - kode yang diulang                                          │
│  4. Update - ubah counter                                             │
│                                                                         │
│  KONTROL TAMBAHAN:                                                     │
│  • BREAK: keluar dari loop sepenuhnya                                 │
│  • CONTINUE: skip ke iterasi berikutnya                               │
│                                                                         │
│  HINDARI:                                                              │
│  • Lupa update counter (infinite loop)                                │
│  • Update ke arah yang salah                                          │
│  • Off-by-one error                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: FOR Loop
1. Cetak bilangan 1-100 yang habis dibagi 3
2. Hitung jumlah 1² + 2² + 3² + ... + n²
3. Cetak deret: 1, 1, 2, 3, 5, 8, 13, ... (Fibonacci, 10 angka pertama)

### Latihan 2: WHILE Loop
1. Baca input sampai user memasukkan angka negatif, hitung rata-rata
2. Tebak angka (1-100), beri hint "lebih besar" atau "lebih kecil"

### Latihan 3: Nested Loop
1. Cetak pola piramida bintang
2. Cetak tabel perkalian 1-10

---

## 12. Referensi

1. Deitel & Deitel. "C How to Program."
2. Sedgewick & Wayne. "Algorithms."
3. Cormen et al. "Introduction to Algorithms."

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Array dan Matriks**
- Konsep array 1 dimensi
- Operasi pada array
- Array 2 dimensi (matriks)
- Traversal dan manipulasi array
