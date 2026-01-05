# Software Development Life Cycle
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Rekayasa Perangkat Lunak I
**Code:** 01101
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Fundamental
**Keywords:** SDLC, waterfall, iterative, incremental, spiral, V-model, software process

---

## 1. Pendahuluan

```
SOFTWARE DEVELOPMENT LIFE CYCLE (SDLC)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SDLC?                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Rangkaian TAHAPAN SISTEMATIS yang dilalui dalam              │   │
│  │   pengembangan perangkat lunak, dari konsep awal sampai        │   │
│  │   produk jadi dan pemeliharaan"                                 │   │
│  │                                                                  │   │
│  │   ┌──────────┐                                                  │   │
│  │   │ Planning │                                                  │   │
│  │   └────┬─────┘                                                  │   │
│  │        ▼                                                        │   │
│  │   ┌──────────┐    ┌──────────┐    ┌──────────┐                 │   │
│  │   │ Analysis │───▶│  Design  │───▶│   Code   │                 │   │
│  │   └──────────┘    └──────────┘    └────┬─────┘                 │   │
│  │                                        ▼                        │   │
│  │   ┌──────────┐    ┌──────────┐    ┌──────────┐                 │   │
│  │   │  Maint   │◀───│  Deploy  │◀───│   Test   │                 │   │
│  │   └──────────┘    └──────────┘    └──────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA SDLC PENTING?                                                  │
│  • Memberikan STRUKTUR dan KERANGKA kerja yang jelas                  │
│  • Membantu PERENCANAAN dan estimasi proyek                           │
│  • Meningkatkan KOMUNIKASI antar tim                                  │
│  • Memastikan KUALITAS produk                                         │
│  • Memudahkan DOKUMENTASI dan pelacakan                               │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami fase-fase dalam SDLC                                      │
│  • Mengenal berbagai model/metodologi SDLC                            │
│  • Mampu memilih model yang sesuai untuk proyek                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Fase-fase SDLC

```
FASE-FASE SDLC

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FASE UTAMA:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PLANNING (Perencanaan)                                      │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Mendefinisikan tujuan dan ruang lingkup proyek         ││   │
│  │  │  • Studi kelayakan (feasibility study)                    ││   │
│  │  │  • Estimasi biaya dan waktu                               ││   │
│  │  │  • Alokasi resources                                       ││   │
│  │  │  • Risk assessment                                         ││   │
│  │  │                                                            ││   │
│  │  │  Output: Project Plan, Feasibility Report                 ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  2. ANALYSIS (Analisis)                                         │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Mengumpulkan kebutuhan dari stakeholder                ││   │
│  │  │  • Menganalisis kebutuhan fungsional & non-fungsional    ││   │
│  │  │  • Mendokumentasikan requirements                         ││   │
│  │  │  • Validasi kebutuhan dengan user                        ││   │
│  │  │                                                            ││   │
│  │  │  Output: Software Requirements Specification (SRS)        ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  3. DESIGN (Perancangan)                                        │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Merancang arsitektur sistem                            ││   │
│  │  │  • Database design                                         ││   │
│  │  │  • User interface design                                  ││   │
│  │  │  • Component design                                        ││   │
│  │  │                                                            ││   │
│  │  │  Output: Software Design Document (SDD)                   ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```
FASE-FASE SDLC (lanjutan)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FASE UTAMA (lanjutan):                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  4. IMPLEMENTATION/CODING (Pengkodean)                          │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Menulis kode program berdasarkan design                ││   │
│  │  │  • Unit testing oleh developer                            ││   │
│  │  │  • Code review                                             ││   │
│  │  │  • Dokumentasi kode                                        ││   │
│  │  │                                                            ││   │
│  │  │  Output: Source Code, Unit Test Results                   ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  5. TESTING (Pengujian)                                         │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Integration testing                                     ││   │
│  │  │  • System testing                                          ││   │
│  │  │  • User acceptance testing (UAT)                          ││   │
│  │  │  • Performance & security testing                         ││   │
│  │  │                                                            ││   │
│  │  │  Output: Test Reports, Bug Reports                        ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  6. DEPLOYMENT (Implementasi)                                   │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Instalasi software di lingkungan produksi              ││   │
│  │  │  • Data migration                                          ││   │
│  │  │  • User training                                           ││   │
│  │  │  • Go-live dan monitoring                                 ││   │
│  │  │                                                            ││   │
│  │  │  Output: Deployed System, User Manuals                    ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  7. MAINTENANCE (Pemeliharaan)                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Corrective: perbaikan bug                              ││   │
│  │  │  • Adaptive: adaptasi terhadap perubahan environment     ││   │
│  │  │  • Perfective: peningkatan fitur                         ││   │
│  │  │  • Preventive: pencegahan masalah di masa depan          ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Model Waterfall

```
WATERFALL MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DESKRIPSI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Model linear sequential yang mengikuti aliran seperti air    │   │
│  │  terjun - setiap fase HARUS SELESAI sebelum fase berikutnya   │   │
│  │                                                                  │   │
│  │  Diperkenalkan oleh Winston Royce (1970)                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIAGRAM:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────┐                                           │   │
│  │  │   Requirements  │                                           │   │
│  │  └────────┬────────┘                                           │   │
│  │           │                                                     │   │
│  │           ▼                                                     │   │
│  │      ┌─────────────────┐                                       │   │
│  │      │     Design      │                                       │   │
│  │      └────────┬────────┘                                       │   │
│  │               │                                                 │   │
│  │               ▼                                                 │   │
│  │          ┌─────────────────┐                                   │   │
│  │          │  Implementation │                                   │   │
│  │          └────────┬────────┘                                   │   │
│  │                   │                                             │   │
│  │                   ▼                                             │   │
│  │              ┌─────────────────┐                               │   │
│  │              │    Testing      │                               │   │
│  │              └────────┬────────┘                               │   │
│  │                       │                                         │   │
│  │                       ▼                                         │   │
│  │                  ┌─────────────────┐                           │   │
│  │                  │   Deployment    │                           │   │
│  │                  └────────┬────────┘                           │   │
│  │                           │                                     │   │
│  │                           ▼                                     │   │
│  │                      ┌─────────────────┐                       │   │
│  │                      │   Maintenance   │                       │   │
│  │                      └─────────────────┘                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN:                          KEKURANGAN:                        │
│  ✓ Sederhana dan mudah dipahami     ✗ Tidak fleksibel                  │
│  ✓ Dokumentasi lengkap              ✗ Sulit mengakomodasi perubahan    │
│  ✓ Mudah dikelola (milestone jelas) ✗ Customer melihat hasil di akhir │
│  ✓ Cocok untuk proyek stabil        ✗ Risiko tinggi jika ada kesalahan│
│                                                                         │
│  KAPAN DIGUNAKAN:                                                       │
│  • Requirements sudah sangat jelas dan stabil                         │
│  • Proyek kecil dengan timeline pendek                                │
│  • Teknologi sudah dikenal dengan baik                                │
│  • Tidak ada ambiguitas dalam kebutuhan                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. V-Model

