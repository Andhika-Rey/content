# Abstraksi (Abstraction)
**Persona:** Dr. Andi Wijaya, S.Kom., M.Cs.
**Mata Kuliah:** Pola Pikir Digital
**Kode:** 01151
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Fundamental
**Keywords:** abstraksi, abstraction, generalisasi, information hiding, encapsulation, computational thinking

---

## 1. Pendahuluan

```
ABSTRAKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Abstraksi adalah pilar ketiga Computational Thinking yang melibatkan  │
│  proses menyederhanakan masalah dengan fokus pada informasi yang       │
│  relevan dan mengabaikan detail yang tidak penting.                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "Abstraction is the elimination of the irrelevant and the             │
│  amplification of the essential."                                      │
│                                              - Robert C. Martin        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA ABSTRAKSI PENTING?                                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Mengurangi kompleksitas dengan menyembunyikan detail          │   │
│  │ • Fokus pada "apa" bukan "bagaimana"                            │   │
│  │ • Memungkinkan bekerja di level yang sesuai                     │   │
│  │ • Membuat solusi lebih general dan reusable                     │   │
│  │ • Fondasi pemrograman modern (OOP, API, dll)                    │   │
│  │ • Mempermudah komunikasi antar stakeholder                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Dasar Abstraksi

### 2.1 Definisi dan Prinsip

```
PRINSIP ABSTRAKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Abstraksi adalah proses mengidentifikasi karakteristik penting dari   │
│  suatu objek atau sistem sambil mengabaikan detail yang tidak          │
│  relevan untuk konteks tertentu.                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DUA ASPEK UTAMA:                                                      │
│                                                                         │
│  ┌────────────────────────────┐   ┌────────────────────────────┐       │
│  │       GENERALIZATION       │   │    INFORMATION HIDING      │       │
│  │     (Generalisasi)         │   │  (Penyembunyian Informasi) │       │
│  ├────────────────────────────┤   ├────────────────────────────┤       │
│  │ • Menemukan kesamaan dari  │   │ • Menyembunyikan detail    │       │
│  │   berbagai kasus           │   │   implementasi             │       │
│  │ • Membuat konsep umum      │   │ • Expose hanya interface   │       │
│  │ • Berlaku untuk banyak     │   │ • User tidak perlu tahu    │       │
│  │   situasi                  │   │   cara kerja internal      │       │
│  └────────────────────────────┘   └────────────────────────────┘       │
│                                                                         │
│  CONTOH SEDERHANA:                                                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  DUNIA NYATA:         →     ABSTRAKSI (PETA):                   │   │
│  │                                                                  │   │
│  │  • Gedung tinggi           • Titik A, B, C (lokasi)             │   │
│  │  • Pohon-pohon             • Garis (jalan)                      │   │
│  │  • Orang berjalan          • Skala jarak                        │   │
│  │  • Mobil parkir            • Nama tempat                        │   │
│  │  • Cuaca                                                        │   │
│  │  • Bau makanan             (Detail tidak relevan dihilangkan)   │   │
│  │  • Suara klakson                                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Level Abstraksi

