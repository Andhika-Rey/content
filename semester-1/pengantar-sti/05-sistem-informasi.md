# Konsep Sistem Informasi
**Persona:** Dr. Ir. Bambang Susanto, M.T.
**Mata Kuliah:** Pengantar Sistem dan Teknologi Informasi
**Kode:** 01119
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** sistem informasi, TPS, MIS, DSS, EIS, ERP, CRM, e-commerce, SDLC

---

## 1. Pendahuluan

```
SISTEM INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Sistem Informasi (SI) adalah kombinasi terorganisir dari manusia,     │
│  hardware, software, jaringan komunikasi, sumber data, serta          │
│  kebijakan dan prosedur yang menyimpan, mengambil, mengubah, dan      │
│  menyebarkan informasi dalam sebuah organisasi.                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPONEN SISTEM INFORMASI:                                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │   │
│  │  │ PEOPLE   │  │ HARDWARE │  │ SOFTWARE │  │   DATA   │        │   │
│  │  │          │  │          │  │          │  │          │        │   │
│  │  │ User,    │  │ Computer,│  │ OS, Apps,│  │ Raw data,│        │   │
│  │  │ IT Staff │  │ Network  │  │ Database │  │ Info     │        │   │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │   │
│  │        │              │              │              │            │   │
│  │        └──────────────┴──────────────┴──────────────┘            │   │
│  │                              │                                   │   │
│  │                    ┌─────────▼─────────┐                        │   │
│  │                    │    PROCEDURES     │                        │   │
│  │                    │ Policies, Rules,  │                        │   │
│  │                    │ Business Process  │                        │   │
│  │                    └───────────────────┘                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Komponen Sistem Informasi

### 2.1 Lima Komponen Utama

| Komponen | Deskripsi | Contoh |
|----------|-----------|--------|
| **People** | Pengguna dan pengelola SI | End user, IT administrator, Developer |
| **Hardware** | Perangkat fisik | Server, PC, Router, Printer |
| **Software** | Program yang menjalankan proses | OS, Database, ERP, CRM |
| **Data** | Fakta yang diolah menjadi informasi | Transaksi, Customer data, Inventory |
| **Procedures** | Aturan dan proses bisnis | SOP, Kebijakan IT, Workflow |

### 2.2 Aktivitas Sistem Informasi

```
AKTIVITAS SISTEM INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐                │
│  │   INPUT     │───►│  PROCESSING │───►│   OUTPUT    │                │
│  │             │    │             │    │             │                │
│  │ Data entry  │    │ Calculation │    │ Reports     │                │
│  │ Capture     │    │ Analysis    │    │ Graphs      │                │
│  │ Collection  │    │ Transform   │    │ Alerts      │                │
│  └─────────────┘    └─────────────┘    └─────────────┘                │
│         ▲                                    │                         │
│         │           ┌─────────────┐          │                         │
│         │           │   STORAGE   │          │                         │
│         │           │             │          │                         │
│         │           │  Database   │◄─────────┘                         │
│         │           │  Archive    │                                    │
│         │           └─────────────┘                                    │
│         │                  │                                           │
│         │           ┌──────▼──────┐                                    │
│         └───────────│   CONTROL   │                                    │
│                     │  (Feedback) │                                    │
│                     │  Security   │                                    │
│                     │  Quality    │                                    │
│                     └─────────────┘                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Jenis-Jenis Sistem Informasi

### 3.1 Berdasarkan Level Organisasi

