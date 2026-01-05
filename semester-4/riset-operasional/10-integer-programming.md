# Integer Programming
**Persona:** Dr. Deni Saepudin, S.Si., M.Si.
**Mata Kuliah:** Riset Operasional
**Code:** 01044
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Advanced
**Keywords:** integer programming, IP, binary variable, branch and bound, mixed integer, combinatorial optimization

---

## 1. Pendahuluan

```
INTEGER PROGRAMMING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU INTEGER PROGRAMMING?                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Linear Programming dimana variabel keputusan harus bernilai  │   │
│  │   BILANGAN BULAT (integer)"                                     │   │
│  │                                                                  │   │
│  │  Mengapa perlu INTEGER?                                         │   │
│  │  • Tidak bisa memproduksi 2.5 mobil                            │   │
│  │  • Tidak bisa menugaskan 1.7 pekerja                           │   │
│  │  • Keputusan yes/no: membangun atau tidak                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS INTEGER PROGRAMMING:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PURE INTEGER PROGRAMMING (IP)                               │   │
│  │     Semua variabel harus integer                               │   │
│  │                                                                  │   │
│  │  2. MIXED INTEGER PROGRAMMING (MIP)                             │   │
│  │     Sebagian variabel integer, sebagian kontinu                │   │
│  │                                                                  │   │
│  │  3. BINARY INTEGER PROGRAMMING (BIP)                            │   │
│  │     Semua variabel hanya bernilai 0 atau 1                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami kapan menggunakan IP                                      │
│  • Mampu memformulasikan masalah IP                                   │
│  • Memahami metode Branch and Bound                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Mengapa Tidak Bulatkan Saja?

```
MENGAPA TIDAK ROUNDING?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERTANYAAN UMUM:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Mengapa tidak selesaikan LP biasa lalu bulatkan hasilnya?"   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MASALAH DENGAN ROUNDING:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. INFEASIBLE                                                  │   │
│  │     Pembulatan bisa melanggar kendala!                         │   │
│  │                                                                  │   │
│  │     Contoh: kendala x₁ + x₂ ≤ 5                                │   │
│  │     LP optimal: x₁ = 2.7, x₂ = 2.3                             │   │
│  │     Round up: x₁ = 3, x₂ = 3 → 3 + 3 = 6 > 5 INFEASIBLE!      │   │
│  │                                                                  │   │
│  │  2. SUBOPTIMAL                                                  │   │
│  │     Hasil pembulatan bukan solusi terbaik                      │   │
│  │                                                                  │   │
│  │  3. FAR FROM OPTIMAL                                            │   │
│  │     Untuk binary variables (0-1), pembulatan bisa sangat jauh  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ILUSTRASI GRAFIS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │      x₂                                                         │   │
│  │       │                                                         │   │
│  │     4 ●─────────────●                                          │   │
│  │       │             │╲                                          │   │
│  │     3 ●     ●     ● │ ╲   ← LP optimal di sini               │   │
│  │       │             │  ╲                                        │   │
│  │     2 ●     ●     ● │   ╲                                      │   │
│  │       │             │    ╲                                      │   │
│  │     1 ●     ●     ● ●     ╲                                    │   │
│  │       │                    ╲                                    │   │
│  │     0 ●─────●─────●─────●───╲────x₁                            │   │
│  │       0     1     2     3   4                                  │   │
│  │                                                                  │   │
│  │  ● = titik integer dalam feasible region                      │   │
│  │  IP optimal mungkin terletak JAUH dari LP optimal             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Binary Variables

