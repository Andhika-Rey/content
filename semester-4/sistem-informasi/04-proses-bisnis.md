# Proses Bisnis dan Sistem Informasi
**Persona:** Dr. Ir. Dewi Kartika, M.M., M.T.
**Mata Kuliah:** Sistem Informasi
**Code:** 00009
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** proses bisnis, BPM, business process, workflow, value chain, reengineering

---

## 1. Pendahuluan

```
PROSES BISNIS DAN SISTEM INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HUBUNGAN SI DAN PROSES BISNIS:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sistem Informasi BUKAN hanya tentang teknologi!               │   │
│  │                                                                  │   │
│  │  SI harus MENDUKUNG dan MENGOPTIMALKAN proses bisnis          │   │
│  │  untuk mencapai tujuan organisasi                              │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                                                          │   │   │
│  │  │     BUSINESS      ←──────────────→      IT              │   │   │
│  │  │     STRATEGY             ↓            STRATEGY          │   │   │
│  │  │         │         ALIGNMENT           │                 │   │   │
│  │  │         ▼                             ▼                 │   │   │
│  │  │     BUSINESS           →→→           IT                 │   │   │
│  │  │     PROCESSES     SUPPORTED BY    SYSTEMS               │   │   │
│  │  │                                                          │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep proses bisnis                                      │
│  • Mengenal Business Process Management (BPM)                         │
│  • Memahami peran SI dalam mendukung proses bisnis                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Definisi Proses Bisnis

```
DEFINISI PROSES BISNIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROSES BISNIS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Serangkaian AKTIVITAS yang saling terkait dan terkoordinasi  │   │
│  │   untuk mencapai TUJUAN BISNIS tertentu"                        │   │
│  │                                                                  │   │
│  │   - Davenport                                                   │   │
│  │                                                                  │   │
│  │  Karakteristik:                                                 │   │
│  │  • Memiliki INPUT dan OUTPUT yang jelas                        │   │
│  │  • Terdiri dari aktivitas/langkah yang terstruktur             │   │
│  │  • Melibatkan sumber daya (manusia, teknologi, data)           │   │
│  │  • Memiliki pelanggan (internal atau eksternal)                │   │
│  │  • Dapat diukur performanya                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH SEDERHANA - PROSES PEMESANAN:                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌────────┐   ┌────────┐   ┌────────┐   ┌────────┐   ┌────────┐│   │
│  │  │Customer│ → │ Order  │ → │ Check  │ → │ Process│ → │ Ship   ││   │
│  │  │ Order  │   │Received│   │ Stock  │   │ Payment│   │ Product││   │
│  │  └────────┘   └────────┘   └────────┘   └────────┘   └────────┘│   │
│  │                                                                  │   │
│  │  INPUT: Customer order                                          │   │
│  │  OUTPUT: Delivered product                                      │   │
│  │  GOAL: Customer satisfaction                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Kategori Proses Bisnis