```
V-MODEL (Verification & Validation Model)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DESKRIPSI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Ekstensi dari Waterfall yang menekankan hubungan antara       │   │
│  │  setiap fase pengembangan dengan fase pengujian yang sesuai    │   │
│  │                                                                  │   │
│  │  V = Verification (sisi kiri) + Validation (sisi kanan)        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIAGRAM:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Requirements ─────────────────────────────► Acceptance Testing│   │
│  │       │                                              ▲          │   │
│  │       ▼                                              │          │   │
│  │  System Design ───────────────────────────► System Testing     │   │
│  │       │                                              ▲          │   │
│  │       ▼                                              │          │   │
│  │  Architecture ─────────────────────────► Integration Testing  │   │
│  │       │                                              ▲          │   │
│  │       ▼                                              │          │   │
│  │  Module Design ────────────────────────────► Unit Testing      │   │
│  │       │                                              ▲          │   │
│  │       ▼                                              │          │   │
│  │       └──────────────► CODING ──────────────────────┘          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LEVEL TESTING:                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Development Phase     │  Testing Phase                       │    │
│  │────────────────────────┼──────────────────────────────────────│    │
│  │  Requirements Analysis │  Acceptance Testing                  │    │
│  │  System Design         │  System Testing                      │    │
│  │  Architecture Design   │  Integration Testing                 │    │
│  │  Module Design         │  Unit Testing                        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  KELEBIHAN:                          KEKURANGAN:                        │
│  ✓ Testing direncanakan sejak awal  ✗ Tetap rigid seperti Waterfall   │
│  ✓ Setiap fase memiliki test level  ✗ Tidak ada early prototype       │
│  ✓ Kualitas lebih terjamin          ✗ Sulit mengakomodasi perubahan   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Iterative Model

```
ITERATIVE MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DESKRIPSI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Pengembangan dilakukan dalam beberapa SIKLUS (iterasi)        │   │
│  │  Setiap iterasi menghasilkan versi software yang lebih baik   │   │
│  │                                                                  │   │
│  │  ITERASI = Plan → Design → Build → Test → Evaluate → Repeat   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIAGRAM:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           ┌────────────────────────────────────┐               │   │
│  │           │                                    │               │   │
│  │           ▼                                    │               │   │
│  │      ┌─────────┐                               │               │   │
│  │      │Iteration│──► Version 1 ──► Version 2 ──► ... ──► Final  │   │
│  │      │   1     │                               │               │   │
│  │      └────┬────┘                               │               │   │
│  │           │                                    │               │   │
│  │           └──────► Feedback ───────────────────┘               │   │
│  │                                                                  │   │
│  │   Iteration 1        Iteration 2        Iteration n            │   │
│  │  ┌──────────┐       ┌──────────┐       ┌──────────┐           │   │
│  │  │ Plan     │       │ Plan     │       │ Plan     │           │   │
│  │  │ Design   │  ───► │ Design   │  ───► │ Design   │           │   │
│  │  │ Build    │       │ Build    │       │ Build    │           │   │
│  │  │ Test     │       │ Test     │       │ Test     │           │   │
│  │  └──────────┘       └──────────┘       └──────────┘           │   │
│  │     v1.0              v2.0               v3.0 (Final)         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN:                          KEKURANGAN:                        │
│  ✓ Feedback lebih cepat             ✗ Membutuhkan manajemen lebih     │
│  ✓ Risiko lebih terkontrol          ✗ Scope bisa melebar (scope creep)│
│  ✓ Fleksibel terhadap perubahan     ✗ Butuh lebih banyak resources    │
│  ✓ Working software lebih awal      ✗ Sulit estimasi total effort     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Incremental Model

