# Divide and Conquer
**Persona:** Dr. Rudi Hartono, S.Kom., M.Cs.
**Mata Kuliah:** Analisis dan Strategi Algoritma
**SKS:**2
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** divide and conquer, rekursi, merge sort, quick sort, binary search, master theorem, recurrence relation

---

## 1. Konsep Divide and Conquer

### 1.1 Paradigma Divide and Conquer

Divide and Conquer adalah paradigma desain algoritma yang memecah masalah besar menjadi sub-masalah yang lebih kecil, menyelesaikan secara rekursif, lalu menggabungkan hasilnya.

```
PARADIGMA DIVIDE AND CONQUER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                         MASALAH BESAR                                   │
│                              │                                          │
│                      ┌───────┴───────┐                                  │
│                      │    DIVIDE     │                                  │
│                      │ (Bagi masalah)│                                  │
│                      └───────────────┘                                  │
│                              │                                          │
│              ┌───────────────┼───────────────┐                          │
│              ▼               ▼               ▼                          │
│        ┌──────────┐   ┌──────────┐   ┌──────────┐                      │
│        │ Sub-     │   │ Sub-     │   │ Sub-     │                      │
│        │ masalah 1│   │ masalah 2│   │ masalah 3│                      │
│        └────┬─────┘   └────┬─────┘   └────┬─────┘                      │
│             │              │              │                             │
│        ┌────┴────┐   ┌────┴────┐   ┌────┴────┐                         │
│        │ CONQUER │   │ CONQUER │   │ CONQUER │                         │
│        │(Selesai-│   │(Selesai-│   │(Selesai-│                         │
│        │ kan)    │   │ kan)    │   │ kan)    │                         │
│        └────┬────┘   └────┬────┘   └────┬────┘                         │
│             │              │              │                             │
│             ▼              ▼              ▼                             │
│        ┌─────────┐   ┌─────────┐   ┌─────────┐                         │
│        │ Solusi 1│   │ Solusi 2│   │ Solusi 3│                         │
│        └────┬────┘   └────┬────┘   └────┬────┘                         │
│             │              │              │                             │
│             └──────────────┼──────────────┘                             │
│                            ▼                                            │
│                    ┌───────────────┐                                    │
│                    │    COMBINE    │                                    │
│                    │(Gabung solusi)│                                    │
│                    └───────┬───────┘                                    │
│                            ▼                                            │
│                    ┌───────────────┐                                    │
│                    │ SOLUSI AKHIR  │                                    │
│                    └───────────────┘                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Tiga Langkah Utama

```
TIGA LANGKAH DIVIDE AND CONQUER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DIVIDE (Bagi)                                                       │
│  ─────────────────                                                      │
│  • Pecah masalah menjadi sub-masalah yang lebih kecil                  │
│  • Sub-masalah harus SERUPA dengan masalah asli                        │
│  • Biasanya dibagi menjadi 2 bagian (binary division)                  │
│                                                                         │
│  Contoh: Array [5,2,8,1,9] dibagi menjadi [5,2] dan [8,1,9]            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. CONQUER (Taklukkan)                                                │
│  ───────────────────────                                               │
│  • Selesaikan sub-masalah secara REKURSIF                              │
│  • Jika sub-masalah cukup kecil, selesaikan langsung (base case)       │
│                                                                         │
│  Contoh: Urutkan [5,2] → [2,5], urutkan [8,1,9] → [1,8,9]             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. COMBINE (Gabungkan)                                                │
│  ───────────────────────                                               │
│  • Gabungkan solusi sub-masalah menjadi solusi masalah asli            │
│  • Langkah ini bisa simple atau kompleks tergantung algoritma          │
│                                                                         │
│  Contoh: Merge [2,5] dan [1,8,9] → [1,2,5,8,9]                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 Kapan Menggunakan D&C

