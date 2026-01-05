# Algoritma Sorting Dasar
**Persona:** Dr. Rudi Hartono, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 1
**Kode:** 01153
**SKS:** 4
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Intermediate
**Keywords:** sorting, pengurutan, bubble sort, selection sort, insertion sort, kompleksitas, algoritma

---

## 1. Pendahuluan

```
ALGORITMA SORTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Sorting (pengurutan) adalah proses menyusun data dalam urutan         │
│  tertentu (ascending/menaik atau descending/menurun).                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA SORTING PENTING?                                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Memudahkan pencarian (Binary Search)                        │   │
│  │  ✓ Memudahkan analisis data                                    │   │
│  │  ✓ Tampilan yang lebih rapi dan terorganisir                   │   │
│  │  ✓ Menemukan duplikat dengan mudah                             │   │
│  │  ✓ Preprocessing untuk algoritma lain                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│                                                                         │
│  SEBELUM:  [64, 34, 25, 12, 22, 11, 90]                               │
│  SESUDAH:  [11, 12, 22, 25, 34, 64, 90]  (ascending)                  │
│       atau [90, 64, 34, 25, 22, 12, 11]  (descending)                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami konsep dan pentingnya sorting                       │   │
│  │ • Menguasai Bubble Sort                                        │   │
│  │ • Menguasai Selection Sort                                     │   │
│  │ • Menguasai Insertion Sort                                     │   │
│  │ • Menganalisis kompleksitas masing-masing algoritma            │   │
│  │ • Memilih algoritma yang tepat untuk kasus tertentu            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Bubble Sort

### 2.1 Konsep

```
BUBBLE SORT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Bubble Sort membandingkan elemen BERPASANGAN dan MENUKAR jika         │
│  tidak terurut. Elemen terbesar "menggelembung" ke akhir array.        │
│                                                                         │
│  ANALOGI: Gelembung air yang naik ke permukaan                         │
│                                                                         │
│  ALGORITMA:                                                            │
│  1. Bandingkan elemen ke-i dengan ke-(i+1)                             │
│  2. Jika arr[i] > arr[i+1], tukar                                      │
│  3. Ulangi untuk semua pasangan                                        │
│  4. Setelah 1 pass, elemen terbesar sudah di posisi akhir              │
│  5. Ulangi proses untuk n-1 pass                                       │
│                                                                         │
│  VISUALISASI: [5, 3, 8, 1, 2]                                          │
│                                                                         │
│  PASS 1:                                                               │
│  [5, 3, 8, 1, 2]  → 5>3? Ya, tukar → [3, 5, 8, 1, 2]                  │
│  [3, 5, 8, 1, 2]  → 5>8? Tidak     → [3, 5, 8, 1, 2]                  │
│  [3, 5, 8, 1, 2]  → 8>1? Ya, tukar → [3, 5, 1, 8, 2]                  │
│  [3, 5, 1, 8, 2]  → 8>2? Ya, tukar → [3, 5, 1, 2, 8]  ← 8 di tempatnya│
│                                                                         │
│  PASS 2:                                                               │
│  [3, 5, 1, 2, 8]  → 3>5? Tidak     → [3, 5, 1, 2, 8]                  │
│  [3, 5, 1, 2, 8]  → 5>1? Ya, tukar → [3, 1, 5, 2, 8]                  │
│  [3, 1, 5, 2, 8]  → 5>2? Ya, tukar → [3, 1, 2, 5, 8]  ← 5 di tempatnya│
│                                                                         │
│  PASS 3:                                                               │
│  [3, 1, 2, 5, 8]  → 3>1? Ya, tukar → [1, 3, 2, 5, 8]                  │
│  [1, 3, 2, 5, 8]  → 3>2? Ya, tukar → [1, 2, 3, 5, 8]  ← 3 di tempatnya│
│                                                                         │
│  PASS 4:                                                               │
│  [1, 2, 3, 5, 8]  → 1>2? Tidak     → [1, 2, 3, 5, 8]  ← SELESAI!      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Pseudocode

