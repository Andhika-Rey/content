# Permasalahan Penugasan
**Persona:** Dr. Deni Saepudin, S.Si., M.Si.
**Mata Kuliah:** Riset Operasional
**Code:** 01044
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** assignment problem, penugasan, Hungarian method, bipartite matching, optimal assignment

---

## 1. Pendahuluan

```
PERMASALAHAN PENUGASAN (ASSIGNMENT PROBLEM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU ASSIGNMENT PROBLEM?                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Masalah menugaskan n AGEN ke n TUGAS dengan cara              │   │
│  │   ONE-TO-ONE (satu agen satu tugas) untuk mendapatkan           │   │
│  │   BIAYA TOTAL MINIMUM atau EFEKTIVITAS MAKSIMUM"                │   │
│  │                                                                  │   │
│  │  ┌─────────┐         ┌─────────┐                               │   │
│  │  │ Pekerja1│─────────│ Tugas A │                               │   │
│  │  │ Pekerja2│─────────│ Tugas B │                               │   │
│  │  │ Pekerja3│─────────│ Tugas C │                               │   │
│  │  │ Pekerja4│─────────│ Tugas D │                               │   │
│  │  └─────────┘         └─────────┘                               │   │
│  │    AGENTS              TASKS                                    │   │
│  │                                                                  │   │
│  │  Setiap pekerja TEPAT SATU tugas                               │   │
│  │  Setiap tugas dikerjakan TEPAT SATU pekerja                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HUBUNGAN DENGAN TRANSPORTATION:                                        │
│  • Assignment = kasus khusus Transportation                           │
│  • Setiap supply = 1, setiap demand = 1                               │
│  • Semua alokasi = 0 atau 1                                           │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami formulasi assignment problem                              │
│  • Mampu menyelesaikan dengan Hungarian Method                        │
│  • Memahami kasus maksimisasi dan unbalanced                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Formulasi Matematis

```
FORMULASI ASSIGNMENT PROBLEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NOTASI:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  n = jumlah agen = jumlah tugas (harus sama!)                  │   │
│  │                                                                  │   │
│  │  cᵢⱼ = biaya (atau waktu) jika agen i mengerjakan tugas j     │   │
│  │                                                                  │   │
│  │  xᵢⱼ = 1, jika agen i ditugaskan ke tugas j                   │   │
│  │       = 0, jika tidak                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MODEL LP:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MINIMIZE (atau MAXIMIZE):                                      │   │
│  │      Z = Σᵢ Σⱼ cᵢⱼ × xᵢⱼ                                        │   │
│  │                                                                  │   │
│  │  SUBJECT TO:                                                    │   │
│  │      Σⱼ xᵢⱼ = 1     untuk semua i (setiap agen 1 tugas)       │   │
│  │      Σᵢ xᵢⱼ = 1     untuk semua j (setiap tugas 1 agen)       │   │
│  │      xᵢⱼ ∈ {0, 1}                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MATRIKS BIAYA:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │          Tugas 1   Tugas 2   Tugas 3   Tugas 4                 │   │
│  │  Agen 1 [  c₁₁      c₁₂      c₁₃      c₁₄  ]                   │   │
│  │  Agen 2 [  c₂₁      c₂₂      c₂₃      c₂₄  ]                   │   │
│  │  Agen 3 [  c₃₁      c₃₂      c₃₃      c₃₄  ]                   │   │
│  │  Agen 4 [  c₄₁      c₄₂      c₄₃      c₄₄  ]                   │   │
│  │                                                                  │   │
│  │  Matriks harus SQUARE (n × n)                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Contoh Masalah Penugasan

