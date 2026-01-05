# Array dan Matriks
**Persona:** Dr. Rudi Hartono, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 1
**Kode:** 01153
**SKS:** 4
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** array, matriks, indeks, elemen, traversal, multidimensi, operasi array

---

## 1. Pendahuluan

```
ARRAY DAN MATRIKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Array adalah struktur data yang menyimpan KUMPULAN ELEMEN             │
│  dengan TIPE SAMA dalam lokasi memori yang BERURUTAN.                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI:                                                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Array = Loker di Sekolah                                       │   │
│  │                                                                  │   │
│  │  ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐                     │   │
│  │  │ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │ 9 │  ← Nomor loker     │   │
│  │  ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤                     │   │
│  │  │ A │ B │ C │ D │ E │ F │ G │ H │ I │ J │  ← Isi loker       │   │
│  │  └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘                     │   │
│  │                                                                  │   │
│  │  • Semua loker ukurannya SAMA                                   │   │
│  │  • Setiap loker punya NOMOR UNIK (index)                        │   │
│  │  • Akses langsung dengan nomor loker                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami konsep array dan penggunaannya                      │   │
│  │ • Menguasai deklarasi dan inisialisasi array                   │   │
│  │ • Memahami operasi dasar pada array (CRUD)                     │   │
│  │ • Menguasai traversal array dengan loop                        │   │
│  │ • Memahami array 2D (matriks)                                  │   │
│  │ • Mampu mengimplementasikan algoritma sederhana dengan array   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Array 1 Dimensi

### 2.1 Konsep Dasar

```
KONSEP ARRAY 1D

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR ARRAY:                                                       │
│                                                                         │
│  nama_array = [nilai0, nilai1, nilai2, ..., nilaiN-1]                  │
│                                                                         │
│  Contoh: nilai = [85, 90, 78, 92, 88]                                  │
│                                                                         │
│           Index:   0     1     2     3     4                           │
│                  ┌─────┬─────┬─────┬─────┬─────┐                       │
│  nilai     =     │  85 │  90 │  78 │  92 │  88 │                       │
│                  └─────┴─────┴─────┴─────┴─────┘                       │
│                    ↑                       ↑                           │
│                  nilai[0]               nilai[4]                       │
│                  (elemen pertama)       (elemen terakhir)              │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Index dimulai dari 0 (zero-based indexing)                  │   │
│  │  • Elemen terakhir: array[length - 1]                          │   │
│  │  • Semua elemen bertipe sama                                   │   │
│  │  • Ukuran tetap (static) dalam beberapa bahasa                 │   │
│  │  • Akses elemen: O(1) - sangat cepat                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Deklarasi dan Inisialisasi

```
DEKLARASI DAN INISIALISASI ARRAY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Deklarasi dengan ukuran                                     │   │
│  │  DECLARE nilai[5] AS INTEGER                                    │   │
│  │                                                                  │   │
│  │  // Deklarasi dengan inisialisasi                               │   │
│  │  SET nilai = [85, 90, 78, 92, 88]                               │   │
│  │                                                                  │   │
│  │  // Akses elemen                                                │   │
│  │  PRINT nilai[0]    // Output: 85                                │   │
│  │  PRINT nilai[2]    // Output: 78                                │   │
│  │                                                                  │   │
│  │  // Ubah elemen                                                 │   │
│  │  nilai[2] = 80                                                  │   │
│  │  PRINT nilai[2]    // Output: 80                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH DALAM BERBAGAI BAHASA:                                         │
│                                                                         │
│  C/C++:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  int nilai[5];                      // Deklarasi saja           │   │
│  │  int nilai[5] = {85, 90, 78, 92, 88}; // Dengan inisialisasi   │   │
│  │  int nilai[] = {85, 90, 78, 92, 88};  // Ukuran otomatis       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Java:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  int[] nilai = new int[5];                                      │   │
│  │  int[] nilai = {85, 90, 78, 92, 88};                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Python:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  nilai = [85, 90, 78, 92, 88]                                   │   │
│  │  nilai = [0] * 5   # [0, 0, 0, 0, 0]                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Traversal Array

```
TRAVERSAL ARRAY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Traversal = mengunjungi setiap elemen array satu per satu            │
│                                                                         │
│  MENGGUNAKAN FOR LOOP:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  nilai = [85, 90, 78, 92, 88]                                   │   │
│  │  n = 5   // panjang array                                       │   │
│  │                                                                  │   │
│  │  // Cetak semua elemen                                          │   │
│  │  FOR i = 0 TO n-1                                               │   │
│  │      PRINT "nilai[" + i + "] = " + nilai[i]                     │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  // Output:                                                     │   │
│  │  // nilai[0] = 85                                               │   │
│  │  // nilai[1] = 90                                               │   │
│  │  // nilai[2] = 78                                               │   │
│  │  // nilai[3] = 92                                               │   │
│  │  // nilai[4] = 88                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRACE TRAVERSAL:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │           Index:   0     1     2     3     4                    │   │
│  │                  ┌─────┬─────┬─────┬─────┬─────┐                │   │
│  │  nilai     =     │  85 │  90 │  78 │  92 │  88 │                │   │
│  │                  └─────┴─────┴─────┴─────┴─────┘                │   │
│  │                    ↑                                            │   │
│  │                    i=0 (iterasi 1)                              │   │
│  │                                                                  │   │
│  │           Index:   0     1     2     3     4                    │   │
│  │                  ┌─────┬─────┬─────┬─────┬─────┐                │   │
│  │  nilai     =     │  85 │  90 │  78 │  92 │  88 │                │   │
│  │                  └─────┴─────┴─────┴─────┴─────┘                │   │
│  │                          ↑                                      │   │
│  │                          i=1 (iterasi 2)                        │   │
│  │                                                                  │   │
│  │  ... dan seterusnya sampai i=4                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Operasi Dasar Array

