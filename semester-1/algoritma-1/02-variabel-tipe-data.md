# Variabel, Tipe Data, dan Operator
**Persona:** Dr. Rudi Hartono, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 1
**Kode:** 01153
**SKS:** 4
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** variabel, konstanta, tipe data, operator, ekspresi, assignment, casting

---

## 1. Pendahuluan

```
VARIABEL, TIPE DATA, DAN OPERATOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Variabel, tipe data, dan operator adalah fondasi utama dalam         │
│  pemrograman. Memahami konsep ini adalah langkah pertama untuk         │
│  menulis program yang benar dan efisien.                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami konsep variabel dan konstanta                       │   │
│  │ • Mengenal berbagai tipe data primitif dan komposit            │   │
│  │ • Memahami operator aritmatika, relasional, dan logika         │   │
│  │ • Mengerti urutan prioritas operator (precedence)              │   │
│  │ • Mampu melakukan konversi tipe data (type casting)            │   │
│  │ • Menulis ekspresi dan assignment dengan benar                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Variabel

### 2.1 Definisi Variabel

```
KONSEP VARIABEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  VARIABEL adalah lokasi di memori yang digunakan untuk menyimpan      │
│  data yang dapat berubah selama eksekusi program.                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANALOGI:                                                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Variabel = KOTAK PENYIMPANAN dengan label (nama)               │   │
│  │                                                                  │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐                          │   │
│  │  │   25    │  │ "Budi"  │  │  3.14   │                          │   │
│  │  ├─────────┤  ├─────────┤  ├─────────┤                          │   │
│  │  │  umur   │  │  nama   │  │   pi    │                          │   │
│  │  └─────────┘  └─────────┘  └─────────┘                          │   │
│  │     int         string       float                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN VARIABEL:                                                    │
│  • Nama        : Identifier untuk mengakses variabel                  │
│  • Tipe        : Jenis data yang disimpan                             │
│  • Nilai       : Data yang tersimpan                                  │
│  • Alamat      : Lokasi di memori (ditangani otomatis)                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Aturan Penamaan Variabel

```
ATURAN PENAMAAN VARIABEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WAJIB (Syntax Rules):                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Diawali huruf atau underscore (_)                           │   │
│  │  ✓ Terdiri dari huruf, angka, underscore                       │   │
│  │  ✓ Case-sensitive (Nama ≠ nama ≠ NAMA)                         │   │
│  │  ✗ Tidak boleh mengandung spasi                                │   │
│  │  ✗ Tidak boleh menggunakan reserved words (if, for, while)     │   │
│  │  ✗ Tidak boleh diawali angka                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REKOMENDASI (Best Practice):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Nama deskriptif dan bermakna                                │   │
│  │  ✓ Gunakan camelCase atau snake_case konsisten                 │   │
│  │  ✓ Hindari nama terlalu pendek (kecuali loop counter: i, j)    │   │
│  │  ✓ Hindari nama terlalu panjang                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  VALID                    │  INVALID                          │    │
│  ├────────────────────────────────────────────────────────────────┤    │
│  │  umur                     │  2umur (diawali angka)            │    │
│  │  nama_lengkap             │  nama lengkap (ada spasi)         │    │
│  │  totalHarga               │  total-harga (ada minus)          │    │
│  │  _privateVar              │  for (reserved word)              │    │
│  │  MAX_SIZE                 │  class (reserved word)            │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Deklarasi dan Inisialisasi

```
DEKLARASI DAN INISIALISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEKLARASI: Memberitahu compiler tentang nama dan tipe variabel       │
│  INISIALISASI: Memberikan nilai awal ke variabel                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Deklarasi saja                                              │   │
│  │  DECLARE umur AS INTEGER                                        │   │
│  │  DECLARE nama AS STRING                                         │   │
│  │                                                                  │   │
│  │  // Deklarasi dengan inisialisasi                               │   │
│  │  SET umur = 25                                                  │   │
│  │  SET nama = "Budi"                                              │   │
│  │                                                                  │   │
│  │  // Atau langsung                                               │   │
│  │  DECLARE harga AS FLOAT = 15000.50                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH DALAM BAHASA PEMROGRAMAN:                                      │
│                                                                         │
│  C/C++:                        Python:                                 │
│  ┌─────────────────────┐      ┌─────────────────────┐                 │
│  │ int umur;           │      │ umur = 25           │                 │
│  │ umur = 25;          │      │ nama = "Budi"       │                 │
│  │ char nama[50];      │      │ harga = 15000.50    │                 │
│  │ float harga = 15000;│      │ # Tipe otomatis     │                 │
│  └─────────────────────┘      └─────────────────────┘                 │
│                                                                         │
│  Java:                         JavaScript:                             │
│  ┌─────────────────────┐      ┌─────────────────────┐                 │
│  │ int umur = 25;      │      │ let umur = 25;      │                 │
│  │ String nama;        │      │ const nama = "Budi";│                 │
│  │ nama = "Budi";      │      │ var harga = 15000;  │                 │
│  └─────────────────────┘      └─────────────────────┘                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.4 Konstanta