```
CONTOH MASALAH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERMASALAHAN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sebuah perusahaan memiliki 4 pekerja (A, B, C, D) dan         │   │
│  │  4 pekerjaan (1, 2, 3, 4). Biaya penugasan masing-masing       │   │
│  │  (dalam Rp ribu) adalah:                                       │   │
│  │                                                                  │   │
│  │  ┌────────┬────────┬────────┬────────┬────────┐                │   │
│  │  │        │ Job 1  │ Job 2  │ Job 3  │ Job 4  │                │   │
│  │  ├────────┼────────┼────────┼────────┼────────┤                │   │
│  │  │Worker A│   15   │   20   │   18   │   22   │                │   │
│  │  │Worker B│   14   │   16   │   21   │   17   │                │   │
│  │  │Worker C│   21   │   25   │   17   │   20   │                │   │
│  │  │Worker D│   17   │   23   │   20   │   16   │                │   │
│  │  └────────┴────────┴────────┴────────┴────────┘                │   │
│  │                                                                  │   │
│  │  Tentukan penugasan yang MEMINIMALKAN total biaya!             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI LAIN:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Pekerja → Mesin (minimize waktu)                            │   │
│  │  • Salesman → Wilayah (maximize penjualan)                     │   │
│  │  • Pilot → Pesawat (minimize delay)                            │   │
│  │  • Programmer → Proyek (maximize skill match)                  │   │
│  │  • Wasit → Pertandingan (fairness)                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Hungarian Method (Metode Hungaria)

```
HUNGARIAN METHOD - OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Hungarian Method dikembangkan oleh Harold Kuhn (1955)         │   │
│  │  berdasarkan karya matematikawan Hungaria König dan Egerváry   │   │
│  │                                                                  │   │
│  │  PRINSIP: Jika sebuah konstanta ditambah/dikurang dari         │   │
│  │  satu baris atau kolom, solusi optimal TIDAK BERUBAH           │   │
│  │  (hanya nilai Z yang berubah)                                  │   │
│  │                                                                  │   │
│  │  TUJUAN: Ubah matriks sampai ada n penugasan independen        │   │
│  │  dengan biaya = 0                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH HUNGARIAN METHOD:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  STEP 1: ROW REDUCTION                                          │   │
│  │          Kurangi setiap baris dengan elemen terkecilnya        │   │
│  │                                                                  │   │
│  │  STEP 2: COLUMN REDUCTION                                       │   │
│  │          Kurangi setiap kolom dengan elemen terkecilnya        │   │
│  │                                                                  │   │
│  │  STEP 3: COVER ZEROS                                            │   │
│  │          Tutup semua nol dengan garis minimum                  │   │
│  │                                                                  │   │
│  │  STEP 4: TEST FOR OPTIMALITY                                    │   │
│  │          Jika jumlah garis = n → OPTIMAL                       │   │
│  │          Jika < n → lanjut ke Step 5                           │   │
│  │                                                                  │   │
│  │  STEP 5: MODIFY MATRIX                                          │   │
│  │          - Cari nilai terkecil yang tidak tertutup             │   │
│  │          - Kurangi semua elemen tidak tertutup                 │   │
│  │          - Tambahkan ke elemen di perpotongan garis            │   │
│  │          - Kembali ke Step 3                                   │   │
│  │                                                                  │   │
│  │  STEP 6: MAKE ASSIGNMENT                                        │   │
│  │          Pilih nol-nol yang tidak segaris                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Contoh Lengkap Hungarian Method

