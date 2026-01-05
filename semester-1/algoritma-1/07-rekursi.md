# Rekursi
**Persona:** Dr. Rudi Hartono, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 1
**Kode:** 01153
**SKS:** 4
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Intermediate
**Keywords:** rekursi, recursion, base case, recursive case, call stack, factorial, fibonacci, tower of hanoi

---

## 1. Pendahuluan

```
REKURSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Rekursi adalah teknik pemrograman di mana fungsi MEMANGGIL DIRINYA   │
│  SENDIRI untuk menyelesaikan masalah yang lebih kecil.                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI:                                                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Rekursi = Cermin yang Saling Berhadapan                        │   │
│  │                                                                  │   │
│  │  ┌─────┐                              ┌─────┐                   │   │
│  │  │     │  ──▶  ──▶  ──▶  ──▶  ──▶    │     │                   │   │
│  │  │  🪞  │        bayangan              │  🪞  │                   │   │
│  │  │     │  ◀──  ◀──  ◀──  ◀──  ◀──    │     │                   │   │
│  │  └─────┘          tak terbatas        └─────┘                   │   │
│  │                                                                  │   │
│  │  Atau:                                                          │   │
│  │                                                                  │   │
│  │  Matrioska (Boneka Rusia)                                       │   │
│  │  ┌─────────────────────────────┐                                │   │
│  │  │  ┌───────────────────────┐  │                                │   │
│  │  │  │  ┌─────────────────┐  │  │                                │   │
│  │  │  │  │  ┌───────────┐  │  │  │                                │   │
│  │  │  │  │  │  ┌─────┐  │  │  │  │                                │   │
│  │  │  │  │  │  │ 🎎  │  │  │  │  │  ← Base case                  │   │
│  │  │  │  │  │  └─────┘  │  │  │  │                                │   │
│  │  │  │  │  └───────────┘  │  │  │                                │   │
│  │  │  │  └─────────────────┘  │  │                                │   │
│  │  │  └───────────────────────┘  │                                │   │
│  │  └─────────────────────────────┘                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami konsep rekursi dan cara kerjanya                    │   │
│  │ • Menguasai base case dan recursive case                       │   │
│  │ • Memahami call stack dan proses eksekusi rekursi              │   │
│  │ • Mengimplementasikan algoritma rekursif klasik                │   │
│  │ • Membandingkan rekursi dengan iterasi                         │   │
│  │ • Mengenal konsep tail recursion                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Dasar Rekursi

### 2.1 Definisi

```
DEFINISI REKURSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  REKURSI adalah proses di mana sebuah fungsi memanggil dirinya        │
│  sendiri secara langsung atau tidak langsung.                          │
│                                                                         │
│  CONTOH SEDERHANA:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION countdown(n)                                          │   │
│  │      IF n <= 0 THEN          ← Base case                       │   │
│  │          PRINT "Selesai!"                                       │   │
│  │          RETURN                                                 │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      PRINT n                                                    │   │
│  │      countdown(n - 1)         ← Recursive call                 │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  countdown(5)                                                   │   │
│  │                                                                  │   │
│  │  // Output: 5 4 3 2 1 Selesai!                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI PEMANGGILAN:                                              │
│                                                                         │
│  countdown(5)                                                          │
│       │ print 5                                                        │
│       └──▶ countdown(4)                                                │
│                 │ print 4                                              │
│                 └──▶ countdown(3)                                      │
│                           │ print 3                                    │
│                           └──▶ countdown(2)                            │
│                                     │ print 2                          │
│                                     └──▶ countdown(1)                  │
│                                               │ print 1                │
│                                               └──▶ countdown(0)        │
│                                                         │ print Done!  │
│                                                         └──▶ RETURN    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Komponen Rekursi

