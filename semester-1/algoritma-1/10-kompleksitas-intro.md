# Pengantar Kompleksitas Algoritma
**Persona:** Dr. Rudi Hartono, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 1
**Kode:** 01153
**SKS:** 4
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Intermediate
**Keywords:** kompleksitas, Big-O, time complexity, space complexity, analisis algoritma, efisiensi

---

## 1. Pendahuluan

```
KOMPLEKSITAS ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Kompleksitas algoritma adalah ukuran EFISIENSI algoritma dalam        │
│  menggunakan sumber daya (waktu dan memori).                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA PERLU MENGANALISIS KOMPLEKSITAS?                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Dua algoritma yang menghasilkan output sama bisa memiliki      │   │
│  │  performa yang SANGAT BERBEDA!                                  │   │
│  │                                                                  │   │
│  │  Contoh: Mencari dalam 1 juta data                              │   │
│  │                                                                  │   │
│  │  LINEAR SEARCH:    1,000,000 operasi  →  1 detik               │   │
│  │  BINARY SEARCH:          20 operasi  →  0.00002 detik          │   │
│  │                                                                  │   │
│  │  Perbedaan: 50,000 kali lebih cepat!                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami pentingnya analisis algoritma                       │   │
│  │ • Menguasai notasi Big-O                                       │   │
│  │ • Membedakan time complexity dan space complexity              │   │
│  │ • Menganalisis kompleksitas algoritma sederhana                │   │
│  │ • Memahami best, average, dan worst case                       │   │
│  │ • Membandingkan efisiensi berbagai algoritma                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Notasi Big-O

### 2.1 Konsep Dasar

```
NOTASI BIG-O

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Big-O menggambarkan UPPER BOUND (batas atas) dari pertumbuhan         │
│  fungsi waktu/ruang seiring bertambahnya ukuran input (n).             │
│                                                                         │
│  Big-O MENGABAIKAN:                                                    │
│  • Konstanta (5n → O(n))                                              │
│  • Suku berorde lebih rendah (n² + n → O(n²))                         │
│                                                                         │
│  MENGAPA?                                                              │
│  Untuk n yang sangat besar, suku dengan orde tertinggi MENDOMINASI.   │
│                                                                         │
│  CONTOH:                                                               │
│  f(n) = 3n² + 100n + 500                                              │
│                                                                         │
│  ┌─────────────┬──────────────┬──────────────┬──────────────┐          │
│  │      n      │     3n²      │    100n      │     500      │          │
│  ├─────────────┼──────────────┼──────────────┼──────────────┤          │
│  │      10     │     300      │    1,000     │     500      │          │
│  │     100     │   30,000     │   10,000     │     500      │          │
│  │   1,000     │ 3,000,000    │  100,000     │     500      │          │
│  │  10,000     │300,000,000   │ 1,000,000    │     500      │          │
│  └─────────────┴──────────────┴──────────────┴──────────────┘          │
│                                                                         │
│  Untuk n=10,000: 3n² = 300 juta, 100n = 1 juta, 500 = 500             │
│  Suku 3n² mendominasi 99.7%                                            │
│                                                                         │
│  Jadi: 3n² + 100n + 500 = O(n²)                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Kompleksitas Umum

