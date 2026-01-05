# Tipe-Tipe Sistem Informasi
**Persona:** Dr. Ir. Dewi Kartika, M.M., M.T.
**Mata Kuliah:** Sistem Informasi
**Code:** 00009
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Fundamental
**Keywords:** TPS, MIS, DSS, EIS, ESS, ERP, tipe sistem informasi, level manajemen

---

## 1. Pendahuluan

```
TIPE-TIPE SISTEM INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KLASIFIKASI BERDASARKAN LEVEL ORGANISASI:                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    /\                                           │   │
│  │                   /  \     STRATEGIC LEVEL                      │   │
│  │                  / EIS\    (Top Management)                     │   │
│  │                 /──────\                                        │   │
│  │                /   DSS  \  MANAGEMENT LEVEL                     │   │
│  │               /──────────\ (Middle Management)                  │   │
│  │              /    MIS     \                                     │   │
│  │             /──────────────\                                    │   │
│  │            /      TPS       \  OPERATIONAL LEVEL                │   │
│  │           /──────────────────\ (Operational Staff)              │   │
│  │                                                                  │   │
│  │  TPS = Transaction Processing System                            │   │
│  │  MIS = Management Information System                            │   │
│  │  DSS = Decision Support System                                  │   │
│  │  EIS = Executive Information System                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami karakteristik setiap tipe SI                              │
│  • Mengetahui fungsi dan pengguna masing-masing tipe                  │
│  • Memahami keterkaitan antar tipe SI                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Transaction Processing System (TPS)

```
TPS - TRANSACTION PROCESSING SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Sistem yang memproses TRANSAKSI bisnis rutin sehari-hari             │
│  secara efisien dan akurat                                            │
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Volume transaksi TINGGI                                      │   │
│  │  • Proses terstruktur dan repetitif                            │   │
│  │  • Data REAL-TIME atau batch                                    │   │
│  │  • Akurasi sangat penting                                       │   │
│  │  • Reliabilitas kritis (tidak boleh gagal)                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH APLIKASI:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  Area            │  Contoh Sistem                     │    │   │
│  │  │  ────────────────┼────────────────────────────────────│    │   │
│  │  │  Sales/Marketing │  POS (Point of Sale), Order Entry  │    │   │
│  │  │  Manufacturing   │  Production control, Inventory     │    │   │
│  │  │  Finance         │  Payroll, Accounts payable/receive │    │   │
│  │  │  HRM             │  Attendance, Employee records      │    │   │
│  │  │  Banking         │  ATM, Teller transactions          │    │   │
│  │  │  Retail          │  Checkout, Stock management        │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MODE PEMROSESAN:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  BATCH PROCESSING:                                              │   │
│  │  ┌───────┐  ┌───────┐  ┌───────┐     ┌─────────────┐          │   │
│  │  │Trans 1│  │Trans 2│  │Trans 3│ ──► │  Process    │ ──► Output│   │
│  │  └───────┘  └───────┘  └───────┘     │  (periodic) │          │   │
│  │                                       └─────────────┘          │   │
│  │  Contoh: Payroll bulanan, billing                              │   │
│  │                                                                  │   │
│  │  REAL-TIME (OLTP):                                              │   │
│  │  ┌───────┐     ┌─────────────┐                                 │   │
│  │  │Trans 1│ ──► │  Process    │ ──► Output (immediately)       │   │
│  │  └───────┘     │  (instant)  │                                 │   │
│  │                └─────────────┘                                 │   │
│  │  Contoh: ATM, POS, booking online                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Management Information System (MIS)