```
INCREMENTAL MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DESKRIPSI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Software dibangun dan dikirim dalam PORSI-PORSI (increments)  │   │
│  │  Setiap increment menambahkan fungsionalitas baru              │   │
│  │                                                                  │   │
│  │  Seperti membangun rumah: fondasi → lantai 1 → lantai 2 → ...  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIAGRAM:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Full         ┌─────────────────────────────────────────────┐  │   │
│  │  System       │ Increment 1 + Increment 2 + Increment 3 + ...│  │   │
│  │               └─────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │                                                                  │   │
│  │   Increment 1:    Increment 2:    Increment 3:    Increment 4: │   │
│  │   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   │   │
│  │   │ Core     │ + │ Feature  │ + │ Feature  │ + │ Feature  │   │   │
│  │   │Functions │   │    A     │   │    B     │   │    C     │   │   │
│  │   └──────────┘   └──────────┘   └──────────┘   └──────────┘   │   │
│  │       ▼              ▼              ▼              ▼          │   │
│  │   RELEASE 1      RELEASE 2      RELEASE 3      RELEASE 4      │   │
│  │   (Partial)      (More)         (More)         (Complete)     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  E-Commerce System:                                             │   │
│  │                                                                  │   │
│  │  Increment 1: User Registration + Login                        │   │
│  │  Increment 2: Product Catalog + Search                         │   │
│  │  Increment 3: Shopping Cart                                    │   │
│  │  Increment 4: Payment Processing                               │   │
│  │  Increment 5: Order Management + Tracking                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ITERATIVE vs INCREMENTAL:                                              │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Iterative              │  Incremental                        │    │
│  │─────────────────────────┼──────────────────────────────────────│    │
│  │  Memperbaiki keseluruhan│  Menambah bagian baru               │    │
│  │  Refine, enhance        │  Extend, add features               │    │
│  │  Same scope, better     │  More scope, more features          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Spiral Model

```
SPIRAL MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DESKRIPSI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Model risk-driven yang dikembangkan oleh Barry Boehm (1986)   │   │
│  │  Menggabungkan iterative dengan ANALISIS RISIKO pada setiap    │   │
│  │  putaran spiral                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIAGRAM SPIRAL:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │            Determine          Evaluate                          │   │
│  │           Objectives         Alternatives                       │   │
│  │               │    QUADRANT 1  │  QUADRANT 2                    │   │
│  │               │   (Planning)   │  (Risk Analysis)              │   │
│  │               │                │                                │   │
│  │  ─────────────┼────────────────┼───────────────                │   │
│  │               │                │                                │   │
│  │               │   QUADRANT 4  │  QUADRANT 3                    │   │
│  │               │   (Customer)  │  (Development)                 │   │
│  │               │                │                                │   │
│  │            Plan Next         Develop &                          │   │
│  │             Phase            Verify                             │   │
│  │                                                                  │   │
│  │         Putaran semakin besar → biaya semakin tinggi           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4 KUADRAN:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Q1. PLANNING                                                   │   │
│  │      Tentukan objektif, alternatif, dan constraints            │   │
│  │                                                                  │   │
│  │  Q2. RISK ANALYSIS                                              │   │
│  │      Identifikasi dan analisis risiko, buat prototype          │   │
│  │                                                                  │   │
│  │  Q3. DEVELOPMENT                                                │   │
│  │      Kembangkan dan verifikasi produk                          │   │
│  │                                                                  │   │
│  │  Q4. EVALUATION                                                 │   │
│  │      Evaluasi hasil, rencanakan iterasi berikutnya            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN:                          KEKURANGAN:                        │
│  ✓ Risk management terintegrasi    ✗ Kompleks, butuh expertise        │
│  ✓ Cocok untuk proyek besar        ✗ Mahal untuk proyek kecil         │
│  ✓ Fleksibel dan iteratif          ✗ Sulit menentukan kapan selesai   │
│  ✓ Customer terlibat aktif         ✗ Butuh evaluator risiko yang ahli │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Prototyping Model