### 3.1 Input Elemen Array

```
INPUT ELEMEN ARRAY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  PRINT "Masukkan jumlah data: "                                 │   │
│  │  READ n                                                         │   │
│  │                                                                  │   │
│  │  DECLARE data[n] AS INTEGER                                     │   │
│  │                                                                  │   │
│  │  FOR i = 0 TO n-1                                               │   │
│  │      PRINT "Masukkan data ke-" + (i+1) + ": "                   │   │
│  │      READ data[i]                                               │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  // Tampilkan hasil                                             │   │
│  │  PRINT "Data yang dimasukkan:"                                  │   │
│  │  FOR i = 0 TO n-1                                               │   │
│  │      PRINT data[i]                                              │   │
│  │  ENDFOR                                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Mencari Nilai (Linear Search)

```
MENCARI NILAI DALAM ARRAY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION linearSearch(arr, n, target)                          │   │
│  │      FOR i = 0 TO n-1                                           │   │
│  │          IF arr[i] == target THEN                               │   │
│  │              RETURN i    // Ditemukan, return index             │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN -1   // Tidak ditemukan                             │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  // Penggunaan                                                  │   │
│  │  data = [5, 2, 8, 1, 9]                                         │   │
│  │  index = linearSearch(data, 5, 8)                               │   │
│  │                                                                  │   │
│  │  IF index != -1 THEN                                            │   │
│  │      PRINT "Ditemukan di index " + index                        │   │
│  │  ELSE                                                           │   │
│  │      PRINT "Tidak ditemukan"                                    │   │
│  │  ENDIF                                                          │   │
│  │  // Output: Ditemukan di index 2                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Mencari Nilai Maksimum dan Minimum

```
MENCARI MAX DAN MIN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENCARI MAKSIMUM:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION findMax(arr, n)                                       │   │
│  │      SET max = arr[0]                                           │   │
│  │      SET indexMax = 0                                           │   │
│  │                                                                  │   │
│  │      FOR i = 1 TO n-1                                           │   │
│  │          IF arr[i] > max THEN                                   │   │
│  │              max = arr[i]                                       │   │
│  │              indexMax = i                                       │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │                                                                  │   │
│  │      RETURN max, indexMax                                       │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENCARI MINIMUM:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION findMin(arr, n)                                       │   │
│  │      SET min = arr[0]                                           │   │
│  │      SET indexMin = 0                                           │   │
│  │                                                                  │   │
│  │      FOR i = 1 TO n-1                                           │   │
│  │          IF arr[i] < min THEN                                   │   │
│  │              min = arr[i]                                       │   │
│  │              indexMin = i                                       │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │                                                                  │   │
│  │      RETURN min, indexMin                                       │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  data = [45, 78, 23, 92, 56]                                    │   │
│  │                                                                  │   │
│  │  max, iMax = findMax(data, 5)  // max=92, iMax=3               │   │
│  │  min, iMin = findMin(data, 5)  // min=23, iMin=2               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.4 Menghitung Jumlah dan Rata-rata

```
JUMLAH DAN RATA-RATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION sumAndAverage(arr, n)                                 │   │
│  │      SET total = 0                                              │   │
│  │                                                                  │   │
│  │      FOR i = 0 TO n-1                                           │   │
│  │          total = total + arr[i]                                 │   │
│  │      ENDFOR                                                     │   │
│  │                                                                  │   │
│  │      SET average = total / n                                    │   │
│  │      RETURN total, average                                      │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  // Contoh                                                      │   │
│  │  nilai = [85, 90, 78, 92, 88]                                   │   │
│  │  total, rata = sumAndAverage(nilai, 5)                          │   │
│  │                                                                  │   │
│  │  PRINT "Total: " + total      // 433                           │   │
│  │  PRINT "Rata-rata: " + rata   // 86.6                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.5 Insert dan Delete Elemen

