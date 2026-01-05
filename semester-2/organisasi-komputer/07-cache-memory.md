# Cache Memory
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Organisasi dan Arsitektur Komputer
**Code:** 01161
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** cache, hit, miss, direct mapping, associative, set-associative, write policy

---

## 1. Pendahuluan

```
MENGAPA BUTUH CACHE?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH: CPU vs Memory Speed Gap                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  CPU Speed: ~3 GHz (0.3 ns per cycle)                          │   │
│  │  RAM Speed: ~50-100 ns per access                              │   │
│  │                                                                  │   │
│  │  Gap: CPU harus menunggu 100-300 cycle untuk data dari RAM!    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SOLUSI: CACHE MEMORY                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       CPU ◄───► L1 Cache ◄───► L2 Cache ◄───► RAM             │   │
│  │             (~1 ns)      (~10 ns)       (~100 ns)              │   │
│  │                                                                  │   │
│  │  • Cache = memori kecil, sangat cepat, dekat CPU               │   │
│  │  • Menyimpan data yang sering diakses                          │   │
│  │  • Menggunakan prinsip locality                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Dasar Cache

```
TERMINOLOGI CACHE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CACHE HIT:                                                             │
│  • Data ditemukan di cache                                             │
│  • Akses cepat!                                                        │
│                                                                         │
│  CACHE MISS:                                                            │
│  • Data TIDAK ada di cache                                             │
│  • Harus ambil dari level bawah (RAM)                                  │
│  • Lebih lambat                                                        │
│                                                                         │
│  HIT RATE = Hits / (Hits + Misses)                                     │
│  MISS RATE = 1 - Hit Rate                                              │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1000 akses memori:                                             │   │
│  │  • 950 cache hits                                               │   │
│  │  • 50 cache misses                                              │   │
│  │                                                                  │   │
│  │  Hit Rate = 950/1000 = 95%                                     │   │
│  │  Miss Rate = 50/1000 = 5%                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AVERAGE ACCESS TIME:                                                   │
│  T_avg = (Hit Rate × T_cache) + (Miss Rate × T_memory)                │
│                                                                         │
│  Contoh: T_cache = 1 ns, T_memory = 100 ns, Hit Rate = 95%            │
│  T_avg = 0.95 × 1 + 0.05 × 100 = 0.95 + 5 = 5.95 ns                  │
│  (Jauh lebih cepat dari 100 ns!)                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Struktur Cache

```
STRUKTUR CACHE LINE/BLOCK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CACHE LINE:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────┬──────────┬────────────────────────────────────┐     │   │
│  │  │ Valid │   Tag    │              Data Block            │     │   │
│  │  │ (1bit)│  (n bits)│           (64-128 bytes)           │     │   │
│  │  └───────┴──────────┴────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  │  Valid Bit: 1 = data valid, 0 = invalid                        │   │
│  │  Tag: Identifier untuk cek apakah data yang dicari             │   │
│  │  Data Block: Data aktual yang disimpan                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PEMBAGIAN ADDRESS:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Memory Address (32-bit example):                              │   │
│  │  ┌────────────────┬─────────────┬──────────────┐               │   │
│  │  │      Tag       │    Index    │    Offset    │               │   │
│  │  │   (20 bits)    │  (8 bits)   │   (4 bits)   │               │   │
│  │  └────────────────┴─────────────┴──────────────┘               │   │
│  │                                                                  │   │
│  │  Tag    : Membedakan blok memori yang berbeda                  │   │
│  │  Index  : Menentukan cache line yang digunakan                 │   │
│  │  Offset : Posisi data dalam block                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Direct Mapped Cache

```
DIRECT MAPPED CACHE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Setiap block memori hanya bisa disimpan di SATU lokasi cache       │
│  • Lokasi ditentukan oleh: Index = (Block Address) mod (Jumlah Lines) │
│                                                                         │
│  CONTOH: Cache 8 lines, Block 0-31                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Cache Index │ Block yang bisa disimpan di sini                │   │
│  │  ────────────┼────────────────────────────────                 │   │
│  │      0       │ 0, 8, 16, 24                                    │   │
│  │      1       │ 1, 9, 17, 25                                    │   │
│  │      2       │ 2, 10, 18, 26                                   │   │
│  │      3       │ 3, 11, 19, 27                                   │   │
│  │      4       │ 4, 12, 20, 28                                   │   │
│  │      5       │ 5, 13, 21, 29                                   │   │
│  │      6       │ 6, 14, 22, 30                                   │   │
│  │      7       │ 7, 15, 23, 31                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Index │ Valid │  Tag  │        Data                           │   │
│  │  ──────┼───────┼───────┼─────────────                          │   │
│  │    0   │   1   │  0010 │ block data                            │   │
│  │    1   │   0   │  ──── │ ────────────                          │   │
│  │    2   │   1   │  0001 │ block data                            │   │
│  │   ...  │  ...  │  ...  │ ...                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN: Sederhana, cepat                                           │
│  KEKURANGAN: Conflict miss (thrashing)                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Fully Associative Cache