```
KATEGORI PROSES BISNIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CORE PROCESSES (Proses Inti):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Langsung menghasilkan VALUE bagi pelanggan                  │   │
│  │  • Merupakan alasan utama keberadaan perusahaan                │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  MANUFAKTUR: Produksi, Quality Control                 │    │   │
│  │  │  RETAIL: Pembelian, Penjualan, Delivery                │    │   │
│  │  │  BANK: Pemberian kredit, Penerimaan tabungan           │    │   │
│  │  │  RUMAH SAKIT: Diagnosa, Pengobatan pasien              │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SUPPORT PROCESSES (Proses Pendukung):                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Mendukung proses inti agar berjalan lancar                  │   │
│  │  • Tidak langsung menghasilkan value bagi pelanggan            │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  • Human Resources (rekrutmen, training, payroll)      │    │   │
│  │  │  • Finance/Accounting (budgeting, reporting)           │    │   │
│  │  │  • IT Support (maintenance, helpdesk)                   │    │   │
│  │  │  • Procurement (pembelian supplies)                     │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. MANAGEMENT PROCESSES (Proses Manajemen):                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Mengatur dan mengarahkan proses lainnya                     │   │
│  │  • Strategic planning, performance monitoring                  │   │
│  │                                                                  │   │
│  │  Contoh: Strategic planning, Budgeting, Corporate governance  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Porter's Value Chain

```
VALUE CHAIN - MICHAEL PORTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  VALUE CHAIN menggambarkan aktivitas yang menambah nilai               │
│  dari input hingga output (produk/jasa kepada pelanggan)               │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ╔═══════════════════════════════════════════════════════════╗ │   │
│  │  ║                SUPPORT ACTIVITIES                          ║ │   │
│  │  ╠═══════════════════════════════════════════════════════════╣ │   │
│  │  ║  FIRM INFRASTRUCTURE (Management, Finance, Legal)          ║ │   │
│  │  ╠═══════════════════════════════════════════════════════════╣ │   │
│  │  ║  HUMAN RESOURCE MANAGEMENT (Recruiting, Training)          ║ │   │
│  │  ╠═══════════════════════════════════════════════════════════╣ │   │
│  │  ║  TECHNOLOGY DEVELOPMENT (R&D, IT)                          ║ │   │
│  │  ╠═══════════════════════════════════════════════════════════╣ │   │
│  │  ║  PROCUREMENT (Purchasing)                                   ║ │   │
│  │  ╚═══════════════════════════════════════════════════════════╝ │   │
│  │                                                                  │   │
│  │  ┌─────────┬─────────┬─────────┬─────────┬─────────┐  ┌─────┐ │   │
│  │  │Inbound  │         │Outbound │Marketing│ Service │→ │     │ │   │
│  │  │Logistics│Operations│Logistics│ & Sales │         │  │  M  │ │   │
│  │  │         │         │         │         │         │  │  A  │ │   │
│  │  │ Receive │ Create  │ Deliver │ Sell to │ After-  │  │  R  │ │   │
│  │  │ & Store │ Product │ Product │Customer │ Sales   │  │  G  │ │   │
│  │  │Materials│         │         │         │ Support │  │  I  │ │   │
│  │  └─────────┴─────────┴─────────┴─────────┴─────────┘  │  N  │ │   │
│  │                                                        │     │ │   │
│  │           PRIMARY ACTIVITIES                           └─────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PRIMARY ACTIVITIES:                                                    │
│  1. Inbound Logistics: Menerima dan menyimpan bahan baku              │
│  2. Operations: Mengubah input menjadi produk/jasa                    │
│  3. Outbound Logistics: Distribusi ke pelanggan                       │
│  4. Marketing & Sales: Promosi dan penjualan                          │
│  5. Service: Layanan after-sales                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Business Process Management (BPM)

```
BUSINESS PROCESS MANAGEMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI BPM:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Pendekatan sistematis untuk menganalisis, mendesain,          │   │
│  │   mengeksekusi, mendokumentasikan, mengukur, memonitor,         │   │
│  │   dan mengontrol proses bisnis"                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BPM LIFECYCLE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           ┌──────────────────────────────────┐                  │   │
│  │           │                                  │                  │   │
│  │           ▼                                  │                  │   │
│  │      ┌─────────┐                             │                  │   │
│  │      │ DESIGN  │  Design/Redesign process   │                  │   │
│  │      └────┬────┘                             │                  │   │
│  │           │                                  │                  │   │
│  │           ▼                                  │                  │   │
│  │      ┌─────────┐                             │                  │   │
│  │      │  MODEL  │  Create process model      │                  │   │
│  │      └────┬────┘                             │                  │   │
│  │           │                                  │                  │   │
│  │           ▼                                  │                  │   │
│  │      ┌─────────┐                             │                  │   │
│  │      │ EXECUTE │  Implement & run process   │   CONTINUOUS    │   │
│  │      └────┬────┘                             │   IMPROVEMENT   │   │
│  │           │                                  │                  │   │
│  │           ▼                                  │                  │   │
│  │      ┌─────────┐                             │                  │   │
│  │      │ MONITOR │  Track performance (KPI)   │                  │   │
│  │      └────┬────┘                             │                  │   │
│  │           │                                  │                  │   │
│  │           ▼                                  │                  │   │
│  │      ┌─────────┐                             │                  │   │
│  │      │OPTIMIZE │  Identify improvements     │                  │   │
│  │      └────┬────┘                             │                  │   │
│  │           │                                  │                  │   │
│  │           └──────────────────────────────────┘                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. SI Mendukung Proses Bisnis

```
PERAN SI DALAM PROSES BISNIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SI DAPAT MEMBANTU PROSES BISNIS DENGAN:                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. AUTOMATE - Otomatisasi                                      │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │  Menggantikan pekerjaan manual dengan sistem       │     │   │
│  │     │  Contoh: ATM menggantikan teller untuk transaksi   │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  │  2. INFORMATE - Memberikan Informasi                            │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │  Menyediakan data untuk keputusan yang lebih baik  │     │   │
│  │     │  Contoh: Dashboard sales real-time untuk manager   │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  │  3. COMMUNICATE - Memfasilitasi Komunikasi                      │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │  Menghubungkan orang, departemen, organisasi       │     │   │
│  │     │  Contoh: Email, video conference, collaboration    │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  │  4. TRANSFORM - Transformasi Proses                             │   │
│  │     ┌────────────────────────────────────────────────────┐     │   │
│  │     │  Mengubah cara bisnis beroperasi secara fundamental│     │   │
│  │     │  Contoh: E-commerce mengubah retail tradisional    │     │   │
│  │     └────────────────────────────────────────────────────┘     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH SI UNTUK SETIAP AREA BISNIS:                                    │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Area           │  Sistem                                     │    │
│  │  ───────────────┼─────────────────────────────────────────────│    │
│  │  Sales          │  CRM, POS, E-commerce                       │    │
│  │  Manufacturing  │  MRP, MES, Quality Management              │    │
│  │  Finance        │  Accounting, Payroll, Budgeting            │    │
│  │  HR             │  HRIS, Recruitment, Training               │    │
│  │  Supply Chain   │  SCM, Inventory, Logistics                 │    │
│  │  Marketing      │  Marketing Automation, Analytics           │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Business Process Reengineering (BPR)

