# Sistem Memori
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Organisasi dan Arsitektur Komputer
**Code:** 01161
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** memory, RAM, ROM, SRAM, DRAM, hierarchy, addressing, timing

---

## 1. Pendahuluan

```
SISTEM MEMORI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI MEMORI:                                                         │
│  • Menyimpan program dan data                                          │
│  • Menyediakan akses cepat ke CPU                                      │
│                                                                         │
│  KARAKTERISTIK MEMORI:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Kapasitas    : Berapa banyak data bisa disimpan           │   │
│  │  2. Access Time  : Waktu untuk membaca/menulis                 │   │
│  │  3. Cycle Time   : Waktu minimum antar akses                  │   │
│  │  4. Transfer Rate: Kecepatan transfer data                    │   │
│  │  5. Volatility   : Apakah data hilang saat power off          │   │
│  │  6. Cost         : Harga per bit                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRADE-OFF:                                                             │
│  Kecepatan ↑ = Kapasitas ↓ = Biaya ↑                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Hierarki Memori

```
MEMORY HIERARCHY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                      ▲ Kecepatan, Biaya                                │
│                      │                                                  │
│                   Registers   (< 1 ns, KB)                             │
│                  ───────────                                            │
│                    L1 Cache   (1-2 ns, 32-64 KB)                       │
│                 ─────────────                                           │
│                    L2 Cache   (3-10 ns, 256 KB-1 MB)                   │
│               ───────────────                                           │
│                    L3 Cache   (10-20 ns, 4-32 MB)                      │
│             ─────────────────                                           │
│                  Main Memory (RAM)  (50-100 ns, GB)                    │
│           ───────────────────────                                       │
│                      SSD      (50-150 μs, TB)                          │
│         ─────────────────────────                                       │
│                      HDD      (5-10 ms, TB)                            │
│       ───────────────────────────                                       │
│                 Tape/Cloud    (seconds, PB)                            │
│                      │                                                  │
│                      ▼ Kapasitas                                       │
│                                                                         │
│  PRINSIP LOCALITY:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Temporal Locality:                                             │   │
│  │  • Data yang baru diakses, kemungkinan akan diakses lagi       │   │
│  │                                                                  │   │
│  │  Spatial Locality:                                              │   │
│  │  • Data di sekitar lokasi yang diakses, mungkin diakses        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Jenis Memori

```
KLASIFIKASI MEMORI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BERDASARKAN VOLATILITY:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  VOLATILE (data hilang saat power off):                        │   │
│  │  • RAM (Random Access Memory)                                  │   │
│  │    - SRAM (Static RAM): cache                                  │   │
│  │    - DRAM (Dynamic RAM): main memory                          │   │
│  │                                                                  │   │
│  │  NON-VOLATILE (data tetap):                                    │   │
│  │  • ROM (Read Only Memory)                                      │   │
│  │  • Flash Memory (SSD, USB drive)                              │   │
│  │  • HDD (Hard Disk Drive)                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BERDASARKAN ACCESS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Random Access:                                                 │   │
│  │  • Akses langsung ke lokasi manapun                           │   │
│  │  • Waktu akses konstan                                         │   │
│  │  • Contoh: RAM, ROM                                            │   │
│  │                                                                  │   │
│  │  Sequential Access:                                             │   │
│  │  • Harus akses secara berurutan                                │   │
│  │  • Contoh: Tape                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. RAM - SRAM vs DRAM

```
SRAM vs DRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SRAM (Static RAM):                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Menggunakan flip-flop (6 transistor per bit)                │   │
│  │  • Tidak perlu refresh                                         │   │
│  │  • Lebih cepat (1-10 ns)                                       │   │
│  │  • Lebih mahal                                                  │   │
│  │  • Konsumsi daya rendah (idle)                                 │   │
│  │  • Digunakan untuk: Cache (L1, L2, L3)                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DRAM (Dynamic RAM):                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Menggunakan capacitor (1 transistor + 1 capacitor per bit) │   │
│  │  • Perlu refresh periodik (ms)                                 │   │
│  │  • Lebih lambat (50-100 ns)                                    │   │
│  │  • Lebih murah                                                  │   │
│  │  • Kapasitas lebih besar                                       │   │
│  │  • Digunakan untuk: Main Memory                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek       │   SRAM            │   DRAM                     │    │
│  │  ────────────┼───────────────────┼────────────────────────────│    │
│  │  Speed       │   Cepat (ns)      │   Lambat (50-100 ns)       │    │
│  │  Density     │   Rendah          │   Tinggi                   │    │
│  │  Cost        │   Mahal           │   Murah                    │    │
│  │  Refresh     │   Tidak perlu     │   Perlu (ms)               │    │
│  │  Power       │   Rendah (idle)   │   Tinggi (refresh)         │    │
│  │  Transistor  │   6 per bit       │   1 per bit                │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. ROM dan Jenis-jenisnya

