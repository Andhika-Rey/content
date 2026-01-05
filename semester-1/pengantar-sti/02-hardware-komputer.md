# Komponen Hardware Komputer
**Persona:** Dr. Ir. Bambang Susanto, M.T.
**Mata Kuliah:** Pengantar Sistem dan Teknologi Informasi
**Kode:** 01119
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Fundamental
**Keywords:** hardware, CPU, RAM, storage, motherboard, GPU, peripheral, input, output

---

## 1. Pendahuluan

```
KOMPONEN HARDWARE KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Hardware adalah komponen fisik komputer yang dapat dilihat dan        │
│  disentuh. Hardware melakukan pemrosesan data berdasarkan instruksi   │
│  dari software.                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KLASIFIKASI HARDWARE:                                                 │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐        │   │
│  │  │    INPUT     │──►│  PROCESSING  │──►│   OUTPUT     │        │   │
│  │  │   DEVICES    │   │    UNIT      │   │   DEVICES    │        │   │
│  │  └──────────────┘   └──────┬───────┘   └──────────────┘        │   │
│  │                            │                                    │   │
│  │                     ┌──────▼───────┐                            │   │
│  │                     │   STORAGE    │                            │   │
│  │                     │   DEVICES    │                            │   │
│  │                     └──────────────┘                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. CPU (Central Processing Unit)

### 2.1 Pengertian dan Fungsi CPU

```
CPU - OTAK KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CPU (Central Processing Unit) adalah komponen utama yang              │
│  mengeksekusi instruksi dan melakukan perhitungan dalam komputer.     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPONEN INTERNAL CPU:                                                │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                            CPU                                   │   │
│  │  ┌─────────────────────┐    ┌─────────────────────┐            │   │
│  │  │    CONTROL UNIT     │    │         ALU         │            │   │
│  │  │        (CU)         │    │ (Arithmetic Logic   │            │   │
│  │  │                     │    │      Unit)          │            │   │
│  │  │  • Mengatur alur    │    │                     │            │   │
│  │  │    instruksi        │    │  • Operasi aritmatik│            │   │
│  │  │  • Decode           │    │    (+, -, *, /)     │            │   │
│  │  │    instruction      │    │  • Operasi logika   │            │   │
│  │  │  • Koordinasi       │    │    (AND, OR, NOT)   │            │   │
│  │  │    komponen         │    │                     │            │   │
│  │  └─────────────────────┘    └─────────────────────┘            │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐    │   │
│  │  │                     REGISTERS                            │    │   │
│  │  │  • Memori sangat cepat di dalam CPU                     │    │   │
│  │  │  • Menyimpan data sementara saat proses                 │    │   │
│  │  │  • Contoh: Accumulator, Program Counter, Instruction    │    │   │
│  │  └─────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐    │   │
│  │  │                      CACHE                               │    │   │
│  │  │  L1 Cache → L2 Cache → L3 Cache                         │    │   │
│  │  │  (Tercepat)          ↓           (Lebih Lambat)         │    │   │
│  │  │  (Terkecil)          ↓           (Lebih Besar)          │    │   │
│  │  └─────────────────────────────────────────────────────────┘    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Spesifikasi CPU

| Spesifikasi | Penjelasan | Contoh |
|-------------|------------|--------|
| **Clock Speed** | Kecepatan siklus per detik (GHz) | 3.5 GHz |
| **Core** | Jumlah unit pemroses | 8 cores |
| **Thread** | Alur eksekusi paralel | 16 threads |
| **Cache** | Memori cepat internal | 16 MB L3 |
| **TDP** | Konsumsi daya | 65W |
| **Socket** | Jenis koneksi ke motherboard | LGA 1700 |

### 2.3 Vendor CPU

| Vendor | Produk | Keunggulan |
|--------|--------|------------|
| **Intel** | Core i3, i5, i7, i9, Xeon | Performa single-thread, kompatibilitas luas |
| **AMD** | Ryzen 3, 5, 7, 9, Threadripper, EPYC | Multi-core, value for money |
| **Apple** | M1, M2, M3 | Efisiensi daya, integrasi macOS |
| **Qualcomm** | Snapdragon | Mobile devices, ARM architecture |