```
BUSINESS PROCESS REENGINEERING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Pemikiran ulang secara FUNDAMENTAL dan perancangan ulang     │   │
│  │   secara RADIKAL terhadap proses bisnis untuk mencapai         │   │
│  │   perbaikan DRAMATIS dalam ukuran kinerja kritis seperti       │   │
│  │   biaya, kualitas, layanan, dan kecepatan"                     │   │
│  │                                                                  │   │
│  │   - Hammer & Champy                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KATA KUNCI BPR:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • FUNDAMENTAL: Pertanyakan semua asumsi yang ada              │   │
│  │  • RADIKAL: Desain ulang dari awal, bukan perbaikan kecil     │   │
│  │  • DRAMATIS: Target perbaikan besar (10x, bukan 10%)          │   │
│  │  • PROCESS: Fokus pada proses, bukan fungsi/departemen        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BPR vs CONTINUOUS IMPROVEMENT:                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek              │  BPR            │  Continuous Improv.   │    │
│  │  ───────────────────┼─────────────────┼───────────────────────│    │
│  │  Scope              │  Radikal        │  Incremental          │    │
│  │  Starting point     │  Clean slate    │  Existing process     │    │
│  │  Change             │  Revolutionary  │  Evolutionary         │    │
│  │  Risk               │  High           │  Low                  │    │
│  │  Target improvement │  10x (dramatic) │  10-20% (steady)      │    │
│  │  Timeframe          │  Long           │  Ongoing              │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  PERAN IT DALAM BPR:                                                    │
│  IT adalah ENABLER utama untuk BPR (bukan tujuan!)                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Process Mapping dan Workflow

```
PROCESS MAPPING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NOTASI UMUM:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ◯ ──── Start/End (Terminator)                                 │   │
│  │                                                                  │   │
│  │  ┌───┐                                                          │   │
│  │  │   │── Activity/Process                                       │   │
│  │  └───┘                                                          │   │
│  │                                                                  │   │
│  │  ◇ ──── Decision (Yes/No)                                      │   │
│  │                                                                  │   │
│  │  ▭ ──── Document                                                │   │
│  │                                                                  │   │
│  │  → ──── Flow direction                                          │   │
│  │                                                                  │   │
│  │  ⬡ ──── Data/Database                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH FLOWCHART - PROSES APPROVAL CUTI:                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         ◯ Start                                                 │   │
│  │           │                                                     │   │
│  │           ▼                                                     │   │
│  │      ┌─────────┐                                               │   │
│  │      │ Karyawan│                                               │   │
│  │      │ Ajukan  │                                               │   │
│  │      │  Cuti   │                                               │   │
│  │      └────┬────┘                                               │   │
│  │           │                                                     │   │
│  │           ▼                                                     │   │
│  │      ┌─────────┐                                               │   │
│  │      │ Atasan  │                                               │   │
│  │      │ Review  │                                               │   │
│  │      └────┬────┘                                               │   │
│  │           │                                                     │   │
│  │           ▼                                                     │   │
│  │        ◇───────────────┐                                       │   │
│  │       ╱ Approved? ╲    │ No                                    │   │
│  │      ◇─────────────◇   │                                       │   │
│  │           │ Yes        ▼                                       │   │
│  │           │      ┌─────────┐                                   │   │
│  │           │      │ Notify  │                                   │   │
│  │           │      │ Reject  │                                   │   │
│  │           │      └────┬────┘                                   │   │
│  │           ▼           │                                        │   │
│  │      ┌─────────┐      │                                        │   │
│  │      │ Update  │      │                                        │   │
│  │      │  HRIS   │      │                                        │   │
│  │      └────┬────┘      │                                        │   │
│  │           │           │                                        │   │
│  │           ▼           ▼                                        │   │
│  │         ◯ End ◯◯◯◯◯◯◯◯                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WORKFLOW AUTOMATION:                                                   │
│  SI dapat mengotomatisasi workflow seperti contoh di atas             │
│  dengan routing otomatis, notifications, dan tracking                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Key Performance Indicators (KPI)