```
PIRAMIDA SISTEM INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                          ┌─────────────┐                               │
│                          │     ESS     │  Executive Support System    │
│                          │  Strategic  │  Keputusan strategis jangka  │
│                          │   Level     │  panjang (CEO, BOD)          │
│                        ┌─┴─────────────┴─┐                             │
│                        │       DSS       │  Decision Support System   │
│                        │   Management    │  Analisis dan keputusan    │
│                        │     Level       │  semi-terstruktur          │
│                      ┌─┴─────────────────┴─┐                           │
│                      │        MIS          │  Management Info System  │
│                      │    Middle Mgmt      │  Laporan dan monitoring  │
│                      │       Level         │  untuk middle manager    │
│                    ┌─┴─────────────────────┴─┐                         │
│                    │          TPS            │  Transaction Process   │
│                    │    Operational Level    │  Transaksi harian      │
│                    │                         │  (Sales, Payroll)      │
│                    └─────────────────────────┘                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Detail Jenis SI

| Jenis SI | Level | Fungsi | Contoh |
|----------|-------|--------|--------|
| **TPS** | Operasional | Mencatat transaksi rutin | POS, Payroll, Inventory |
| **MIS** | Middle Mgmt | Laporan berkala | Sales report, Performance dashboard |
| **DSS** | Management | Analisis keputusan | What-if analysis, Forecasting |
| **ESS/EIS** | Executive | Ringkasan strategis | KPI dashboard, Trend analysis |
| **KMS** | All | Mengelola pengetahuan | Wiki, Knowledge base |
| **OAS** | All | Otomasi perkantoran | Email, Calendar, Docs |

---

## 4. Sistem Informasi Enterprise

### 4.1 ERP (Enterprise Resource Planning)

```
ERP - ENTERPRISE RESOURCE PLANNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ERP mengintegrasikan semua proses bisnis dalam satu sistem terpadu.  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                        DATABASE TERPUSAT                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│       │           │           │           │           │                │
│       ▼           ▼           ▼           ▼           ▼                │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐          │
│  │ Finance │ │   HR    │ │  Sales  │ │  Supply │ │  Manu-  │          │
│  │         │ │         │ │  & CRM  │ │  Chain  │ │facturing│          │
│  ├─────────┤ ├─────────┤ ├─────────┤ ├─────────┤ ├─────────┤          │
│  │ GL      │ │Payroll  │ │Order    │ │Inventory│ │Production│         │
│  │ AP/AR   │ │Recruit  │ │Customer │ │Purchase │ │Planning  │         │
│  │ Budget  │ │Training │ │Service  │ │Logistics│ │Quality   │         │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘          │
│                                                                         │
│  VENDOR ERP POPULER:                                                   │
│  • SAP ERP, SAP S/4HANA                                               │
│  • Oracle ERP Cloud                                                   │
│  • Microsoft Dynamics 365                                             │
│  • Odoo (Open Source)                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 CRM (Customer Relationship Management)

| Fungsi | Deskripsi | Contoh Fitur |
|--------|-----------|--------------|
| **Sales Automation** | Mengelola pipeline penjualan | Lead tracking, Opportunity mgmt |
| **Marketing Automation** | Otomasi kampanye marketing | Email campaign, Social media |
| **Customer Service** | Layanan pelanggan | Ticketing, Live chat |
| **Analytics** | Analisis pelanggan | Customer segmentation, CLV |

**Vendor CRM:** Salesforce, HubSpot, Zoho CRM, Microsoft Dynamics

### 4.3 SCM (Supply Chain Management)

| Komponen | Fungsi |
|----------|--------|
| **Procurement** | Pengadaan bahan baku |
| **Manufacturing** | Proses produksi |
| **Warehousing** | Penyimpanan barang |
| **Logistics** | Distribusi dan pengiriman |
| **Returns** | Penanganan retur |

---

## 5. E-Business dan E-Commerce

### 5.1 Model E-Commerce

