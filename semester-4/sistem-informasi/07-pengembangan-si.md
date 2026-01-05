# Metodologi Pengembangan Sistem Informasi
**Persona:** Dr. Ir. Dewi Kartika, M.M., M.T.
**Mata Kuliah:** Sistem Informasi
**Code:** 00009
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** SDLC, waterfall, agile, scrum, prototyping, spiral, RAD, iterative

---

## 1. Pendahuluan

```
METODOLOGI PENGEMBANGAN SI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA PERLU METODOLOGI?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Tanpa metodologi:                                              │   │
│  │  • Proyek tidak terstruktur                                    │   │
│  │  • Sulit mengontrol progress                                   │   │
│  │  • Risiko kegagalan tinggi                                     │   │
│  │  • Biaya membengkak                                            │   │
│  │                                                                  │   │
│  │  Dengan metodologi:                                             │   │
│  │  • Framework yang jelas                                         │   │
│  │  • Milestones terukur                                          │   │
│  │  • Risiko terkontrol                                           │   │
│  │  • Kualitas terjaga                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SDLC (Systems Development Life Cycle):                                 │
│  Framework yang mendefinisikan tahapan dalam pengembangan SI           │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami tahapan SDLC                                              │
│  • Mengenal berbagai metodologi pengembangan                          │
│  • Memilih metodologi yang tepat                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Tahapan SDLC

```
TAHAPAN SDLC

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TAHAPAN UMUM:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PLANNING                                                    │   │
│  │     │   • Identifikasi masalah/peluang                         │   │
│  │     │   • Feasibility study                                    │   │
│  │     │   • Project plan                                          │   │
│  │     ▼                                                           │   │
│  │  2. ANALYSIS                                                    │   │
│  │     │   • Requirements gathering                               │   │
│  │     │   • Current system study                                 │   │
│  │     │   • Requirements specification                           │   │
│  │     ▼                                                           │   │
│  │  3. DESIGN                                                      │   │
│  │     │   • System architecture                                  │   │
│  │     │   • Database design                                      │   │
│  │     │   • Interface design                                     │   │
│  │     ▼                                                           │   │
│  │  4. DEVELOPMENT/IMPLEMENTATION                                  │   │
│  │     │   • Coding                                                │   │
│  │     │   • Unit testing                                          │   │
│  │     │   • Integration                                           │   │
│  │     ▼                                                           │   │
│  │  5. TESTING                                                     │   │
│  │     │   • System testing                                       │   │
│  │     │   • User acceptance testing (UAT)                        │   │
│  │     │   • Bug fixing                                            │   │
│  │     ▼                                                           │   │
│  │  6. DEPLOYMENT                                                  │   │
│  │     │   • Installation                                          │   │
│  │     │   • Data migration                                        │   │
│  │     │   • Training                                              │   │
│  │     ▼                                                           │   │
│  │  7. MAINTENANCE                                                 │   │
│  │         • Bug fixes                                             │   │
│  │         • Updates                                               │   │
│  │         • Enhancements                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Waterfall Model