```
LEVEL ABSTRAKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Abstraksi memiliki tingkatan dari yang paling umum (high level)       │
│  hingga yang paling detail (low level).                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Transportasi                                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  HIGH LEVEL    ┌────────────────────────────────────────────┐   │   │
│  │  (Abstrak)     │        "Transportasi"                      │   │   │
│  │                │   Alat untuk berpindah tempat              │   │   │
│  │                └────────────────────────────────────────────┘   │   │
│  │                                    │                             │   │
│  │                     ┌──────────────┼──────────────┐             │   │
│  │                     ▼              ▼              ▼             │   │
│  │  MID LEVEL    ┌──────────┐  ┌──────────┐  ┌──────────┐         │   │
│  │               │  Darat   │  │   Laut   │  │  Udara   │         │   │
│  │               └────┬─────┘  └──────────┘  └──────────┘         │   │
│  │                    │                                             │   │
│  │               ┌────┼────┐                                        │   │
│  │               ▼    ▼    ▼                                        │   │
│  │           ┌─────┐┌────┐┌─────┐                                   │   │
│  │           │Mobil││Bus ││Motor│                                   │   │
│  │           └──┬──┘└────┘└─────┘                                   │   │
│  │              │                                                   │   │
│  │  LOW LEVEL   ▼                                                   │   │
│  │  (Konkret)  "Toyota Avanza 2020,                                │   │
│  │              Plat B 1234 XY,                                     │   │
│  │              Warna Silver,                                       │   │
│  │              1.300 cc, Bensin"                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Abstraksi dalam Kehidupan Sehari-hari

### 3.1 Contoh Abstraksi

| Konteks | Detail Diabaikan | Yang Difokuskan |
|---------|------------------|-----------------|
| **Peta Jalan** | Bangunan, pohon, orang | Jalan, lokasi, jarak |
| **Menu Restoran** | Proses masak, bahan detail | Nama makanan, harga |
| **Remote TV** | Rangkaian elektronik | Tombol fungsi |
| **Jadwal Kereta** | Mesin, rel, teknisi | Jam, stasiun, harga |
| **Buku Resep** | Teknik molekuler masakan | Bahan, langkah |

### 3.2 Ilustrasi: Menggunakan ATM

```
ABSTRAKSI DALAM PENGGUNAAN ATM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA YANG USER LIHAT (High Level Abstraction):                         │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     ┌─────────────────────────────────────────────────────┐     │   │
│  │     │                    [LAYAR ATM]                       │     │   │
│  │     │                                                      │     │   │
│  │     │    1. Tarik Tunai                                   │     │   │
│  │     │    2. Transfer                                       │     │   │
│  │     │    3. Cek Saldo                                      │     │   │
│  │     │    4. Pembayaran                                     │     │   │
│  │     │                                                      │     │   │
│  │     │              [Masukkan PIN Anda]                    │     │   │
│  │     └─────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  APA YANG TERJADI DI BALIK LAYAR (Low Level - Hidden):                 │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Kartu dibaca → Magnetic strip/chip data extraction          │   │
│  │  2. PIN diverifikasi → Encrypted communication ke server        │   │
│  │  3. Request dikirim → TCP/IP, HTTPS, Bank protocol              │   │
│  │  4. Database di-query → SQL, transaction logging                │   │
│  │  5. Balance dicek → Business rules, fraud detection             │   │
│  │  6. Uang dikeluarkan → Motor control, sensor counting           │   │
│  │  7. Struk dicetak → Thermal printer protocol                    │   │
│  │  8. Session ditutup → Security cleanup                          │   │
│  │                                                                  │   │
│  │  User TIDAK PERLU TAHU semua ini untuk menggunakan ATM!        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Abstraksi dalam Programming

### 4.1 Level Abstraksi dalam Komputer

