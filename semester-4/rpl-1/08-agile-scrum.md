# Agile dan Scrum Methodology
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Rekayasa Perangkat Lunak I
**Code:** 01101
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** agile, scrum, sprint, kanban, user story, product backlog, sprint review

---

## 1. Pendahuluan

```
AGILE METHODOLOGY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LATAR BELAKANG:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  MASALAH DENGAN TRADITIONAL (WATERFALL):                        │   │
│  │  • Requirements berubah setelah project dimulai                 │   │
│  │  • Feedback dari customer terlambat                            │   │
│  │  • Dokumentasi berlebihan                                       │   │
│  │  • Kaku, tidak adaptif                                         │   │
│  │                                                                  │   │
│  │          ┌──────────────────────────────────────────┐           │   │
│  │          │                                          │           │   │
│  │          │   "Responding to change over            │           │   │
│  │          │    following a plan"                     │           │   │
│  │          │                                          │           │   │
│  │          │   - Agile Manifesto (2001)               │           │   │
│  │          │                                          │           │   │
│  │          └──────────────────────────────────────────┘           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  THE AGILE MANIFESTO (2001):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "We are uncovering better ways of developing software         │   │
│  │   by doing it and helping others do it."                        │   │
│  │                                                                  │   │
│  │  4 VALUES:                                                      │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                                                          │   │   │
│  │  │  1. INDIVIDUALS & INTERACTIONS    over processes & tools │   │   │
│  │  │                                                          │   │   │
│  │  │  2. WORKING SOFTWARE              over comprehensive    │   │   │
│  │  │                                       documentation      │   │   │
│  │  │                                                          │   │   │
│  │  │  3. CUSTOMER COLLABORATION        over contract         │   │   │
│  │  │                                       negotiation        │   │   │
│  │  │                                                          │   │   │
│  │  │  4. RESPONDING TO CHANGE          over following a plan │   │   │
│  │  │                                                          │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  "While there is value in items on the right,                  │   │
│  │   we value the items on the LEFT more."                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami prinsip-prinsip Agile                                     │
│  • Menguasai framework Scrum                                          │
│  • Mengenal Kanban dan metodologi Agile lainnya                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 12 Prinsip Agile

```
12 PRINSIP AGILE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CUSTOMER SATISFACTION                                       │   │
│  │     Prioritas tertinggi adalah memuaskan customer melalui      │   │
│  │     delivery software yang bernilai secara early & continuous  │   │
│  │                                                                  │   │
│  │  2. WELCOME CHANGING REQUIREMENTS                               │   │
│  │     Terima perubahan requirements, bahkan di akhir development │   │
│  │                                                                  │   │
│  │  3. DELIVER WORKING SOFTWARE FREQUENTLY                        │   │
│  │     Deliver dalam hitungan minggu, bukan bulan                 │   │
│  │                                                                  │   │
│  │  4. BUSINESS & DEVELOPERS WORK TOGETHER                        │   │
│  │     Kolaborasi harian antara business people dan developers   │   │
│  │                                                                  │   │
│  │  5. MOTIVATED INDIVIDUALS                                       │   │
│  │     Bangun project dengan individu yang termotivasi            │   │
│  │     Berikan environment dan support yang mereka butuhkan       │   │
│  │                                                                  │   │
│  │  6. FACE-TO-FACE CONVERSATION                                   │   │
│  │     Metode komunikasi paling efektif adalah tatap muka        │   │
│  │                                                                  │   │
│  │  7. WORKING SOFTWARE = MEASURE OF PROGRESS                     │   │
│  │     Software yang berfungsi adalah ukuran utama progress      │   │
│  │                                                                  │   │
│  │  8. SUSTAINABLE DEVELOPMENT                                     │   │
│  │     Pace yang bisa dipertahankan indefinitely                  │   │
│  │                                                                  │   │
│  │  9. TECHNICAL EXCELLENCE                                        │   │
│  │     Perhatian kontinyu terhadap excellence dan good design    │   │
│  │                                                                  │   │
│  │  10. SIMPLICITY                                                 │   │
│  │      Maksimalkan pekerjaan yang TIDAK dilakukan               │   │
│  │                                                                  │   │
│  │  11. SELF-ORGANIZING TEAMS                                      │   │
│  │      Arsitektur, requirements, dan design terbaik muncul      │   │
│  │      dari tim yang self-organizing                             │   │
│  │                                                                  │   │
│  │  12. REFLECT AND ADJUST                                         │   │
│  │      Tim secara regular merefleksi cara menjadi lebih efektif │   │
│  │      dan menyesuaikan behavior-nya                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Agile Frameworks

