# Analisis Kebutuhan Sistem
**Persona:** Dr. Ir. Dewi Kartika, M.M., M.T.
**Mata Kuliah:** Sistem Informasi
**Code:** 00009
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** requirements, analisis kebutuhan, stakeholder, functional, non-functional, elicitation

---

## 1. Pendahuluan

```
ANALISIS KEBUTUHAN SISTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA ANALISIS KEBUTUHAN PENTING?                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "The hardest single part of building a software system        │   │
│  │   is deciding precisely what to build."                         │   │
│  │                                                                  │   │
│  │   - Fred Brooks (The Mythical Man-Month)                        │   │
│  │                                                                  │   │
│  │  STATISTIK KEGAGALAN PROYEK:                                    │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  • 60-70% proyek IT gagal akibat requirements yang buruk │  │   │
│  │  │  • Memperbaiki error di tahap development = 10x cost     │  │   │
│  │  │  • Memperbaiki error di tahap production = 100x cost    │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami pentingnya analisis kebutuhan                             │
│  • Mengenal teknik gathering requirements                             │
│  • Membedakan functional dan non-functional requirements              │
│  • Mendokumentasikan requirements dengan benar                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Definisi Requirements

```
DEFINISI REQUIREMENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  REQUIREMENT (Kebutuhan):                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Deskripsi KEMAMPUAN atau KARAKTERISTIK yang harus dimiliki   │   │
│  │   oleh sistem untuk memenuhi kebutuhan pengguna dan            │   │
│  │   mencapai tujuan bisnis"                                       │   │
│  │                                                                  │   │
│  │  - IEEE Standard 610                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LEVEL REQUIREMENTS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BUSINESS REQUIREMENTS                                       │   │
│  │     └─ Tujuan bisnis tingkat tinggi                            │   │
│  │        "Meningkatkan penjualan online 30%"                     │   │
│  │                                                                  │   │
│  │  2. USER REQUIREMENTS                                           │   │
│  │     └─ Apa yang pengguna ingin lakukan dengan sistem           │   │
│  │        "User dapat melakukan checkout dalam 3 langkah"         │   │
│  │                                                                  │   │
│  │  3. SYSTEM REQUIREMENTS (Functional + Non-functional)          │   │
│  │     └─ Spesifikasi teknis sistem                               │   │
│  │        "Sistem harus memproses transaksi < 2 detik"           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  REQUIREMENT YANG BAIK HARUS:                                           │
│  • CLEAR: Jelas dan tidak ambigu                                      │
│  • COMPLETE: Lengkap                                                  │
│  • CONSISTENT: Tidak bertentangan satu sama lain                      │
│  • VERIFIABLE: Dapat diuji/diverifikasi                               │
│  • TRACEABLE: Dapat ditelusuri sumbernya                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Stakeholder Analysis