```
KOMPONEN REKURSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Setiap fungsi rekursif HARUS memiliki 2 komponen:                    │
│                                                                         │
│  1. BASE CASE (Kasus Dasar)                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Kondisi yang menghentikan rekursi                            │   │
│  │  • Kasus paling sederhana yang bisa langsung dijawab            │   │
│  │  • WAJIB ADA! Tanpa ini → infinite recursion                    │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • faktorial(0) = 1                                             │   │
│  │  • fibonacci(0) = 0, fibonacci(1) = 1                           │   │
│  │  • sum([]) = 0                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. RECURSIVE CASE (Kasus Rekursif)                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Kondisi di mana fungsi memanggil dirinya sendiri             │   │
│  │  • Masalah dipecah menjadi LEBIH KECIL                          │   │
│  │  • Harus mengarah ke base case                                  │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • faktorial(n) = n × faktorial(n-1)                            │   │
│  │  • fibonacci(n) = fibonacci(n-1) + fibonacci(n-2)               │   │
│  │  • sum(arr) = arr[0] + sum(arr[1:])                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR UMUM:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION recursive(param)                                      │   │
│  │      IF base_condition THEN       ← BASE CASE                  │   │
│  │          RETURN base_value                                      │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Proses                                                  │   │
│  │      RETURN recursive(smaller_param)   ← RECURSIVE CASE        │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Call Stack dan Eksekusi Rekursi

```
CALL STACK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Call Stack adalah struktur data yang menyimpan informasi              │
│  pemanggilan fungsi. Setiap pemanggilan fungsi menambah "frame"        │
│  baru ke stack.                                                         │
│                                                                         │
│  CONTOH: faktorial(4)                                                  │
│                                                                         │
│  FUNCTION faktorial(n)                                                 │
│      IF n <= 1 THEN RETURN 1 ENDIF                                     │
│      RETURN n * faktorial(n-1)                                         │
│  ENDFUNCTION                                                           │
│                                                                         │
│  FASE PUSH (Memanggil):                                                │
│                                                                         │
│  Stack kosong    │ fakt(4)     │ fakt(3)     │ fakt(2)     │ fakt(1)  │
│       │          │    │        │    │        │    │        │    │     │
│       ▼          │    ▼        │    ▼        │    ▼        │    ▼     │
│  ┌─────────┐     │ ┌─────────┐│ ┌─────────┐ │ ┌─────────┐ │ ┌─────────┐
│  │  empty  │     │ │ n=4     ││ │ n=3     │ │ │ n=2     │ │ │ n=1     │
│  └─────────┘     │ └─────────┘│ ├─────────┤ │ ├─────────┤ │ ├─────────┤
│                  │            │ │ n=4     │ │ │ n=3     │ │ │ n=2     │
│                  │            │ └─────────┘ │ ├─────────┤ │ ├─────────┤
│                  │            │             │ │ n=4     │ │ │ n=3     │
│                  │            │             │ └─────────┘ │ ├─────────┤
│                  │            │             │             │ │ n=4     │
│                  │            │             │             │ └─────────┘
│                                                                         │
│  FASE POP (Kembali dengan nilai):                                      │
│                                                                         │
│  fakt(1)=1       │ fakt(2)=2   │ fakt(3)=6   │ fakt(4)=24  │ Hasil=24 │
│  ┌─────────┐     │ ┌─────────┐ │ ┌─────────┐ │ ┌─────────┐ │          │
│  │ n=1     │     │ │ n=2     │ │ │ n=3     │ │ │ n=4     │ │          │
│  │ ret:1   │     │ │ ret:2×1 │ │ │ ret:3×2 │ │ │ ret:4×6 │ │          │
│  ├─────────┤     │ ├─────────┤ │ ├─────────┤ │ └─────────┘ │          │
│  │ n=2     │     │ │ n=3     │ │ │ n=4     │ │             │          │
│  ├─────────┤     │ ├─────────┤ │ └─────────┘ │             │          │
│  │ n=3     │     │ │ n=4     │ │             │             │          │
│  ├─────────┤     │ └─────────┘ │             │             │          │
│  │ n=4     │     │             │             │             │          │
│  └─────────┘     │             │             │             │          │
│                                                                         │
│  TRACE LENGKAP:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  faktorial(4)                                                   │   │
│  │  = 4 * faktorial(3)                                             │   │
│  │  = 4 * (3 * faktorial(2))                                       │   │
│  │  = 4 * (3 * (2 * faktorial(1)))                                 │   │
│  │  = 4 * (3 * (2 * 1))           ← Base case tercapai            │   │
│  │  = 4 * (3 * 2)                                                  │   │
│  │  = 4 * 6                                                        │   │
│  │  = 24                                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Contoh Klasik Rekursi

### 4.1 Faktorial

