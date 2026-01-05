# Fungsi dan Prosedur
**Persona:** Dr. Rudi Hartono, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 1
**Kode:** 01153
**SKS:** 4
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** fungsi, prosedur, parameter, return, scope, modularisasi, call by value, call by reference

---

## 1. Pendahuluan

```
FUNGSI DAN PROSEDUR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Fungsi dan prosedur adalah blok kode yang dapat DIPANGGIL BERULANG   │
│  untuk menjalankan tugas tertentu. Konsep ini merupakan dasar dari     │
│  MODULARISASI dan REUSABILITY dalam pemrograman.                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI:                                                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Fungsi = Mesin dalam Pabrik                                    │   │
│  │                                                                  │   │
│  │  ┌────────┐     ┌──────────────────┐     ┌────────┐            │   │
│  │  │ Bahan  │ ──▶ │      MESIN       │ ──▶ │ Produk │            │   │
│  │  │ Mentah │     │   (Proses)       │     │  Jadi  │            │   │
│  │  └────────┘     └──────────────────┘     └────────┘            │   │
│  │   (INPUT)          (FUNGSI)               (OUTPUT)              │   │
│  │   Parameter        Body                   Return Value          │   │
│  │                                                                  │   │
│  │  Contoh: Mesin pembuat jus                                      │   │
│  │  • Input: Buah (jeruk, apel, mangga)                           │   │
│  │  • Proses: Blender, saring                                      │   │
│  │  • Output: Jus                                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami konsep modularisasi program                         │   │
│  │ • Mengetahui perbedaan fungsi dan prosedur                     │   │
│  │ • Menguasai penulisan fungsi dengan parameter                  │   │
│  │ • Memahami return value dan cara penggunaannya                 │   │
│  │ • Mengerti scope variabel (lokal vs global)                    │   │
│  │ • Memahami passing parameter (by value vs by reference)        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Mengapa Menggunakan Fungsi?

```
MANFAAT FUNGSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TANPA FUNGSI (Kode Berulang):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Hitung luas persegi panjang 1                               │   │
│  │  p1 = 10                                                        │   │
│  │  l1 = 5                                                         │   │
│  │  luas1 = p1 * l1                                                │   │
│  │  PRINT "Luas 1: " + luas1                                       │   │
│  │                                                                  │   │
│  │  // Hitung luas persegi panjang 2                               │   │
│  │  p2 = 8                                                         │   │
│  │  l2 = 3                                                         │   │
│  │  luas2 = p2 * l2                                                │   │
│  │  PRINT "Luas 2: " + luas2                                       │   │
│  │                                                                  │   │
│  │  // Hitung luas persegi panjang 3                               │   │
│  │  p3 = 15                                                        │   │
│  │  l3 = 7                                                         │   │
│  │  luas3 = p3 * l3                                                │   │
│  │  PRINT "Luas 3: " + luas3                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DENGAN FUNGSI (Modular):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION hitungLuas(p, l)                                      │   │
│  │      RETURN p * l                                               │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  PRINT "Luas 1: " + hitungLuas(10, 5)                           │   │
│  │  PRINT "Luas 2: " + hitungLuas(8, 3)                            │   │
│  │  PRINT "Luas 3: " + hitungLuas(15, 7)                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEUNTUNGAN:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ REUSABILITY - Kode dapat digunakan berulang kali            │   │
│  │  ✓ MODULARITAS - Program dipecah menjadi bagian kecil          │   │
│  │  ✓ READABILITY - Kode lebih mudah dibaca dan dipahami          │   │
│  │  ✓ MAINTAINABILITY - Perubahan cukup di satu tempat            │   │
│  │  ✓ TESTABILITY - Mudah diuji secara terpisah                   │   │
│  │  ✓ ABSTRACTION - Menyembunyikan detail implementasi            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Fungsi vs Prosedur

