# Faktor Manusia dalam Interaksi
**Persona:** Dr. Maya Sari, S.Kom., M.T.
**Mata Kuliah:** Interaksi Manusia dan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Foundational to Intermediate
**Keywords:** human factors, cognition, perception, attention, memory, mental models, motor control, ergonomics, accessibility

---

## 1. Model Pemrosesan Informasi Manusia

### 1.1 Human Information Processing Model

```
MODEL PEMROSESAN INFORMASI MANUSIA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                         ENVIRONMENT                                     │
│                             │                                           │
│                             ▼                                           │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    SENSORY PROCESSORS                            │  │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │  │
│  │  │ VISUAL  │  │AUDITORY │  │ HAPTIC  │  │PROPRIO- │            │  │
│  │  │         │  │         │  │         │  │CEPTIVE  │            │  │
│  │  │ ~100ms  │  │ ~100ms  │  │ ~100ms  │  │         │            │  │
│  │  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘            │  │
│  └───────│───────────│───────────│───────────│──────────────────────┘  │
│          └───────────┴───────────┴───────────┘                         │
│                             │                                           │
│                             ▼                                           │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                   COGNITIVE PROCESSOR                            │  │
│  │                                                                  │  │
│  │  ┌──────────────────┐    ┌──────────────────────────────────┐   │  │
│  │  │   PERCEPTION     │───►│         WORKING MEMORY           │   │  │
│  │  │                  │    │         (7 ± 2 chunks)           │   │  │
│  │  │  Pattern         │    │         Decay: ~15-30 sec        │   │  │
│  │  │  Recognition     │    └────────────┬─────────────────────┘   │  │
│  │  └──────────────────┘                 │                         │  │
│  │                                       │ ◄──► Retrieval/Storage  │  │
│  │  ┌──────────────────────────────────┐ │                         │  │
│  │  │       LONG-TERM MEMORY           │◄┘                         │  │
│  │  │       Unlimited capacity         │                           │  │
│  │  │       Permanent storage          │                           │  │
│  │  └──────────────────────────────────┘                           │  │
│  │                             │                                    │  │
│  │                    Decision Making                               │  │
│  │                             │                                    │  │
│  └─────────────────────────────│────────────────────────────────────┘  │
│                                ▼                                        │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    MOTOR PROCESSOR                               │  │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐            │  │
│  │  │  HAND   │  │  EYE    │  │  VOICE  │  │  BODY   │            │  │
│  │  │ ~70ms   │  │ ~200ms  │  │         │  │         │            │  │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘            │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                │                                        │
│                                ▼                                        │
│                          RESPONSE                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Timing Parameters

```
TIMING DALAM HUMAN INFORMATION PROCESSING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CYCLE TIMES (Model Human Processor - Card et al.):                    │
│                                                                         │
│  ┌────────────────────────┬──────────────────────────────────────────┐ │
│  │ Processor              │ Cycle Time                               │ │
│  ├────────────────────────┼──────────────────────────────────────────┤ │
│  │ Perceptual Processor   │ ~100 ms (50-200 ms)                      │ │
│  │ Cognitive Processor    │ ~70 ms (25-170 ms)                       │ │
│  │ Motor Processor        │ ~70 ms (30-100 ms)                       │ │
│  └────────────────────────┴──────────────────────────────────────────┘ │
│                                                                         │
│  REACTION TIME EXAMPLES:                                               │
│                                                                         │
│  Simple reaction (light → press button):                              │
│  T = P + C + M = 100 + 70 + 70 = ~240 ms                              │
│                                                                         │
│  Choice reaction (2 options):                                          │
│  T = 240 + 70 = ~310 ms (additional cognitive cycle)                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HICK'S LAW:                                                           │
│  Waktu untuk membuat keputusan meningkat dengan jumlah pilihan        │
│                                                                         │
│  RT = a + b × log₂(n)                                                 │
│                                                                         │
│  dimana:                                                                │
│  RT = Reaction Time                                                     │
│  n = jumlah pilihan                                                    │
│  a, b = konstanta empiris                                              │
│                                                                         │
│  IMPLIKASI:                                                             │
│  • Menu dengan 4 item: ~450ms                                         │
│  • Menu dengan 8 item: ~570ms                                         │
│  • Menu dengan 16 item: ~690ms                                        │
│                                                                         │
│  → Kurangi jumlah pilihan atau organisir dalam hierarki!              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Sistem Visual Manusia

### 2.1 Anatomi dan Fisiologi

