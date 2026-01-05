# Pengantar Analisis Algoritma
**Persona:** Dr. Rudi Hartono, S.Kom., M.Cs.
**Mata Kuliah:** Analisis dan Strategi Algoritma
**SKS:**2
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Fundamental
**Keywords:** algoritma, analisis algoritma, kompleksitas, Big-O, efisiensi, time complexity, space complexity

---

## 1. Apa itu Algoritma?

### 1.1 Definisi Algoritma

Algoritma adalah urutan langkah-langkah yang terdefinisi dengan baik untuk menyelesaikan suatu masalah dalam waktu yang terbatas.

```
DEFINISI ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA = Prosedur komputasi yang menerima INPUT dan                │
│              menghasilkan OUTPUT setelah langkah-langkah tertentu      │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │    INPUT  ───────►  [ALGORITMA]  ───────►  OUTPUT                │ │
│  │                                                                   │ │
│  │    Contoh:                                                        │ │
│  │    [5, 2, 8, 1, 9] ──► [Sorting] ──► [1, 2, 5, 8, 9]             │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  KARAKTERISTIK ALGORITMA:                                              │
│                                                                         │
│  1. DEFINITENESS (Ketegasan)                                           │
│     • Setiap langkah harus jelas dan tidak ambigu                      │
│     • Tidak ada interpretasi ganda                                     │
│                                                                         │
│  2. FINITENESS (Keterbatasan)                                          │
│     • Harus berhenti setelah sejumlah langkah tertentu                │
│     • Tidak boleh infinite loop                                        │
│                                                                         │
│  3. INPUT                                                               │
│     • Menerima nol atau lebih input                                    │
│     • Input dari domain yang terdefinisi                               │
│                                                                         │
│  4. OUTPUT                                                              │
│     • Menghasilkan satu atau lebih output                              │
│     • Output merupakan solusi dari masalah                             │
│                                                                         │
│  5. EFFECTIVENESS (Efektivitas)                                        │
│     • Setiap langkah harus dapat dieksekusi                           │
│     • Menggunakan operasi dasar yang mungkin dilakukan                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Contoh Algoritma Sederhana

```
CONTOH: ALGORITMA MENCARI NILAI MAKSIMUM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH: Temukan nilai terbesar dari array angka                      │
│                                                                         │
│  INPUT:  Array A = [3, 7, 2, 9, 4]                                     │
│  OUTPUT: 9 (nilai maksimum)                                            │
│                                                                         │
│  ALGORITMA (Pseudocode):                                                │
│  ─────────────────────────                                             │
│  function findMax(A):                                                   │
│      max = A[0]                    // Asumsi elemen pertama max        │
│      for i = 1 to length(A) - 1:   // Periksa elemen lainnya          │
│          if A[i] > max:                                                │
│              max = A[i]            // Update max jika ditemukan        │
│      return max                                                         │
│                                                                         │
│  TRACE EKSEKUSI:                                                        │
│  ┌────────┬───────────┬─────────┬───────────────────────┐              │
│  │ Iterasi│   A[i]    │   max   │       Aksi            │              │
│  ├────────┼───────────┼─────────┼───────────────────────┤              │
│  │ Awal   │    -      │    3    │ max = A[0]            │              │
│  │   1    │    7      │    7    │ 7 > 3, update max     │              │
│  │   2    │    2      │    7    │ 2 < 7, tidak update   │              │
│  │   3    │    9      │    9    │ 9 > 7, update max     │              │
│  │   4    │    4      │    9    │ 4 < 9, tidak update   │              │
│  └────────┴───────────┴─────────┴───────────────────────┘              │
│                                                                         │
│  OUTPUT: 9                                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Mengapa Analisis Algoritma?

### 2.1 Pentingnya Analisis

