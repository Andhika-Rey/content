# Pengantar Interaksi Manusia dan Komputer
**Persona:** Dr. Maya Sari, S.Kom., M.T.
**Mata Kuliah:** Interaksi Manusia dan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Foundational
**Keywords:** HCI, human-computer interaction, user interface, usability, user experience, interaction design

---

## 1. Definisi dan Ruang Lingkup IMK

### 1.1 Apa itu Interaksi Manusia dan Komputer?

```
DEFINISI INTERAKSI MANUSIA DAN KOMPUTER (IMK/HCI)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI ACM SIGCHI (1992):                                           │
│  "Human-Computer Interaction adalah disiplin yang berkaitan dengan     │
│   desain, evaluasi, dan implementasi sistem komputer interaktif        │
│   untuk digunakan manusia dan studi tentang fenomena utama             │
│   yang mengelilinginya"                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPONEN UTAMA:                                                        │
│                                                                         │
│       ┌─────────────┐                      ┌─────────────┐             │
│       │   MANUSIA   │◄────────────────────►│  KOMPUTER   │             │
│       │   (User)    │     INTERAKSI        │  (System)   │             │
│       └─────────────┘                      └─────────────┘             │
│             │                                    │                     │
│             │                                    │                     │
│             ▼                                    ▼                     │
│       ┌─────────────┐                      ┌─────────────┐             │
│       │  Kognitif   │                      │  Interface  │             │
│       │  Persepsi   │                      │  Hardware   │             │
│       │  Motorik    │                      │  Software   │             │
│       └─────────────┘                      └─────────────┘             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN UTAMA IMK:                                                     │
│  Menciptakan sistem yang USABLE, USEFUL, dan ENJOYABLE                 │
│                                                                         │
│  • Usable: Mudah dipelajari dan digunakan                             │
│  • Useful: Membantu user mencapai tujuan                              │
│  • Enjoyable: Menyenangkan untuk digunakan                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Sejarah Singkat

```
EVOLUSI INTERAKSI MANUSIA DAN KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1940-1950s: ERA BATCH PROCESSING                                      │
│  ─────────────────────────────────                                     │
│  • Tidak ada interaksi langsung                                        │
│  • Punch cards & paper tape                                            │
│  • User: Programming specialists                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1960-1970s: COMMAND LINE INTERFACE (CLI)                              │
│  ─────────────────────────────────────────                             │
│  • Time-sharing systems                                                │
│  • Text-based interaction                                              │
│  • User harus menghafal commands                                       │
│  • Contoh: UNIX, DOS                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1980s: GRAPHICAL USER INTERFACE (GUI)                                 │
│  ─────────────────────────────────────                                 │
│  • Xerox PARC → Apple Macintosh → Windows                             │
│  • WIMP: Windows, Icons, Menus, Pointers                              │
│  • Direct manipulation                                                 │
│  • Komputer untuk massa                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1990-2000s: WEB & MOBILE ERA                                          │
│  ─────────────────────────────────                                     │
│  • World Wide Web                                                       │
│  • Touch interfaces                                                     │
│  • Smartphones & tablets                                               │
│  • Social computing                                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2010s-NOW: NATURAL & UBIQUITOUS                                       │
│  ─────────────────────────────────                                     │
│  • Voice assistants (Siri, Alexa)                                      │
│  • Gesture & multitouch                                                │
│  • AR/VR interfaces                                                    │
│  • AI-powered interfaces                                               │
│  • Internet of Things (IoT)                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.3 Disiplin Terkait