```
SISTEM VISUAL MANUSIA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR MATA:                                                         │
│                                                                         │
│           ┌──────────────────────────────────┐                         │
│           │           RETINA                 │                         │
│           │     ┌─────────────────────┐      │                         │
│           │     │  Peripheral         │      │                         │
│           │     │  (Rod cells)        │      │                         │
│           │     │  • Motion detection │      │                         │
│           │     │  • Low light        │      │                         │
│           │     │  • No color         │      │                         │
│           │     │                     │      │                         │
│           │     │   ┌───────────┐     │      │                         │
│           │     │   │  FOVEA    │     │      │                         │
│           │     │   │(Cone cells)│    │      │                         │
│           │     │   │• Detail   │     │      │                         │
│           │     │   │• Color    │     │      │                         │
│           │     │   │• 2° field │     │      │                         │
│           │     │   └───────────┘     │      │                         │
│           │     └─────────────────────┘      │                         │
│           └──────────────────────────────────┘                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FIELD OF VIEW:                                                         │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │    Peripheral (180°): Deteksi gerakan, low detail              │   │
│  │       │                                                 │       │   │
│  │       │    Near-peripheral (30°): Membaca lambat       │       │   │
│  │       │       │                                 │      │       │   │
│  │       │       │    Parafoveal (10°): Reading   │      │       │   │
│  │       │       │       │                 │      │      │       │   │
│  │       │       │       │   Foveal (2°)  │      │      │       │   │
│  │       │       │       │   ● Sharp      │      │      │       │   │
│  │       │       │       │                │      │      │       │   │
│  │       │       │       └────────────────┘      │      │       │   │
│  │       │       └───────────────────────────────┘      │       │   │
│  │       └──────────────────────────────────────────────┘       │   │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EYE MOVEMENTS:                                                         │
│                                                                         │
│  1. SACCADES                                                           │
│     Gerakan cepat antar titik fiksasi (~200ms)                        │
│     → Tidak ada processing visual selama saccade!                      │
│                                                                         │
│  2. FIXATIONS                                                          │
│     Mata diam, mengumpulkan informasi (~200-300ms)                    │
│     → Di sinilah processing terjadi                                    │
│                                                                         │
│  3. SMOOTH PURSUIT                                                     │
│     Mengikuti objek bergerak                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Persepsi Warna

```
PERSEPSI WARNA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TRICHROMATIC THEORY:                                                  │
│  3 tipe cone cells: Red, Green, Blue                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COLOR BLINDNESS:                                                       │
│                                                                         │
│  ~8% pria, ~0.5% wanita memiliki color vision deficiency              │
│                                                                         │
│  Tipe:                                                                  │
│  • Deuteranopia (green-blind): paling umum                            │
│  • Protanopia (red-blind)                                              │
│  • Tritanopia (blue-blind): langka                                    │
│                                                                         │
│  NORMAL          DEUTERANOPIA      PROTANOPIA                         │
│  🔴 Red          🟤 Brown          🟤 Dark                             │
│  🟢 Green        🟡 Yellow         🟡 Yellow                           │
│  🔵 Blue         🔵 Blue           🔵 Blue                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DESIGN GUIDELINES untuk Color:                                        │
│                                                                         │
│  ✓ JANGAN gunakan warna sebagai SATU-SATUNYA pembeda                  │
│    Kombinasikan dengan shape, pattern, atau label                      │
│                                                                         │
│  ✓ Gunakan kombinasi warna yang aman:                                 │
│    • Blue/Orange (bukan Red/Green)                                     │
│    • Blue/Yellow                                                        │
│                                                                         │
│  ✓ Pastikan contrast ratio cukup (WCAG 2.1):                          │
│    • Normal text: minimal 4.5:1                                        │
│    • Large text: minimal 3:1                                           │
│                                                                         │
│  ✓ Test dengan color blindness simulators                             │
│                                                                         │
│  ✗ Hindari:                                                            │
│    • Red/Green combinations                                            │
│    • Pastel colors yang similar                                        │
│    • Terlalu banyak warna (>7 dalam chart)                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Prinsip Gestalt