```
PROTOTYPING MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DESKRIPSI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Membuat PROTOTYPE (model awal) untuk membantu user            │   │
│  │  memahami dan memperjelas kebutuhan sistem                     │   │
│  │                                                                  │   │
│  │  "Build to throw away" atau "Evolutionary prototyping"         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIAGRAM:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────┐                                              │   │
│  │  │Requirements  │                                              │   │
│  │  │  Gathering   │                                              │   │
│  │  └──────┬───────┘                                              │   │
│  │         │                                                       │   │
│  │         ▼                                                       │   │
│  │  ┌──────────────┐    ┌──────────────┐                          │   │
│  │  │    Quick     │───▶│   Customer   │                          │   │
│  │  │   Design     │    │   Feedback   │                          │   │
│  │  └──────────────┘    └──────┬───────┘                          │   │
│  │         ▲                   │                                   │   │
│  │         │                   ▼                                   │   │
│  │  ┌──────┴───────┐    ┌──────────────┐                          │   │
│  │  │   Refine     │◀───│   Build      │                          │   │
│  │  │  Prototype   │    │  Prototype   │                          │   │
│  │  └──────────────┘    └──────────────┘                          │   │
│  │         │                                                       │   │
│  │         ▼ (when approved)                                      │   │
│  │  ┌──────────────┐                                              │   │
│  │  │  Engineer    │                                              │   │
│  │  │   Product    │                                              │   │
│  │  └──────────────┘                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS PROTOTYPE:                                                       │
│  • Throwaway: dibuang setelah requirements jelas                      │
│  • Evolutionary: dikembangkan menjadi produk final                    │
│                                                                         │
│  KELEBIHAN:                          KEKURANGAN:                        │
│  ✓ User melihat hasil awal          ✗ User mungkin expect prototype   │
│  ✓ Requirements lebih jelas           sebagai produk final            │
│  ✓ Mengurangi risiko                ✗ Bisa berlarut-larut (creeping)  │
│  ✓ Customer involvement tinggi      ✗ Dokumentasi sering diabaikan    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. RAD (Rapid Application Development)

```
RAD MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DESKRIPSI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dikembangkan oleh James Martin (1991)                         │   │
│  │  Menekankan pengembangan CEPAT dengan menggunakan:             │   │
│  │  • Component-based development                                 │   │
│  │  • Reusable components                                         │   │
│  │  • Parallel development teams                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FASE RAD:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BUSINESS MODELING                                           │   │
│  │     Memodelkan aliran informasi bisnis                         │   │
│  │                                                                  │   │
│  │  2. DATA MODELING                                               │   │
│  │     Mendefinisikan objek data dan relasi                       │   │
│  │                                                                  │   │
│  │  3. PROCESS MODELING                                            │   │
│  │     Mendefinisikan transformasi data                           │   │
│  │                                                                  │   │
│  │  4. APPLICATION GENERATION                                      │   │
│  │     Menggunakan tools dan komponen reusable                    │   │
│  │                                                                  │   │
│  │  5. TESTING & TURNOVER                                          │   │
│  │     Testing cepat dan deployment                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PARALLEL DEVELOPMENT:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Business    Team 1 ──────► Component A ─────┐                 │   │
│  │  Modeling    Team 2 ──────► Component B ─────┼───► Integration │   │
│  │    │         Team 3 ──────► Component C ─────┘                 │   │
│  │    ▼                                                            │   │
│  │  60-90 days timeline (typical)                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KAPAN DIGUNAKAN:                                                       │
│  • Proyek dengan timeline ketat (60-90 hari)                          │
│  • Requirements sudah dipahami dengan baik                            │
│  • Ada komponen reusable yang tersedia                                │
│  • Resources developer yang cukup                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Perbandingan Model SDLC

