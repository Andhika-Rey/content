# Pseudocode Lanjutan & Best Practices
**Persona:** Dr. Andi Wijaya, S.Kom., M.Cs.
**Mata Kuliah:** Pola Pikir Digital
**Kode:** 01151
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** pseudocode, modular programming, data structure, code conversion, best practices

---

## 1. Pendahuluan

```
PSEUDOCODE LANJUTAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Pseudocode lanjutan membahas teknik penulisan algoritma yang lebih   │
│  kompleks, termasuk struktur data, modularisasi, dan konversi ke      │
│  bahasa pemrograman nyata.                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TOPIK YANG AKAN DIBAHAS:                                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Pseudocode untuk struktur data kompleks                       │   │
│  │ • Modular pseudocode (functions, procedures)                    │   │
│  │ • Recursion dalam pseudocode                                    │   │
│  │ • Error handling                                                │   │
│  │ • Konversi pseudocode ke kode nyata                            │   │
│  │ • Best practices dan style guide                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Pseudocode untuk Struktur Data

### 2.1 Array dan List

```
ARRAY DAN LIST OPERATIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DEKLARASI                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Array dengan ukuran tetap                                   │   │
│  │  DECLARE numbers[10] AS INTEGER                                 │   │
│  │                                                                  │   │
│  │  // Array dengan inisialisasi                                   │   │
│  │  SET names = ["Alice", "Bob", "Charlie"]                        │   │
│  │                                                                  │   │
│  │  // List dinamis                                                │   │
│  │  DECLARE students AS LIST                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. OPERASI DASAR                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Akses elemen (0-indexed)                                    │   │
│  │  SET firstItem = array[0]                                       │   │
│  │  SET lastItem = array[length(array) - 1]                        │   │
│  │                                                                  │   │
│  │  // Modifikasi elemen                                           │   │
│  │  SET array[2] = newValue                                        │   │
│  │                                                                  │   │
│  │  // Tambah elemen (untuk list)                                  │   │
│  │  APPEND item TO list                                            │   │
│  │  INSERT item AT position IN list                                │   │
│  │                                                                  │   │
│  │  // Hapus elemen                                                │   │
│  │  REMOVE item FROM list                                          │   │
│  │  REMOVE element AT position FROM list                           │   │
│  │                                                                  │   │
│  │  // Cari elemen                                                 │   │
│  │  SET index = FIND item IN array                                 │   │
│  │  SET exists = CONTAINS(array, item)                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. ITERASI                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // By index                                                    │   │
│  │  FOR i FROM 0 TO length(array) - 1 DO                           │   │
│  │      PRINT array[i]                                             │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  │  // For-each style                                              │   │
│  │  FOR EACH item IN array DO                                      │   │
│  │      PRINT item                                                 │   │
│  │  ENDFOR                                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Stack dan Queue