```
MENGAPA PERLU ANALISIS ALGORITMA?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SKENARIO: Sorting 1 juta data                                         │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  Algoritma          │ Waktu Eksekusi                              │ │
│  ├─────────────────────────────────────────────────────────────────┤ │
│  │  Bubble Sort        │ ~2.8 jam                                    │ │
│  │  Insertion Sort     │ ~2.8 jam                                    │ │
│  │  Merge Sort         │ ~0.6 detik                                  │ │
│  │  Quick Sort         │ ~0.4 detik                                  │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  PERBEDAAN: 25.000x lebih cepat!                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN ANALISIS ALGORITMA:                                            │
│                                                                         │
│  1. PREDIKSI PERFORMA                                                  │
│     • Apakah algoritma cukup cepat untuk ukuran data tertentu?        │
│     • Bagaimana skalabilitas algoritma?                                │
│                                                                         │
│  2. PEMILIHAN ALGORITMA                                                │
│     • Memilih algoritma terbaik untuk masalah tertentu                │
│     • Trade-off antara waktu dan memori                                │
│                                                                         │
│  3. OPTIMASI                                                            │
│     • Mengidentifikasi bottleneck                                      │
│     • Mengurangi kompleksitas                                          │
│                                                                         │
│  4. PERBANDINGAN PLATFORM-INDEPENDENT                                  │
│     • Membandingkan algoritma tanpa menjalankannya                    │
│     • Tidak bergantung pada hardware                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Jenis Analisis

```
JENIS ANALISIS ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. TIME COMPLEXITY (Kompleksitas Waktu)                               │
│  ────────────────────────────────────────                              │
│  • Berapa banyak operasi/langkah yang dibutuhkan?                     │
│  • Bergantung pada ukuran input (n)                                    │
│  • Diukur dalam jumlah operasi, bukan detik                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. SPACE COMPLEXITY (Kompleksitas Ruang)                              │
│  ───────────────────────────────────────────                           │
│  • Berapa banyak memori yang dibutuhkan?                              │
│  • Termasuk input, output, dan variabel bantu                         │
│  • Trade-off dengan time complexity                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. KASUS ANALISIS                                                     │
│  ────────────────                                                      │
│                                                                         │
│  • BEST CASE (Ω - Omega)                                               │
│    Kasus terbaik, input paling menguntungkan                           │
│    Contoh: Mencari elemen yang ada di posisi pertama                  │
│                                                                         │
│  • AVERAGE CASE (Θ - Theta)                                            │
│    Kasus rata-rata, input tipikal                                      │
│    Paling realistis, tapi sulit dihitung                               │
│                                                                         │
│  • WORST CASE (O - Big-O)                                              │
│    Kasus terburuk, input paling merugikan                              │
│    Paling sering digunakan (lebih aman)                                │
│    Contoh: Mencari elemen yang tidak ada                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Notasi Asimptotik

### 3.1 Big-O Notation