```
MIS - MANAGEMENT INFORMATION SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Sistem yang menyediakan LAPORAN rutin untuk mendukung                │
│  pengambilan keputusan manajerial                                      │
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Mengolah data dari TPS                                       │   │
│  │  • Menghasilkan LAPORAN terstruktur                            │   │
│  │  • Fokus pada data INTERNAL                                     │   │
│  │  • Mendukung keputusan TERSTRUKTUR                             │   │
│  │  • Periodic reports (harian, mingguan, bulanan)                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ALUR DATA:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────┐      ┌───────────┐      ┌────────────────┐        │   │
│  │  │   TPS   │ ───► │  DATABASE │ ───► │      MIS       │        │   │
│  │  └─────────┘      └───────────┘      └───────┬────────┘        │   │
│  │                                               │                 │   │
│  │                                               ▼                 │   │
│  │                                        ┌──────────────┐        │   │
│  │                                        │   REPORTS    │        │   │
│  │                                        │ • Summary    │        │   │
│  │                                        │ • Exception  │        │   │
│  │                                        │ • On-demand  │        │   │
│  │                                        └──────────────┘        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS LAPORAN:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SCHEDULED REPORTS: Laporan berkala (harian, mingguan)      │   │
│  │     Contoh: Laporan penjualan mingguan                         │   │
│  │                                                                  │   │
│  │  2. EXCEPTION REPORTS: Laporan jika ada anomali                │   │
│  │     Contoh: Stok di bawah minimum                              │   │
│  │                                                                  │   │
│  │  3. ON-DEMAND REPORTS: Laporan sesuai permintaan               │   │
│  │     Contoh: Query custom dari manager                          │   │
│  │                                                                  │   │
│  │  4. DRILL-DOWN REPORTS: Detail dari summary                    │   │
│  │     Contoh: Klik total sales → lihat per region               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: Sales report, inventory report, HR dashboard                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Decision Support System (DSS)

```
DSS - DECISION SUPPORT SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Sistem yang membantu pengambilan keputusan untuk masalah              │
│  SEMI-TERSTRUKTUR dan TIDAK TERSTRUKTUR                                │
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • INTERAKTIF - user dapat berinteraksi                        │   │
│  │  • Mendukung keputusan, BUKAN menggantikan                     │   │
│  │  • Menggunakan MODEL analitis                                   │   │
│  │  • Dapat melakukan WHAT-IF analysis                            │   │
│  │  • Menggunakan data internal DAN eksternal                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN DSS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │          ┌─────────────────────────────┐                        │   │
│  │          │      USER INTERFACE         │                        │   │
│  │          │   (Dialog Management)       │                        │   │
│  │          └─────────────┬───────────────┘                        │   │
│  │                        │                                        │   │
│  │           ┌────────────┴────────────┐                           │   │
│  │           │                         │                           │   │
│  │  ┌────────┴────────┐      ┌────────┴────────┐                  │   │
│  │  │   DATA BASE     │      │   MODEL BASE    │                  │   │
│  │  │   MANAGEMENT    │      │   MANAGEMENT    │                  │   │
│  │  │   SYSTEM (DBMS) │      │   SYSTEM (MBMS) │                  │   │
│  │  └─────────────────┘      └─────────────────┘                  │   │
│  │         │                          │                            │   │
│  │  ┌──────┴──────┐           ┌──────┴──────┐                     │   │
│  │  │  DATABASE   │           │    MODELS   │                     │   │
│  │  │ - Internal  │           │ - Statistical│                    │   │
│  │  │ - External  │           │ - Financial  │                    │   │
│  │  │ - Historical│           │ - Optimization│                   │   │
│  │  └─────────────┘           └──────────────┘                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH WHAT-IF ANALYSIS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Jika kita naikkan harga 10%, apa dampaknya ke profit?"       │   │
│  │  "Jika buka cabang baru, berapa break-even point?"             │   │
│  │  "Jika supplier terlambat, opsi alternatif apa?"               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Executive Information System (EIS)