```
AGILE FRAMEWORKS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  AGILE = MINDSET, bukan metodologi spesifik                            │
│  Ada berbagai FRAMEWORK yang mengimplementasikan Agile:                │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                      AGILE UMBRELLA                             │   │
│  │                            │                                    │   │
│  │     ┌──────────┬───────────┼───────────┬──────────┐            │   │
│  │     │          │           │           │          │            │   │
│  │     ▼          ▼           ▼           ▼          ▼            │   │
│  │  ┌──────┐ ┌────────┐ ┌─────────┐ ┌────────┐ ┌────────┐        │   │
│  │  │Scrum │ │ Kanban │ │   XP    │ │  Lean  │ │Crystal │        │   │
│  │  └──────┘ └────────┘ └─────────┘ └────────┘ └────────┘        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POPULARITAS:                                                           │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Framework      │  Usage   │  Karakteristik                   │    │
│  │─────────────────┼──────────┼──────────────────────────────────│    │
│  │  Scrum          │  ~58%    │  Iterative, time-boxed sprints   │    │
│  │  Kanban         │  ~12%    │  Flow-based, visual board        │    │
│  │  Scrumban       │  ~10%    │  Hybrid Scrum + Kanban           │    │
│  │  XP             │  ~5%     │  Technical practices focused     │    │
│  │  Lean           │  ~5%     │  Eliminate waste                 │    │
│  │  SAFe           │  ~10%    │  Enterprise-scale Agile          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  * Data berdasarkan State of Agile Report                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Scrum Framework

```
SCRUM FRAMEWORK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SCRUM?                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Framework untuk developing, delivering, dan sustaining       │   │
│  │   complex products secara iterative dan incremental"            │   │
│  │                                                                  │   │
│  │  Dikembangkan oleh: Ken Schwaber & Jeff Sutherland (1995)      │   │
│  │                                                                  │   │
│  │  Karakteristik:                                                 │   │
│  │  • Lightweight                                                  │   │
│  │  • Simple to understand                                        │   │
│  │  • Difficult to master                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SCRUM OVERVIEW:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────┐                                                │   │
│  │  │   Product   │                                                │   │
│  │  │   Backlog   │                                                │   │
│  │  └──────┬──────┘                                                │   │
│  │         │                                                       │   │
│  │         ▼             SPRINT (1-4 weeks)                       │   │
│  │  ┌─────────────┐    ┌───────────────────────────────────────┐  │   │
│  │  │   Sprint    │───►│ ┌─────┐ ┌─────┐ ┌─────┐     ┌─────┐ │  │   │
│  │  │   Planning  │    │ │Daily│ │Daily│ │Daily│ ... │Daily│ │  │   │
│  │  └─────────────┘    │ │Scrum│ │Scrum│ │Scrum│     │Scrum│ │  │   │
│  │                     │ └─────┘ └─────┘ └─────┘     └─────┘ │  │   │
│  │                     └────────────────────────────┬────────┘  │   │
│  │                                                  │            │   │
│  │                                                  ▼            │   │
│  │  ┌─────────────────────────────────────────────────────────┐  │   │
│  │  │                                                          │  │   │
│  │  │  Sprint Review  ──►  Sprint Retrospective               │  │   │
│  │  │                                                          │  │   │
│  │  └───────────────────────────┬─────────────────────────────┘  │   │
│  │                              │                                │   │
│  │                              ▼                                │   │
│  │                      ┌─────────────┐                         │   │
│  │                      │ Potentially │                         │   │
│  │                      │  Shippable  │                         │   │
│  │                      │  Increment  │                         │   │
│  │                      └─────────────┘                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Scrum Roles