```
MULTIDISIPLIN IMK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IMK adalah bidang MULTIDISIPLIN yang menggabungkan:                   │
│                                                                         │
│                        ┌─────────────────┐                             │
│                        │      IMK        │                             │
│                        │      /HCI       │                             │
│                        └────────┬────────┘                             │
│                                 │                                       │
│         ┌──────────┬──────────┼──────────┬──────────┐                 │
│         │          │          │          │          │                 │
│         ▼          ▼          ▼          ▼          ▼                 │
│  ┌──────────┐┌──────────┐┌──────────┐┌──────────┐┌──────────┐        │
│  │Computer  ││Cognitive ││ Design   ││Ergonomics││Sociology │        │
│  │ Science  ││Psychology││          ││& Human   ││& Anthro- │        │
│  │          ││          ││          ││ Factors  ││  pology  │        │
│  └──────────┘└──────────┘└──────────┘└──────────┘└──────────┘        │
│       │          │          │          │          │                   │
│       │          │          │          │          │                   │
│   Software   Bagaimana  Estetika  Kemampuan   Konteks                │
│   systems    manusia    & visual  fisik       sosial &               │
│   & coding   berpikir   design    manusia     budaya                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KONTRIBUSI SETIAP DISIPLIN:                                           │
│                                                                         │
│  • Computer Science: Implementasi, algorithms, software engineering    │
│  • Psychology: Mental models, memory, attention, perception            │
│  • Design: Visual design, interaction design, aesthetics              │
│  • Ergonomics: Physical capabilities, fatigue, comfort                │
│  • Social Sciences: Group dynamics, organizational behavior           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Faktor Manusia dalam IMK

### 2.1 Model Pemrosesan Informasi Manusia

```
MODEL PEMROSESAN INFORMASI MANUSIA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INPUT              PROCESSING            OUTPUT                       │
│                                                                         │
│  ┌─────────┐       ┌───────────────┐     ┌─────────────┐              │
│  │ SENSORY │──────►│   COGNITIVE   │────►│   MOTOR     │              │
│  │ SYSTEM  │       │   PROCESSOR   │     │   SYSTEM    │              │
│  └─────────┘       └───────────────┘     └─────────────┘              │
│      │                    │                    │                       │
│      │                    │                    │                       │
│      ▼                    ▼                    ▼                       │
│  • Visual           • Perception         • Hand/finger                │
│  • Auditory         • Memory               movements                   │
│  • Haptic           • Reasoning          • Eye movement               │
│  • Proprioceptive   • Decision           • Voice                      │
│                       making                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MODEL HUMAN PROCESSOR (Card, Moran & Newell, 1983)                   │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────┐       │
│  │                    WORKING MEMORY                          │       │
│  │                    (7 ± 2 chunks)                          │       │
│  │                    Decay: ~7 seconds                       │       │
│  └────────────────────────────────────────────────────────────┘       │
│              ▲                              │                          │
│              │                              ▼                          │
│  ┌───────────────────┐         ┌───────────────────────┐              │
│  │   PERCEPTUAL      │         │     LONG-TERM         │              │
│  │   PROCESSOR       │         │     MEMORY            │              │
│  │   ~100ms cycle    │         │     Unlimited         │              │
│  └───────────────────┘         └───────────────────────┘              │
│              ▲                                                         │
│              │                                                         │
│  ┌───────────────────┐         ┌───────────────────────┐              │
│  │   SENSORY         │         │     MOTOR             │              │
│  │   MEMORY          │────────►│     PROCESSOR         │              │
│  │   ~200ms decay    │         │     ~70ms cycle       │              │
│  └───────────────────┘         └───────────────────────┘              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Persepsi Visual