```
BIG-O NOTATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Big-O menggambarkan BATAS ATAS (upper bound) pertumbuhan fungsi       │
│  Fokus pada WORST CASE                                                 │
│                                                                         │
│  DEFINISI FORMAL:                                                       │
│  f(n) = O(g(n)) jika ada konstanta c > 0 dan n₀ ≥ 0                   │
│  sehingga f(n) ≤ c × g(n) untuk semua n ≥ n₀                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  URUTAN KOMPLEKSITAS (dari tercepat ke terlambat):                     │
│                                                                         │
│  O(1)        < Constant    < Tercepat                                  │
│  O(log n)    < Logarithmic                                             │
│  O(n)        < Linear                                                  │
│  O(n log n)  < Linearithmic                                            │
│  O(n²)       < Quadratic                                               │
│  O(n³)       < Cubic                                                   │
│  O(2ⁿ)       < Exponential                                             │
│  O(n!)       < Factorial   < Terlambat                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUALISASI PERTUMBUHAN:                                              │
│                                                                         │
│  Operasi                                                                │
│     │                                                    ╱ O(n!)       │
│     │                                                 ╱╱               │
│     │                                              ╱╱  O(2ⁿ)          │
│     │                                          ╱╱╱                     │
│     │                                     ╱╱╱    O(n²)                 │
│     │                               ╱╱╱╱                               │
│     │                         ╱╱╱╱       O(n log n)                    │
│     │                   ╱╱╱╱╱                                          │
│     │            ╱╱╱╱╱╱          O(n)                                  │
│     │     ╱╱╱╱╱╱╱                                                      │
│     │__──────────────────────── O(log n)                               │
│     │━━━━━━━━━━━━━━━━━━━━━━━━━ O(1)                                    │
│     └────────────────────────────────────────────── n (ukuran input)   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Contoh Kompleksitas Umum

```
CONTOH KOMPLEKSITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  O(1) - CONSTANT                                                        │
│  ────────────────                                                       │
│  • Akses array: arr[5]                                                 │
│  • Operasi aritmatika: a + b                                           │
│  • Push/pop stack                                                       │
│                                                                         │
│  function getFirst(arr):                                                │
│      return arr[0]        // Selalu 1 operasi, tidak peduli size       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  O(log n) - LOGARITHMIC                                                │
│  ───────────────────────                                               │
│  • Binary search                                                        │
│  • Operasi pada BST (balanced)                                         │
│  • Algoritma divide & conquer                                          │
│                                                                         │
│  function binarySearch(arr, target):                                    │
│      left = 0, right = len(arr) - 1                                    │
│      while left <= right:                                               │
│          mid = (left + right) / 2                                      │
│          if arr[mid] == target: return mid                             │
│          elif arr[mid] < target: left = mid + 1                        │
│          else: right = mid - 1                                         │
│      return -1                                                          │
│                                                                         │
│  Setiap iterasi, ukuran pencarian berkurang setengah                   │
│  n → n/2 → n/4 → n/8 → ... → 1                                         │
│  Jumlah iterasi = log₂(n)                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  O(n) - LINEAR                                                          │
│  ──────────────                                                        │
│  • Linear search                                                        │
│  • Traversal array/list                                                 │
│  • Menghitung sum array                                                 │
│                                                                         │
│  function sum(arr):                                                     │
│      total = 0                                                          │
│      for x in arr:         // n iterasi                                │
│          total += x                                                     │
│      return total                                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  O(n log n) - LINEARITHMIC                                             │
│  ──────────────────────────                                            │
│  • Merge sort                                                           │
│  • Quick sort (average)                                                │
│  • Heap sort                                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  O(n²) - QUADRATIC                                                      │
│  ─────────────────                                                     │
│  • Bubble sort                                                          │
│  • Insertion sort                                                       │
│  • Nested loops                                                         │
│                                                                         │
│  function hasDuplicate(arr):                                            │
│      for i in range(n):                                                │
│          for j in range(i+1, n):    // Nested loop                     │
│              if arr[i] == arr[j]:                                      │
│                  return true                                           │
│      return false                                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  O(2ⁿ) - EXPONENTIAL                                                   │
│  ────────────────────                                                  │
│  • Fibonacci (recursive naive)                                         │
│  • Subset generation                                                    │
│  • Tower of Hanoi                                                      │
│                                                                         │
│  function fib(n):                                                       │
│      if n <= 1: return n                                               │
│      return fib(n-1) + fib(n-2)    // Eksponensial!                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Perbandingan Waktu Eksekusi