```
BINARY VARIABLES (0-1 VARIABLES)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Variabel yang hanya bernilai 0 atau 1                         │   │
│  │                                                                  │   │
│  │      xᵢ ∈ {0, 1}                                                │   │
│  │                                                                  │   │
│  │  Digunakan untuk keputusan YES/NO, TRUE/FALSE, GO/NO-GO        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APLIKASI BINARY VARIABLES:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. FIXED CHARGE PROBLEM                                        │   │
│  │     yᵢ = 1 jika fasilitas i dibangun, 0 jika tidak            │   │
│  │                                                                  │   │
│  │  2. EITHER-OR CONSTRAINTS                                       │   │
│  │     Salah satu dari dua kendala harus dipenuhi                │   │
│  │                                                                  │   │
│  │  3. IF-THEN CONSTRAINTS                                         │   │
│  │     Jika kondisi A, maka kondisi B                            │   │
│  │                                                                  │   │
│  │  4. SELECTION PROBLEMS                                          │   │
│  │     Memilih k dari n alternatif                               │   │
│  │                                                                  │   │
│  │  5. SEQUENCING/SCHEDULING                                       │   │
│  │     xᵢⱼ = 1 jika job i dikerjakan sebelum job j              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MEMILIH PROYEK:                                                │   │
│  │  Max Z = 15x₁ + 20x₂ + 12x₃ + 25x₄    (profit)                 │   │
│  │  s.t.                                                           │   │
│  │      8x₁ + 10x₂ + 6x₃ + 12x₄ ≤ 20    (budget)                  │   │
│  │      xᵢ ∈ {0, 1}                                               │   │
│  │                                                                  │   │
│  │  xᵢ = 1 → proyek i dipilih                                    │   │
│  │  xᵢ = 0 → proyek i tidak dipilih                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Contoh Masalah IP

```
CONTOH MASALAH INTEGER PROGRAMMING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KNAPSACK PROBLEM:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Seorang pendaki memiliki tas dengan kapasitas 15 kg.          │   │
│  │  Pilih barang untuk memaksimalkan nilai total.                 │   │
│  │                                                                  │   │
│  │  ┌────────┬────────┬────────┐                                  │   │
│  │  │ Barang │ Berat  │ Nilai  │                                  │   │
│  │  ├────────┼────────┼────────┤                                  │   │
│  │  │   1    │  5 kg  │  40    │                                  │   │
│  │  │   2    │  8 kg  │  60    │                                  │   │
│  │  │   3    │  3 kg  │  25    │                                  │   │
│  │  │   4    │  6 kg  │  50    │                                  │   │
│  │  └────────┴────────┴────────┘                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORMULASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  xᵢ = 1 jika barang i diambil, 0 jika tidak                   │   │
│  │                                                                  │   │
│  │  Max Z = 40x₁ + 60x₂ + 25x₃ + 50x₄                              │   │
│  │  s.t.                                                           │   │
│  │      5x₁ + 8x₂ + 3x₃ + 6x₄ ≤ 15     (kapasitas)                │   │
│  │      xᵢ ∈ {0, 1}  untuk i = 1, 2, 3, 4                        │   │
│  │                                                                  │   │
│  │  SOLUSI OPTIMAL:                                                │   │
│  │  x₁ = 1, x₂ = 0, x₃ = 1, x₄ = 1                                │   │
│  │  Berat total = 5 + 3 + 6 = 14 kg (≤ 15 ✓)                     │   │
│  │  Nilai total = 40 + 25 + 50 = 115                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Set Covering & Facility Location