```
BUBBLE SORT - PSEUDOCODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  VERSI BASIC:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  PROCEDURE bubbleSort(arr, n)                                   │   │
│  │      FOR i = 0 TO n-2                                           │   │
│  │          FOR j = 0 TO n-2-i                                     │   │
│  │              IF arr[j] > arr[j+1] THEN                          │   │
│  │                  // Tukar                                       │   │
│  │                  temp = arr[j]                                  │   │
│  │                  arr[j] = arr[j+1]                              │   │
│  │                  arr[j+1] = temp                                │   │
│  │              ENDIF                                              │   │
│  │          ENDFOR                                                 │   │
│  │      ENDFOR                                                     │   │
│  │  ENDPROCEDURE                                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERSI OPTIMIZED (dengan flag):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  PROCEDURE bubbleSortOptimized(arr, n)                          │   │
│  │      FOR i = 0 TO n-2                                           │   │
│  │          swapped = false                                        │   │
│  │                                                                  │   │
│  │          FOR j = 0 TO n-2-i                                     │   │
│  │              IF arr[j] > arr[j+1] THEN                          │   │
│  │                  // Tukar                                       │   │
│  │                  temp = arr[j]                                  │   │
│  │                  arr[j] = arr[j+1]                              │   │
│  │                  arr[j+1] = temp                                │   │
│  │                  swapped = true                                 │   │
│  │              ENDIF                                              │   │
│  │          ENDFOR                                                 │   │
│  │                                                                  │   │
│  │          // Jika tidak ada swap, sudah terurut                  │   │
│  │          IF swapped == false THEN                               │   │
│  │              BREAK                                              │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │  ENDPROCEDURE                                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Kompleksitas

| Kasus | Kompleksitas | Penjelasan |
|-------|--------------|------------|
| Best | O(n) | Data sudah terurut (dengan optimasi) |
| Average | O(n²) | Data random |
| Worst | O(n²) | Data terurut terbalik |
| Space | O(1) | In-place sorting |

---

## 3. Selection Sort

### 3.1 Konsep

```
SELECTION SORT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Selection Sort mencari elemen TERKECIL dan menempatkannya di posisi   │
│  paling depan. Ulangi untuk sisa array.                                │
│                                                                         │
│  ALGORITMA:                                                            │
│  1. Cari elemen minimum dari index i sampai n-1                        │
│  2. Tukar elemen minimum dengan arr[i]                                 │
│  3. Increment i dan ulangi                                              │
│                                                                         │
│  VISUALISASI: [64, 25, 12, 22, 11]                                     │
│                                                                         │
│  PASS 1: Cari minimum dari index 0-4                                   │
│  [64, 25, 12, 22, 11]                                                  │
│   ↑               ↑                                                    │
│   i              min=11                                                │
│                                                                         │
│  Tukar arr[0] dengan arr[4]:                                           │
│  [11, 25, 12, 22, 64]  ← 11 sudah di tempatnya                        │
│   ✓                                                                    │
│                                                                         │
│  PASS 2: Cari minimum dari index 1-4                                   │
│  [11, 25, 12, 22, 64]                                                  │
│       ↑   ↑                                                            │
│       i  min=12                                                        │
│                                                                         │
│  Tukar arr[1] dengan arr[2]:                                           │
│  [11, 12, 25, 22, 64]  ← 12 sudah di tempatnya                        │
│   ✓   ✓                                                                │
│                                                                         │
│  PASS 3: Cari minimum dari index 2-4                                   │
│  [11, 12, 25, 22, 64]                                                  │
│           ↑   ↑                                                        │
│           i  min=22                                                    │
│                                                                         │
│  Tukar arr[2] dengan arr[3]:                                           │
│  [11, 12, 22, 25, 64]  ← 22 sudah di tempatnya                        │
│   ✓   ✓   ✓                                                            │
│                                                                         │
│  PASS 4: Cari minimum dari index 3-4                                   │
│  [11, 12, 22, 25, 64]  ← 25 < 64, tidak perlu tukar                   │
│   ✓   ✓   ✓   ✓   ✓   ← SELESAI!                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Pseudocode

