# Pattern Recognition (Pengenalan Pola)
**Persona:** Dr. Andi Wijaya, S.Kom., M.Cs.
**Mata Kuliah:** Pola Pikir Digital
**Kode:** 01151
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Fundamental
**Keywords:** pattern recognition, pengenalan pola, similarity, regularity, data pattern, computational thinking

---

## 1. Pendahuluan

```
PATTERN RECOGNITION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Pattern Recognition adalah pilar kedua Computational Thinking yang    │
│  melibatkan kemampuan menemukan kesamaan, keteraturan, atau tren      │
│  dalam data atau masalah.                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "The human brain is a pattern-seeking machine."                       │
│                                              - Ray Kurzweil            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA PATTERN RECOGNITION PENTING?                                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Solusi yang sudah ada bisa digunakan ulang                    │   │
│  │ • Memahami satu pola = menyelesaikan banyak masalah             │   │
│  │ • Dasar dari machine learning dan AI                            │   │
│  │ • Mempercepat proses problem solving                            │   │
│  │ • Membantu prediksi dan antisipasi                              │   │
│  │ • Fondasi untuk generalisasi solusi                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Dasar Pattern Recognition

### 2.1 Definisi dan Komponen

```
KOMPONEN PATTERN RECOGNITION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Pattern Recognition adalah proses mengidentifikasi kesamaan,          │
│  keteraturan, atau hubungan antar elemen dalam data atau masalah      │
│  yang dapat digunakan untuk memprediksi atau menyelesaikan masalah.   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPONEN UTAMA:                                                       │
│                                                                         │
│  ┌───────────────┐   ┌───────────────┐   ┌───────────────┐            │
│  │  SIMILARITY   │   │  REGULARITY   │   │    TREND      │            │
│  │  (Kesamaan)   │   │ (Keteraturan) │   │    (Tren)     │            │
│  └───────┬───────┘   └───────┬───────┘   └───────┬───────┘            │
│          │                   │                   │                     │
│          ▼                   ▼                   ▼                     │
│  ┌───────────────────────────────────────────────────────────────┐    │
│  │ • Elemen mirip    • Berulang secara  • Perubahan konsis-     │    │
│  │   satu sama lain    teratur            ten dari waktu        │    │
│  │ • Karakteristik   • Interval tetap    ke waktu               │    │
│  │   yang sama       • Predictable      • Bisa naik/turun      │    │
│  └───────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  PROSES PENGENALAN POLA:                                               │
│                                                                         │
│  [Observe] → [Compare] → [Identify Pattern] → [Generalize] → [Apply]  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Jenis-jenis Pola

| Jenis Pola | Deskripsi | Contoh |
|------------|-----------|--------|
| **Sequential** | Urutan yang mengikuti aturan tertentu | 2, 4, 6, 8... (kelipatan 2) |
| **Geometric** | Pola berbasis perkalian/pembagian | 3, 9, 27, 81... (×3) |
| **Fibonacci** | Jumlah dua elemen sebelumnya | 1, 1, 2, 3, 5, 8, 13... |
| **Repetitive** | Pengulangan tetap | ABAB, ABCABC |
| **Spatial** | Pola dalam ruang/visual | Grid, symmetry |
| **Temporal** | Pola berdasar waktu | Peak hour traffic |
| **Behavioral** | Pola perilaku | User click patterns |

---

## 3. Pola dalam Matematika

### 3.1 Pola Bilangan