```
KONSTANTA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSTANTA adalah variabel yang nilainya TIDAK DAPAT DIUBAH           │
│  setelah dideklarasikan.                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KAPAN MENGGUNAKAN KONSTANTA?                                          │
│  • Nilai yang tetap sepanjang program (PI, MAX_SIZE)                  │
│  • Konfigurasi yang tidak boleh berubah                               │
│  • Mencegah bug akibat perubahan nilai yang tidak disengaja           │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Pseudocode:                                                    │   │
│  │  CONST PI = 3.14159                                             │   │
│  │  CONST MAX_STUDENTS = 100                                       │   │
│  │  CONST APP_NAME = "MyApp"                                       │   │
│  │                                                                  │   │
│  │  C/C++:                                                         │   │
│  │  #define PI 3.14159                                             │   │
│  │  const int MAX_STUDENTS = 100;                                  │   │
│  │                                                                  │   │
│  │  Java:                                                          │   │
│  │  final double PI = 3.14159;                                     │   │
│  │  final int MAX_STUDENTS = 100;                                  │   │
│  │                                                                  │   │
│  │  Python:                                                        │   │
│  │  PI = 3.14159  # Convention: UPPERCASE (tidak enforced)         │   │
│  │  MAX_STUDENTS = 100                                             │   │
│  │                                                                  │   │
│  │  JavaScript:                                                    │   │
│  │  const PI = 3.14159;                                            │   │
│  │  const MAX_STUDENTS = 100;                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Tipe Data

### 3.1 Klasifikasi Tipe Data

```
KLASIFIKASI TIPE DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                         ┌──────────────────┐                           │
│                         │    TIPE DATA     │                           │
│                         └────────┬─────────┘                           │
│                                  │                                      │
│              ┌───────────────────┴───────────────────┐                 │
│              │                                       │                 │
│     ┌────────┴────────┐                    ┌────────┴────────┐        │
│     │    PRIMITIF     │                    │    KOMPOSIT     │        │
│     │  (Sederhana)    │                    │   (Terstruktur) │        │
│     └────────┬────────┘                    └────────┬────────┘        │
│              │                                      │                  │
│   ┌──────────┼──────────┐             ┌────────────┼────────────┐     │
│   │          │          │             │            │            │     │
│   ▼          ▼          ▼             ▼            ▼            ▼     │
│ ┌─────┐  ┌───────┐  ┌───────┐     ┌───────┐  ┌────────┐  ┌───────┐   │
│ │Angka│  │Boolean│  │ Char/ │     │ Array │  │ Struct │  │ Enum  │   │
│ │     │  │       │  │String │     │       │  │ Record │  │       │   │
│ └──┬──┘  └───────┘  └───────┘     └───────┘  └────────┘  └───────┘   │
│    │                                                                   │
│  ┌─┴─┐                                                                │
│  │   │                                                                │
│  ▼   ▼                                                                │
│ int float                                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Tipe Data Primitif