```
PRINSIP GESTALT UNTUK UI DESIGN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PROXIMITY (Kedekatan)                                              │
│  ─────────────────────────                                             │
│  Elemen yang dekat dianggap berkelompok                                │
│                                                                         │
│  × × ×  × × ×  × × ×     →  3 grup terpisah                           │
│                                                                         │
│  UI: Grup form fields yang related berdekatan                          │
│  ┌─────────────────────┐  ┌─────────────────────┐                      │
│  │ Name: [          ] │  │ Address: [       ] │                       │
│  │ Email: [         ] │  │ City: [           ] │                       │
│  │ Phone: [         ] │  │ ZIP: [            ] │                       │
│  └─────────────────────┘  └─────────────────────┘                      │
│     Personal Info             Shipping Info                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. SIMILARITY (Kesamaan)                                              │
│  ─────────────────────────                                             │
│  Elemen yang mirip dianggap berkelompok                                │
│                                                                         │
│  ● ○ ● ○ ● ○     →  Dikelompokkan by shape                           │
│                                                                         │
│  UI: Gunakan consistent styling untuk elemen sejenis                   │
│  [Primary Button]  [Primary Button]                                    │
│  [Secondary]       [Secondary]                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. CLOSURE (Penutupan)                                                │
│  ─────────────────────────                                             │
│  Otak "melengkapi" bentuk yang tidak lengkap                          │
│                                                                         │
│  [   ]     →  Dilihat sebagai rectangle meski tidak utuh              │
│                                                                         │
│  UI: Logo, ikon yang menggunakan negative space                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. CONTINUITY (Keberlanjutan)                                         │
│  ───────────────────────────                                           │
│  Mata cenderung mengikuti garis atau kurva                             │
│                                                                         │
│  ────────────────     →  Dilihat sebagai garis kontinu                │
│            ╲                                                           │
│             ╲                                                          │
│                                                                         │
│  UI: Progress indicators, stepper flows                                │
│  Step 1 ──── Step 2 ──── Step 3 ──── Step 4                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  5. FIGURE-GROUND (Figur/Latar)                                        │
│  ───────────────────────────────                                       │
│  Otak memisahkan foreground dari background                            │
│                                                                         │
│  UI: Modal dialog sebagai figure, dimmed background sebagai ground     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  6. COMMON FATE (Nasib Bersama)                                        │
│  ───────────────────────────────                                       │
│  Elemen yang bergerak bersamaan dianggap berkelompok                   │
│                                                                         │
│  UI: Animasi grup elemen bersamaan, parallax scrolling                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Atensi (Attention)

### 3.1 Model Atensi

```
ATENSI DALAM HCI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Atensi adalah kemampuan untuk memfokuskan resources kognitif          │
│  pada subset informasi yang relevan                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SELECTIVE ATTENTION:                                                   │
│  Fokus pada satu stimulus sambil mengabaikan yang lain                 │
│                                                                         │
│  "Cocktail Party Effect"                                               │
│  Bisa fokus pada satu percakapan dalam ruangan bising                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DIVIDED ATTENTION (Multitasking):                                     │
│  Membagi atensi ke beberapa task                                       │
│                                                                         │
│  ⚠️ FAKTA:                                                              │
│  • Multitasking menurunkan performa 40%                               │
│  • Switching cost: waktu untuk ganti context                          │
│  • Automatic tasks dapat di-parallel (e.g., jalan + bicara)          │
│  • Controlled tasks TIDAK bisa (e.g., baca + dengar lecture)          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ATTENTIONAL CAPTURE:                                                   │
│  Stimulus yang "menarik" atensi secara otomatis:                       │
│                                                                         │
│  • MOTION: Animasi, video                                              │
│  • ONSET: Elemen yang baru muncul                                     │
│  • COLOR: Warna kontras tinggi                                        │
│  • SIZE: Elemen yang lebih besar                                      │
│  • SOUND: Audio alerts                                                 │
│                                                                         │
│  ⚠️ Gunakan dengan hati-hati! Terlalu banyak = overwhelming           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Change Blindness dan Inattentional Blindness