```
PERSEPSI VISUAL MANUSIA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FIELD OF VIEW:                                                         │
│                                                                         │
│           ┌────────────────────────────────────────┐                   │
│           │         Peripheral Vision              │                   │
│           │         (deteksi gerakan)              │                   │
│           │    ┌──────────────────────┐           │                   │
│           │    │   Parafoveal Zone    │           │                   │
│           │    │   (membaca cepat)    │           │                   │
│           │    │  ┌──────────────┐    │           │                   │
│           │    │  │Foveal Vision │    │           │                   │
│           │    │  │ (detail) 2°  │    │           │                   │
│           │    │  └──────────────┘    │           │                   │
│           │    └──────────────────────┘           │                   │
│           └────────────────────────────────────────┘                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PRINSIP GESTALT:                                                       │
│                                                                         │
│  1. PROXIMITY (Kedekatan)                                              │
│     ○○  ○○  ○○    Objek yang dekat dianggap berkelompok               │
│                                                                         │
│  2. SIMILARITY (Kesamaan)                                              │
│     ○●○●○●       Objek yang mirip dianggap berkelompok                │
│                                                                         │
│  3. CLOSURE (Penutupan)                                                │
│     [   ]        Otak "melengkapi" bentuk yang tidak utuh             │
│                                                                         │
│  4. CONTINUITY (Keberlanjutan)                                         │
│     ───────      Garis cenderung dilihat sebagai kontinu              │
│       ╲                                                                │
│        ╲                                                               │
│                                                                         │
│  5. FIGURE/GROUND (Figur/Latar)                                        │
│     Otak memisahkan objek dari background                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IMPLIKASI UNTUK UI DESIGN:                                            │
│  • Gunakan proximity untuk grup informasi terkait                      │
│  • Gunakan similarity untuk mengindikasikan fungsi serupa              │
│  • Pastikan elemen penting dapat dibedakan dari background             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Memori dan Kognisi

```
MEMORI DALAM KONTEKS IMK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TIGA TIPE MEMORI:                                                      │
│                                                                         │
│  ┌───────────────┐    ┌───────────────┐    ┌───────────────┐          │
│  │    SENSORY    │───►│  SHORT-TERM   │───►│   LONG-TERM   │          │
│  │    MEMORY     │    │    MEMORY     │    │    MEMORY     │          │
│  └───────────────┘    └───────────────┘    └───────────────┘          │
│        │                     │                    │                    │
│    ~250ms              ~15-30 sec            Unlimited                 │
│    Large               7 ± 2 items           Unlimited                 │
│    capacity            Limited               capacity                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MILLER'S LAW: "The Magical Number Seven, Plus or Minus Two"          │
│                                                                         │
│  Working memory dapat menampung 7 ± 2 "chunks"                        │
│                                                                         │
│  IMPLIKASI:                                                             │
│  ✓ Batasi menu items (maks 7-9)                                       │
│  ✓ Group informasi dalam chunks bermakna                              │
│  ✓ Gunakan chunking: 08123456789 → 0812-345-6789                     │
│  ✓ Sediakan visual aids untuk mengurangi beban memori                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  JENIS MEMORI JANGKA PANJANG:                                          │
│                                                                         │
│  1. EPISODIC: Pengalaman pribadi, events                               │
│     "Saya ingat pertama kali pakai iPhone"                            │
│                                                                         │
│  2. SEMANTIC: Fakta dan pengetahuan umum                               │
│     "Ctrl+C untuk copy"                                                │
│                                                                         │
│  3. PROCEDURAL: Skill dan cara melakukan sesuatu                       │
│     "Cara mengetik tanpa melihat keyboard"                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RECOGNITION vs RECALL:                                                │
│                                                                         │
│  Recognition (lebih mudah):                                            │
│  "Pilih dari menu" - lihat options, pilih yang benar                  │
│                                                                         │
│  Recall (lebih sulit):                                                 │
│  "Ketik command" - harus ingat dari memory                            │
│                                                                         │
│  → Design untuk recognition, bukan recall!                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Usability

### 3.1 Definisi Usability