```
FAKTORIAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI MATEMATIS:                                                   │
│  n! = n × (n-1) × (n-2) × ... × 2 × 1                                  │
│  0! = 1 (by definition)                                                │
│                                                                         │
│  DEFINISI REKURSIF:                                                    │
│  • Base case: 0! = 1, 1! = 1                                          │
│  • Recursive case: n! = n × (n-1)!                                    │
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION faktorial(n)                                          │   │
│  │      // Base case                                               │   │
│  │      IF n <= 1 THEN                                             │   │
│  │          RETURN 1                                               │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Recursive case                                          │   │
│  │      RETURN n * faktorial(n - 1)                                │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PERHITUNGAN:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  faktorial(5)                                                   │   │
│  │  = 5 × faktorial(4)                                             │   │
│  │  = 5 × 4 × faktorial(3)                                         │   │
│  │  = 5 × 4 × 3 × faktorial(2)                                     │   │
│  │  = 5 × 4 × 3 × 2 × faktorial(1)                                 │   │
│  │  = 5 × 4 × 3 × 2 × 1                                            │   │
│  │  = 120                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Fibonacci

```
FIBONACCI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DERET FIBONACCI:                                                      │
│  0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, ...                          │
│                                                                         │
│  Setiap bilangan = jumlah 2 bilangan sebelumnya                        │
│                                                                         │
│  DEFINISI REKURSIF:                                                    │
│  • Base case: fib(0) = 0, fib(1) = 1                                  │
│  • Recursive case: fib(n) = fib(n-1) + fib(n-2)                       │
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION fibonacci(n)                                          │   │
│  │      // Base cases                                              │   │
│  │      IF n == 0 THEN RETURN 0 ENDIF                              │   │
│  │      IF n == 1 THEN RETURN 1 ENDIF                              │   │
│  │                                                                  │   │
│  │      // Recursive case                                          │   │
│  │      RETURN fibonacci(n-1) + fibonacci(n-2)                     │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POHON REKURSI fib(5):                                                 │
│                                                                         │
│                          fib(5)                                        │
│                         /      \                                       │
│                    fib(4)      fib(3)                                  │
│                    /   \       /    \                                  │
│               fib(3)  fib(2) fib(2) fib(1)                             │
│               /  \     / \    / \      │                               │
│          fib(2) fib(1) ...  ...  ...   1                               │
│           / \     │                                                    │
│      fib(1) fib(0) 1                                                   │
│         │     │                                                        │
│         1     0                                                        │
│                                                                         │
│  PERHATIKAN: Banyak perhitungan yang berulang!                        │
│  fib(3) dihitung 2 kali, fib(2) dihitung 3 kali, dll.                 │
│  → Tidak efisien! Kompleksitas: O(2^n)                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Pangkat (Power)

```
PANGKAT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI REKURSIF:                                                    │
│  • Base case: x^0 = 1                                                 │
│  • Recursive case: x^n = x × x^(n-1)                                  │
│                                                                         │
│  VERSI SEDERHANA:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION power(x, n)                                           │   │
│  │      IF n == 0 THEN                                             │   │
│  │          RETURN 1                                               │   │
│  │      ENDIF                                                      │   │
│  │      RETURN x * power(x, n - 1)                                 │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  // Kompleksitas: O(n)                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERSI EFISIEN (Fast Exponentiation):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION powerFast(x, n)                                       │   │
│  │      IF n == 0 THEN                                             │   │
│  │          RETURN 1                                               │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      IF n % 2 == 0 THEN                                         │   │
│  │          half = powerFast(x, n/2)                               │   │
│  │          RETURN half * half                                     │   │
│  │      ELSE                                                       │   │
│  │          RETURN x * powerFast(x, n-1)                           │   │
│  │      ENDIF                                                      │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  // Kompleksitas: O(log n) - jauh lebih cepat!                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.4 GCD (Greatest Common Divisor)

```
GCD - ALGORITMA EUCLIDEAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GCD(a, b) = bilangan terbesar yang membagi a dan b                   │
│                                                                         │
│  DEFINISI REKURSIF (Euclidean):                                        │
│  • Base case: gcd(a, 0) = a                                           │
│  • Recursive case: gcd(a, b) = gcd(b, a mod b)                        │
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION gcd(a, b)                                             │   │
│  │      IF b == 0 THEN                                             │   │
│  │          RETURN a                                               │   │
│  │      ENDIF                                                      │   │
│  │      RETURN gcd(b, a % b)                                       │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: gcd(48, 18)                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  gcd(48, 18)                                                    │   │
│  │  = gcd(18, 48 % 18) = gcd(18, 12)                              │   │
│  │  = gcd(12, 18 % 12) = gcd(12, 6)                               │   │
│  │  = gcd(6, 12 % 6)   = gcd(6, 0)                                │   │
│  │  = 6   ← Base case tercapai                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Tower of Hanoi