```
KOMPLEKSITAS UMUM (Terurut dari Tercepat ke Terlambat)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────────┬─────────────────────────────────────────────────────┐│
│  │   Big-O      │  Nama & Penjelasan                                  ││
│  ├──────────────┼─────────────────────────────────────────────────────┤│
│  │   O(1)       │  Constant - Tidak bergantung pada ukuran input     ││
│  │              │  Contoh: Akses array by index                       ││
│  ├──────────────┼─────────────────────────────────────────────────────┤│
│  │   O(log n)   │  Logarithmic - Membagi masalah menjadi setengah    ││
│  │              │  Contoh: Binary search                              ││
│  ├──────────────┼─────────────────────────────────────────────────────┤│
│  │   O(n)       │  Linear - Berbanding lurus dengan input             ││
│  │              │  Contoh: Linear search, traversal array             ││
│  ├──────────────┼─────────────────────────────────────────────────────┤│
│  │   O(n log n) │  Linearithmic - Lebih baik dari kuadratik          ││
│  │              │  Contoh: Merge sort, Quick sort (avg)               ││
│  ├──────────────┼─────────────────────────────────────────────────────┤│
│  │   O(n²)      │  Quadratic - Loop bersarang                        ││
│  │              │  Contoh: Bubble sort, Selection sort                ││
│  ├──────────────┼─────────────────────────────────────────────────────┤│
│  │   O(n³)      │  Cubic - Tiga nested loop                          ││
│  │              │  Contoh: Perkalian matriks naive                    ││
│  ├──────────────┼─────────────────────────────────────────────────────┤│
│  │   O(2ⁿ)      │  Exponential - Sangat lambat                       ││
│  │              │  Contoh: Fibonacci rekursif naive                   ││
│  ├──────────────┼─────────────────────────────────────────────────────┤│
│  │   O(n!)      │  Factorial - Paling lambat                         ││
│  │              │  Contoh: Brute force permutasi                      ││
│  └──────────────┴─────────────────────────────────────────────────────┘│
│                                                                         │
│  GRAFIK PERTUMBUHAN:                                                   │
│                                                                         │
│  operasi                                                               │
│     │                                                    O(n!)        │
│     │                                              O(2ⁿ)              │
│     │                                        ╱                        │
│     │                                   ╱╱╱╱                          │
│     │                             O(n²)                               │
│     │                        ╱╱╱╱                                     │
│     │                  ╱╱╱╱   O(n log n)                              │
│     │             ╱╱╱╱   ────────                                     │
│     │        ╱╱╱╱──────      O(n)                                     │
│     │   ────────────────────────  O(log n)                            │
│     │   ─────────────────────────────────────  O(1)                   │
│     └────────────────────────────────────────────────▶ n              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Perbandingan Jumlah Operasi

| n | O(1) | O(log n) | O(n) | O(n log n) | O(n²) | O(2ⁿ) |
|---|------|----------|------|------------|-------|-------|
| 10 | 1 | 3 | 10 | 33 | 100 | 1,024 |
| 100 | 1 | 7 | 100 | 664 | 10,000 | 10³⁰ |
| 1,000 | 1 | 10 | 1,000 | 9,966 | 1,000,000 | 10³⁰¹ |
| 10,000 | 1 | 13 | 10,000 | 132,877 | 100,000,000 | ∞ |

---

## 3. Menghitung Kompleksitas

### 3.1 Aturan Dasar

```
ATURAN MENGHITUNG KOMPLEKSITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. OPERASI DASAR = O(1)                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Assignment: x = 5                                            │   │
│  │  • Aritmatika: x + y, x * y                                     │   │
│  │  • Perbandingan: x > y, x == y                                  │   │
│  │  • Akses array: arr[i]                                          │   │
│  │  • Return statement                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SEQUENCE = JUMLAHKAN, ambil yang terbesar                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  statement1;    // O(1)                                         │   │
│  │  statement2;    // O(n)                                         │   │
│  │  statement3;    // O(n²)                                        │   │
│  │                                                                  │   │
│  │  Total = O(1) + O(n) + O(n²) = O(n²)                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. LOOP = Jumlah iterasi × kompleksitas body                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FOR i = 1 TO n           // n iterasi                          │   │
│  │      statement;           // O(1)                               │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  Total = n × O(1) = O(n)                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. NESTED LOOP = KALIKAN                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FOR i = 1 TO n           // n iterasi                          │   │
│  │      FOR j = 1 TO n       // n iterasi                          │   │
│  │          statement;       // O(1)                               │   │
│  │      ENDFOR                                                     │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  Total = n × n × O(1) = O(n²)                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. IF-ELSE = Ambil yang terbesar                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  IF condition THEN                                              │   │
│  │      branch1;             // O(n)                               │   │
│  │  ELSE                                                           │   │
│  │      branch2;             // O(n²)                              │   │
│  │  ENDIF                                                          │   │
│  │                                                                  │   │
│  │  Total = max(O(n), O(n²)) = O(n²)                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Analisis

