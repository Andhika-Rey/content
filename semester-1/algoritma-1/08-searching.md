# Algoritma Searching
**Persona:** Dr. Rudi Hartono, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 1
**Kode:** 01153
**SKS:** 4
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Intermediate
**Keywords:** searching, pencarian, linear search, binary search, sequential search, kompleksitas, algoritma

---

## 1. Pendahuluan

```
ALGORITMA SEARCHING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Searching (pencarian) adalah proses menemukan lokasi atau             │
│  keberadaan suatu elemen dalam kumpulan data.                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI:                                                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Mencari Buku di Perpustakaan                                   │   │
│  │                                                                  │   │
│  │  LINEAR SEARCH:                                                 │   │
│  │  ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐                       │   │
│  │  │ │→│ │→│ │→│ │→│ │→│📕│ │ │ │ │ │ │                       │   │
│  │  └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘                       │   │
│  │  Cek satu per satu dari awal sampai ketemu                     │   │
│  │                                                                  │   │
│  │  BINARY SEARCH (buku sudah terurut):                            │   │
│  │  ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐ ┌─┐                       │   │
│  │  │A│ │C│ │E│ │G│ │K│ │M│ │P│ │R│ │T│ │Z│                       │   │
│  │  └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘ └─┘                       │   │
│  │             ↓           ↓                                       │   │
│  │          bagi 2      bagi 2 lagi                                │   │
│  │  Langsung cek tengah, eliminasi setengah data                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami konsep algoritma pencarian                          │   │
│  │ • Menguasai Linear Search (Sequential Search)                  │   │
│  │ • Menguasai Binary Search                                      │   │
│  │ • Menganalisis kompleksitas waktu algoritma                    │   │
│  │ • Memilih algoritma yang tepat untuk situasi yang berbeda      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Linear Search (Sequential Search)

### 2.1 Konsep

```
LINEAR SEARCH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Linear Search mencari elemen dengan memeriksa SATU PER SATU           │
│  dari awal sampai akhir array (atau sampai ditemukan).                 │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  • Data TIDAK PERLU terurut                                            │
│  • Sederhana dan mudah diimplementasikan                               │
│  • Cocok untuk data kecil atau tidak terurut                           │
│                                                                         │
│  VISUALISASI: Mencari angka 7                                          │
│                                                                         │
│  Array: [3, 8, 2, 7, 1, 9, 5]                                          │
│                                                                         │
│  Step 1: [3, 8, 2, 7, 1, 9, 5]                                         │
│           ↑                                                             │
│           3 ≠ 7? Ya, lanjut                                            │
│                                                                         │
│  Step 2: [3, 8, 2, 7, 1, 9, 5]                                         │
│              ↑                                                          │
│              8 ≠ 7? Ya, lanjut                                         │
│                                                                         │
│  Step 3: [3, 8, 2, 7, 1, 9, 5]                                         │
│                 ↑                                                       │
│                 2 ≠ 7? Ya, lanjut                                      │
│                                                                         │
│  Step 4: [3, 8, 2, 7, 1, 9, 5]                                         │
│                    ↑                                                    │
│                    7 = 7? DITEMUKAN! Return index 3                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Pseudocode dan Implementasi

```
LINEAR SEARCH - PSEUDOCODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  VERSI BASIC:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION linearSearch(arr, n, target)                          │   │
│  │      FOR i = 0 TO n-1                                           │   │
│  │          IF arr[i] == target THEN                               │   │
│  │              RETURN i      // Ditemukan, return index          │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN -1             // Tidak ditemukan                   │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERSI DENGAN EARLY TERMINATION (Data Terurut):                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION linearSearchSorted(arr, n, target)                    │   │
│  │      FOR i = 0 TO n-1                                           │   │
│  │          IF arr[i] == target THEN                               │   │
│  │              RETURN i                                           │   │
│  │          ENDIF                                                  │   │
│  │          IF arr[i] > target THEN                                │   │
│  │              RETURN -1     // Sudah melewati, pasti tidak ada  │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN -1                                                  │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERSI REKURSIF:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION linearSearchRec(arr, n, target, i=0)                  │   │
│  │      // Base case: sudah cek semua                              │   │
│  │      IF i >= n THEN                                             │   │
│  │          RETURN -1                                              │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Base case: ditemukan                                    │   │
│  │      IF arr[i] == target THEN                                   │   │
│  │          RETURN i                                               │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Recursive case                                          │   │
│  │      RETURN linearSearchRec(arr, n, target, i+1)                │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Analisis Kompleksitas

```
KOMPLEKSITAS LINEAR SEARCH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────┬──────────────────────────────────────────────┐  │
│  │      Kasus        │              Kompleksitas                    │  │
│  ├───────────────────┼──────────────────────────────────────────────┤  │
│  │  Best Case        │  O(1)  - Elemen di posisi pertama           │  │
│  │  Worst Case       │  O(n)  - Elemen di posisi terakhir/tidak ada│  │
│  │  Average Case     │  O(n)  - Rata-rata n/2 perbandingan         │  │
│  │  Space Complexity │  O(1)  - Hanya variabel tambahan            │  │
│  └───────────────────┴──────────────────────────────────────────────┘  │
│                                                                         │
│  CONTOH:                                                               │
│  Array dengan 1000 elemen                                              │
│                                                                         │
│  • Best case: 1 perbandingan (langsung ketemu di index 0)             │
│  • Worst case: 1000 perbandingan (di akhir atau tidak ada)            │
│  • Average: ~500 perbandingan                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Binary Search