```
KAPAN MENGGUNAKAN DIVIDE AND CONQUER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COCOK DIGUNAKAN KETIKA:                                               │
│  ─────────────────────────                                             │
│                                                                         │
│  ✓ Masalah dapat dipecah menjadi sub-masalah yang SERUPA               │
│  ✓ Sub-masalah bersifat INDEPENDEN (tidak overlap)                     │
│  ✓ Solusi sub-masalah dapat DIGABUNGKAN dengan efisien                 │
│  ✓ Base case (kasus basis) jelas dan mudah diselesaikan                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH ALGORITMA D&C:                                                 │
│  ──────────────────────                                                │
│                                                                         │
│  • Merge Sort          → Sorting                                       │
│  • Quick Sort          → Sorting                                       │
│  • Binary Search       → Searching                                     │
│  • Strassen's Matrix   → Perkalian Matrix                             │
│  • Closest Pair        → Geometri Komputasi                           │
│  • Karatsuba           → Perkalian Bilangan Besar                     │
│  • FFT                 → Fast Fourier Transform                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEUNTUNGAN D&C:                                                       │
│  ─────────────────                                                     │
│  ✓ Mengurangi kompleksitas dengan memecah masalah                      │
│  ✓ Mudah diparalelkan (sub-masalah independen)                         │
│  ✓ Menggunakan cache memory dengan baik                                │
│                                                                         │
│  KERUGIAN D&C:                                                         │
│  ─────────────────                                                     │
│  ✗ Overhead rekursi (call stack)                                       │
│  ✗ Tidak cocok jika sub-masalah overlapping                           │
│  ✗ Implementasi bisa lebih kompleks                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Binary Search

### 2.1 Konsep Binary Search

```
BINARY SEARCH - PENCARIAN BINER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH: Cari posisi nilai X dalam array yang SUDAH TERURUT          │
│                                                                         │
│  STRATEGI D&C:                                                         │
│  1. DIVIDE: Bagi array menjadi 2 bagian di tengah                      │
│  2. CONQUER: Cari di bagian kiri ATAU kanan                           │
│  3. COMBINE: Tidak perlu (langsung ketemu atau tidak)                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Cari nilai 7 dalam array [1, 3, 5, 7, 9, 11, 13]              │
│                                                                         │
│  Iterasi 1:                                                             │
│  [1, 3, 5, 7, 9, 11, 13]                                               │
│            ↑                                                            │
│           mid = 7                                                       │
│  7 == 7? → DITEMUKAN di index 3!                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Cari nilai 9                                                   │
│                                                                         │
│  Iterasi 1:                                                             │
│  [1, 3, 5, 7, 9, 11, 13]                                               │
│            ↑                                                            │
│           mid = 7                                                       │
│  9 > 7? → Cari di KANAN                                                │
│                                                                         │
│  Iterasi 2:                                                             │
│            [9, 11, 13]                                                  │
│                ↑                                                        │
│               mid = 11                                                  │
│  9 < 11? → Cari di KIRI                                                │
│                                                                         │
│  Iterasi 3:                                                             │
│            [9]                                                          │
│             ↑                                                           │
│            mid = 9                                                      │
│  9 == 9? → DITEMUKAN!                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Implementasi Binary Search

```python
# BINARY SEARCH - Versi Rekursif

def binary_search_recursive(arr, target, left, right):
    """
    Cari target dalam arr[left..right]
    Return index jika ditemukan, -1 jika tidak
    """
    # Base case: tidak ditemukan
    if left > right:
        return -1
    
    # DIVIDE: Tentukan titik tengah
    mid = (left + right) // 2
    
    # CONQUER
    if arr[mid] == target:
        return mid                              # Ditemukan!
    elif arr[mid] > target:
        return binary_search_recursive(arr, target, left, mid - 1)   # Cari kiri
    else:
        return binary_search_recursive(arr, target, mid + 1, right)  # Cari kanan


# BINARY SEARCH - Versi Iteratif (Lebih efisien)

def binary_search_iterative(arr, target):
    """
    Versi iteratif, tanpa overhead rekursi
    """
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = (left + right) // 2
        
        if arr[mid] == target:
            return mid
        elif arr[mid] > target:
            right = mid - 1      # Cari di kiri
        else:
            left = mid + 1       # Cari di kanan
    
    return -1  # Tidak ditemukan


# Contoh penggunaan
arr = [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]
print(binary_search_iterative(arr, 7))   # Output: 3
print(binary_search_iterative(arr, 8))   # Output: -1
```

### 2.3 Analisis Binary Search