```
STAKEHOLDER ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STAKEHOLDER:                                                           │
│  Individu atau kelompok yang memiliki KEPENTINGAN terhadap sistem      │
│                                                                         │
│  IDENTIFIKASI STAKEHOLDER:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  INTERNAL:                                                      │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  • End Users: Pengguna langsung sistem                 │    │   │
│  │  │  • Management: Pengambil keputusan                     │    │   │
│  │  │  • IT Department: Yang akan membangun/maintain         │    │   │
│  │  │  • Business Analysts: Penghubung bisnis dan IT        │    │   │
│  │  │  • Project Sponsor: Pendanaan proyek                   │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  EXTERNAL:                                                      │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  • Customers: Pelanggan                                │    │   │
│  │  │  • Suppliers: Pemasok                                  │    │   │
│  │  │  • Partners: Mitra bisnis                              │    │   │
│  │  │  • Regulators: Badan regulasi (OJK, BPOM, dll)        │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STAKEHOLDER MATRIX:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │       HIGH │  Keep Satisfied  │  Manage Closely  │              │   │
│  │   POWER    │                  │  (Key Players)   │              │   │
│  │       LOW  │  Monitor         │  Keep Informed   │              │   │
│  │            │                  │                  │              │   │
│  │            └─────────────────────────────────────┘              │   │
│  │                 LOW             HIGH                            │   │
│  │                      INTEREST                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Teknik Elicitation (Pengumpulan)

```
TEKNIK REQUIREMENTS ELICITATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. INTERVIEW (Wawancara):                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Tanya jawab langsung dengan stakeholder                     │   │
│  │  • Structured (terstruktur) atau Unstructured                  │   │
│  │  + Mendalam, dapat klarifikasi langsung                        │   │
│  │  - Time consuming, tergantung skill interviewer                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. QUESTIONNAIRE/SURVEY:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Kuesioner tertulis ke banyak responden                      │   │
│  │  + Dapat menjangkau banyak orang, quantifiable                 │   │
│  │  - Tidak bisa follow-up, mungkin bias                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. OBSERVATION:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Mengamati langsung bagaimana user bekerja                   │   │
│  │  + Melihat realita (bukan idealita), tacit knowledge          │   │
│  │  - Time consuming, Hawthorne effect                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. DOCUMENT ANALYSIS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Review dokumen yang ada (SOP, form, laporan)                │   │
│  │  + Memahami proses existing, tidak mengganggu user            │   │
│  │  - Dokumen mungkin outdated                                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. WORKSHOP/FOCUS GROUP:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Diskusi kelompok dengan multiple stakeholders               │   │
│  │  + Berbagai perspektif, consensus building                     │   │
│  │  - Sulit scheduling, dominasi peserta tertentu                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  6. PROTOTYPING:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Membuat prototype untuk mendapat feedback                   │   │
│  │  + Visual, user dapat "merasakan" sistem                       │   │
│  │  - Bisa misleading jika user pikir ini final                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  7. BRAINSTORMING:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Generate ide sebanyak mungkin tanpa kritik                  │   │
│  │  + Kreatif, banyak ide                                         │   │
│  │  - Tidak semua ide praktis                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Functional Requirements

```
FUNCTIONAL REQUIREMENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Menjelaskan APA yang harus DILAKUKAN oleh sistem              │   │
│  │  (Fitur, fungsi, capabilities)                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH FUNCTIONAL REQUIREMENTS:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SISTEM E-COMMERCE:                                             │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  FR-001: Sistem harus memungkinkan user mendaftar      │    │   │
│  │  │          akun baru dengan email dan password           │    │   │
│  │  │                                                         │    │   │
│  │  │  FR-002: Sistem harus menampilkan katalog produk       │    │   │
│  │  │          dengan filter berdasarkan kategori, harga,    │    │   │
│  │  │          dan rating                                     │    │   │
│  │  │                                                         │    │   │
│  │  │  FR-003: User harus dapat menambahkan produk ke        │    │   │
│  │  │          shopping cart                                  │    │   │
│  │  │                                                         │    │   │
│  │  │  FR-004: Sistem harus memproses pembayaran melalui     │    │   │
│  │  │          credit card, bank transfer, dan e-wallet      │    │   │
│  │  │                                                         │    │   │
│  │  │  FR-005: Sistem harus mengirimkan email konfirmasi     │    │   │
│  │  │          setelah order berhasil                        │    │   │
│  │  │                                                         │    │   │
│  │  │  FR-006: Admin dapat mengelola inventory produk        │    │   │
│  │  │          (CRUD: Create, Read, Update, Delete)          │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FORMAT PENULISAN:                                                      │
│  • ID unik (FR-001, FR-002, ...)                                      │
│  • Deskripsi jelas menggunakan "shall" atau "must"                    │
│  • Actor yang terlibat                                                │
│  • Kondisi awal dan hasil akhir                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Non-Functional Requirements

```
NON-FUNCTIONAL REQUIREMENTS (Quality Attributes)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Menjelaskan BAGAIMANA sistem harus berperilaku                │   │
│  │  (Kualitas, constraints, karakteristik)                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KATEGORI NFR:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PERFORMANCE (Kinerja)                                       │   │
│  │     ┌──────────────────────────────────────────────────────┐   │   │
│  │     │  • Response time: Halaman harus load < 3 detik       │   │   │
│  │     │  • Throughput: Sistem harus handle 1000 TPS          │   │   │
│  │     │  • Capacity: Mendukung 10.000 concurrent users       │   │   │
│  │     └──────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  2. SECURITY (Keamanan)                                         │   │
│  │     ┌──────────────────────────────────────────────────────┐   │   │
│  │     │  • Data harus dienkripsi saat transit (HTTPS)        │   │   │
│  │     │  • Password harus di-hash dengan bcrypt              │   │   │
│  │     │  • Multi-factor authentication untuk admin           │   │   │
│  │     └──────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  3. RELIABILITY (Keandalan)                                     │   │
│  │     ┌──────────────────────────────────────────────────────┐   │   │
│  │     │  • Uptime 99.9% (max downtime 8.76 hours/year)      │   │   │
│  │     │  • Mean Time Between Failures (MTBF) > 1000 hours   │   │   │
│  │     │  • Auto recovery dalam 5 menit                       │   │   │
│  │     └──────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  4. USABILITY (Kemudahan Penggunaan)                            │   │
│  │     ┌──────────────────────────────────────────────────────┐   │   │
│  │     │  • User baru harus bisa checkout dalam 5 menit       │   │   │
│  │     │  • Mendukung screen reader untuk accessibility       │   │   │
│  │     │  • Mobile-responsive design                          │   │   │
│  │     └──────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  5. SCALABILITY (Skalabilitas)                                  │   │
│  │     ┌──────────────────────────────────────────────────────┐   │   │
│  │     │  • Sistem harus bisa scale horizontal                │   │   │
│  │     │  • Database harus support sharding                   │   │   │
│  │     └──────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  6. MAINTAINABILITY (Kemudahan Pemeliharaan)                    │   │
│  │     ┌──────────────────────────────────────────────────────┐   │   │
│  │     │  • Code coverage > 80%                               │   │   │
│  │     │  • Modular architecture                              │   │   │
│  │     │  • Comprehensive documentation                        │   │   │
│  │     └──────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Requirements Document (SRS)