---

## 3. Memory (RAM)

### 3.1 Pengertian RAM

```
RAM - RANDOM ACCESS MEMORY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RAM adalah memori utama komputer yang menyimpan data dan instruksi   │
│  yang sedang digunakan oleh CPU secara SEMENTARA (volatile).          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KARAKTERISTIK RAM:                                                    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ✓ VOLATILE    - Data hilang saat komputer dimatikan            │   │
│  │ ✓ FAST        - Akses sangat cepat (nanosecond)                │   │
│  │ ✓ RANDOM      - Akses data di posisi manapun dengan kecepatan  │   │
│  │                 yang sama                                       │   │
│  │ ✓ TEMPORARY   - Penyimpanan sementara saat proses              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HIERARKI MEMORI (Kecepatan vs Kapasitas):                            │
│                                                                         │
│       ┌───────────┐  Tercepat, Terkecil                               │
│       │ Registers │                                                    │
│       ├───────────┤                                                    │
│       │   Cache   │                                                    │
│       ├───────────┤                                                    │
│       │    RAM    │  ← Yang dibahas di sini                           │
│       ├───────────┤                                                    │
│       │  SSD/HDD  │                                                    │
│       ├───────────┤                                                    │
│       │   Cloud   │  Terlambat, Terbesar                              │
│       └───────────┘                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Jenis RAM

| Jenis | Deskripsi | Penggunaan |
|-------|-----------|------------|
| **DDR4** | Double Data Rate 4th Gen | PC mainstream saat ini |
| **DDR5** | DDR5, lebih cepat dari DDR4 | PC terbaru, gaming high-end |
| **DDR3** | Generasi lama | PC lama |
| **LPDDR** | Low Power DDR | Laptop, mobile devices |
| **ECC RAM** | Error-Correcting Code | Server, workstation |

### 3.3 Spesifikasi RAM

| Spesifikasi | Contoh | Penjelasan |
|-------------|--------|------------|
| **Kapasitas** | 8GB, 16GB, 32GB | Semakin besar, semakin banyak program berjalan |
| **Speed** | 3200 MHz, 3600 MHz | Kecepatan transfer data |
| **Latency** | CL16, CL18 | Delay akses (lebih kecil = lebih baik) |
| **Form Factor** | DIMM, SO-DIMM | Desktop vs Laptop |
| **Channel** | Dual, Quad | Paralel access untuk performa |

---

## 4. Storage (Penyimpanan)

### 4.1 Jenis-Jenis Storage

```
TYPES OF STORAGE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. HDD (Hard Disk Drive)                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Teknologi: Piringan magnetik berputar                        │   │
│  │  • Kecepatan: 5400/7200 RPM                                     │   │
│  │  • Kapasitas: 500GB - 20TB                                      │   │
│  │  • Kelebihan: Murah per GB, kapasitas besar                    │   │
│  │  • Kekurangan: Lambat, berisik, mudah rusak (moving parts)     │   │
│  │  • Use case: Penyimpanan arsip, backup                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SSD (Solid State Drive)                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Teknologi: Flash memory (NAND)                               │   │
│  │  • Interface: SATA, NVMe (PCIe)                                 │   │
│  │  • Kapasitas: 128GB - 8TB                                       │   │
│  │  • Kelebihan: Sangat cepat, tahan guncangan, hemat daya        │   │
│  │  • Kekurangan: Lebih mahal per GB                              │   │
│  │  • Use case: OS, aplikasi, gaming                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. NVMe SSD                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Koneksi langsung ke PCIe bus                                 │   │
│  │  • Kecepatan: 3500-7000 MB/s (vs SATA 550 MB/s)                │   │
│  │  • Form factor: M.2, U.2                                        │   │
│  │  • Use case: High-performance computing, editing               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Perbandingan HDD vs SSD