```
INSERT DAN DELETE ELEMEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INSERT DI POSISI TERTENTU:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Insert nilai 100 di index 2                                 │   │
│  │  // arr = [10, 20, 30, 40, 50], n = 5                           │   │
│  │  // Hasil: [10, 20, 100, 30, 40, 50], n = 6                     │   │
│  │                                                                  │   │
│  │  FUNCTION insertAt(arr, n, pos, value)                          │   │
│  │      // Geser elemen dari belakang                              │   │
│  │      FOR i = n-1 TO pos STEP -1                                 │   │
│  │          arr[i+1] = arr[i]                                      │   │
│  │      ENDFOR                                                     │   │
│  │                                                                  │   │
│  │      // Insert nilai baru                                       │   │
│  │      arr[pos] = value                                           │   │
│  │      n = n + 1                                                  │   │
│  │                                                                  │   │
│  │      RETURN arr, n                                              │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI INSERT:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SEBELUM: [10, 20, 30, 40, 50, _ ]                              │   │
│  │                   ↑ insert 100 di sini                          │   │
│  │                                                                  │   │
│  │  STEP 1: [10, 20, 30, 40, 50, 50]  (50 geser)                  │   │
│  │  STEP 2: [10, 20, 30, 40, 40, 50]  (40 geser)                  │   │
│  │  STEP 3: [10, 20, 30, 30, 40, 50]  (30 geser)                  │   │
│  │  STEP 4: [10, 20, 100, 30, 40, 50] (insert 100)                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DELETE DI POSISI TERTENTU:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Delete elemen di index 2                                    │   │
│  │  // arr = [10, 20, 30, 40, 50], n = 5                           │   │
│  │  // Hasil: [10, 20, 40, 50], n = 4                              │   │
│  │                                                                  │   │
│  │  FUNCTION deleteAt(arr, n, pos)                                 │   │
│  │      // Geser elemen ke kiri                                    │   │
│  │      FOR i = pos TO n-2                                         │   │
│  │          arr[i] = arr[i+1]                                      │   │
│  │      ENDFOR                                                     │   │
│  │                                                                  │   │
│  │      n = n - 1                                                  │   │
│  │      RETURN arr, n                                              │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Array 2 Dimensi (Matriks)

### 4.1 Konsep Matriks

```
ARRAY 2 DIMENSI (MATRIKS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Matriks adalah array dengan 2 dimensi: BARIS dan KOLOM                │
│                                                                         │
│  VISUALISASI:                                                          │
│                                                                         │
│           Kolom →    0     1     2     3                               │
│                  ┌─────┬─────┬─────┬─────┐                             │
│     Baris 0  →   │  1  │  2  │  3  │  4  │                             │
│                  ├─────┼─────┼─────┼─────┤                             │
│     Baris 1  →   │  5  │  6  │  7  │  8  │                             │
│                  ├─────┼─────┼─────┼─────┤                             │
│     Baris 2  →   │  9  │ 10  │ 11  │ 12  │                             │
│                  └─────┴─────┴─────┴─────┘                             │
│                                                                         │
│  Matriks M ini adalah 3×4 (3 baris, 4 kolom)                           │
│                                                                         │
│  AKSES ELEMEN:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  M[0][0] = 1    M[0][1] = 2    M[0][2] = 3    M[0][3] = 4       │   │
│  │  M[1][0] = 5    M[1][1] = 6    M[1][2] = 7    M[1][3] = 8       │   │
│  │  M[2][0] = 9    M[2][1] = 10   M[2][2] = 11   M[2][3] = 12      │   │
│  │                                                                  │   │
│  │  Format: namaArray[baris][kolom]                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Deklarasi dan Inisialisasi Matriks

```
DEKLARASI MATRIKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Deklarasi matriks 3x4                                       │   │
│  │  DECLARE M[3][4] AS INTEGER                                     │   │
│  │                                                                  │   │
│  │  // Inisialisasi langsung                                       │   │
│  │  M = [                                                          │   │
│  │      [1, 2, 3, 4],                                              │   │
│  │      [5, 6, 7, 8],                                              │   │
│  │      [9, 10, 11, 12]                                            │   │
│  │  ]                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BAHASA PEMROGRAMAN:                                                   │
│                                                                         │
│  C/C++:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  int M[3][4] = {                                                │   │
│  │      {1, 2, 3, 4},                                              │   │
│  │      {5, 6, 7, 8},                                              │   │
│  │      {9, 10, 11, 12}                                            │   │
│  │  };                                                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Python:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  M = [                                                          │   │
│  │      [1, 2, 3, 4],                                              │   │
│  │      [5, 6, 7, 8],                                              │   │
│  │      [9, 10, 11, 12]                                            │   │
│  │  ]                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Traversal Matriks

```
TRAVERSAL MATRIKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGGUNAKAN NESTED LOOP:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  M = [                                                          │   │
│  │      [1, 2, 3],                                                 │   │
│  │      [4, 5, 6],                                                 │   │
│  │      [7, 8, 9]                                                  │   │
│  │  ]                                                              │   │
│  │  baris = 3                                                      │   │
│  │  kolom = 3                                                      │   │
│  │                                                                  │   │
│  │  // Cetak matriks                                               │   │
│  │  FOR i = 0 TO baris-1                                           │   │
│  │      FOR j = 0 TO kolom-1                                       │   │
│  │          PRINT M[i][j] + " "                                    │   │
│  │      ENDFOR                                                     │   │
│  │      PRINT newline                                              │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  // Output:                                                     │   │
│  │  // 1 2 3                                                       │   │
│  │  // 4 5 6                                                       │   │
│  │  // 7 8 9                                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRACE TRAVERSAL:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  i=0, j=0 → M[0][0] = 1                                        │   │
│  │  i=0, j=1 → M[0][1] = 2                                        │   │
│  │  i=0, j=2 → M[0][2] = 3     → Baris 1 selesai                  │   │
│  │  i=1, j=0 → M[1][0] = 4                                        │   │
│  │  i=1, j=1 → M[1][1] = 5                                        │   │
│  │  i=1, j=2 → M[1][2] = 6     → Baris 2 selesai                  │   │
│  │  i=2, j=0 → M[2][0] = 7                                        │   │
│  │  i=2, j=1 → M[2][1] = 8                                        │   │
│  │  i=2, j=2 → M[2][2] = 9     → Baris 3 selesai                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.4 Operasi Matriks

```
OPERASI MATRIKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PENJUMLAHAN MATRIKS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // C = A + B (ukuran harus sama)                               │   │
│  │  FOR i = 0 TO baris-1                                           │   │
│  │      FOR j = 0 TO kolom-1                                       │   │
│  │          C[i][j] = A[i][j] + B[i][j]                            │   │
│  │      ENDFOR                                                     │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  A = [1, 2]    B = [5, 6]    C = [6, 8]                        │   │
│  │      [3, 4]        [7, 8]        [10, 12]                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRANSPOSE MATRIKS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Tukar baris menjadi kolom                                   │   │
│  │  // T[j][i] = M[i][j]                                           │   │
│  │                                                                  │   │
│  │  FOR i = 0 TO baris-1                                           │   │
│  │      FOR j = 0 TO kolom-1                                       │   │
│  │          T[j][i] = M[i][j]                                      │   │
│  │      ENDFOR                                                     │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  M = [1, 2, 3]    T = [1, 4]                                   │   │
│  │      [4, 5, 6]        [2, 5]                                   │   │
│  │                       [3, 6]                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JUMLAH DIAGONAL:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Untuk matriks persegi (n x n)                               │   │
│  │  total = 0                                                      │   │
│  │  FOR i = 0 TO n-1                                               │   │
│  │      total = total + M[i][i]   // Diagonal utama               │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  M = [1, 2, 3]                                                  │   │
│  │      [4, 5, 6]    Diagonal: 1 + 5 + 9 = 15                     │   │
│  │      [7, 8, 9]                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Contoh Aplikasi Array

```
CONTOH: SISTEM NILAI MAHASISWA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  BEGIN                                                          │   │
│  │      PRINT "=== SISTEM NILAI MAHASISWA ==="                     │   │
│  │      PRINT "Masukkan jumlah mahasiswa: "                        │   │
│  │      READ n                                                     │   │
│  │                                                                  │   │
│  │      DECLARE nama[n] AS STRING                                  │   │
│  │      DECLARE nilai[n] AS FLOAT                                  │   │
│  │                                                                  │   │
│  │      // Input data                                              │   │
│  │      FOR i = 0 TO n-1                                           │   │
│  │          PRINT "Nama mahasiswa " + (i+1) + ": "                 │   │
│  │          READ nama[i]                                           │   │
│  │          PRINT "Nilai: "                                        │   │
│  │          READ nilai[i]                                          │   │
│  │      ENDFOR                                                     │   │
│  │                                                                  │   │
│  │      // Hitung statistik                                        │   │
│  │      total = 0                                                  │   │
│  │      max = nilai[0]                                             │   │
│  │      min = nilai[0]                                             │   │
│  │      iMax = 0                                                   │   │
│  │      iMin = 0                                                   │   │
│  │                                                                  │   │
│  │      FOR i = 0 TO n-1                                           │   │
│  │          total = total + nilai[i]                               │   │
│  │          IF nilai[i] > max THEN                                 │   │
│  │              max = nilai[i]                                     │   │
│  │              iMax = i                                           │   │
│  │          ENDIF                                                  │   │
│  │          IF nilai[i] < min THEN                                 │   │
│  │              min = nilai[i]                                     │   │
│  │              iMin = i                                           │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │                                                                  │   │
│  │      rata = total / n                                           │   │
│  │                                                                  │   │
│  │      // Output hasil                                            │   │
│  │      PRINT ""                                                   │   │
│  │      PRINT "=== HASIL ==="                                      │   │
│  │      PRINT "Rata-rata: " + rata                                 │   │
│  │      PRINT "Tertinggi: " + nama[iMax] + " (" + max + ")"        │   │
│  │      PRINT "Terendah: " + nama[iMin] + " (" + min + ")"         │   │
│  │  END                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Common Mistakes

| Kesalahan | Penjelasan | Solusi |
|-----------|------------|--------|
| `arr[n]` untuk array berisi n elemen | Index terakhir adalah `n-1` | Gunakan `arr[n-1]` |
| Tidak inisialisasi array | Nilai sampah/random | Inisialisasi dengan 0 atau nilai default |
| Loop `i <= n` untuk array[n] | Index out of bounds | Gunakan `i < n` atau `i <= n-1` |
| Lupa ukuran array | Akses di luar batas | Simpan panjang array dalam variabel |

---

## 7. Rangkuman

```
RINGKASAN CHAPTER 5

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ARRAY adalah struktur data untuk menyimpan kumpulan elemen            │
│  bertipe sama dalam lokasi memori berurutan.                           │
│                                                                         │
│  KARAKTERISTIK:                                                        │
│  • Index dimulai dari 0                                               │
│  • Akses elemen O(1) - langsung                                       │
│  • Ukuran tetap (static array)                                        │
│                                                                         │
│  OPERASI DASAR:                                                        │
│  • Traversal: kunjungi semua elemen                                   │
│  • Search: cari elemen (linear search)                                │
│  • Min/Max: cari nilai terkecil/terbesar                              │
│  • Sum/Average: hitung total dan rata-rata                            │
│  • Insert/Delete: tambah/hapus elemen                                 │
│                                                                         │
│  ARRAY 2D (MATRIKS):                                                   │
│  • Akses: array[baris][kolom]                                         │
│  • Traversal: nested loop                                             │
│  • Operasi: penjumlahan, transpose, diagonal                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Latihan

### Latihan 1: Array 1D
1. Buat program untuk membalik urutan array (reverse)
2. Hitung berapa kali suatu nilai muncul dalam array
3. Gabungkan 2 array menjadi 1 (merge)

### Latihan 2: Matriks
1. Input matriks 3×3 dan cetak transpose-nya
2. Hitung jumlah semua elemen matriks
3. Cek apakah matriks adalah matriks identitas

---

## 9. Referensi

1. Cormen et al. "Introduction to Algorithms." MIT Press.
2. Sedgewick & Wayne. "Algorithms." Addison-Wesley.
3. Weiss, Mark Allen. "Data Structures and Algorithm Analysis."

---

## 10. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Fungsi dan Prosedur**
- Konsep modularisasi
- Deklarasi fungsi
- Parameter dan return value
- Scope variabel
- Call by value vs call by reference