```
ABSTRACTION LAYERS IN COMPUTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Level 7: APPLICATION               (Paling Abstrak)           │   │
│  │  ────────────────────────────────────────────────────────────   │   │
│  │  Web browser, Office, Games                                     │   │
│  │  User hanya melihat interface yang mudah digunakan             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                            │                                            │
│                            ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Level 6: HIGH-LEVEL LANGUAGE                                   │   │
│  │  ────────────────────────────────────────────────────────────   │   │
│  │  Python, JavaScript, Java                                       │   │
│  │  print("Hello") - Programmer tidak perlu tahu cara print       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                            │                                            │
│                            ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Level 5: LOW-LEVEL LANGUAGE                                    │   │
│  │  ────────────────────────────────────────────────────────────   │   │
│  │  C, Assembly                                                    │   │
│  │  Direct memory access, pointers                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                            │                                            │
│                            ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Level 4: OPERATING SYSTEM                                      │   │
│  │  ────────────────────────────────────────────────────────────   │   │
│  │  Windows, Linux, macOS                                          │   │
│  │  Memory management, process scheduling, file system            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                            │                                            │
│                            ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Level 3: INSTRUCTION SET ARCHITECTURE                          │   │
│  │  ────────────────────────────────────────────────────────────   │   │
│  │  x86, ARM, MIPS                                                 │   │
│  │  CPU instructions: ADD, MOV, JMP                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                            │                                            │
│                            ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Level 2: MICROARCHITECTURE                                     │   │
│  │  ────────────────────────────────────────────────────────────   │   │
│  │  Registers, ALU, Control Unit                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                            │                                            │
│                            ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Level 1: LOGIC GATES                                           │   │
│  │  ────────────────────────────────────────────────────────────   │   │
│  │  AND, OR, NOT, XOR gates                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                            │                                            │
│                            ▼                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Level 0: HARDWARE                      (Paling Konkret)       │   │
│  │  ────────────────────────────────────────────────────────────   │   │
│  │  Transistors, electrical signals (0 dan 1)                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Data Abstraction

```
DATA ABSTRACTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Data Abstraction menyembunyikan detail bagaimana data disimpan dan   │
│  hanya mengekspos operasi yang bisa dilakukan pada data tersebut.     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Abstract Data Type (ADT) - STACK                              │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  INTERFACE (Yang User Tahu):       IMPLEMENTATION (Hidden):       │ │
│  │  ─────────────────────────         ─────────────────────────     │ │
│  │  • push(item)                      • Bisa pakai array            │ │
│  │  • pop()                           • Bisa pakai linked list      │ │
│  │  • peek()                          • Memory management           │ │
│  │  • isEmpty()                       • Resize logic                │ │
│  │  • size()                          • Error handling              │ │
│  │                                                                   │ │
│  │       ┌─────┐                         ┌───────────────────┐      │ │
│  │       │  3  │ ← top                   │ items = [1, 2, 3] │      │ │
│  │       ├─────┤                         │ top = 2           │      │ │
│  │       │  2  │                         │ capacity = 10     │      │ │
│  │       ├─────┤                         └───────────────────┘      │ │
│  │       │  1  │                                                     │ │
│  │       └─────┘                                                     │ │
│  │                                                                   │ │
│  │  User hanya perlu tahu: "push menambah, pop mengambil"           │ │
│  │  User TIDAK perlu tahu: array atau linked list                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Procedural Abstraction

```
PROCEDURAL ABSTRACTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Procedural Abstraction menyembunyikan detail implementasi suatu      │
│  fungsi/prosedur. User hanya perlu tahu input dan output.             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Function sort()                                               │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  PENGGUNAAN (Abstraksi):                                         │ │
│  │  ─────────────────────────                                       │ │
│  │  numbers = [5, 2, 8, 1, 9]                                       │ │
│  │  sorted_numbers = sort(numbers)                                  │ │
│  │  # Hasil: [1, 2, 5, 8, 9]                                        │ │
│  │                                                                   │ │
│  │  User HANYA PERLU TAHU:                                          │ │
│  │  • Input: array tidak terurut                                    │ │
│  │  • Output: array terurut                                         │ │
│  │                                                                   │ │
│  │  ─────────────────────────────────────────────────────────────   │ │
│  │                                                                   │ │
│  │  IMPLEMENTASI (Hidden):                                          │ │
│  │  ─────────────────────────                                       │ │
│  │  Bisa menggunakan:                                               │ │
│  │  • Quick Sort (O(n log n) average)                               │ │
│  │  • Merge Sort (O(n log n) guaranteed)                            │ │
│  │  • Tim Sort (hybrid, used in Python)                             │ │
│  │  • Intro Sort (hybrid, used in C++)                              │ │
│  │                                                                   │ │
│  │  Detail yang disembunyikan:                                      │ │
│  │  • Pivot selection strategy                                      │ │
│  │  • Recursion vs iteration                                        │ │
│  │  • Memory usage optimization                                     │ │
│  │  • Stability considerations                                      │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Abstraksi dalam OOP

### 5.1 Class sebagai Abstraksi

```
CLASS ABSTRACTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Class dalam OOP adalah bentuk abstraksi dari real-world objects.      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  REAL WORLD:                    CLASS (ABSTRAKSI):                     │
│                                                                         │
│  ┌─────────────────────┐        ┌─────────────────────────────────┐    │
│  │   Mobil Avanza      │        │  class Car:                     │    │
│  │                     │        │                                 │    │
│  │   • Warna: Silver   │   →    │    # Attributes (Data)          │    │
│  │   • Plat: B 1234 XY │        │    brand: string                │    │
│  │   • Mesin: 1300cc   │        │    color: string                │    │
│  │   • Bahan bakar: 40L│        │    fuel_level: number           │    │
│  │   • Ban: 4          │        │                                 │    │
│  │   • Spion: 2        │        │    # Methods (Behavior)         │    │
│  │   • Knalpot: 1      │        │    start()                      │    │
│  │   • dst...          │        │    accelerate()                 │    │
│  │                     │        │    brake()                      │    │
│  │   Bisa:             │        │    refuel(amount)               │    │
│  │   • Dinyalakan      │        │                                 │    │
│  │   • Digas           │        └─────────────────────────────────┘    │
│  │   • Direm           │                                               │
│  │   • Diisi bensin    │        Hanya atribut dan method PENTING      │
│  │   • dll             │        yang dimasukkan ke class!             │
│  └─────────────────────┘                                               │
│                                                                         │
│  YANG DIABAIKAN:                                                       │
│  • Jumlah baut di mesin                                               │
│  • Warna kabel dalam dashboard                                        │
│  • Material jok                                                        │
│  • dll (tidak relevan untuk use case)                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Interface dan Abstract Class

