# Input/Output System
**Persona:** Andri Heryandi, M.T.
**Mata Kuliah:** Organisasi dan Arsitektur Komputer
**Code:** 01161
**SKS:** 3
**Semester:** 2
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** I/O, programmed I/O, interrupt, DMA, bus, interface, peripheral

---

## 1. Pendahuluan

```
SISTEM INPUT/OUTPUT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI SISTEM I/O:                                                     │
│  • Komunikasi CPU dengan dunia luar                                    │
│  • Menghubungkan berbagai peripheral                                   │
│  • Transfer data antara komputer dan device                           │
│                                                                         │
│  CONTOH PERANGKAT I/O:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  INPUT:              OUTPUT:            I/O:                   │   │
│  │  • Keyboard          • Monitor          • Hard Disk            │   │
│  │  • Mouse             • Printer          • Network Card         │   │
│  │  • Scanner           • Speaker          • USB Device           │   │
│  │  • Camera            • Projector        • SSD                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MASALAH I/O:                                                           │
│  • Kecepatan berbeda-beda (keyboard vs SSD vs network)               │
│  • Format data berbeda                                                 │
│  • Timing berbeda                                                      │
│  • Metode operasi berbeda                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. I/O Module

```
I/O MODULE (CONTROLLER)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNGSI I/O MODULE:                                                     │
│  • Interface antara CPU/Memory dengan peripheral                       │
│  • Menangani perbedaan kecepatan                                       │
│  • Konversi format data                                                │
│  • Buffering data                                                      │
│                                                                         │
│  STRUKTUR:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              ┌──────────────────────┐                           │   │
│  │              │      System Bus      │                           │   │
│  │              └──────────┬───────────┘                           │   │
│  │                         │                                        │   │
│  │                         ▼                                        │   │
│  │         ┌───────────────────────────────────┐                   │   │
│  │         │          I/O MODULE               │                   │   │
│  │         │  ┌─────────────────────────────┐  │                   │   │
│  │         │  │  Data Register              │  │                   │   │
│  │         │  │  Status Register            │  │                   │   │
│  │         │  │  Control Register           │  │                   │   │
│  │         │  │  Control Logic              │  │                   │   │
│  │         │  └─────────────────────────────┘  │                   │   │
│  │         └───────────────────────────────────┘                   │   │
│  │                         │                                        │   │
│  │              ┌──────────┴──────────┐                            │   │
│  │              ▼                     ▼                            │   │
│  │         ┌────────┐            ┌────────┐                       │   │
│  │         │Device 1│            │Device 2│                       │   │
│  │         └────────┘            └────────┘                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Teknik I/O

```
TEKNIK-TEKNIK I/O

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  3 TEKNIK UTAMA:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PROGRAMMED I/O                                              │   │
│  │     • CPU mengontrol I/O secara langsung                       │   │
│  │     • CPU terus menerus cek status (polling)                   │   │
│  │     • CPU tidak bisa kerja lain saat menunggu                  │   │
│  │                                                                  │   │
│  │  2. INTERRUPT-DRIVEN I/O                                        │   │
│  │     • Device memberi sinyal (interrupt) saat siap              │   │
│  │     • CPU bisa kerja lain sambil menunggu                      │   │
│  │     • Transfer tetap melalui CPU                               │   │
│  │                                                                  │   │
│  │  3. DIRECT MEMORY ACCESS (DMA)                                  │   │
│  │     • Transfer langsung antara I/O dan Memory                  │   │
│  │     • CPU tidak terlibat dalam transfer                        │   │
│  │     • Paling efisien untuk transfer besar                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek        │ Programmed │ Interrupt │  DMA                 │    │
│  │  ─────────────┼────────────┼───────────┼──────────────────────│    │
│  │  CPU Usage    │ Tinggi     │ Medium    │ Rendah               │    │
│  │  Kompleksitas │ Rendah     │ Medium    │ Tinggi               │    │
│  │  Kecepatan    │ Lambat     │ Medium    │ Cepat                │    │
│  │  Untuk        │ Simple dev │ Medium    │ Bulk transfer        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Programmed I/O

```
PROGRAMMED I/O (POLLING)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CARA KERJA:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     CPU                    I/O Module           Device          │   │
│  │      │                         │                   │            │   │
│  │      │──── Read Status ───────►│                   │            │   │
│  │      │◄─── Not Ready ──────────│                   │            │   │
│  │      │                         │                   │            │   │
│  │      │──── Read Status ───────►│                   │            │   │
│  │      │◄─── Not Ready ──────────│                   │            │   │
│  │      │       (polling)         │                   │            │   │
│  │      │──── Read Status ───────►│                   │            │   │
│  │      │◄─── Ready ──────────────│                   │            │   │
│  │      │                         │                   │            │   │
│  │      │──── Read Data ─────────►│                   │            │   │
│  │      │◄─── Data ───────────────│                   │            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PSEUDOCODE:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  // Membaca data dari I/O                                      │   │
│  │  REPEAT                                                         │   │
│  │      status = READ(status_register)                            │   │
│  │  UNTIL status == READY                                          │   │
│  │                                                                  │   │
│  │  data = READ(data_register)                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN: Simple                                                     │
│  KEKURANGAN: CPU sibuk polling (busy waiting), tidak efisien          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Interrupt-Driven I/O

