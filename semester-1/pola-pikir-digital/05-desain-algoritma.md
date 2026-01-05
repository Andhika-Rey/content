# Desain Algoritma
**Persona:** Dr. Andi Wijaya, S.Kom., M.Cs.
**Mata Kuliah:** Pola Pikir Digital
**Kode:** 01151
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Fundamental
**Keywords:** algoritma, algorithm, flowchart, pseudocode, problem solving, computational thinking

---

## 1. Pendahuluan

```
DESAIN ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Algoritma adalah pilar keempat Computational Thinking - serangkaian  │
│  langkah-langkah terstruktur dan sistematis untuk menyelesaikan       │
│  masalah atau mencapai tujuan tertentu.                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "An algorithm must be seen to be believed."                           │
│                                              - Donald Knuth            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA ALGORITMA PENTING?                                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Fondasi dari semua program komputer                           │   │
│  │ • Memberikan solusi yang sistematis dan repeatable              │   │
│  │ • Dapat diotomasi dan dieksekusi oleh mesin                     │   │
│  │ • Memungkinkan analisis efisiensi solusi                        │   │
│  │ • Dapat dikomunikasikan dengan jelas ke orang lain              │   │
│  │ • Berlaku universal (bahasa apapun, platform apapun)            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Karakteristik Algoritma

### 2.1 Lima Karakteristik Utama

```
KARAKTERISTIK ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Algoritma yang baik harus memenuhi 5 karakteristik berikut:           │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. FINITENESS (Keterbatasan)                                   │   │
│  │     ────────────────────────                                     │   │
│  │     • Algoritma HARUS berhenti setelah sejumlah langkah        │   │
│  │     • Tidak boleh berjalan selamanya (infinite loop)            │   │
│  │     • Ada titik mulai dan titik selesai yang jelas              │   │
│  │                                                                  │   │
│  │     ❌ BURUK: while(true) { ... }  (tidak pernah berhenti)      │   │
│  │     ✓ BAIK:  for(i=0; i<10; i++) { ... }  (berhenti di 10)     │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  2. DEFINITENESS (Kejelasan)                                    │   │
│  │     ────────────────────────                                     │   │
│  │     • Setiap langkah harus jelas dan tidak ambigu               │   │
│  │     • Tidak ada interpretasi ganda                               │   │
│  │     • Bisa dipahami dengan cara yang sama oleh semua orang     │   │
│  │                                                                  │   │
│  │     ❌ BURUK: "Tambahkan sedikit garam"                         │   │
│  │     ✓ BAIK:  "Tambahkan 1 sendok teh garam"                    │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  3. INPUT (Masukan)                                              │   │
│  │     ────────────────────────                                     │   │
│  │     • Algoritma menerima nol atau lebih input                   │   │
│  │     • Input harus terdefinisi dengan jelas tipe dan formatnya  │   │
│  │                                                                  │   │
│  │     Contoh: fungsi sort(array) - input adalah array            │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  4. OUTPUT (Keluaran)                                            │   │
│  │     ────────────────────────                                     │   │
│  │     • Algoritma menghasilkan satu atau lebih output             │   │
│  │     • Output harus terdefinisi dengan jelas                     │   │
│  │                                                                  │   │
│  │     Contoh: sort(array) menghasilkan array yang terurut        │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  5. EFFECTIVENESS (Efektivitas)                                  │   │
│  │     ────────────────────────                                     │   │
│  │     • Setiap langkah dapat dilakukan dalam waktu terbatas      │   │
│  │     • Langkah harus cukup sederhana untuk dieksekusi           │   │
│  │     • Dapat dilakukan dengan sumber daya yang ada              │   │
│  │                                                                  │   │
│  │     ❌ BURUK: "Hitung semua bilangan prima" (infinite)          │   │
│  │     ✓ BAIK:  "Hitung bilangan prima dari 1 sampai 100"         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Kriteria Kualitas Algoritma

| Kriteria | Deskripsi | Contoh |
|----------|-----------|--------|
| **Correctness** | Menghasilkan output yang benar | Sort menghasilkan urutan benar |
| **Efficiency** | Menggunakan sumber daya minimal | O(n log n) vs O(n²) |
| **Readability** | Mudah dibaca dan dipahami | Nama variabel deskriptif |
| **Robustness** | Menangani edge cases dengan baik | Handle empty array |
| **Maintainability** | Mudah dimodifikasi | Modular, documented |