| Konsep | Deskripsi | Contoh |
|--------|-----------|--------|
| **Interface** | Kontrak yang mendefinisikan method tanpa implementasi | `interface Drawable { draw(); }` |
| **Abstract Class** | Class incomplete yang tidak bisa di-instantiate | `abstract class Animal { abstract speak(); }` |
| **Encapsulation** | Bundling data + methods, hide internal state | `private balance; public getBalance()` |
| **Polymorphism** | Satu interface, banyak implementasi | `shape.draw()` bisa circle atau square |

---

## 6. API sebagai Abstraksi

### 6.1 Konsep API

```
API (APPLICATION PROGRAMMING INTERFACE)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  API adalah abstraksi yang memungkinkan komunikasi antar sistem        │
│  tanpa perlu mengetahui detail implementasi internal.                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Weather API                                                   │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │  YOUR APP                         WEATHER SERVICE                │ │
│  │  ─────────                        ───────────────                │ │
│  │                                                                   │ │
│  │  ┌─────────────┐                  ┌─────────────────────────────┐│ │
│  │  │             │   HTTP Request   │  • Satellites              ││ │
│  │  │  function   │ ────────────────▶│  • Weather stations        ││ │
│  │  │ getWeather  │                  │  • Complex algorithms      ││ │
│  │  │ (city)      │                  │  • Database clusters       ││ │
│  │  │             │   JSON Response  │  • ML predictions          ││ │
│  │  │             │ ◀────────────────│  • Caching systems         ││ │
│  │  └─────────────┘                  └─────────────────────────────┘│ │
│  │                                                                   │ │
│  │  API Endpoint:                                                   │ │
│  │  GET /api/weather?city=Jakarta                                   │ │
│  │                                                                   │ │
│  │  Response:                                                       │ │
│  │  {                                                               │ │
│  │    "city": "Jakarta",                                            │ │
│  │    "temp": 32,                                                   │ │
│  │    "condition": "Sunny"                                          │ │
│  │  }                                                               │ │
│  │                                                                   │ │
│  │  Developer TIDAK PERLU TAHU:                                     │ │
│  │  • Bagaimana data dikumpulkan                                    │ │
│  │  • Storage architecture                                          │ │
│  │  • Prediction algorithms                                         │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Teknik Abstraksi

### 7.1 Strategi Abstraksi

```
STRATEGI ABSTRAKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. IDENTIFY THE ESSENTIAL                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Pertanyaan: "Apa yang HARUS ada untuk masalah ini?"            │   │
│  │                                                                  │   │
│  │  Contoh Online Shop:                                            │   │
│  │  Essential: User, Product, Cart, Order, Payment                 │   │
│  │  Non-essential (awalnya): Reviews, Wishlist, Recommendations    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. HIDE THE COMPLEXITY                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Pertanyaan: "Detail apa yang user tidak perlu tahu?"           │   │
│  │                                                                  │   │
│  │  Contoh Payment:                                                │   │
│  │  User sees: "Pay Now" button                                    │   │
│  │  Hidden: Encryption, fraud check, bank API, retry logic         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. DEFINE CLEAR INTERFACES                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Pertanyaan: "Bagaimana cara berkomunikasi dengan komponen?"    │   │
│  │                                                                  │   │
│  │  Contoh Database Module:                                        │   │
│  │  Interface: save(data), find(id), update(id, data), delete(id) │   │
│  │  Hidden: Connection pooling, query optimization, caching        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. LAYER YOUR ABSTRACTIONS                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Pertanyaan: "Bagaimana menyusun abstraksi bertingkat?"         │   │
│  │                                                                  │   │
│  │  UI Layer → Service Layer → Repository Layer → Database         │   │
│  │  (Each layer hides the layer below it)                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Checklist Abstraksi