| Aspek | HDD | SSD (SATA) | SSD (NVMe) |
|-------|-----|------------|------------|
| **Speed (Read)** | ~150 MB/s | ~550 MB/s | ~7000 MB/s |
| **Latency** | ~10 ms | ~0.1 ms | ~0.02 ms |
| **Harga/GB** | $0.02 | $0.08 | $0.10 |
| **Durabilitas** | Rentan guncangan | Tahan guncangan | Tahan guncangan |
| **Boot Time** | ~40 detik | ~15 detik | ~10 detik |
| **Noise** | Ada suara | Silent | Silent |
| **Power** | Lebih boros | Hemat | Hemat |

---

## 5. Motherboard

### 5.1 Pengertian dan Fungsi

```
MOTHERBOARD - PAPAN INDUK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Motherboard adalah PCB (Printed Circuit Board) utama yang             │
│  menghubungkan semua komponen komputer.                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAYOUT MOTHERBOARD:                                                   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   ┌────────┐  ┌────────────────────────────────┐               │   │
│  │   │  VRM   │  │         CPU SOCKET             │               │   │
│  │   │        │  │         (LGA/AM4/AM5)          │               │   │
│  │   └────────┘  └────────────────────────────────┘               │   │
│  │                                                                  │   │
│  │   ┌────────────────────────────────────────────┐               │   │
│  │   │              RAM SLOTS (DIMM)              │               │   │
│  │   │              [ ][ ][ ][ ]                  │               │   │
│  │   └────────────────────────────────────────────┘               │   │
│  │                                                                  │   │
│  │   ┌────────┐  ┌────────────────────────────────┐               │   │
│  │   │CHIPSET │  │         PCIe SLOTS             │               │   │
│  │   │        │  │         [____________]   x16   │               │   │
│  │   └────────┘  │         [____]          x4    │               │   │
│  │               └────────────────────────────────┘               │   │
│  │                                                                  │   │
│  │   ┌──────────────────────────────────────────────────────────┐ │   │
│  │   │  M.2 SLOTS    SATA PORTS    USB HEADERS    AUDIO        │ │   │
│  │   │  [___]        [||||]        [|||]          [○○○]        │ │   │
│  │   └──────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │   ┌──────────────────────────────────────────────────────────┐ │   │
│  │   │  BACK I/O PANEL: USB, HDMI, DisplayPort, Ethernet, Audio │ │   │
│  │   └──────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Komponen Motherboard

| Komponen | Fungsi |
|----------|--------|
| **CPU Socket** | Tempat pemasangan CPU |
| **RAM Slots** | Slot untuk modul RAM |
| **PCIe Slots** | Expansion card (GPU, NIC, Capture Card) |
| **M.2 Slots** | SSD NVMe |
| **SATA Ports** | Koneksi HDD/SSD SATA |
| **Chipset** | Mengatur komunikasi antar komponen |
| **VRM** | Voltage Regulator Module untuk CPU |
| **BIOS/UEFI Chip** | Firmware sistem |
| **CMOS Battery** | Menyimpan pengaturan BIOS |

### 5.3 Form Factor Motherboard

| Form Factor | Ukuran | Slot Expansion | Use Case |
|-------------|--------|----------------|----------|
| **ATX** | 305 × 244 mm | 7 | Desktop full-size |
| **Micro-ATX** | 244 × 244 mm | 4 | Desktop compact |
| **Mini-ITX** | 170 × 170 mm | 1 | Small Form Factor |
| **E-ATX** | 305 × 330 mm | 7+ | Workstation, Server |

---

## 6. GPU (Graphics Processing Unit)

### 6.1 Pengertian GPU

```
GPU - GRAPHICS PROCESSING UNIT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GPU adalah prosesor khusus untuk rendering grafis dan                 │
│  parallel computing.                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PERBEDAAN CPU vs GPU:                                                 │
│                                                                         │
│  ┌─────────────────────────┐    ┌─────────────────────────┐            │
│  │          CPU            │    │          GPU            │            │
│  │                         │    │                         │            │
│  │  ┌───┐ ┌───┐           │    │  ┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐  │            │
│  │  │ C │ │ C │           │    │  │●││●││●││●││●││●││●│  │            │
│  │  │ O │ │ O │           │    │  └─┘└─┘└─┘└─┘└─┘└─┘└─┘  │            │
│  │  │ R │ │ R │           │    │  ┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐┌─┐  │            │
│  │  │ E │ │ E │           │    │  │●││●││●││●││●││●││●│  │            │
│  │  └───┘ └───┘           │    │  └─┘└─┘└─┘└─┘└─┘└─┘└─┘  │            │
│  │                         │    │  (Ribuan core kecil)   │            │
│  │  (Sedikit core besar)  │    │                         │            │
│  └─────────────────────────┘    └─────────────────────────┘            │
│                                                                         │
│  • CPU: 4-64 core, tugas kompleks berurutan                           │
│  • GPU: 1000+ core, tugas sederhana paralel                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Jenis GPU