```
SELECTION SORT - PSEUDOCODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROCEDURE selectionSort(arr, n)                                       │
│      FOR i = 0 TO n-2                                                  │
│          // Cari index minimum dari i sampai n-1                       │
│          minIndex = i                                                  │
│                                                                         │
│          FOR j = i+1 TO n-1                                            │
│              IF arr[j] < arr[minIndex] THEN                            │
│                  minIndex = j                                          │
│              ENDIF                                                     │
│          ENDFOR                                                        │
│                                                                         │
│          // Tukar jika minIndex berbeda dengan i                       │
│          IF minIndex != i THEN                                         │
│              temp = arr[i]                                             │
│              arr[i] = arr[minIndex]                                    │
│              arr[minIndex] = temp                                      │
│          ENDIF                                                         │
│      ENDFOR                                                            │
│  ENDPROCEDURE                                                          │
│                                                                         │
│  TRACE untuk [64, 25, 12, 22, 11]:                                     │
│  ┌─────────┬────────────┬──────────┬───────────────────────────────┐   │
│  │ Pass i  │  minIndex  │  Tukar   │  Hasil Array                  │   │
│  ├─────────┼────────────┼──────────┼───────────────────────────────┤   │
│  │    0    │     4      │ arr[0,4] │ [11, 25, 12, 22, 64]         │   │
│  │    1    │     2      │ arr[1,2] │ [11, 12, 25, 22, 64]         │   │
│  │    2    │     3      │ arr[2,3] │ [11, 12, 22, 25, 64]         │   │
│  │    3    │     3      │   -      │ [11, 12, 22, 25, 64]         │   │
│  └─────────┴────────────┴──────────┴───────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Kompleksitas

| Kasus | Kompleksitas | Penjelasan |
|-------|--------------|------------|
| Best | O(n²) | Tetap perlu cari minimum |
| Average | O(n²) | Data random |
| Worst | O(n²) | Data terurut terbalik |
| Space | O(1) | In-place sorting |

**Catatan:** Selection Sort selalu O(n²) karena selalu mencari minimum.

---

## 4. Insertion Sort

### 4.1 Konsep

```
INSERTION SORT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Insertion Sort bekerja seperti menyusun kartu di tangan.              │
│  Ambil satu kartu, sisipkan di posisi yang tepat dalam bagian          │
│  yang sudah terurut.                                                   │
│                                                                         │
│  ANALOGI: Menyusun kartu remi di tangan                                │
│                                                                         │
│  ALGORITMA:                                                            │
│  1. Anggap elemen pertama sudah terurut                                │
│  2. Ambil elemen ke-i (key)                                            │
│  3. Bandingkan dengan elemen-elemen sebelumnya                         │
│  4. Geser elemen yang lebih besar ke kanan                             │
│  5. Sisipkan key di posisi yang tepat                                  │
│                                                                         │
│  VISUALISASI: [5, 2, 4, 6, 1, 3]                                       │
│                                                                         │
│  AWAL: [5, 2, 4, 6, 1, 3]   key=2                                      │
│         ✓                                                              │
│  Bagian terurut: [5]                                                   │
│                                                                         │
│  PASS 1: key = 2                                                       │
│  [5, 2, 4, 6, 1, 3]   5>2? Ya, geser 5                                │
│  [_, 5, 4, 6, 1, 3]   insert 2                                        │
│  [2, 5, 4, 6, 1, 3]   ← Bagian terurut: [2, 5]                        │
│   ✓  ✓                                                                 │
│                                                                         │
│  PASS 2: key = 4                                                       │
│  [2, 5, 4, 6, 1, 3]   5>4? Ya, geser 5                                │
│  [2, _, 5, 6, 1, 3]   2>4? Tidak, insert 4                            │
│  [2, 4, 5, 6, 1, 3]   ← Bagian terurut: [2, 4, 5]                     │
│   ✓  ✓  ✓                                                              │
│                                                                         │
│  PASS 3: key = 6                                                       │
│  [2, 4, 5, 6, 1, 3]   5>6? Tidak, 6 sudah di tempatnya                │
│  [2, 4, 5, 6, 1, 3]   ← Bagian terurut: [2, 4, 5, 6]                  │
│   ✓  ✓  ✓  ✓                                                           │
│                                                                         │
│  PASS 4: key = 1                                                       │
│  [2, 4, 5, 6, 1, 3]   Semua lebih besar, geser semua                  │
│  [_, 2, 4, 5, 6, 3]   insert 1 di awal                                │
│  [1, 2, 4, 5, 6, 3]   ← Bagian terurut: [1, 2, 4, 5, 6]              │
│   ✓  ✓  ✓  ✓  ✓                                                        │
│                                                                         │
│  PASS 5: key = 3                                                       │
│  [1, 2, 4, 5, 6, 3]   6>3, 5>3, 4>3, 2<3? Insert setelah 2           │
│  [1, 2, 3, 4, 5, 6]   ← SELESAI!                                      │
│   ✓  ✓  ✓  ✓  ✓  ✓                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Pseudocode