| No | Pertanyaan | Tujuan |
|----|------------|--------|
| 1 | Apa tujuan utama komponen ini? | Identifikasi fokus |
| 2 | Informasi apa yang esensial? | Filter yang penting |
| 3 | Detail apa yang bisa disembunyikan? | Reduce complexity |
| 4 | Bagaimana interface yang jelas? | Define contract |
| 5 | Apakah level abstraksi sudah tepat? | Balance simplicity |

---

## 8. Generalisasi vs Spesialisasi

### 8.1 Konsep

```
GENERALISASI vs SPESIALISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GENERALISASI:                     SPESIALISASI:                       │
│  Dari spesifik → umum              Dari umum → spesifik                │
│                                                                         │
│       ┌────────────────┐                 ┌────────────────┐             │
│       │    VEHICLE     │                 │    VEHICLE     │             │
│       └───────┬────────┘                 └───────┬────────┘             │
│               │                                  │                      │
│     Generalize│                        Specialize│                      │
│               │                                  │                      │
│       ┌───────┴────────┐                 ┌───────┴────────┐             │
│       │      CAR       │                 │      CAR       │             │
│       └───────┬────────┘                 └───────┬────────┘             │
│               │                                  │                      │
│     Generalize│                        Specialize│                      │
│               │                                  │                      │
│       ┌───────┴────────┐                 ┌───────┴────────┐             │
│       │  Toyota Avanza │                 │  SPORTS CAR    │             │
│       │   2020 Silver  │                 │                │             │
│       └────────────────┘                 └───────┬────────┘             │
│                                                  │                      │
│                                          ┌───────┴────────┐             │
│                                          │  Ferrari 488   │             │
│                                          │   Red 2023     │             │
│                                          └────────────────┘             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KAPAN GENERALISASI?              KAPAN SPESIALISASI?                  │
│  • Buat reusable components       • Butuh behavior khusus              │
│  • Reduce code duplication        • Override default behavior          │
│  • Build frameworks/libraries     • Handle edge cases                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Common Pitfalls

### 9.1 Kesalahan Umum

```
COMMON ABSTRACTION PITFALLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ❌ WRONG ABSTRACTION                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Abstraksi yang tidak sesuai dengan domain                     │   │
│  │ • Forcing similarity yang sebenarnya tidak ada                  │   │
│  │                                                                  │   │
│  │ Contoh buruk: class Animal { fly(); swim(); bark(); }           │   │
│  │ (Tidak semua hewan bisa terbang, berenang, DAN menggonggong)   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ❌ LEAKY ABSTRACTION                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Detail implementasi "bocor" ke user                           │   │
│  │ • User harus tahu internal untuk menggunakan dengan benar      │   │
│  │                                                                  │   │
│  │ Contoh: Database abstraction yang masih expose SQL errors      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ❌ OVER-ABSTRACTION                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Terlalu banyak layer abstraksi                                │   │
│  │ • Simple things jadi complicated                                │   │
│  │ • "Astronaut Architecture"                                      │   │
│  │                                                                  │   │
│  │ Contoh: 10 layer abstraction untuk simple CRUD                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ❌ PREMATURE ABSTRACTION                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Membuat abstraksi sebelum memahami domain                     │   │
│  │ • Abstraksi berdasar prediksi bukan kebutuhan nyata            │   │
│  │                                                                  │   │
│  │ Tip: "Wait until you have 3 examples before abstracting"       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RINGKASAN ABSTRAKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DEFINISI                                                           │
│     • Fokus pada yang penting, abaikan detail tidak relevan           │
│     • Pilar ketiga Computational Thinking                             │
│                                                                         │
│  2. DUA ASPEK UTAMA                                                    │
│     • Generalization: temukan kesamaan, buat konsep umum              │
│     • Information Hiding: sembunyikan implementasi                    │
│                                                                         │
│  3. LEVEL ABSTRAKSI                                                    │
│     • High level (abstrak) → Low level (konkret)                      │
│     • Setiap level menyembunyikan detail level di bawahnya           │
│                                                                         │
│  4. PENERAPAN                                                          │
│     • Data Abstraction: ADT (Stack, Queue, etc)                       │
│     • Procedural Abstraction: Functions                               │
│     • OOP: Class, Interface, Encapsulation                            │
│     • System: API, Microservices                                      │
│                                                                         │
│  5. BEST PRACTICES                                                     │
│     • Identify the essential                                          │
│     • Hide the complexity                                             │
│     • Define clear interfaces                                         │
│     • Avoid over/under abstraction                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Identifikasi Level Abstraksi

