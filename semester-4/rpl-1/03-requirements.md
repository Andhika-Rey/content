# Requirements Engineering
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Rekayasa Perangkat Lunak I
**Code:** 01101
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Fundamental
**Keywords:** requirements engineering, functional requirements, non-functional, elicitation, SRS, validation

---

## 1. Pendahuluan

```
REQUIREMENTS ENGINEERING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU REQUIREMENTS ENGINEERING?                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Proses sistematis untuk MENGIDENTIFIKASI, MENGANALISIS,       │   │
│  │   MENDOKUMENTASIKAN, dan MEMVALIDASI kebutuhan sistem"          │   │
│  │                                                                  │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌──────────┐  │   │
│  │  │ Elicitation│─▶│  Analysis  │─▶│Specification│─▶│Validation│  │   │
│  │  └────────────┘  └────────────┘  └────────────┘  └──────────┘  │   │
│  │                                                                  │   │
│  │  Requirement = "Pernyataan tentang kemampuan yang harus        │   │
│  │                 dimiliki sistem untuk memenuhi kebutuhan user" │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA REQUIREMENTS PENTING?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FAKTA:                                                         │   │
│  │  • 56% kegagalan proyek disebabkan requirements yang buruk     │   │
│  │  • Memperbaiki error requirements di tahap akhir 100x lebih    │   │
│  │    mahal dibanding memperbaiki di awal                         │   │
│  │  • "Getting requirements right is the single most important    │   │
│  │    thing you can do"                                           │   │
│  │                                                                  │   │
│  │              COST OF FIXING ERRORS                              │   │
│  │  $$$$$$$$$                   █████████████████████             │   │
│  │  $$$$$$                      ████████████                      │   │
│  │  $$$                         █████                             │   │
│  │  $                           █                                 │   │
│  │  ─────────────────────────────────────────────                 │   │
│  │  Req    Design   Code    Test    Production                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami jenis-jenis requirements                                  │
│  • Menguasai teknik elicitation                                       │
│  • Mampu mendokumentasikan requirements (SRS)                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Jenis-jenis Requirements

```
JENIS-JENIS REQUIREMENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KLASIFIKASI UTAMA:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                    REQUIREMENTS                          │   │   │
│  │  └────────────────────────┬────────────────────────────────┘   │   │
│  │                           │                                     │   │
│  │           ┌───────────────┼───────────────┐                    │   │
│  │           ▼               ▼               ▼                    │   │
│  │  ┌────────────────┐ ┌────────────────┐ ┌────────────────┐     │   │
│  │  │   FUNCTIONAL   │ │NON-FUNCTIONAL  │ │    DOMAIN      │     │   │
│  │  │  REQUIREMENTS  │ │ REQUIREMENTS   │ │ REQUIREMENTS   │     │   │
│  │  └────────────────┘ └────────────────┘ └────────────────┘     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  1. FUNCTIONAL REQUIREMENTS (FR):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "APA yang harus dilakukan sistem"                              │   │
│  │                                                                  │   │
│  │  • Fungsi dan layanan yang disediakan sistem                   │   │
│  │  • Bagaimana sistem bereaksi terhadap input                    │   │
│  │  • Bagaimana sistem berperilaku dalam kondisi tertentu         │   │
│  │                                                                  │   │
│  │  CONTOH:                                                        │   │
│  │  • "Sistem harus dapat menampilkan daftar produk"             │   │
│  │  • "User dapat login menggunakan email dan password"          │   │
│  │  • "Sistem mengirim notifikasi saat pesanan dikirim"          │   │
│  │  • "Admin dapat menambah, edit, dan hapus data barang"        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. NON-FUNCTIONAL REQUIREMENTS (NFR):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "BAGAIMANA sistem melakukan fungsinya (kualitas)"              │   │
│  │                                                                  │   │
│  │  • Performance, Security, Usability, Reliability               │   │
│  │  • Constraints pada sistem                                     │   │
│  │                                                                  │   │
│  │  CONTOH:                                                        │   │
│  │  • "Halaman harus load dalam < 3 detik" (Performance)         │   │
│  │  • "Password harus di-hash dengan bcrypt" (Security)          │   │
│  │  • "Sistem harus uptime 99.9%" (Availability)                 │   │
│  │  • "UI harus accessible untuk screen reader" (Usability)      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. DOMAIN REQUIREMENTS:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Kebutuhan yang berasal dari DOMAIN APLIKASI"                 │   │
│  │                                                                  │   │
│  │  • Regulasi industri tertentu                                  │   │
│  │  • Standar yang harus diikuti                                  │   │
│  │                                                                  │   │
│  │  CONTOH:                                                        │   │
│  │  • "Sistem harus comply dengan HIPAA" (Healthcare)            │   │
│  │  • "Pembukuan mengikuti standar PSAK" (Akuntansi)              │   │
│  │  • "E-commerce harus PCI-DSS compliant" (Payment)             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Non-Functional Requirements Detail

