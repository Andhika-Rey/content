# Pengantar Riset Operasional
**Persona:** Dr. Deni Saepudin, S.Si., M.Si.
**Mata Kuliah:** Riset Operasional
**Code:** 01044
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Fundamental
**Keywords:** riset operasional, operations research, optimisasi, decision making, model matematika

---

## 1. Pendahuluan

```
PENGANTAR RISET OPERASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU RISET OPERASIONAL?                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Aplikasi METODE ILMIAH untuk menyelesaikan masalah          │   │
│  │   pengambilan keputusan dalam organisasi yang kompleks"        │   │
│  │                                                                  │   │
│  │   - Operations Research Society of America (ORSA)              │   │
│  │                                                                  │   │
│  │  Riset Operasional (RO) menggunakan MODEL MATEMATIKA untuk     │   │
│  │  membantu pengambilan keputusan yang OPTIMAL                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SEJARAH SINGKAT:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1939-1945: Lahir saat Perang Dunia II                         │   │
│  │             - British military research                         │   │
│  │             - Radar placement, convoy routing                   │   │
│  │                                                                  │   │
│  │  1947:      Metode Simplex ditemukan (George Dantzig)          │   │
│  │                                                                  │   │
│  │  1950s+:    Diterapkan di industri dan bisnis                  │   │
│  │             - Logistik, manufacturing, finance                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep dasar Riset Operasional                            │
│  • Mengenal tahapan penyelesaian masalah RO                           │
│  • Memahami jenis-jenis model optimisasi                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Mengapa Riset Operasional Penting?

```
PENTINGNYA RISET OPERASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TANTANGAN BISNIS MODERN:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Sumber daya TERBATAS (uang, waktu, tenaga, material)        │   │
│  │  • Keputusan KOMPLEKS dengan banyak variabel                   │   │
│  │  • KETIDAKPASTIAN dalam lingkungan bisnis                      │   │
│  │  • Kompetisi yang KETAT                                        │   │
│  │                                                                  │   │
│  │  SOLUSI: Riset Operasional membantu membuat keputusan         │   │
│  │          OPTIMAL berdasarkan analisis kuantitatif              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH APLIKASI RO:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MANUFACTURING:                                                 │   │
│  │  • Berapa unit produk A dan B harus diproduksi?               │   │
│  │  • Bagaimana menjadwalkan mesin untuk minimize downtime?      │   │
│  │                                                                  │   │
│  │  LOGISTICS:                                                     │   │
│  │  • Rute mana yang paling efisien untuk pengiriman?            │   │
│  │  • Berapa inventory optimal di setiap gudang?                 │   │
│  │                                                                  │   │
│  │  FINANCE:                                                       │   │
│  │  • Bagaimana alokasi portfolio investasi terbaik?             │   │
│  │  • Kapan waktu optimal untuk berinvestasi?                    │   │
│  │                                                                  │   │
│  │  TRANSPORTATION:                                                │   │
│  │  • Bagaimana menjadwalkan penerbangan pesawat?                │   │
│  │  • Rute bus kota yang optimal?                                 │   │
│  │                                                                  │   │
│  │  HEALTHCARE:                                                    │   │
│  │  • Bagaimana menjadwalkan perawat di rumah sakit?             │   │
│  │  • Alokasi organ donor yang adil?                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Karakteristik Riset Operasional