```
SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR DOKUMEN SRS (IEEE 830):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. INTRODUCTION                                                │   │
│  │     1.1 Purpose                                                 │   │
│  │     1.2 Scope                                                   │   │
│  │     1.3 Definitions, Acronyms, Abbreviations                   │   │
│  │     1.4 References                                              │   │
│  │     1.5 Overview                                                │   │
│  │                                                                  │   │
│  │  2. OVERALL DESCRIPTION                                         │   │
│  │     2.1 Product Perspective                                     │   │
│  │     2.2 Product Functions                                       │   │
│  │     2.3 User Characteristics                                    │   │
│  │     2.4 Constraints                                             │   │
│  │     2.5 Assumptions and Dependencies                            │   │
│  │                                                                  │   │
│  │  3. SPECIFIC REQUIREMENTS                                       │   │
│  │     3.1 Functional Requirements                                 │   │
│  │         - Use Cases atau User Stories                          │   │
│  │     3.2 Non-Functional Requirements                             │   │
│  │         - Performance, Security, dll                           │   │
│  │     3.3 External Interface Requirements                        │   │
│  │         - User interface, Hardware, Software, Communication   │   │
│  │                                                                  │   │
│  │  4. APPENDIX                                                    │   │
│  │     - Glossary, Analysis Models, dll                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEMPLATE REQUIREMENT:                                                  │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  ID         │  FR-001                                         │    │
│  │  Title      │  User Registration                              │    │
│  │  Description│  System shall allow new users to create an     │    │
│  │             │  account using email and password               │    │
│  │  Priority   │  High                                           │    │
│  │  Source     │  Marketing Team Interview                       │    │
│  │  Rationale  │  Enable personalized shopping experience        │    │
│  │  Acceptance │  User can register and login within 1 minute   │    │
│  │  Criteria   │                                                  │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. User Stories dan Use Cases

```
USER STORIES DAN USE CASES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  USER STORY (Agile):                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FORMAT:                                                        │   │
│  │  "As a [ROLE], I want [FEATURE] so that [BENEFIT]"             │   │
│  │                                                                  │   │
│  │  CONTOH:                                                        │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  "As a customer, I want to filter products by price,    │  │   │
│  │  │   so that I can find products within my budget"         │  │   │
│  │  │                                                          │  │   │
│  │  │  "As an admin, I want to view sales reports,            │  │   │
│  │  │   so that I can make better inventory decisions"        │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  ACCEPTANCE CRITERIA (Given-When-Then):                         │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  GIVEN I am on the product list page                    │  │   │
│  │  │  WHEN I set the price filter to $50-$100                │  │   │
│  │  │  THEN I should only see products in that range          │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  USE CASE:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Use Case: Purchase Product                                     │   │
│  │  ─────────────────────────                                      │   │
│  │  Actor: Customer                                                │   │
│  │  Precondition: Customer has items in cart                      │   │
│  │                                                                  │   │
│  │  Main Flow:                                                     │   │
│  │  1. Customer clicks "Checkout"                                 │   │
│  │  2. System displays shipping form                              │   │
│  │  3. Customer enters shipping address                           │   │
│  │  4. System displays payment options                            │   │
│  │  5. Customer selects payment method                            │   │
│  │  6. Customer confirms order                                    │   │
│  │  7. System processes payment                                   │   │
│  │  8. System displays order confirmation                         │   │
│  │                                                                  │   │
│  │  Alternative Flow:                                              │   │
│  │  7a. Payment fails → Display error, return to step 5          │   │
│  │                                                                  │   │
│  │  Postcondition: Order is created, inventory updated           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Requirements Validation

