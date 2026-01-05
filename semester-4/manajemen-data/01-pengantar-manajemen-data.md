# Pengantar Manajemen Data
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Manajemen Data
**Code:** 01102
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Fundamental
**Keywords:** data management, master data, metadata, data governance, data quality, data lifecycle

---

## 1. Pendahuluan

```
PENGANTAR MANAJEMEN DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA?                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Fakta mentah yang merepresentasikan objek atau kejadian      │   │
│  │   yang dapat diproses untuk menghasilkan INFORMASI"             │   │
│  │                                                                  │   │
│  │  HIERARKI INFORMASI:                                            │   │
│  │                                                                  │   │
│  │            ┌─────────────────┐                                  │   │
│  │            │    WISDOM       │  ← Kemampuan menggunakan        │   │
│  │            │  (Kebijaksanaan)│    knowledge dengan bijak       │   │
│  │            └────────┬────────┘                                  │   │
│  │                     │                                           │   │
│  │            ┌────────▼────────┐                                  │   │
│  │            │   KNOWLEDGE     │  ← Pemahaman mendalam           │   │
│  │            │  (Pengetahuan)  │    dari informasi               │   │
│  │            └────────┬────────┘                                  │   │
│  │                     │                                           │   │
│  │            ┌────────▼────────┐                                  │   │
│  │            │  INFORMATION    │  ← Data yang sudah diproses    │   │
│  │            │   (Informasi)   │    dan bermakna                 │   │
│  │            └────────┬────────┘                                  │   │
│  │                     │                                           │   │
│  │            ┌────────▼────────┐                                  │   │
│  │            │      DATA       │  ← Fakta mentah                 │   │
│  │            │  (Raw Facts)    │                                  │   │
│  │            └─────────────────┘                                  │   │
│  │                                                                  │   │
│  │  CONTOH:                                                        │   │
│  │  • Data     : 25, "Jakarta", "2025-12-20"                      │   │
│  │  • Information: Suhu di Jakarta hari ini 25°C                 │   │
│  │  • Knowledge: Suhu 25°C nyaman untuk aktivitas outdoor        │   │
│  │  • Wisdom   : Waktu tepat untuk event outdoor                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep dasar manajemen data                               │
│  • Mengenal jenis-jenis data dan karakteristiknya                     │
│  • Memahami pentingnya data dalam organisasi modern                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Manajemen Data

```
APA ITU MANAJEMEN DATA?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Manajemen Data adalah proses PERENCANAAN, PENGENDALIAN,      │   │
│  │   dan DELIVERY data untuk memenuhi kebutuhan data              │   │
│  │   organisasi sepanjang DATA LIFECYCLE"                         │   │
│  │                                                                  │   │
│  │  Mencakup:                                                      │   │
│  │  • Pengumpulan data                                            │   │
│  │  • Penyimpanan data                                            │   │
│  │  • Pengolahan data                                             │   │
│  │  • Distribusi data                                             │   │
│  │  • Penghapusan/Arsip data                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA MANAJEMEN DATA PENTING?                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DATA = ASET STRATEGIS                                       │   │
│  │     ┌───────────────────────────────────────────────────────┐  │   │
│  │     │  "Data is the new oil"                                │  │   │
│  │     │   - Clive Humby (2006)                                │  │   │
│  │     │                                                        │  │   │
│  │     │  Perusahaan terbesar dunia: data-driven               │  │   │
│  │     │  Google, Amazon, Facebook, Netflix, Alibaba           │  │   │
│  │     └───────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  2. EXPLOSION OF DATA                                           │   │
│  │     • 2020: 40 Zettabytes data di dunia                       │   │
│  │     • 2025: 175 Zettabytes (proyeksi)                         │   │
│  │     • 90% data dunia dibuat dalam 2 tahun terakhir           │   │
│  │                                                                  │   │
│  │  3. REGULATORY COMPLIANCE                                       │   │
│  │     • GDPR (Eropa)                                             │   │
│  │     • HIPAA (Healthcare US)                                    │   │
│  │     • PDP (Indonesia)                                          │   │
│  │                                                                  │   │
│  │  4. COMPETITIVE ADVANTAGE                                       │   │
│  │     • Data-driven decisions                                    │   │
│  │     • Personalization                                          │   │
│  │     • Operational efficiency                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DAMPAK DATA MANAGEMENT YANG BURUK:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✗ Keputusan salah berdasarkan data tidak akurat              │   │
│  │  ✗ Kehilangan pelanggan akibat data privacy breach            │   │
│  │  ✗ Denda regulasi (GDPR: €20M atau 4% revenue)                │   │
│  │  ✗ Inefficiency: tim menghabiskan waktu mencari data         │   │
│  │  ✗ Duplikasi data = waste storage & inconsistency            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Jenis-Jenis Data