```
PERBANDINGAN WAKTU EKSEKUSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Asumsi: 1 operasi = 1 nanosecond (10⁻⁹ detik)                         │
│                                                                         │
│  ┌──────────┬──────────┬──────────┬──────────┬───────────┬───────────┐ │
│  │ n        │ O(log n) │ O(n)     │ O(n log n)│ O(n²)    │ O(2ⁿ)     │ │
│  ├──────────┼──────────┼──────────┼──────────┼───────────┼───────────┤ │
│  │ 10       │ 3 ns     │ 10 ns    │ 33 ns    │ 100 ns   │ 1 μs      │ │
│  │ 100      │ 7 ns     │ 100 ns   │ 664 ns   │ 10 μs    │ 10¹⁶ thn  │ │
│  │ 1,000    │ 10 ns    │ 1 μs     │ 10 μs    │ 1 ms     │ ∞         │ │
│  │ 10,000   │ 13 ns    │ 10 μs    │ 132 μs   │ 100 ms   │ ∞         │ │
│  │ 100,000  │ 17 ns    │ 100 μs   │ 1.7 ms   │ 10 det   │ ∞         │ │
│  │ 1,000,000│ 20 ns    │ 1 ms     │ 20 ms    │ 16.7 mnt │ ∞         │ │
│  └──────────┴──────────┴──────────┴──────────┴───────────┴───────────┘ │
│                                                                         │
│  KESIMPULAN:                                                            │
│  • O(1), O(log n), O(n) → Efisien untuk data besar                    │
│  • O(n log n) → Masih praktis sampai jutaan data                       │
│  • O(n²) → Hanya praktis untuk n < 10.000                              │
│  • O(2ⁿ) → Hanya praktis untuk n < 30                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Menghitung Kompleksitas

### 4.1 Aturan Dasar

```
ATURAN MENGHITUNG KOMPLEKSITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ATURAN 1: KONSTANTA DIHILANGKAN                                       │
│  ────────────────────────────────                                      │
│  O(5n) = O(n)                                                          │
│  O(100) = O(1)                                                          │
│  O(2n² + 3n) = O(n²)                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ATURAN 2: AMBIL TERM DOMINAN                                          │
│  ────────────────────────────────                                      │
│  O(n² + n) = O(n²)              // n² mendominasi n                   │
│  O(n³ + n² + n) = O(n³)         // n³ mendominasi                     │
│  O(2ⁿ + n³) = O(2ⁿ)             // 2ⁿ mendominasi                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ATURAN 3: SEQUENTIAL = PENJUMLAHAN                                    │
│  ────────────────────────────────────                                   │
│  O(A) + O(B) = O(A + B)                                                │
│                                                                         │
│  for i in range(n):     // O(n)                                        │
│      ...                                                                │
│  for j in range(m):     // O(m)                                        │
│      ...                                                                │
│  Total: O(n + m)                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ATURAN 4: NESTED LOOPS = PERKALIAN                                    │
│  ──────────────────────────────────────                                 │
│  O(A) × O(B) = O(A × B)                                               │
│                                                                         │
│  for i in range(n):         // O(n)                                    │
│      for j in range(m):     // O(m)                                    │
│          ...                                                            │
│  Total: O(n × m)                                                       │
│                                                                         │
│  for i in range(n):         // O(n)                                    │
│      for j in range(n):     // O(n)                                    │
│          ...                                                            │
│  Total: O(n²)                                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Analisis

```python
# CONTOH ANALISIS KOMPLEKSITAS

# Contoh 1: O(n)
def sumArray(arr):
    total = 0                    # O(1)
    for x in arr:                # O(n)
        total += x               # O(1)
    return total                 # O(1)
# Total: O(1) + O(n) × O(1) + O(1) = O(n)


# Contoh 2: O(n²)
def bubbleSort(arr):
    n = len(arr)                         # O(1)
    for i in range(n):                   # O(n)
        for j in range(n - i - 1):       # O(n)
            if arr[j] > arr[j + 1]:      # O(1)
                arr[j], arr[j+1] = arr[j+1], arr[j]  # O(1)
    return arr
# Total: O(n) × O(n) = O(n²)


# Contoh 3: O(log n)
def binarySearch(arr, target):
    left, right = 0, len(arr) - 1        # O(1)
    while left <= right:                  # O(log n) iterasi
        mid = (left + right) // 2        # O(1)
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
# Total: O(log n)


# Contoh 4: O(n log n)
def mergeSort(arr):
    if len(arr) <= 1:
        return arr
    
    mid = len(arr) // 2
    left = mergeSort(arr[:mid])     # T(n/2)
    right = mergeSort(arr[mid:])    # T(n/2)
    
    return merge(left, right)       # O(n)
# Recurrence: T(n) = 2T(n/2) + O(n)
# Solution: O(n log n)


# Contoh 5: O(2ⁿ)
def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
# Tree dengan 2 cabang di setiap node, depth = n
# Total nodes ≈ 2ⁿ
```

### 4.3 Menghitung Loop Tidak Standar