---

## 3. Representasi Algoritma

### 3.1 Jenis Representasi

```
CARA MEREPRESENTASIKAN ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐   │
│  │ NATURAL LANGUAGE │   │   PSEUDOCODE     │   │    FLOWCHART     │   │
│  │  (Bahasa Alami)  │   │   (Kode Semu)    │   │     (Diagram)    │   │
│  └────────┬─────────┘   └────────┬─────────┘   └────────┬─────────┘   │
│           │                      │                      │             │
│           ▼                      ▼                      ▼             │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  Langkah mencari      FUNCTION findMax(arr)       ┌─────────┐    │ │
│  │  nilai maksimum:        max = arr[0]              │  Start  │    │ │
│  │                         FOR each item in arr      └────┬────┘    │ │
│  │  1. Ambil elemen          IF item > max                │         │ │
│  │     pertama sebagai         max = item            ┌────▼────┐    │ │
│  │     nilai maksimum        ENDIF                   │max=arr[0]│   │ │
│  │  2. Untuk setiap         ENDFOR                   └────┬────┘    │ │
│  │     elemen, jika         RETURN max                    │         │ │
│  │     lebih besar,                                  ┌────▼────┐    │ │
│  │     jadikan maksimum                              │  Loop   │    │ │
│  │  3. Kembalikan                                    └────┬────┘    │ │
│  │     nilai maksimum                                     │         │ │
│  │                                                   ┌────▼────┐    │ │
│  │                                                   │  End    │    │ │
│  │                                                   └─────────┘    │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  KAPAN MENGGUNAKAN?                                                    │
│                                                                         │
│  Natural Language: Diskusi awal, dokumentasi untuk non-teknis         │
│  Pseudocode: Perencanaan detail sebelum coding                         │
│  Flowchart: Visualisasi alur, presentasi, dokumentasi                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Flowchart

### 4.1 Simbol-simbol Flowchart

```
SIMBOL FLOWCHART

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SIMBOL DASAR:                                                         │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   ╭──────────╮                                                  │   │
│  │   │  START   │    TERMINAL - Awal/Akhir program                 │   │
│  │   ╰──────────╯    (Rounded rectangle/oval)                      │   │
│  │                                                                  │   │
│  │   ┌──────────┐                                                  │   │
│  │   │ Process  │    PROCESS - Proses/kalkulasi                    │   │
│  │   └──────────┘    (Rectangle)                                   │   │
│  │                                                                  │   │
│  │   ╱╲                                                            │   │
│  │  ╱  ╲                                                           │   │
│  │ ╱ ?? ╲           DECISION - Percabangan/kondisi                 │   │
│  │ ╲    ╱           (Diamond/rhombus)                              │   │
│  │  ╲  ╱                                                           │   │
│  │   ╲╱                                                            │   │
│  │                                                                  │   │
│  │  ╱────────╲                                                     │   │
│  │ ╱          ╲     INPUT/OUTPUT - Masukan/keluaran                │   │
│  │ ╲          ╱     (Parallelogram)                                │   │
│  │  ╲────────╱                                                     │   │
│  │                                                                  │   │
│  │       │                                                          │   │
│  │       ▼          ARROW - Arah alur                              │   │
│  │       │          (Line with arrowhead)                          │   │
│  │                                                                  │   │
│  │       ○          CONNECTOR - Penghubung halaman                 │   │
│  │                  (Small circle)                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Flowchart: Menghitung Luas Persegi Panjang