```
POLA BILANGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ARITMATIKA (Beda Tetap)                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Deret: 5, 8, 11, 14, 17, ?                                     │   │
│  │  Analisis: +3, +3, +3, +3                                       │   │
│  │  Rumus: Un = a + (n-1)d, dimana a=5, d=3                       │   │
│  │  Jawaban: 17 + 3 = 20                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. GEOMETRI (Rasio Tetap)                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Deret: 2, 6, 18, 54, ?                                         │   │
│  │  Analisis: ×3, ×3, ×3                                           │   │
│  │  Rumus: Un = a × r^(n-1), dimana a=2, r=3                      │   │
│  │  Jawaban: 54 × 3 = 162                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. FIBONACCI                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Deret: 1, 1, 2, 3, 5, 8, 13, ?                                 │   │
│  │  Analisis: Fn = Fn-1 + Fn-2                                     │   │
│  │  Jawaban: 8 + 13 = 21                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. KUADRAT/PANGKAT                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Deret: 1, 4, 9, 16, 25, ?                                      │   │
│  │  Analisis: 1², 2², 3², 4², 5²                                   │   │
│  │  Jawaban: 6² = 36                                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. PRIMA                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Deret: 2, 3, 5, 7, 11, 13, ?                                   │   │
│  │  Analisis: Bilangan yang hanya habis dibagi 1 dan dirinya      │   │
│  │  Jawaban: 17                                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Teknik Identifikasi

| Teknik | Langkah | Contoh |
|--------|---------|--------|
| **Cari Selisih** | Hitung beda antar angka | 5,8,11,14 → beda 3 |
| **Cari Rasio** | Hitung hasil bagi antar angka | 2,6,18 → rasio 3 |
| **Selisih Bertingkat** | Jika selisih tidak tetap, cari selisih dari selisih | 1,4,9,16 → selisih: 3,5,7 → selisih kedua: 2,2 |
| **Cari Hubungan** | Lihat hubungan dengan posisi | Posisi ke-n, nilai = n² |

---

## 4. Pola dalam Data

### 4.1 Pola Data Tabular

```
POLA DALAM DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH: Data Penjualan                                                │
│                                                                         │
│  ┌──────────┬─────────┬────────┬─────────┬──────────────────────────┐  │
│  │  Bulan   │ Penjual │ Produk │ Revenue │ Pattern Identified       │  │
│  ├──────────┼─────────┼────────┼─────────┼──────────────────────────┤  │
│  │  Jan     │  Andi   │  A     │  1000   │                          │  │
│  │  Feb     │  Andi   │  A     │  1200   │ Andi selalu jual A       │  │
│  │  Mar     │  Andi   │  A     │  1100   │ Revenue Andi: 1000-1200  │  │
│  │  Jan     │  Budi   │  B     │  2000   │                          │  │
│  │  Feb     │  Budi   │  B     │  2500   │ Budi selalu jual B       │  │
│  │  Mar     │  Budi   │  B     │  2300   │ Revenue Budi: 2000-2500  │  │
│  │  Jan     │  Cici   │  A,B   │  1500   │                          │  │
│  │  Feb     │  Cici   │  A,B   │  1800   │ Cici jual mix            │  │
│  │  Mar     │  Cici   │  A,B   │  1600   │ Revenue naik di Feb      │  │
│  └──────────┴─────────┴────────┴─────────┴──────────────────────────┘  │
│                                                                         │
│  POLA YANG DITEMUKAN:                                                  │
│  1. Setiap penjual punya spesialisasi produk                          │
│  2. Februari cenderung revenue tertinggi                               │
│  3. Produk B menghasilkan revenue lebih tinggi dari A                 │
│  4. Semua penjual mengalami penurunan di Maret                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Pola Time Series