```
KARAKTERISTIK RISET OPERASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CIRI-CIRI PENDEKATAN RO:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SCIENTIFIC METHOD                                           │   │
│  │     Menggunakan metode ilmiah yang sistematis                  │   │
│  │                                                                  │   │
│  │  2. SYSTEMS ORIENTATION                                         │   │
│  │     Melihat masalah secara holistik (keseluruhan sistem)      │   │
│  │                                                                  │   │
│  │  3. TEAM APPROACH                                               │   │
│  │     Melibatkan tim interdisipliner                             │   │
│  │                                                                  │   │
│  │  4. MATHEMATICAL MODELING                                       │   │
│  │     Merepresentasikan masalah dalam model matematika          │   │
│  │                                                                  │   │
│  │  5. OPTIMIZATION                                                │   │
│  │     Mencari solusi terbaik (optimal)                           │   │
│  │                                                                  │   │
│  │  6. QUANTITATIVE ANALYSIS                                       │   │
│  │     Berbasis data dan analisis kuantitatif                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBEDAAN RO vs INTUISI:                                               │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Intuisi/Pengalaman      │  Riset Operasional                 │    │
│  │  ────────────────────────┼────────────────────────────────────│    │
│  │  Subyektif               │  Objektif                          │    │
│  │  Trial and error         │  Systematic approach               │    │
│  │  Limited scope           │  Considers all factors             │    │
│  │  Satisficing (cukup)     │  Optimizing (terbaik)              │    │
│  │  Sulit diaudit           │  Reproducible                      │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Tahapan Penyelesaian Masalah RO

```
TAHAPAN RISET OPERASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROSES PENYELESAIAN MASALAH:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DEFINE THE PROBLEM                                          │   │
│  │     │   • Identifikasi masalah yang sebenarnya                 │   │
│  │     │   • Tentukan tujuan (objectives)                         │   │
│  │     │   • Identifikasi constraints                             │   │
│  │     ▼                                                           │   │
│  │  2. CONSTRUCT A MODEL                                           │   │
│  │     │   • Tentukan decision variables                          │   │
│  │     │   • Formulasikan objective function                      │   │
│  │     │   • Formulasikan constraints                             │   │
│  │     ▼                                                           │   │
│  │  3. DERIVE A SOLUTION                                           │   │
│  │     │   • Pilih metode penyelesaian                            │   │
│  │     │   • Selesaikan model matematika                          │   │
│  │     │   • Dapatkan solusi optimal                              │   │
│  │     ▼                                                           │   │
│  │  4. TEST/VALIDATE THE MODEL                                     │   │
│  │     │   • Verifikasi model (bebas error)                       │   │
│  │     │   • Validasi model (sesuai realita)                      │   │
│  │     │   • Sensitivity analysis                                 │   │
│  │     ▼                                                           │   │
│  │  5. IMPLEMENT THE SOLUTION                                      │   │
│  │     │   • Terjemahkan ke keputusan nyata                       │   │
│  │     │   • Komunikasikan ke stakeholder                         │   │
│  │     ▼                                                           │   │
│  │  6. MONITOR AND CONTROL                                         │   │
│  │         • Pantau implementasi                                   │   │
│  │         • Update model jika perlu                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Komponen Model Matematika

```
KOMPONEN MODEL MATEMATIKA RO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ELEMEN UTAMA MODEL:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DECISION VARIABLES (Variabel Keputusan)                     │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │  Simbol yang merepresentasikan keputusan yang diambil │ │   │
│  │     │  Contoh: x₁ = jumlah produk A yang diproduksi        │ │   │
│  │     │          x₂ = jumlah produk B yang diproduksi        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. OBJECTIVE FUNCTION (Fungsi Tujuan)                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │  Fungsi yang ingin di-MAXIMIZE atau di-MINIMIZE       │ │   │
│  │     │  Contoh: Max Z = 5x₁ + 3x₂  (maximize profit)        │ │   │
│  │     │          Min Z = 2x₁ + 4x₂  (minimize cost)          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. CONSTRAINTS (Kendala/Batasan)                               │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │  Batasan yang membatasi nilai decision variables      │ │   │
│  │     │  Contoh: 2x₁ + 3x₂ ≤ 100  (kapasitas mesin)          │ │   │
│  │     │          x₁ ≤ 40           (demand maksimum)          │ │   │
│  │     │          x₁, x₂ ≥ 0        (non-negativity)          │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. PARAMETERS (Koefisien/Konstanta)                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │  Nilai-nilai yang diketahui (data)                    │ │   │
│  │     │  Contoh: 5 (profit per unit A), 100 (kapasitas)      │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR MODEL:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Maximize (atau Minimize):  Z = c₁x₁ + c₂x₂ + ... + cₙxₙ       │   │
│  │                                                                  │   │
│  │  Subject to:                                                    │   │
│  │      a₁₁x₁ + a₁₂x₂ + ... + a₁ₙxₙ  ≤ (=, ≥)  b₁               │   │
│  │      a₂₁x₁ + a₂₂x₂ + ... + a₂ₙxₙ  ≤ (=, ≥)  b₂               │   │
│  │      ...                                                        │   │
│  │      aₘ₁x₁ + aₘ₂x₂ + ... + aₘₙxₙ  ≤ (=, ≥)  bₘ               │   │
│  │                                                                  │   │
│  │      xⱼ ≥ 0   (untuk semua j = 1, 2, ..., n)                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Contoh Formulasi Masalah

```
CONTOH: MASALAH PRODUKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERMASALAHAN:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sebuah pabrik memproduksi 2 jenis produk: MEJA dan KURSI      │   │
│  │                                                                  │   │
│  │  Data:                                                          │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │  Resource          │  Meja  │  Kursi  │  Tersedia      │   │   │
│  │  │  ─────────────────────────────────────────────────────────│   │
│  │  │  Kayu (papan)      │  4     │  3      │  240 papan     │   │   │
│  │  │  Tenaga kerja (jam)│  2     │  1      │  100 jam       │   │   │
│  │  │  ─────────────────────────────────────────────────────────│   │
│  │  │  Profit/unit       │  70    │  50     │                │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  Berapa unit meja dan kursi harus diproduksi untuk              │   │
│  │  MEMAKSIMALKAN profit?                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORMULASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Definisi variabel keputusan:                                   │   │
│  │      x₁ = jumlah meja yang diproduksi                          │   │
│  │      x₂ = jumlah kursi yang diproduksi                         │   │
│  │                                                                  │   │
│  │  Fungsi tujuan (maximize profit):                               │   │
│  │      Max Z = 70x₁ + 50x₂                                        │   │
│  │                                                                  │   │
│  │  Kendala:                                                       │   │
│  │      4x₁ + 3x₂ ≤ 240    (kendala kayu)                         │   │
│  │      2x₁ + x₂  ≤ 100    (kendala tenaga kerja)                 │   │
│  │      x₁, x₂ ≥ 0          (non-negativity)                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Jenis-Jenis Model RO