```
WATERFALL MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  • Sequential (berurutan)                                              │
│  • Setiap tahap harus selesai sebelum lanjut ke tahap berikutnya      │
│  • Dokumentasi lengkap di setiap tahap                                │
│                                                                         │
│  DIAGRAM:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────┐                                               │   │
│  │  │  Requirements│                                               │   │
│  │  └──────┬───────┘                                               │   │
│  │         │                                                        │   │
│  │         ▼                                                        │   │
│  │      ┌──────────────┐                                           │   │
│  │      │    Design    │                                           │   │
│  │      └──────┬───────┘                                           │   │
│  │             │                                                    │   │
│  │             ▼                                                    │   │
│  │          ┌──────────────┐                                       │   │
│  │          │Implementation│                                       │   │
│  │          └──────┬───────┘                                       │   │
│  │                 │                                                │   │
│  │                 ▼                                                │   │
│  │              ┌──────────────┐                                   │   │
│  │              │   Testing    │                                   │   │
│  │              └──────┬───────┘                                   │   │
│  │                     │                                            │   │
│  │                     ▼                                            │   │
│  │                  ┌──────────────┐                               │   │
│  │                  │  Deployment  │                               │   │
│  │                  └──────┬───────┘                               │   │
│  │                         │                                        │   │
│  │                         ▼                                        │   │
│  │                      ┌──────────────┐                           │   │
│  │                      │ Maintenance  │                           │   │
│  │                      └──────────────┘                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN:                           KEKURANGAN:                      │
│  ┌─────────────────────────┐         ┌─────────────────────────┐      │
│  │ • Mudah dipahami        │         │ • Tidak fleksibel       │      │
│  │ • Struktur jelas        │         │ • Sulit kembali         │      │
│  │ • Dokumentasi lengkap   │         │ • Late testing          │      │
│  │ • Milestones jelas      │         │ • User tidak terlibat   │      │
│  └─────────────────────────┘         │   sampai akhir          │      │
│                                       └─────────────────────────┘      │
│                                                                         │
│  COCOK UNTUK:                                                           │
│  • Requirements jelas dan stabil                                       │
│  • Proyek kecil-menengah                                               │
│  • Teknologi yang sudah familiar                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. V-Model

```
V-MODEL (Verification & Validation)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  • Extension dari Waterfall                                            │
│  • Setiap tahap development punya tahap testing yang sesuai           │
│  • Testing direncanakan sejak awal                                    │
│                                                                         │
│  DIAGRAM:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Requirements ─────────────────────────────── Acceptance Testing │   │
│  │       │                                              ↑           │   │
│  │       ▼                                              │           │   │
│  │    System Design ──────────────────────── System Testing         │   │
│  │         │                                       ↑                │   │
│  │         ▼                                       │                │   │
│  │      Architecture ─────────────── Integration Testing            │   │
│  │           │                              ↑                       │   │
│  │           ▼                              │                       │   │
│  │        Module Design ────────── Unit Testing                     │   │
│  │              │                      ↑                            │   │
│  │              ▼                      │                            │   │
│  │           ┌────────────────────────────┐                        │   │
│  │           │         CODING             │                        │   │
│  │           └────────────────────────────┘                        │   │
│  │                                                                  │   │
│  │  VERIFICATION (Left side):  VALIDATION (Right side):           │   │
│  │  "Are we building the       "Are we building the               │   │
│  │   product RIGHT?"            RIGHT product?"                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN:                           KEKURANGAN:                      │
│  ┌─────────────────────────┐         ┌─────────────────────────┐      │
│  │ • Testing terencana     │         │ • Tetap sequential      │      │
│  │ • Defect ditemukan dini │         │ • Sama rigidnya dengan  │      │
│  │ • Quality terjaga       │         │   Waterfall             │      │
│  └─────────────────────────┘         └─────────────────────────┘      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Prototyping Model