```
EIS - EXECUTIVE INFORMATION SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Sistem yang menyediakan informasi strategis untuk                     │
│  TOP MANAGEMENT dengan tampilan yang mudah dipahami                    │
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Dirancang untuk EKSEKUTIF (C-Level)                         │   │
│  │  • Tampilan VISUAL (dashboard, grafik)                         │   │
│  │  • DRILL-DOWN capability                                        │   │
│  │  • Data internal DAN eksternal                                  │   │
│  │  • Fokus pada KPI (Key Performance Indicators)                 │   │
│  │  • User-friendly (minimal training)                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH DASHBOARD EIS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ╔═══════════════════════════════════════════════════════════╗ │   │
│  │  ║  EXECUTIVE DASHBOARD              [Today: 19 Dec 2025]    ║ │   │
│  │  ╠═══════════════════════════════════════════════════════════╣ │   │
│  │  ║                                                            ║ │   │
│  │  ║  ┌───────────┐  ┌───────────┐  ┌───────────┐             ║ │   │
│  │  ║  │ REVENUE   │  │ PROFIT    │  │ MARKET    │             ║ │   │
│  │  ║  │ $2.5M     │  │ $500K     │  │ SHARE 25% │             ║ │   │
│  │  ║  │ ▲ +12%    │  │ ▲ +8%     │  │ ▲ +2%     │             ║ │   │
│  │  ║  └───────────┘  └───────────┘  └───────────┘             ║ │   │
│  │  ║                                                            ║ │   │
│  │  ║  ┌──────────────────────────────────────────────────┐    ║ │   │
│  │  ║  │  Sales Trend (Last 12 months)                    │    ║ │   │
│  │  ║  │      ▄▄                                          │    ║ │   │
│  │  ║  │    ▄▄██▄▄    ▄▄▄▄                                │    ║ │   │
│  │  ║  │  ▄▄██████▄▄▄▄████▄▄▄▄▄▄▄▄                       │    ║ │   │
│  │  ║  │  J F M A M J J A S O N D                        │    ║ │   │
│  │  ║  └──────────────────────────────────────────────────┘    ║ │   │
│  │  ║                                                            ║ │   │
│  │  ╚═══════════════════════════════════════════════════════════╝ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INFORMASI YANG DITAMPILKAN:                                            │
│  • KPI perusahaan (revenue, profit, market share)                     │
│  • Perbandingan dengan target                                         │
│  • Trend dan forecasting                                              │
│  • Competitive intelligence                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Sistem Informasi Lainnya

```
TIPE SI LAINNYA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OFFICE AUTOMATION SYSTEM (OAS):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Mendukung aktivitas kantor sehari-hari                       │   │
│  │  • Word processing, spreadsheet, email                         │   │
│  │  • Video conferencing, scheduling                              │   │
│  │  • Contoh: Microsoft Office 365, Google Workspace              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KNOWLEDGE MANAGEMENT SYSTEM (KMS):                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Mengelola pengetahuan organisasi                            │   │
│  │  • Knowledge capture, storage, sharing                         │   │
│  │  • Contoh: Wiki internal, knowledge base, Confluence           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXPERT SYSTEM (ES):                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Meniru keahlian pakar (expert)                              │   │
│  │  • Rule-based reasoning                                         │   │
│  │  • Contoh: Sistem diagnosa medis, loan approval system         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ENTERPRISE RESOURCE PLANNING (ERP):                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Mengintegrasikan SEMUA fungsi bisnis                        │   │
│  │  • Single database untuk seluruh organisasi                    │   │
│  │  • Contoh: SAP, Oracle ERP, Microsoft Dynamics                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CUSTOMER RELATIONSHIP MANAGEMENT (CRM):                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Mengelola hubungan dengan pelanggan                         │   │
│  │  • Sales, marketing, customer service                          │   │
│  │  • Contoh: Salesforce, HubSpot, Zoho CRM                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SUPPLY CHAIN MANAGEMENT (SCM):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Mengelola rantai pasokan                                    │   │
│  │  • Procurement, inventory, logistics                           │   │
│  │  • Contoh: SAP SCM, Oracle SCM Cloud                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Perbandingan Tipe SI

