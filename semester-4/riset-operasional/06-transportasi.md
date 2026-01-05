# Permasalahan Transportasi
**Persona:** Dr. Deni Saepudin, S.Si., M.Si.
**Mata Kuliah:** Riset Operasional
**Code:** 01044
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** transportation problem, transportasi, distribusi, supply, demand, NWCM, VAM, MODI

---

## 1. Pendahuluan

```
PERMASALAHAN TRANSPORTASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU TRANSPORTATION PROBLEM?                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Masalah menentukan DISTRIBUSI OPTIMAL dari beberapa SUMBER   │   │
│  │   (supply points) ke beberapa TUJUAN (demand points) dengan    │   │
│  │   BIAYA TOTAL MINIMUM"                                          │   │
│  │                                                                  │   │
│  │  ┌─────────┐         ┌─────────┐                               │   │
│  │  │ Pabrik 1│─────────│ Gudang A│                               │   │
│  │  └─────────┘    ╲╱   └─────────┘                               │   │
│  │                 ╲╱                                              │   │
│  │  ┌─────────┐   ╱╲    ┌─────────┐                               │   │
│  │  │ Pabrik 2│──╱──╲───│ Gudang B│                               │   │
│  │  └─────────┘ ╱    ╲  └─────────┘                               │   │
│  │             ╱      ╲                                            │   │
│  │  ┌─────────┐        ╲┌─────────┐                               │   │
│  │  │ Pabrik 3│─────────│ Gudang C│                               │   │
│  │  └─────────┘         └─────────┘                               │   │
│  │    SUPPLY              DEMAND                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami formulasi transportation problem                          │
│  • Mampu menyelesaikan dengan metode NWCM                             │
│  • Mampu menyelesaikan dengan metode VAM                              │
│  • Mampu mengoptimalkan dengan metode MODI                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Formulasi Masalah Transportasi

```
FORMULASI MATEMATIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NOTASI:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  m = jumlah sumber (sources/origins)                           │   │
│  │  n = jumlah tujuan (destinations)                              │   │
│  │                                                                  │   │
│  │  sᵢ = supply (kapasitas) sumber i       (i = 1, 2, ..., m)    │   │
│  │  dⱼ = demand (kebutuhan) tujuan j       (j = 1, 2, ..., n)    │   │
│  │                                                                  │   │
│  │  cᵢⱼ = biaya pengiriman per unit dari sumber i ke tujuan j    │   │
│  │  xᵢⱼ = jumlah unit yang dikirim dari sumber i ke tujuan j     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MODEL LP:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MINIMIZE:                                                      │   │
│  │      Z = Σᵢ Σⱼ cᵢⱼ × xᵢⱼ     (total biaya transportasi)        │   │
│  │                                                                  │   │
│  │  SUBJECT TO:                                                    │   │
│  │      Σⱼ xᵢⱼ = sᵢ     untuk semua i  (kendala supply)          │   │
│  │      Σᵢ xᵢⱼ = dⱼ     untuk semua j  (kendala demand)          │   │
│  │      xᵢⱼ ≥ 0         untuk semua i, j                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SYARAT BALANCED:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Total Supply = Total Demand                                   │   │
│  │                                                                  │   │
│  │  Σsᵢ = Σdⱼ                                                      │   │
│  │                                                                  │   │
│  │  Jika tidak balanced → tambahkan DUMMY source atau destination │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Tabel Transportasi