```
INSERTION SORT - PSEUDOCODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROCEDURE insertionSort(arr, n)                                       │
│      FOR i = 1 TO n-1                                                  │
│          key = arr[i]                                                  │
│          j = i - 1                                                     │
│                                                                         │
│          // Geser elemen yang lebih besar dari key                     │
│          WHILE j >= 0 AND arr[j] > key DO                              │
│              arr[j+1] = arr[j]                                         │
│              j = j - 1                                                 │
│          ENDWHILE                                                      │
│                                                                         │
│          // Sisipkan key di posisi yang tepat                          │
│          arr[j+1] = key                                                │
│      ENDFOR                                                            │
│  ENDPROCEDURE                                                          │
│                                                                         │
│  TRACE untuk [5, 2, 4, 6, 1, 3]:                                       │
│  ┌─────┬─────┬────────────────────────────────────┬───────────────────┐│
│  │  i  │ key │  Pergeseran                        │  Hasil            ││
│  ├─────┼─────┼────────────────────────────────────┼───────────────────┤│
│  │  1  │  2  │  5→, insert 2 at [0]              │ [2,5,4,6,1,3]     ││
│  │  2  │  4  │  5→, insert 4 at [1]              │ [2,4,5,6,1,3]     ││
│  │  3  │  6  │  no shift, already in place       │ [2,4,5,6,1,3]     ││
│  │  4  │  1  │  6→5→4→2→, insert 1 at [0]        │ [1,2,4,5,6,3]     ││
│  │  5  │  3  │  6→5→4→, insert 3 at [2]          │ [1,2,3,4,5,6]     ││
│  └─────┴─────┴────────────────────────────────────┴───────────────────┘│
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Kompleksitas

| Kasus | Kompleksitas | Penjelasan |
|-------|--------------|------------|
| Best | O(n) | Data sudah terurut (tidak ada pergeseran) |
| Average | O(n²) | Data random |
| Worst | O(n²) | Data terurut terbalik (semua digeser) |
| Space | O(1) | In-place sorting |

---

## 5. Perbandingan Algoritma Sorting Dasar

```
PERBANDINGAN BUBBLE, SELECTION, INSERTION SORT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────────────┬────────────┬────────────┬────────────┐           │
│  │     Aspek        │  Bubble    │ Selection  │ Insertion  │           │
│  ├──────────────────┼────────────┼────────────┼────────────┤           │
│  │ Best Case        │   O(n)*    │   O(n²)    │   O(n)     │           │
│  │ Average Case     │   O(n²)    │   O(n²)    │   O(n²)    │           │
│  │ Worst Case       │   O(n²)    │   O(n²)    │   O(n²)    │           │
│  │ Space            │   O(1)     │   O(1)     │   O(1)     │           │
│  │ Stable           │    Ya      │   Tidak    │    Ya      │           │
│  │ Adaptive         │    Ya*     │   Tidak    │    Ya      │           │
│  │ In-place         │    Ya      │    Ya      │    Ya      │           │
│  │ Jumlah Swap      │  Banyak    │  Sedikit   │  Sedang    │           │
│  └──────────────────┴────────────┴────────────┴────────────┘           │
│  * dengan optimasi                                                      │
│                                                                         │
│  STABLE SORT: Elemen dengan nilai sama mempertahankan urutan aslinya   │
│  ADAPTIVE: Lebih cepat jika data hampir terurut                        │
│                                                                         │
│  REKOMENDASI PENGGUNAAN:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Bubble Sort: Pembelajaran, tidak untuk produksi              │   │
│  │  • Selection Sort: Ketika swap mahal (memory write terbatas)   │   │
│  │  • Insertion Sort: Data kecil atau hampir terurut              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Visualisasi Perbandingan