```
FUNGSI VS PROSEDUR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────────────┬───────────────────────────────────┐ │
│  │          FUNGSI               │          PROSEDUR                 │ │
│  ├───────────────────────────────┼───────────────────────────────────┤ │
│  │ Mengembalikan nilai (RETURN)  │ Tidak mengembalikan nilai         │ │
│  │ Dapat digunakan dalam         │ Dipanggil sebagai statement       │ │
│  │ ekspresi                      │ tersendiri                        │ │
│  │                               │                                   │ │
│  │ Contoh:                       │ Contoh:                           │ │
│  │ hasil = kuadrat(5)            │ cetakGaris()                      │ │
│  │ y = sqrt(x) + 1               │ tampilkanMenu()                   │ │
│  └───────────────────────────────┴───────────────────────────────────┘ │
│                                                                         │
│  CONTOH FUNGSI:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION kuadrat(x)                                            │   │
│  │      RETURN x * x                                               │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  // Penggunaan                                                  │   │
│  │  hasil = kuadrat(5)           // hasil = 25                    │   │
│  │  y = kuadrat(3) + kuadrat(4)  // y = 9 + 16 = 25              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PROSEDUR:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  PROCEDURE cetakGaris()                                         │   │
│  │      PRINT "========================"                           │   │
│  │  ENDPROCEDURE                                                   │   │
│  │                                                                  │   │
│  │  PROCEDURE sapaPengguna(nama)                                   │   │
│  │      PRINT "Selamat datang, " + nama + "!"                      │   │
│  │  ENDPROCEDURE                                                   │   │
│  │                                                                  │   │
│  │  // Penggunaan                                                  │   │
│  │  cetakGaris()                                                   │   │
│  │  sapaPengguna("Budi")                                           │   │
│  │  cetakGaris()                                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CATATAN: Dalam banyak bahasa modern (Python, JavaScript, Java),       │
│  keduanya disebut "function". Perbedaannya hanya pada ada/tidak        │
│  adanya return value.                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Struktur Fungsi

### 4.1 Komponen Fungsi

```
KOMPONEN FUNGSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SYNTAX UMUM:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FUNCTION namaFungsi(param1, param2, ...) → returnType          │   │
│  │      ↑         ↑          ↑                    ↑                │   │
│  │   keyword   identifier  parameter          tipe return         │   │
│  │                                                                  │   │
│  │      // Deklarasi variabel lokal                                │   │
│  │      DECLARE localVar AS type                                   │   │
│  │                                                                  │   │
│  │      // Body fungsi (proses)                                    │   │
│  │      ...                                                        │   │
│  │                                                                  │   │
│  │      RETURN value   ← nilai yang dikembalikan                   │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN:                                                             │
│  ┌──────────────────┬──────────────────────────────────────────────┐   │
│  │ Nama Fungsi      │ Identifier unik untuk memanggil fungsi      │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Parameter        │ Input yang diterima fungsi                  │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Body             │ Kode yang dieksekusi                        │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Return Value     │ Nilai yang dikembalikan (opsional)          │   │
│  ├──────────────────┼──────────────────────────────────────────────┤   │
│  │ Return Type      │ Tipe data dari return value                 │   │
│  └──────────────────┴──────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Contoh Lengkap

```
CONTOH FUNGSI LENGKAP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI TANPA PARAMETER:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION getPI()                                               │   │
│  │      RETURN 3.14159                                             │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  FUNCTION getCurrentYear()                                      │   │
│  │      RETURN 2025                                                │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUNGSI DENGAN 1 PARAMETER:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION kuadrat(x)                                            │   │
│  │      RETURN x * x                                               │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  FUNCTION faktorial(n)                                          │   │
│  │      IF n <= 1 THEN                                             │   │
│  │          RETURN 1                                               │   │
│  │      ENDIF                                                      │   │
│  │      result = 1                                                 │   │
│  │      FOR i = 2 TO n                                             │   │
│  │          result = result * i                                    │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN result                                              │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUNGSI DENGAN MULTIPLE PARAMETER:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION luasPersegiPanjang(panjang, lebar)                    │   │
│  │      RETURN panjang * lebar                                     │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  FUNCTION hitungBMI(beratKg, tinggiM)                           │   │
│  │      bmi = beratKg / (tinggiM * tinggiM)                        │   │
│  │      RETURN bmi                                                 │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  FUNCTION isPrime(n)                                            │   │
│  │      IF n < 2 THEN                                              │   │
│  │          RETURN false                                           │   │
│  │      ENDIF                                                      │   │
│  │      FOR i = 2 TO sqrt(n)                                       │   │
│  │          IF n % i == 0 THEN                                     │   │
│  │              RETURN false                                       │   │
│  │          ENDIF                                                  │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN true                                                │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Parameter dan Argumen

### 5.1 Terminologi

```
PARAMETER VS ARGUMEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PARAMETER: Variabel dalam DEFINISI fungsi                             │
│  ARGUMEN: Nilai yang DIKIRIM saat memanggil fungsi                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Definisi fungsi                                             │   │
│  │  FUNCTION tambah(a, b)      ← a dan b adalah PARAMETER          │   │
│  │      RETURN a + b                                               │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  // Pemanggilan fungsi                                          │   │
│  │  hasil = tambah(5, 3)       ← 5 dan 3 adalah ARGUMEN           │   │
│  │  hasil = tambah(x, y)       ← x dan y adalah ARGUMEN           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│                                                                         │
│       DEFINISI               PEMANGGILAN                               │
│  ┌─────────────────┐     ┌─────────────────┐                          │
│  │ tambah(a, b)    │     │ tambah(5, 3)    │                          │
│  │         ↑  ↑    │     │        ↑  ↑     │                          │
│  │     parameter   │     │     argumen     │                          │
│  └─────────────────┘     └─────────────────┘                          │
│                               │  │                                     │
│                               ↓  ↓                                     │
│                          ┌─────────┐                                   │
│                          │ a = 5   │                                   │
│                          │ b = 3   │                                   │
│                          └─────────┘                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Call by Value vs Call by Reference