```
FULLY ASSOCIATIVE CACHE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Block memori bisa disimpan di MANA SAJA dalam cache                │
│  • Tidak ada index, hanya tag dan offset                              │
│  • Perlu cari di semua cache lines (parallel search)                  │
│                                                                         │
│  STRUKTUR ADDRESS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ┌──────────────────────────────┬─────────────┐                │   │
│  │  │            Tag               │   Offset    │                │   │
│  │  └──────────────────────────────┴─────────────┘                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CARA KERJA:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Request Tag: 0101                                              │   │
│  │                    ↓                                            │   │
│  │  ┌───────┬───────┬────────┐                                    │   │
│  │  │ Valid │  Tag  │  Data  │  Compare ── Hit/Miss              │   │
│  │  ├───────┼───────┼────────┤                                    │   │
│  │  │   1   │ 0011  │  ...   │  0011 ≠ 0101 → Miss               │   │
│  │  │   1   │ 0101  │  ...   │  0101 = 0101 → HIT!               │   │
│  │  │   1   │ 1010  │  ...   │  (parallel)                       │   │
│  │  │   0   │ ────  │  ...   │                                    │   │
│  │  └───────┴───────┴────────┘                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN: Fleksibel, tidak ada conflict miss                        │
│  KEKURANGAN: Hardware mahal (banyak comparator)                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Set-Associative Cache

```
N-WAY SET-ASSOCIATIVE CACHE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Kompromi antara Direct Mapped dan Fully Associative                │
│  • Cache dibagi menjadi SETS                                           │
│  • Setiap set berisi N WAYS (N cache lines)                           │
│  • Block bisa disimpan di mana saja dalam satu set                    │
│                                                                         │
│  2-WAY SET-ASSOCIATIVE:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Set │     Way 0          │     Way 1                          │   │
│  │  ────┼─────────────────────┼───────────────────────            │   │
│  │   0  │ V │ Tag │ Data     │ V │ Tag │ Data                     │   │
│  │   1  │ V │ Tag │ Data     │ V │ Tag │ Data                     │   │
│  │   2  │ V │ Tag │ Data     │ V │ Tag │ Data                     │   │
│  │   3  │ V │ Tag │ Data     │ V │ Tag │ Data                     │   │
│  │                                                                  │   │
│  │  • 4 sets × 2 ways = 8 cache lines total                       │   │
│  │  • Block bisa di Way 0 ATAU Way 1 dalam set yang ditentukan    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Type              │ Flexibility │ Hardware  │ Speed          │    │
│  │  ──────────────────┼─────────────┼───────────┼────────────────│    │
│  │  Direct Mapped     │ Rendah      │ Simple    │ Fast           │    │
│  │  2-way             │ Medium      │ 2 compare │ Medium         │    │
│  │  4-way             │ Better      │ 4 compare │ Slower         │    │
│  │  Fully Associative │ Maximum     │ Complex   │ Slowest        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Replacement Policy