```
CONTOH ANALISIS KOMPLEKSITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Linear Search                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION linearSearch(arr, n, target)                          │   │
│  │      FOR i = 0 TO n-1              ← n iterasi                 │   │
│  │          IF arr[i] == target THEN   ← O(1)                     │   │
│  │              RETURN i               ← O(1)                     │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN -1                      ← O(1)                     │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  Loop berjalan n kali, body O(1)                               │   │
│  │  Kompleksitas: O(n)                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Bubble Sort                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  PROCEDURE bubbleSort(arr, n)                                   │   │
│  │      FOR i = 0 TO n-2              ← n-1 iterasi              │   │
│  │          FOR j = 0 TO n-2-i        ← (n-1-i) iterasi          │   │
│  │              IF arr[j] > arr[j+1] THEN  ← O(1)                 │   │
│  │                  swap(arr[j], arr[j+1]) ← O(1)                 │   │
│  │              ENDIF                                              │   │
│  │          ENDFOR                                                 │   │
│  │      ENDFOR                                                     │   │
│  │  ENDPROCEDURE                                                   │   │
│  │                                                                  │   │
│  │  Total perbandingan:                                            │   │
│  │  (n-1) + (n-2) + ... + 1 = n(n-1)/2 ≈ n²/2                     │   │
│  │  Kompleksitas: O(n²)                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 3: Binary Search                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION binarySearch(arr, n, target)                          │   │
│  │      low = 0                                                    │   │
│  │      high = n - 1                                               │   │
│  │                                                                  │   │
│  │      WHILE low <= high DO          ← berapa kali?              │   │
│  │          mid = (low + high) / 2     ← O(1)                     │   │
│  │          IF arr[mid] == target THEN ← O(1)                     │   │
│  │              RETURN mid                                         │   │
│  │          ELSE IF arr[mid] < target THEN                         │   │
│  │              low = mid + 1          ← eliminasi setengah       │   │
│  │          ELSE                                                   │   │
│  │              high = mid - 1                                     │   │
│  │          ENDIF                                                  │   │
│  │      ENDWHILE                                                   │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  Setiap iterasi, ukuran masalah dibagi 2:                      │   │
│  │  n → n/2 → n/4 → n/8 → ... → 1                                 │   │
│  │  Jumlah iterasi: log₂(n)                                       │   │
│  │  Kompleksitas: O(log n)                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Time Complexity vs Space Complexity

```
TIME vs SPACE COMPLEXITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TIME COMPLEXITY:                                                      │
│  Mengukur berapa banyak WAKTU/OPERASI yang diperlukan                  │
│  relatif terhadap ukuran input.                                        │
│                                                                         │
│  SPACE COMPLEXITY:                                                     │
│  Mengukur berapa banyak MEMORI TAMBAHAN yang diperlukan                │
│  relatif terhadap ukuran input.                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH PERBANDINGAN:                                                  │
│                                                                         │
│  ITERATIVE SUM (Space: O(1)):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION sum(arr, n)                                           │   │
│  │      total = 0           ← 1 variabel tambahan                 │   │
│  │      FOR i = 0 TO n-1                                           │   │
│  │          total = total + arr[i]                                 │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN total                                               │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  Time: O(n), Space: O(1)                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RECURSIVE SUM (Space: O(n)):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION sumRec(arr, n)                                        │   │
│  │      IF n == 0 THEN RETURN 0 ENDIF                              │   │
│  │      RETURN arr[n-1] + sumRec(arr, n-1)                         │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  Time: O(n), Space: O(n) ← karena call stack                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRADE-OFF:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Kadang kita bisa "menukar" waktu dengan ruang, atau           │   │
│  │  sebaliknya.                                                    │   │
│  │                                                                  │   │
│  │  Contoh: Memoization                                            │   │
│  │  • Tanpa memo: Fibonacci rekursif O(2ⁿ) time, O(n) space       │   │
│  │  • Dengan memo: Fibonacci O(n) time, O(n) space                │   │
│  │                                                                  │   │
│  │  Kita "bayar" dengan space tambahan untuk mendapat time        │   │
│  │  yang jauh lebih baik.                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Best, Average, Worst Case