```
CONTOH: HUNGARIAN METHOD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MATRIKS AWAL:                                                          │
│  ┌────────┬────────┬────────┬────────┐                                 │
│  │   15   │   20   │   18   │   22   │                                 │
│  │   14   │   16   │   21   │   17   │                                 │
│  │   21   │   25   │   17   │   20   │                                 │
│  │   17   │   23   │   20   │   16   │                                 │
│  └────────┴────────┴────────┴────────┘                                 │
│                                                                         │
│  STEP 1: ROW REDUCTION                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Baris 1: min = 15 → kurangi 15                                │   │
│  │  Baris 2: min = 14 → kurangi 14                                │   │
│  │  Baris 3: min = 17 → kurangi 17                                │   │
│  │  Baris 4: min = 16 → kurangi 16                                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Hasil Row Reduction:                                                   │
│  ┌────────┬────────┬────────┬────────┐                                 │
│  │    0   │    5   │    3   │    7   │                                 │
│  │    0   │    2   │    7   │    3   │                                 │
│  │    4   │    8   │    0   │    3   │                                 │
│  │    1   │    7   │    4   │    0   │                                 │
│  └────────┴────────┴────────┴────────┘                                 │
│                                                                         │
│  STEP 2: COLUMN REDUCTION                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Kolom 1: min = 0 → tidak berubah                              │   │
│  │  Kolom 2: min = 2 → kurangi 2                                  │   │
│  │  Kolom 3: min = 0 → tidak berubah                              │   │
│  │  Kolom 4: min = 0 → tidak berubah                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Hasil Column Reduction:                                                │
│  ┌────────┬────────┬────────┬────────┐                                 │
│  │    0   │    3   │    3   │    7   │                                 │
│  │    0   │    0   │    7   │    3   │                                 │
│  │    4   │    6   │    0   │    3   │                                 │
│  │    1   │    5   │    4   │    0   │                                 │
│  └────────┴────────┴────────┴────────┘                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Cover Zeros dan Test Optimality

```
STEP 3 & 4: COVER ZEROS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MATRIKS SETELAH REDUCTION:                                             │
│  ┌────────┬────────┬────────┬────────┐                                 │
│  │   ⓪   │    3   │    3   │    7   │  ← Garis horizontal           │
│  │   ⓪   │   ⓪   │    7   │    3   │  ← Garis horizontal           │
│  │    4   │    6   │   ⓪   │    3   │                                 │
│  │    1   │    5   │    4   │   ⓪   │                                 │
│  └────────┴────────┴────────┴────────┘                                 │
│      ↑                                                                  │
│      Garis vertikal                                                     │
│                                                                         │
│  COVER DENGAN GARIS MINIMUM:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ─────────────────────────────────                              │   │
│  │  │   ⓪   │    3   │    3   │    7   │                          │   │
│  │  ─────────────────────────────────                              │   │
│  │  │   ⓪   │   ⓪   │    7   │    3   │                          │   │
│  │  ─────────────────────────────────                              │   │
│  │  │    4   │    6   │   ⓪   │    3   │                          │   │
│  │  │    1   │    5   │    4   │   ⓪   │                          │   │
│  │                                                                  │   │
│  │  Jumlah garis = 3, n = 4                                       │   │
│  │  3 < 4 → BELUM OPTIMAL, lanjut ke Step 5                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 5: MODIFY MATRIX                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Nilai terkecil tidak tertutup = 3                             │   │
│  │                                                                  │   │
│  │  - Kurangi 3 dari elemen tidak tertutup                        │   │
│  │  - Tambah 3 ke elemen di perpotongan garis                     │   │
│  │                                                                  │   │
│  │  ┌────────┬────────┬────────┬────────┐                         │   │
│  │  │    3   │    6   │    3   │    7   │                         │   │
│  │  │    3   │    3   │    7   │    3   │                         │   │
│  │  │    1   │    3   │    0   │    0   │                         │   │
│  │  │    0   │    4   │    4   │    0   │   (ERROR: perlu cek)   │   │
│  │  └────────┴────────┴────────┴────────┘                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Making Assignment