| Jenis | Deskripsi | Contoh |
|-------|-----------|--------|
| **Integrated GPU** | Terintegrasi dalam CPU | Intel UHD, AMD Vega |
| **Dedicated GPU** | Kartu grafis terpisah | NVIDIA RTX, AMD RX |
| **Workstation GPU** | Untuk profesional | NVIDIA Quadro, AMD Pro |
| **Server GPU** | Untuk AI/ML, data center | NVIDIA A100, H100 |

### 6.3 Use Cases GPU

| Use Case | Contoh |
|----------|--------|
| **Gaming** | Rendering game 3D, VR |
| **Machine Learning** | Training neural networks |
| **Video Editing** | GPU-accelerated rendering |
| **3D Modeling** | CAD, Blender, Maya |
| **Cryptocurrency Mining** | Hash computation |
| **Scientific Computing** | Simulasi, modeling |

---

## 7. Input dan Output Devices

### 7.1 Input Devices

| Device | Fungsi | Contoh |
|--------|--------|--------|
| **Keyboard** | Input text dan perintah | Mechanical, Membrane |
| **Mouse** | Pointing device | Optical, Laser, Trackball |
| **Scanner** | Digitalisasi dokumen | Flatbed, Sheet-fed |
| **Microphone** | Input audio | USB mic, Condenser |
| **Webcam** | Input video | Logitech, Razer Kiyo |
| **Touchscreen** | Input sentuhan | Capacitive, Resistive |
| **Gamepad** | Input gaming | Xbox Controller, PS5 |

### 7.2 Output Devices

| Device | Fungsi | Spesifikasi Penting |
|--------|--------|---------------------|
| **Monitor** | Tampilan visual | Resolution, Refresh Rate, Panel |
| **Printer** | Cetak dokumen | DPI, PPM, Inkjet/Laser |
| **Speaker** | Output audio | Watts, Frequency Response |
| **Headphone** | Audio personal | Driver size, Impedance |
| **Projector** | Proyeksi gambar | Lumens, Resolution |

### 7.3 Spesifikasi Monitor

| Spesifikasi | Penjelasan | Rekomendasi |
|-------------|------------|-------------|
| **Resolution** | Jumlah piksel | 1920×1080 (FHD), 2560×1440 (QHD), 3840×2160 (4K) |
| **Refresh Rate** | Update per detik | 60Hz (standar), 144Hz+ (gaming) |
| **Panel Type** | Teknologi layar | IPS (warna), VA (kontras), TN (gaming) |
| **Response Time** | Kecepatan piksel | 1ms (gaming), 5ms (umum) |
| **Size** | Ukuran diagonal | 24" - 32" (desktop) |

---

## 8. Power Supply Unit (PSU)