```
SET COVERING & FACILITY LOCATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SET COVERING PROBLEM:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Pilih himpunan minimum yang COVER semua elemen                │   │
│  │                                                                  │   │
│  │  Contoh: Lokasi pemadam kebakaran                              │   │
│  │  • Setiap pos dapat menjangkau beberapa wilayah               │   │
│  │  • Minimize jumlah pos yang dibangun                          │   │
│  │  • Semua wilayah harus terjangkau                             │   │
│  │                                                                  │   │
│  │  Min Z = Σ cⱼxⱼ      (minimize biaya pembangunan)              │   │
│  │  s.t.                                                           │   │
│  │      Σ aᵢⱼxⱼ ≥ 1     untuk setiap wilayah i                   │   │
│  │      xⱼ ∈ {0, 1}                                               │   │
│  │                                                                  │   │
│  │  aᵢⱼ = 1 jika pos j dapat menjangkau wilayah i                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FACILITY LOCATION PROBLEM:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Tentukan lokasi fasilitas dan alokasi customer                │   │
│  │                                                                  │   │
│  │  Min Z = Σfⱼyⱼ + ΣΣcᵢⱼxᵢⱼ                                       │   │
│  │       (fixed cost) + (transportation cost)                     │   │
│  │                                                                  │   │
│  │  s.t.                                                           │   │
│  │      Σxᵢⱼ = 1       (setiap customer dilayani satu fasilitas) │   │
│  │      xᵢⱼ ≤ yⱼ       (hanya fasilitas yang dibangun)           │   │
│  │      yⱼ ∈ {0, 1}, xᵢⱼ ≥ 0                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Metode Branch and Bound

```
BRANCH AND BOUND METHOD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Branch and Bound adalah metode ENUMERASI CERDAS:              │   │
│  │  • Membagi masalah menjadi subproblem (BRANCHING)              │   │
│  │  • Menghitung BOUND untuk setiap subproblem                    │   │
│  │  • Memangkas (PRUNE) subproblem yang tidak prospektif         │   │
│  │                                                                  │   │
│  │  LP RELAXATION:                                                 │   │
│  │  • Hilangkan constraint integer                                │   │
│  │  • Selesaikan sebagai LP biasa                                 │   │
│  │  • Hasilnya = UPPER BOUND untuk Max problem                   │   │
│  │               (atau LOWER BOUND untuk Min problem)             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH-LANGKAH:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. INISIALISASI                                                │   │
│  │     • Selesaikan LP relaxation                                 │   │
│  │     • Jika semua variabel sudah integer → OPTIMAL              │   │
│  │     • Jika tidak → lanjut ke step 2                           │   │
│  │                                                                  │   │
│  │  2. BRANCHING                                                   │   │
│  │     • Pilih variabel xⱼ dengan nilai non-integer              │   │
│  │     • Buat 2 subproblem:                                       │   │
│  │       - Subproblem 1: tambahkan xⱼ ≤ ⌊xⱼ⌋                     │   │
│  │       - Subproblem 2: tambahkan xⱼ ≥ ⌈xⱼ⌉                     │   │
│  │                                                                  │   │
│  │  3. BOUNDING                                                    │   │
│  │     • Selesaikan LP relaxation setiap subproblem              │   │
│  │     • Dapatkan upper bound untuk setiap branch                │   │
│  │                                                                  │   │
│  │  4. PRUNING (memangkas)                                         │   │
│  │     Prune jika:                                                 │   │
│  │     • Subproblem INFEASIBLE                                    │   │
│  │     • Bound ≤ best known integer solution                     │   │
│  │     • Solusi sudah integer (update best solution)             │   │
│  │                                                                  │   │
│  │  5. ULANGI sampai semua subproblem terpangkas                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Contoh Branch and Bound

```
CONTOH: BRANCH AND BOUND

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Max Z = 5x₁ + 4x₂                                               │   │
│  │  s.t.                                                           │   │
│  │      x₁ + x₂ ≤ 5                                                │   │
│  │      10x₁ + 6x₂ ≤ 45                                            │   │
│  │      x₁, x₂ ≥ 0, INTEGER                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 1: LP RELAXATION (Node 0)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Solusi LP: x₁ = 3.75, x₂ = 1.25                               │   │
│  │  Z = 23.75 (upper bound)                                       │   │
│  │  x₁ non-integer → BRANCH on x₁                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TREE STRUKTUR:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                     Node 0                                      │   │
│  │               x₁=3.75, x₂=1.25                                  │   │
│  │                   Z=23.75                                       │   │
│  │                  /        \                                      │   │
│  │           x₁≤3              x₁≥4                                │   │
│  │              /                \                                   │   │
│  │         Node 1              Node 2                               │   │
│  │      x₁=3, x₂=2          x₁=4, x₂=0.83                         │   │
│  │       Z=23 ✓              Z=23.33                               │   │
│  │      INTEGER!                |                                   │   │
│  │                          x₂≤0    x₂≥1                           │   │
│  │                            |        |                            │   │
│  │                        Node 3    Node 4                         │   │
│  │                      x₁=4.5      Infeasible                     │   │
│  │                      PRUNED                                     │   │
│  │                      (x₁>4)                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUSI OPTIMAL: x₁ = 3, x₂ = 2, Z* = 23                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Strategi Branching

```
STRATEGI BRANCHING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PEMILIHAN VARIABEL (Variable Selection):                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. MOST FRACTIONAL                                             │   │
│  │     Pilih variabel dengan nilai fraksi paling dekat 0.5       │   │
│  │     Contoh: 3.5 lebih prioritas dari 3.1                      │   │
│  │                                                                  │   │
│  │  2. MAXIMUM COEFFICIENT                                         │   │
│  │     Pilih variabel dengan koefisien Z terbesar                │   │
│  │                                                                  │   │
│  │  3. PSEUDO-COST                                                 │   │
│  │     Berdasarkan estimasi degradasi objective                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PEMILIHAN NODE (Node Selection):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BEST-FIRST (Best Bound)                                    │   │
│  │     Pilih node dengan bound terbaik                           │   │
│  │     + Menemukan optimal dengan pruning maksimal               │   │
│  │     - Perlu memori besar                                      │   │
│  │                                                                  │   │
│  │  2. DEPTH-FIRST                                                 │   │
│  │     Eksplorasi cabang satu per satu sampai habis              │   │
│  │     + Hemat memori                                             │   │
│  │     + Cepat menemukan feasible solution                       │   │
│  │     - Mungkin tidak optimal dulu                              │   │
│  │                                                                  │   │
│  │  3. BREADTH-FIRST                                               │   │
│  │     Eksplorasi level per level                                │   │
│  │     - Butuh banyak memori                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Cutting Planes