```
FENOMENA BLINDNESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CHANGE BLINDNESS                                                   │
│  ─────────────────────                                                 │
│  Kegagalan mendeteksi perubahan dalam visual scene                    │
│                                                                         │
│  Contoh: "Gorilla Experiment" - orang tidak melihat gorilla           │
│  yang lewat karena fokus menghitung passing bola                       │
│                                                                         │
│  IMPLIKASI UI:                                                         │
│  • User mungkin TIDAK melihat perubahan status                        │
│  • Highlight perubahan dengan animasi atau warna                      │
│  • Jangan asumsi user melihat semua yang berubah                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. INATTENTIONAL BLINDNESS                                            │
│  ────────────────────────────                                          │
│  Kegagalan melihat stimulus yang visible karena atensi di tempat lain │
│                                                                         │
│  IMPLIKASI UI:                                                         │
│  • Banner blindness: iklan diabaikan                                   │
│  • Important info di lokasi "ad-like" diabaikan                       │
│  • Error messages yang muncul di tempat tidak expected                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SOLUSI:                                                                │
│                                                                         │
│  ✓ Tempatkan info penting di lokasi yang expected                     │
│  ✓ Gunakan attention-grabbing cues TAPI jangan overuse                │
│  ✓ Confirm critical actions (delete, submit)                          │
│  ✓ Provide undo/recovery options                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Memori

### 4.1 Tipe-Tipe Memori

```
JENIS-JENIS MEMORI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SENSORY MEMORY                                                     │
│  ─────────────────────                                                 │
│  Duration: ~250ms                                                       │
│  Capacity: Large                                                        │
│                                                                         │
│  • Iconic (visual): ~500ms                                             │
│  • Echoic (auditory): ~2-4 seconds                                    │
│  • Haptic (touch): very brief                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. WORKING MEMORY (Short-Term Memory)                                 │
│  ─────────────────────────────────────                                 │
│  Duration: ~15-30 seconds (tanpa rehearsal)                            │
│  Capacity: 7 ± 2 chunks                                                │
│                                                                         │
│  BADDELEY'S MODEL:                                                     │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    CENTRAL EXECUTIVE                             │  │
│  │                    (Attention control)                           │  │
│  │           ┌───────────┴───────────┐                             │  │
│  │           ▼                       ▼                             │  │
│  │  ┌─────────────────┐    ┌─────────────────┐                     │  │
│  │  │  Phonological   │    │ Visuospatial    │                     │  │
│  │  │     Loop        │    │   Sketchpad     │                     │  │
│  │  │  (verbal info)  │    │  (visual info)  │                     │  │
│  │  └─────────────────┘    └─────────────────┘                     │  │
│  │           │                       │                             │  │
│  │           └───────────┬───────────┘                             │  │
│  │                       ▼                                          │  │
│  │              ┌─────────────────┐                                │  │
│  │              │ Episodic Buffer │                                │  │
│  │              │ (integration)   │                                │  │
│  │              └─────────────────┘                                │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. LONG-TERM MEMORY                                                   │
│  ────────────────────                                                  │
│  Duration: Unlimited                                                    │
│  Capacity: Unlimited                                                    │
│                                                                         │
│  JENIS:                                                                │
│  ├── DECLARATIVE (Explicit)                                           │
│  │   ├── Episodic: Events, experiences                               │
│  │   │   "Saya ingat pertama kali beli iPhone"                       │
│  │   │                                                                │
│  │   └── Semantic: Facts, concepts                                   │
│  │       "Ctrl+C = copy, Ctrl+V = paste"                             │
│  │                                                                     │
│  └── PROCEDURAL (Implicit)                                            │
│      Skills, know-how                                                  │
│      "Cara mengetik touch-typing"                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Implikasi untuk UI Design