```
FLOWCHART: MENGHITUNG LUAS PERSEGI PANJANG

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                          ╭───────────────╮                             │
│                          │     START     │                             │
│                          ╰───────┬───────╯                             │
│                                  │                                      │
│                                  ▼                                      │
│                         ╱─────────────────╲                            │
│                        ╱ Input: panjang,   ╲                           │
│                        ╲       lebar       ╱                           │
│                         ╲─────────────────╱                            │
│                                  │                                      │
│                                  ▼                                      │
│                         ┌─────────────────┐                            │
│                         │ luas = panjang  │                            │
│                         │      × lebar    │                            │
│                         └────────┬────────┘                            │
│                                  │                                      │
│                                  ▼                                      │
│                         ╱─────────────────╲                            │
│                        ╱  Output: luas     ╲                           │
│                        ╲                   ╱                           │
│                         ╲─────────────────╱                            │
│                                  │                                      │
│                                  ▼                                      │
│                          ╭───────────────╮                             │
│                          │      END      │                             │
│                          ╰───────────────╯                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Contoh Flowchart: Menentukan Bilangan Genap/Ganjil

```
FLOWCHART: GENAP ATAU GANJIL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                          ╭───────────────╮                             │
│                          │     START     │                             │
│                          ╰───────┬───────╯                             │
│                                  │                                      │
│                                  ▼                                      │
│                         ╱─────────────────╲                            │
│                        ╱  Input: bilangan  ╲                           │
│                        ╲                   ╱                           │
│                         ╲─────────────────╱                            │
│                                  │                                      │
│                                  ▼                                      │
│                              ╱──────╲                                  │
│                             ╱bilangan╲                                 │
│                            ╱  mod 2   ╲                                │
│                           ╱   == 0?    ╲                               │
│                           ╲            ╱                               │
│                            ╲          ╱                                │
│                             ╲        ╱                                 │
│                              ╲──────╱                                  │
│                         Ya /          \ Tidak                          │
│                           /            \                               │
│                          ▼              ▼                              │
│                 ╱─────────────╲  ╱─────────────╲                       │
│                ╱Output: GENAP  ╲╱Output: GANJIL ╲                      │
│                ╲               ╱╲               ╱                      │
│                 ╲─────────────╱  ╲─────────────╱                       │
│                          \            /                                │
│                           \          /                                 │
│                            ▼        ▼                                  │
│                          ╭───────────────╮                             │
│                          │      END      │                             │
│                          ╰───────────────╯                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Pseudocode

### 5.1 Aturan Penulisan

```
ATURAN PSEUDOCODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Pseudocode adalah kode semu yang menggambarkan algoritma dalam        │
│  format yang mirip bahasa pemrograman tapi lebih mudah dibaca.         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRUKTUR DASAR:                                                       │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // 1. SEQUENCE (Urutan)                                        │   │
│  │  statement1                                                      │   │
│  │  statement2                                                      │   │
│  │  statement3                                                      │   │
│  │                                                                  │   │
│  │  // 2. SELECTION (Percabangan)                                  │   │
│  │  IF condition THEN                                               │   │
│  │      statements                                                  │   │
│  │  ELSE                                                            │   │
│  │      other_statements                                            │   │
│  │  ENDIF                                                           │   │
│  │                                                                  │   │
│  │  // 3. ITERATION (Perulangan)                                   │   │
│  │  WHILE condition DO                                              │   │
│  │      statements                                                  │   │
│  │  ENDWHILE                                                        │   │
│  │                                                                  │   │
│  │  FOR variable FROM start TO end DO                              │   │
│  │      statements                                                  │   │
│  │  ENDFOR                                                          │   │
│  │                                                                  │   │
│  │  // 4. FUNCTION                                                  │   │
│  │  FUNCTION functionName(parameters)                               │   │
│  │      statements                                                  │   │
│  │      RETURN value                                                │   │
│  │  ENDFUNCTION                                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEYWORD UMUM:                                                         │
│  INPUT, OUTPUT, PRINT, READ, SET, IF, THEN, ELSE, ENDIF,              │
│  WHILE, DO, ENDWHILE, FOR, TO, ENDFOR, FUNCTION, RETURN               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Contoh Pseudocode

```
CONTOH PSEUDOCODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH 1: Menghitung Faktorial                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION faktorial(n)                                          │   │
│  │      IF n <= 1 THEN                                             │   │
│  │          RETURN 1                                               │   │
│  │      ENDIF                                                      │   │
│  │      SET result = 1                                             │   │
│  │      FOR i FROM 2 TO n DO                                       │   │
│  │          result = result * i                                    │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN result                                              │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Mencari Nilai Maksimum dalam Array                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION findMax(array)                                        │   │
│  │      IF length(array) == 0 THEN                                 │   │
│  │          RETURN null                                            │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      SET max = array[0]                                         │   │
│  │                                                                  │   │
│  │      FOR i FROM 1 TO length(array)-1 DO                         │   │
│  │          IF array[i] > max THEN                                 │   │
│  │              max = array[i]                                     │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │                                                                  │   │
│  │      RETURN max                                                 │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 3: Menghitung Rata-rata                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION hitungRataRata(array)                                 │   │
│  │      IF length(array) == 0 THEN                                 │   │
│  │          RETURN 0                                               │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      SET total = 0                                              │   │
│  │      FOR each item IN array DO                                  │   │
│  │          total = total + item                                   │   │
│  │      ENDFOR                                                     │   │
│  │                                                                  │   │
│  │      RETURN total / length(array)                               │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Struktur Kontrol