```
MODEL E-COMMERCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. B2C (Business to Consumer)                                         │
│     ├── Bisnis menjual ke konsumen akhir                              │
│     └── Contoh: Tokopedia, Shopee, Amazon                             │
│                                                                         │
│  2. B2B (Business to Business)                                         │
│     ├── Transaksi antar perusahaan                                    │
│     └── Contoh: Alibaba, IndoTrading, Ralali                          │
│                                                                         │
│  3. C2C (Consumer to Consumer)                                         │
│     ├── Konsumen menjual ke konsumen lain                             │
│     └── Contoh: OLX, Kaskus FJB, Facebook Marketplace                 │
│                                                                         │
│  4. C2B (Consumer to Business)                                         │
│     ├── Konsumen menjual ke bisnis                                    │
│     └── Contoh: Shutterstock (foto), Fiverr (jasa)                    │
│                                                                         │
│  5. B2G (Business to Government)                                       │
│     ├── Bisnis menyediakan layanan untuk pemerintah                   │
│     └── Contoh: e-Procurement, LPSE                                   │
│                                                                         │
│  6. G2C (Government to Citizen)                                        │
│     ├── Layanan pemerintah untuk warga                                │
│     └── Contoh: BPJS Online, Pajak Online                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Komponen E-Commerce

| Komponen | Fungsi |
|----------|--------|
| **Storefront** | Website/App toko online |
| **Shopping Cart** | Keranjang belanja |
| **Payment Gateway** | Pemrosesan pembayaran (Midtrans, Xendit) |
| **Inventory System** | Manajemen stok |
| **Order Management** | Pengelolaan pesanan |
| **Shipping Integration** | Integrasi kurir (JNE, J&T) |

---

## 6. Pengembangan Sistem Informasi

### 6.1 SDLC (System Development Life Cycle)

```
SDLC - SYSTEM DEVELOPMENT LIFE CYCLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│             ┌─────────────────────────────────────────┐                │
│             │                                         │                │
│             ▼                                         │                │
│      ┌─────────────┐                                  │                │
│      │  PLANNING   │  Feasibility study, scope       │                │
│      └──────┬──────┘                                  │                │
│             │                                         │                │
│             ▼                                         │                │
│      ┌─────────────┐                                  │                │
│      │  ANALYSIS   │  Requirements gathering          │                │
│      └──────┬──────┘                                  │                │
│             │                                         │                │
│             ▼                                         │                │
│      ┌─────────────┐                                  │                │
│      │   DESIGN    │  System architecture, UI/UX      │                │
│      └──────┬──────┘                                  │                │
│             │                                         │                │
│             ▼                                         │                │
│      ┌─────────────┐                                  │                │
│      │IMPLEMENTATION│ Coding, configuration           │                │
│      └──────┬──────┘                                  │                │
│             │                                         │                │
│             ▼                                         │                │
│      ┌─────────────┐                                  │                │
│      │   TESTING   │  Unit, Integration, UAT          │                │
│      └──────┬──────┘                                  │                │
│             │                                         │                │
│             ▼                                         │                │
│      ┌─────────────┐                                  │                │
│      │ DEPLOYMENT  │  Go-live, training              │                │
│      └──────┬──────┘                                  │                │
│             │                                         │                │
│             ▼                                         │                │
│      ┌─────────────┐                                  │                │
│      │ MAINTENANCE │  Bug fix, updates, enhancement  │                │
│      └──────┬──────┘                                  │                │
│             │                                         │                │
│             └─────────────────────────────────────────┘                │
│                           (Cycle continues)                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Metodologi Pengembangan

| Metodologi | Karakteristik | Best For |
|------------|---------------|----------|
| **Waterfall** | Sequential, step-by-step | Requirements jelas, fixed |
| **Agile** | Iterasi cepat, fleksibel | Requirements berubah, startup |
| **Scrum** | Sprint 2-4 minggu, daily standup | Tim kecil-menengah |
| **Kanban** | Continuous flow, visual board | Maintenance, support |
| **DevOps** | Integration dev & ops, CI/CD | Continuous deployment |

---

## 7. SI dalam Berbagai Sektor

### 7.1 Contoh Penerapan SI

| Sektor | Sistem | Fungsi |
|--------|--------|--------|
| **Perbankan** | Core Banking, Internet Banking | Transaksi, layanan nasabah |
| **Pendidikan** | SIAKAD, E-Learning | Akademik, pembelajaran online |
| **Kesehatan** | SIMRS, Rekam Medis Elektronik | Manajemen rumah sakit |
| **Retail** | POS, Inventory Management | Penjualan, stok |
| **Manufaktur** | MES, ERP | Produksi, supply chain |
| **Pemerintah** | e-Government, SIPP | Layanan publik |
| **Transportasi** | Booking system, GPS tracking | Reservasi, logistik |