```
JENIS-JENIS DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BERDASARKAN STRUKTUR:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. STRUCTURED DATA                                             │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Data terorganisir dalam format tetap (rows/columns) │ │   │
│  │     │ • Mudah dicari dan dianalisis                         │ │   │
│  │     │ • Contoh: Database relasional, spreadsheet            │ │   │
│  │     │                                                        │ │   │
│  │     │  ┌─────────┬──────────┬───────────┐                   │ │   │
│  │     │  │ ID      │ Name     │ Price     │                   │ │   │
│  │     │  ├─────────┼──────────┼───────────┤                   │ │   │
│  │     │  │ 001     │ Laptop   │ 15000000  │                   │ │   │
│  │     │  │ 002     │ Mouse    │ 250000    │                   │ │   │
│  │     │  └─────────┴──────────┴───────────┘                   │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. SEMI-STRUCTURED DATA                                        │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Tidak fully tabular tapi punya beberapa struktur   │ │   │
│  │     │ • Self-describing (schema embedded)                   │ │   │
│  │     │ • Contoh: JSON, XML, CSV, Email                       │ │   │
│  │     │                                                        │ │   │
│  │     │  {                                                     │ │   │
│  │     │    "id": 1,                                           │ │   │
│  │     │    "name": "John",                                    │ │   │
│  │     │    "hobbies": ["coding", "gaming"]                   │ │   │
│  │     │  }                                                     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. UNSTRUCTURED DATA                                           │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Tidak punya format/struktur yang jelas             │ │   │
│  │     │ • Sulit dianalisis dengan tools tradisional          │ │   │
│  │     │ • ~80% data enterprise adalah unstructured!          │ │   │
│  │     │ • Contoh: Video, Audio, Image, Text, Social Media    │ │   │
│  │     │                                                        │ │   │
│  │     │  📄 Documents   🎵 Audio                               │ │   │
│  │     │  📷 Images      🎬 Video                               │ │   │
│  │     │  📧 Emails      💬 Social Media                        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BERDASARKAN SUMBER:                                                    │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Jenis           │ Deskripsi           │ Contoh              │    │
│  │──────────────────┼─────────────────────┼─────────────────────│    │
│  │  Internal Data   │ Dari dalam org      │ Sales, HR, Finance  │    │
│  │  External Data   │ Dari luar org       │ Market data, API    │    │
│  │  1st Party       │ Collected directly  │ Customer data       │    │
│  │  2nd Party       │ Partner shared      │ Affiliate data      │    │
│  │  3rd Party       │ Purchased           │ Data vendors        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Data Lifecycle

```
DATA LIFECYCLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TAHAPAN DATA LIFECYCLE:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    ┌─────────────┐                               │   │
│  │                    │   CREATE    │  1. Data dibuat/collected    │   │
│  │                    └──────┬──────┘                               │   │
│  │                           │                                      │   │
│  │                    ┌──────▼──────┐                               │   │
│  │                    │    STORE    │  2. Data disimpan            │   │
│  │                    └──────┬──────┘                               │   │
│  │                           │                                      │   │
│  │                    ┌──────▼──────┐                               │   │
│  │                    │     USE     │  3. Data digunakan           │   │
│  │                    └──────┬──────┘                               │   │
│  │                           │                                      │   │
│  │                    ┌──────▼──────┐                               │   │
│  │                    │    SHARE    │  4. Data dibagikan           │   │
│  │                    └──────┬──────┘                               │   │
│  │                           │                                      │   │
│  │                    ┌──────▼──────┐                               │   │
│  │                    │  ARCHIVE    │  5. Data diarsipkan          │   │
│  │                    └──────┬──────┘                               │   │
│  │                           │                                      │   │
│  │                    ┌──────▼──────┐                               │   │
│  │                    │   DESTROY   │  6. Data dihapus             │   │
│  │                    └─────────────┘                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DETAIL SETIAP TAHAP:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CREATE / COLLECT                                            │   │
│  │     • Data entry manual                                        │   │
│  │     • Automated capture (sensors, logs)                       │   │
│  │     • Import dari external sources                            │   │
│  │     • Data acquisition dari third-party                       │   │
│  │                                                                  │   │
│  │  2. STORE                                                       │   │
│  │     • Database (SQL/NoSQL)                                     │   │
│  │     • Data Warehouse                                           │   │
│  │     • Data Lake                                                │   │
│  │     • Cloud Storage                                            │   │
│  │                                                                  │   │
│  │  3. USE                                                         │   │
│  │     • Operational processing (OLTP)                           │   │
│  │     • Analytics & Reporting (OLAP)                            │   │
│  │     • Machine Learning                                         │   │
│  │     • Business Intelligence                                    │   │
│  │                                                                  │   │
│  │  4. SHARE                                                       │   │
│  │     • Internal sharing antar departemen                       │   │
│  │     • External sharing dengan partners                        │   │
│  │     • API untuk integrasi                                     │   │
│  │     • Reports & dashboards                                     │   │
│  │                                                                  │   │
│  │  5. ARCHIVE                                                     │   │
│  │     • Move ke cold storage (cheaper)                          │   │
│  │     • Compress untuk space efficiency                         │   │
│  │     • Retain untuk compliance                                 │   │
│  │                                                                  │   │
│  │  6. DESTROY                                                     │   │
│  │     • Secure deletion                                          │   │
│  │     • Sesuai retention policy                                 │   │
│  │     • Compliance dengan regulasi                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Konsep Penting dalam Manajemen Data