```
VALIDASI REQUIREMENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TEKNIK VALIDASI:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. REVIEW/WALKTHROUGH                                          │   │
│  │     • Tim mereview requirements bersama stakeholder            │   │
│  │     • Cek completeness, consistency, clarity                   │   │
│  │                                                                  │   │
│  │  2. PROTOTYPING                                                 │   │
│  │     • Buat prototype untuk validasi pemahaman                  │   │
│  │     • User dapat memberikan feedback langsung                  │   │
│  │                                                                  │   │
│  │  3. TEST CASE GENERATION                                        │   │
│  │     • Tulis test case dari requirements                        │   │
│  │     • Jika tidak bisa ditest = requirement buruk              │   │
│  │                                                                  │   │
│  │  4. CONSISTENCY CHECKING                                        │   │
│  │     • Cek apakah ada requirements yang konflik                 │   │
│  │     • Gunakan traceability matrix                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CHECKLIST VALIDASI:                                                    │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  ☐ Apakah requirement jelas dan tidak ambigu?                 │    │
│  │  ☐ Apakah dapat diverifikasi/ditest?                         │    │
│  │  ☐ Apakah konsisten dengan requirement lain?                 │    │
│  │  ☐ Apakah dapat dicapai (feasible)?                          │    │
│  │  ☐ Apakah ada sumber/stakeholder yang jelas?                 │    │
│  │  ☐ Apakah prioritas sudah ditentukan?                        │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  TRACEABILITY MATRIX:                                                   │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Requirement │  Source      │  Design    │  Test Case         │    │
│  │  ────────────┼──────────────┼────────────┼────────────────────│    │
│  │  FR-001      │  Interview 1 │  Module A  │  TC-001, TC-002    │    │
│  │  FR-002      │  Survey      │  Module A  │  TC-003            │    │
│  │  FR-003      │  Workshop    │  Module B  │  TC-004, TC-005    │    │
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
│  REQUIREMENTS:                                                          │
│  • Deskripsi kemampuan yang harus dimiliki sistem                     │
│  • Level: Business → User → System                                    │
│                                                                         │
│  STAKEHOLDERS:                                                          │
│  • Internal: End users, management, IT, sponsor                       │
│  • External: Customers, suppliers, regulators                         │
│                                                                         │
│  TEKNIK ELICITATION:                                                    │
│  • Interview, Survey, Observation, Document analysis                  │
│  • Workshop, Prototyping, Brainstorming                               │
│                                                                         │
│  JENIS REQUIREMENTS:                                                    │
│  • Functional: APA yang sistem lakukan (fitur)                        │
│  • Non-functional: BAGAIMANA sistem berperilaku (kualitas)           │
│                                                                         │
│  DOKUMENTASI:                                                           │
│  • SRS (Software Requirements Specification)                          │
│  • User Stories + Acceptance Criteria                                 │
│  • Use Cases                                                          │
│                                                                         │
│  VALIDASI:                                                              │
│  • Review, prototyping, test case generation                          │
│  • Traceability matrix                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan perbedaan functional dan non-functional requirements!

2. Sebutkan 5 teknik elicitation dan jelaskan kelebihan/kekurangannya!

3. Tulis 3 user stories untuk sistem perpustakaan online!

4. Buat use case untuk proses "Peminjaman Buku"!

5. Apa saja kriteria requirement yang baik?
```

---

## 12. Referensi

1. Sommerville, I. - Software Engineering
2. Wiegers, K. - Software Requirements

---

## 13. Topik Selanjutnya

**Pemodelan Sistem Informasi**
- Data Flow Diagram (DFD)
- Entity Relationship Diagram (ERD)
- UML Modeling