```
ROM (READ ONLY MEMORY)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS-JENIS ROM:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ROM (Mask ROM)                                             │   │
│  │     • Data ditulis saat fabrikasi                              │   │
│  │     • Tidak bisa diubah                                        │   │
│  │     • Paling murah untuk produksi massal                      │   │
│  │                                                                  │   │
│  │  2. PROM (Programmable ROM)                                    │   │
│  │     • Dapat diprogram sekali                                   │   │
│  │     • Menggunakan fuse yang bisa di-burn                      │   │
│  │                                                                  │   │
│  │  3. EPROM (Erasable PROM)                                      │   │
│  │     • Dapat dihapus dengan UV light                           │   │
│  │     • Dapat diprogram ulang                                    │   │
│  │                                                                  │   │
│  │  4. EEPROM (Electrically Erasable PROM)                        │   │
│  │     • Dapat dihapus secara elektrik                           │   │
│  │     • Dapat diprogram ulang per byte                          │   │
│  │                                                                  │   │
│  │  5. Flash Memory                                                │   │
│  │     • Bentuk modern EEPROM                                     │   │
│  │     • Hapus per block                                          │   │
│  │     • Digunakan: SSD, USB drive, memory card                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENGGUNAAN ROM:                                                        │
│  • BIOS/UEFI                                                           │
│  • Firmware perangkat                                                  │
│  • Bootloader                                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Memory Addressing

```
PENGALAMATAN MEMORI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP DASAR:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Memori = Array of addressable units (bytes/words)             │   │
│  │                                                                  │   │
│  │  Address    Data                                                │   │
│  │  ┌──────┬──────────┐                                           │   │
│  │  │ 0000 │ 10110101 │                                           │   │
│  │  │ 0001 │ 11001010 │                                           │   │
│  │  │ 0002 │ 00101110 │                                           │   │
│  │  │ ...  │   ...    │                                           │   │
│  │  │ FFFF │ 01010101 │                                           │   │
│  │  └──────┴──────────┘                                           │   │
│  │                                                                  │   │
│  │  n-bit address → 2ⁿ locations addressable                     │   │
│  │  16-bit → 64 KB, 32-bit → 4 GB, 64-bit → 16 EB               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BYTE ORDERING (ENDIANNESS):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Value: 0x12345678                                              │   │
│  │                                                                  │   │
│  │  BIG ENDIAN (MSB first):    LITTLE ENDIAN (LSB first):        │   │
│  │  Addr  Value                 Addr  Value                       │   │
│  │  ┌────┬──────┐              ┌────┬──────┐                      │   │
│  │  │ 00 │  12  │              │ 00 │  78  │                      │   │
│  │  │ 01 │  34  │              │ 01 │  56  │                      │   │
│  │  │ 02 │  56  │              │ 02 │  34  │                      │   │
│  │  │ 03 │  78  │              │ 03 │  12  │                      │   │
│  │  └────┴──────┘              └────┴──────┘                      │   │
│  │                                                                  │   │
│  │  Big Endian: Motorola, SPARC, Network protocols               │   │
│  │  Little Endian: Intel x86, AMD                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Memory Organization