```
SCRUM ROLES (SCRUM TEAM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TIM SCRUM (3-9 orang):                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PRODUCT OWNER (PO)                                          │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                             ││   │
│  │  │  "Voice of the customer"                                   ││   │
│  │  │                                                             ││   │
│  │  │  Tanggung Jawab:                                           ││   │
│  │  │  • Mendefinisikan dan memprioritaskan Product Backlog      ││   │
│  │  │  • Memastikan value dari pekerjaan tim                     ││   │
│  │  │  • Menerima atau menolak work results                      ││   │
│  │  │  • Menjadi satu-satunya sumber requirements                ││   │
│  │  │                                                             ││   │
│  │  │  BUKAN: Manager, Boss, atau Product Manager tradisional   ││   │
│  │  │                                                             ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  2. SCRUM MASTER (SM)                                           │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                             ││   │
│  │  │  "Servant-leader untuk tim"                                ││   │
│  │  │                                                             ││   │
│  │  │  Tanggung Jawab:                                           ││   │
│  │  │  • Memastikan Scrum dipahami dan dilaksanakan              ││   │
│  │  │  • Menghapus hambatan (impediments) tim                    ││   │
│  │  │  • Memfasilitasi events (meetings)                         ││   │
│  │  │  • Coaching tim tentang self-organization                  ││   │
│  │  │  • Melindungi tim dari gangguan eksternal                  ││   │
│  │  │                                                             ││   │
│  │  │  BUKAN: Project manager, bos, atau yang mengassign tasks   ││   │
│  │  │                                                             ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  3. DEVELOPMENT TEAM                                            │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                             ││   │
│  │  │  "Self-organizing, cross-functional"                       ││   │
│  │  │                                                             ││   │
│  │  │  Karakteristik:                                            ││   │
│  │  │  • 3-9 orang (ideal: 5-7)                                  ││   │
│  │  │  • Self-organizing (tim decide how to do work)            ││   │
│  │  │  • Cross-functional (punya semua skills)                   ││   │
│  │  │  • Tidak ada sub-teams atau hierarki                       ││   │
│  │  │  • Akuntabilitas adalah milik seluruh tim                  ││   │
│  │  │                                                             ││   │
│  │  │  Anggota: Developer, Tester, Designer, dll (disebut       ││   │
│  │  │           "Developers" dalam Scrum Guide 2020)             ││   │
│  │  │                                                             ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Scrum Artifacts

```
SCRUM ARTIFACTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PRODUCT BACKLOG                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Ordered list of everything yang mungkin dibutuhkan           │   │
│  │   dalam produk"                                                 │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │ Priority │ Item                            │ Estimate   │   │   │
│  │  ├──────────┼─────────────────────────────────┼────────────┤   │   │
│  │  │    1     │ User Login                      │   5 pts    │   │   │
│  │  │    2     │ Product Catalog                 │   8 pts    │   │   │
│  │  │    3     │ Shopping Cart                   │  13 pts    │   │   │
│  │  │    4     │ Checkout Process                │  21 pts    │   │   │
│  │  │    5     │ User Profile                    │   5 pts    │   │   │
│  │  │    6     │ Order History                   │   3 pts    │   │   │
│  │  │   ...    │ ...                             │   ...      │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  • Dikelola oleh Product Owner                                 │   │
│  │  • Living document (terus berevolusi)                          │   │
│  │  • Item di atas = lebih detail, lebih prioritas               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SPRINT BACKLOG                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Set of Product Backlog items yang dipilih untuk Sprint,     │   │
│  │   plus rencana untuk deliver-nya"                               │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │              SPRINT 5 - Sprint Backlog                  │   │   │
│  │  ├─────────────────────────────────────────────────────────┤   │   │
│  │  │ User Story: Login Feature (5 pts)                       │   │   │
│  │  │   ☐ Create login form UI        (2 hrs)                │   │   │
│  │  │   ☑ Implement authentication    (4 hrs)                │   │   │
│  │  │   ☐ Add password validation     (2 hrs)                │   │   │
│  │  │   ☐ Write unit tests            (2 hrs)                │   │   │
│  │  │                                                          │   │   │
│  │  │ User Story: Product Catalog (8 pts)                     │   │   │
│  │  │   ☐ Design product card         (3 hrs)                │   │   │
│  │  │   ☐ Create API endpoint         (4 hrs)                │   │   │
│  │  │   ☐ Implement search            (4 hrs)                │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  • Dikelola oleh Development Team                              │   │
│  │  • Commitment untuk Sprint                                     │   │
│  │  • Dapat di-update selama Sprint (scope tetap)                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. INCREMENT                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Sum of all Product Backlog items completed during Sprint    │   │
│  │   + value of increments dari semua Sprint sebelumnya"          │   │
│  │                                                                  │   │
│  │  • Harus USABLE dan memenuhi Definition of Done               │   │
│  │  • Potentially Shippable Product (bisa di-release)            │   │
│  │  • Keputusan release tetap di PO                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Scrum Events