```
USABILITY (Kemudahan Penggunaan)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI ISO 9241-11:                                                 │
│  "Sejauh mana produk dapat digunakan oleh pengguna tertentu           │
│   untuk mencapai tujuan tertentu dengan efektivitas, efisiensi,       │
│   dan kepuasan dalam konteks penggunaan tertentu"                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LIMA KOMPONEN USABILITY (Nielsen, 1993):                              │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐  │
│  │                                                                 │  │
│  │  1. LEARNABILITY                                                │  │
│  │     Seberapa mudah user pertama kali belajar menggunakan?      │  │
│  │                                                                 │  │
│  │  2. EFFICIENCY                                                  │  │
│  │     Seberapa cepat user yang sudah belajar bisa bekerja?       │  │
│  │                                                                 │  │
│  │  3. MEMORABILITY                                                │  │
│  │     Seberapa mudah user mengingat setelah lama tidak pakai?    │  │
│  │                                                                 │  │
│  │  4. ERRORS                                                      │  │
│  │     Seberapa sering user membuat error? Seberapa parah?        │  │
│  │     Seberapa mudah recovery?                                    │  │
│  │                                                                 │  │
│  │  5. SATISFACTION                                                │  │
│  │     Seberapa menyenangkan menggunakan sistem?                  │  │
│  │                                                                 │  │
│  └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  USABILITY vs USER EXPERIENCE (UX):                                    │
│                                                                         │
│  ┌──────────────────────────────────────────────────────┐             │
│  │                      UX                              │             │
│  │   ┌──────────────────────────────────────────────┐  │             │
│  │   │                 Usability                    │  │             │
│  │   │  ┌────────────────────────────────────────┐ │  │             │
│  │   │  │              Utility                   │ │  │             │
│  │   │  │        (Does it do what's needed?)     │ │  │             │
│  │   │  └────────────────────────────────────────┘ │  │             │
│  │   │        (Can users accomplish goals?)        │  │             │
│  │   └──────────────────────────────────────────────┘  │             │
│  │    (How do users feel about the experience?)        │             │
│  └──────────────────────────────────────────────────────┘             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Heuristik Nielsen

```
10 USABILITY HEURISTICS (Jakob Nielsen)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. VISIBILITY OF SYSTEM STATUS                                        │
│     Sistem harus selalu memberitahu user apa yang sedang terjadi       │
│     ✓ Loading indicator, progress bar, status messages                │
│                                                                         │
│  2. MATCH BETWEEN SYSTEM AND REAL WORLD                                │
│     Gunakan bahasa dan konsep yang familiar bagi user                  │
│     ✓ Icon keranjang belanja untuk shopping cart                      │
│                                                                         │
│  3. USER CONTROL AND FREEDOM                                           │
│     Sediakan "emergency exit" - undo, cancel, back                     │
│     ✓ Ctrl+Z untuk undo, tombol Cancel                                │
│                                                                         │
│  4. CONSISTENCY AND STANDARDS                                          │
│     Ikuti konvensi platform, konsisten dalam sistem                    │
│     ✓ Logo di kiri atas selalu ke home                                │
│                                                                         │
│  5. ERROR PREVENTION                                                    │
│     Design untuk mencegah error, bukan hanya handle error              │
│     ✓ Disable tombol Submit sampai form valid                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  6. RECOGNITION RATHER THAN RECALL                                     │
│     Minimalisir beban memori user                                      │
│     ✓ Dropdown menu daripada text input untuk options                 │
│                                                                         │
│  7. FLEXIBILITY AND EFFICIENCY OF USE                                  │
│     Sediakan shortcuts untuk expert users                              │
│     ✓ Keyboard shortcuts, customizable interface                      │
│                                                                         │
│  8. AESTHETIC AND MINIMALIST DESIGN                                    │
│     Setiap informasi tambahan berkompetisi dengan informasi penting    │
│     ✓ Hanya tampilkan yang relevan, progressive disclosure            │
│                                                                         │
│  9. HELP USERS RECOGNIZE, DIAGNOSE, AND RECOVER FROM ERRORS           │
│     Error messages harus jelas dan konstruktif                         │
│     ✓ "Password harus minimal 8 karakter" bukan "Invalid input"       │
│                                                                         │
│  10. HELP AND DOCUMENTATION                                            │
│      Jika perlu, sediakan help yang mudah dicari dan konkret          │
│      ✓ Contextual help, tooltips, FAQ                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. User Interface

### 4.1 Jenis-Jenis Antarmuka