### 6.1 Sequential (Sekuensial)

```
SEQUENTIAL STRUCTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Eksekusi berjalan dari atas ke bawah, satu per satu.                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       ┌───────────┐                                             │   │
│  │       │Statement 1│                                             │   │
│  │       └─────┬─────┘                                             │   │
│  │             │                                                    │   │
│  │             ▼                                                    │   │
│  │       ┌───────────┐                                             │   │
│  │       │Statement 2│                                             │   │
│  │       └─────┬─────┘                                             │   │
│  │             │                                                    │   │
│  │             ▼                                                    │   │
│  │       ┌───────────┐                                             │   │
│  │       │Statement 3│                                             │   │
│  │       └───────────┘                                             │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  ─────────                                                      │   │
│  │  INPUT nama                    // Step 1                        │   │
│  │  INPUT umur                    // Step 2                        │   │
│  │  tahun_lahir = 2024 - umur     // Step 3                       │   │
│  │  PRINT "Halo " + nama          // Step 4                        │   │
│  │  PRINT "Lahir tahun " + tahun_lahir  // Step 5                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Selection (Percabangan)

```
SELECTION STRUCTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. IF-THEN (Satu Pilihan)                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                  ╱╲                                              │   │
│  │                 ╱  ╲                                             │   │
│  │                ╱    ╲         IF nilai >= 60 THEN               │   │
│  │               ╱ cond? ╲           PRINT "Lulus"                 │   │
│  │               ╲      ╱        ENDIF                             │   │
│  │                ╲    ╱                                            │   │
│  │                 ╲  ╱                                             │   │
│  │           Ya     ╲╱     Tidak                                   │   │
│  │           │              │                                       │   │
│  │           ▼              │                                       │   │
│  │     ┌──────────┐         │                                       │   │
│  │     │ Action   │         │                                       │   │
│  │     └────┬─────┘         │                                       │   │
│  │          └───────────────┘                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. IF-THEN-ELSE (Dua Pilihan)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                  ╱╲                                              │   │
│  │                 ╱  ╲                                             │   │
│  │           Ya   ╱    ╲   Tidak     IF umur >= 17 THEN            │   │
│  │           ┌───/cond? \───┐           PRINT "Boleh SIM"          │   │
│  │           │   ╲      ╱   │        ELSE                          │   │
│  │           ▼    ╲    ╱    ▼           PRINT "Belum boleh"        │   │
│  │     ┌──────────┐╲  ╱┌──────────┐  ENDIF                         │   │
│  │     │ Action A │ ╲╱ │ Action B │                                │   │
│  │     └────┬─────┘    └─────┬────┘                                │   │
│  │          └────────┬───────┘                                      │   │
│  │                   ▼                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. IF-ELSEIF-ELSE (Banyak Pilihan)                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  IF nilai >= 85 THEN                                            │   │
│  │      grade = "A"                                                │   │
│  │  ELSEIF nilai >= 70 THEN                                        │   │
│  │      grade = "B"                                                │   │
│  │  ELSEIF nilai >= 55 THEN                                        │   │
│  │      grade = "C"                                                │   │
│  │  ELSE                                                           │   │
│  │      grade = "D"                                                │   │
│  │  ENDIF                                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.3 Iteration (Perulangan)