```
LOOP TIDAK STANDAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LOOP DENGAN INCREMENT BERBEDA:                                        │
│  ──────────────────────────────                                        │
│                                                                         │
│  for i = 0 to n by 2:       // O(n/2) = O(n)                          │
│      ...                                                                │
│                                                                         │
│  for i = 1; i < n; i *= 2:  // O(log n)                               │
│      ...                    // i: 1, 2, 4, 8, 16, ... sampai n        │
│                                                                         │
│  for i = n; i > 0; i /= 2:  // O(log n)                               │
│      ...                    // i: n, n/2, n/4, ... sampai 1           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NESTED LOOP DENGAN DEPENDENCY:                                        │
│  ─────────────────────────────                                         │
│                                                                         │
│  for i = 0 to n:                                                       │
│      for j = 0 to i:        // j bergantung pada i                    │
│          ...                                                            │
│                                                                         │
│  Total iterasi: 0 + 1 + 2 + ... + (n-1) = n(n-1)/2 = O(n²)            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH LEBIH KOMPLEKS:                                                │
│                                                                         │
│  for i = 1 to n:                // O(n)                                │
│      for j = 1 to n; j *= 2:    // O(log n)                           │
│          for k = 0 to j:        // O(j) = O(n) worst case             │
│              ...                                                        │
│                                                                         │
│  Total: O(n × log n × n) = O(n² log n)                                │
│  (Analisis lebih detail: Σ(j) untuk j = 1,2,4,...,n = O(n))           │
│  Sebenarnya: O(n × n) = O(n²)                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Space Complexity

### 5.1 Konsep Space Complexity

```
SPACE COMPLEXITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Space Complexity = Jumlah memori yang digunakan algoritma             │
│                                                                         │
│  KOMPONEN SPACE:                                                        │
│  ────────────────                                                      │
│  1. Input space: Memori untuk menyimpan input                          │
│  2. Auxiliary space: Memori tambahan selain input                      │
│  3. Output space: Memori untuk menyimpan output                        │
│                                                                         │
│  Biasanya fokus pada AUXILIARY SPACE                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│  O(1) - Constant Space                                                 │
│  ─────────────────────                                                 │
│  def findSum(arr):                                                      │
│      total = 0          # Hanya 1 variabel                             │
│      for x in arr:      # Tidak buat array baru                        │
│          total += x                                                     │
│      return total       # Space: O(1)                                  │
│                                                                         │
│  O(n) - Linear Space                                                   │
│  ──────────────────                                                    │
│  def duplicate(arr):                                                    │
│      result = []        # Array baru ukuran n                          │
│      for x in arr:                                                      │
│          result.append(x)                                              │
│      return result      # Space: O(n)                                  │
│                                                                         │
│  O(n) - Recursive Call Stack                                           │
│  ─────────────────────────────                                         │
│  def factorial(n):                                                      │
│      if n <= 1:                                                        │
│          return 1                                                       │
│      return n * factorial(n-1)                                         │
│  # Call stack depth = n, Space: O(n)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Trade-off Time vs Space

```
TIME-SPACE TRADE-OFF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Seringkali bisa TUKAR waktu dengan memori (atau sebaliknya)           │
│                                                                         │
│  CONTOH: Cek apakah array punya duplikat                               │
│  ────────────────────────────────────────                              │
│                                                                         │
│  METODE 1: Brute Force                                                 │
│  def hasDuplicate(arr):                                                │
│      for i in range(len(arr)):                                         │
│          for j in range(i+1, len(arr)):                                │
│              if arr[i] == arr[j]:                                      │
│                  return True                                           │
│      return False                                                       │
│                                                                         │
│  Time: O(n²)                                                           │
│  Space: O(1)                                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  METODE 2: Dengan HashSet                                              │
│  def hasDuplicate(arr):                                                │
│      seen = set()                                                       │
│      for x in arr:                                                      │
│          if x in seen:                                                 │
│              return True                                               │
│          seen.add(x)                                                    │
│      return False                                                       │
│                                                                         │
│  Time: O(n)                                                            │
│  Space: O(n)                                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  METODE 3: Sort dulu                                                   │
│  def hasDuplicate(arr):                                                │
│      arr.sort()                       # O(n log n)                     │
│      for i in range(len(arr) - 1):    # O(n)                          │
│          if arr[i] == arr[i+1]:                                        │
│              return True                                               │
│      return False                                                       │
│                                                                         │
│  Time: O(n log n)                                                      │
│  Space: O(1) atau O(n) tergantung algoritma sort                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ┌─────────────┬────────────┬───────────┐                              │
│  │ Metode      │ Time       │ Space     │                              │
│  ├─────────────┼────────────┼───────────┤                              │
│  │ Brute Force │ O(n²)      │ O(1)      │                              │
│  │ HashSet     │ O(n)       │ O(n)      │                              │
│  │ Sorting     │ O(n log n) │ O(1)/O(n) │                              │
│  └─────────────┴────────────┴───────────┘                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Notasi Lainnya

### 6.1 Big-Omega (Ω) dan Big-Theta (Θ)

```
NOTASI ASIMPTOTIK LAINNYA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BIG-O (O) - Upper Bound                                               │
│  ──────────────────────────                                            │
│  • Batas ATAS pertumbuhan                                              │
│  • f(n) = O(g(n)) : f(n) ≤ c × g(n) untuk n besar                     │
│  • "Paling lambat sebesar..."                                          │
│  • Fokus: Worst case                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BIG-OMEGA (Ω) - Lower Bound                                           │
│  ────────────────────────────                                          │
│  • Batas BAWAH pertumbuhan                                             │
│  • f(n) = Ω(g(n)) : f(n) ≥ c × g(n) untuk n besar                     │
│  • "Paling cepat sebesar..."                                           │
│  • Fokus: Best case                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BIG-THETA (Θ) - Tight Bound                                           │
│  ─────────────────────────────                                         │
│  • Batas KETAT (atas dan bawah sama)                                   │
│  • f(n) = Θ(g(n)) : c₁×g(n) ≤ f(n) ≤ c₂×g(n)                         │
│  • "Tepat sebesar..."                                                  │
│  • Fokus: Average case                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│        │                                                                │
│  f(n)  │           ╱ O(n²) - Upper bound                               │
│        │        ╱ ╱                                                     │
│        │      ╱ ╱  ═══ Θ(n²) - Tight bound                             │
│        │    ╱ ╱ ═══                                                     │
│        │  ╱ ╱═══       Ω(n²) - Lower bound                             │
│        │╱═══                                                            │
│        │═══                                                             │
│        └─────────────────────────────────── n                          │
│                                                                         │
│  CONTOH:                                                                │
│  Linear Search:                                                         │
│  • Best case: O(1) - elemen di awal                                   │
│  • Worst case: O(n) - elemen di akhir atau tidak ada                  │
│  • Average case: Θ(n/2) = Θ(n)                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Latihan