```
MEMORY DESIGN GUIDELINES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CHUNKING                                                           │
│  ─────────────                                                         │
│  Kelompokkan informasi menjadi units bermakna                          │
│                                                                         │
│  ✗ 081234567890                                                        │
│  ✓ 0812-3456-7890                                                      │
│                                                                         │
│  ✗ Account: 1234567890123456                                           │
│  ✓ Account: 1234 5678 9012 3456                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. RECOGNITION OVER RECALL                                            │
│  ───────────────────────────                                           │
│  Lebih mudah mengenali daripada mengingat                              │
│                                                                         │
│  ✗ "Masukkan kode negara"                                             │
│  ✓ Dropdown dengan daftar negara                                      │
│                                                                         │
│  ✗ Command line: rm -rf folder_name                                   │
│  ✓ Context menu: Right-click → Delete                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. VISUAL CUES                                                        │
│  ───────────────                                                       │
│  Provide visual hints tentang apa yang bisa dilakukan                  │
│                                                                         │
│  • Affordances: Button looks clickable                                 │
│  • Icons dengan labels                                                 │
│  • Hover states                                                         │
│  • Placeholder text                                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. CONSISTENCY                                                        │
│  ──────────────                                                        │
│  Bantu long-term memory dengan patterns konsisten                      │
│                                                                         │
│  • Same actions → same locations                                      │
│  • Same functions → same icons                                        │
│  • Same feedback → same style                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  5. EXTERNAL MEMORY AIDS                                               │
│  ────────────────────────                                              │
│  Biarkan sistem "mengingat" untuk user                                 │
│                                                                         │
│  • Recent files                                                        │
│  • Search history                                                       │
│  • Autofill forms                                                       │
│  • Breadcrumbs                                                          │
│  • Bookmarks/favorites                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Mental Models

### 5.1 Konsep Mental Model

```
MENTAL MODELS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Mental model adalah representasi internal tentang bagaimana           │
│  sesuatu bekerja berdasarkan pengalaman dan pengetahuan user           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TIGA MODEL (Norman):                                                   │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                   │ │
│  │   DESIGN         SYSTEM          USER'S                          │ │
│  │   MODEL          IMAGE          MENTAL MODEL                      │ │
│  │                                                                   │ │
│  │  How designer    What user      How user thinks                  │ │
│  │  thinks it       sees and       it works                         │ │
│  │  should work     interacts                                       │ │
│  │       │          with                │                           │ │
│  │       │              │               │                           │ │
│  │       └──────────────┼───────────────┘                           │ │
│  │                      │                                            │ │
│  │              (Should match!)                                      │ │
│  │                                                                   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROBLEM:                                                               │
│  Designer dan user sering punya mental model BERBEDA                   │
│                                                                         │
│  CONTOH: Save icon (💾 floppy disk)                                    │
│  • Designer model: "Save file"                                        │
│  • Younger user: "Apa itu?" (tidak pernah lihat floppy)              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DESIGN GUIDELINES:                                                     │
│                                                                         │
│  ✓ Research user's existing mental models                             │
│  ✓ Match system behavior to user expectations                         │
│  ✓ Use familiar metaphors (folder, trash, shopping cart)             │
│  ✓ Provide clear feedback for unexpected behavior                     │
│  ✓ Progressive disclosure: show complexity gradually                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Conceptual Models

```
CONCEPTUAL MODELS DAN METAPHORS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DESKTOP METAPHOR:                                                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  📁 Documents    📁 Downloads    📁 Pictures                    │   │
│  │                                                                 │   │
│  │      📄 File1.doc                                               │   │
│  │      📄 File2.pdf                                               │   │
│  │                                                                 │   │
│  │                                         🗑️ Trash              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  • Files = dokumen di meja                                             │
│  • Folders = map/folder fisik                                          │
│  • Trash = tempat sampah (bisa recovery)                              │
│  • Desktop = permukaan meja kerja                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SHOPPING CART METAPHOR:                                               │
│                                                                         │
│  🛒 Cart (3)                                                            │
│  ├── Add items                                                         │
│  ├── Remove items                                                      │
│  ├── View total                                                        │
│  └── Checkout                                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PITFALLS OF METAPHORS:                                                │
│                                                                         │
│  ⚠️ Metaphors can break down                                          │
│                                                                         │
│  • Digital folders can exist in multiple "places"                     │
│  • Trash doesn't "smell" - easy to forget                            │
│  • Copy vs Move tidak sama dengan physical world                       │
│                                                                         │
│  → Don't stretch metaphors too far!                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Sistem Motorik

### 6.1 Fitts' Law

```
FITTS' LAW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "Waktu untuk mencapai target adalah fungsi dari jarak ke target      │
│   dan ukuran target"                                                   │
│                                                                         │
│  MT = a + b × log₂(D/W + 1)                                           │
│                                                                         │
│  dimana:                                                                │
│  MT = Movement Time                                                     │
│  D = Distance to target                                                 │
│  W = Width of target                                                   │
│  a, b = konstanta empiris                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IMPLIKASI:                                                             │
│                                                                         │
│  1. TARGET LEBIH BESAR = LEBIH CEPAT                                   │
│                                                                         │
│     [  Small  ]  vs  [     Large Button     ]                          │
│     Slow target      Fast target                                       │
│                                                                         │
│  2. TARGET LEBIH DEKAT = LEBIH CEPAT                                   │
│                                                                         │
│     [Submit] terlalu jauh dari form?                                  │
│     → User harus move mouse jauh                                       │
│                                                                         │
│  3. SCREEN EDGES = "INFINITE" WIDTH                                    │
│                                                                         │
│     Menu di edge of screen sangat mudah dicapai                        │
│     (cursor tidak bisa melewati edge)                                  │
│                                                                         │
│  4. CORNERS = PALING MUDAH                                             │
│                                                                         │
│     Start menu di pojok kiri bawah                                     │
│     Close button di pojok kanan atas                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DESIGN RECOMMENDATIONS:                                               │
│                                                                         │
│  ✓ Buat button clickable yang cukup besar (min 44x44 px mobile)       │
│  ✓ Tempatkan frequently-used controls dekat satu sama lain            │
│  ✓ Manfaatkan screen edges dan corners                                │
│  ✓ Avoid tiny click targets                                           │
│  ✓ Group related actions                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Touch dan Gesture