```
TIPE DATA PRIMITIF

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. INTEGER (Bilangan Bulat)                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Contoh: -5, 0, 42, 1000                                        │   │
│  │                                                                  │   │
│  │  Variasi:                                                       │   │
│  │  ┌──────────┬────────────┬─────────────────────────────────┐    │   │
│  │  │   Tipe   │   Ukuran   │          Range                  │    │   │
│  │  ├──────────┼────────────┼─────────────────────────────────┤    │   │
│  │  │ byte     │   1 byte   │  -128 to 127                    │    │   │
│  │  │ short    │   2 bytes  │  -32,768 to 32,767              │    │   │
│  │  │ int      │   4 bytes  │  -2.1 billion to 2.1 billion    │    │   │
│  │  │ long     │   8 bytes  │  -9 quintillion to 9 quintillion│    │   │
│  │  └──────────┴────────────┴─────────────────────────────────┘    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. FLOATING POINT (Bilangan Desimal)                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Contoh: 3.14, -0.5, 2.0e10                                     │   │
│  │                                                                  │   │
│  │  ┌──────────┬────────────┬─────────────────────────────────┐    │   │
│  │  │   Tipe   │   Ukuran   │          Presisi                │    │   │
│  │  ├──────────┼────────────┼─────────────────────────────────┤    │   │
│  │  │ float    │   4 bytes  │  ~7 digit desimal               │    │   │
│  │  │ double   │   8 bytes  │  ~15 digit desimal              │    │   │
│  │  └──────────┴────────────┴─────────────────────────────────┘    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. BOOLEAN (Nilai Logika)                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Nilai: TRUE atau FALSE (1 atau 0)                              │   │
│  │  Contoh: isLoggedIn = true, hasError = false                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. CHARACTER (Karakter Tunggal)                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Contoh: 'A', 'b', '5', '@', '\n'                               │   │
│  │  Ukuran: 1-2 bytes (ASCII/Unicode)                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. STRING (Kumpulan Karakter)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Contoh: "Hello", "Algoritma", "123"                            │   │
│  │  Catatan: Beberapa bahasa menganggap string sebagai primitif    │   │
│  │           (Python, Java), sebagian sebagai array char (C)       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Perbandingan Tipe Data Antar Bahasa

| Tipe | C/C++ | Java | Python | JavaScript |
|------|-------|------|--------|------------|
| **Integer** | int, long | int, long | int | number |
| **Float** | float, double | float, double | float | number |
| **Boolean** | bool (C++) | boolean | bool | boolean |
| **Character** | char | char | str[0] | string |
| **String** | char[] | String | str | string |

---

## 4. Operator

### 4.1 Operator Aritmatika

```
OPERATOR ARITMATIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────┬────────────────┬─────────────────┬───────────────────┐   │
│  │ Operator │      Nama      │     Contoh      │      Hasil        │   │
│  ├──────────┼────────────────┼─────────────────┼───────────────────┤   │
│  │    +     │  Penjumlahan   │     5 + 3       │        8          │   │
│  │    -     │  Pengurangan   │     5 - 3       │        2          │   │
│  │    *     │  Perkalian     │     5 * 3       │       15          │   │
│  │    /     │  Pembagian     │     5 / 3       │   1 (int) / 1.67  │   │
│  │    %     │  Modulo (sisa) │     5 % 3       │        2          │   │
│  │   **     │  Pangkat       │     5 ** 3      │      125          │   │
│  │   //     │  Floor Division│     5 // 3      │        1          │   │
│  └──────────┴────────────────┴─────────────────┴───────────────────┘   │
│                                                                         │
│  CATATAN PENTING:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Pembagian Integer vs Float:                                    │   │
│  │  • 5 / 3 = 1   (C, Java jika kedua int)                        │   │
│  │  • 5 / 3 = 1.666... (Python 3, JS)                             │   │
│  │  • 5 // 3 = 1  (Python floor division)                         │   │
│  │                                                                  │   │
│  │  Modulo berguna untuk:                                          │   │
│  │  • Cek ganjil/genap: n % 2 == 0 ? genap : ganjil               │   │
│  │  • Siklus: index % arrayLength                                  │   │
│  │  • Ekstrak digit: n % 10 (digit terakhir)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Operator Relasional (Perbandingan)