### Latihan 1: Tentukan Kompleksitas

Tentukan time complexity dari kode berikut:

```python
# a)
for i in range(n):
    for j in range(100):
        print(i, j)

# b)
for i in range(n):
    for j in range(i, n):
        print(i, j)

# c)
i = n
while i > 0:
    print(i)
    i = i // 2

# d)
for i in range(n):
    j = 1
    while j < n:
        print(i, j)
        j *= 2
```

### Latihan 2: Bandingkan Algoritma

Dua algoritma memiliki kompleksitas:
- Algoritma A: O(n²)
- Algoritma B: O(n log n)

Untuk n = 1000, algoritma mana yang lebih cepat? Berapa faktor perbedaannya?

### Latihan 3: Analisis Kode

Analisis time dan space complexity:

```python
def mystery(n):
    if n <= 1:
        return 1
    return mystery(n-1) + mystery(n-1)
```

---

## 8. Ringkasan

```
RINGKASAN ANALISIS ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA                                                              │
│  • Urutan langkah untuk menyelesaikan masalah                          │
│  • Harus: definite, finite, effective                                  │
│                                                                         │
│  ANALISIS                                                               │
│  • Time Complexity: Jumlah operasi                                     │
│  • Space Complexity: Jumlah memori                                     │
│  • Best/Average/Worst case                                             │
│                                                                         │
│  BIG-O NOTATION                                                         │
│  • O(1)       : Constant - terbaik                                     │
│  • O(log n)   : Logarithmic - sangat baik                              │
│  • O(n)       : Linear - baik                                          │
│  • O(n log n) : Linearithmic - cukup baik                              │
│  • O(n²)      : Quadratic - mulai lambat                               │
│  • O(2ⁿ)      : Exponential - sangat lambat                            │
│                                                                         │
│  ATURAN MENGHITUNG                                                     │
│  • Abaikan konstanta: O(5n) = O(n)                                    │
│  • Ambil term dominan: O(n² + n) = O(n²)                              │
│  • Sequential += : O(A) + O(B)                                         │
│  • Nested loops *= : O(A) × O(B)                                      │
│                                                                         │
│  TRADE-OFF                                                              │
│  • Waktu vs Memori                                                     │
│  • Kadang perlu korbankan salah satu                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Cormen, T.H. et al. "Introduction to Algorithms" (CLRS)
2. Sedgewick, R. & Wayne, K. "Algorithms"
3. Skiena, S. "The Algorithm Design Manual"
4. Kleinberg, J. & Tardos, E. "Algorithm Design"
5. GeeksforGeeks - Analysis of Algorithms