```
FORMAT TABEL TRANSPORTASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONTOH MASALAH:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  3 Pabrik: P1, P2, P3 dengan kapasitas: 100, 150, 200          │   │
│  │  3 Gudang: G1, G2, G3 dengan kebutuhan: 120, 180, 150          │   │
│  │  Biaya transportasi (Rp ribu/unit) seperti tabel berikut       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TABEL TRANSPORTASI:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────┬─────────┬─────────┬─────────┬─────────┐            │   │
│  │  │         │   G1    │   G2    │   G3    │ Supply  │            │   │
│  │  ├─────────┼─────────┼─────────┼─────────┼─────────┤            │   │
│  │  │         │   ┌───┐ │   ┌───┐ │   ┌───┐ │         │            │   │
│  │  │   P1    │   │ 8 │ │   │ 6 │ │   │10 │ │   100   │            │   │
│  │  │         │   └───┘ │   └───┘ │   └───┘ │         │            │   │
│  │  ├─────────┼─────────┼─────────┼─────────┼─────────┤            │   │
│  │  │         │   ┌───┐ │   ┌───┐ │   ┌───┐ │         │            │   │
│  │  │   P2    │   │ 9 │ │   │12 │ │   │13 │ │   150   │            │   │
│  │  │         │   └───┘ │   └───┘ │   └───┘ │         │            │   │
│  │  ├─────────┼─────────┼─────────┼─────────┼─────────┤            │   │
│  │  │         │   ┌───┐ │   ┌───┐ │   ┌───┐ │         │            │   │
│  │  │   P3    │   │14 │ │   │ 9 │ │   │16 │ │   200   │            │   │
│  │  │         │   └───┘ │   └───┘ │   └───┘ │         │            │   │
│  │  ├─────────┼─────────┼─────────┼─────────┼─────────┤            │   │
│  │  │ Demand  │   120   │   180   │   150   │ =450    │            │   │
│  │  └─────────┴─────────┴─────────┴─────────┴─────────┘            │   │
│  │                                                                  │   │
│  │  Angka di pojok = biaya per unit (cᵢⱼ)                          │   │
│  │  Total Supply = 100 + 150 + 200 = 450 = Total Demand (BALANCED) │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Metode North-West Corner (NWCM)

```
METODE NORTH-WEST CORNER (NWCM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ATURAN:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Mulai dari sel POJOK KIRI ATAS (North-West)                │   │
│  │  2. Alokasikan sebanyak mungkin (min supply, demand)           │   │
│  │  3. Jika supply habis → pindah ke baris berikutnya             │   │
│  │     Jika demand habis → pindah ke kolom berikutnya             │   │
│  │  4. Ulangi sampai semua supply dan demand terpenuhi            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH-LANGKAH:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Iterasi 1: Sel (P1, G1)                                       │   │
│  │  x₁₁ = min(100, 120) = 100                                     │   │
│  │  Supply P1 = 0, Demand G1 = 120 - 100 = 20                     │   │
│  │                                                                  │   │
│  │  Iterasi 2: Sel (P2, G1)                                       │   │
│  │  x₂₁ = min(150, 20) = 20                                       │   │
│  │  Supply P2 = 130, Demand G1 = 0                                │   │
│  │                                                                  │   │
│  │  Iterasi 3: Sel (P2, G2)                                       │   │
│  │  x₂₂ = min(130, 180) = 130                                     │   │
│  │  Supply P2 = 0, Demand G2 = 50                                 │   │
│  │                                                                  │   │
│  │  Iterasi 4: Sel (P3, G2)                                       │   │
│  │  x₃₂ = min(200, 50) = 50                                       │   │
│  │  Supply P3 = 150, Demand G2 = 0                                │   │
│  │                                                                  │   │
│  │  Iterasi 5: Sel (P3, G3)                                       │   │
│  │  x₃₃ = min(150, 150) = 150                                     │   │
│  │  Supply P3 = 0, Demand G3 = 0 ✓                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HASIL NWCM:                                                            │
│  ┌─────────┬─────────┬─────────┬─────────┬─────────┐                   │
│  │         │   G1    │   G2    │   G3    │ Supply  │                   │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┤                   │
│  │   P1    │ [100] 8 │    6    │   10    │   100   │                   │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┤                   │
│  │   P2    │  [20] 9 │[130] 12 │   13    │   150   │                   │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┤                   │
│  │   P3    │   14    │ [50] 9  │[150] 16 │   200   │                   │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┤                   │
│  │ Demand  │   120   │   180   │   150   │   450   │                   │
│  └─────────┴─────────┴─────────┴─────────┴─────────┘                   │
│                                                                         │
│  Total Cost = 100(8) + 20(9) + 130(12) + 50(9) + 150(16)               │
│             = 800 + 180 + 1560 + 450 + 2400 = 5,390                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Metode Minimum Cost (Least Cost)

```
METODE MINIMUM COST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ATURAN:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Cari sel dengan BIAYA TERENDAH (cᵢⱼ minimum)               │   │
│  │  2. Alokasikan sebanyak mungkin ke sel tersebut                │   │
│  │  3. Coret baris/kolom yang sudah habis                         │   │
│  │  4. Ulangi sampai semua teralokasi                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH-LANGKAH:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Biaya minimum = 6 (sel P1-G2)                                 │   │
│  │  x₁₂ = min(100, 180) = 100   → P1 habis                        │   │
│  │                                                                  │   │
│  │  Biaya minimum berikutnya = 8 (tapi P1 habis)                  │   │
│  │  Biaya minimum berikutnya = 9 (sel P2-G1 atau P3-G2)           │   │
│  │  x₂₁ = min(150, 120) = 120   → G1 habis                        │   │
│  │                                                                  │   │
│  │  x₃₂ = min(200, 80) = 80     → G2 habis                        │   │
│  │                                                                  │   │
│  │  Sisa: P2 = 30, P3 = 120, G3 = 150                             │   │
│  │  x₂₃ = 30, x₃₃ = 120                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HASIL MINIMUM COST:                                                    │
│  ┌─────────┬─────────┬─────────┬─────────┬─────────┐                   │
│  │         │   G1    │   G2    │   G3    │ Supply  │                   │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┤                   │
│  │   P1    │    8    │ [100] 6 │   10    │   100   │                   │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┤                   │
│  │   P2    │ [120] 9 │   12    │ [30] 13 │   150   │                   │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┤                   │
│  │   P3    │   14    │ [80] 9  │[120] 16 │   200   │                   │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┤                   │
│  │ Demand  │   120   │   180   │   150   │   450   │                   │
│  └─────────┴─────────┴─────────┴─────────┴─────────┘                   │
│                                                                         │
│  Total Cost = 100(6) + 120(9) + 30(13) + 80(9) + 120(16)               │
│             = 600 + 1080 + 390 + 720 + 1920 = 4,710                    │
│                                                                         │
│  LEBIH BAIK dari NWCM! (4,710 < 5,390)                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Metode Vogel's Approximation (VAM)

```
METODE VAM (VOGEL'S APPROXIMATION METHOD)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  VAM menggunakan konsep "PENALTY" untuk menentukan prioritas   │   │
│  │  alokasi. Penalty = selisih antara 2 biaya terkecil di         │   │
│  │  setiap baris/kolom.                                           │   │
│  │                                                                  │   │
│  │  Alokasi dimulai dari baris/kolom dengan penalty TERBESAR      │   │
│  │  (karena "kerugian" jika tidak memilih biaya terkecil)         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH VAM:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Hitung PENALTY setiap baris dan kolom                      │   │
│  │     Penalty = biaya terkecil ke-2 - biaya terkecil ke-1        │   │
│  │                                                                  │   │
│  │  2. Pilih baris/kolom dengan penalty TERBESAR                  │   │
│  │                                                                  │   │
│  │  3. Alokasikan sebanyak mungkin ke sel dengan biaya            │   │
│  │     TERENDAH di baris/kolom tersebut                           │   │
│  │                                                                  │   │
│  │  4. Coret baris/kolom yang habis                               │   │
│  │                                                                  │   │
│  │  5. Ulangi sampai semua teralokasi                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH ITERASI 1:                                                      │
│  ┌─────────┬─────────┬─────────┬─────────┬─────────┬────────┐          │
│  │         │   G1    │   G2    │   G3    │ Supply  │Penalty │          │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┼────────┤          │
│  │   P1    │    8    │    6    │   10    │   100   │ 8-6=2  │          │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┼────────┤          │
│  │   P2    │    9    │   12    │   13    │   150   │12-9=3  │          │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┼────────┤          │
│  │   P3    │   14    │    9    │   16    │   200   │14-9=5←│          │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┼────────┤          │
│  │ Demand  │   120   │   180   │   150   │   450   │        │          │
│  ├─────────┼─────────┼─────────┼─────────┼─────────┼────────┤          │
│  │ Penalty │ 9-8=1   │ 9-6=3   │13-10=3  │         │        │          │
│  └─────────┴─────────┴─────────┴─────────┴─────────┴────────┘          │
│                                                                         │
│  Penalty terbesar = 5 (baris P3)                                       │
│  Biaya terkecil di P3 = 9 (kolom G2)                                   │
│  Alokasi: x₃₂ = min(200, 180) = 180 → G2 habis                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Metode MODI (Optimality Test)

```
METODE MODI (MODIFIED DISTRIBUTION)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TUJUAN:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Menguji apakah solusi yang diperoleh dari NWCM/VAM sudah     │   │
│  │  OPTIMAL atau belum. Jika belum, perbaiki!                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LANGKAH MODI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. HITUNG uᵢ dan vⱼ untuk sel BASIC (terisi)                  │   │
│  │     uᵢ + vⱼ = cᵢⱼ                                              │   │
│  │     Set u₁ = 0 (atau nilai sembarang)                          │   │
│  │                                                                  │   │
│  │  2. HITUNG opportunity cost untuk sel NON-BASIC (kosong)       │   │
│  │     Δᵢⱼ = cᵢⱼ - (uᵢ + vⱼ)                                      │   │
│  │                                                                  │   │
│  │  3. CEK OPTIMALITAS                                             │   │
│  │     Jika semua Δᵢⱼ ≥ 0 → OPTIMAL                               │   │
│  │     Jika ada Δᵢⱼ < 0  → BELUM OPTIMAL (perlu perbaikan)        │   │
│  │                                                                  │   │
│  │  4. JIKA BELUM OPTIMAL:                                         │   │
│  │     • Pilih sel dengan Δᵢⱼ paling negatif (entering cell)     │   │
│  │     • Buat closed loop dari sel tersebut                       │   │
│  │     • Realokasi sepanjang loop                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH MENGHITUNG u dan v:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dari hasil NWCM (m + n - 1 = 5 sel basic):                    │   │
│  │  Set u₁ = 0                                                     │   │
│  │                                                                  │   │
│  │  Sel (1,1): u₁ + v₁ = 8   → v₁ = 8                             │   │
│  │  Sel (2,1): u₂ + v₁ = 9   → u₂ = 1                             │   │
│  │  Sel (2,2): u₂ + v₂ = 12  → v₂ = 11                            │   │
│  │  Sel (3,2): u₃ + v₂ = 9   → u₃ = -2                            │   │
│  │  Sel (3,3): u₃ + v₃ = 16  → v₃ = 18                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Stepping Stone (Loop Realokasi)

```
STEPPING STONE METHOD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP CLOSED LOOP:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Untuk memperbaiki solusi, buat CLOSED LOOP dari sel entering  │   │
│  │  ke sel-sel basic yang ada.                                    │   │
│  │                                                                  │   │
│  │  Aturan loop:                                                   │   │
│  │  • Dimulai dan diakhiri di sel entering (non-basic)            │   │
│  │  • Setiap corner harus di sel basic (kecuali sel awal)         │   │
│  │  • Hanya bergerak horizontal/vertikal                          │   │
│  │  • Tanda bergantian: +, -, +, -, ...                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH LOOP:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────┬─────────┬─────────┐                               │   │
│  │  │         │   G1    │   G2    │                               │   │
│  │  ├─────────┼─────────┼─────────┤                               │   │
│  │  │   P1    │ [100]+  │  ←──────│ ← Entering cell (P1,G2)      │   │
│  │  │         │    ↓    │    -    │                               │   │
│  │  ├─────────┼─────────┼─────────┤                               │   │
│  │  │   P2    │ [ 20]-  │  ───→  [130]+                          │   │
│  │  └─────────┴─────────┴─────────┘                               │   │
│  │                                                                  │   │
│  │  Loop: (P1,G2)+ → (P2,G2)- → (P2,G1)+ → (P1,G1)-                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REALOKASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Tentukan θ = min(nilai sel dengan tanda -)                  │   │
│  │  • Tambahkan θ ke sel dengan tanda +                           │   │
│  │  • Kurangkan θ dari sel dengan tanda -                         │   │
│  │  • Sel yang menjadi 0 = leaving cell                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Unbalanced Transportation Problem

```
MASALAH TIDAK SEIMBANG (UNBALANCED)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JIKA TOTAL SUPPLY ≠ TOTAL DEMAND:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  KASUS 1: Supply > Demand                                       │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Tambahkan DUMMY DESTINATION                            ││   │
│  │  │  • Demand dummy = Supply - Demand (kelebihan supply)      ││   │
│  │  │  • Biaya ke dummy = 0 (tidak ada pengiriman nyata)       ││   │
│  │  │  • Alokasi ke dummy = barang tidak terkirim (excess)     ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  KASUS 2: Demand > Supply                                       │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Tambahkan DUMMY SOURCE                                  ││   │
│  │  │  • Supply dummy = Demand - Supply (kekurangan supply)     ││   │
│  │  │  • Biaya dari dummy = 0                                    ││   │
│  │  │  • Alokasi dari dummy = demand tidak terpenuhi            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Supply: 100, 150, 200 = 450                                   │   │
│  │  Demand: 120, 180, 200 = 500                                   │   │
│  │                                                                  │   │
│  │  Demand > Supply → Tambah DUMMY SOURCE                         │   │
│  │  Supply dummy = 500 - 450 = 50                                 │   │
│  │                                                                  │   │
│  │  ┌─────────┬─────────┬─────────┬─────────┬─────────┐           │   │
│  │  │         │   G1    │   G2    │   G3    │ Supply  │           │   │
│  │  ├─────────┼─────────┼─────────┼─────────┼─────────┤           │   │
│  │  │   P1    │    8    │    6    │   10    │   100   │           │   │
│  │  │   P2    │    9    │   12    │   13    │   150   │           │   │
│  │  │   P3    │   14    │    9    │   16    │   200   │           │   │
│  │  │  DUMMY  │    0    │    0    │    0    │    50   │ ← TAMBAH  │   │
│  │  ├─────────┼─────────┼─────────┼─────────┼─────────┤           │   │
│  │  │ Demand  │   120   │   180   │   200   │   500   │           │   │
│  │  └─────────┴─────────┴─────────┴─────────┴─────────┘           │   │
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
│  TRANSPORTATION PROBLEM:                                                │
│  • Distribusi dari sources ke destinations dengan biaya minimum        │
│  • Model LP khusus dengan m supply constraints dan n demand constraints│
│  • Syarat: Total Supply = Total Demand (balanced)                      │
│                                                                         │
│  METODE INISIAL (INITIAL FEASIBLE SOLUTION):                            │
│  1. NWCM (North-West Corner): Mulai dari pojok kiri atas              │
│  2. Minimum Cost: Prioritas sel dengan biaya terendah                 │
│  3. VAM: Gunakan penalty untuk prioritas alokasi                      │
│     → VAM biasanya memberikan solusi awal terbaik                     │
│                                                                         │
│  OPTIMALITY TEST:                                                       │
│  • Metode MODI: Hitung u, v dan opportunity cost Δᵢⱼ                  │
│  • Jika semua Δᵢⱼ ≥ 0 → OPTIMAL                                       │
│  • Jika ada Δᵢⱼ < 0 → Perbaiki dengan stepping stone                  │
│                                                                         │
│  KASUS KHUSUS:                                                          │
│  • Unbalanced: Tambahkan dummy source atau destination                │
│  • Degeneracy: Sel basic < m + n - 1                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Selesaikan masalah transportasi berikut dengan NWCM dan VAM:
   
   |        | D1  | D2  | D3  | Supply |
   |--------|-----|-----|-----|--------|
   | S1     | 3   | 2   | 7   | 40     |
   | S2     | 4   | 4   | 5   | 60     |
   | S3     | 6   | 5   | 4   | 50     |
   | Demand | 50  | 50  | 50  |        |

2. Bandingkan total cost dari NWCM dan VAM!

3. Gunakan metode MODI untuk menguji optimalitas!

4. Jelaskan cara menangani masalah transportasi yang unbalanced!

5. Sebutkan kelebihan metode VAM dibandingkan NWCM!
```

---

## 12. Referensi

1. Hillier, F.S. & Lieberman, G.J. - Introduction to Operations Research
2. Taha, H.A. - Operations Research: An Introduction

---

## 13. Topik Selanjutnya

**Permasalahan Penugasan**
- Assignment Problem
- Hungarian Method
- Aplikasi penugasan optimal