```
SCRUM EVENTS (CEREMONIES)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SPRINT                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Time-box 1-4 minggu dimana Increment dibuat"                 │   │
│  │                                                                  │   │
│  │  • Durasi fixed (biasanya 2 minggu)                            │   │
│  │  • Sprint Goal tidak boleh diubah                              │   │
│  │  • Scope dapat di-negotiate dengan PO                         │   │
│  │  • Sprint baru dimulai segera setelah Sprint sebelumnya       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SPRINT PLANNING                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Merencanakan pekerjaan untuk Sprint"                         │   │
│  │                                                                  │   │
│  │  Durasi   : Max 8 jam (untuk Sprint 1 bulan)                   │   │
│  │  Peserta  : Scrum Team lengkap                                 │   │
│  │                                                                  │   │
│  │  Output:                                                        │   │
│  │  • Sprint Goal (objective Sprint)                              │   │
│  │  • Sprint Backlog (items + rencana)                            │   │
│  │                                                                  │   │
│  │  2 Pertanyaan:                                                  │   │
│  │  1. WHAT: Apa yang bisa di-deliver di Sprint ini?             │   │
│  │  2. HOW: Bagaimana pekerjaan akan dilakukan?                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. DAILY SCRUM (Daily Standup)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "15-menit meeting untuk sinkronisasi"                         │   │
│  │                                                                  │   │
│  │  Durasi   : Max 15 menit                                       │   │
│  │  Waktu    : Sama setiap hari                                   │   │
│  │  Peserta  : Development Team (PO/SM optional)                  │   │
│  │                                                                  │   │
│  │  3 Pertanyaan (traditional):                                   │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  1. Apa yang saya kerjakan KEMARIN?                    │    │   │
│  │  │  2. Apa yang akan saya kerjakan HARI INI?              │    │   │
│  │  │  3. Apakah ada HAMBATAN?                               │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Fokus: Progress menuju Sprint Goal                            │   │
│  │  BUKAN: Status report ke manager                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. SPRINT REVIEW                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Demo hasil Sprint kepada stakeholders"                       │   │
│  │                                                                  │   │
│  │  Durasi   : Max 4 jam (untuk Sprint 1 bulan)                   │   │
│  │  Peserta  : Scrum Team + Stakeholders                          │   │
│  │                                                                  │   │
│  │  Aktivitas:                                                     │   │
│  │  • PO menjelaskan apa yang Done dan Not Done                  │   │
│  │  • Tim demo working software                                   │   │
│  │  • Stakeholders memberikan feedback                           │   │
│  │  • Diskusi adaptasi Product Backlog                           │   │
│  │                                                                  │   │
│  │  BUKAN: Presentasi PowerPoint                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. SPRINT RETROSPECTIVE                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Tim merefleksi dan improve proses kerja"                     │   │
│  │                                                                  │   │
│  │  Durasi   : Max 3 jam (untuk Sprint 1 bulan)                   │   │
│  │  Peserta  : Scrum Team saja (internal)                         │   │
│  │                                                                  │   │
│  │  3 Pertanyaan:                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  1. Apa yang BERJALAN BAIK?                            │    │   │
│  │  │  2. Apa yang BISA DIPERBAIKI?                          │    │   │
│  │  │  3. Apa yang akan kita LAKUKAN berbeda?                │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Output: Action items untuk Sprint berikutnya                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. User Stories

```
USER STORIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU USER STORY?                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Deskripsi singkat kebutuhan dari perspektif END USER"        │   │
│  │                                                                  │   │
│  │  FORMAT:                                                        │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │                                                         │    │   │
│  │  │  "As a [ROLE],                                         │    │   │
│  │  │   I want [FEATURE],                                    │    │   │
│  │  │   so that [BENEFIT]"                                   │    │   │
│  │  │                                                         │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  CONTOH:                                                        │   │
│  │  • "As a customer, I want to search products by category,     │   │
│  │    so that I can find items faster"                            │   │
│  │                                                                  │   │
│  │  • "As an admin, I want to view sales report,                 │   │
│  │    so that I can track business performance"                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INVEST CRITERIA (Good User Story):                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  I - Independent  : Story dapat dikerjakan sendiri            │   │
│  │  N - Negotiable   : Detail bisa didiskusikan                  │   │
│  │  V - Valuable     : Memberikan value ke user/business         │   │
│  │  E - Estimable    : Dapat di-estimasi effort-nya              │   │
│  │  S - Small        : Cukup kecil untuk satu Sprint             │   │
│  │  T - Testable     : Ada acceptance criteria yang jelas        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ACCEPTANCE CRITERIA:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  User Story: Search Products                                   │   │
│  │                                                                  │   │
│  │  Acceptance Criteria:                                          │   │
│  │  • GIVEN I am on the homepage                                  │   │
│  │    WHEN I enter "laptop" in search box                        │   │
│  │    THEN I see all products containing "laptop"                │   │
│  │                                                                  │   │
│  │  • GIVEN I search for non-existent product                    │   │
│  │    WHEN results are empty                                      │   │
│  │    THEN I see "No products found" message                     │   │
│  │                                                                  │   │
│  │  • GIVEN I search with special characters                     │   │
│  │    THEN they are properly escaped                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Estimation & Velocity