```
ITERATION STRUCTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. WHILE LOOP (Perulangan dengan kondisi di awal)                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         ┌────────────────┐                                      │   │
│  │         │                │         count = 1                    │   │
│  │         ▼                │         WHILE count <= 5 DO          │   │
│  │       ╱╲                 │             PRINT count              │   │
│  │      ╱  ╲                │             count = count + 1        │   │
│  │     ╱cond╲  Tidak        │         ENDWHILE                     │   │
│  │     ╲ ?  ╱ ─────────▶ Exit                                     │   │
│  │      ╲  ╱                │         Output: 1 2 3 4 5            │   │
│  │       ╲╱                 │                                      │   │
│  │        │ Ya              │                                      │   │
│  │        ▼                 │                                      │   │
│  │   ┌─────────┐            │                                      │   │
│  │   │  Body   │────────────┘                                      │   │
│  │   └─────────┘                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. FOR LOOP (Perulangan dengan counter)                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FOR i FROM 1 TO 5 DO              // Iterasi: 1, 2, 3, 4, 5   │   │
│  │      PRINT i * i                   // Output: 1, 4, 9, 16, 25  │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  FOR each item IN [10, 20, 30] DO  // Iterasi: setiap elemen   │   │
│  │      PRINT item                     // Output: 10, 20, 30      │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. DO-WHILE (Perulangan dengan kondisi di akhir)                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────┐              DO                                    │   │
│  │  │  Body   │                  INPUT password                    │   │
│  │  └────┬────┘              WHILE password != "secret"            │   │
│  │       │                                                         │   │
│  │       ▼                   // Body dieksekusi minimal 1x         │   │
│  │     ╱╲                                                          │   │
│  │    ╱  ╲  Ya                                                     │   │
│  │   ╱cond╲ ────┐                                                  │   │
│  │   ╲ ?  ╱     │                                                  │   │
│  │    ╲  ╱      │                                                  │   │
│  │     ╲╱       │                                                  │   │
│  │      │ Tidak │                                                  │   │
│  │      ▼       │                                                  │   │
│  │    Exit ◀────┘                                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Algoritma Dasar

### 7.1 Algoritma Pencarian

```
ALGORITMA PENCARIAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. LINEAR SEARCH (Pencarian Berurutan)                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNCTION linearSearch(array, target)                           │   │
│  │      FOR i FROM 0 TO length(array)-1 DO                         │   │
│  │          IF array[i] == target THEN                             │   │
│  │              RETURN i        // Ditemukan di index i            │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN -1               // Tidak ditemukan                 │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  Contoh: Cari 7 dalam [3, 5, 7, 9, 11]                         │   │
│  │  Langkah: 3≠7, 5≠7, 7=7 ✓ → Return index 2                     │   │
│  │  Kompleksitas: O(n)                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. BINARY SEARCH (Pencarian Biner) - Array harus terurut!            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNCTION binarySearch(array, target)                           │   │
│  │      left = 0                                                   │   │
│  │      right = length(array) - 1                                  │   │
│  │                                                                  │   │
│  │      WHILE left <= right DO                                     │   │
│  │          mid = (left + right) / 2                               │   │
│  │                                                                  │   │
│  │          IF array[mid] == target THEN                           │   │
│  │              RETURN mid                                         │   │
│  │          ELSEIF array[mid] < target THEN                        │   │
│  │              left = mid + 1    // Cari di kanan                │   │
│  │          ELSE                                                   │   │
│  │              right = mid - 1   // Cari di kiri                 │   │
│  │          ENDIF                                                  │   │
│  │      ENDWHILE                                                   │   │
│  │      RETURN -1                                                  │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  Kompleksitas: O(log n) - Jauh lebih cepat!                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Algoritma Pengurutan (Sorting)