### 3.1 Konsep

```
BINARY SEARCH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Binary Search menggunakan strategi DIVIDE AND CONQUER.                │
│  Setiap langkah mengeliminasi SETENGAH dari data.                      │
│                                                                         │
│  SYARAT: Data HARUS TERURUT (ascending atau descending)                │
│                                                                         │
│  ALGORITMA:                                                            │
│  1. Bandingkan target dengan elemen TENGAH                             │
│  2. Jika sama → DITEMUKAN                                              │
│  3. Jika target < tengah → cari di KIRI                               │
│  4. Jika target > tengah → cari di KANAN                              │
│  5. Ulangi sampai ditemukan atau range habis                          │
│                                                                         │
│  VISUALISASI: Mencari angka 23                                         │
│                                                                         │
│  Array: [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]                          │
│          0  1  2   3   4   5   6   7   8   9                           │
│                                                                         │
│  STEP 1: low=0, high=9, mid=4                                          │
│  [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]                                 │
│   L           ↑M                    H                                  │
│   arr[4]=16 < 23 → cari di KANAN                                       │
│                                                                         │
│  STEP 2: low=5, high=9, mid=7                                          │
│  [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]                                 │
│                   L       ↑M      H                                    │
│   arr[7]=56 > 23 → cari di KIRI                                        │
│                                                                         │
│  STEP 3: low=5, high=6, mid=5                                          │
│  [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]                                 │
│                  L↑M  H                                                │
│   arr[5]=23 = 23 → DITEMUKAN! Return index 5                          │
│                                                                         │
│  Hanya 3 perbandingan untuk 10 elemen!                                 │
│  Linear search bisa sampai 10 perbandingan.                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Pseudocode dan Implementasi

```
BINARY SEARCH - PSEUDOCODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  VERSI ITERATIF:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION binarySearch(arr, n, target)                          │   │
│  │      low = 0                                                    │   │
│  │      high = n - 1                                               │   │
│  │                                                                  │   │
│  │      WHILE low <= high DO                                       │   │
│  │          mid = (low + high) / 2                                 │   │
│  │                                                                  │   │
│  │          IF arr[mid] == target THEN                             │   │
│  │              RETURN mid        // Ditemukan                    │   │
│  │          ELSE IF arr[mid] < target THEN                         │   │
│  │              low = mid + 1     // Cari di kanan                │   │
│  │          ELSE                                                   │   │
│  │              high = mid - 1    // Cari di kiri                 │   │
│  │          ENDIF                                                  │   │
│  │      ENDWHILE                                                   │   │
│  │                                                                  │   │
│  │      RETURN -1                 // Tidak ditemukan               │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VERSI REKURSIF:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION binarySearchRec(arr, low, high, target)               │   │
│  │      // Base case: range habis                                  │   │
│  │      IF low > high THEN                                         │   │
│  │          RETURN -1                                              │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      mid = (low + high) / 2                                     │   │
│  │                                                                  │   │
│  │      // Base case: ditemukan                                    │   │
│  │      IF arr[mid] == target THEN                                 │   │
│  │          RETURN mid                                             │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Recursive cases                                         │   │
│  │      IF arr[mid] < target THEN                                  │   │
│  │          RETURN binarySearchRec(arr, mid+1, high, target)       │   │
│  │      ELSE                                                       │   │
│  │          RETURN binarySearchRec(arr, low, mid-1, target)        │   │
│  │      ENDIF                                                      │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CATATAN: Untuk menghindari overflow, gunakan:                        │
│  mid = low + (high - low) / 2                                          │
│  instead of: mid = (low + high) / 2                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Trace Binary Search