```
BEST, AVERAGE, WORST CASE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Algoritma yang sama bisa memiliki performa berbeda tergantung         │
│  pada INPUT yang diberikan.                                            │
│                                                                         │
│  CONTOH: Linear Search                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  arr = [5, 2, 8, 1, 9, 3, 7]                                    │   │
│  │                                                                  │   │
│  │  BEST CASE: Target = 5 (di index 0)                             │   │
│  │  Langsung ketemu! 1 perbandingan → O(1)                        │   │
│  │                                                                  │   │
│  │  AVERAGE CASE: Target ada di tengah-tengah                      │   │
│  │  Rata-rata n/2 perbandingan → O(n)                             │   │
│  │                                                                  │   │
│  │  WORST CASE: Target = 7 (di akhir) atau tidak ada              │   │
│  │  Cek seluruh array, n perbandingan → O(n)                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: Quick Sort                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  BEST/AVERAGE CASE: Pivot membagi rata → O(n log n)            │   │
│  │  WORST CASE: Pivot selalu terkecil/terbesar → O(n²)            │   │
│  │              (misal: data sudah terurut)                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RINGKASAN ALGORITMA:                                                  │
│  ┌─────────────────┬───────────┬───────────┬───────────┐              │
│  │   Algoritma     │   Best    │  Average  │   Worst   │              │
│  ├─────────────────┼───────────┼───────────┼───────────┤              │
│  │ Linear Search   │   O(1)    │   O(n)    │   O(n)    │              │
│  │ Binary Search   │   O(1)    │ O(log n)  │ O(log n)  │              │
│  │ Bubble Sort     │   O(n)*   │   O(n²)   │   O(n²)   │              │
│  │ Selection Sort  │   O(n²)   │   O(n²)   │   O(n²)   │              │
│  │ Insertion Sort  │   O(n)    │   O(n²)   │   O(n²)   │              │
│  │ Quick Sort      │ O(n log n)│ O(n log n)│   O(n²)   │              │
│  │ Merge Sort      │ O(n log n)│ O(n log n)│ O(n log n)│              │
│  └─────────────────┴───────────┴───────────┴───────────┘              │
│  * dengan optimasi flag                                                │
│                                                                         │
│  CATATAN: Biasanya kita fokus pada WORST CASE karena:                 │
│  1. Memberikan garansi performa                                       │
│  2. Lebih mudah dianalisis                                            │
│  3. Average case sering mendekati worst case                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Notasi Lain

```
NOTASI ASIMTOTIK LAINNYA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Selain Big-O, ada notasi lain yang mungkin ditemui:                  │
│                                                                         │
│  1. BIG-O: O(n) - Upper Bound (Batas Atas)                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  "Algoritma ini PALING LAMBAT akan berjalan dalam O(n)"        │   │
│  │  Fokus: WORST CASE                                              │   │
│  │  Paling sering digunakan                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. BIG-OMEGA: Ω(n) - Lower Bound (Batas Bawah)                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  "Algoritma ini PALING CEPAT akan berjalan dalam Ω(n)"         │   │
│  │  Fokus: BEST CASE                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. BIG-THETA: Θ(n) - Tight Bound (Batas Ketat)                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  "Algoritma ini SELALU berjalan dalam Θ(n)"                    │   │
│  │  Upper = Lower bound                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│                                                                         │
│       f(n)                                                             │
│         │      ╱╱╱╱ c₂ × g(n)  (upper bound)                          │
│         │    ╱╱╱╱                                                      │
│         │  ╱╱╱╱  ── f(n) ← fungsi aktual                              │
│         │╱╱╱╱  ────                                                    │
│         │╱ ──────── c₁ × g(n)  (lower bound)                          │
│         │                                                              │
│         └────────────────────────────▶ n                              │
│                                                                         │
│  Jika c₁ × g(n) ≤ f(n) ≤ c₂ × g(n), maka f(n) = Θ(g(n))              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Tips Optimasi