```
ALGORITMA SORTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BUBBLE SORT                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNCTION bubbleSort(array)                                     │   │
│  │      n = length(array)                                          │   │
│  │      FOR i FROM 0 TO n-1 DO                                     │   │
│  │          FOR j FROM 0 TO n-i-2 DO                               │   │
│  │              IF array[j] > array[j+1] THEN                      │   │
│  │                  // Swap                                        │   │
│  │                  temp = array[j]                                │   │
│  │                  array[j] = array[j+1]                          │   │
│  │                  array[j+1] = temp                              │   │
│  │              ENDIF                                              │   │
│  │          ENDFOR                                                 │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN array                                               │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  Visualisasi [5, 3, 8, 1]:                                      │   │
│  │  Pass 1: [3,5,8,1] → [3,5,8,1] → [3,5,1,8]                     │   │
│  │  Pass 2: [3,5,1,8] → [3,1,5,8]                                  │   │
│  │  Pass 3: [1,3,5,8] ✓                                            │   │
│  │                                                                  │   │
│  │  Kompleksitas: O(n²)                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Studi Kasus

### 8.1 Studi Kasus: Sistem Login

```
STUDI KASUS: ALGORITMA SISTEM LOGIN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNCTION login()                                               │   │
│  │      SET max_attempts = 3                                       │   │
│  │      SET attempts = 0                                           │   │
│  │                                                                  │   │
│  │      WHILE attempts < max_attempts DO                           │   │
│  │          INPUT username                                         │   │
│  │          INPUT password                                         │   │
│  │                                                                  │   │
│  │          IF validateCredentials(username, password) THEN        │   │
│  │              PRINT "Login berhasil!"                            │   │
│  │              createSession(username)                            │   │
│  │              RETURN true                                        │   │
│  │          ELSE                                                   │   │
│  │              attempts = attempts + 1                            │   │
│  │              remaining = max_attempts - attempts                │   │
│  │              PRINT "Login gagal. Sisa percobaan: " + remaining │   │
│  │          ENDIF                                                  │   │
│  │      ENDWHILE                                                   │   │
│  │                                                                  │   │
│  │      PRINT "Akun terkunci. Hubungi admin."                     │   │
│  │      lockAccount(username)                                      │   │
│  │      RETURN false                                               │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  FUNCTION validateCredentials(username, password)               │   │
│  │      user = findUserByUsername(username)                        │   │
│  │      IF user == null THEN                                       │   │
│  │          RETURN false                                           │   │
│  │      ENDIF                                                      │   │
│  │      RETURN hashPassword(password) == user.passwordHash        │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Tips Merancang Algoritma

### 9.1 Checklist

| No | Langkah | Pertanyaan |
|----|---------|------------|
| 1 | **Understand** | Apa masalahnya? Apa input/output? |
| 2 | **Plan** | Bagaimana langkah-langkahnya? |
| 3 | **Pseudocode** | Tulis dalam bentuk pseudocode |
| 4 | **Trace** | Jalankan manual dengan contoh |
| 5 | **Edge Cases** | Bagaimana jika input kosong/ekstrem? |
| 6 | **Optimize** | Bisa lebih efisien? |
| 7 | **Document** | Sudah jelas untuk orang lain? |

---

## 10. Rangkuman

```
RINGKASAN DESAIN ALGORITMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DEFINISI                                                           │
│     • Langkah-langkah sistematis untuk menyelesaikan masalah          │
│     • Pilar keempat Computational Thinking                            │
│                                                                         │
│  2. KARAKTERISTIK                                                      │
│     • Finite, Definite, Input, Output, Effective                      │
│                                                                         │
│  3. REPRESENTASI                                                       │
│     • Natural Language, Pseudocode, Flowchart                         │
│                                                                         │
│  4. STRUKTUR KONTROL                                                   │
│     • Sequence (urutan)                                               │
│     • Selection (IF-ELSE)                                             │
│     • Iteration (WHILE, FOR)                                          │
│                                                                         │
│  5. ALGORITMA DASAR                                                    │
│     • Searching: Linear, Binary                                       │
│     • Sorting: Bubble, Selection, Insertion                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Buat Flowchart

```
SOAL:

Buat flowchart untuk algoritma berikut:

1. Menentukan bilangan terbesar dari 3 input

2. Menghitung jumlah bilangan ganjil dari 1 sampai N

3. Program ATM sederhana (cek saldo, tarik tunai, keluar)
```

### Latihan 2: Tulis Pseudocode

```
SOAL:

Tulis pseudocode untuk:

1. Menghitung deret Fibonacci sampai suku ke-N

2. Mengecek apakah suatu bilangan prima

3. Membalik string (misal: "HELLO" → "OLLEH")
```

---

## 12. Referensi

1. Knuth, Donald. "The Art of Computer Programming." Addison-Wesley.
2. Cormen, Thomas H., et al. "Introduction to Algorithms." MIT Press.
3. Wing, Jeannette M. "Computational Thinking." *Communications of the ACM*, 2006.
4. BBC Bitesize. Algorithms in Computational Thinking.

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Flowchart Lanjutan & Studi Kasus**
- Nested loops dalam flowchart
- Flowchart untuk program kompleks
- Studi kasus real-world