```
JENIS-JENIS USER INTERFACE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. COMMAND LINE INTERFACE (CLI)                                       │
│  ─────────────────────────────────                                     │
│  $ git commit -m "Initial commit"                                      │
│  $ npm install express                                                 │
│                                                                         │
│  ✓ Powerful untuk experts                                             │
│  ✓ Scriptable dan automatable                                         │
│  ✗ Steep learning curve                                               │
│  ✗ Error-prone (typos)                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. GRAPHICAL USER INTERFACE (GUI)                                     │
│  ───────────────────────────────────                                   │
│  ┌─────────────────────────────────┐                                   │
│  │ [≡] App Title          [─][□][×]│                                  │
│  ├─────────────────────────────────┤                                   │
│  │ File  Edit  View  Help          │                                   │
│  ├─────────────────────────────────┤                                   │
│  │                                 │                                   │
│  │  [📁] [💾] [🔍] [✂️] [📋]     │                                  │
│  │                                 │                                   │
│  │  Content area...                │                                   │
│  │                                 │                                   │
│  └─────────────────────────────────┘                                   │
│                                                                         │
│  ✓ Visual dan intuitif                                                │
│  ✓ Mudah dipelajari                                                   │
│  ✓ Recognition over recall                                            │
│  ✗ Dapat lebih lambat untuk experts                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. TOUCH INTERFACE                                                    │
│  ───────────────────                                                   │
│  • Direct manipulation dengan jari                                     │
│  • Gestures: tap, swipe, pinch, rotate                                │
│  • Mobile-first design                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. VOICE USER INTERFACE (VUI)                                         │
│  ──────────────────────────────                                        │
│  "Hey Siri, set a timer for 5 minutes"                                │
│  "Alexa, play my workout playlist"                                     │
│                                                                         │
│  ✓ Hands-free                                                         │
│  ✓ Natural interaction                                                │
│  ✗ Discoverability issues                                             │
│  ✗ Privacy concerns                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  5. NATURAL USER INTERFACE (NUI)                                       │
│  ─────────────────────────────────                                     │
│  • Gesture recognition (Kinect)                                        │
│  • Eye tracking                                                         │
│  • Brain-computer interfaces                                           │
│  • AR/VR interfaces                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Elemen UI Dasar

```
ELEMEN ANTARMUKA PENGGUNA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INPUT CONTROLS:                                                        │
│  ───────────────                                                       │
│                                                                         │
│  Button:      [  Submit  ]   [  Cancel  ]                              │
│                                                                         │
│  Text Field:  ┌──────────────────────────┐                             │
│               │ Enter your name...       │                             │
│               └──────────────────────────┘                             │
│                                                                         │
│  Checkbox:    [✓] Remember me                                          │
│               [ ] Subscribe to newsletter                              │
│                                                                         │
│  Radio:       (●) Option A                                             │
│               (○) Option B                                             │
│                                                                         │
│  Dropdown:    ┌─────────────────────┬──┐                               │
│               │ Select country...   │▼│                               │
│               └─────────────────────┴──┘                               │
│                                                                         │
│  Slider:      ○─────────●─────────○                                   │
│                     50%                                                 │
│                                                                         │
│  Toggle:      OFF ○────● ON                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NAVIGATIONAL COMPONENTS:                                               │
│  ─────────────────────────                                             │
│                                                                         │
│  Navigation Bar:  [Home] [Products] [About] [Contact]                  │
│                                                                         │
│  Breadcrumb:      Home > Products > Electronics > Phones               │
│                                                                         │
│  Tabs:            ┌─────┬─────┬─────┐                                  │
│                   │Tab 1│Tab 2│Tab 3│                                  │
│                                                                         │
│  Pagination:      [<] [1] [2] [3] ... [10] [>]                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INFORMATIONAL COMPONENTS:                                              │
│  ──────────────────────────                                            │
│                                                                         │
│  Tooltip:     [?]─────────────────┐                                    │
│                   │ Helpful info │                                     │
│                   └──────────────┘                                     │
│                                                                         │
│  Progress:    ████████████░░░░░░░░ 60%                                 │
│                                                                         │
│  Alert:       ┌─────────────────────────────────┐                      │
│               │ ⚠️ Warning: This action cannot  │                      │
│               │    be undone.                   │                      │
│               └─────────────────────────────────┘                      │
│                                                                         │
│  Modal:       ┌──────────────────────────┐                             │
│               │    Are you sure?         │                             │
│               │  ────────────────────    │                             │
│               │  [Cancel]    [Confirm]   │                             │
│               └──────────────────────────┘                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Proses Desain Interaksi

### 5.1 User-Centered Design