```
KEBIJAKAN PENGGANTIAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KAPAN DIBUTUHKAN?                                                      │
│  • Saat cache miss dan cache sudah penuh                               │
│  • Harus pilih line mana yang akan diganti                            │
│                                                                         │
│  ALGORITMA:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. LRU (Least Recently Used)                                  │   │
│  │     • Ganti yang PALING LAMA tidak diakses                     │   │
│  │     • Berdasarkan temporal locality                            │   │
│  │     • Butuh tracking access history                            │   │
│  │                                                                  │   │
│  │  2. FIFO (First In First Out)                                  │   │
│  │     • Ganti yang PALING LAMA masuk cache                       │   │
│  │     • Simple, tapi tidak optimal                               │   │
│  │                                                                  │   │
│  │  3. Random                                                      │   │
│  │     • Pilih secara ACAK                                        │   │
│  │     • Paling simple                                            │   │
│  │     • Surprisingly effective                                   │   │
│  │                                                                  │   │
│  │  4. LFU (Least Frequently Used)                                │   │
│  │     • Ganti yang PALING JARANG diakses                         │   │
│  │     • Butuh counter untuk setiap line                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH LRU (4-way cache, access: A, B, C, D, E):                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Access A: [A, -, -, -]                                        │   │
│  │  Access B: [A, B, -, -]                                        │   │
│  │  Access C: [A, B, C, -]                                        │   │
│  │  Access D: [A, B, C, D] ← cache penuh                         │   │
│  │  Access E: [E, B, C, D] ← A diganti (LRU)                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Write Policy

```
KEBIJAKAN PENULISAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WRITE HIT (data ada di cache):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. WRITE-THROUGH                                              │   │
│  │     • Tulis ke cache DAN memory sekaligus                     │   │
│  │     • Data selalu konsisten                                    │   │
│  │     • Lebih lambat (setiap write ke memory)                   │   │
│  │     • Bisa pakai write buffer untuk speedup                   │   │
│  │                                                                  │   │
│  │  2. WRITE-BACK (Copy-Back)                                     │   │
│  │     • Tulis ke cache saja                                      │   │
│  │     • Tandai line sebagai "dirty"                             │   │
│  │     • Tulis ke memory saat line diganti                       │   │
│  │     • Lebih cepat, tapi kompleks                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WRITE MISS (data tidak ada di cache):                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. WRITE-ALLOCATE (Fetch on Write)                            │   │
│  │     • Load block ke cache, lalu tulis                         │   │
│  │     • Biasa dipakai dengan write-back                         │   │
│  │                                                                  │   │
│  │  2. NO-WRITE-ALLOCATE (Write Around)                           │   │
│  │     • Tulis langsung ke memory                                 │   │
│  │     • Tidak load ke cache                                      │   │
│  │     • Biasa dipakai dengan write-through                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Cache Levels

```
LEVEL-LEVEL CACHE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MODERN CPU CACHE HIERARCHY:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                        CPU Core                         │   │   │
│  │  │  ┌─────────────┐    ┌─────────────┐                    │   │   │
│  │  │  │  L1 I-Cache │    │  L1 D-Cache │  ← Per core       │   │   │
│  │  │  │   32 KB     │    │    32 KB    │     ~1-2 ns       │   │   │
│  │  │  └──────┬──────┘    └──────┬──────┘                    │   │   │
│  │  │         └────────┬─────────┘                           │   │   │
│  │  │                  ▼                                     │   │   │
│  │  │         ┌─────────────┐                                │   │   │
│  │  │         │  L2 Cache   │  ← Per core                   │   │   │
│  │  │         │  256 KB     │     ~3-10 ns                  │   │   │
│  │  │         └──────┬──────┘                                │   │   │
│  │  └────────────────┼───────────────────────────────────────┘   │   │
│  │                   ▼                                            │   │
│  │         ┌─────────────────────┐                               │   │
│  │         │      L3 Cache       │  ← Shared                    │   │
│  │         │      8-32 MB        │     ~10-20 ns                │   │
│  │         └──────────┬──────────┘                               │   │
│  │                    ▼                                          │   │
│  │         ┌─────────────────────┐                               │   │
│  │         │     Main Memory     │                               │   │
│  │         │       (RAM)         │     ~50-100 ns               │   │
│  │         └─────────────────────┘                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  L1 I-Cache: Instruction cache                                         │
│  L1 D-Cache: Data cache                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP DASAR:                                                          │
│  • Cache menjembatani speed gap CPU-Memory                             │
│  • Hit Rate menentukan efektivitas cache                              │
│                                                                         │
│  MAPPING TECHNIQUES:                                                    │
│  • Direct Mapped: simple, conflict miss                               │
│  • Fully Associative: flexible, hardware mahal                        │
│  • Set-Associative: kompromi terbaik                                  │
│                                                                         │
│  REPLACEMENT POLICY:                                                    │
│  • LRU, FIFO, Random, LFU                                             │
│                                                                         │
│  WRITE POLICY:                                                          │
│  • Write-through vs Write-back                                        │
│  • Write-allocate vs No-write-allocate                               │
│                                                                         │
│  CACHE LEVELS:                                                          │
│  • L1 (per core): kecil, tercepat                                     │
│  • L2 (per core): medium                                              │
│  • L3 (shared): besar, lebih lambat                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Hitung average access time jika hit rate 90%,
   T_cache = 2 ns, T_memory = 100 ns!

2. Jelaskan perbedaan Direct Mapped, Fully Associative,
   dan Set-Associative cache!

3. Bandingkan LRU dan FIFO replacement policy!

4. Jelaskan perbedaan write-through dan write-back!

5. Cache 4KB, block size 64B, 4-way set associative.
   Hitung jumlah sets dan breakdown address bits (32-bit)!
```

---

## 12. Referensi

1. Stallings - Computer Organization and Architecture
2. Hennessy & Patterson - Computer Architecture

---

## 13. Topik Selanjutnya

**Input/Output System**
- I/O Modules
- Programmed I/O, Interrupt-Driven I/O, DMA
- I/O Interfaces