```
ANALISIS BINARY SEARCH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RECURRENCE RELATION:                                                  │
│  ─────────────────────                                                 │
│  T(n) = T(n/2) + O(1)                                                  │
│                                                                         │
│  • T(n/2): Rekursi ke setengah array                                   │
│  • O(1): Perbandingan di tengah                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SOLUSI:                                                                │
│  ─────────                                                             │
│  T(n) = T(n/2) + 1                                                     │
│       = T(n/4) + 1 + 1                                                 │
│       = T(n/8) + 1 + 1 + 1                                             │
│       = ...                                                             │
│       = T(1) + log₂(n)                                                 │
│       = O(log n)                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPLEKSITAS:                                                         │
│  ┌──────────────┬───────────┬──────────────────────────────┐           │
│  │ Kasus        │ Waktu     │ Penjelasan                   │           │
│  ├──────────────┼───────────┼──────────────────────────────┤           │
│  │ Best Case    │ O(1)      │ Target ada di tengah         │           │
│  │ Worst Case   │ O(log n)  │ Target di ujung/tidak ada    │           │
│  │ Average Case │ O(log n)  │                              │           │
│  └──────────────┴───────────┴──────────────────────────────┘           │
│                                                                         │
│  Space Complexity: O(log n) rekursif, O(1) iteratif                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PERBANDINGAN DENGAN LINEAR SEARCH:                                    │
│  ┌───────────────┬──────────────┬───────────────┐                      │
│  │ n             │ Linear O(n)  │ Binary O(log n)│                     │
│  ├───────────────┼──────────────┼───────────────┤                      │
│  │ 1,000         │ 1,000        │ 10            │                      │
│  │ 1,000,000     │ 1,000,000    │ 20            │                      │
│  │ 1,000,000,000 │ 1 milyar     │ 30            │                      │
│  └───────────────┴──────────────┴───────────────┘                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Merge Sort

### 3.1 Konsep Merge Sort

```
MERGE SORT - PENGURUTAN DENGAN PENGGABUNGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRATEGI:                                                              │
│  1. DIVIDE: Bagi array menjadi 2 bagian sama besar                     │
│  2. CONQUER: Urutkan masing-masing bagian secara rekursif              │
│  3. COMBINE: Gabungkan (merge) dua bagian terurut                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│                    [38, 27, 43, 3, 9, 82, 10]                          │
│                              │                                          │
│              ┌───────────────┴───────────────┐                          │
│              ▼                               ▼                          │
│        [38, 27, 43, 3]              [9, 82, 10]                        │
│              │                               │                          │
│        ┌─────┴─────┐                   ┌─────┴─────┐                    │
│        ▼           ▼                   ▼           ▼                    │
│    [38, 27]    [43, 3]             [9, 82]      [10]                   │
│        │           │                   │           │                    │
│    ┌───┴───┐   ┌───┴───┐         ┌───┴───┐       │                    │
│    ▼       ▼   ▼       ▼         ▼       ▼       │                    │
│   [38]   [27] [43]    [3]       [9]    [82]    [10]                   │
│    │       │   │       │         │       │       │                    │
│    └───┬───┘   └───┬───┘         └───┬───┘       │                    │
│        ▼           ▼                 ▼           │                    │
│    [27, 38]    [3, 43]           [9, 82]        │                    │
│        │           │                 │           │                    │
│        └─────┬─────┘                 └─────┬─────┘                    │
│              ▼                             ▼                          │
│      [3, 27, 38, 43]               [9, 10, 82]                        │
│              │                             │                          │
│              └──────────────┬──────────────┘                          │
│                             ▼                                          │
│               [3, 9, 10, 27, 38, 43, 82]                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Implementasi Merge Sort