```
VISUALISASI SORTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Array awal: [5, 3, 8, 1, 2]                                           │
│                                                                         │
│  BUBBLE SORT (fokus pada swap berpasangan):                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  [5,3,8,1,2] → [3,5,8,1,2] → [3,5,1,8,2] → [3,5,1,2,8]         │   │
│  │  [3,5,1,2,8] → [3,1,5,2,8] → [3,1,2,5,8]                       │   │
│  │  [3,1,2,5,8] → [1,3,2,5,8] → [1,2,3,5,8]                       │   │
│  │  [1,2,3,5,8]  ← No swaps, done!                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SELECTION SORT (fokus pada minimum):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  [5,3,8,1,2]  min=1 → swap(0,3) → [1,3,8,5,2]                  │   │
│  │  [1,3,8,5,2]  min=2 → swap(1,4) → [1,2,8,5,3]                  │   │
│  │  [1,2,8,5,3]  min=3 → swap(2,4) → [1,2,3,5,8]                  │   │
│  │  [1,2,3,5,8]  min=5 → no swap  → [1,2,3,5,8]                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INSERTION SORT (fokus pada insert):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  [5] 3,8,1,2  key=3 → insert → [3,5]                           │   │
│  │  [3,5] 8,1,2  key=8 → insert → [3,5,8]                         │   │
│  │  [3,5,8] 1,2  key=1 → insert → [1,3,5,8]                       │   │
│  │  [1,3,5,8] 2  key=2 → insert → [1,2,3,5,8]                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Sorting Descending

```
SORTING URUTANG MENURUN (DESCENDING)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Untuk sorting descending, cukup BALIK kondisi perbandingan:           │
│                                                                         │
│  BUBBLE SORT DESCENDING:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Ubah: arr[j] > arr[j+1]                                     │   │
│  │  // Menjadi: arr[j] < arr[j+1]                                  │   │
│  │                                                                  │   │
│  │  IF arr[j] < arr[j+1] THEN                                      │   │
│  │      swap(arr[j], arr[j+1])                                     │   │
│  │  ENDIF                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SELECTION SORT DESCENDING (cari maximum):                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Ubah: arr[j] < arr[minIndex]                                │   │
│  │  // Menjadi: arr[j] > arr[maxIndex]                             │   │
│  │                                                                  │   │
│  │  IF arr[j] > arr[maxIndex] THEN                                 │   │
│  │      maxIndex = j                                               │   │
│  │  ENDIF                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INSERTION SORT DESCENDING:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Ubah: arr[j] > key                                          │   │
│  │  // Menjadi: arr[j] < key                                       │   │
│  │                                                                  │   │
│  │  WHILE j >= 0 AND arr[j] < key DO                               │   │
│  │      arr[j+1] = arr[j]                                          │   │
│  │      j = j - 1                                                  │   │
│  │  ENDWHILE                                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Contoh Aplikasi Sorting