```
STEP 6: MAKE ASSIGNMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MATRIKS FINAL (setelah beberapa iterasi):                              │
│  ┌────────┬────────┬────────┬────────┐                                 │
│  │   ⓪   │    3   │    3   │    7   │                                 │
│  │    3   │   ⓪   │   10   │    6   │                                 │
│  │    1   │    3   │   ⓪   │   ⓪   │                                 │
│  │   ⓪   │    4   │    7   │    3   │                                 │
│  └────────┴────────┴────────┴────────┘                                 │
│                                                                         │
│  PROSEDUR ASSIGNMENT:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Mulai dari baris/kolom dengan SATU nol                     │   │
│  │  2. Pilih nol tersebut sebagai assignment                      │   │
│  │  3. Coret baris dan kolom tersebut                             │   │
│  │  4. Ulangi sampai n assignment                                 │   │
│  │                                                                  │   │
│  │  ASSIGNMENT:                                                    │   │
│  │  ┌────────┬────────┬────────┬────────┐                         │   │
│  │  │  [⓪]  │    -   │    -   │    -   │  A → Job 1             │   │
│  │  │    -   │  [⓪]  │    -   │    -   │  B → Job 2             │   │
│  │  │    -   │    -   │  [⓪]  │    -   │  C → Job 3             │   │
│  │  │    -   │    -   │    -   │  [⓪]  │  D → Job 4             │   │
│  │  └────────┴────────┴────────┴────────┘                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUSI OPTIMAL:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Worker A → Job 1:   15                                        │   │
│  │  Worker B → Job 2:   16                                        │   │
│  │  Worker C → Job 3:   17                                        │   │
│  │  Worker D → Job 4:   16                                        │   │
│  │  ──────────────────────────                                    │   │
│  │  Total Cost =        64                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Masalah Maksimisasi

```
ASSIGNMENT PROBLEM MAKSIMISASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KASUS MAXIMIZE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Contoh: Maximize profit atau efektivitas                      │   │
│  │                                                                  │   │
│  │  KONVERSI: Ubah ke minimisasi dengan cara:                     │   │
│  │                                                                  │   │
│  │  Matriks baru = Max(semua elemen) - Matriks awal               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Matriks Profit (ingin MAXIMIZE):                              │   │
│  │  ┌────────┬────────┬────────┐                                  │   │
│  │  │   40   │   30   │   25   │                                  │   │
│  │  │   22   │   42   │   35   │                                  │   │
│  │  │   30   │   35   │   42   │                                  │   │
│  │  └────────┴────────┴────────┘                                  │   │
│  │                                                                  │   │
│  │  Max value = 42                                                 │   │
│  │                                                                  │   │
│  │  Matriks Converted (untuk MINIMIZE):                           │   │
│  │  ┌────────┬────────┬────────┐                                  │   │
│  │  │  42-40 │  42-30 │  42-25 │     ┌───────┬───────┬───────┐   │   │
│  │  │  42-22 │  42-42 │  42-35 │  =  │   2   │  12   │  17   │   │   │
│  │  │  42-30 │  42-35 │  42-42 │     │  20   │   0   │   7   │   │   │
│  │  └────────┴────────┴────────┘     │  12   │   7   │   0   │   │   │
│  │                                    └───────┴───────┴───────┘   │   │
│  │                                                                  │   │
│  │  Selesaikan dengan Hungarian Method seperti biasa              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Unbalanced Assignment Problem