```
PROTOTYPING MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  • Membuat prototype (model awal) untuk validasi requirements          │
│  • User dapat melihat dan memberikan feedback sebelum development     │
│  • Iterative refinement                                                │
│                                                                         │
│  DIAGRAM:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────────────┐                                              │   │
│  │  │   Gather      │                                              │   │
│  │  │ Requirements  │                                              │   │
│  │  └───────┬───────┘                                              │   │
│  │          │                                                       │   │
│  │          ▼                                                       │   │
│  │  ┌───────────────┐                                              │   │
│  │  │    Build      │                                              │   │
│  │  │  Prototype    │◄─────────────────────────┐                  │   │
│  │  └───────┬───────┘                          │                  │   │
│  │          │                                   │                  │   │
│  │          ▼                                   │                  │   │
│  │  ┌───────────────┐                          │                  │   │
│  │  │    User       │                          │                  │   │
│  │  │   Evaluate    │                          │ Refine           │   │
│  │  └───────┬───────┘                          │                  │   │
│  │          │                                   │                  │   │
│  │          ▼                                   │                  │   │
│  │       ◇────────────────────────────────────►│                  │   │
│  │      ╱ OK? ╲  No (need changes)             │                  │   │
│  │     ◇───────◇                                                   │   │
│  │          │ Yes                                                  │   │
│  │          ▼                                                       │   │
│  │  ┌───────────────┐                                              │   │
│  │  │   Build       │                                              │   │
│  │  │ Final System  │                                              │   │
│  │  └───────────────┘                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS PROTOTYPE:                                                       │
│  • Throwaway: Prototype dibuang, buat ulang dari awal                 │
│  • Evolutionary: Prototype dikembangkan menjadi sistem final          │
│                                                                         │
│  KELEBIHAN:                           KEKURANGAN:                      │
│  ┌─────────────────────────┐         ┌─────────────────────────┐      │
│  │ • User terlibat aktif   │         │ • User pikir prototype  │      │
│  │ • Requirements jelas    │         │   sudah final           │      │
│  │ • Reduce risk           │         │ • Scope creep           │      │
│  │ • Early feedback        │         │ • Poor documentation    │      │
│  └─────────────────────────┘         └─────────────────────────┘      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Spiral Model

```
SPIRAL MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  • Risk-driven approach                                                │
│  • Kombinasi Waterfall + Prototyping                                   │
│  • Iterasi berulang (spiral)                                           │
│  • Setiap iterasi: Plan → Risk Analysis → Engineering → Evaluation    │
│                                                                         │
│  DIAGRAM:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              DETERMINE              IDENTIFY &                  │   │
│  │              OBJECTIVES             RESOLVE RISKS               │   │
│  │                  │                      │                       │   │
│  │                  │                      │                       │   │
│  │       ─────────────────────────────────────────                │   │
│  │           ╲                         ╱                           │   │
│  │              ╲    ╭────────╮    ╱                              │   │
│  │                 ╲ │        │ ╱                                 │   │
│  │                   │ START  │                                    │   │
│  │                 ╱ │        │ ╲                                 │   │
│  │              ╱    ╰────────╯    ╲                              │   │
│  │           ╱                         ╲                           │   │
│  │       ─────────────────────────────────────────                │   │
│  │                  │                      │                       │   │
│  │                  │                      │                       │   │
│  │              PLAN NEXT               DEVELOP &                  │   │
│  │              ITERATION               TEST                       │   │
│  │                                                                  │   │
│  │  Setiap spiral:                                                 │   │
│  │  1. Determine objectives, alternatives, constraints            │   │
│  │  2. Identify and resolve risks                                 │   │
│  │  3. Develop and test                                           │   │
│  │  4. Plan next iteration                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KELEBIHAN:                           KEKURANGAN:                      │
│  ┌─────────────────────────┐         ┌─────────────────────────┐      │
│  │ • Risk management       │         │ • Kompleks              │      │
│  │ • Fleksibel             │         │ • Butuh expertise       │      │
│  │ • Early prototypes      │         │ • Costly                │      │
│  │ • Cocok proyek besar    │         │ • Risk analysis skill   │      │
│  └─────────────────────────┘         └─────────────────────────┘      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Agile Methodology