```
STACK DAN QUEUE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STACK (LIFO - Last In First Out)                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DECLARE stack AS STACK                                         │   │
│  │                                                                  │   │
│  │  // Operasi Stack                                               │   │
│  │  PUSH item ONTO stack          // Tambah di atas               │   │
│  │  SET item = POP FROM stack     // Ambil dari atas              │   │
│  │  SET top = PEEK(stack)         // Lihat tanpa ambil            │   │
│  │  SET empty = IS_EMPTY(stack)   // Cek kosong                   │   │
│  │                                                                  │   │
│  │  Visualisasi:                                                   │   │
│  │       ┌───┐                                                     │   │
│  │       │ C │ ← TOP (push/pop dari sini)                         │   │
│  │       ├───┤                                                     │   │
│  │       │ B │                                                     │   │
│  │       ├───┤                                                     │   │
│  │       │ A │ ← BOTTOM                                           │   │
│  │       └───┘                                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  QUEUE (FIFO - First In First Out)                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DECLARE queue AS QUEUE                                         │   │
│  │                                                                  │   │
│  │  // Operasi Queue                                               │   │
│  │  ENQUEUE item TO queue         // Tambah di belakang           │   │
│  │  SET item = DEQUEUE FROM queue // Ambil dari depan             │   │
│  │  SET front = PEEK(queue)       // Lihat depan                  │   │
│  │  SET empty = IS_EMPTY(queue)   // Cek kosong                   │   │
│  │                                                                  │   │
│  │  Visualisasi:                                                   │   │
│  │  FRONT                                     REAR                 │   │
│  │    ↓                                         ↓                  │   │
│  │  ┌───┬───┬───┬───┐                                             │   │
│  │  │ A │ B │ C │ D │  ← Dequeue dari A, Enqueue setelah D        │   │
│  │  └───┴───┴───┴───┘                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Record/Struct

```
RECORD / STRUCT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Record adalah struktur data yang mengelompokkan beberapa field.       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DEKLARASI:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DEFINE RECORD Student                                          │   │
│  │      name AS STRING                                             │   │
│  │      age AS INTEGER                                             │   │
│  │      gpa AS FLOAT                                               │   │
│  │      courses AS LIST                                            │   │
│  │  END RECORD                                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENGGUNAAN:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Membuat instance                                            │   │
│  │  SET student1 = NEW Student                                     │   │
│  │  SET student1.name = "Budi"                                     │   │
│  │  SET student1.age = 20                                          │   │
│  │  SET student1.gpa = 3.75                                        │   │
│  │  SET student1.courses = ["Math", "Physics"]                     │   │
│  │                                                                  │   │
│  │  // Atau dengan inisialisasi langsung                           │   │
│  │  SET student2 = Student {                                       │   │
│  │      name: "Ani",                                               │   │
│  │      age: 21,                                                   │   │
│  │      gpa: 3.90,                                                 │   │
│  │      courses: ["Chemistry", "Biology"]                          │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Akses field                                                 │   │
│  │  PRINT student1.name                                            │   │
│  │  PRINT student2.gpa                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.4 Dictionary/Map

```
DICTIONARY / MAP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Dictionary adalah struktur data key-value pairs.                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DEKLARASI DAN OPERASI:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Deklarasi                                                   │   │
│  │  DECLARE scores AS DICTIONARY                                   │   │
│  │                                                                  │   │
│  │  // Atau dengan inisialisasi                                    │   │
│  │  SET scores = {                                                 │   │
│  │      "Alice": 95,                                               │   │
│  │      "Bob": 87,                                                 │   │
│  │      "Charlie": 92                                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  // Tambah/update nilai                                         │   │
│  │  SET scores["David"] = 88                                       │   │
│  │                                                                  │   │
│  │  // Akses nilai                                                 │   │
│  │  SET aliceScore = scores["Alice"]                               │   │
│  │                                                                  │   │
│  │  // Cek key exists                                              │   │
│  │  IF "Bob" IN scores THEN                                        │   │
│  │      PRINT scores["Bob"]                                        │   │
│  │  ENDIF                                                          │   │
│  │                                                                  │   │
│  │  // Hapus                                                       │   │
│  │  DELETE scores["Charlie"]                                       │   │
│  │                                                                  │   │
│  │  // Iterasi                                                     │   │
│  │  FOR EACH key, value IN scores DO                               │   │
│  │      PRINT key + ": " + value                                   │   │
│  │  ENDFOR                                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Modular Pseudocode

### 3.1 Functions dan Procedures

```
FUNCTIONS VS PROCEDURES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNCTION: Mengembalikan nilai (return value)                          │
│  PROCEDURE: Tidak mengembalikan nilai (void)                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FUNCTION:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNCTION hitungLuas(panjang, lebar)                            │   │
│  │      // Menghitung luas persegi panjang                         │   │
│  │      SET luas = panjang * lebar                                 │   │
│  │      RETURN luas                                                │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  // Pemanggilan                                                 │   │
│  │  SET hasil = hitungLuas(5, 3)                                   │   │
│  │  PRINT hasil  // Output: 15                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROCEDURE:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PROCEDURE tampilkanSalam(nama)                                 │   │
│  │      // Menampilkan pesan salam                                 │   │
│  │      PRINT "Halo, " + nama + "!"                                │   │
│  │      PRINT "Selamat datang di sistem"                           │   │
│  │  ENDPROCEDURE                                                   │   │
│  │                                                                  │   │
│  │  // Pemanggilan                                                 │   │
│  │  CALL tampilkanSalam("Budi")                                    │   │
│  │  // Output:                                                     │   │
│  │  // Halo, Budi!                                                 │   │
│  │  // Selamat datang di sistem                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Parameter Passing

```
PARAMETER PASSING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PASS BY VALUE (Salinan nilai)                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNCTION tambahSatu(x)                                         │   │
│  │      SET x = x + 1                                              │   │
│  │      RETURN x                                                   │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  SET angka = 5                                                  │   │
│  │  SET hasil = tambahSatu(angka)                                  │   │
│  │                                                                  │   │
│  │  PRINT angka   // Output: 5 (tidak berubah!)                    │   │
│  │  PRINT hasil   // Output: 6                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. PASS BY REFERENCE (Referensi ke variabel asli)                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PROCEDURE swap(REF a, REF b)                                   │   │
│  │      SET temp = a                                               │   │
│  │      SET a = b                                                  │   │
│  │      SET b = temp                                               │   │
│  │  ENDPROCEDURE                                                   │   │
│  │                                                                  │   │
│  │  SET x = 10                                                     │   │
│  │  SET y = 20                                                     │   │
│  │  CALL swap(x, y)                                                │   │
│  │                                                                  │   │
│  │  PRINT x   // Output: 20 (berubah!)                             │   │
│  │  PRINT y   // Output: 10 (berubah!)                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Contoh Modular: Sistem Perpustakaan

```
MODULAR PSEUDOCODE: SISTEM PERPUSTAKAAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  // === DATA STRUCTURES ===                                            │
│                                                                         │
│  DEFINE RECORD Book                                                    │
│      id AS STRING                                                      │
│      title AS STRING                                                   │
│      author AS STRING                                                  │
│      available AS BOOLEAN                                              │
│  END RECORD                                                            │
│                                                                         │
│  DECLARE books AS LIST OF Book                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  // === FUNCTIONS ===                                                  │
│                                                                         │
│  FUNCTION findBook(bookId)                                             │
│      FOR EACH book IN books DO                                         │
│          IF book.id == bookId THEN                                     │
│              RETURN book                                               │
│          ENDIF                                                         │
│      ENDFOR                                                            │
│      RETURN NULL                                                       │
│  ENDFUNCTION                                                           │
│                                                                         │
│  FUNCTION isBookAvailable(bookId)                                      │
│      SET book = findBook(bookId)                                       │
│      IF book != NULL THEN                                              │
│          RETURN book.available                                         │
│      ENDIF                                                             │
│      RETURN FALSE                                                      │
│  ENDFUNCTION                                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  // === PROCEDURES ===                                                 │
│                                                                         │
│  PROCEDURE borrowBook(bookId, memberId)                                │
│      SET book = findBook(bookId)                                       │
│                                                                         │
│      IF book == NULL THEN                                              │
│          PRINT "Buku tidak ditemukan"                                  │
│          RETURN                                                        │
│      ENDIF                                                             │
│                                                                         │
│      IF NOT book.available THEN                                        │
│          PRINT "Buku sedang dipinjam"                                  │
│          RETURN                                                        │
│      ENDIF                                                             │
│                                                                         │
│      SET book.available = FALSE                                        │
│      CALL recordLoan(bookId, memberId, TODAY())                        │
│      PRINT "Buku berhasil dipinjam"                                    │
│  ENDPROCEDURE                                                          │
│                                                                         │
│  PROCEDURE returnBook(bookId)                                          │
│      SET book = findBook(bookId)                                       │
│                                                                         │
│      IF book == NULL THEN                                              │
│          PRINT "Buku tidak ditemukan"                                  │
│          RETURN                                                        │
│      ENDIF                                                             │
│                                                                         │
│      SET book.available = TRUE                                         │
│      CALL closeLoan(bookId)                                            │
│      PRINT "Buku berhasil dikembalikan"                                │
│  ENDPROCEDURE                                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Recursion

### 4.1 Konsep Rekursi

```
RECURSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Rekursi adalah teknik dimana fungsi memanggil dirinya sendiri.        │
│                                                                         │
│  KOMPONEN REKURSI:                                                     │
│  1. Base Case: Kondisi untuk berhenti                                  │
│  2. Recursive Case: Memanggil diri sendiri dengan input lebih kecil   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH 1: Faktorial                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNCTION faktorial(n)                                          │   │
│  │      // Base case                                               │   │
│  │      IF n <= 1 THEN                                             │   │
│  │          RETURN 1                                               │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Recursive case                                          │   │
│  │      RETURN n * faktorial(n - 1)                                │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  // Trace: faktorial(4)                                         │   │
│  │  // faktorial(4) = 4 * faktorial(3)                             │   │
│  │  //              = 4 * 3 * faktorial(2)                         │   │
│  │  //              = 4 * 3 * 2 * faktorial(1)                     │   │
│  │  //              = 4 * 3 * 2 * 1                                │   │
│  │  //              = 24                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 2: Fibonacci                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNCTION fibonacci(n)                                          │   │
│  │      // Base cases                                              │   │
│  │      IF n <= 0 THEN                                             │   │
│  │          RETURN 0                                               │   │
│  │      ENDIF                                                      │   │
│  │      IF n == 1 THEN                                             │   │
│  │          RETURN 1                                               │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Recursive case                                          │   │
│  │      RETURN fibonacci(n-1) + fibonacci(n-2)                     │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Rekursi vs Iterasi

| Aspek | Rekursi | Iterasi |
|-------|---------|---------|
| **Readability** | Lebih ekspresif untuk masalah rekursif | Lebih intuitif untuk loop |
| **Memory** | Menggunakan call stack | Lebih hemat memori |
| **Performance** | Overhead function call | Umumnya lebih cepat |
| **Use Case** | Tree, graph, divide & conquer | Simple loops, counting |

---

## 5. Error Handling

### 5.1 Teknik Error Handling

```
ERROR HANDLING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. VALIDATION (Cek sebelum proses)                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNCTION divide(a, b)                                          │   │
│  │      // Validasi input                                          │   │
│  │      IF b == 0 THEN                                             │   │
│  │          PRINT "Error: Division by zero"                        │   │
│  │          RETURN NULL                                            │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      RETURN a / b                                               │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. TRY-CATCH PATTERN                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNCTION readFile(filename)                                    │   │
│  │      TRY                                                        │   │
│  │          SET file = OPEN(filename)                              │   │
│  │          SET content = READ(file)                               │   │
│  │          CLOSE(file)                                            │   │
│  │          RETURN content                                         │   │
│  │                                                                  │   │
│  │      CATCH FileNotFoundError                                    │   │
│  │          PRINT "Error: File tidak ditemukan"                    │   │
│  │          RETURN NULL                                            │   │
│  │                                                                  │   │
│  │      CATCH PermissionError                                      │   │
│  │          PRINT "Error: Tidak ada izin akses"                    │   │
│  │          RETURN NULL                                            │   │
│  │                                                                  │   │
│  │      FINALLY                                                    │   │
│  │          // Selalu dijalankan                                   │   │
│  │          PRINT "Operasi file selesai"                           │   │
│  │      ENDTRY                                                     │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. RETURN CODES                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNCTION processData(data)                                     │   │
│  │      IF data == NULL THEN                                       │   │
│  │          RETURN {success: FALSE, error: "Data is null"}        │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      IF length(data) == 0 THEN                                  │   │
│  │          RETURN {success: FALSE, error: "Data is empty"}       │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      // Process data...                                         │   │
│  │      RETURN {success: TRUE, result: processedData}             │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Konversi Pseudocode ke Kode

### 6.1 Pseudocode ke Python

```
KONVERSI KE PYTHON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PSEUDOCODE:                          PYTHON:                          │
│  ─────────────────────────────────    ─────────────────────────────    │
│                                                                         │
│  FUNCTION findMax(array)              def find_max(array):             │
│      IF length(array) == 0 THEN           if len(array) == 0:         │
│          RETURN NULL                          return None              │
│      ENDIF                                                             │
│                                           max_val = array[0]           │
│      SET max = array[0]                   for item in array:           │
│      FOR EACH item IN array DO                if item > max_val:       │
│          IF item > max THEN                       max_val = item       │
│              SET max = item               return max_val               │
│          ENDIF                                                         │
│      ENDFOR                                                            │
│      RETURN max                                                        │
│  ENDFUNCTION                                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  // Record                            # Python Class                   │
│  DEFINE RECORD Student                class Student:                   │
│      name AS STRING                       def __init__(self):          │
│      age AS INTEGER                           self.name = ""           │
│  END RECORD                                   self.age = 0             │
│                                                                         │
│  SET s = NEW Student                  s = Student()                    │
│  SET s.name = "Budi"                  s.name = "Budi"                  │
│  SET s.age = 20                       s.age = 20                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Pseudocode ke JavaScript

```
KONVERSI KE JAVASCRIPT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PSEUDOCODE:                          JAVASCRIPT:                      │
│  ─────────────────────────────────    ─────────────────────────────    │
│                                                                         │
│  FUNCTION calculate(a, b, op)         function calculate(a, b, op) {   │
│      IF op == "+" THEN                    if (op === "+") {            │
│          RETURN a + b                         return a + b;            │
│      ELSEIF op == "-" THEN                } else if (op === "-") {     │
│          RETURN a - b                         return a - b;            │
│      ELSEIF op == "*" THEN                } else if (op === "*") {     │
│          RETURN a * b                         return a * b;            │
│      ELSE                                 } else {                      │
│          RETURN NULL                          return null;             │
│      ENDIF                                }                            │
│  ENDFUNCTION                          }                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  // Dictionary                        // JavaScript Object             │
│  SET scores = {                       const scores = {                 │
│      "Alice": 95,                         "Alice": 95,                 │
│      "Bob": 87                            "Bob": 87                    │
│  }                                    };                               │
│                                                                         │
│  FOR EACH key, val IN scores DO       for (const [key, val]            │
│      PRINT key + ": " + val               of Object.entries(scores)) { │
│  ENDFOR                                   console.log(`${key}: ${val}`)│
│                                       }                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Best Practices

### 7.1 Style Guide

```
PSEUDOCODE STYLE GUIDE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. NAMING CONVENTIONS                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Gunakan nama deskriptif                                      │   │
│  │    BAIK:  SET studentCount = 0                                  │   │
│  │    BURUK: SET x = 0                                             │   │
│  │                                                                  │   │
│  │  ✓ camelCase untuk variabel dan fungsi                         │   │
│  │    BAIK:  FUNCTION calculateTotal()                             │   │
│  │                                                                  │   │
│  │  ✓ UPPERCASE untuk konstanta                                    │   │
│  │    BAIK:  CONST MAX_SIZE = 100                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. INDENTATION                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Konsisten menggunakan indentasi                              │   │
│  │                                                                  │   │
│  │  IF condition THEN                                              │   │
│  │      statement1          ← indent 4 spasi                       │   │
│  │      IF nested THEN                                             │   │
│  │          statement2      ← indent lagi                          │   │
│  │      ENDIF                                                      │   │
│  │  ENDIF                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. COMMENTS                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Comment untuk menjelaskan "mengapa", bukan "apa"            │   │
│  │                                                                  │   │
│  │  BURUK:                                                         │   │
│  │  // Tambah 1 ke counter                                        │   │
│  │  SET counter = counter + 1                                      │   │
│  │                                                                  │   │
│  │  BAIK:                                                          │   │
│  │  // Increment untuk track jumlah retry                         │   │
│  │  SET retryCount = retryCount + 1                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Do's and Don'ts

| ✓ DO | ✗ DON'T |
|------|---------|
| Gunakan keyword yang konsisten | Campur bahasa (IF, JIKA, KALAU) |
| Satu statement per baris | Multiple statements dalam satu baris |
| Tutup semua blok (ENDIF, ENDFOR) | Lupa menutup blok |
| Validasi input di awal | Asumsikan input selalu valid |
| Gunakan whitespace untuk readability | Kode terlalu padat |
| Comment untuk bagian kompleks | Over-comment yang obvious |

---

## 8. Rangkuman

```
RINGKASAN PSEUDOCODE LANJUTAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. STRUKTUR DATA                                                      │
│     • Array, List, Stack, Queue                                        │
│     • Record/Struct, Dictionary/Map                                   │
│                                                                         │
│  2. MODULAR PSEUDOCODE                                                 │
│     • Function (return value) vs Procedure (void)                     │
│     • Pass by value vs Pass by reference                              │
│                                                                         │
│  3. RECURSION                                                          │
│     • Base case + Recursive case                                      │
│     • Contoh: Faktorial, Fibonacci                                    │
│                                                                         │
│  4. ERROR HANDLING                                                     │
│     • Validation, Try-Catch, Return codes                             │
│                                                                         │
│  5. KONVERSI                                                           │
│     • Pseudocode → Python, JavaScript, dll                           │
│     • Mapping keyword ke syntax bahasa                                │
│                                                                         │
│  6. BEST PRACTICES                                                     │
│     • Naming yang deskriptif                                          │
│     • Consistent indentation                                          │
│     • Meaningful comments                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Struktur Data

```
SOAL:

1. Tulis pseudocode untuk stack yang mengecek balanced parentheses
   Input: "((()))" → Output: TRUE
   Input: "(()" → Output: FALSE

2. Tulis pseudocode untuk queue simulasi antrian bank
   - Customer datang (enqueue)
   - Customer dilayani (dequeue)
   - Tampilkan panjang antrian
```

### Latihan 2: Modular

```
SOAL:

Buat pseudocode modular untuk sistem perpustakaan:

1. FUNCTION searchBooks(keyword)
2. FUNCTION getBookDetails(bookId)
3. PROCEDURE addNewBook(bookData)
4. PROCEDURE updateBookStock(bookId, quantity)
5. FUNCTION calculateLateFine(daysLate)
```

### Latihan 3: Konversi

```
SOAL:

Konversikan pseudocode berikut ke Python DAN JavaScript:

FUNCTION isPrime(n)
    IF n <= 1 THEN
        RETURN FALSE
    ENDIF
    
    FOR i FROM 2 TO sqrt(n) DO
        IF n MOD i == 0 THEN
            RETURN FALSE
        ENDIF
    ENDFOR
    
    RETURN TRUE
ENDFUNCTION
```

---

## 10. Referensi

1. McConnell, Steve. "Code Complete." Microsoft Press.
2. Martin, Robert C. "Clean Code." Prentice Hall.
3. Knuth, Donald. "The Art of Computer Programming." Addison-Wesley.
4. Wing, Jeannette M. "Computational Thinking." *Communications of the ACM*.

---

## 11. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Problem Solving Strategies**
- Strategi pemecahan masalah
- Heuristics dan pendekatan sistematis
- Debugging mental models
- Case studies problem solving