```
TRACE BINARY SEARCH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Mencari target = 38 dalam array terurut:                              │
│  arr = [5, 12, 17, 23, 38, 44, 77, 84, 90]                             │
│  n = 9                                                                  │
│                                                                         │
│  ┌───────────┬─────┬──────┬─────┬──────────┬───────────────────────┐   │
│  │ Iterasi   │ low │ high │ mid │ arr[mid] │ Aksi                  │   │
│  ├───────────┼─────┼──────┼─────┼──────────┼───────────────────────┤   │
│  │     1     │  0  │   8  │  4  │    38    │ 38 = 38? DITEMUKAN!   │   │
│  └───────────┴─────┴──────┴─────┴──────────┴───────────────────────┘   │
│                                                                         │
│  Ditemukan dalam 1 iterasi!                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Mencari target = 17:                                                  │
│  ┌───────────┬─────┬──────┬─────┬──────────┬───────────────────────┐   │
│  │ Iterasi   │ low │ high │ mid │ arr[mid] │ Aksi                  │   │
│  ├───────────┼─────┼──────┼─────┼──────────┼───────────────────────┤   │
│  │     1     │  0  │   8  │  4  │    38    │ 17 < 38, high = 3     │   │
│  │     2     │  0  │   3  │  1  │    12    │ 17 > 12, low = 2      │   │
│  │     3     │  2  │   3  │  2  │    17    │ 17 = 17? DITEMUKAN!   │   │
│  └───────────┴─────┴──────┴─────┴──────────┴───────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Mencari target = 50 (tidak ada):                                      │
│  ┌───────────┬─────┬──────┬─────┬──────────┬───────────────────────┐   │
│  │ Iterasi   │ low │ high │ mid │ arr[mid] │ Aksi                  │   │
│  ├───────────┼─────┼──────┼─────┼──────────┼───────────────────────┤   │
│  │     1     │  0  │   8  │  4  │    38    │ 50 > 38, low = 5      │   │
│  │     2     │  5  │   8  │  6  │    77    │ 50 < 77, high = 5     │   │
│  │     3     │  5  │   5  │  5  │    44    │ 50 > 44, low = 6      │   │
│  │     4     │  6  │   5  │  -  │    -     │ low > high, RETURN -1 │   │
│  └───────────┴─────┴──────┴─────┴──────────┴───────────────────────┘   │
│                                                                         │
│  Tidak ditemukan setelah 4 iterasi (log₂(9) ≈ 4)                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.4 Analisis Kompleksitas

```
KOMPLEKSITAS BINARY SEARCH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────┬──────────────────────────────────────────────┐  │
│  │      Kasus        │              Kompleksitas                    │  │
│  ├───────────────────┼──────────────────────────────────────────────┤  │
│  │  Best Case        │  O(1)     - Elemen di tengah                │  │
│  │  Worst Case       │  O(log n) - Maksimal log₂(n) perbandingan   │  │
│  │  Average Case     │  O(log n)                                   │  │
│  │  Space (Iteratif) │  O(1)                                       │  │
│  │  Space (Rekursif) │  O(log n) - Call stack                      │  │
│  └───────────────────┴──────────────────────────────────────────────┘  │
│                                                                         │
│  PERBANDINGAN JUMLAH OPERASI:                                          │
│                                                                         │
│  ┌────────────────┬───────────────┬────────────────┐                   │
│  │   Jumlah Data  │ Linear Search │ Binary Search  │                   │
│  ├────────────────┼───────────────┼────────────────┤                   │
│  │       10       │      10       │       4        │                   │
│  │      100       │     100       │       7        │                   │
│  │     1,000      │    1,000      │      10        │                   │
│  │    10,000      │   10,000      │      14        │                   │
│  │   100,000      │  100,000      │      17        │                   │
│  │ 1,000,000      │ 1,000,000     │      20        │                   │
│  └────────────────┴───────────────┴────────────────┘                   │
│                                                                         │
│  Untuk 1 juta data:                                                    │
│  • Linear: bisa sampai 1,000,000 perbandingan                         │
│  • Binary: maksimal 20 perbandingan!                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Variasi Binary Search