```python
# MERGE SORT - Implementasi

def merge_sort(arr):
    """
    Urutkan array menggunakan merge sort
    """
    # Base case: array dengan 0 atau 1 elemen sudah terurut
    if len(arr) <= 1:
        return arr
    
    # DIVIDE: Bagi array menjadi dua bagian
    mid = len(arr) // 2
    left_half = arr[:mid]
    right_half = arr[mid:]
    
    # CONQUER: Urutkan masing-masing bagian secara rekursif
    left_sorted = merge_sort(left_half)
    right_sorted = merge_sort(right_half)
    
    # COMBINE: Gabungkan dua bagian terurut
    return merge(left_sorted, right_sorted)


def merge(left, right):
    """
    Gabungkan dua array terurut menjadi satu array terurut
    """
    result = []
    i = j = 0
    
    # Bandingkan elemen dari kedua array
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    
    # Tambahkan sisa elemen
    result.extend(left[i:])
    result.extend(right[j:])
    
    return result


# Contoh penggunaan
arr = [38, 27, 43, 3, 9, 82, 10]
sorted_arr = merge_sort(arr)
print(sorted_arr)  # [3, 9, 10, 27, 38, 43, 82]
```

### 3.3 Proses Merge Detail

```
PROSES MERGE (PENGGABUNGAN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Merge [3, 27, 38, 43] dan [9, 10, 82]                                 │
│                                                                         │
│  Left:  [3, 27, 38, 43]     Right: [9, 10, 82]                         │
│          ↑ i=0                      ↑ j=0                              │
│                                                                         │
│  Step 1: 3 < 9 → ambil 3                                               │
│  Result: [3]                                                            │
│          i=1                        j=0                                 │
│                                                                         │
│  Step 2: 27 > 9 → ambil 9                                              │
│  Result: [3, 9]                                                         │
│          i=1                        j=1                                 │
│                                                                         │
│  Step 3: 27 > 10 → ambil 10                                            │
│  Result: [3, 9, 10]                                                     │
│          i=1                        j=2                                 │
│                                                                         │
│  Step 4: 27 < 82 → ambil 27                                            │
│  Result: [3, 9, 10, 27]                                                │
│          i=2                        j=2                                 │
│                                                                         │
│  Step 5: 38 < 82 → ambil 38                                            │
│  Result: [3, 9, 10, 27, 38]                                            │
│          i=3                        j=2                                 │
│                                                                         │
│  Step 6: 43 < 82 → ambil 43                                            │
│  Result: [3, 9, 10, 27, 38, 43]                                        │
│          i=4 (habis)                j=2                                 │
│                                                                         │
│  Step 7: Left habis → ambil sisa Right [82]                            │
│  Result: [3, 9, 10, 27, 38, 43, 82]                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.4 Analisis Merge Sort

```
ANALISIS MERGE SORT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RECURRENCE RELATION:                                                  │
│  ─────────────────────                                                 │
│  T(n) = 2T(n/2) + O(n)                                                 │
│                                                                         │
│  • 2T(n/2): Dua rekursi untuk setengah array                          │
│  • O(n): Waktu merge (linear)                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALISIS DENGAN RECURSION TREE:                                       │
│                                                                         │
│  Level 0:        [  n  ]           → n operasi                         │
│                  /      \                                               │
│  Level 1:    [n/2]    [n/2]        → n operasi (2 × n/2)               │
│              / \        / \                                             │
│  Level 2: [n/4][n/4][n/4][n/4]     → n operasi (4 × n/4)               │
│           ...                                                           │
│  Level log n: [1][1]...[1]         → n operasi (n × 1)                 │
│                                                                         │
│  Total levels: log₂(n)                                                 │
│  Operasi per level: n                                                   │
│  Total: n × log n = O(n log n)                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPLEKSITAS:                                                         │
│  ┌──────────────┬───────────┬──────────────────────────────┐           │
│  │ Kasus        │ Waktu     │ Penjelasan                   │           │
│  ├──────────────┼───────────┼──────────────────────────────┤           │
│  │ Best Case    │ O(n log n)│ Selalu dibagi 2, merge O(n) │           │
│  │ Worst Case   │ O(n log n)│ Sama dengan best case       │           │
│  │ Average Case │ O(n log n)│ Consistent performance      │           │
│  └──────────────┴───────────┴──────────────────────────────┘           │
│                                                                         │
│  Space Complexity: O(n) untuk array temporary                          │
│                                                                         │
│  KEUNGGULAN:                                                           │
│  • Stabil (elemen sama tetap urut)                                     │
│  • Konsisten O(n log n) untuk semua kasus                              │
│  • Cocok untuk linked list dan external sorting                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Quick Sort