---

## 8. Tren Sistem Informasi

### 8.1 Tren Teknologi SI

```
TREN SISTEM INFORMASI MODERN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CLOUD COMPUTING                                                    │
│     ├── SaaS, PaaS, IaaS                                              │
│     └── AWS, Azure, Google Cloud                                      │
│                                                                         │
│  2. BIG DATA & ANALYTICS                                               │
│     ├── Analisis data volume besar                                    │
│     └── Business Intelligence, Data Lake                              │
│                                                                         │
│  3. ARTIFICIAL INTELLIGENCE                                            │
│     ├── Machine Learning, NLP                                         │
│     └── Chatbots, Recommendation, Automation                          │
│                                                                         │
│  4. INTERNET OF THINGS (IoT)                                           │
│     ├── Sensor dan perangkat terhubung                                │
│     └── Smart factory, Smart city                                     │
│                                                                         │
│  5. MOBILE & API ECONOMY                                               │
│     ├── Mobile-first application                                      │
│     └── API integration, microservices                                │
│                                                                         │
│  6. CYBERSECURITY                                                      │
│     ├── Zero Trust, AI-based security                                 │
│     └── Compliance (GDPR, PDP)                                        │
│                                                                         │
│  7. LOW-CODE / NO-CODE                                                 │
│     ├── Pengembangan aplikasi tanpa coding                            │
│     └── Mendigo, AppSheet, Bubble                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RINGKASAN KONSEP SISTEM INFORMASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DEFINISI                                                           │
│     • Kombinasi people, hardware, software, data, procedures          │
│     • Mengolah data menjadi informasi untuk organisasi                │
│                                                                         │
│  2. AKTIVITAS SI                                                       │
│     • Input → Processing → Output → Storage → Control                 │
│                                                                         │
│  3. JENIS SI                                                           │
│     • TPS (Operasional), MIS (Middle), DSS/ESS (Executive)           │
│                                                                         │
│  4. SI ENTERPRISE                                                      │
│     • ERP: Integrasi seluruh proses bisnis                           │
│     • CRM: Hubungan pelanggan                                        │
│     • SCM: Rantai pasokan                                            │
│                                                                         │
│  5. E-COMMERCE                                                         │
│     • B2C, B2B, C2C, C2B, B2G, G2C                                   │
│                                                                         │
│  6. SDLC                                                               │
│     • Planning → Analysis → Design → Implementation →                 │
│       Testing → Deployment → Maintenance                              │
│                                                                         │
│  7. TREN                                                               │
│     • Cloud, Big Data, AI, IoT, Mobile, Cybersecurity                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Teori

```
SOAL:

1. Jelaskan perbedaan antara TPS, MIS, DSS, dan ESS!
   Berikan contoh masing-masing dalam konteks perusahaan retail.

2. Apa keuntungan menggunakan ERP dibanding sistem terpisah
   untuk setiap departemen?

3. Identifikasi model e-commerce yang digunakan oleh 5 platform
   berikut: Tokopedia, Gojek, Fiverr, Alibaba, LPSE.
```

### Latihan 2: Analisis Kasus

```
SOAL:

1. Sebuah toko buku offline ingin go digital. Identifikasi
   sistem informasi apa saja yang dibutuhkan untuk:
   - Penjualan online
   - Manajemen stok
   - Hubungan pelanggan
   - Keuangan

2. Bandingkan kelebihan dan kekurangan metodologi Waterfall
   vs Agile untuk pengembangan sistem e-commerce startup.

3. Pilih satu sektor industri dan identifikasi 3 sistem informasi
   yang biasa digunakan beserta fungsinya.
```

---

## 11. Referensi

1. Laudon, Kenneth C. *Management Information Systems*. Pearson.
2. O'Brien, James. *Introduction to Information Systems*. McGraw-Hill.
3. Turban, Efraim. *Information Technology for Management*. Wiley.
4. Sommerville, Ian. *Software Engineering*. Pearson.

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Pengantar Database**
- Konsep dasar database
- Model data (relational)
- SQL dasar