```
JENIS-JENIS MODEL RISET OPERASIONAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BERDASARKAN KARAKTERISTIK:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. LINEAR PROGRAMMING (LP)                                     │   │
│  │     • Fungsi tujuan dan constraints linear                     │   │
│  │     • Contoh: Production mix, transportation                   │   │
│  │                                                                  │   │
│  │  2. INTEGER PROGRAMMING (IP)                                    │   │
│  │     • Variabel harus integer (bulat)                           │   │
│  │     • Contoh: Facility location, scheduling                   │   │
│  │                                                                  │   │
│  │  3. NONLINEAR PROGRAMMING (NLP)                                 │   │
│  │     • Fungsi tujuan atau constraints nonlinear                 │   │
│  │     • Contoh: Portfolio optimization                           │   │
│  │                                                                  │   │
│  │  4. NETWORK MODELS                                              │   │
│  │     • Masalah dalam bentuk jaringan/graph                      │   │
│  │     • Contoh: Shortest path, MST, max flow                    │   │
│  │                                                                  │   │
│  │  5. DYNAMIC PROGRAMMING                                         │   │
│  │     • Masalah multistage (bertahap)                            │   │
│  │     • Contoh: Inventory, replacement                           │   │
│  │                                                                  │   │
│  │  6. QUEUING THEORY                                              │   │
│  │     • Model antrian                                             │   │
│  │     • Contoh: Bank teller, call center                        │   │
│  │                                                                  │   │
│  │  7. SIMULATION                                                  │   │
│  │     • Meniru sistem untuk analisis                             │   │
│  │     • Contoh: Manufacturing layout                             │   │
│  │                                                                  │   │
│  │  8. GAME THEORY                                                 │   │
│  │     • Strategi kompetitif                                      │   │
│  │     • Contoh: Pricing competition                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Klasifikasi Model

```
KLASIFIKASI MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BERDASARKAN KEPASTIAN:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DETERMINISTIC:                                                 │   │
│  │  Semua parameter diketahui dengan PASTI                        │   │
│  │  Contoh: LP, Transportation problem                            │   │
│  │                                                                  │   │
│  │  STOCHASTIC (Probabilistic):                                    │   │
│  │  Parameter mengandung KETIDAKPASTIAN                           │   │
│  │  Contoh: Queuing, simulation                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BERDASARKAN WAKTU:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  STATIC:                                                        │   │
│  │  Tidak mempertimbangkan perubahan waktu                        │   │
│  │  Contoh: Single-period LP                                      │   │
│  │                                                                  │   │
│  │  DYNAMIC:                                                       │   │
│  │  Mempertimbangkan perubahan sepanjang waktu                    │   │
│  │  Contoh: Multi-period inventory                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BERDASARKAN VARIABEL:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CONTINUOUS:                                                    │   │
│  │  Variabel dapat mengambil nilai pecahan                        │   │
│  │  Contoh: LP (x₁ = 25.7)                                        │   │
│  │                                                                  │   │
│  │  DISCRETE:                                                      │   │
│  │  Variabel harus bilangan bulat                                 │   │
│  │  Contoh: IP (x₁ = 26)                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Tools dan Software RO