```
KONSEP PENTING DALAM MANAJEMEN DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MASTER DATA                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Data NON-TRANSAKSIONAL yang merepresentasikan entitas       │   │
│  │   bisnis utama yang digunakan bersama di seluruh organisasi"  │   │
│  │                                                                  │   │
│  │  Contoh Master Data:                                           │   │
│  │  • Customer: Nama, Alamat, Contact                            │   │
│  │  • Product: SKU, Name, Category, Price                        │   │
│  │  • Employee: ID, Name, Department                             │   │
│  │  • Vendor: Name, Address, Terms                               │   │
│  │  • Location: Store, Warehouse                                 │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │        MASTER DATA vs TRANSACTIONAL DATA               │    │   │
│  │  ├────────────────────┬───────────────────────────────────┤    │   │
│  │  │   Master Data      │   Transactional Data             │    │   │
│  │  │────────────────────┼───────────────────────────────────│    │   │
│  │  │   Customer         │   Orders                         │    │   │
│  │  │   Product          │   Invoice                        │    │   │
│  │  │   Employee         │   Payments                       │    │   │
│  │  │   Vendor           │   Shipments                      │    │   │
│  │  │   (Statis)         │   (Dinamis)                      │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. METADATA                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Data tentang data - deskripsi, properti, karakteristik"     │   │
│  │                                                                  │   │
│  │  Jenis Metadata:                                                │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │                                                         │    │   │
│  │  │  TECHNICAL          BUSINESS         OPERATIONAL        │    │   │
│  │  │  ─────────────      ─────────────    ─────────────      │    │   │
│  │  │  • Column names     • Definitions    • Create date      │    │   │
│  │  │  • Data types       • Business       • Modified by      │    │   │
│  │  │  • Constraints        rules          • Access logs      │    │   │
│  │  │  • Relationships    • Owner          • Job schedules    │    │   │
│  │  │                                                         │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Contoh Metadata foto:                                          │   │
│  │  • Technical: Format (JPEG), Size (5MB), Resolution (4K)       │   │
│  │  • Descriptive: Title, Tags, Description                      │   │
│  │  • Administrative: Created date, Author, License              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. REFERENCE DATA                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Data yang digunakan untuk mengkategorikan atau              │   │
│  │   mengklasifikasikan data lain"                                │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • Kode Negara: ID, US, JP                                     │   │
│  │  • Kode Status: Active, Inactive, Pending                     │   │
│  │  • Kategori Produk: Electronics, Fashion, Food                │   │
│  │  • Currency Code: IDR, USD, EUR                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. DAMA DMBOK Framework

```
DAMA DMBOK FRAMEWORK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DAMA DMBOK?                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DAMA = Data Management Association                             │   │
│  │  DMBOK = Data Management Body of Knowledge                      │   │
│  │                                                                  │   │
│  │  "Framework standar industri untuk praktik manajemen data"     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DAMA DATA MANAGEMENT FRAMEWORK (WHEEL):                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                    ┌─────────────────┐                          │   │
│  │           ┌────────┤  Data Quality   ├────────┐                 │   │
│  │           │        └─────────────────┘        │                 │   │
│  │  ┌────────┴───┐                        ┌──────┴───────┐         │   │
│  │  │   Data     │                        │   Metadata   │         │   │
│  │  │ Modeling & │                        │  Management  │         │   │
│  │  │  Design    │      ┌─────────┐       │              │         │   │
│  │  └────────┬───┘      │  DATA   │       └──────┬───────┘         │   │
│  │           │          │GOVERNANCE│             │                 │   │
│  │  ┌────────┴───┐      │ (Center) │      ┌──────┴───────┐         │   │
│  │  │  Data      │      └─────────┘       │    Data      │         │   │
│  │  │ Storage &  │                        │ Security     │         │   │
│  │  │ Operations │                        │              │         │   │
│  │  └────────┬───┘                        └──────┬───────┘         │   │
│  │           │        ┌─────────────────┐        │                 │   │
│  │           └────────┤  Reference &    ├────────┘                 │   │
│  │                    │  Master Data    │                          │   │
│  │                    └─────────────────┘                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  11 KNOWLEDGE AREAS:                                                    │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  No │ Area                       │ Fokus                      │    │
│  │─────┼────────────────────────────┼────────────────────────────│    │
│  │  1  │ Data Governance            │ Planning, oversight        │    │
│  │  2  │ Data Architecture          │ Blueprint, design          │    │
│  │  3  │ Data Modeling & Design     │ Models, schemas            │    │
│  │  4  │ Data Storage & Operations  │ DBMS, infrastructure       │    │
│  │  5  │ Data Security              │ Privacy, access control    │    │
│  │  6  │ Data Integration           │ ETL, data movement        │    │
│  │  7  │ Document & Content Mgmt    │ Unstructured data         │    │
│  │  8  │ Reference & Master Data    │ Golden records            │    │
│  │  9  │ Data Warehousing & BI      │ Analytics, reporting      │    │
│  │ 10  │ Metadata Management        │ Data about data           │    │
│  │ 11  │ Data Quality               │ Accuracy, completeness    │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Data Governance