```
AGILE METHODOLOGY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  AGILE MANIFESTO (2001):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  We value:                                                      │   │
│  │                                                                  │   │
│  │  INDIVIDUALS & INTERACTIONS   over   Processes and tools       │   │
│  │  WORKING SOFTWARE             over   Comprehensive docs        │   │
│  │  CUSTOMER COLLABORATION       over   Contract negotiation      │   │
│  │  RESPONDING TO CHANGE         over   Following a plan          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PRINSIP AGILE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Deliver working software frequently                        │   │
│  │  2. Welcome changing requirements                              │   │
│  │  3. Business and developers work together                      │   │
│  │  4. Build projects around motivated individuals                │   │
│  │  5. Face-to-face conversation                                  │   │
│  │  6. Working software is the primary measure of progress        │   │
│  │  7. Sustainable development pace                               │   │
│  │  8. Technical excellence                                        │   │
│  │  9. Simplicity                                                  │   │
│  │  10. Self-organizing teams                                     │   │
│  │  11. Regular reflection and adjustment                         │   │
│  │  12. Satisfy customer through early and continuous delivery    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AGILE FRAMEWORKS:                                                      │
│  • Scrum                                                               │
│  • Kanban                                                              │
│  • Extreme Programming (XP)                                            │
│  • Lean Software Development                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Scrum Framework

```
SCRUM FRAMEWORK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SCRUM ROLES:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PRODUCT OWNER:                                                 │   │
│  │  • Menentukan apa yang dibangun                                │   │
│  │  • Prioritas Product Backlog                                   │   │
│  │  • Mewakili stakeholder                                        │   │
│  │                                                                  │   │
│  │  SCRUM MASTER:                                                  │   │
│  │  • Fasilitator tim                                             │   │
│  │  • Memastikan Scrum berjalan                                   │   │
│  │  • Menghilangkan hambatan                                      │   │
│  │                                                                  │   │
│  │  DEVELOPMENT TEAM:                                              │   │
│  │  • Self-organizing (3-9 orang)                                 │   │
│  │  • Cross-functional                                            │   │
│  │  • Membangun product increment                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SCRUM PROCESS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┐    ┌───────────┐    ┌────────────────────────┐   │   │
│  │  │ PRODUCT  │    │  SPRINT   │    │        SPRINT          │   │   │
│  │  │ BACKLOG  │───►│  BACKLOG  │───►│      (1-4 weeks)       │   │   │
│  │  └──────────┘    └───────────┘    │                        │   │   │
│  │                                    │  ┌────────────────┐   │   │   │
│  │                                    │  │ Daily Standup  │   │   │   │
│  │                                    │  │  (15 min max)  │   │   │   │
│  │                                    │  └────────────────┘   │   │   │
│  │                                    │                        │   │   │
│  │                                    └────────────┬───────────┘   │   │
│  │                                                 │               │   │
│  │                                                 ▼               │   │
│  │   ┌────────────────┐                  ┌────────────────┐       │   │
│  │   │    Sprint      │◄─────────────────│   PRODUCT      │       │   │
│  │   │ Retrospective  │                  │   INCREMENT    │       │   │
│  │   └────────────────┘                  └────────────────┘       │   │
│  │           │                                   │                 │   │
│  │           └───────────────────────────────────┘                 │   │
│  │                    Sprint Review                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SCRUM EVENTS:                                                          │
│  • Sprint Planning: Rencanakan sprint                                 │
│  • Daily Standup: Progress harian (15 menit)                         │
│  • Sprint Review: Demo hasil sprint ke stakeholder                    │
│  • Sprint Retrospective: Refleksi dan improvement                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Kanban