```
MENGUKUR PERFORMA PROSES BISNIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KPI (Key Performance Indicators):                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Metrik yang digunakan untuk mengukur keberhasilan              │   │
│  │  proses bisnis dalam mencapai tujuan                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KATEGORI KPI PROSES:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. EFFICIENCY (Efisiensi)                                      │   │
│  │     • Cycle time: Waktu menyelesaikan proses                   │   │
│  │     • Throughput: Jumlah output per waktu                      │   │
│  │     • Resource utilization: Penggunaan sumber daya             │   │
│  │                                                                  │   │
│  │  2. QUALITY (Kualitas)                                          │   │
│  │     • Defect rate: Tingkat kesalahan                           │   │
│  │     • First-pass yield: Benar di percobaan pertama            │   │
│  │     • Customer satisfaction: Kepuasan pelanggan                │   │
│  │                                                                  │   │
│  │  3. COST (Biaya)                                                │   │
│  │     • Cost per transaction                                      │   │
│  │     • Cost per unit produced                                   │   │
│  │     • Overhead costs                                            │   │
│  │                                                                  │   │
│  │  4. FLEXIBILITY (Fleksibilitas)                                 │   │
│  │     • Time to adapt                                             │   │
│  │     • Product variety                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH KPI PER AREA:                                                   │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Area         │  KPI                                          │    │
│  │  ─────────────┼───────────────────────────────────────────────│    │
│  │  Sales        │  Conversion rate, Revenue per sale           │    │
│  │  Production   │  Defect rate, Cycle time, OEE                │    │
│  │  HR           │  Time to hire, Employee turnover             │    │
│  │  Customer Svc │  Response time, Resolution rate, CSAT        │    │
│  │  Finance      │  Days sales outstanding, Invoice accuracy    │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROSES BISNIS:                                                         │
│  • Serangkaian aktivitas untuk mencapai tujuan bisnis                 │
│  • Memiliki input, aktivitas, output, pelanggan                       │
│                                                                         │
│  KATEGORI:                                                              │
│  • Core: Langsung menghasilkan value                                  │
│  • Support: Mendukung proses inti                                     │
│  • Management: Mengatur proses lainnya                                │
│                                                                         │
│  VALUE CHAIN (Porter):                                                  │
│  • Primary activities: Inbound → Operations → Outbound →              │
│    Marketing → Service                                                 │
│  • Support activities: Infrastructure, HR, Tech, Procurement          │
│                                                                         │
│  BPM LIFECYCLE:                                                         │
│  • Design → Model → Execute → Monitor → Optimize                      │
│                                                                         │
│  PERAN SI:                                                              │
│  • Automate, Informate, Communicate, Transform                       │
│                                                                         │
│  BPR:                                                                   │
│  • Perubahan radikal untuk perbaikan dramatis                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan apa yang dimaksud dengan proses bisnis!

2. Gambarkan Value Chain untuk perusahaan retail!

3. Apa perbedaan core process dan support process? Berikan contoh!

4. Jelaskan 4 cara SI mendukung proses bisnis!

5. Buat flowchart sederhana untuk proses pembelian online!
```

---

## 12. Referensi

1. Porter, M.E. - Competitive Advantage
2. Hammer, M. & Champy, J. - Reengineering the Corporation

---

## 13. Topik Selanjutnya

**Analisis Kebutuhan Sistem**
- Requirements gathering
- Stakeholder analysis
- Functional vs non-functional requirements