```
DATA GOVERNANCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA GOVERNANCE?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Kerangka kerja yang mendefinisikan SIAPA yang dapat          │   │
│  │   melakukan APA terhadap data, KAPAN, dalam keadaan seperti   │   │
│  │   APA, dan dengan METODE apa yang disetujui"                   │   │
│  │                                                                  │   │
│  │  Data Governance = WHAT     Data Management = HOW              │   │
│  │  (Policy & Standards)        (Implementation)                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN DATA GOVERNANCE:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PEOPLE (Roles & Responsibilities)                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Role              │ Responsibility                    │ │   │
│  │     │───────────────────┼────────────────────────────────────│ │   │
│  │     │ Data Owner        │ Accountable for data quality     │ │   │
│  │     │ Data Steward      │ Day-to-day data management       │ │   │
│  │     │ Data Custodian    │ Technical implementation         │ │   │
│  │     │ CDO (Chief Data   │ Executive leadership             │ │   │
│  │     │   Officer)        │                                   │ │   │
│  │     │ Data Consumer     │ Uses data for operations        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. POLICIES                                                    │   │
│  │     • Data Classification Policy                               │   │
│  │     • Data Retention Policy                                    │   │
│  │     • Data Access Policy                                       │   │
│  │     • Data Quality Policy                                      │   │
│  │     • Data Privacy Policy                                      │   │
│  │                                                                  │   │
│  │  3. PROCESSES                                                   │   │
│  │     • Data request & approval workflow                        │   │
│  │     • Issue escalation process                                │   │
│  │     • Change management process                               │   │
│  │     • Quality monitoring process                              │   │
│  │                                                                  │   │
│  │  4. TECHNOLOGY                                                  │   │
│  │     • Data Catalog                                             │   │
│  │     • Data Lineage tools                                       │   │
│  │     • Data Quality tools                                       │   │
│  │     • Master Data Management (MDM) tools                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA GOVERNANCE vs DATA MANAGEMENT:                                    │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Data Governance         │  Data Management                   │    │
│  │──────────────────────────┼────────────────────────────────────│    │
│  │  Defines WHAT            │  Executes HOW                      │    │
│  │  Policy & Standards      │  Implementation                    │    │
│  │  Strategic               │  Operational                       │    │
│  │  "Who decides?"          │  "Who does it?"                    │    │
│  │  Business-focused        │  IT-focused                        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Data Quality

```
DATA QUALITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA QUALITY?                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Ukuran seberapa baik data memenuhi tujuan penggunaannya"    │   │
│  │                                                                  │   │
│  │  Poor Data Quality costs:                                      │   │
│  │  • US companies: ~$3.1 trillion/year (IBM)                    │   │
│  │  • 15-25% revenue affected by poor data                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DIMENSI DATA QUALITY:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ACCURACY (Akurasi)                                          │   │
│  │     Data sesuai dengan realita                                 │   │
│  │     ✓ Customer name: "John Doe" → benar                       │   │
│  │     ✗ Customer name: "Jhon Deo" → typo, tidak akurat          │   │
│  │                                                                  │   │
│  │  2. COMPLETENESS (Kelengkapan)                                  │   │
│  │     Tidak ada data yang missing                                │   │
│  │     ✓ Email: john@example.com                                 │   │
│  │     ✗ Email: NULL                                              │   │
│  │                                                                  │   │
│  │  3. CONSISTENCY (Konsistensi)                                   │   │
│  │     Sama di semua sistem                                       │   │
│  │     ✓ Status: "Active" (semua sistem)                         │   │
│  │     ✗ Status: "Active" (system A), "1" (system B)             │   │
│  │                                                                  │   │
│  │  4. TIMELINESS (Ketepatan Waktu)                               │   │
│  │     Data tersedia saat dibutuhkan                              │   │
│  │     ✓ Sales report: available T+1                             │   │
│  │     ✗ Sales report: available T+7                             │   │
│  │                                                                  │   │
│  │  5. VALIDITY (Validitas)                                        │   │
│  │     Data sesuai dengan format/rules                            │   │
│  │     ✓ Email: john@example.com                                 │   │
│  │     ✗ Email: not-an-email                                      │   │
│  │                                                                  │   │
│  │  6. UNIQUENESS (Keunikan)                                       │   │
│  │     Tidak ada duplikat                                         │   │
│  │     ✓ Customer ID: unique                                     │   │
│  │     ✗ Customer ID: 2 records with same ID                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA QUALITY ISSUES:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Missing values (NULL, blank)                                │   │
│  │  • Duplicate records                                           │   │
│  │  • Invalid format (email, phone)                              │   │
│  │  • Outdated data (alamat lama)                                │   │
│  │  • Inconsistent naming (John vs JOHN)                         │   │
│  │  • Data entry errors (typos)                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Data Storage & Architecture