```
SOAL:

Urutkan dari yang paling abstrak ke paling konkret:

1. Untuk konsep "Komunikasi":
   a. WhatsApp chat
   b. Berbagi informasi
   c. Mengirim pesan "Halo" ke Budi jam 10:30
   d. Text messaging

2. Untuk konsep "Penyimpanan Data":
   a. Cloud storage
   b. Google Drive folder "Documents"
   c. Menyimpan informasi digital
   d. File "laporan.pdf" berukuran 2MB

Jawaban: ?
```

### Latihan 2: Desain Abstraksi

```
SOAL:

Rancang class abstraksi untuk sistem berikut. Tentukan:
- Atribut essential
- Method yang dibutuhkan
- Detail yang disembunyikan

1. SISTEM PERPUSTAKAAN
   Objek: Buku
   
   Atribut essential: ?
   Methods: ?
   Hidden details: ?

2. SISTEM E-WALLET
   Objek: Wallet
   
   Atribut essential: ?
   Methods: ?
   Hidden details: ?

3. SISTEM MUSIK STREAMING
   Objek: Song
   
   Atribut essential: ?
   Methods: ?
   Hidden details: ?
```

### Latihan 3: Identifikasi Pitfall

```
SOAL:

Identifikasi masalah abstraksi dan berikan perbaikan:

1. class Shape:
     def calculate_area(self):
         pass
     def calculate_volume(self):  # 2D shape punya volume?
         pass
     def get_color(self):         # Apakah warna essential?
         pass
     def play_sound(self):        # Shape play sound?
         pass
   
   Masalah: ?
   Perbaikan: ?

2. Sebuah API mengembalikan:
   {
     "user": {...},
     "sql_query": "SELECT * FROM users...",  # Exposing SQL
     "execution_time_ms": 45,                 # Internal metric
     "server_node": "db-replica-3"            # Infrastructure detail
   }
   
   Masalah: ?
   Perbaikan: ?
```

---

## 12. Referensi

1. Wing, Jeannette M. "Computational Thinking." *Communications of the ACM*, 2006.
2. Martin, Robert C. "Clean Architecture." Prentice Hall, 2017.
3. Gamma, Erich, et al. "Design Patterns." Addison-Wesley, 1994.
4. Abelson, Harold. "Structure and Interpretation of Computer Programs." MIT Press.
5. BBC Bitesize. Abstraction in Computational Thinking.

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Desain Algoritma**
- Pengertian dan karakteristik algoritma
- Representasi algoritma
- Flowchart dan pseudocode
- Algoritma dasar