```
OPERATOR RELASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Menghasilkan nilai BOOLEAN (true/false)                               │
│                                                                         │
│  ┌──────────┬────────────────────┬──────────────┬──────────────────┐   │
│  │ Operator │        Nama        │    Contoh    │      Hasil       │   │
│  ├──────────┼────────────────────┼──────────────┼──────────────────┤   │
│  │    ==    │  Sama dengan       │   5 == 5     │      true        │   │
│  │    !=    │  Tidak sama        │   5 != 3     │      true        │   │
│  │    <     │  Kurang dari       │   3 < 5      │      true        │   │
│  │    >     │  Lebih dari        │   5 > 3      │      true        │   │
│  │    <=    │  Kurang atau sama  │   5 <= 5     │      true        │   │
│  │    >=    │  Lebih atau sama   │   5 >= 3     │      true        │   │
│  └──────────┴────────────────────┴──────────────┴──────────────────┘   │
│                                                                         │
│  HATI-HATI:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  "=" vs "=="                                                    │   │
│  │  • = adalah assignment (x = 5)                                  │   │
│  │  • == adalah perbandingan (x == 5)                              │   │
│  │                                                                  │   │
│  │  Perbandingan Float:                                            │   │
│  │  • 0.1 + 0.2 == 0.3 → Bisa FALSE karena floating point error!  │   │
│  │  • Gunakan: abs(a - b) < epsilon                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Operator Logika

```
OPERATOR LOGIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────┬──────────┬───────────────────────────────────────────┐   │
│  │ Operator │   Nama   │              Deskripsi                    │   │
│  ├──────────┼──────────┼───────────────────────────────────────────┤   │
│  │ && / AND │   DAN    │  True jika KEDUA operan true             │   │
│  │ || / OR  │  ATAU    │  True jika SALAH SATU operan true        │   │
│  │ !  / NOT │  NEGASI  │  Membalik nilai boolean                  │   │
│  └──────────┴──────────┴───────────────────────────────────────────┘   │
│                                                                         │
│  TABEL KEBENARAN:                                                      │
│                                                                         │
│  AND (&&):                 OR (||):                 NOT (!):           │
│  ┌───┬───┬───────┐        ┌───┬───┬───────┐        ┌───┬───────┐      │
│  │ A │ B │ A && B│        │ A │ B │ A || B│        │ A │  !A   │      │
│  ├───┼───┼───────┤        ├───┼───┼───────┤        ├───┼───────┤      │
│  │ T │ T │   T   │        │ T │ T │   T   │        │ T │   F   │      │
│  │ T │ F │   F   │        │ T │ F │   T   │        │ F │   T   │      │
│  │ F │ T │   F   │        │ F │ T │   T   │        └───┴───────┘      │
│  │ F │ F │   F   │        │ F │ F │   F   │                           │
│  └───┴───┴───────┘        └───┴───┴───────┘                           │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  umur = 20                                                      │   │
│  │  punyaSIM = true                                                │   │
│  │                                                                  │   │
│  │  // Boleh menyetir jika umur >= 17 DAN punya SIM               │   │
│  │  bolehMenyetir = (umur >= 17) AND punyaSIM   // true           │   │
│  │                                                                  │   │
│  │  // Dapat diskon jika mahasiswa ATAU umur > 60                 │   │
│  │  dapatDiskon = isMahasiswa OR (umur > 60)                      │   │
│  │                                                                  │   │
│  │  // Tidak login                                                 │   │
│  │  isLoggedIn = false                                             │   │
│  │  showLoginButton = NOT isLoggedIn   // true                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.4 Operator Assignment