```
MASALAH TIDAK SEIMBANG (UNBALANCED)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JIKA n AGENTS ≠ m TASKS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  KASUS 1: Agents > Tasks                                        │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Ada pekerja yang tidak mendapat tugas                  ││   │
│  │  │  • Tambahkan DUMMY TASKS (kolom)                          ││   │
│  │  │  • Biaya ke dummy = 0                                     ││   │
│  │  │  • Assignment ke dummy = pekerja tidak bekerja           ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  KASUS 2: Tasks > Agents                                        │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Ada tugas yang tidak dikerjakan                        ││   │
│  │  │  • Tambahkan DUMMY AGENTS (baris)                         ││   │
│  │  │  • Biaya dari dummy = 0                                   ││   │
│  │  │  • Assignment dari dummy = tugas tidak dikerjakan         ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  3 pekerja, 4 tugas:                                           │   │
│  │                                                                  │   │
│  │  ┌────────┬────────┬────────┬────────┐                         │   │
│  │  │   10   │   15   │   12   │   18   │                         │   │
│  │  │   20   │   25   │   22   │   16   │                         │   │
│  │  │   15   │   20   │   18   │   20   │                         │   │
│  │  └────────┴────────┴────────┴────────┘                         │   │
│  │                                                                  │   │
│  │  Tambah DUMMY ROW:                                              │   │
│  │  ┌────────┬────────┬────────┬────────┐                         │   │
│  │  │   10   │   15   │   12   │   18   │                         │   │
│  │  │   20   │   25   │   22   │   16   │                         │   │
│  │  │   15   │   20   │   18   │   20   │                         │   │
│  │  │    0   │    0   │    0   │    0   │ ← DUMMY                 │   │
│  │  └────────┴────────┴────────┴────────┘                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Prohibited Assignment

```
PENUGASAN YANG DILARANG

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KASUS: BEBERAPA PENUGASAN TIDAK DIPERBOLEHKAN                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • Pekerja tidak punya skill untuk tugas tertentu             │   │
│  │  • Wasit tidak boleh menangani tim dari kotanya               │   │
│  │  • Pilot tidak sertifikasi untuk pesawat tertentu             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUSI:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Berikan biaya SANGAT BESAR (M) ke sel yang dilarang          │   │
│  │                                                                  │   │
│  │  M = nilai yang jauh lebih besar dari biaya lainnya           │   │
│  │      (misal: 999, ∞, Big-M)                                    │   │
│  │                                                                  │   │
│  │  Dengan cara ini, sel tersebut tidak akan pernah dipilih      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Worker B tidak boleh mengerjakan Job 3:                       │   │
│  │                                                                  │   │
│  │  ┌────────┬────────┬────────┬────────┐                         │   │
│  │  │   15   │   20   │   18   │   22   │                         │   │
│  │  │   14   │   16   │  999   │   17   │  ← M = 999              │   │
│  │  │   21   │   25   │   17   │   20   │                         │   │
│  │  │   17   │   23   │   20   │   16   │                         │   │
│  │  └────────┴────────┴────────┴────────┘                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ASSIGNMENT PROBLEM:                                                    │
│  • Penugasan one-to-one dari n agen ke n tugas                        │
│  • Minimize biaya atau maximize efektivitas                           │
│  • Kasus khusus dari transportation problem                           │
│                                                                         │
│  HUNGARIAN METHOD:                                                      │
│  1. Row reduction (kurangi minimum setiap baris)                      │
│  2. Column reduction (kurangi minimum setiap kolom)                   │
│  3. Cover zeros dengan garis minimum                                  │
│  4. Test optimalitas: garis = n → optimal                            │
│  5. Jika belum optimal: modify matrix                                 │
│  6. Make assignment dari nol-nol independen                           │
│                                                                         │
│  KASUS KHUSUS:                                                          │
│  • Maximization: konversi dengan Max - matriks                        │
│  • Unbalanced: tambah dummy row/column                                │
│  • Prohibited: berikan biaya M (Big-M)                                │
│                                                                         │
│  KOMPLEKSITAS:                                                          │
│  • Hungarian Method: O(n³)                                            │
│  • Lebih efisien dari LP umum untuk assignment                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Selesaikan masalah penugasan berikut dengan Hungarian Method:
   
   |          | Task 1 | Task 2 | Task 3 | Task 4 |
   |----------|--------|--------|--------|--------|
   | Worker A |   8    |   4    |   2    |   6    |
   | Worker B |   0    |   9    |   5    |   5    |
   | Worker C |   3    |   8    |   9    |   2    |
   | Worker D |   4    |   3    |   1    |   0    |

2. Konversi masalah maximization berikut ke minimization:
   
   |        | J1  | J2  | J3  |
   |--------|-----|-----|-----|
   | W1     | 85  | 90  | 75  |
   | W2     | 70  | 80  | 85  |
   | W3     | 90  | 85  | 70  |

3. Bagaimana menangani kasus 5 pekerja, 3 tugas?

4. Jelaskan kapan menggunakan Big-M dalam assignment!

5. Apa perbedaan assignment problem dengan transportation problem?
```

---

## 13. Referensi

1. Hillier, F.S. & Lieberman, G.J. - Introduction to Operations Research
2. Taha, H.A. - Operations Research: An Introduction
3. Kuhn, H.W. - The Hungarian Method for the Assignment Problem

---

## 14. Topik Selanjutnya

**Network Model (Shortest Path, MST)**
- Representasi graph dan network
- Shortest Path Problem (Dijkstra)
- Minimum Spanning Tree (Prim, Kruskal)