```
USER-CENTERED DESIGN (UCD) PROCESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP UCD:                                                          │
│  "Design FOR users, WITH users"                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SIKLUS UCD (ISO 9241-210):                                            │
│                                                                         │
│                    ┌────────────────┐                                  │
│                    │   Understand   │                                  │
│                    │    Context     │                                  │
│                    └───────┬────────┘                                  │
│                            │                                           │
│           ┌────────────────┴────────────────┐                         │
│           ▼                                  │                         │
│   ┌───────────────┐                   ┌─────┴─────────┐               │
│   │   Specify     │                   │   Evaluate    │               │
│   │   User        │◄──────────────────│   Design      │               │
│   │Requirements   │                   │               │               │
│   └───────┬───────┘                   └───────▲───────┘               │
│           │                                   │                        │
│           │         ┌───────────────┐        │                        │
│           └────────►│   Produce     │────────┘                        │
│                     │   Design      │                                  │
│                     │   Solutions   │                                  │
│                     └───────────────┘                                  │
│                            │                                           │
│                            ▼                                           │
│                    ┌───────────────┐                                   │
│                    │ Final Design  │                                   │
│                    │ Meets User    │                                   │
│                    │ Requirements  │                                   │
│                    └───────────────┘                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  AKTIVITAS UTAMA:                                                       │
│                                                                         │
│  1. RESEARCH: Siapa user? Apa kebutuhannya?                           │
│     • User interviews, surveys, observation                            │
│     • Persona development                                              │
│     • Task analysis                                                    │
│                                                                         │
│  2. DESIGN: Bagaimana solusinya?                                       │
│     • Sketching, wireframing                                           │
│     • Prototyping                                                      │
│     • Information architecture                                         │
│                                                                         │
│  3. EVALUATE: Apakah solusi bekerja?                                   │
│     • Usability testing                                                │
│     • Heuristic evaluation                                             │
│     • A/B testing                                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Design Thinking

```
DESIGN THINKING FRAMEWORK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LIMA TAHAP DESIGN THINKING:                                           │
│                                                                         │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐         │
│  │EMPATHIZE│►│ DEFINE  │►│ IDEATE  │►│PROTOTYPE│►│  TEST   │         │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘         │
│       │           │           │           │           │               │
│       │           │           │           │           │               │
│       ▼           ▼           ▼           ▼           ▼               │
│   Understand   Frame the   Generate    Build       Test with          │
│   user needs   problem     many ideas  quickly     users              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. EMPATHIZE                                                          │
│     • Interview users                                                  │
│     • Observe behavior                                                 │
│     • Experience the journey                                           │
│                                                                         │
│  2. DEFINE                                                             │
│     • Synthesize findings                                              │
│     • Create "How Might We" questions                                  │
│     • Point of View (POV) statement                                    │
│                                                                         │
│  3. IDEATE                                                             │
│     • Brainstorming                                                    │
│     • Crazy 8s                                                         │
│     • Mind mapping                                                     │
│                                                                         │
│  4. PROTOTYPE                                                          │
│     • Paper prototypes                                                 │
│     • Digital mockups                                                  │
│     • Clickable prototypes                                             │
│                                                                         │
│  5. TEST                                                               │
│     • User testing                                                     │
│     • Gather feedback                                                  │
│     • Iterate                                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEY MINDSETS:                                                         │
│  • Human-centered                                                      │
│  • Embrace ambiguity                                                   │
│  • Fail fast, learn fast                                               │
│  • Show, don't tell                                                    │
│  • Bias toward action                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Latihan

### Latihan 1: Analisis Heuristik
Pilih aplikasi atau website yang sering Anda gunakan. Evaluasi menggunakan 10 heuristik Nielsen. Identifikasi minimal 5 masalah usability.

### Latihan 2: Prinsip Gestalt
Temukan 3 contoh aplikasi prinsip Gestalt (proximity, similarity, closure) dalam UI yang Anda kenal.

### Latihan 3: Memory Load
Analisis form registrasi dari 2 website berbeda. Mana yang lebih memperhatikan keterbatasan memori user? Jelaskan alasannya.

---

## 7. Ringkasan

```
RINGKASAN PENGANTAR IMK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI                                                               │
│  IMK mempelajari desain, evaluasi, dan implementasi sistem             │
│  komputer interaktif untuk digunakan oleh manusia                      │
│                                                                         │
│  FAKTOR MANUSIA                                                        │
│  • Persepsi visual (Prinsip Gestalt)                                  │
│  • Memori (7±2 chunks, recognition > recall)                          │
│  • Model mental                                                        │
│                                                                         │
│  USABILITY (Nielsen)                                                   │
│  1. Learnability        6. Recognition > Recall                        │
│  2. Efficiency          7. Flexibility                                 │
│  3. Memorability        8. Aesthetic & Minimalist                      │
│  4. Errors              9. Error Recovery                              │
│  5. Satisfaction       10. Help & Documentation                        │
│                                                                         │
│  JENIS INTERFACE                                                       │
│  • CLI: Text commands                                                  │
│  • GUI: Graphical with WIMP                                           │
│  • Touch: Direct manipulation                                          │
│  • Voice: Natural language                                             │
│  • NUI: Gesture, AR/VR                                                │
│                                                                         │
│  PROSES DESAIN                                                         │
│  • User-Centered Design (UCD)                                         │
│  • Design Thinking: Empathize → Define → Ideate → Prototype → Test    │
│                                                                         │
│  PRINSIP UTAMA                                                         │
│  "Design for users, with users"                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Dix, A. et al. "Human-Computer Interaction" (3rd Edition)
2. Norman, D. "The Design of Everyday Things"
3. Nielsen, J. "Usability Engineering"
4. Sharp, H. et al. "Interaction Design: Beyond Human-Computer Interaction"
5. Card, S.K. et al. "The Psychology of Human-Computer Interaction"