```
TIPS OPTIMASI ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. HINDARI NESTED LOOP JIKA MEMUNGKINKAN                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SEBELUM O(n²):                SESUDAH O(n):                    │   │
│  │  ┌───────────────────┐        ┌───────────────────┐            │   │
│  │  │ FOR i = 0 TO n    │        │ set = {}          │            │   │
│  │  │   FOR j = 0 TO n  │        │ FOR i = 0 TO n    │            │   │
│  │  │     IF a[i]+a[j]==t│       │   IF (t-a[i])∈set │            │   │
│  │  │       return true │        │     return true   │            │   │
│  │  │   ENDFOR          │        │   set.add(a[i])   │            │   │
│  │  │ ENDFOR            │        │ ENDFOR            │            │   │
│  │  └───────────────────┘        └───────────────────┘            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. GUNAKAN STRUKTUR DATA YANG TEPAT                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Array: Akses index O(1), search O(n)                        │   │
│  │  • Sorted Array: Binary search O(log n)                        │   │
│  │  • Hash Table: Insert/search O(1) average                      │   │
│  │  • Tree: Search O(log n), insert O(log n)                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. DIVIDE AND CONQUER                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Pecah masalah menjadi submasalah yang lebih kecil             │   │
│  │  Contoh: Binary search, Merge sort, Quick sort                 │   │
│  │  Biasanya menghasilkan O(log n) atau O(n log n)               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. EARLY TERMINATION                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Hentikan proses segera setelah tujuan tercapai                │   │
│  │  Contoh: Return segera setelah elemen ditemukan                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. MEMOIZATION / CACHING                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Simpan hasil perhitungan untuk digunakan lagi                 │   │
│  │  Contoh: Fibonacci dengan memoization                          │   │
│  │  Trade-off: Space untuk Time                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Rangkuman

```
RINGKASAN CHAPTER 10

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KOMPLEKSITAS ALGORITMA mengukur efisiensi dalam waktu dan ruang.     │
│                                                                         │
│  NOTASI BIG-O:                                                         │
│  • Menggambarkan upper bound pertumbuhan fungsi                       │
│  • Abaikan konstanta dan suku berorde rendah                          │
│                                                                         │
│  URUTAN EFISIENSI (tercepat → terlambat):                             │
│  O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)          │
│                                                                         │
│  MENGHITUNG KOMPLEKSITAS:                                              │
│  • Operasi dasar: O(1)                                                │
│  • Loop: iterasi × body                                               │
│  • Nested loop: kalikan                                               │
│  • Sequence/if-else: ambil terbesar                                   │
│                                                                         │
│  TIME vs SPACE:                                                        │
│  • Time: berapa operasi                                               │
│  • Space: berapa memori tambahan                                      │
│                                                                         │
│  BEST/AVERAGE/WORST:                                                   │
│  • Fokus utama biasanya pada WORST CASE                               │
│  • Memberikan garansi performa                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Analisis Kompleksitas
1. Tentukan kompleksitas waktu dari kode berikut:
```
FOR i = 1 TO n
    FOR j = 1 TO n
        FOR k = 1 TO n
            PRINT i*j*k
        ENDFOR
    ENDFOR
ENDFOR
```

2. Tentukan kompleksitas:
```
FOR i = 1 TO n
    FOR j = i TO n
        statement
    ENDFOR
ENDFOR
```

### Latihan 2: Perbandingan
1. Algoritma A: O(n²) memproses 1000 data dalam 1 detik
   Algoritma B: O(n log n) memproses 1000 data dalam 1 detik
   Berapa waktu untuk 1,000,000 data masing-masing?

### Latihan 3: Optimasi
1. Optimasi fungsi berikut dari O(n²) ke O(n):
   Cari apakah ada duplikat dalam array

---

## 10. Referensi

1. Cormen et al. "Introduction to Algorithms." MIT Press.
2. Sedgewick & Wayne. "Algorithms." Addison-Wesley.
3. Skiena, Steven. "The Algorithm Design Manual."

---

## 11. Penutup Mata Kuliah

```
PENUTUP MATA KULIAH ALGORITMA DAN STRUKTUR DATA 1

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Selamat! Anda telah menyelesaikan materi Algoritma dan Struktur      │
│  Data 1. Berikut ringkasan yang telah dipelajari:                      │
│                                                                         │
│  MATERI YANG TELAH DIPELAJARI:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  01. Pengantar Algoritma                                        │   │
│  │  02. Variabel dan Tipe Data                                     │   │
│  │  03. Struktur Percabangan                                       │   │
│  │  04. Struktur Perulangan                                        │   │
│  │  05. Array dan Matriks                                          │   │
│  │  06. Fungsi dan Prosedur                                        │   │
│  │  07. Rekursi                                                    │   │
│  │  08. Algoritma Searching                                        │   │
│  │  09. Algoritma Sorting Dasar                                    │   │
│  │  10. Pengantar Kompleksitas Algoritma                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERSIAPAN SEMESTER BERIKUTNYA:                                        │
│  Di Algoritma dan Struktur Data 2, Anda akan mempelajari:             │
│  • Sorting lanjutan (Quick Sort, Merge Sort, Heap Sort)               │
│  • Struktur data lanjutan (Linked List, Stack, Queue)                 │
│  • Tree dan Graph                                                     │
│  • Hash Table                                                         │
│  • Algoritma Graph (BFS, DFS, Dijkstra)                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "Algoritma yang baik adalah yang efisien, mudah dipahami,            │
│   dan dapat diandalkan."                                               │
│                                                                         │
│                      - Dr. Rudi Hartono, S.Kom., M.T.                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

**Selamat belajar dan semoga sukses!**