```
TOWER OF HANOI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                              │
│  Pindahkan n disk dari tiang A ke tiang C dengan bantuan tiang B.     │
│                                                                         │
│  ATURAN:                                                               │
│  1. Hanya boleh memindahkan 1 disk per langkah                        │
│  2. Disk besar tidak boleh di atas disk kecil                         │
│                                                                         │
│  VISUALISASI (3 disk):                                                 │
│                                                                         │
│  AWAL:                              AKHIR:                             │
│      |           |          |           |          |          |       │
│     [1]          |          |           |          |         [1]      │
│    [ 2 ]         |          |           |          |        [ 2 ]     │
│   [  3  ]        |          |           |          |       [  3  ]    │
│  ─────────  ─────────  ─────────   ─────────  ─────────  ─────────    │
│      A           B          C           A          B          C       │
│                                                                         │
│  SOLUSI REKURSIF:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  PROCEDURE hanoi(n, source, auxiliary, destination)             │   │
│  │      IF n == 1 THEN                                             │   │
│  │          PRINT "Pindah disk 1 dari " + source + " ke " + dest   │   │
│  │          RETURN                                                 │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Pindahkan n-1 disk dari source ke auxiliary             │   │
│  │      hanoi(n-1, source, destination, auxiliary)                 │   │
│  │                                                                  │   │
│  │      // Pindahkan disk terbesar dari source ke destination      │   │
│  │      PRINT "Pindah disk " + n + " dari " + source + " ke " + dest│  │
│  │                                                                  │   │
│  │      // Pindahkan n-1 disk dari auxiliary ke destination        │   │
│  │      hanoi(n-1, auxiliary, source, destination)                 │   │
│  │  ENDPROCEDURE                                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRACE hanoi(3, A, B, C):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Pindah disk 1 dari A ke C                                   │   │
│  │  2. Pindah disk 2 dari A ke B                                   │   │
│  │  3. Pindah disk 1 dari C ke B                                   │   │
│  │  4. Pindah disk 3 dari A ke C                                   │   │
│  │  5. Pindah disk 1 dari B ke A                                   │   │
│  │  6. Pindah disk 2 dari B ke C                                   │   │
│  │  7. Pindah disk 1 dari A ke C                                   │   │
│  │                                                                  │   │
│  │  Total langkah untuk n disk = 2^n - 1                           │   │
│  │  n=3: 2^3 - 1 = 7 langkah                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Rekursi dengan Array

```
REKURSI DENGAN ARRAY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SUM ARRAY:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION sumArray(arr, n)                                      │   │
│  │      // Base case: array kosong                                 │   │
│  │      IF n == 0 THEN                                             │   │
│  │          RETURN 0                                               │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Recursive: elemen terakhir + sum sisanya               │   │
│  │      RETURN arr[n-1] + sumArray(arr, n-1)                       │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  // Contoh: sumArray([1,2,3,4,5], 5)                            │   │
│  │  // = 5 + sumArray([1,2,3,4], 4)                                │   │
│  │  // = 5 + 4 + sumArray([1,2,3], 3)                              │   │
│  │  // = 5 + 4 + 3 + sumArray([1,2], 2)                            │   │
│  │  // = 5 + 4 + 3 + 2 + sumArray([1], 1)                          │   │
│  │  // = 5 + 4 + 3 + 2 + 1 + sumArray([], 0)                       │   │
│  │  // = 5 + 4 + 3 + 2 + 1 + 0 = 15                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FIND MAX:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION findMax(arr, n)                                       │   │
│  │      IF n == 1 THEN                                             │   │
│  │          RETURN arr[0]                                          │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      maxOfRest = findMax(arr, n-1)                              │   │
│  │                                                                  │   │
│  │      IF arr[n-1] > maxOfRest THEN                               │   │
│  │          RETURN arr[n-1]                                        │   │
│  │      ELSE                                                       │   │
│  │          RETURN maxOfRest                                       │   │
│  │      ENDIF                                                      │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BINARY SEARCH (Rekursif):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION binarySearch(arr, low, high, target)                  │   │
│  │      IF low > high THEN                                         │   │
│  │          RETURN -1   // Tidak ditemukan                         │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      mid = (low + high) / 2                                     │   │
│  │                                                                  │   │
│  │      IF arr[mid] == target THEN                                 │   │
│  │          RETURN mid                                             │   │
│  │      ELSE IF arr[mid] > target THEN                             │   │
│  │          RETURN binarySearch(arr, low, mid-1, target)           │   │
│  │      ELSE                                                       │   │
│  │          RETURN binarySearch(arr, mid+1, high, target)          │   │
│  │      ENDIF                                                      │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Rekursi vs Iterasi