```
INTERRUPT-DRIVEN I/O

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CARA KERJA:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     CPU                    I/O Module           Device          │   │
│  │      │                         │                   │            │   │
│  │      │──── Issue I/O cmd ─────►│                   │            │   │
│  │      │                         │                   │            │   │
│  │      │ (CPU does other work)   │◄── Process ──────►│            │   │
│  │      │  ┌─────────────────┐    │                   │            │   │
│  │      │  │ Execute other   │    │                   │            │   │
│  │      │  │ instructions    │    │                   │            │   │
│  │      │  └─────────────────┘    │                   │            │   │
│  │      │                         │                   │            │   │
│  │      │◄──── INTERRUPT ─────────│  (I/O ready)      │            │   │
│  │      │                         │                   │            │   │
│  │      │──── Read Data ─────────►│                   │            │   │
│  │      │◄─── Data ───────────────│                   │            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTERRUPT HANDLING:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Device selesai → kirim interrupt signal                   │   │
│  │  2. CPU pause current task                                     │   │
│  │  3. Save context (registers, PC)                               │   │
│  │  4. Jump ke Interrupt Service Routine (ISR)                    │   │
│  │  5. Handle I/O                                                  │   │
│  │  6. Restore context                                             │   │
│  │  7. Resume original task                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN: CPU tidak busy waiting                                     │
│  KEKURANGAN: Transfer masih via CPU, context switch overhead          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. DMA (Direct Memory Access)

```
DIRECT MEMORY ACCESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Transfer data langsung antara I/O dan Memory                        │
│  • Tanpa campur tangan CPU                                             │
│  • Menggunakan DMA Controller                                          │
│                                                                         │
│  STRUKTUR:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │      ┌─────┐     System Bus      ┌──────────┐                  │   │
│  │      │ CPU │◄───────────────────►│  Memory  │                  │   │
│  │      └─────┘                     └──────────┘                  │   │
│  │         │                              ▲                        │   │
│  │         │                              │                        │   │
│  │    ┌────┴────┐                    ┌────┴─────┐                 │   │
│  │    │  DMA    │◄──────────────────►│ I/O      │                 │   │
│  │    │ Control │    Direct Path     │ Device   │                 │   │
│  │    └─────────┘                    └──────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CARA KERJA:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CPU setup DMA:                                              │   │
│  │     - Memory address (mulai dari mana)                         │   │
│  │     - Byte count (berapa banyak)                               │   │
│  │     - Direction (read/write)                                   │   │
│  │     - Start command                                             │   │
│  │                                                                  │   │
│  │  2. DMA Controller takes over the bus                          │   │
│  │                                                                  │   │
│  │  3. Transfer data (CPU free untuk kerja lain)                  │   │
│  │                                                                  │   │
│  │  4. DMA sends interrupt ke CPU (transfer complete)             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MODE DMA:                                                              │
│  • Burst Mode: DMA monopoli bus sampai selesai                        │
│  • Cycle Stealing: DMA ambil bus satu cycle per transfer             │
│  • Transparent: DMA hanya pakai bus saat CPU tidak pakai             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. I/O Addressing