```
VARIASI BINARY SEARCH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FIND FIRST OCCURRENCE (Lower Bound):                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION findFirst(arr, n, target)                             │   │
│  │      result = -1                                                │   │
│  │      low = 0                                                    │   │
│  │      high = n - 1                                               │   │
│  │                                                                  │   │
│  │      WHILE low <= high DO                                       │   │
│  │          mid = low + (high - low) / 2                           │   │
│  │          IF arr[mid] == target THEN                             │   │
│  │              result = mid                                       │   │
│  │              high = mid - 1    // Terus cari di kiri           │   │
│  │          ELSE IF arr[mid] < target THEN                         │   │
│  │              low = mid + 1                                      │   │
│  │          ELSE                                                   │   │
│  │              high = mid - 1                                     │   │
│  │          ENDIF                                                  │   │
│  │      ENDWHILE                                                   │   │
│  │      RETURN result                                              │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. FIND LAST OCCURRENCE (Upper Bound):                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION findLast(arr, n, target)                              │   │
│  │      result = -1                                                │   │
│  │      low = 0                                                    │   │
│  │      high = n - 1                                               │   │
│  │                                                                  │   │
│  │      WHILE low <= high DO                                       │   │
│  │          mid = low + (high - low) / 2                           │   │
│  │          IF arr[mid] == target THEN                             │   │
│  │              result = mid                                       │   │
│  │              low = mid + 1     // Terus cari di kanan          │   │
│  │          ELSE IF arr[mid] < target THEN                         │   │
│  │              low = mid + 1                                      │   │
│  │          ELSE                                                   │   │
│  │              high = mid - 1                                     │   │
│  │          ENDIF                                                  │   │
│  │      ENDWHILE                                                   │   │
│  │      RETURN result                                              │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. COUNT OCCURRENCES:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION countOccurrences(arr, n, target)                      │   │
│  │      first = findFirst(arr, n, target)                          │   │
│  │      IF first == -1 THEN                                        │   │
│  │          RETURN 0                                               │   │
│  │      ENDIF                                                      │   │
│  │      last = findLast(arr, n, target)                            │   │
│  │      RETURN last - first + 1                                    │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  Contoh: arr = [1, 2, 2, 2, 2, 3, 4, 4]                         │   │
│  │  countOccurrences(arr, 8, 2) = 4 (index 1-4)                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Perbandingan Linear vs Binary Search

| Aspek | Linear Search | Binary Search |
|-------|---------------|---------------|
| **Prasyarat Data** | Tidak perlu terurut | HARUS terurut |
| **Kompleksitas Waktu** | O(n) | O(log n) |
| **Best Case** | O(1) | O(1) |
| **Implementasi** | Sangat sederhana | Lebih kompleks |
| **Memori Tambahan** | O(1) | O(1) iteratif / O(log n) rekursif |
| **Data Kecil (n<20)** | Cukup efisien | Overhead tidak worth it |
| **Data Besar** | Lambat | Sangat cepat |

---

## 6. Kapan Menggunakan Masing-masing?

```
PEMILIHAN ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GUNAKAN LINEAR SEARCH:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Data TIDAK terurut dan tidak perlu diurutkan                │   │
│  │  ✓ Data kecil (kurang dari ~20 elemen)                         │   │
│  │  ✓ Pencarian hanya dilakukan sekali                            │   │
│  │  ✓ Data sering berubah (insert/delete)                         │   │
│  │  ✓ Ingin mencari SEMUA kemunculan                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GUNAKAN BINARY SEARCH:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Data sudah terurut atau hanya perlu diurutkan sekali        │   │
│  │  ✓ Data besar                                                  │   │
│  │  ✓ Pencarian dilakukan berkali-kali (cost sorting worth it)   │   │
│  │  ✓ Perlu performa tinggi                                       │   │
│  │  ✓ Data relatif statis (jarang berubah)                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FLOWCHART KEPUTUSAN:                                                  │
│                                                                         │
│                  ┌─────────────────┐                                   │
│                  │  Perlu Search?  │                                   │
│                  └────────┬────────┘                                   │
│                           │                                            │
│                           ▼                                            │
│                    ╱────────────╲                                      │
│                   ╱ Data terurut?╲                                     │
│                   ╲              ╱                                     │
│                    ╲────────────╱                                      │
│                    /            \                                      │
│                  Ya              Tidak                                 │
│                  /                \                                    │
│                 ▼                  ▼                                   │
│         ╱─────────────╲      ╱────────────╲                           │
│        ╱ n > 20        ╲    ╱ Worth untuk  ╲                          │
│        ╲ elemen?       ╱    ╲ diurutkan?   ╱                          │
│         ╲─────────────╱      ╲────────────╱                           │
│          /         \            /      \                               │
│        Ya          Tidak      Ya       Tidak                           │
│        │            │          │         │                             │
│        ▼            ▼          ▼         ▼                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐                  │
│  │  Binary  │ │  Linear  │ │ Sort +   │ │  Linear  │                  │
│  │  Search  │ │  Search  │ │ Binary   │ │  Search  │                  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Contoh Aplikasi