```
CUTTING PLANES METHOD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Menambahkan CONSTRAINT BARU yang:                             │   │
│  │  • MEMOTONG (cut) solusi LP non-integer                       │   │
│  │  • TIDAK memotong solusi integer feasible                     │   │
│  │                                                                  │   │
│  │  Dengan iterasi, LP relaxation semakin ketat                  │   │
│  │  sampai solusi LP = integer                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ILUSTRASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │      x₂                                                         │   │
│  │       │      LP relaxation                                     │   │
│  │       │     ╱────────────╲                                      │   │
│  │       │    ╱   ●    ●    ╲                                     │   │
│  │       │   ╱               ╲  ← LP optimal                      │   │
│  │       │  ╱  ●    ●    ●   ╲                                    │   │
│  │       │ ╱                  ╲                                    │   │
│  │       │╱  ●    ●    ●    ● ╲                                   │   │
│  │       ●────────────────────●────x₁                             │   │
│  │                                                                  │   │
│  │  Tambah cutting plane → memotong LP optimal non-integer        │   │
│  │                                                                  │   │
│  │      x₂                                                         │   │
│  │       │    CUT                                                 │   │
│  │       │   ╱──────╲                                              │   │
│  │       │  ╱   ●    ╲                                             │   │
│  │       │ ╱          ╲  ← new LP optimal (closer to integer)    │   │
│  │       │╱  ●    ●    ╲                                          │   │
│  │       ●──────────────●────x₁                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS CUTTING PLANES:                                                  │
│  • Gomory cuts (dari simplex tableau)                                 │
│  • Mixed Integer Rounding (MIR) cuts                                  │
│  • Chvátal-Gomory cuts                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Kompleksitas dan Software

```
KOMPLEKSITAS & SOFTWARE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KOMPLEKSITAS INTEGER PROGRAMMING:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • IP adalah NP-Hard problem                                   │   │
│  │  • Worst case: exponential time O(2ⁿ)                          │   │
│  │  • Tidak ada algoritma polynomial time (kecuali P = NP)       │   │
│  │                                                                  │   │
│  │  Namun:                                                         │   │
│  │  • Branch & Bound + Cutting Planes sangat efektif             │   │
│  │  • Banyak masalah praktis bisa diselesaikan cepat             │   │
│  │  • Modern solvers sangat powerful                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOFTWARE SOLVER:                                                       │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Solver       │  Lisensi     │  Keterangan                    │    │
│  │───────────────┼──────────────┼────────────────────────────────│    │
│  │  Gurobi       │  Commercial  │  State-of-the-art              │    │
│  │  CPLEX        │  Commercial  │  IBM, very powerful            │    │
│  │  MOSEK        │  Commercial  │  Good for conic optimization   │    │
│  │  SCIP         │  Academic    │  Excellent for research        │    │
│  │  CBC          │  Open source │  COIN-OR project               │    │
│  │  GLPK         │  Open source │  GNU LP Kit                    │    │
│  │  OR-Tools     │  Open source │  Google                        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  PYTHON INTERFACES:                                                     │
│  • PuLP, Pyomo, CVXPY                                                 │
│  • gurobipy (untuk Gurobi)                                            │
│  • docplex (untuk CPLEX)                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INTEGER PROGRAMMING:                                                   │
│  • LP dengan variabel integer                                         │
│  • Pure IP (semua integer), MIP (campuran), BIP (0-1)                │
│  • Rounding LP solution tidak selalu benar!                           │
│                                                                         │
│  BINARY VARIABLES:                                                      │
│  • xᵢ ∈ {0, 1} untuk keputusan yes/no                                 │
│  • Fixed charge, selection, sequencing problems                       │
│                                                                         │
│  BRANCH AND BOUND:                                                      │
│  • LP relaxation → branching → bounding → pruning                     │
│  • Divide and conquer dengan intelligent enumeration                  │
│  • Variable selection: most fractional, max coefficient              │
│  • Node selection: best-first, depth-first                           │
│                                                                         │
│  CUTTING PLANES:                                                        │
│  • Tambah constraint untuk memotong LP non-integer                    │
│  • Gomory cuts, MIR cuts                                              │
│                                                                         │
│  KOMPLEKSITAS:                                                          │
│  • NP-Hard, tapi praktis bisa diselesaikan dengan solver modern      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Formulasikan masalah knapsack berikut sebagai IP:
   Kapasitas: 10 kg
   Barang: A (3kg, $20), B (4kg, $35), C (5kg, $40), D (2kg, $15)