```
TOUCH INTERACTION DESIGN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FINGER SIZE CONSIDERATIONS:                                           │
│                                                                         │
│  Average finger pad: ~10-14mm                                          │
│  Minimum touch target (Apple): 44 × 44 pt                              │
│  Minimum touch target (Android): 48 × 48 dp                            │
│                                                                         │
│  FAT FINGER PROBLEM:                                                   │
│  ┌─────────────────────┐                                               │
│  │ [A][B][C][D][E][F]  │  ← Terlalu kecil!                            │
│  └─────────────────────┘                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON TOUCH GESTURES:                                                │
│                                                                         │
│  TAP        DOUBLE TAP    LONG PRESS    DRAG                          │
│   👆           👆👆          👆...         👆→                         │
│  Select    Zoom/action   Context menu   Move                          │
│                                                                         │
│  SWIPE       PINCH        ROTATE       TWO-FINGER                     │
│   👆→        👌→👐         ↻            SCROLL                        │
│  Navigate   Zoom in/out   Rotate       Scroll/pan                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  THUMB ZONE (Mobile):                                                   │
│                                                                         │
│  ┌─────────────────────┐                                               │
│  │  ●  Difficult       │                                               │
│  │                  ●  │                                               │
│  ├─────────────────────┤                                               │
│  │ ○○○○○ Comfortable   │                                               │
│  │ ○○○○○ Zone          │                                               │
│  │ ○○○○○               │                                               │
│  ├─────────────────────┤                                               │
│  │████████████████████│ ← Navigation (easy reach)                     │
│  └─────────────────────┘                                               │
│       👍                                                                │
│                                                                         │
│  → Place primary actions di bottom/center                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Latihan

### Latihan 1: Working Memory
Analisis checkout flow dari e-commerce. Apakah ada langkah yang membebani working memory? Bagaimana memperbaikinya?

### Latihan 2: Fitts' Law
Hitung dan bandingkan waktu teoritis untuk mencapai button di toolbar vs button di menu (asumsi D dan W tertentu).

### Latihan 3: Mental Model
Identifikasi 3 contoh di mana mental model user berbeda dari actual system behavior. Jelaskan mengapa gap ini terjadi.

---

## 8. Ringkasan

```
RINGKASAN FAKTOR MANUSIA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HUMAN INFORMATION PROCESSING                                          │
│  • Input (sensory) → Processing (cognitive) → Output (motor)          │
│  • Hick's Law: RT = a + b × log₂(n)                                   │
│                                                                         │
│  PERSEPSI VISUAL                                                       │
│  • Foveal vision: 2° sharp, peripheral: motion detection              │
│  • Prinsip Gestalt: proximity, similarity, closure, continuity        │
│  • Color: 8% pria color blind, jangan hanya andalkan warna            │
│                                                                         │
│  ATENSI                                                                 │
│  • Selective vs Divided attention                                      │
│  • Change blindness: user mungkin tidak lihat perubahan               │
│  • Banner blindness: "ad-like" content diabaikan                      │
│                                                                         │
│  MEMORI                                                                │
│  • Working memory: 7±2 chunks, 15-30 sec                              │
│  • Recognition > Recall                                                │
│  • Chunking helps                                                      │
│                                                                         │
│  MENTAL MODELS                                                         │
│  • User's mental model ≠ Designer's model                             │
│  • Use familiar metaphors carefully                                    │
│                                                                         │
│  MOTOR                                                                  │
│  • Fitts' Law: bigger & closer = faster                               │
│  • Touch: min 44×44 pt                                                │
│  • Thumb zone for mobile                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Card, S.K., Moran, T.P. & Newell, A. "The Psychology of Human-Computer Interaction"
2. Ware, C. "Information Visualization: Perception for Design"
3. Norman, D. "The Design of Everyday Things"
4. Wickens, C.D. et al. "An Introduction to Human Factors Engineering"
5. Krug, S. "Don't Make Me Think"