```
OPERATOR ASSIGNMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────┬────────────────────┬─────────────┬──────────────────┐    │
│  │ Operator │       Nama         │   Contoh    │     Ekuivalen    │    │
│  ├──────────┼────────────────────┼─────────────┼──────────────────┤    │
│  │    =     │  Simple Assignment │   x = 5     │      x = 5       │    │
│  │   +=     │  Add and Assign    │   x += 3    │      x = x + 3   │    │
│  │   -=     │  Subtract & Assign │   x -= 3    │      x = x - 3   │    │
│  │   *=     │  Multiply & Assign │   x *= 3    │      x = x * 3   │    │
│  │   /=     │  Divide & Assign   │   x /= 3    │      x = x / 3   │    │
│  │   %=     │  Modulo & Assign   │   x %= 3    │      x = x % 3   │    │
│  └──────────┴────────────────────┴─────────────┴──────────────────┘    │
│                                                                         │
│  INCREMENT / DECREMENT:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  x++  atau  ++x  →  x = x + 1                                   │   │
│  │  x--  atau  --x  →  x = x - 1                                   │   │
│  │                                                                  │   │
│  │  Perbedaan prefix vs postfix:                                   │   │
│  │  • y = x++  →  y dapat nilai lama, baru x naik                 │   │
│  │  • y = ++x  →  x naik dulu, baru y dapat nilai baru            │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  x = 5                                                          │   │
│  │  y = x++    →  y = 5, x = 6                                    │   │
│  │                                                                  │   │
│  │  x = 5                                                          │   │
│  │  y = ++x    →  y = 6, x = 6                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.5 Prioritas Operator (Precedence)

```
PRIORITAS OPERATOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Urutan dari TERTINGGI ke TERENDAH:                                    │
│                                                                         │
│  ┌───────┬──────────────────────────────────────────────────────────┐  │
│  │ Level │                      Operator                            │  │
│  ├───────┼──────────────────────────────────────────────────────────┤  │
│  │   1   │  ()    Kurung (grouping)                                 │  │
│  │   2   │  ++ -- Increment/Decrement, !  NOT                       │  │
│  │   3   │  * / % Perkalian, Pembagian, Modulo                     │  │
│  │   4   │  + -   Penjumlahan, Pengurangan                         │  │
│  │   5   │  < > <= >= Relasional                                   │  │
│  │   6   │  == != Equality                                         │  │
│  │   7   │  &&    Logical AND                                       │  │
│  │   8   │  ||    Logical OR                                        │  │
│  │   9   │  = += -= dll. Assignment                                │  │
│  └───────┴──────────────────────────────────────────────────────────┘  │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  hasil = 5 + 3 * 2                                              │   │
│  │        = 5 + 6      (* lebih tinggi dari +)                    │   │
│  │        = 11                                                     │   │
│  │                                                                  │   │
│  │  hasil = (5 + 3) * 2                                            │   │
│  │        = 8 * 2      (kurung paling tinggi)                      │   │
│  │        = 16                                                     │   │
│  │                                                                  │   │
│  │  valid = x > 0 && x < 100                                       │   │
│  │        = (x > 0) && (x < 100)  (relasional > logika)           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TIPS: Gunakan kurung untuk kejelasan, meski tidak wajib!              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Konversi Tipe Data (Type Casting)

### 5.1 Implicit vs Explicit Casting

```
KONVERSI TIPE DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. IMPLICIT CASTING (Otomatis/Widening)                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Terjadi otomatis dari tipe kecil ke tipe besar                 │   │
│  │                                                                  │   │
│  │  byte → short → int → long → float → double                    │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  int a = 10;                                                    │   │
│  │  double b = a;  // b = 10.0 (otomatis)                         │   │
│  │                                                                  │   │
│  │  int x = 5;                                                     │   │
│  │  double y = 2.0;                                                │   │
│  │  double z = x + y;  // x dikonversi ke double dulu             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. EXPLICIT CASTING (Manual/Narrowing)                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Harus ditulis manual dari tipe besar ke kecil                  │   │
│  │  BISA KEHILANGAN DATA!                                          │   │
│  │                                                                  │   │
│  │  C/Java:                                                        │   │
│  │  double a = 10.75;                                              │   │
│  │  int b = (int) a;  // b = 10 (desimal hilang!)                 │   │
│  │                                                                  │   │
│  │  Python:                                                        │   │
│  │  a = 10.75                                                      │   │
│  │  b = int(a)  // b = 10                                         │   │
│  │                                                                  │   │
│  │  String ke Number:                                              │   │
│  │  Python:  int("42")  →  42                                      │   │
│  │  Java:    Integer.parseInt("42")  →  42                        │   │
│  │  JS:      parseInt("42")  →  42                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Ekspresi

```
EKSPRESI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  EKSPRESI adalah kombinasi variabel, konstanta, operator yang          │
│  menghasilkan suatu NILAI.                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  JENIS EKSPRESI:                                                       │
│                                                                         │
│  1. Ekspresi Aritmatika → Menghasilkan angka                          │
│     Contoh: 5 + 3 * 2, (a + b) / c, x % 10                            │
│                                                                         │
│  2. Ekspresi Relasional → Menghasilkan boolean                        │
│     Contoh: x > 5, age >= 18, name == "Budi"                          │
│                                                                         │
│  3. Ekspresi Logika → Menghasilkan boolean                            │
│     Contoh: (x > 0) AND (x < 100), NOT isEmpty                        │
│                                                                         │
│  4. Ekspresi String → Menghasilkan string                             │
│     Contoh: "Hello" + " " + name, firstName + lastName                │
│                                                                         │
│  CONTOH KOMPLEKS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Menghitung harga setelah diskon                             │   │
│  │  hargaAsli = 100000                                             │   │
│  │  diskon = 0.15                                                  │   │
│  │  pajak = 0.1                                                    │   │
│  │                                                                  │   │
│  │  hargaSetelahDiskon = hargaAsli * (1 - diskon)                  │   │
│  │  hargaFinal = hargaSetelahDiskon * (1 + pajak)                  │   │
│  │                                                                  │   │
│  │  // Atau dalam satu ekspresi:                                   │   │
│  │  hargaFinal = hargaAsli * (1 - diskon) * (1 + pajak)            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Contoh Program Lengkap