| Aspek | Rekursi | Iterasi |
|-------|---------|---------|
| **Readability** | Lebih elegant untuk masalah rekursif | Bisa lebih panjang |
| **Memory** | Butuh stack space | Konstant (biasanya) |
| **Performance** | Overhead function call | Lebih cepat |
| **Debugging** | Lebih sulit | Lebih mudah |
| **Use Case** | Tree, divide-conquer | Loop sederhana |

```
KONVERSI REKURSI KE ITERASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FAKTORIAL REKURSIF:           FAKTORIAL ITERATIF:                     │
│  ┌────────────────────┐        ┌────────────────────┐                  │
│  │ FUNCTION fakt(n)   │        │ FUNCTION fakt(n)   │                  │
│  │   IF n <= 1 THEN   │        │   result = 1       │                  │
│  │     RETURN 1       │        │   FOR i = 2 TO n   │                  │
│  │   ENDIF            │        │     result *= i    │                  │
│  │   RETURN n*fakt(n-1)│       │   ENDFOR           │                  │
│  │ ENDFUNCTION        │        │   RETURN result    │                  │
│  └────────────────────┘        │ ENDFUNCTION        │                  │
│                                └────────────────────┘                  │
│                                                                         │
│  FIBONACCI REKURSIF:           FIBONACCI ITERATIF:                     │
│  ┌────────────────────┐        ┌────────────────────┐                  │
│  │ FUNCTION fib(n)    │        │ FUNCTION fib(n)    │                  │
│  │   IF n<=1 RETURN n │        │   IF n<=1 RETURN n │                  │
│  │   RETURN fib(n-1)  │        │   a=0, b=1         │                  │
│  │        + fib(n-2)  │        │   FOR i=2 TO n     │                  │
│  │ ENDFUNCTION        │        │     c = a + b      │                  │
│  │                    │        │     a = b          │                  │
│  │ Kompleksitas: O(2^n)│       │     b = c          │                  │
│  └────────────────────┘        │   ENDFOR           │                  │
│                                │   RETURN b         │                  │
│                                │ ENDFUNCTION        │                  │
│                                │                    │                  │
│                                │ Kompleksitas: O(n) │                  │
│                                └────────────────────┘                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Tail Recursion

```
TAIL RECURSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Tail recursion adalah rekursi di mana pemanggilan rekursif adalah    │
│  OPERASI TERAKHIR sebelum return.                                      │
│                                                                         │
│  KEUNTUNGAN: Compiler dapat mengoptimasi (Tail Call Optimization)      │
│  sehingga tidak menambah stack frame.                                  │
│                                                                         │
│  NON-TAIL RECURSIVE:           TAIL RECURSIVE:                         │
│  ┌────────────────────┐        ┌────────────────────────────────┐      │
│  │ FUNCTION fakt(n)   │        │ FUNCTION fakt(n, acc=1)        │      │
│  │   IF n <= 1 THEN   │        │   IF n <= 1 THEN               │      │
│  │     RETURN 1       │        │     RETURN acc                 │      │
│  │   ENDIF            │        │   ENDIF                        │      │
│  │                    │        │                                │      │
│  │   // Setelah rekursi│       │   // Rekursi adalah operasi   │      │
│  │   // masih ada ×n  │        │   // terakhir (tail position) │      │
│  │   RETURN n * fakt(n-1)│     │   RETURN fakt(n-1, n * acc)    │      │
│  │ ENDFUNCTION        │        │ ENDFUNCTION                    │      │
│  └────────────────────┘        └────────────────────────────────┘      │
│                                                                         │
│  TRACE NON-TAIL:               TRACE TAIL:                             │
│  fakt(4)                       fakt(4, 1)                              │
│  = 4 * fakt(3)                 = fakt(3, 4*1) = fakt(3, 4)            │
│  = 4 * 3 * fakt(2)             = fakt(2, 3*4) = fakt(2, 12)           │
│  = 4 * 3 * 2 * fakt(1)         = fakt(1, 2*12) = fakt(1, 24)          │
│  = 4 * 3 * 2 * 1               = 24                                   │
│  = 24                                                                   │
│                                                                         │
│  Stack depth: O(n)             Stack depth: O(1) dengan TCO           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Common Mistakes