```
ESTIMATION & VELOCITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STORY POINTS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Unit relatif untuk mengukur EFFORT/COMPLEXITY"               │   │
│  │                                                                  │   │
│  │  FIBONACCI SEQUENCE (paling umum):                             │   │
│  │  1, 2, 3, 5, 8, 13, 21, 34...                                  │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │ Points │ Kompleksitas             │ Contoh            │    │   │
│  │  │────────┼──────────────────────────┼───────────────────│    │   │
│  │  │   1    │ Sangat sederhana         │ Fix typo          │    │   │
│  │  │   2    │ Sederhana                │ Add field         │    │   │
│  │  │   3    │ Sedikit kompleks         │ Simple CRUD       │    │   │
│  │  │   5    │ Medium                   │ New feature       │    │   │
│  │  │   8    │ Kompleks                 │ Integration       │    │   │
│  │  │  13    │ Sangat kompleks          │ Major feature     │    │   │
│  │  │  21+   │ Terlalu besar (split!)   │ Epic             │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PLANNING POKER:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Teknik estimasi dengan voting:                                │   │
│  │                                                                  │   │
│  │  1. PO membaca User Story                                      │   │
│  │  2. Tim berdiskusi                                             │   │
│  │  3. Setiap anggota pilih kartu (secretly)                     │   │
│  │  4. Reveal serentak                                            │   │
│  │  5. Diskusi jika ada perbedaan besar                          │   │
│  │  6. Vote ulang sampai konsensus                               │   │
│  │                                                                  │   │
│  │  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐                      │   │
│  │  │  1  │ │  2  │ │  3  │ │  5  │ │  8  │  ...                 │   │
│  │  └─────┘ └─────┘ └─────┘ └─────┘ └─────┘                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VELOCITY:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Jumlah Story Points yang completed dalam satu Sprint"        │   │
│  │                                                                  │   │
│  │  Sprint 1: 20 pts    ┃                                         │   │
│  │  Sprint 2: 25 pts    ┃███████████████████████████              │   │
│  │  Sprint 3: 22 pts    ┃█████████████████████████                │   │
│  │  Sprint 4: 28 pts    ┃██████████████████████████████           │   │
│  │  ────────────────    ┃                                         │   │
│  │  Average: ~24 pts    ┃     Average Velocity Line               │   │
│  │                                                                  │   │
│  │  Digunakan untuk:                                               │   │
│  │  • Memprediksi delivery date                                   │   │
│  │  • Planning Sprint capacity                                    │   │
│  │  • BUKAN untuk membandingkan antar tim!                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Kanban

```
KANBAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU KANBAN?                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Metode visual untuk mengelola workflow dengan membatasi      │   │
│  │   Work-In-Progress (WIP)"                                       │   │
│  │                                                                  │   │
│  │  Asal: Toyota Production System (Lean Manufacturing)          │   │
│  │  "Kanban" = "signboard" dalam bahasa Jepang                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KANBAN BOARD:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────┬──────────┬──────────┬──────────┬─────────┐        │   │
│  │  │ BACKLOG │ TO DO    │ DOING    │ REVIEW   │  DONE   │        │   │
│  │  │         │ (WIP: 3) │ (WIP: 2) │ (WIP: 2) │         │        │   │
│  │  ├─────────┼──────────┼──────────┼──────────┼─────────┤        │   │
│  │  │ ┌─────┐ │ ┌─────┐  │ ┌─────┐  │ ┌─────┐  │ ┌─────┐ │        │   │
│  │  │ │Task │ │ │Task │  │ │Task │  │ │Task │  │ │Task │ │        │   │
│  │  │ │  F  │ │ │  D  │  │ │  B  │  │ │  A  │  │ │  X  │ │        │   │
│  │  │ └─────┘ │ └─────┘  │ └─────┘  │ └─────┘  │ └─────┘ │        │   │
│  │  │ ┌─────┐ │ ┌─────┐  │ ┌─────┐  │          │ ┌─────┐ │        │   │
│  │  │ │Task │ │ │Task │  │ │Task │  │          │ │Task │ │        │   │
│  │  │ │  G  │ │ │  E  │  │ │  C  │  │          │ │  Y  │ │        │   │
│  │  │ └─────┘ │ └─────┘  │ └─────┘  │          │ └─────┘ │        │   │
│  │  │ ┌─────┐ │          │          │          │         │        │   │
│  │  │ │Task │ │          │          │          │         │        │   │
│  │  │ │  H  │ │          │          │          │         │        │   │
│  │  │ └─────┘ │          │          │          │         │        │   │
│  │  └─────────┴──────────┴──────────┴──────────┴─────────┘        │   │
│  │                                                                  │   │
│  │  WIP Limit = Work-In-Progress Limit                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PRINSIP KANBAN:                                                        │
│  • Visualize workflow (board)                                         │
│  • Limit Work-In-Progress (WIP limits)                                │
│  • Manage flow (optimize throughput)                                  │
│  • Make policies explicit                                             │
│  • Improve collaboratively                                            │
│                                                                         │
│  SCRUM vs KANBAN:                                                       │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek          │  Scrum           │  Kanban                  │    │
│  │─────────────────┼──────────────────┼──────────────────────────│    │
│  │  Cadence        │  Fixed sprints   │  Continuous flow         │    │
│  │  Roles          │  PO, SM, Dev     │  No prescribed roles     │    │
│  │  Planning       │  Sprint planning │  On-demand               │    │
│  │  Changes        │  After sprint    │  Anytime                 │    │
│  │  WIP            │  Sprint capacity │  WIP limits per column   │    │
│  │  Metrics        │  Velocity        │  Lead time, Cycle time   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  AGILE:                                                                 │
│  • Mindset yang memprioritaskan individuals, working software,        │
│    customer collaboration, dan responding to change                   │
│  • 12 prinsip yang mendukung 4 values                                 │
│                                                                         │
│  SCRUM:                                                                 │
│  • Framework Agile paling populer                                     │
│  • Roles: Product Owner, Scrum Master, Development Team              │
│  • Artifacts: Product Backlog, Sprint Backlog, Increment             │
│  • Events: Sprint, Sprint Planning, Daily Scrum, Review, Retro       │
│                                                                         │
│  USER STORIES:                                                          │
│  • "As a [role], I want [feature], so that [benefit]"                │
│  • INVEST criteria untuk good stories                                 │
│  • Acceptance Criteria dengan format Given-When-Then                  │
│                                                                         │
│  ESTIMATION:                                                            │
│  • Story Points (Fibonacci: 1, 2, 3, 5, 8, 13...)                    │
│  • Planning Poker untuk konsensus                                     │
│  • Velocity = points completed per Sprint                             │
│                                                                         │
│  KANBAN:                                                                │
│  • Visual workflow board                                              │
│  • WIP limits untuk flow optimization                                 │
│  • Continuous flow (tidak ada Sprint)                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Sebutkan 4 nilai (values) dari Agile Manifesto!
   Jelaskan masing-masing dengan contoh!