### 4.1 Konsep Quick Sort

```
QUICK SORT - PENGURUTAN CEPAT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRATEGI:                                                              │
│  1. DIVIDE: Pilih PIVOT, partisi array menjadi:                        │
│     - Elemen < pivot (kiri)                                            │
│     - Elemen > pivot (kanan)                                           │
│  2. CONQUER: Urutkan bagian kiri dan kanan secara rekursif             │
│  3. COMBINE: Tidak perlu (sudah terurut setelah partisi)               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PARTITIONING:                                                          │
│                                                                         │
│  Array: [8, 3, 7, 1, 5, 9, 2]                                          │
│  Pivot: 5 (misalnya ambil elemen terakhir)                             │
│                                                                         │
│  Hasil partisi:                                                         │
│  [3, 1, 2] [5] [8, 7, 9]                                               │
│    < 5        = 5     > 5                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│           [8, 3, 7, 1, 5, 9, 2]  pivot = 2                             │
│                    │                                                    │
│  ┌─────────────────┼─────────────────┐                                  │
│  ▼                 ▼                 ▼                                  │
│  [1]              [2]         [8, 3, 7, 5, 9]  pivot = 9               │
│   │                │                 │                                  │
│   │                │  ┌──────────────┼──────────────┐                   │
│   │                │  ▼              ▼              ▼                   │
│   │                │ [8, 3, 7, 5]   [9]           [ ]                  │
│   │                │     │                                              │
│   │                │  (lanjut rekursi...)                              │
│   │                │                                                    │
│   └────────────────┴─────────► [1, 2, 3, 5, 7, 8, 9]                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Implementasi Quick Sort

```python
# QUICK SORT - Implementasi dengan Lomuto Partition

def quick_sort(arr, low, high):
    """
    Urutkan arr[low..high] menggunakan quick sort
    """
    if low < high:
        # DIVIDE: Partisi dan dapatkan posisi pivot
        pivot_index = partition(arr, low, high)
        
        # CONQUER: Urutkan bagian kiri dan kanan
        quick_sort(arr, low, pivot_index - 1)   # Kiri dari pivot
        quick_sort(arr, pivot_index + 1, high)  # Kanan dari pivot
    
    return arr


def partition(arr, low, high):
    """
    Lomuto Partition Scheme
    Pilih elemen terakhir sebagai pivot
    Return: posisi akhir pivot
    """
    pivot = arr[high]  # Pivot = elemen terakhir
    i = low - 1        # Index elemen terakhir yang < pivot
    
    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]  # Swap
    
    # Taruh pivot di posisi yang benar
    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    
    return i + 1  # Return posisi pivot


# QUICK SORT dengan Hoare Partition (lebih efisien)

def partition_hoare(arr, low, high):
    """
    Hoare Partition Scheme - lebih sedikit swap
    """
    pivot = arr[low]  # Pivot = elemen pertama
    i = low - 1
    j = high + 1
    
    while True:
        # Cari elemen >= pivot dari kiri
        i += 1
        while arr[i] < pivot:
            i += 1
        
        # Cari elemen <= pivot dari kanan
        j -= 1
        while arr[j] > pivot:
            j -= 1
        
        if i >= j:
            return j
        
        arr[i], arr[j] = arr[j], arr[i]