```
CONTOH APLIKASI SORTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Mengurutkan Nilai Mahasiswa                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  nama = ["Andi", "Budi", "Citra", "Dewi"]                       │   │
│  │  nilai = [78, 92, 85, 88]                                       │   │
│  │                                                                  │   │
│  │  // Sort berdasarkan nilai (descending)                         │   │
│  │  PROCEDURE sortNilai()                                          │   │
│  │      FOR i = 0 TO n-2                                           │   │
│  │          maxIndex = i                                           │   │
│  │          FOR j = i+1 TO n-1                                     │   │
│  │              IF nilai[j] > nilai[maxIndex] THEN                 │   │
│  │                  maxIndex = j                                   │   │
│  │              ENDIF                                              │   │
│  │          ENDFOR                                                 │   │
│  │          // Swap nilai DAN nama                                 │   │
│  │          swap(nilai[i], nilai[maxIndex])                        │   │
│  │          swap(nama[i], nama[maxIndex])                          │   │
│  │      ENDFOR                                                     │   │
│  │  ENDPROCEDURE                                                   │   │
│  │                                                                  │   │
│  │  // Hasil:                                                      │   │
│  │  // nama = ["Budi", "Dewi", "Citra", "Andi"]                    │   │
│  │  // nilai = [92, 88, 85, 78]                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Menghapus Duplikat                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Langkah: Sort dulu, lalu cek elemen berurutan               │   │
│  │  FUNCTION removeDuplicates(arr, n)                              │   │
│  │      // Sort array                                              │   │
│  │      insertionSort(arr, n)                                      │   │
│  │                                                                  │   │
│  │      // Remove duplicates                                       │   │
│  │      uniqueCount = 1                                            │   │
│  │      FOR i = 1 TO n-1                                           │   │
│  │          IF arr[i] != arr[uniqueCount-1] THEN                   │   │
│  │              arr[uniqueCount] = arr[i]                          │   │
│  │              uniqueCount = uniqueCount + 1                      │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN uniqueCount                                         │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  // arr = [3, 1, 2, 3, 2, 1]                                    │   │
│  │  // Setelah sort: [1, 1, 2, 2, 3, 3]                            │   │
│  │  // Hasil: [1, 2, 3], count = 3                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RINGKASAN CHAPTER 9

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SORTING adalah proses mengurutkan data dalam urutan tertentu.        │
│                                                                         │
│  ALGORITMA DASAR:                                                      │
│                                                                         │
│  BUBBLE SORT:                                                          │
│  • Bandingkan dan tukar elemen berpasangan                            │
│  • Elemen terbesar "menggelembung" ke akhir                           │
│  • Simple tapi lambat O(n²)                                           │
│                                                                         │
│  SELECTION SORT:                                                       │
│  • Cari minimum, tempatkan di depan                                   │
│  • Jumlah swap minimal                                                │
│  • Selalu O(n²), tidak adaptive                                       │
│                                                                         │
│  INSERTION SORT:                                                       │
│  • Sisipkan elemen di posisi yang tepat                               │
│  • Seperti menyusun kartu                                             │
│  • Efisien untuk data kecil atau hampir terurut                       │
│                                                                         │
│  SEMUA MEMILIKI KOMPLEKSITAS O(n²), COCOK UNTUK DATA KECIL.           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Implementasi
1. Implementasikan Bubble Sort dengan optimasi
2. Implementasikan Selection Sort descending
3. Implementasikan Insertion Sort untuk array string

### Latihan 2: Analisis
1. Hitung jumlah perbandingan dan swap untuk array [5, 4, 3, 2, 1]
2. Bandingkan performa ketiga algoritma untuk data random 100 elemen

### Latihan 3: Aplikasi
1. Buat program untuk mengurutkan data mahasiswa berdasarkan nama
2. Buat program untuk mencari median (urutkan lalu ambil tengah)

---

## 11. Referensi

1. Cormen et al. "Introduction to Algorithms." MIT Press.
2. Sedgewick & Wayne. "Algorithms." Addison-Wesley.
3. Knuth, Donald. "The Art of Computer Programming, Vol. 3: Sorting and Searching."

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Pengantar Kompleksitas Algoritma**
- Notasi Big-O
- Best case, worst case, average case
- Time complexity vs space complexity
- Analisis algoritma