```
KATEGORI NON-FUNCTIONAL REQUIREMENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FURPS+ MODEL:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  F - FUNCTIONALITY                                              │   │
│  │      Security, capabilities                                     │   │
│  │                                                                  │   │
│  │  U - USABILITY                                                  │   │
│  │      Human factors, aesthetics, consistency, documentation     │   │
│  │                                                                  │   │
│  │  R - RELIABILITY                                                │   │
│  │      Frequency of failure, recoverability, predictability      │   │
│  │                                                                  │   │
│  │  P - PERFORMANCE                                                │   │
│  │      Response time, throughput, accuracy, resource usage       │   │
│  │                                                                  │   │
│  │  S - SUPPORTABILITY                                             │   │
│  │      Maintainability, testability, flexibility                 │   │
│  │                                                                  │   │
│  │  + - PLUS (Design Constraints)                                  │   │
│  │      Implementation, interface, physical constraints           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH MEASURABLE NFR:                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Kategori      │  Contoh Requirement                          │    │
│  │────────────────┼──────────────────────────────────────────────│    │
│  │  Performance   │  Response time ≤ 2 seconds for 95% requests │    │
│  │  Scalability   │  Support 10,000 concurrent users            │    │
│  │  Availability  │  99.9% uptime (8.76 hours downtime/year)    │    │
│  │  Security      │  All data encrypted with AES-256            │    │
│  │  Usability     │  New user complete task in < 5 minutes      │    │
│  │  Portability   │  Run on Windows, Linux, macOS               │    │
│  │  Maintainability│ Code coverage minimum 80%                  │    │
│  │  Recoverability│  System recover in < 1 hour after failure   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  TIPS: NFR harus MEASURABLE (dapat diukur)!                            │
│  ✗ "Sistem harus cepat" → BURUK                                       │
│  ✓ "Response time < 2 detik" → BAIK                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Requirements Elicitation

```
REQUIREMENTS ELICITATION (PENGUMPULAN KEBUTUHAN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU ELICITATION?                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Proses mengumpulkan requirements dari stakeholder             │   │
│  │                                                                  │   │
│  │  CHALLENGES:                                                    │   │
│  │  • User tidak tahu apa yang mereka inginkan                   │   │
│  │  • User dan developer berbicara "bahasa" berbeda              │   │
│  │  • Requirements tersembunyi (tacit knowledge)                  │   │
│  │  • Stakeholder memiliki pandangan berbeda                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEKNIK ELICITATION:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. INTERVIEW (Wawancara)                                       │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • One-on-one dengan stakeholder                          ││   │
│  │  │  • Bisa structured (pertanyaan fix) atau unstructured     ││   │
│  │  │  • Baik untuk mendapatkan detail mendalam                 ││   │
│  │  │                                                            ││   │
│  │  │  Tips: Dengarkan lebih banyak daripada berbicara!         ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  2. QUESTIONNAIRE/SURVEY                                        │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Mengumpulkan data dari banyak user sekaligus           ││   │
│  │  │  • Baik untuk validasi atau informasi kuantitatif         ││   │
│  │  │  • Sulit mendapatkan insight mendalam                     ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  3. OBSERVATION                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Mengamati user bekerja di lingkungan sebenarnya        ││   │
│  │  │  • Menemukan requirements "tersembunyi"                   ││   │
│  │  │  • Ethnographic approach                                  ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```
TEKNIK ELICITATION (lanjutan)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TEKNIK ELICITATION (lanjutan):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  4. WORKSHOP / FOCUS GROUP                                      │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Sesi kolaboratif dengan beberapa stakeholder           ││   │
│  │  │  • Brainstorming, diskusi grup                            ││   │
│  │  │  • Cepat mendapatkan consensus                            ││   │
│  │  │                                                            ││   │
│  │  │  Teknik: JAD (Joint Application Development)              ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  5. PROTOTYPING                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Membuat model awal untuk mendapatkan feedback          ││   │
│  │  │  • UI mockup, wireframe, clickable prototype              ││   │
│  │  │  • User lebih mudah memberikan feedback                   ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  6. DOCUMENT ANALYSIS                                            │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  • Menganalisis dokumen existing (SOP, form, report)      ││   │
│  │  │  • Mempelajari sistem lama (legacy)                       ││   │
│  │  │  • Analisis kompetitor                                    ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  7. USER STORIES                                                 │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  Format: "As a [role], I want [action] so that [benefit]" ││   │
│  │  │                                                            ││   │
│  │  │  Contoh:                                                   ││   │
│  │  │  "As a customer, I want to view my order history          ││   │
│  │  │   so that I can track my purchases"                       ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KAPAN MENGGUNAKAN TEKNIK APA:                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Teknik          │  Kapan Digunakan                           │    │
│  │──────────────────┼────────────────────────────────────────────│    │
│  │  Interview       │  Detail mendalam, stakeholder kunci        │    │
│  │  Survey          │  Banyak user, validasi, data kuantitatif   │    │
│  │  Observation     │  Memahami proses kerja nyata               │    │
│  │  Workshop        │  Mencapai consensus, brainstorming         │    │
│  │  Prototyping     │  Requirements tidak jelas, visual          │    │
│  │  Document        │  Sistem existing, domain knowledge         │    │
│  │  User Stories    │  Agile, customer-centric                   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Requirements Analysis

```
REQUIREMENTS ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  AKTIVITAS ANALISIS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CLASSIFICATION                                              │   │
│  │     • Mengelompokkan requirements (FR vs NFR, priority)        │   │
│  │                                                                  │   │
│  │  2. PRIORITIZATION                                              │   │
│  │     • Menentukan prioritas (MoSCoW, Kano, dll)                 │   │
│  │                                                                  │   │
│  │  3. NEGOTIATION                                                 │   │
│  │     • Menyelesaikan konflik antara stakeholder                │   │
│  │                                                                  │   │
│  │  4. MODELING                                                    │   │
│  │     • Membuat model untuk memahami requirements               │   │
│  │     • Use case, data flow, entity relationship                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PRIORITIZATION - MoSCoW METHOD:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  M - MUST HAVE                                                  │   │
│  │      Essential requirements, tanpa ini sistem tidak berguna   │   │
│  │      Contoh: Login, checkout di e-commerce                    │   │
│  │                                                                  │   │
│  │  S - SHOULD HAVE                                                │   │
│  │      Important tapi tidak critical                             │   │
│  │      Contoh: Filter produk, wishlist                          │   │
│  │                                                                  │   │
│  │  C - COULD HAVE                                                 │   │
│  │      Nice to have, bisa ditunda                               │   │
│  │      Contoh: Rekomendasi produk, review produk                │   │
│  │                                                                  │   │
│  │  W - WON'T HAVE (this time)                                     │   │
│  │      Tidak akan dikerjakan saat ini                           │   │
│  │      Contoh: Social login, multi-language                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CHECKING FOR QUALITY:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Complete    : Tidak ada yang terlewat                       │   │
│  │  ✓ Consistent  : Tidak ada konflik antar requirements         │   │
│  │  ✓ Unambiguous : Tidak bermakna ganda                          │   │
│  │  ✓ Verifiable  : Dapat diuji/diverifikasi                     │   │
│  │  ✓ Traceable   : Dapat dilacak ke sumber                      │   │
│  │  ✓ Feasible    : Dapat diimplementasikan                      │   │
│  │  ✓ Necessary   : Diperlukan oleh stakeholder                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Software Requirements Specification (SRS)

```
SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SRS?                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Dokumen formal yang berisi SEMUA requirements sistem          │   │
│  │  Menjadi "kontrak" antara developer dan stakeholder            │   │
│  │                                                                  │   │
│  │  Standar: IEEE 830 (IEEE Recommended Practice for SRS)         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STRUKTUR SRS (IEEE 830):                                               │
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
│  │     3.1 External Interface Requirements                         │   │
│  │         3.1.1 User Interfaces                                   │   │
│  │         3.1.2 Hardware Interfaces                               │   │
│  │         3.1.3 Software Interfaces                               │   │
│  │         3.1.4 Communication Interfaces                          │   │
│  │     3.2 Functional Requirements                                 │   │
│  │     3.3 Non-Functional Requirements                             │   │
│  │         3.3.1 Performance                                       │   │
│  │         3.3.2 Security                                          │   │
│  │         3.3.3 Reliability                                       │   │
│  │         3.3.4 Availability                                      │   │
│  │     3.4 Other Requirements                                      │   │
│  │                                                                  │   │
│  │  4. APPENDICES                                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Contoh Penulisan Requirements

```
CONTOH PENULISAN REQUIREMENTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORMAT PENULISAN FR:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ID: [Unique Identifier]                                        │   │
│  │  Title: [Short descriptive title]                              │   │
│  │  Description: [Detailed description]                           │   │
│  │  Priority: [Must/Should/Could/Won't]                           │   │
│  │  Source: [Who requested this]                                  │   │
│  │  Rationale: [Why this is needed]                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH FUNCTIONAL REQUIREMENTS:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ID: FR-001                                                     │   │
│  │  Title: User Registration                                       │   │
│  │  Description:                                                   │   │
│  │    The system SHALL allow new users to register by providing:  │   │
│  │    - Full name (required, 2-100 characters)                    │   │
│  │    - Email address (required, valid email format)              │   │
│  │    - Password (required, min 8 characters, 1 uppercase,        │   │
│  │      1 lowercase, 1 number)                                    │   │
│  │    - Phone number (optional, valid format)                     │   │
│  │  Priority: Must Have                                            │   │
│  │  Source: Marketing Department                                   │   │
│  │                                                                  │   │
│  │  ID: FR-002                                                     │   │
│  │  Title: User Login                                              │   │
│  │  Description:                                                   │   │
│  │    The system SHALL allow registered users to login using:     │   │
│  │    - Email and password                                         │   │
│  │    - Account lock after 5 failed attempts                      │   │
│  │    - Session timeout after 30 minutes of inactivity            │   │
│  │  Priority: Must Have                                            │   │
│  │  Source: Security Team                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH NON-FUNCTIONAL REQUIREMENTS:                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ID: NFR-001                                                    │   │
│  │  Title: Response Time                                           │   │
│  │  Description:                                                   │   │
│  │    The system SHALL respond to user actions within:            │   │
│  │    - 2 seconds for simple queries                              │   │
│  │    - 5 seconds for complex reports                             │   │
│  │    for 95% of all requests under normal load                   │   │
│  │  Category: Performance                                          │   │
│  │  Priority: Must Have                                            │   │
│  │                                                                  │   │
│  │  ID: NFR-002                                                    │   │
│  │  Title: Data Encryption                                         │   │
│  │  Description:                                                   │   │
│  │    All sensitive data SHALL be:                                │   │
│  │    - Encrypted at rest using AES-256                           │   │
│  │    - Transmitted over HTTPS (TLS 1.3)                          │   │
│  │  Category: Security                                             │   │
│  │  Priority: Must Have                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KATA KUNCI YANG DIGUNAKAN:                                             │
│  • SHALL / MUST : wajib (requirement)                                 │
│  • SHOULD       : sangat direkomendasikan                             │
│  • MAY / CAN    : opsional                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Requirements Validation

```
REQUIREMENTS VALIDATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU VALIDATION?                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Proses memastikan bahwa requirements:                         │   │
│  │  • Sudah benar (sesuai kebutuhan user)                        │   │
│  │  • Sudah lengkap                                               │   │
│  │  • Dapat diimplementasikan                                     │   │
│  │                                                                  │   │
│  │  "Are we building the RIGHT product?"                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEKNIK VALIDATION:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. REQUIREMENTS REVIEW                                         │   │
│  │     • Tim peninjau memeriksa dokumen SRS                       │   │
│  │     • Mencari inkonsistensi, ambiguitas, missing requirements  │   │
│  │     • Formal review atau walkthrough                           │   │
│  │                                                                  │   │
│  │  2. PROTOTYPING                                                  │   │
│  │     • Membuat prototype untuk validasi dengan user             │   │
│  │     • User dapat melihat dan memberikan feedback              │   │
│  │                                                                  │   │
│  │  3. TEST CASE GENERATION                                         │   │
│  │     • Membuat test case berdasarkan requirements               │   │
│  │     • Jika sulit dibuat test case → requirement bermasalah    │   │
│  │                                                                  │   │
│  │  4. MODEL VALIDATION                                             │   │
│  │     • Menggunakan model (DFD, ERD) untuk validasi              │   │
│  │     • Consistency check antar model                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CHECKLIST VALIDATION:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ☐ Apakah requirement sesuai kebutuhan bisnis?                 │   │
│  │  ☐ Apakah requirement dapat dipahami dengan jelas?             │   │
│  │  ☐ Apakah sumbernya teridentifikasi?                           │   │
│  │  ☐ Apakah tidak konflik dengan requirement lain?               │   │
│  │  ☐ Apakah dapat diuji/diverifikasi?                            │   │
│  │  ☐ Apakah dapat diimplementasikan dengan resources yang ada?   │   │
│  │  ☐ Apakah prioritas sudah ditentukan?                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Requirements Traceability

```
REQUIREMENTS TRACEABILITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU TRACEABILITY?                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Kemampuan untuk MELACAK requirements dari sumber sampai      │   │
│  │  implementasi dan testing                                       │   │
│  │                                                                  │   │
│  │  Source → Requirement → Design → Code → Test                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS TRACEABILITY:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FORWARD TRACEABILITY (Requirements → Implementation)          │   │
│  │  • Memastikan semua requirements diimplementasikan             │   │
│  │  • Req-001 → Class: UserController, Method: register()        │   │
│  │                                                                  │   │
│  │  BACKWARD TRACEABILITY (Implementation → Requirements)         │   │
│  │  • Memastikan setiap kode ada requirement-nya                 │   │
│  │  • Class: PaymentService → Req-045, Req-046                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TRACEABILITY MATRIX:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌────────┬───────────┬────────────┬────────────┬─────────┐   │   │
│  │  │ Req ID │  Design   │   Code     │  Test Case │ Status  │   │   │
│  │  ├────────┼───────────┼────────────┼────────────┼─────────┤   │   │
│  │  │ FR-001 │ UC-01     │ auth.py    │ TC-001     │ Done    │   │   │
│  │  │ FR-002 │ UC-02     │ user.py    │ TC-002     │ Done    │   │   │
│  │  │ FR-003 │ UC-03     │ product.py │ TC-003     │ InProg  │   │   │
│  │  │ FR-004 │ UC-04     │ -          │ -          │ Pending │   │   │
│  │  │ NFR-001│ Arch-01   │ config.py  │ PT-001     │ Done    │   │   │
│  │  └────────┴───────────┴────────────┴────────────┴─────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MANFAAT TRACEABILITY:                                                  │
│  • Impact analysis: apa yang terpengaruh jika ada perubahan          │
│  • Coverage analysis: memastikan semua requirements diuji            │
│  • Progress tracking: melacak status implementasi                    │
│  • Audit dan compliance                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Requirements Management

```
REQUIREMENTS MANAGEMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROSES MANAGEMENT:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. VERSION CONTROL                                             │   │
│  │     • Setiap perubahan requirement harus ter-versi             │   │
│  │     • Siapa yang mengubah, kapan, mengapa                      │   │
│  │                                                                  │   │
│  │  2. CHANGE CONTROL                                               │   │
│  │     • Proses formal untuk mengubah requirements                │   │
│  │     • Change Request → Review → Approve/Reject → Update        │   │
│  │                                                                  │   │
│  │  3. STATUS TRACKING                                              │   │
│  │     • Proposed → Approved → Implemented → Verified             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CHANGE CONTROL PROCESS:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐       │   │
│  │  │   Change    │────▶│   Impact    │────▶│   Review    │       │   │
│  │  │   Request   │     │   Analysis  │     │   Board     │       │   │
│  │  └─────────────┘     └─────────────┘     └──────┬──────┘       │   │
│  │                                                  │              │   │
│  │                                    ┌─────────────┼─────────────┐│   │
│  │                                    ▼             ▼             ▼│   │
│  │                               ┌────────┐   ┌─────────┐   ┌─────┤│   │
│  │                               │ Approve│   │  Defer  │   │Reject││   │
│  │                               └───┬────┘   └─────────┘   └─────┘│   │
│  │                                   │                              │   │
│  │                                   ▼                              │   │
│  │                            ┌─────────────┐                      │   │
│  │                            │   Update    │                      │   │
│  │                            │Requirements │                      │   │
│  │                            └─────────────┘                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TOOLS UNTUK REQUIREMENTS MANAGEMENT:                                   │
│  • JIRA, Azure DevOps, IBM DOORS                                      │
│  • Confluence, Notion                                                  │
│  • ReqView, Modern Requirements                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  REQUIREMENTS ENGINEERING:                                              │
│  • Proses mengidentifikasi, menganalisis, mendokumentasikan, dan      │
│    memvalidasi kebutuhan sistem                                        │
│  • 56% kegagalan proyek disebabkan requirements yang buruk            │
│                                                                         │
│  JENIS REQUIREMENTS:                                                    │
│  • Functional (FR): apa yang dilakukan sistem                         │
│  • Non-Functional (NFR): bagaimana sistem bekerja (kualitas)          │
│  • Domain: kebutuhan dari domain/industri tertentu                    │
│                                                                         │
│  TEKNIK ELICITATION:                                                    │
│  • Interview, Survey, Observation                                      │
│  • Workshop, Prototyping, Document Analysis, User Stories             │
│                                                                         │
│  SRS (Software Requirements Specification):                             │
│  • Dokumen formal berisi semua requirements                           │
│  • Standar IEEE 830                                                   │
│  • Kata kunci: SHALL (wajib), SHOULD (rekomendasi), MAY (opsional)   │
│                                                                         │
│  PRIORITIZATION: MoSCoW                                                 │
│  • Must, Should, Could, Won't                                         │
│                                                                         │
│  TRACEABILITY:                                                          │
│  • Forward: Requirements → Implementation                              │
│  • Backward: Implementation → Requirements                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan perbedaan antara Functional dan Non-Functional Requirements!
   Berikan masing-masing 3 contoh!

2. Sebutkan 5 teknik requirements elicitation dan jelaskan kapan
   masing-masing teknik tersebut paling tepat digunakan!

3. Tulis 3 Functional Requirements untuk sistem "Pemesanan Tiket Bioskop
   Online" dengan format yang benar (ID, Title, Description, Priority)!

4. Tulis 2 Non-Functional Requirements yang MEASURABLE untuk sistem yang
   sama!

5. Apa yang dimaksud dengan MoSCoW prioritization? Berikan contoh!

6. Buat Requirements Traceability Matrix sederhana untuk 4 requirements!

7. Mengapa requirements validation penting? Sebutkan 3 teknik validation!

8. Tuliskan User Story untuk fitur "Member point reward" pada aplikasi
   e-commerce!
```

---

## 13. Referensi

1. Pressman, R.S. - Software Engineering: A Practitioner's Approach
2. Sommerville, I. - Software Engineering
3. IEEE 830-1998 - Recommended Practice for SRS
4. Wiegers, K. - Software Requirements

---

## 14. Topik Selanjutnya

**Use Case Modeling**
- Konsep Use Case
- Diagram Use Case
- Use Case Description