```
PENGALAMATAN I/O

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MEMORY-MAPPED I/O                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • I/O devices share address space dengan memory               │   │
│  │  • Akses I/O menggunakan instruksi LOAD/STORE                 │   │
│  │  • Lebih fleksibel (semua instruksi memory bisa dipakai)      │   │
│  │                                                                  │   │
│  │  Address Space:                                                 │   │
│  │  ┌─────────────────────┐                                       │   │
│  │  │      Memory         │ 0x00000000 - 0x7FFFFFFF              │   │
│  │  ├─────────────────────┤                                       │   │
│  │  │    I/O Devices      │ 0x80000000 - 0xFFFFFFFF              │   │
│  │  └─────────────────────┘                                       │   │
│  │                                                                  │   │
│  │  Contoh: LOAD R1, 0x80001000  ; baca dari I/O device          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. ISOLATED I/O (Port-Mapped I/O)                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • I/O memiliki address space terpisah                         │   │
│  │  • Menggunakan instruksi khusus IN/OUT                         │   │
│  │  • Address space memori penuh untuk memory                     │   │
│  │                                                                  │   │
│  │  Contoh (x86):                                                  │   │
│  │  IN  AL, 60h    ; baca dari port 60h (keyboard)               │   │
│  │  OUT 21h, AL    ; tulis ke port 21h (PIC)                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Bus System

```
SISTEM BUS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS BUS:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                   DATA BUS                              │   │   │
│  │  │  • Transfer data aktual                                 │   │   │
│  │  │  • Bidirectional                                        │   │   │
│  │  │  • Width: 8, 16, 32, 64 bit                            │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                  ADDRESS BUS                            │   │   │
│  │  │  • Menentukan lokasi (memory/I/O)                      │   │   │
│  │  │  • Unidirectional (dari CPU)                           │   │   │
│  │  │  • Width menentukan addressable space                  │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                  CONTROL BUS                            │   │   │
│  │  │  • Sinyal kontrol (Read, Write, IRQ, etc.)             │   │   │
│  │  │  • Timing dan synchronization                          │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH BUS STANDARD:                                                   │
│  • PCI (Peripheral Component Interconnect)                            │
│  • PCIe (PCI Express) - serial, point-to-point                       │
│  • USB (Universal Serial Bus)                                         │
│  • SATA (Serial ATA)                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  I/O MODULE:                                                            │
│  • Interface antara CPU/Memory dan peripheral                         │
│  • Menangani perbedaan kecepatan dan format                           │
│                                                                         │
│  TEKNIK I/O:                                                            │
│  • Programmed I/O: CPU polling, tidak efisien                         │
│  • Interrupt-Driven: CPU bebas saat menunggu                          │
│  • DMA: Transfer tanpa CPU, paling efisien                            │
│                                                                         │
│  ADDRESSING:                                                            │
│  • Memory-Mapped: I/O share address dengan memory                     │
│  • Isolated I/O: Address terpisah, instruksi IN/OUT                   │
│                                                                         │
│  BUS:                                                                   │
│  • Data Bus: transfer data                                            │
│  • Address Bus: lokasi                                                │
│  • Control Bus: sinyal kontrol                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Jelaskan 3 teknik I/O dan bandingkan efisiensinya!

2. Gambarkan diagram interrupt handling!

3. Jelaskan cara kerja DMA dan mengapa lebih efisien!

4. Bandingkan Memory-Mapped I/O vs Isolated I/O!

5. Sebutkan 3 mode DMA dan jelaskan perbedaannya!
```

---

## 11. Referensi

1. Stallings - Computer Organization and Architecture
2. Hennessy & Patterson - Computer Architecture

---

## 12. Topik Selanjutnya

**Arsitektur Modern**
- Multicore processors
- GPU architecture
- SIMD/SIMT
- Heterogeneous computing