2. Apa perbedaan peran Product Owner dan Scrum Master?

3. Tuliskan 3 User Stories untuk aplikasi "Food Delivery"
   dengan format yang benar dan acceptance criteria!

4. Jelaskan 5 Scrum Events dan tujuan masing-masing!

5. Tim Anda memiliki velocity rata-rata 25 story points per Sprint.
   Product Backlog memiliki total 200 story points.
   Berapa Sprint yang dibutuhkan untuk menyelesaikan semuanya?

6. Gambarkan Kanban Board untuk workflow development dengan:
   - 5 kolom (Backlog, To Do, In Progress, Review, Done)
   - Tentukan WIP limit yang reasonable

7. Apa perbedaan Scrum dan Kanban? Kapan menggunakan masing-masing?

8. Lakukan Planning Poker untuk estimate User Story berikut:
   "As a user, I want to reset my password via email"
   Jelaskan alasan estimasi Anda!
```

---

## 13. Referensi

1. Schwaber, K. & Sutherland, J. - The Scrum Guide
2. Beck, K. et al. - Agile Manifesto (agilemanifesto.org)
3. Cohn, M. - User Stories Applied
4. Anderson, D. - Kanban: Successful Evolutionary Change
5. State of Agile Report - Digital.ai

---

## 14. Topik Selanjutnya

**Software Testing Fundamentals**
- Jenis-jenis Testing
- Test Planning
- Test Case Design