```
PASSING PARAMETER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CALL BY VALUE:                                                        │
│  Parameter menerima SALINAN nilai. Perubahan di fungsi TIDAK           │
│  mempengaruhi variabel asli.                                           │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION tambahSatu(x)                                         │   │
│  │      x = x + 1                                                  │   │
│  │      PRINT "Dalam fungsi: x = " + x                            │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  angka = 5                                                      │   │
│  │  tambahSatu(angka)                                              │   │
│  │  PRINT "Di luar fungsi: angka = " + angka                       │   │
│  │                                                                  │   │
│  │  // Output:                                                     │   │
│  │  // Dalam fungsi: x = 6                                        │   │
│  │  // Di luar fungsi: angka = 5   ← TIDAK BERUBAH!               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CALL BY REFERENCE:                                                    │
│  Parameter menerima ALAMAT memori. Perubahan di fungsi                 │
│  MEMPENGARUHI variabel asli.                                           │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  PROCEDURE tambahSatuRef(REF x)                                 │   │
│  │      x = x + 1                                                  │   │
│  │      PRINT "Dalam fungsi: x = " + x                            │   │
│  │  ENDPROCEDURE                                                   │   │
│  │                                                                  │   │
│  │  angka = 5                                                      │   │
│  │  tambahSatuRef(angka)                                           │   │
│  │  PRINT "Di luar fungsi: angka = " + angka                       │   │
│  │                                                                  │   │
│  │  // Output:                                                     │   │
│  │  // Dalam fungsi: x = 6                                        │   │
│  │  // Di luar fungsi: angka = 6   ← BERUBAH!                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│                                                                         │
│  CALL BY VALUE:                  CALL BY REFERENCE:                    │
│  ┌──────────┐  ┌──────────┐     ┌──────────┐  ┌──────────┐            │
│  │ angka=5  │  │   x=5    │     │ angka=5  │ ←│   x      │            │
│  │  [100]   │  │  [200]   │     │  [100]   │  │  [100]   │            │
│  └──────────┘  └──────────┘     └──────────┘  └──────────┘            │
│   alamat 100    alamat 200       x menunjuk ke alamat yang sama        │
│   (terpisah)    (salinan)                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.3 Contoh dalam Berbagai Bahasa

| Bahasa | Call by Value | Call by Reference |
|--------|---------------|-------------------|
| **C** | Default | Pointer (`int *x`) |
| **C++** | Default | Reference (`int &x`) |
| **Java** | Primitif | Object (secara referensi) |
| **Python** | Immutable (int, str) | Mutable (list, dict) |

---

## 6. Scope Variabel

```
SCOPE VARIABEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SCOPE menentukan "wilayah" di mana variabel dapat diakses.           │
│                                                                         │
│  1. VARIABEL LOKAL:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Dideklarasikan DI DALAM fungsi                              │   │
│  │  • Hanya bisa diakses DI DALAM fungsi tersebut                 │   │
│  │  • Dibuat saat fungsi dipanggil, dihapus saat selesai          │   │
│  │                                                                  │   │
│  │  FUNCTION contoh()                                              │   │
│  │      x = 10      ← x adalah variabel lokal                     │   │
│  │      PRINT x                                                    │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  contoh()                                                       │   │
│  │  PRINT x         ← ERROR! x tidak dikenali di sini             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. VARIABEL GLOBAL:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Dideklarasikan DI LUAR semua fungsi                         │   │
│  │  • Dapat diakses dari MANA SAJA dalam program                  │   │
│  │  • Ada sepanjang program berjalan                              │   │
│  │                                                                  │   │
│  │  GLOBAL counter = 0     ← variabel global                      │   │
│  │                                                                  │   │
│  │  FUNCTION increment()                                           │   │
│  │      counter = counter + 1                                      │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  FUNCTION decrement()                                           │   │
│  │      counter = counter - 1                                      │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  increment()                                                    │   │
│  │  increment()                                                    │   │
│  │  PRINT counter    // Output: 2                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SHADOWING (Nama Sama):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  x = 100           ← global                                    │   │
│  │                                                                  │   │
│  │  FUNCTION test()                                                │   │
│  │      x = 5         ← lokal, "menyembunyikan" global            │   │
│  │      PRINT x       // Output: 5                                │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  test()                                                         │   │
│  │  PRINT x           // Output: 100 (global tidak berubah)       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BEST PRACTICE:                                                        │
│  ⚠️ Hindari variabel global sebisa mungkin!                            │
│  ✓ Gunakan parameter dan return value                                 │
│  ✓ Lebih mudah di-debug dan di-test                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Return Statement