# Contoh penggunaan
arr = [8, 3, 7, 1, 5, 9, 2]
quick_sort(arr, 0, len(arr) - 1)
print(arr)  # [1, 2, 3, 5, 7, 8, 9]
```

### 4.3 Proses Partition Detail

```
PROSES PARTITION (LOMUTO SCHEME)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Array: [8, 3, 7, 1, 5, 9, 2]                                          │
│  Pivot = arr[high] = 2                                                 │
│  i = -1 (index elemen terakhir yang <= pivot)                          │
│                                                                         │
│  j=0: arr[0]=8, 8 > 2? Ya, skip                                        │
│       [8, 3, 7, 1, 5, 9, 2]                                            │
│        j                                                                │
│                                                                         │
│  j=1: arr[1]=3, 3 > 2? Ya, skip                                        │
│       [8, 3, 7, 1, 5, 9, 2]                                            │
│           j                                                             │
│                                                                         │
│  j=2: arr[2]=7, 7 > 2? Ya, skip                                        │
│       [8, 3, 7, 1, 5, 9, 2]                                            │
│              j                                                          │
│                                                                         │
│  j=3: arr[3]=1, 1 <= 2? Ya, i++, swap arr[i] dan arr[j]               │
│       i=0, swap arr[0] dan arr[3]                                      │
│       [1, 3, 7, 8, 5, 9, 2]                                            │
│        i        j                                                       │
│                                                                         │
│  j=4: arr[4]=5, 5 > 2? Ya, skip                                        │
│  j=5: arr[5]=9, 9 > 2? Ya, skip                                        │
│                                                                         │
│  Loop selesai. Swap arr[i+1] dengan pivot                              │
│       swap arr[1] dengan arr[6]                                        │
│       [1, 2, 7, 8, 5, 9, 3]                                            │
│           ↑                                                             │
│          pivot di posisi 1                                              │
│                                                                         │
│  Return pivot_index = 1                                                 │
│                                                                         │
│  Hasil: [1] [2] [7, 8, 5, 9, 3]                                        │
│         <=2     >2                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.4 Analisis Quick Sort

```
ANALISIS QUICK SORT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RECURRENCE RELATION (tergantung pivot):                               │
│  ───────────────────────────────────────                               │
│                                                                         │
│  Best Case:      T(n) = 2T(n/2) + O(n)  → O(n log n)                  │
│  Worst Case:     T(n) = T(n-1) + O(n)   → O(n²)                       │
│  Average Case:   T(n) ≈ O(n log n)                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BEST CASE (Pivot selalu di tengah):                                   │
│                                                                         │
│         [        n        ]    → n operasi                             │
│              /        \                                                 │
│        [  n/2  ]    [  n/2  ]  → n operasi                             │
│         /    \        /    \                                            │
│      [n/4][n/4][n/4][n/4]      → n operasi                             │
│                                                                         │
│  Depth = log n, operasi per level = n                                  │
│  Total = O(n log n)                                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WORST CASE (Array sudah terurut, pivot di ujung):                     │
│                                                                         │
│  [1, 2, 3, 4, 5]  pivot = 5                                            │
│  [1, 2, 3, 4] [5] [ ]                                                  │
│  [1, 2, 3] [4] [ ] ...                                                 │
│                                                                         │
│  Depth = n, operasi = n + (n-1) + (n-2) + ... + 1 = O(n²)             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPLEKSITAS:                                                         │
│  ┌──────────────┬───────────┬──────────────────────────────┐           │
│  │ Kasus        │ Waktu     │ Kondisi                      │           │
│  ├──────────────┼───────────┼──────────────────────────────┤           │
│  │ Best Case    │ O(n log n)│ Pivot selalu di median       │           │
│  │ Worst Case   │ O(n²)     │ Pivot selalu ekstrem         │           │
│  │ Average Case │ O(n log n)│ Random pivot                 │           │
│  └──────────────┴───────────┴──────────────────────────────┘           │
│                                                                         │
│  Space Complexity: O(log n) untuk call stack                           │
│                                                                         │
│  OPTIMASI PIVOT:                                                       │
│  • Random pivot                                                        │
│  • Median-of-three (first, middle, last)                              │
│  • Median-of-medians (deterministik O(n log n))                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Master Theorem

### 5.1 Konsep Master Theorem

```
MASTER THEOREM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Untuk recurrence relation berbentuk:                                  │
│                                                                         │
│  T(n) = aT(n/b) + f(n)                                                 │
│                                                                         │
│  Dimana:                                                                │
│  • a ≥ 1 : Jumlah sub-masalah                                         │
│  • b > 1 : Faktor pembagi ukuran masalah                               │
│  • f(n) : Biaya divide + combine                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Bandingkan f(n) dengan n^(log_b(a)):                                  │
│                                                                         │
│  CASE 1: f(n) = O(n^(log_b(a) - ε)) untuk ε > 0                       │
│          → T(n) = Θ(n^(log_b(a)))                                      │
│          → Rekursi mendominasi                                         │
│                                                                         │
│  CASE 2: f(n) = Θ(n^(log_b(a)))                                        │
│          → T(n) = Θ(n^(log_b(a)) × log n)                             │
│          → Seimbang                                                    │
│                                                                         │
│  CASE 3: f(n) = Ω(n^(log_b(a) + ε)) untuk ε > 0                       │
│          dan af(n/b) ≤ cf(n) untuk c < 1                              │
│          → T(n) = Θ(f(n))                                              │
│          → Biaya non-rekursif mendominasi                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Contoh Penerapan Master Theorem