```
TIME SERIES PATTERNS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. TREND (Kecenderungan Jangka Panjang)                               │
│                                                                         │
│     │                              ****                                 │
│     │                         ****                                      │
│     │                    ****                                           │
│     │               ****                                                │
│     │          ****         UPWARD TREND                                │
│     │     ****                                                          │
│     └─────────────────────────────────────►                            │
│                    Time                                                 │
│                                                                         │
│  2. SEASONALITY (Pola Musiman)                                         │
│                                                                         │
│     │    *           *           *                                      │
│     │   * *         * *         * *                                     │
│     │  *   *       *   *       *   *     REPEATING PATTERN              │
│     │ *     *     *     *     *     *                                   │
│     │*       *   *       *   *       *                                  │
│     └─────────────────────────────────────►                            │
│       Q1  Q2  Q3  Q4  Q1  Q2  Q3  Q4                                   │
│                                                                         │
│  3. CYCLICAL (Siklus Ekonomi)                                          │
│                                                                         │
│     │      ***                  ***                                     │
│     │    **   **              **   **                                   │
│     │  **       **          **       **     ECONOMIC CYCLES             │
│     │**           **      **           **                               │
│     └─────────────────────────────────────►                            │
│       Boom  Recession  Recovery  Boom                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Pola dalam Programming

### 5.1 Code Patterns

```
POLA DALAM KODE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. REPETITIVE CODE (Kandidat untuk Loop)                              │
│                                                                         │
│  SEBELUM (Tanpa Pattern Recognition):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  console.log("Hello User 1");                                   │   │
│  │  console.log("Hello User 2");                                   │   │
│  │  console.log("Hello User 3");                                   │   │
│  │  console.log("Hello User 4");                                   │   │
│  │  console.log("Hello User 5");                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POLA: "Hello User" + angka (1 sampai 5)                               │
│                                                                         │
│  SESUDAH (Dengan Pattern Recognition):                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  for (let i = 1; i <= 5; i++) {                                 │   │
│  │      console.log("Hello User " + i);                            │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. SIMILAR FUNCTIONS (Kandidat untuk Abstraksi)                       │
│                                                                         │
│  SEBELUM:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  function calculateAreaSquare(side) { return side * side; }     │   │
│  │  function calculateAreaRect(l, w) { return l * w; }             │   │
│  │  function calculateAreaTriangle(b, h) { return 0.5 * b * h; }   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POLA: Semua menghitung area dengan formula berbeda                    │
│                                                                         │
│  SESUDAH (Strategy Pattern):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  const areaCalculators = {                                      │   │
│  │    square: (s) => s * s,                                        │   │
│  │    rectangle: (l, w) => l * w,                                  │   │
│  │    triangle: (b, h) => 0.5 * b * h                              │   │
│  │  };                                                             │   │
│  │  function calculateArea(shape, ...args) {                       │   │
│  │    return areaCalculators[shape](...args);                      │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Design Patterns

| Pattern | Masalah | Solusi |
|---------|---------|--------|
| **Singleton** | Butuh satu instance saja | Class dengan instance tunggal |
| **Factory** | Pembuatan objek kompleks | Method untuk create objects |
| **Observer** | Notifikasi perubahan state | Subscribe/publish mechanism |
| **Strategy** | Algoritma yang bisa diganti | Interface untuk berbagai algoritma |
| **Iterator** | Akses elemen secara berurutan | Standar iteration protocol |

---

## 6. Pola dalam Problem Solving

### 6.1 Recognizing Similar Problems

```
MENGENALI MASALAH SERUPA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH: Berbagai Masalah, Satu Pola Solusi                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ MASALAH 1: Cari buku di perpustakaan yang terurut alphabetis   │   │
│  │ MASALAH 2: Cari kata dalam kamus                                │   │
│  │ MASALAH 3: Cari angka dalam array terurut                       │   │
│  │ MASALAH 4: Debugging dengan mempersempit area error             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POLA YANG SAMA: Semua bisa diselesaikan dengan BINARY SEARCH         │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    BINARY SEARCH                                │   │
│  │                                                                  │   │
│  │  [1] [2] [3] [4] [5] [6] [7] [8] [9] [10]                       │   │
│  │                    ↑                                             │   │
│  │                  middle                                          │   │
│  │                                                                  │   │
│  │  Target = 8? → 8 > 5 → cari di kanan                           │   │
│  │                                                                  │   │
│  │              [6] [7] [8] [9] [10]                               │   │
│  │                    ↑                                             │   │
│  │                  middle = 8 ✓ FOUND!                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEUNTUNGAN PATTERN RECOGNITION:                                       │
│  • Tidak perlu "reinvent the wheel"                                   │
│  • Solusi sudah teruji dan optimal (O(log n))                        │
│  • Dapat langsung diterapkan                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Pattern Matching Table

| Karakteristik Masalah | Pattern | Algoritma/Teknik |
|-----------------------|---------|------------------|
| Data terurut, cari elemen | Binary Search | Divide in half |
| Butuh urutan optimal | Sorting | Quick/Merge Sort |
| Path terpendek | Graph Traversal | BFS/Dijkstra |
| Keputusan optimal per tahap | Greedy | Select best local option |
| Sub-problem overlapping | Dynamic Programming | Memoization |
| Generate semua kemungkinan | Backtracking | Try all, rollback |

---

## 7. Teknik Pattern Recognition

### 7.1 Metode Identifikasi

```
TEKNIK IDENTIFIKASI POLA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. COMPARISON (Perbandingan)                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Bandingkan elemen-elemen secara berpasangan                  │   │
│  │  • Cari kesamaan dan perbedaan                                  │   │
│  │  • Kelompokkan yang serupa                                      │   │
│  │                                                                  │   │
│  │  Contoh: A=2, B=4, C=6, D=8 → Semua genap, beda 2               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. VISUALIZATION (Visualisasi)                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Plot data dalam grafik                                       │   │
│  │  • Gambar diagram atau flowchart                                │   │
│  │  • Buat tabel untuk melihat hubungan                           │   │
│  │                                                                  │   │
│  │  Contoh: Scatter plot menunjukkan korelasi linear               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. GROUPING (Pengelompokan)                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Kategorikan berdasar karakteristik                           │   │
│  │  • Cluster data yang mirip                                      │   │
│  │  • Identifikasi outliers                                        │   │
│  │                                                                  │   │
│  │  Contoh: Pelanggan dikelompokkan jadi High/Medium/Low value    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. TESTING HYPOTHESIS (Uji Hipotesis)                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Buat dugaan tentang pola                                     │   │
│  │  • Uji dengan data baru                                         │   │
│  │  • Konfirmasi atau revisi                                       │   │
│  │                                                                  │   │
│  │  Contoh: "Penjualan naik di akhir bulan" → Cek 3 bulan data    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Studi Kasus

### 8.1 Case: Optimasi Proses CRUD

```
STUDI KASUS: PATTERN DALAM CRUD OPERATIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH: Banyak kode repetitif untuk entities berbeda                 │
│                                                                         │
│  SEBELUM (Tanpa Pattern Recognition):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // User CRUD                                                   │   │
│  │  async function createUser(data) { ... }                        │   │
│  │  async function getUser(id) { ... }                             │   │
│  │  async function updateUser(id, data) { ... }                    │   │
│  │  async function deleteUser(id) { ... }                          │   │
│  │                                                                  │   │
│  │  // Product CRUD (hampir sama!)                                 │   │
│  │  async function createProduct(data) { ... }                     │   │
│  │  async function getProduct(id) { ... }                          │   │
│  │  async function updateProduct(id, data) { ... }                 │   │
│  │  async function deleteProduct(id) { ... }                       │   │
│  │                                                                  │   │
│  │  // Order CRUD (sama lagi!)                                     │   │
│  │  async function createOrder(data) { ... }                       │   │
│  │  ...                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POLA YANG DIIDENTIFIKASI:                                             │
│  • Semua entity punya operasi CRUD yang sama                          │
│  • Perbedaan hanya pada nama entity dan tabel                         │
│  • Logic untuk validasi dan DB operation serupa                        │
│                                                                         │
│  SESUDAH (Generic CRUD):                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  function createCRUDOperations(entityName, table) {             │   │
│  │    return {                                                     │   │
│  │      create: async (data) => db.insert(table, data),           │   │
│  │      get: async (id) => db.findOne(table, id),                 │   │
│  │      update: async (id, data) => db.update(table, id, data),   │   │
│  │      delete: async (id) => db.delete(table, id)                │   │
│  │    };                                                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  const UserCRUD = createCRUDOperations('User', 'users');       │   │
│  │  const ProductCRUD = createCRUDOperations('Product', 'products');│   │
│  │  const OrderCRUD = createCRUDOperations('Order', 'orders');    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HASIL:                                                                │
│  • Kode lebih singkat dan DRY (Don't Repeat Yourself)                 │
│  • Mudah menambah entity baru                                         │
│  • Bug fix di satu tempat berlaku untuk semua                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Pattern Recognition dalam AI/ML

### 9.1 Konsep Dasar

```
PATTERN RECOGNITION DALAM MACHINE LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Machine Learning pada dasarnya adalah automated pattern recognition:  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  [Training Data] → [ML Algorithm] → [Learned Pattern/Model]    │   │
│  │                                              │                   │   │
│  │                                              ▼                   │   │
│  │  [New Data] ──────────────────────────→ [Prediction]           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH APLIKASI:                                                      │
│                                                                         │
│  ┌─────────────────┬──────────────────────────────────────────────┐   │
│  │ Image Recog.    │ Pattern: Bentuk, warna, tekstur dalam gambar│   │
│  ├─────────────────┼──────────────────────────────────────────────┤   │
│  │ Spam Filter     │ Pattern: Kata-kata dan format spam          │   │
│  ├─────────────────┼──────────────────────────────────────────────┤   │
│  │ Recommendation  │ Pattern: Preferensi user yang mirip          │   │
│  ├─────────────────┼──────────────────────────────────────────────┤   │
│  │ Fraud Detection │ Pattern: Transaksi anomali                   │   │
│  ├─────────────────┼──────────────────────────────────────────────┤   │
│  │ Voice Recog.    │ Pattern: Frekuensi dan tone suara           │   │
│  └─────────────────┴──────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RINGKASAN PATTERN RECOGNITION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DEFINISI                                                           │
│     • Kemampuan menemukan kesamaan, keteraturan, atau tren            │
│     • Pilar kedua Computational Thinking                             │
│                                                                         │
│  2. JENIS POLA                                                         │
│     • Sequential, Geometric, Fibonacci, Repetitive                    │
│     • Spatial, Temporal, Behavioral                                   │
│                                                                         │
│  3. TEKNIK IDENTIFIKASI                                                │
│     • Comparison, Visualization, Grouping, Hypothesis Testing         │
│                                                                         │
│  4. APLIKASI                                                           │
│     • Matematika: deret bilangan                                      │
│     • Programming: loop, design patterns, refactoring                 │
│     • Data: trend, seasonality                                        │
│     • AI/ML: automated pattern recognition                            │
│                                                                         │
│  5. MANFAAT                                                            │
│     • Reuse solusi yang sudah ada                                     │
│     • Mempercepat problem solving                                     │
│     • Generalisasi untuk masalah serupa                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Temukan Pola

```
SOAL:

Temukan pola dan tentukan nilai berikutnya:

1. 1, 3, 6, 10, 15, 21, ?
   Hint: Lihat selisih antar angka

2. A1, B2, D4, G7, K11, ?
   Hint: Huruf naik berapa? Angka naik berapa?

3. 2, 12, 36, 80, 150, ?
   Hint: Coba faktorkan setiap angka

4. 1, 11, 21, 1211, 111221, ?
   Hint: Baca angkanya (Look-and-Say sequence)

5. 0, 1, 1, 2, 4, 7, 13, 24, ?
   Hint: Mirip Fibonacci tapi dengan 3 angka
```

### Latihan 2: Pattern dalam Code

```
SOAL:

Identifikasi pola dan refactor kode berikut:

// Sebelum
function validateAge(age) {
  if (age < 0) return false;
  if (age > 150) return false;
  return true;
}

function validateScore(score) {
  if (score < 0) return false;
  if (score > 100) return false;
  return true;
}

function validatePercentage(pct) {
  if (pct < 0) return false;
  if (pct > 100) return false;
  return true;
}

// Tugas: Buat versi refactored dengan mengenali polanya
```

### Latihan 3: Problem Pattern Matching

```
SOAL:

Untuk setiap masalah, identifikasi pola solusi yang sesuai:

1. Mencari jalur terpendek dari Jakarta ke Surabaya melewati beberapa kota
   Pola: ?
   
2. Menentukan kombinasi koin minimum untuk kembalian Rp 7.350
   Pola: ?
   
3. Mengecek apakah susunan kurung buka dan tutup valid: "((()))"
   Pola: ?
   
4. Mencari semua kemungkinan password 4 digit
   Pola: ?
```

---

## 12. Referensi

1. Wing, Jeannette M. "Computational Thinking." *Communications of the ACM*, 2006.
2. Bishop, Christopher M. "Pattern Recognition and Machine Learning." Springer, 2006.
3. Gamma, Erich, et al. "Design Patterns." Addison-Wesley, 1994.
4. BBC Bitesize. Pattern Recognition in Computational Thinking.
5. Google for Education. Exploring Computational Thinking.

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Abstraksi (Abstraction)**
- Konsep dan level abstraksi
- Abstraksi dalam programming
- Information hiding
- Generalisasi vs Spesialisasi