```
CONTOH APLIKASI SEARCHING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Pencarian Mahasiswa berdasarkan NIM                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Data mahasiswa (terurut berdasarkan NIM)                    │   │
│  │  nim = [101, 102, 103, 104, 105, 106, 107]                      │   │
│  │  nama = ["Andi", "Budi", "Citra", "Dewi", "Eko", "Fani", "Gita"]│   │
│  │                                                                  │   │
│  │  FUNCTION cariMahasiswa(nimCari)                                │   │
│  │      index = binarySearch(nim, 7, nimCari)                      │   │
│  │      IF index != -1 THEN                                        │   │
│  │          PRINT "Ditemukan: " + nama[index]                      │   │
│  │      ELSE                                                       │   │
│  │          PRINT "Mahasiswa tidak ditemukan"                      │   │
│  │      ENDIF                                                      │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  cariMahasiswa(104)  // Output: Ditemukan: Dewi                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Cek Apakah Array Mengandung Nilai Tertentu                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION contains(arr, n, value)                               │   │
│  │      RETURN linearSearch(arr, n, value) != -1                   │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  data = [5, 2, 8, 1, 9]                                         │   │
│  │  PRINT contains(data, 5, 8)   // true                          │   │
│  │  PRINT contains(data, 5, 7)   // false                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 3: Mencari Insertion Point                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Mencari posisi untuk insert agar tetap terurut              │   │
│  │  FUNCTION findInsertPos(arr, n, value)                          │   │
│  │      low = 0                                                    │   │
│  │      high = n                                                   │   │
│  │      WHILE low < high DO                                        │   │
│  │          mid = (low + high) / 2                                 │   │
│  │          IF arr[mid] < value THEN                               │   │
│  │              low = mid + 1                                      │   │
│  │          ELSE                                                   │   │
│  │              high = mid                                         │   │
│  │          ENDIF                                                  │   │
│  │      ENDWHILE                                                   │   │
│  │      RETURN low                                                 │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  arr = [1, 3, 5, 7, 9]                                          │   │
│  │  pos = findInsertPos(arr, 5, 6)  // pos = 3 (sebelum 7)        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Rangkuman

```
RINGKASAN CHAPTER 8

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEARCHING adalah proses mencari elemen dalam kumpulan data.          │
│                                                                         │
│  LINEAR SEARCH:                                                        │
│  • Cek satu per satu dari awal                                        │
│  • Data tidak perlu terurut                                           │
│  • Kompleksitas: O(n)                                                 │
│  • Cocok untuk data kecil atau tidak terurut                          │
│                                                                         │
│  BINARY SEARCH:                                                        │
│  • Divide and conquer, eliminasi setengah tiap langkah                │
│  • Data HARUS terurut                                                 │
│  • Kompleksitas: O(log n)                                             │
│  • Sangat efisien untuk data besar                                    │
│                                                                         │
│  PEMILIHAN:                                                            │
│  • Data kecil/tidak terurut → Linear Search                          │
│  • Data besar/terurut → Binary Search                                 │
│  • Pencarian berkali-kali → Sort dulu, lalu Binary Search            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Linear Search
1. Modifikasi linear search untuk mengembalikan SEMUA index yang cocok
2. Buat linear search yang mencari substring dalam array string

### Latihan 2: Binary Search
1. Implementasikan binary search untuk array descending
2. Cari elemen terkecil yang lebih besar atau sama dengan target (ceiling)
3. Cari elemen terbesar yang lebih kecil atau sama dengan target (floor)

### Latihan 3: Aplikasi
1. Buat fungsi `findPeak` untuk mencari elemen peak dalam array
2. Buat fungsi untuk mencari posisi rotasi dalam sorted rotated array

---

## 10. Referensi

1. Cormen et al. "Introduction to Algorithms." MIT Press.
2. Sedgewick & Wayne. "Algorithms." Addison-Wesley.
3. Knuth, Donald. "The Art of Computer Programming, Vol. 3: Sorting and Searching."

---

## 11. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Algoritma Sorting Dasar**
- Bubble Sort
- Selection Sort
- Insertion Sort
- Analisis dan perbandingan algoritma sorting