```
PERBANDINGAN ANTAR TIPE SI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek        │  TPS        │  MIS       │  DSS      │  EIS    │    │
│  │  ─────────────┼─────────────┼────────────┼───────────┼─────────│    │
│  │  Level        │  Operational│  Middle    │  Middle/  │  Top    │    │
│  │               │             │  Manager   │  Senior   │  Exec   │    │
│  │  ─────────────┼─────────────┼────────────┼───────────┼─────────│    │
│  │  Fokus        │  Efisiensi  │  Laporan   │  Keputusan│  Strategi│   │
│  │               │  operasional│  rutin     │  kompleks │         │    │
│  │  ─────────────┼─────────────┼────────────┼───────────┼─────────│    │
│  │  Keputusan    │  Terstruktur│ Terstruktur│  Semi/Un- │  Strategic│  │
│  │               │             │            │  structured│         │    │
│  │  ─────────────┼─────────────┼────────────┼───────────┼─────────│    │
│  │  Data         │  Transaksi  │  Summary   │  Internal+│  KPI +  │    │
│  │               │  real-time  │  dari TPS  │  External │  External│   │
│  │  ─────────────┼─────────────┼────────────┼───────────┼─────────│    │
│  │  Output       │  Detail     │  Report    │  Analisis │  Dashboard│  │
│  │               │  transactions│  berkala  │  What-if  │  visual │    │
│  │  ─────────────┼─────────────┼────────────┼───────────┼─────────│    │
│  │  Interaktif   │  Minimal    │  Minimal   │  Tinggi   │  Tinggi │    │
│  │  ─────────────┼─────────────┼────────────┼───────────┼─────────│    │
│  │  Contoh       │  ATM, POS   │  Sales     │  Financial│  CEO    │    │
│  │               │             │  Report    │  modeling │  Dashboard│  │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Integrasi Antar Sistem

```
INTEGRASI SISTEM INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALUR INTEGRASI:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    ┌───────────────────┐                        │   │
│  │                    │       EIS         │                        │   │
│  │                    │  Executive View   │                        │   │
│  │                    └─────────┬─────────┘                        │   │
│  │                              │                                  │   │
│  │                    ┌─────────┴─────────┐                        │   │
│  │                    │       DSS         │                        │   │
│  │                    │  Decision Support │                        │   │
│  │                    └─────────┬─────────┘                        │   │
│  │                              │                                  │   │
│  │                    ┌─────────┴─────────┐                        │   │
│  │                    │       MIS         │                        │   │
│  │                    │  Reports & Analysis│                       │   │
│  │                    └─────────┬─────────┘                        │   │
│  │                              │                                  │   │
│  │     ┌────────────────────────┼────────────────────────┐        │   │
│  │     │                        │                        │        │   │
│  │  ┌──┴───┐  ┌───────┐  ┌─────┴─────┐  ┌─────┐  ┌─────┴───┐   │   │
│  │  │ TPS  │  │  TPS  │  │    TPS    │  │ TPS │  │   TPS   │   │   │
│  │  │Sales │  │Finance│  │ Production│  │ HR  │  │ Procure │   │   │
│  │  └──────┘  └───────┘  └───────────┘  └─────┘  └─────────┘   │   │
│  │                                                                  │   │
│  │                        DATA WAREHOUSE                            │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │  Integrated data from all TPS for analysis and reporting│  │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ENTERPRISE SYSTEMS (Modern Integration):                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                    ERP SYSTEM                           │   │   │
│  │  │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐     │   │   │
│  │  │  │ FIN │ │ HR  │ │ MFG │ │SALES│ │ SCM │ │ CRM │     │   │   │
│  │  │  └─────┘ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘     │   │   │
│  │  │                     │                                   │   │   │
│  │  │              ┌──────┴──────┐                            │   │   │
│  │  │              │  DATABASE   │                            │   │   │
│  │  │              │  (Single)   │                            │   │   │
│  │  │              └─────────────┘                            │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TIPE SI BERDASARKAN LEVEL:                                             │
│                                                                         │
│  • TPS: Transaksi operasional (volume tinggi, akurat)                 │
│  • MIS: Laporan untuk middle management                               │
│  • DSS: Mendukung keputusan semi/tidak terstruktur                    │
│  • EIS: Dashboard strategis untuk eksekutif                           │
│                                                                         │
│  TIPE SI BERDASARKAN FUNGSI:                                            │
│                                                                         │
│  • OAS: Otomasi perkantoran                                           │
│  • KMS: Manajemen pengetahuan                                         │
│  • ES: Sistem pakar                                                   │
│                                                                         │
│  ENTERPRISE SYSTEMS:                                                    │
│                                                                         │
│  • ERP: Integrasi seluruh fungsi bisnis                              │
│  • CRM: Manajemen hubungan pelanggan                                  │
│  • SCM: Manajemen rantai pasokan                                      │
│                                                                         │
│  POIN PENTING:                                                          │
│  • Setiap tipe SI melayani kebutuhan berbeda                         │
│  • Semua sistem saling terintegrasi                                   │
│  • Data mengalir dari TPS → MIS → DSS → EIS                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Jelaskan perbedaan TPS dan MIS!

2. Apa yang dimaksud dengan DSS? Berikan 2 contoh penggunaan!

3. Mengapa EIS harus menggunakan tampilan visual (dashboard)?

4. Bandingkan keputusan terstruktur dan tidak terstruktur!

5. Jelaskan bagaimana ERP mengintegrasikan berbagai fungsi bisnis!
```

---

## 11. Referensi

1. Laudon, K.C. & Laudon, J.P. - Management Information Systems
2. O'Brien, J.A. - Introduction to Information Systems

---

## 12. Topik Selanjutnya

**Proses Bisnis dan Sistem Informasi**
- Definisi proses bisnis
- Business Process Management (BPM)
- SI untuk mendukung proses bisnis