```
DATA STORAGE & ARCHITECTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS DATA STORAGE:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. OPERATIONAL DATABASE (OLTP)                                 │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Real-time transactions                              │ │   │
│  │     │ • High write frequency                                │ │   │
│  │     │ • Current data                                        │ │   │
│  │     │ • Contoh: MySQL, PostgreSQL, Oracle                   │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. DATA WAREHOUSE (OLAP)                                       │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Analytical queries                                  │ │   │
│  │     │ • Historical data                                     │ │   │
│  │     │ • Read-heavy, batch updates                          │ │   │
│  │     │ • Contoh: Snowflake, BigQuery, Redshift              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. DATA LAKE                                                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Raw data storage (all formats)                      │ │   │
│  │     │ • Schema-on-read                                      │ │   │
│  │     │ • Big data workloads                                  │ │   │
│  │     │ • Contoh: S3, ADLS, HDFS                              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. DATA LAKEHOUSE                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Combines Lake + Warehouse                           │ │   │
│  │     │ • ACID transactions on data lake                      │ │   │
│  │     │ • Contoh: Databricks, Delta Lake                      │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPARISON:                                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspect       │ OLTP    │ Warehouse │ Data Lake              │    │
│  │───────────────┼─────────┼───────────┼────────────────────────│    │
│  │  Data         │ Current │ Historical│ All (raw)              │    │
│  │  Structure    │ Fixed   │ Fixed     │ Any                    │    │
│  │  Users        │ Ops     │ Analysts  │ Data Scientists        │    │
│  │  Query        │ Simple  │ Complex   │ Complex                │    │
│  │  Updates      │ Frequent│ Batch     │ Append mostly          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  MODERN DATA ARCHITECTURE:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   DATA SOURCES          STORAGE           CONSUMPTION           │   │
│  │  ┌───────────┐                                                  │   │
│  │  │ Databases │──┐      ┌─────────────┐   ┌──────────────┐      │   │
│  │  └───────────┘  │      │             │   │  BI & Reports│      │   │
│  │  ┌───────────┐  │      │   DATA      │   └──────────────┘      │   │
│  │  │   APIs    │──┼─────►│   LAKE/     ├──►┌──────────────┐      │   │
│  │  └───────────┘  │      │  WAREHOUSE  │   │  ML/AI       │      │   │
│  │  ┌───────────┐  │      │             │   └──────────────┘      │   │
│  │  │ IoT/Logs  │──┘      └─────────────┘   ┌──────────────┐      │   │
│  │  └───────────┘                    ├─────►│  Applications│      │   │
│  │                                           └──────────────┘      │   │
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
│  DATA:                                                                  │
│  • Fakta mentah yang dapat diproses menjadi informasi                 │
│  • Hierarki: Data → Information → Knowledge → Wisdom                  │
│                                                                         │
│  MANAJEMEN DATA:                                                        │
│  • Proses perencanaan, pengendalian, dan delivery data                │
│  • Data adalah aset strategis organisasi                              │
│                                                                         │
│  JENIS DATA:                                                            │
│  • Structured: Tabular, database                                       │
│  • Semi-structured: JSON, XML                                         │
│  • Unstructured: Video, images, documents (~80% data enterprise)     │
│                                                                         │
│  DATA LIFECYCLE:                                                        │
│  • Create → Store → Use → Share → Archive → Destroy                  │
│                                                                         │
│  KONSEP PENTING:                                                        │
│  • Master Data: Entitas bisnis utama (Customer, Product)             │
│  • Metadata: Data tentang data                                        │
│  • Reference Data: Kode klasifikasi                                   │
│                                                                         │
│  DATA GOVERNANCE:                                                       │
│  • Framework untuk mengelola data (Who, What, When, How)             │
│  • Roles: Data Owner, Steward, Custodian, CDO                        │
│                                                                         │
│  DATA QUALITY DIMENSIONS:                                               │
│  • Accuracy, Completeness, Consistency                                │
│  • Timeliness, Validity, Uniqueness                                   │
│                                                                         │
│  DATA STORAGE:                                                          │
│  • OLTP (Operational), Data Warehouse (Analytics), Data Lake (Raw)   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan perbedaan antara Data, Information, Knowledge, dan Wisdom!
   Berikan contoh untuk masing-masing!

2. Mengapa manajemen data menjadi penting di era digital?
   Sebutkan 3 alasan utama!

3. Apa perbedaan antara Structured, Semi-structured, dan Unstructured data?
   Berikan 2 contoh untuk masing-masing!

4. Jelaskan 6 tahapan Data Lifecycle dan aktivitas pada setiap tahap!

5. Apa perbedaan antara Master Data dan Transactional Data?
   Berikan contoh dari sistem e-commerce!

6. Sebutkan 6 dimensi Data Quality dan jelaskan masing-masing!

7. Apa perbedaan antara Data Governance dan Data Management?

8. Jelaskan perbedaan antara Data Warehouse dan Data Lake!
   Kapan menggunakan masing-masing?
```

---

## 12. Referensi

1. DAMA International - DMBOK 2.0
2. Ladley, J. - Data Governance
3. Redman, T. - Data Quality: The Field Guide
4. Inmon, W.H. - Building the Data Warehouse
5. Kimball, R. - The Data Warehouse Toolkit

---

## 13. Topik Selanjutnya

**Arsitektur Data dan Database**
- Database Management Systems
- Data Modeling
- SQL Fundamentals