```
ORGANISASI MEMORI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MEMORY CHIP:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       Address Lines (A0-An)                                    │   │
│  │              │                                                  │   │
│  │              ▼                                                  │   │
│  │    ┌─────────────────────┐                                     │   │
│  │    │                     │                                     │   │
│  │    │   Memory Array      │──────► Data Lines (D0-Dm)          │   │
│  │    │   (2ⁿ × m bits)     │                                     │   │
│  │    │                     │                                     │   │
│  │    └─────────────────────┘                                     │   │
│  │              ▲                                                  │   │
│  │              │                                                  │   │
│  │    Control (CS, WE, OE)                                        │   │
│  │                                                                  │   │
│  │  CS = Chip Select (aktifkan chip)                              │   │
│  │  WE = Write Enable (mode tulis)                                │   │
│  │  OE = Output Enable (mode baca)                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: Memory 1K × 4 bit                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • 1K = 1024 lokasi = 2¹⁰ → butuh 10 address lines            │   │
│  │  • 4 bit per lokasi → 4 data lines                            │   │
│  │  • Total kapasitas = 1024 × 4 = 4096 bits = 512 bytes         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Memory Expansion

```
MEMPERBESAR KAPASITAS MEMORI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. WORD SIZE EXPANSION (Memperlebar data bus)                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  4 chip 1K × 4bit → 1K × 16bit                                 │   │
│  │                                                                  │   │
│  │    A0-A9 ─────┬──────┬──────┬──────┐                          │   │
│  │               │      │      │      │                          │   │
│  │            ┌──┴──┐┌──┴──┐┌──┴──┐┌──┴──┐                       │   │
│  │            │ 1K  ││ 1K  ││ 1K  ││ 1K  │                       │   │
│  │            │ ×4  ││ ×4  ││ ×4  ││ ×4  │                       │   │
│  │            └──┬──┘└──┬──┘└──┬──┘└──┬──┘                       │   │
│  │               │      │      │      │                          │   │
│  │            D0-D3  D4-D7  D8-D11 D12-D15                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. ADDRESS EXPANSION (Memperbanyak lokasi)                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  4 chip 1K × 4bit → 4K × 4bit                                  │   │
│  │                                                                  │   │
│  │  A0-A9 ke semua chip, A10-A11 ke decoder                      │   │
│  │                                                                  │   │
│  │         A10-A11                                                 │   │
│  │            │                                                    │   │
│  │         ┌──┴──┐                                                │   │
│  │         │2-to-4│ Decoder                                       │   │
│  │         │Decode│                                               │   │
│  │         └──┬───┘                                               │   │
│  │      ┌────┼────┬────┐                                          │   │
│  │      │    │    │    │  (Chip Select)                          │   │
│  │   ┌──┴─┐┌─┴──┐┌┴──┐┌┴──┐                                      │   │
│  │   │ 1K ││ 1K ││1K ││1K │                                      │   │
│  │   └────┘└────┘└───┘└───┘                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Memory Timing

```
TIMING MEMORI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  READ CYCLE:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Address ───┐     ┌───────────────────────────────────         │   │
│  │             └─────┘                                             │   │
│  │                    ├──── Address Setup ────┤                   │   │
│  │                                                                  │   │
│  │  CS      ─────┐         ┌──────────────────                    │   │
│  │               └─────────┘                                       │   │
│  │                                                                  │   │
│  │  Data    ─────────────────────┐     ┌──────                    │   │
│  │                               └─────┘                           │   │
│  │                         ├─Access Time─┤                        │   │
│  │                                                                  │   │
│  │  ├──────────────── Read Cycle Time ────────────────┤           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PARAMETER TIMING:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Access Time (tACC)     : Waktu dari address valid ke data valid│  │
│  │  Cycle Time (tCY)       : Waktu minimum antar akses            │   │
│  │  Setup Time             : Address harus stabil sebelum CS      │   │
│  │  Hold Time              : Address harus stabil setelah CS      │   │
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
│  HIERARKI MEMORI:                                                       │
│  • Register → Cache → RAM → SSD → HDD                                 │
│  • Trade-off: speed vs capacity vs cost                               │
│                                                                         │
│  JENIS MEMORI:                                                          │
│  • Volatile: SRAM (cache), DRAM (main memory)                         │
│  • Non-volatile: ROM, PROM, EPROM, EEPROM, Flash                      │
│                                                                         │
│  SRAM vs DRAM:                                                          │
│  • SRAM: cepat, mahal, untuk cache                                    │
│  • DRAM: lambat, murah, untuk main memory                             │
│                                                                         │
│  ADDRESSING:                                                            │
│  • n-bit address → 2ⁿ locations                                       │
│  • Big Endian vs Little Endian                                        │
│                                                                         │
│  EXPANSION:                                                             │
│  • Word size (parallel chips)                                         │
│  • Address (decoder + chip select)                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan hierarki memori dan prinsip locality!

2. Bandingkan SRAM dan DRAM dalam 5 aspek!

3. Sebutkan jenis-jenis ROM dan perbedaannya!

4. Jelaskan perbedaan Big Endian dan Little Endian!

5. Bagaimana cara expand memori 1K×8 menjadi 4K×8?

6. Hitung jumlah address lines untuk memory 64KB!
```

---

## 12. Referensi

1. Stallings - Computer Organization and Architecture
2. Hennessy & Patterson - Computer Architecture

---

## 13. Topik Selanjutnya

**Cache Memory**
- Konsep cache
- Mapping techniques (Direct, Associative, Set-Associative)
- Replacement policies
- Write policies