```
RETURN STATEMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RETURN berfungsi untuk:                                               │
│  1. Mengembalikan nilai ke pemanggil                                  │
│  2. Menghentikan eksekusi fungsi                                       │
│                                                                         │
│  RETURN SINGLE VALUE:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION max(a, b)                                             │   │
│  │      IF a > b THEN                                              │   │
│  │          RETURN a                                               │   │
│  │      ELSE                                                       │   │
│  │          RETURN b                                               │   │
│  │      ENDIF                                                      │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  hasil = max(10, 7)   // hasil = 10                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EARLY RETURN (Guard Clause):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION divide(a, b)                                          │   │
│  │      IF b == 0 THEN                                             │   │
│  │          PRINT "Error: Division by zero"                        │   │
│  │          RETURN -1    // atau RETURN null                      │   │
│  │      ENDIF                                                      │   │
│  │      RETURN a / b                                               │   │
│  │  ENDFUNCTION                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RETURN MULTIPLE VALUES (Tuple/Array):                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  FUNCTION getMinMax(arr, n)                                     │   │
│  │      min = arr[0]                                               │   │
│  │      max = arr[0]                                               │   │
│  │      FOR i = 1 TO n-1                                           │   │
│  │          IF arr[i] < min THEN min = arr[i] ENDIF               │   │
│  │          IF arr[i] > max THEN max = arr[i] ENDIF               │   │
│  │      ENDFOR                                                     │   │
│  │      RETURN [min, max]                                          │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  │  data = [5, 2, 9, 1, 7]                                         │   │
│  │  result = getMinMax(data, 5)                                    │   │
│  │  PRINT "Min: " + result[0]   // 1                              │   │
│  │  PRINT "Max: " + result[1]   // 9                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Contoh Aplikasi Fungsi

```
CONTOH: LIBRARY FUNGSI MATEMATIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  // Fungsi-fungsi matematika dasar                                     │
│                                                                         │
│  FUNCTION abs(x)                                                       │
│      IF x < 0 THEN                                                     │
│          RETURN -x                                                     │
│      ENDIF                                                             │
│      RETURN x                                                          │
│  ENDFUNCTION                                                           │
│                                                                         │
│  FUNCTION power(base, exp)                                             │
│      result = 1                                                        │
│      FOR i = 1 TO exp                                                  │
│          result = result * base                                        │
│      ENDFOR                                                            │
│      RETURN result                                                     │
│  ENDFUNCTION                                                           │
│                                                                         │
│  FUNCTION gcd(a, b)    // Greatest Common Divisor                      │
│      WHILE b != 0                                                      │
│          temp = b                                                      │
│          b = a % b                                                     │
│          a = temp                                                      │
│      ENDWHILE                                                          │
│      RETURN a                                                          │
│  ENDFUNCTION                                                           │
│                                                                         │
│  FUNCTION lcm(a, b)    // Least Common Multiple                        │
│      RETURN (a * b) / gcd(a, b)                                        │
│  ENDFUNCTION                                                           │
│                                                                         │
│  FUNCTION isPrime(n)                                                   │
│      IF n < 2 THEN RETURN false ENDIF                                  │
│      IF n == 2 THEN RETURN true ENDIF                                  │
│      IF n % 2 == 0 THEN RETURN false ENDIF                             │
│      FOR i = 3 TO sqrt(n) STEP 2                                       │
│          IF n % i == 0 THEN                                            │
│              RETURN false                                              │
│          ENDIF                                                         │
│      ENDFOR                                                            │
│      RETURN true                                                       │
│  ENDFUNCTION                                                           │
│                                                                         │
│  // Penggunaan                                                         │
│  PRINT abs(-10)           // 10                                        │
│  PRINT power(2, 10)       // 1024                                      │
│  PRINT gcd(48, 18)        // 6                                         │
│  PRINT lcm(4, 6)          // 12                                        │
│  PRINT isPrime(17)        // true                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Best Practices