```
CONTOH MASTER THEOREM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: MERGE SORT                                                  │
│  ─────────────────────                                                 │
│  T(n) = 2T(n/2) + n                                                    │
│                                                                         │
│  a = 2, b = 2, f(n) = n                                                │
│  n^(log_b(a)) = n^(log₂(2)) = n¹ = n                                  │
│                                                                         │
│  f(n) = n = Θ(n) = Θ(n^(log_b(a)))                                    │
│  → Case 2                                                               │
│  → T(n) = Θ(n × log n) = Θ(n log n) ✓                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH 2: BINARY SEARCH                                               │
│  ────────────────────────                                              │
│  T(n) = T(n/2) + 1                                                     │
│                                                                         │
│  a = 1, b = 2, f(n) = 1                                                │
│  n^(log_b(a)) = n^(log₂(1)) = n⁰ = 1                                  │
│                                                                         │
│  f(n) = 1 = Θ(1) = Θ(n^(log_b(a)))                                    │
│  → Case 2                                                               │
│  → T(n) = Θ(1 × log n) = Θ(log n) ✓                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH 3: STRASSEN MATRIX MULTIPLICATION                              │
│  ──────────────────────────────────────────                            │
│  T(n) = 7T(n/2) + n²                                                   │
│                                                                         │
│  a = 7, b = 2, f(n) = n²                                               │
│  n^(log_b(a)) = n^(log₂(7)) ≈ n^2.807                                 │
│                                                                         │
│  f(n) = n² = O(n^2.807 - ε)                                           │
│  → Case 1                                                               │
│  → T(n) = Θ(n^2.807) ≈ Θ(n^2.81)                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH 4: T(n) = 3T(n/4) + n log n                                   │
│  ────────────────────────────────────                                  │
│  a = 3, b = 4, f(n) = n log n                                          │
│  n^(log_b(a)) = n^(log₄(3)) ≈ n^0.793                                 │
│                                                                         │
│  f(n) = n log n = Ω(n^0.793 + ε)                                      │
│  → Case 3                                                               │
│  → T(n) = Θ(n log n)                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Contoh Lain D&C

### 6.1 Maximum Subarray Problem

```python
# MAXIMUM SUBARRAY - Divide and Conquer

def max_crossing_sum(arr, low, mid, high):
    """
    Cari subarray maksimum yang melewati titik tengah
    """
    # Kiri dari mid
    left_sum = float('-inf')
    current_sum = 0
    for i in range(mid, low - 1, -1):
        current_sum += arr[i]
        left_sum = max(left_sum, current_sum)
    
    # Kanan dari mid
    right_sum = float('-inf')
    current_sum = 0
    for i in range(mid + 1, high + 1):
        current_sum += arr[i]
        right_sum = max(right_sum, current_sum)
    
    return left_sum + right_sum


def max_subarray(arr, low, high):
    """
    Cari sum subarray maksimum dalam arr[low..high]
    """
    # Base case: satu elemen
    if low == high:
        return arr[low]
    
    mid = (low + high) // 2
    
    # DIVIDE & CONQUER: Cari di kiri, kanan, dan crossing
    left_max = max_subarray(arr, low, mid)
    right_max = max_subarray(arr, mid + 1, high)
    cross_max = max_crossing_sum(arr, low, mid, high)
    
    # COMBINE: Pilih yang terbesar
    return max(left_max, right_max, cross_max)


# Contoh
arr = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
print(max_subarray(arr, 0, len(arr) - 1))  # 6 (subarray [4, -1, 2, 1])

# Kompleksitas: O(n log n)
```

### 6.2 Counting Inversions

```python
# COUNTING INVERSIONS - Menggunakan Merge Sort