```
KANBAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  • Visual workflow management                                          │
│  • Continuous flow (tidak ada sprint)                                  │
│  • Limit Work In Progress (WIP)                                        │
│  • Pull system                                                         │
│                                                                         │
│  KANBAN BOARD:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┬──────────┬──────────┬──────────┬──────────┐      │   │
│  │  │ BACKLOG  │   TODO   │   DEV    │  TESTING │   DONE   │      │   │
│  │  │          │  (WIP:3) │  (WIP:2) │  (WIP:2) │          │      │   │
│  │  ├──────────┼──────────┼──────────┼──────────┼──────────┤      │   │
│  │  │          │          │          │          │          │      │   │
│  │  │ ┌──────┐ │ ┌──────┐ │ ┌──────┐ │ ┌──────┐ │ ┌──────┐ │      │   │
│  │  │ │Task 8│ │ │Task 5│ │ │Task 3│ │ │Task 2│ │ │Task 1│ │      │   │
│  │  │ └──────┘ │ └──────┘ │ └──────┘ │ └──────┘ │ └──────┘ │      │   │
│  │  │          │          │          │          │          │      │   │
│  │  │ ┌──────┐ │ ┌──────┐ │ ┌──────┐ │          │          │      │   │
│  │  │ │Task 9│ │ │Task 6│ │ │Task 4│ │          │          │      │   │
│  │  │ └──────┘ │ └──────┘ │ └──────┘ │          │          │      │   │
│  │  │          │          │          │          │          │      │   │
│  │  │ ┌──────┐ │ ┌──────┐ │          │          │          │      │   │
│  │  │ │Task10│ │ │Task 7│ │          │          │          │      │   │
│  │  │ └──────┘ │ └──────┘ │          │          │          │      │   │
│  │  │          │          │          │          │          │      │   │
│  │  └──────────┴──────────┴──────────┴──────────┴──────────┘      │   │
│  │                                                                  │   │
│  │  WIP limit = Work In Progress limit (max items per column)      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PRINSIP KANBAN:                                                        │
│  1. Visualize workflow                                                 │
│  2. Limit WIP                                                          │
│  3. Manage flow                                                        │
│  4. Make policies explicit                                             │
│  5. Implement feedback loops                                           │
│  6. Improve collaboratively                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Perbandingan Metodologi

```
PERBANDINGAN METODOLOGI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek        │ Waterfall   │ Agile       │ Spiral            │    │
│  │  ─────────────┼─────────────┼─────────────┼───────────────────│    │
│  │  Approach     │ Sequential  │ Iterative   │ Risk-driven       │    │
│  │  ─────────────┼─────────────┼─────────────┼───────────────────│    │
│  │  Flexibility  │ Low         │ High        │ Medium            │    │
│  │  ─────────────┼─────────────┼─────────────┼───────────────────│    │
│  │  Customer     │ Beginning & │ Throughout  │ At risk reviews   │    │
│  │  involvement  │ End         │             │                   │    │
│  │  ─────────────┼─────────────┼─────────────┼───────────────────│    │
│  │  Requirements │ Fixed       │ Evolving    │ Can change        │    │
│  │  ─────────────┼─────────────┼─────────────┼───────────────────│    │
│  │  Documentation│ Heavy       │ Light       │ Moderate          │    │
│  │  ─────────────┼─────────────┼─────────────┼───────────────────│    │
│  │  Testing      │ End phase   │ Continuous  │ Each iteration    │    │
│  │  ─────────────┼─────────────┼─────────────┼───────────────────│    │
│  │  Best for     │ Clear req,  │ Changing    │ Large, high-risk  │    │
│  │               │ stable tech │ req, small  │ projects          │    │
│  │               │             │ teams       │                   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  PEMILIHAN METODOLOGI:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Requirements jelas & stabil?                                   │   │
│  │  └─ Ya → WATERFALL                                              │   │
│  │  └─ Tidak → Lanjut                                              │   │
│  │                                                                  │   │
│  │  Proyek high-risk?                                              │   │
│  │  └─ Ya → SPIRAL                                                 │   │
│  │  └─ Tidak → Lanjut                                              │   │
│  │                                                                  │   │
│  │  Customer ingin terlibat aktif?                                 │   │
│  │  └─ Ya → AGILE/SCRUM                                            │   │
│  │  └─ Tidak → PROTOTYPING                                         │   │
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
│  SDLC menggambarkan tahapan pengembangan sistem:                       │
│  Planning → Analysis → Design → Development → Testing → Deployment    │
│                                                                         │
│  METODOLOGI TRADISIONAL:                                                │
│  • Waterfall: Sequential, dokumentasi lengkap                         │
│  • V-Model: Testing paralel dengan development                        │
│  • Spiral: Risk-driven, iterative                                     │
│  • Prototyping: Validasi dengan prototype                             │
│                                                                         │
│  METODOLOGI AGILE:                                                      │
│  • Iterative, incremental                                              │
│  • Customer collaboration                                              │
│  • Respond to change                                                   │
│  • Working software > documentation                                   │
│                                                                         │
│  AGILE FRAMEWORKS:                                                      │
│  • Scrum: Sprint, roles, ceremonies                                   │
│  • Kanban: Visual board, WIP limits                                   │
│  • XP: Technical practices                                            │
│                                                                         │
│  PEMILIHAN bergantung pada:                                            │
│  • Requirements clarity                                                │
│  • Project size and risk                                               │
│  • Team capability                                                     │
│  • Customer involvement                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan tahapan SDLC!

2. Bandingkan Waterfall dan Agile! Kapan masing-masing digunakan?

3. Apa kelebihan dan kekurangan Prototyping?

4. Jelaskan roles dalam Scrum!

5. Apa yang dimaksud dengan WIP limit dalam Kanban?
```

---

## 13. Referensi

1. Sommerville, I. - Software Engineering
2. Pressman, R.S. - Software Engineering: A Practitioner's Approach

---

## 14. Topik Selanjutnya

**E-Business dan E-Commerce**
- Definisi dan model e-business
- B2B, B2C, C2C
- E-commerce framework