2. Jelaskan mengapa rounding solusi LP bisa menghasilkan:
   a) Solusi infeasible
   b) Solusi suboptimal

3. Selesaikan dengan Branch and Bound:
   Max Z = 4x₁ + 3x₂
   s.t.
       x₁ + x₂ ≤ 4
       2x₁ + x₂ ≤ 6
       x₁, x₂ ≥ 0, integer

4. Apa perbedaan Pure IP, MIP, dan BIP?

5. Jelaskan kapan menggunakan best-first vs depth-first!
```

---

## 13. Referensi

1. Hillier, F.S. & Lieberman, G.J. - Introduction to Operations Research
2. Wolsey, L.A. - Integer Programming
3. Nemhauser, G.L. & Wolsey, L.A. - Integer and Combinatorial Optimization

---

## 14. Penutup Kursus

```
PENUTUP KURSUS RISET OPERASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SELAMAT! Anda telah menyelesaikan kursus Riset Operasional!          │
│                                                                         │
│  RINGKASAN MATERI:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Pengantar RO          - Konsep dan tahapan pemodelan       │   │
│  │  2. Linear Programming    - Formulasi masalah LP               │   │
│  │  3. Metode Grafis         - Solusi LP dengan 2 variabel        │   │
│  │  4. Metode Simplex        - Algoritma umum untuk LP            │   │
│  │  5. Dualitas              - Shadow price & sensitivity         │   │
│  │  6. Transportasi          - Distribution optimization          │   │
│  │  7. Penugasan             - Assignment optimization            │   │
│  │  8. Network Model         - Shortest path, MST                 │   │
│  │  9. Teori Antrian         - Queueing systems                   │   │
│  │  10. Integer Programming  - Discrete optimization              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPETENSI YANG DICAPAI:                                               │
│  ✓ Memformulasikan masalah dunia nyata ke model matematika            │
│  ✓ Menyelesaikan LP dengan berbagai metode                            │
│  ✓ Menginterpretasi hasil optimisasi                                  │
│  ✓ Memilih model yang tepat untuk berbagai masalah                    │
│                                                                         │
│  NEXT STEPS:                                                            │
│  • Latihan dengan software solver (Excel Solver, Python)             │
│  • Studi kasus industri                                               │
│  • Topik lanjutan: Stochastic Programming, Metaheuristics             │
│                                                                         │
│  "The goal of optimization is not just to find the best solution,     │
│   but to achieve the best outcome with the resources available."      │
│                                                                         │
│                                        - Dr. Deni Saepudin, S.Si., M.Si│
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

*Terima kasih telah mengikuti kursus Riset Operasional. Semoga ilmu yang dipelajari bermanfaat dalam menyelesaikan masalah optimisasi di dunia nyata!*