```
TOOLS DAN SOFTWARE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOFTWARE UNTUK RISET OPERASIONAL:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SPREADSHEET (Manual/Solver):                                   │   │
│  │  • Microsoft Excel Solver                                      │   │
│  │  • Google Sheets                                               │   │
│  │                                                                  │   │
│  │  SPECIALIZED SOFTWARE:                                          │   │
│  │  • LINDO/LINGO: LP, IP, NLP                                    │   │
│  │  • CPLEX (IBM): Industry-grade optimizer                       │   │
│  │  • Gurobi: High-performance optimizer                          │   │
│  │  • AMPL: Modeling language                                     │   │
│  │                                                                  │   │
│  │  PROGRAMMING LIBRARIES:                                         │   │
│  │  • Python: PuLP, SciPy, OR-Tools                              │   │
│  │  • R: lpSolve, ompr                                            │   │
│  │  • Julia: JuMP                                                 │   │
│  │                                                                  │   │
│  │  SIMULATION:                                                    │   │
│  │  • Arena                                                        │   │
│  │  • Simio                                                        │   │
│  │  • AnyLogic                                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PYTHON (PuLP):                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from pulp import *                                             │   │
│  │                                                                  │   │
│  │  # Create problem                                               │   │
│  │  prob = LpProblem("Production", LpMaximize)                    │   │
│  │                                                                  │   │
│  │  # Variables                                                    │   │
│  │  x1 = LpVariable("Meja", lowBound=0)                           │   │
│  │  x2 = LpVariable("Kursi", lowBound=0)                          │   │
│  │                                                                  │   │
│  │  # Objective                                                    │   │
│  │  prob += 70*x1 + 50*x2, "Profit"                               │   │
│  │                                                                  │   │
│  │  # Constraints                                                  │   │
│  │  prob += 4*x1 + 3*x2 <= 240, "Kayu"                            │   │
│  │  prob += 2*x1 + x2 <= 100, "TenagaKerja"                       │   │
│  │                                                                  │   │
│  │  # Solve                                                        │   │
│  │  prob.solve()                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RISET OPERASIONAL:                                                     │
│  • Aplikasi metode ilmiah untuk pengambilan keputusan optimal         │
│  • Menggunakan model matematika                                       │
│  • Lahir saat Perang Dunia II, berkembang ke industri                 │
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  • Scientific method, systems orientation                             │
│  • Mathematical modeling, optimization                                │
│  • Team approach, quantitative analysis                               │
│                                                                         │
│  TAHAPAN PENYELESAIAN:                                                  │
│  1. Define problem                                                     │
│  2. Construct model                                                    │
│  3. Derive solution                                                    │
│  4. Test/validate                                                      │
│  5. Implement                                                          │
│  6. Monitor                                                            │
│                                                                         │
│  KOMPONEN MODEL:                                                        │
│  • Decision variables: Apa yang diputuskan (x₁, x₂)                   │
│  • Objective function: Apa yang dioptimalkan (Max/Min Z)              │
│  • Constraints: Batasan yang harus dipenuhi                           │
│                                                                         │
│  JENIS MODEL:                                                           │
│  LP, IP, NLP, Network, Dynamic Programming, Queuing, Simulation      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan apa yang dimaksud dengan Riset Operasional!

2. Sebutkan dan jelaskan 6 tahapan penyelesaian masalah RO!

3. Apa saja komponen utama dari model matematika dalam RO?

4. Formulasikan masalah berikut:
   Sebuah toko roti memproduksi roti tawar (profit Rp 5.000/unit)
   dan roti manis (profit Rp 7.000/unit).
   - Roti tawar butuh 2 kg tepung, roti manis butuh 3 kg tepung
   - Roti tawar butuh 1 jam, roti manis butuh 2 jam
   - Tersedia 180 kg tepung dan 80 jam kerja
   Bagaimana formulasi LP untuk maximize profit?

5. Sebutkan 5 jenis model dalam Riset Operasional!
```

---

## 12. Referensi

1. Hillier, F.S. & Lieberman, G.J. - Introduction to Operations Research
2. Taha, H.A. - Operations Research: An Introduction

---

## 13. Topik Selanjutnya

**Linear Programming (Formulasi)**
- Model Linear Programming
- Asumsi Linear Programming
- Formulasi berbagai kasus LP