def merge_count(arr, temp, left, mid, right):
    """
    Merge dan hitung inversi
    Inversi: arr[i] > arr[j] dimana i < j
    """
    i = left    # Index untuk left subarray
    j = mid + 1 # Index untuk right subarray
    k = left    # Index untuk merged array
    inv_count = 0
    
    while i <= mid and j <= right:
        if arr[i] <= arr[j]:
            temp[k] = arr[i]
            i += 1
        else:
            temp[k] = arr[j]
            # Semua elemen dari arr[i..mid] > arr[j]
            inv_count += (mid - i + 1)
            j += 1
        k += 1
    
    # Copy sisa elemen
    while i <= mid:
        temp[k] = arr[i]
        i += 1
        k += 1
    
    while j <= right:
        temp[k] = arr[j]
        j += 1
        k += 1
    
    # Copy back
    for i in range(left, right + 1):
        arr[i] = temp[i]
    
    return inv_count


def count_inversions(arr, temp, left, right):
    """
    Hitung jumlah inversi dalam arr[left..right]
    """
    inv_count = 0
    
    if left < right:
        mid = (left + right) // 2
        
        inv_count += count_inversions(arr, temp, left, mid)
        inv_count += count_inversions(arr, temp, mid + 1, right)
        inv_count += merge_count(arr, temp, left, mid, right)
    
    return inv_count


# Contoh
arr = [8, 4, 2, 1]
temp = [0] * len(arr)
print(count_inversions(arr, temp, 0, len(arr) - 1))  # 6

# Kompleksitas: O(n log n)
```

---

## 7. Latihan

### Latihan 1: Binary Search Variations
Implementasikan:
a) Cari index pertama kemunculan target
b) Cari index terakhir kemunculan target
c) Cari nilai terkecil yang >= target (lower bound)

### Latihan 2: Merge Sort
a) Hitung jumlah perbandingan dalam merge sort
b) Implementasi merge sort untuk linked list

### Latihan 3: Master Theorem
Tentukan kompleksitas menggunakan Master Theorem:
a) T(n) = 4T(n/2) + n
b) T(n) = 4T(n/2) + n²
c) T(n) = 4T(n/2) + n³

---

## 8. Ringkasan

```
RINGKASAN DIVIDE AND CONQUER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LANGKAH D&C                                                           │
│  1. DIVIDE   : Pecah masalah menjadi sub-masalah                       │
│  2. CONQUER  : Selesaikan sub-masalah secara rekursif                  │
│  3. COMBINE  : Gabungkan solusi sub-masalah                            │
│                                                                         │
│  ALGORITMA UTAMA                                                       │
│  ┌──────────────┬─────────────┬──────────────┐                         │
│  │ Algoritma    │ Time        │ Space        │                         │
│  ├──────────────┼─────────────┼──────────────┤                         │
│  │ Binary Search│ O(log n)    │ O(1)/O(log n)│                         │
│  │ Merge Sort   │ O(n log n)  │ O(n)         │                         │
│  │ Quick Sort   │ O(n log n)* │ O(log n)     │                         │
│  └──────────────┴─────────────┴──────────────┘                         │
│  * Average case, worst case O(n²)                                      │
│                                                                         │
│  MASTER THEOREM: T(n) = aT(n/b) + f(n)                                 │
│  • Case 1: f(n) polynomially smaller → Θ(n^(log_b a))                 │
│  • Case 2: f(n) = Θ(n^(log_b a))    → Θ(n^(log_b a) × log n)         │
│  • Case 3: f(n) polynomially larger → Θ(f(n))                         │
│                                                                         │
│  KEUNTUNGAN D&C                                                        │
│  • Mengurangi kompleksitas dengan pemecahan masalah                    │
│  • Dapat diparalelkan                                                  │
│  • Efisien untuk cache memory                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Cormen, T.H. et al. "Introduction to Algorithms" Chapter 4
2. Sedgewick, R. & Wayne, K. "Algorithms" Chapter 2
3. Kleinberg, J. & Tardos, E. "Algorithm Design" Chapter 5
4. MIT OpenCourseWare - Divide and Conquer Lectures
5. GeeksforGeeks - Divide and Conquer Algorithms