```
PERBANDINGAN MODEL SDLC

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TABEL PERBANDINGAN:                                                    │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Model      │ Requirements│ Flexibility │ Risk   │ Timeline   │    │
│  │─────────────┼─────────────┼─────────────┼────────┼────────────│    │
│  │ Waterfall   │ Clear, fixed│ Low         │ High   │ Long       │    │
│  │ V-Model     │ Clear, fixed│ Low         │ Medium │ Long       │    │
│  │ Iterative   │ Evolving    │ High        │ Medium │ Medium     │    │
│  │ Incremental │ Evolving    │ High        │ Low    │ Medium     │    │
│  │ Spiral      │ Evolving    │ High        │ Low    │ Long       │    │
│  │ Prototype   │ Unclear     │ Very High   │ Low    │ Short      │    │
│  │ RAD         │ Moderate    │ High        │ Medium │ Short      │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  PANDUAN PEMILIHAN:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  WATERFALL:                                                     │   │
│  │  • Requirements jelas dan stabil                               │   │
│  │  • Proyek kecil-menengah                                       │   │
│  │  • Teknologi sudah mature                                      │   │
│  │                                                                  │   │
│  │  V-MODEL:                                                        │   │
│  │  • Kualitas dan testing sangat penting                        │   │
│  │  • Sistem critical (medis, safety)                            │   │
│  │                                                                  │   │
│  │  ITERATIVE/INCREMENTAL:                                         │   │
│  │  • Requirements berubah-ubah                                   │   │
│  │  • Perlu feedback cepat dari user                             │   │
│  │  • Proyek menengah-besar                                       │   │
│  │                                                                  │   │
│  │  SPIRAL:                                                         │   │
│  │  • Proyek besar dan kompleks                                   │   │
│  │  • Risiko tinggi                                               │   │
│  │  • Budget dan resources memadai                                │   │
│  │                                                                  │   │
│  │  PROTOTYPING:                                                    │   │
│  │  • Requirements tidak jelas                                    │   │
│  │  • User perlu melihat sistem untuk memberikan feedback        │   │
│  │                                                                  │   │
│  │  RAD:                                                            │   │
│  │  • Deadline ketat                                              │   │
│  │  • Resources developer banyak                                  │   │
│  │  • Ada existing components                                     │   │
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
│  SDLC:                                                                  │
│  • Rangkaian tahapan sistematis dalam pengembangan software           │
│  • Fase: Planning → Analysis → Design → Code → Test → Deploy → Maint │
│                                                                         │
│  MODEL SEQUENTIAL:                                                      │
│  • Waterfall: linear, rigid, dokumentasi lengkap                      │
│  • V-Model: waterfall + testing terintegrasi                         │
│                                                                         │
│  MODEL ITERATIVE/INCREMENTAL:                                           │
│  • Iterative: memperbaiki dalam siklus                               │
│  • Incremental: menambah fitur bertahap                              │
│  • Spiral: risk-driven, 4 kuadran                                    │
│                                                                         │
│  MODEL RAPID:                                                           │
│  • Prototyping: buat model awal untuk klarifikasi                    │
│  • RAD: pengembangan cepat dengan komponen reusable                  │
│                                                                         │
│  PEMILIHAN MODEL:                                                       │
│  • Tergantung pada: requirements clarity, timeline, risk, size       │
│  • Tidak ada "one size fits all" - pilih sesuai kondisi proyek       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan 7 fase utama dalam SDLC beserta output masing-masing!

2. Apa perbedaan antara model Waterfall dan V-Model?

3. Jelaskan perbedaan antara Iterative dan Incremental model!

4. Kapan sebaiknya menggunakan Spiral Model? Berikan contoh proyek!

5. Sebuah startup ingin membuat aplikasi mobile. Requirements masih
   belum jelas dan investor ingin melihat demo dalam 1 bulan.
   Model SDLC apa yang paling cocok? Jelaskan alasannya!

6. Gambarkan diagram V-Model dan jelaskan hubungan antara
   fase development dengan fase testing!

7. Apa kelebihan dan kekurangan Prototyping Model?
```

---

## 13. Referensi

1. Pressman, R.S. - Software Engineering: A Practitioner's Approach
2. Sommerville, I. - Software Engineering
3. Boehm, B. - A Spiral Model of Software Development and Enhancement
4. Royce, W. - Managing the Development of Large Software Systems

---

## 14. Topik Selanjutnya

**Requirements Engineering**
- Jenis-jenis requirements
- Teknik elicitation
- Dokumentasi requirements (SRS)