```
PSU - POWER SUPPLY UNIT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PSU mengkonversi arus AC dari PLN menjadi arus DC untuk komputer.    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VOLTAGE OUTPUT:                                                       │
│                                                                         │
│  • +12V  →  CPU, GPU, drives (komponen utama)                         │
│  • +5V   →  USB, SATA, chipset                                        │
│  • +3.3V →  RAM, low-power components                                 │
│                                                                         │
│  RATING EFISIENSI (80 PLUS):                                          │
│                                                                         │
│  ┌────────────┬───────────────────────────────────┐                    │
│  │ Standard   │  80% efisiensi minimum            │                    │
│  │ Bronze     │  82-85% efisiensi                 │                    │
│  │ Silver     │  85-88% efisiensi                 │                    │
│  │ Gold       │  87-90% efisiensi                 │                    │
│  │ Platinum   │  89-92% efisiensi                 │                    │
│  │ Titanium   │  90-94% efisiensi (terbaik)      │                    │
│  └────────────┴───────────────────────────────────┘                    │
│                                                                         │
│  WATTAGE REKOMENDASI:                                                  │
│  • Office PC        : 300-450W                                        │
│  • Gaming PC        : 550-750W                                        │
│  • High-end Gaming  : 850-1000W+                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RINGKASAN KOMPONEN HARDWARE KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CPU                                                                │
│     • Otak komputer, mengeksekusi instruksi                           │
│     • Komponen: CU, ALU, Registers, Cache                             │
│     • Spek: Clock speed, Cores, Threads                               │
│                                                                         │
│  2. RAM                                                                │
│     • Memori utama, volatile, sangat cepat                            │
│     • Jenis: DDR4, DDR5                                               │
│     • Spek: Kapasitas, Speed, Latency                                 │
│                                                                         │
│  3. STORAGE                                                            │
│     • HDD: Murah, lambat, kapasitas besar                             │
│     • SSD: Cepat, tahan guncangan                                     │
│     • NVMe: Tercepat (7000 MB/s)                                      │
│                                                                         │
│  4. MOTHERBOARD                                                        │
│     • Menghubungkan semua komponen                                    │
│     • Form factor: ATX, Micro-ATX, Mini-ITX                          │
│                                                                         │
│  5. GPU                                                                │
│     • Pemrosesan grafis paralel                                       │
│     • Integrated vs Dedicated                                         │
│                                                                         │
│  6. I/O DEVICES                                                        │
│     • Input: Keyboard, Mouse, Scanner                                 │
│     • Output: Monitor, Printer, Speaker                               │
│                                                                         │
│  7. PSU                                                                │
│     • Mengkonversi AC ke DC                                           │
│     • Rating: 80+ Bronze/Gold/Platinum                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Identifikasi Komponen

```
SOAL:

1. Identifikasi perbedaan antara CPU Intel Core i7 dan AMD Ryzen 7 
   dari segi arsitektur, performa, dan harga.

2. Anda akan merakit PC untuk:
   a) Gaming high-end
   b) Office work
   c) Video editing
   
   Tentukan spesifikasi CPU, RAM, Storage, dan GPU untuk masing-masing!

3. Jelaskan mengapa SSD NVMe lebih cepat dari SSD SATA!
```

### Latihan 2: Praktik

```
SOAL:

1. Gunakan software seperti CPU-Z, GPU-Z, atau HWiNFO untuk 
   mengidentifikasi spesifikasi komputer yang Anda gunakan.
   Catat: CPU, RAM, Storage, GPU.

2. Cari tahu berapa watt PSU yang dibutuhkan jika PC memiliki:
   - CPU: Intel Core i7-13700K
   - GPU: NVIDIA RTX 4070
   
   Gunakan PSU calculator online.
```

---

## 11. Referensi

1. Stallings, William. *Computer Organization and Architecture*. Pearson.
2. Patterson & Hennessy. *Computer Organization and Design*. Morgan Kaufmann.
3. Intel ARK: https://ark.intel.com
4. AMD Processors: https://www.amd.com/en/products/processors

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Software dan Sistem Operasi**
- Jenis-jenis software
- Sistem operasi (Windows, Linux, macOS)
- Bagaimana software dan hardware bekerja sama