```
KESALAHAN UMUM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. LUPA BASE CASE                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // SALAH - infinite recursion!                                 │   │
│  │  FUNCTION fakt(n)                                               │   │
│  │      RETURN n * fakt(n-1)   // Tidak ada base case!            │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  ERROR: Stack Overflow                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. BASE CASE TIDAK TERCAPAI                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // SALAH - parameter tidak menuju base case                   │   │
│  │  FUNCTION countdown(n)                                          │   │
│  │      IF n == 0 THEN RETURN ENDIF                                │   │
│  │      PRINT n                                                    │   │
│  │      countdown(n + 1)    // Harusnya n - 1!                    │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. TERLALU BANYAK REKURSI (Tidak Efisien)                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Fibonacci naif - O(2^n)                                     │   │
│  │  fib(50) → Akan memakan waktu sangat lama!                     │   │
│  │                                                                  │   │
│  │  Solusi: Gunakan memoization atau iterasi                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. STACK OVERFLOW                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Rekursi terlalu dalam                                       │   │
│  │  countdown(100000)  // Mungkin melebihi stack limit            │   │
│  │                                                                  │   │
│  │  Solusi: Gunakan iterasi untuk kasus besar                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RINGKASAN CHAPTER 7

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  REKURSI adalah teknik di mana fungsi memanggil dirinya sendiri.      │
│                                                                         │
│  KOMPONEN WAJIB:                                                       │
│  • Base case: kondisi berhenti                                        │
│  • Recursive case: pemanggilan diri dengan masalah lebih kecil        │
│                                                                         │
│  CONTOH KLASIK:                                                        │
│  • Faktorial, Fibonacci, Power, GCD                                   │
│  • Tower of Hanoi                                                     │
│  • Binary Search, operasi array                                       │
│                                                                         │
│  REKURSI vs ITERASI:                                                   │
│  • Rekursi: lebih elegant, butuh stack space                          │
│  • Iterasi: lebih efisien, lebih mudah di-debug                       │
│                                                                         │
│  TIPS:                                                                 │
│  • Selalu definisikan base case                                       │
│  • Pastikan menuju base case                                          │
│  • Pertimbangkan tail recursion untuk optimasi                        │
│  • Gunakan memoization untuk menghindari perhitungan berulang         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Rekursi Dasar
1. Buat fungsi rekursif `sumDigits(n)` untuk menjumlahkan digit
2. Buat fungsi `reverseString(s)` secara rekursif
3. Buat fungsi `countDown(n)` dan `countUp(n)`

### Latihan 2: Rekursi Array
1. Buat fungsi `isInArray(arr, n, target)` secara rekursif
2. Buat fungsi `printArray(arr, n)` secara rekursif (maju dan mundur)

### Latihan 3: Rekursi Lanjutan
1. Implementasikan Tower of Hanoi untuk 4 disk
2. Buat fungsi `isPalindrome(s)` secara rekursif

---

## 12. Referensi

1. Cormen et al. "Introduction to Algorithms."
2. Sedgewick & Wayne. "Algorithms."
3. Abelson & Sussman. "Structure and Interpretation of Computer Programs."

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Algoritma Searching**
- Linear Search
- Binary Search
- Analisis kompleksitas
- Perbandingan algoritma searching