```
CONTOH: KALKULATOR SEDERHANA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PSEUDOCODE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  BEGIN                                                          │   │
│  │      DECLARE a, b AS FLOAT                                      │   │
│  │      DECLARE hasil AS FLOAT                                     │   │
│  │      DECLARE operator AS CHAR                                   │   │
│  │                                                                  │   │
│  │      PRINT "Masukkan bilangan pertama: "                        │   │
│  │      READ a                                                     │   │
│  │      PRINT "Masukkan operator (+, -, *, /): "                   │   │
│  │      READ operator                                              │   │
│  │      PRINT "Masukkan bilangan kedua: "                          │   │
│  │      READ b                                                     │   │
│  │                                                                  │   │
│  │      IF operator == '+' THEN                                    │   │
│  │          hasil = a + b                                          │   │
│  │      ELSEIF operator == '-' THEN                                │   │
│  │          hasil = a - b                                          │   │
│  │      ELSEIF operator == '*' THEN                                │   │
│  │          hasil = a * b                                          │   │
│  │      ELSEIF operator == '/' THEN                                │   │
│  │          IF b != 0 THEN                                         │   │
│  │              hasil = a / b                                      │   │
│  │          ELSE                                                   │   │
│  │              PRINT "Error: Pembagian dengan nol!"               │   │
│  │              EXIT                                               │   │
│  │          ENDIF                                                  │   │
│  │      ELSE                                                       │   │
│  │          PRINT "Operator tidak valid!"                          │   │
│  │          EXIT                                                   │   │
│  │      ENDIF                                                      │   │
│  │                                                                  │   │
│  │      PRINT "Hasil: " + a + " " + operator + " " + b + " = "     │   │
│  │      PRINT hasil                                                │   │
│  │  END                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Rangkuman

```
RINGKASAN CHAPTER 2

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  VARIABEL & KONSTANTA:                                                 │
│  • Variabel: penyimpanan data yang nilainya dapat berubah             │
│  • Konstanta: penyimpanan data yang nilainya tetap                    │
│  • Aturan penamaan: huruf/underscore, case-sensitive, deskriptif      │
│                                                                         │
│  TIPE DATA:                                                            │
│  • Primitif: integer, float, boolean, char, string                    │
│  • Komposit: array, struct/record, enum                               │
│                                                                         │
│  OPERATOR:                                                             │
│  • Aritmatika: + - * / % ** //                                        │
│  • Relasional: == != < > <= >=                                        │
│  • Logika: AND OR NOT                                                 │
│  • Assignment: = += -= *= /= ++ --                                    │
│                                                                         │
│  TYPE CASTING:                                                         │
│  • Implicit: otomatis (int → double)                                  │
│  • Explicit: manual, bisa kehilangan data                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Deklarasi Variabel
Deklarasikan variabel yang sesuai untuk menyimpan:
1. Nama mahasiswa
2. NIM (10 digit angka)
3. IPK (desimal)
4. Status kelulusan (ya/tidak)
5. Jumlah SKS yang diambil

### Latihan 2: Evaluasi Ekspresi
Hitung hasil ekspresi berikut (dengan x=10, y=3):
1. `x + y * 2`
2. `(x + y) * 2`
3. `x / y`
4. `x % y`
5. `x > y AND y > 0`

### Latihan 3: Type Casting
Apa output dari kode berikut?
```
a = 7 / 2      // integer division
b = 7.0 / 2    // float division
c = (int) 7.9  // casting
d = 5 + "3"    // string concat (di JS)
```

---

## 10. Referensi

1. Kernighan & Ritchie. "The C Programming Language."
2. Deitel & Deitel. "C How to Program."
3. Liang, Y. Daniel. "Introduction to Java Programming."
4. Lutz, Mark. "Learning Python."

---

## 11. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Struktur Percabangan (if, else, switch)**
- Konsep percabangan
- If-else statement
- Nested if
- Switch-case
- Ternary operator