```
BEST PRACTICES FUNGSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SINGLE RESPONSIBILITY                                              │
│     Satu fungsi = satu tugas                                          │
│     ✗ processDataAndSaveAndEmail()                                    │
│     ✓ processData(), saveData(), sendEmail()                          │
│                                                                         │
│  2. NAMA DESKRIPTIF                                                    │
│     Nama mencerminkan apa yang dilakukan                              │
│     ✗ f(), doIt(), handle()                                           │
│     ✓ calculateAverage(), validateInput(), formatDate()              │
│                                                                         │
│  3. PARAMETER TIDAK TERLALU BANYAK                                     │
│     Idealnya 0-3 parameter                                            │
│     Jika lebih, pertimbangkan menggunakan object/struct               │
│                                                                         │
│  4. HINDARI SIDE EFFECTS                                               │
│     Fungsi sebaiknya tidak mengubah state external                    │
│     Kembalikan nilai baru, jangan ubah input                          │
│                                                                         │
│  5. DOKUMENTASI                                                        │
│     Tambahkan komentar untuk fungsi kompleks                          │
│     Jelaskan parameter dan return value                               │
│                                                                         │
│  6. EARLY RETURN                                                       │
│     Validasi di awal, return segera jika tidak valid                  │
│     Mengurangi nesting dan meningkatkan readability                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RINGKASAN CHAPTER 6

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI adalah blok kode yang dapat dipanggil berulang kali.          │
│                                                                         │
│  FUNGSI vs PROSEDUR:                                                   │
│  • Fungsi: mengembalikan nilai (RETURN)                               │
│  • Prosedur: tidak mengembalikan nilai                                │
│                                                                         │
│  KOMPONEN FUNGSI:                                                      │
│  • Nama fungsi                                                        │
│  • Parameter (input)                                                  │
│  • Body (proses)                                                      │
│  • Return value (output)                                              │
│                                                                         │
│  PASSING PARAMETER:                                                    │
│  • By Value: salinan, asli tidak berubah                              │
│  • By Reference: alamat, asli bisa berubah                            │
│                                                                         │
│  SCOPE:                                                                │
│  • Lokal: di dalam fungsi                                             │
│  • Global: di luar fungsi, bisa diakses semua                         │
│                                                                         │
│  KEUNTUNGAN:                                                           │
│  • Reusability, Modularitas, Readability                              │
│  • Maintainability, Testability, Abstraction                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Fungsi Dasar
1. Buat fungsi `celsiusToFahrenheit(c)` dan `fahrenheitToCelsius(f)`
2. Buat fungsi `isEven(n)` yang return true jika n genap
3. Buat fungsi `countDigits(n)` yang menghitung jumlah digit

### Latihan 2: Fungsi dengan Array
1. Buat fungsi `sumArray(arr, n)` untuk menjumlahkan array
2. Buat fungsi `reverseArray(arr, n)` untuk membalik array
3. Buat fungsi `findIndex(arr, n, target)` untuk mencari index

### Latihan 3: Multiple Functions
Buat program kalkulator dengan fungsi:
- `add(a, b)`, `subtract(a, b)`
- `multiply(a, b)`, `divide(a, b)`
- `power(base, exp)`, `modulo(a, b)`

---

## 12. Referensi

1. Kernighan & Ritchie. "The C Programming Language."
2. McConnell, Steve. "Code Complete."
3. Martin, Robert C. "Clean Code."

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Rekursi**
- Konsep rekursi
- Base case dan recursive case
- Contoh: faktorial, fibonacci, tower of hanoi
- Rekursi vs iterasi
- Tail recursion
