# Prototyping
**Persona:** Dr. Maya Sari, S.Kom., M.T.
**Mata Kuliah:** Interaksi Manusia dan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** prototyping, wireframe, mockup, low-fidelity, high-fidelity, paper prototype, interactive prototype, user testing

---

## 1. Pengantar Prototyping

### 1.1 Definisi dan Tujuan

```
PROTOTYPING DALAM DESAIN INTERAKSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Prototype adalah representasi terbatas dari produk yang               │
│  memungkinkan stakeholders untuk berinteraksi dan mengeksplorasi       │
│  kesesuaiannya                                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN PROTOTYPING:                                                   │
│                                                                         │
│  1. COMMUNICATE IDEAS                                                  │
│     Lebih efektif daripada dokumen                                     │
│     "Show, don't tell"                                                 │
│                                                                         │
│  2. TEST WITH USERS                                                    │
│     Validasi konsep sebelum development                                │
│     Temukan masalah lebih awal                                         │
│                                                                         │
│  3. EXPLORE ALTERNATIVES                                               │
│     Coba berbagai solusi dengan cepat                                  │
│     Fail fast, learn faster                                            │
│                                                                         │
│  4. REDUCE RISK & COST                                                 │
│     Cheaper to change paper than code                                  │
│     Identify issues before expensive fixes                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "If a picture is worth 1000 words,                                    │
│   a prototype is worth 1000 meetings"                                  │
│   - @ideo                                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COST OF FIXING BUGS:                                                  │
│                                                                         │
│  Requirements  ■                                                        │
│  Design        ■■■■                                                    │
│  Coding        ■■■■■■■■                                                │
│  Testing       ■■■■■■■■■■■■■■■■                                        │
│  Maintenance   ■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■                        │
│                                                                         │
│  → Semakin awal menemukan masalah, semakin murah memperbaikinya!      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Spectrum of Fidelity

```
FIDELITY SPECTRUM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LOW-FIDELITY ◄───────────────────────────────────────► HIGH-FIDELITY │
│                                                                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐     │
│  │  SKETCH  │ │  PAPER   │ │WIREFRAME │ │  MOCKUP  │ │PROTOTYPE │     │
│  │          │ │PROTOTYPE │ │          │ │          │ │          │     │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘     │
│       ↓            ↓            ↓            ↓            ↓           │
│   Konsep       Basic       Struktur    Visual       Interaktif       │
│   kasar        flow        & layout    design       & functional     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DIMENSI FIDELITY:                                                     │
│                                                                         │
│  VISUAL FIDELITY:                                                      │
│  Low: Sketsa, kotak abu-abu, placeholder                              │
│  High: Brand colors, images, typography                               │
│                                                                         │
│  CONTENT FIDELITY:                                                     │
│  Low: Lorem ipsum, placeholder text                                   │
│  High: Real content, actual copy                                      │
│                                                                         │
│  INTERACTION FIDELITY:                                                 │
│  Low: Static images, wizard-of-oz                                     │
│  High: Clickable, responsive, animated                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KAPAN MENGGUNAKAN:                                                    │
│                                                                         │
│  LOW-FI:                                                               │
│  • Early exploration                                                   │
│  • Brainstorming sessions                                              │
│  • Quick feedback                                                      │
│  • Testing concepts & flow                                             │
│                                                                         │
│  HIGH-FI:                                                              │
│  • Client presentations                                                │
│  • Developer handoff                                                   │
│  • Usability testing                                                   │
│  • Marketing materials                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Low-Fidelity Prototyping

### 2.1 Sketching

```
SKETCHING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Gambar tangan cepat untuk menangkap ide                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH SKETCH:                                                         │
│                                                                         │
│  ┌─────────────────────────────┐                                       │
│  │ [≡]  Logo        [●]       │   ← Header                            │
│  ├─────────────────────────────┤                                       │
│  │  ╭───────────────────────╮  │                                       │
│  │  │                       │  │   ← Hero image                       │
│  │  │     ╳  (placeholder)  │  │                                       │
│  │  │                       │  │                                       │
│  │  ╰───────────────────────╯  │                                       │
│  │                             │                                       │
│  │  ═══════════════════════    │   ← Headline (lines = text)          │
│  │  ───────────────────────    │                                       │
│  │  ─────────────              │   ← Body text                        │
│  │                             │                                       │
│  │  [   Button   ]             │                                       │
│  │                             │                                       │
│  └─────────────────────────────┘                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SKETCH VOCABULARY:                                                    │
│                                                                         │
│  ═════════════  = Headline (thick line)                                │
│  ─────────────  = Body text (thin lines)                              │
│  [  Button  ]   = Button                                               │
│  ╳ atau ▢       = Image placeholder                                   │
│  ●              = User avatar                                          │
│  ───────────┐                                                          │
│             │   = Dropdown                                             │
│  ───────────┘                                                          │
│  ☑ ☐           = Checkbox                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TIPS SKETCHING:                                                       │
│                                                                         │
│  ✓ Gunakan pensil atau marker (bukan ballpoint)                       │
│  ✓ Jangan khawatir tentang neatness                                   │
│  ✓ Buat multiple variations (min 3-5)                                 │
│  ✓ Timeboxing: 5-10 menit per sketch                                  │
│  ✓ Annotate untuk menjelaskan                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Paper Prototyping

```
PAPER PROTOTYPING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Prototype menggunakan kertas, kartu, dan alat tulis                   │
│  User berinteraksi, "computer" (manusia) merespons                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KOMPONEN:                                                              │
│                                                                         │
│  1. SCREENS (kertas/kartu untuk setiap halaman)                        │
│     ┌─────────┐  ┌─────────┐  ┌─────────┐                              │
│     │  Home   │  │ Product │  │  Cart   │                              │
│     │  Page   │  │  List   │  │  Page   │                              │
│     └─────────┘  └─────────┘  └─────────┘                              │
│                                                                         │
│  2. OVERLAYS (popup, dropdown, modal)                                  │
│     ┌──────────────┐                                                   │
│     │ Are you sure?│                                                   │
│     │ [Yes] [No]   │                                                   │
│     └──────────────┘                                                   │
│                                                                         │
│  3. CUTOUTS (elements yang bisa dipindah)                             │
│     [ Item 1 ]  [ Item 2 ]  [ Item 3 ]                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TESTING SETUP:                                                         │
│                                                                         │
│  ROLES:                                                                │
│  • FACILITATOR: Gives tasks, observes                                  │
│  • USER: Thinks aloud, "clicks" on paper                              │
│  • COMPUTER: Swaps screens, shows responses                           │
│  • OBSERVER(S): Takes notes                                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────┐               │
│  │     USER        COMPUTER                            │               │
│  │      👤   →    📄📄📄   "I'll click Login"          │               │
│  │              ←  📄      (computer shows login page)  │               │
│  │                                                     │               │
│  │   FACILITATOR 👤                    OBSERVER 👤    │               │
│  │   "Please find product X"           (taking notes) │               │
│  └─────────────────────────────────────────────────────┘               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEUNTUNGAN:                                                           │
│  ✓ Sangat murah (kertas + spidol)                                     │
│  ✓ Cepat dibuat dan diubah                                            │
│  ✓ User lebih nyaman mengkritik (terlihat "tidak jadi")              │
│  ✓ No coding required                                                 │
│                                                                         │
│  KETERBATASAN:                                                         │
│  ✗ Tidak bisa test scrolling, animations                              │
│  ✗ Sulit untuk complex interactions                                   │
│  ✗ Limited realism                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Wireframes

```
WIREFRAMES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Representasi visual dari struktur halaman,                            │
│  tanpa styling detail (grayscale, no images)                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH WIREFRAME:                                                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ [≡]     LOGO                                    [👤] [🛒]     │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  Home  │  Products  │  About  │  Contact                       │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │                                                                 │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │                                                           │ │   │
│  │  │                    HERO IMAGE                             │ │   │
│  │  │                    800 x 400                              │ │   │
│  │  │                                                           │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                 │   │
│  │  Headline Goes Here                                             │   │
│  │  ─────────────────────────────────────────────────────────────  │   │
│  │  Subheading or description text goes here. Lorem ipsum dolor   │   │
│  │  sit amet, consectetur adipiscing elit.                        │   │
│  │                                                                 │   │
│  │  [  Primary Button  ]    [  Secondary  ]                        │   │
│  │                                                                 │   │
│  │  ─────────────────────────────────────────────────────────────  │   │
│  │                                                                 │   │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐   │   │
│  │  │           │  │           │  │           │  │           │   │   │
│  │  │  Feature  │  │  Feature  │  │  Feature  │  │  Feature  │   │   │
│  │  │     1     │  │     2     │  │     3     │  │     4     │   │   │
│  │  │           │  │           │  │           │  │           │   │   │
│  │  └───────────┘  └───────────┘  └───────────┘  └───────────┘   │   │
│  │                                                                 │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  Footer: Links | Privacy | Terms                   © 2024      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KONVENSI WIREFRAME:                                                   │
│                                                                         │
│  • Grayscale only (no colors except maybe blue for links)             │
│  • X atau lines untuk images                                           │
│  • Real or representative text                                         │
│  • Annotations untuk menjelaskan behavior                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TOOLS:                                                                 │
│  • Balsamiq (looks hand-drawn)                                        │
│  • Figma (with wireframe kit)                                         │
│  • Whimsical                                                           │
│  • Draw.io / Excalidraw                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. High-Fidelity Prototyping

### 3.1 Mockups

```
MOCKUPS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Static visual design dengan detail lengkap                            │
│  (colors, typography, images, branding)                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WIREFRAME → MOCKUP:                                                   │
│                                                                         │
│  WIREFRAME:                    MOCKUP:                                 │
│  ┌──────────────────┐         ┌──────────────────────────────┐        │
│  │ ═════════════    │         │ Welcome Back, John 👋        │        │
│  │ ──────────────   │    →    │ Let's explore new features  │        │
│  │ ────────         │         │ today!                       │        │
│  │ [  Button  ]     │         │ [ Get Started 🚀 ]           │        │
│  └──────────────────┘         └──────────────────────────────┘        │
│  Grayscale, structure          Full visual design                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ELEMEN MOCKUP:                                                        │
│                                                                         │
│  • Final colors (brand palette)                                        │
│  • Real typography (fonts, sizes, weights)                            │
│  • Actual images atau high-quality placeholders                       │
│  • Icons dalam final style                                            │
│  • Shadows, borders, effects                                          │
│  • Responsive variations                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN MOCKUP:                                                        │
│                                                                         │
│  • Client approval                                                     │
│  • Developer specifications                                            │
│  • Quality assurance reference                                         │
│  • Marketing previews                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TOOLS:                                                                 │
│  • Figma (most popular, collaborative)                                │
│  • Sketch (Mac only)                                                   │
│  • Adobe XD                                                            │
│  • Framer                                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Interactive Prototypes

```
INTERACTIVE PROTOTYPES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Prototype yang bisa di-click/tap dengan transisi antar screen         │
│  Mensimulasikan user experience tanpa full coding                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INTERACTION TYPES:                                                    │
│                                                                         │
│  1. CLICK/TAP                                                          │
│     Button → Navigate to new screen                                    │
│     ┌──────────────┐        ┌──────────────┐                          │
│     │              │        │              │                          │
│     │[ Sign Up ]───┼───────►│  Sign Up     │                          │
│     │              │  click │  Form        │                          │
│     └──────────────┘        └──────────────┘                          │
│                                                                         │
│  2. HOVER                                                              │
│     Element changes on mouse over                                      │
│     [Button]  →  [Button]                                             │
│     Default      Hover state (different color)                         │
│                                                                         │
│  3. DRAG                                                               │
│     Move elements                                                       │
│     [ Item ] ───drag───► [ New position ]                             │
│                                                                         │
│  4. SCROLL                                                             │
│     Reveal content                                                      │
│     ┌────────────────┐                                                 │
│     │ Current view   │                                                 │
│     │                │                                                 │
│     │    ▼ scroll    │                                                 │
│     │────────────────│                                                 │
│     │ Below fold     │                                                 │
│     └────────────────┘                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TRANSITIONS & ANIMATIONS:                                             │
│                                                                         │
│  • Instant: No animation                                              │
│  • Dissolve: Fade in/out                                              │
│  • Smart animate: Morph between states                                │
│  • Slide: Push in from direction                                      │
│  • Move in/out: Overlay from edge                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TOOLS:                                                                 │
│                                                                         │
│  DESIGN-BASED:                                                         │
│  • Figma prototyping                                                  │
│  • Sketch + InVision                                                  │
│  • Adobe XD                                                            │
│                                                                         │
│  CODE-BASED (higher fidelity):                                        │
│  • Framer                                                              │
│  • ProtoPie                                                            │
│  • Principle                                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Prototyping Techniques

### 4.1 Wizard of Oz

```
WIZARD OF OZ PROTOTYPING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Manusia (wizard) di balik layar mensimulasikan sistem                 │
│  User tidak tahu bahwa ada manusia yang mengoperasikan                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH USE CASES:                                                     │
│                                                                         │
│  1. VOICE ASSISTANT                                                    │
│     User berbicara ke "device"                                         │
│     Wizard di ruangan lain mengetik response                           │
│     Text-to-speech membacakan                                          │
│                                                                         │
│     User: "What's the weather?"                                        │
│        └─────────────┐                                                 │
│                      ▼                                                 │
│     ┌─────────────────────┐   ┌─────────────────────┐                 │
│     │   Device            │   │   Wizard            │                 │
│     │   🎤 ───────────────┼───┼──► Hears, types    │                 │
│     │   🔊 ◄──────────────┼───┼─── Response        │                 │
│     └─────────────────────┘   └─────────────────────┘                 │
│                                                                         │
│  2. CHATBOT                                                            │
│     Interface looks like AI bot                                        │
│     Human operator responds                                            │
│                                                                         │
│  3. RECOMMENDATION ENGINE                                              │
│     "Personalized" suggestions                                         │
│     Actually curated by human                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEUNTUNGAN:                                                           │
│  ✓ Test AI/ML concepts sebelum development                           │
│  ✓ Explore edge cases                                                 │
│  ✓ Understand user expectations                                       │
│                                                                         │
│  KETERBATASAN:                                                         │
│  ✗ Resource intensive (needs human operator)                          │
│  ✗ Not scalable                                                       │
│  ✗ Response time may vary                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Component-Based Prototyping

```
COMPONENT-BASED PROTOTYPING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Membuat reusable components untuk efisiensi dan konsistensi           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DESIGN SYSTEM COMPONENTS:                                             │
│                                                                         │
│  BUTTONS (dengan variants):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  [Primary Button]   [Secondary]   [Tertiary]   [Disabled]      │   │
│  │                                                                 │   │
│  │  States: Default | Hover | Active | Focus | Disabled           │   │
│  │  Sizes: Small | Medium | Large                                  │   │
│  │  With icon: [→ Continue] [← Back]                              │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INPUT FIELDS (dengan states):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │  Label                    Label *                               │   │
│  │  ┌──────────────────┐    ┌──────────────────┐                  │   │
│  │  │ Placeholder      │    │ Value entered    │                  │   │
│  │  └──────────────────┘    └──────────────────┘                  │   │
│  │  Default                  Filled                               │   │
│  │                                                                 │   │
│  │  Label                    Label *                               │   │
│  │  ┌──────────────────┐    ┌──────────────────┐                  │   │
│  │  │                  │    │ Error value      │                  │   │
│  │  └──────────────────┘    └──────────────────┘                  │   │
│  │  Focused (blue border)    Error (red border)                   │   │
│  │                           ⚠️ Error message                     │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BENEFIT:                                                               │
│  • Update sekali, propagate ke semua instances                        │
│  • Konsistensi terjaga                                                 │
│  • Faster prototyping                                                  │
│  • Easier handoff ke development                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Prototyping Process

### 5.1 Process Flow

```
PROTOTYPING PROCESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ITERATIVE PROTOTYPING CYCLE:                                          │
│                                                                         │
│            ┌────────────────┐                                          │
│            │    DEFINE      │                                          │
│            │   Scope &      │                                          │
│            │   Purpose      │                                          │
│            └───────┬────────┘                                          │
│                    │                                                    │
│                    ▼                                                    │
│            ┌────────────────┐                                          │
│       ┌───►│    CREATE      │                                          │
│       │    │   Prototype    │                                          │
│       │    └───────┬────────┘                                          │
│       │            │                                                    │
│       │            ▼                                                    │
│       │    ┌────────────────┐                                          │
│       │    │     TEST       │                                          │
│       │    │   with Users   │                                          │
│       │    └───────┬────────┘                                          │
│       │            │                                                    │
│       │            ▼                                                    │
│       │    ┌────────────────┐                                          │
│       │    │    LEARN       │                                          │
│       │    │   Gather       │                                          │
│       │    │   Insights     │                                          │
│       │    └───────┬────────┘                                          │
│       │            │                                                    │
│       └────────────┘                                                    │
│            ITERATE                                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. SKETCHING (Diverge)                                                │
│     Multiple ideas, quantity over quality                              │
│     Timeboxed: 30-60 minutes                                          │
│                                                                         │
│  2. LOW-FI PROTOTYPE (Converge)                                        │
│     Pick best concepts, wireframe                                      │
│     Quick iteration                                                    │
│                                                                         │
│  3. USABILITY TEST                                                     │
│     3-5 users is enough                                                │
│     Focus on specific tasks/questions                                  │
│                                                                         │
│  4. ITERATE                                                            │
│     Fix critical issues                                                │
│     Re-test if needed                                                   │
│                                                                         │
│  5. HIGH-FI PROTOTYPE                                                  │
│     When design is stable                                              │
│     Final visual polish                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 What to Prototype

```
MEMILIH APA YANG DI-PROTOTYPE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROTOTYPE UNTUK:                                                       │
│                                                                         │
│  1. CORE USER FLOWS                                                    │
│     Task-task utama yang paling sering dilakukan                       │
│     • Sign up / Login                                                  │
│     • Primary action (checkout, submit, etc)                           │
│     • Key workflows                                                    │
│                                                                         │
│  2. RISKY/UNCERTAIN AREAS                                              │
│     Fitur baru yang belum teruji                                       │
│     Interaksi yang kompleks                                            │
│     Hipotesis yang perlu divalidasi                                    │
│                                                                         │
│  3. DIFFERENTIATING FEATURES                                           │
│     Unique selling points                                              │
│     Competitive advantages                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TIDAK PERLU DI-PROTOTYPE (biasanya):                                  │
│                                                                         │
│  ✗ Standard patterns (login dengan email/password standar)            │
│  ✗ Static content pages                                               │
│  ✗ Admin/backend screens (kecuali itu fokus produk)                   │
│  ✗ Edge cases (save for later)                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PLANNING MATRIX:                                                       │
│                                                                         │
│                    UNCERTAINTY                                          │
│              LOW              HIGH                                      │
│         ┌──────────────┬──────────────┐                                │
│    HIGH │ Standard     │ PROTOTYPE!   │                                │
│  I      │ implementation│ Critical    │                                │
│  M      │              │ validation   │                                │
│  P      ├──────────────┼──────────────┤                                │
│  A LOW  │ Skip or      │ Consider     │                                │
│  C      │ minimal      │ quick test   │                                │
│  T      │              │              │                                │
│         └──────────────┴──────────────┘                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Tools Prototyping

```
TOOLS PROTOTYPING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LOW-FIDELITY:                                                         │
│  ─────────────                                                         │
│  • Paper & Pencil (free, fastest)                                     │
│  • Whimsical (online, easy)                                           │
│  • Balsamiq (wireframe-focused)                                       │
│  • Excalidraw (hand-drawn style)                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HIGH-FIDELITY:                                                        │
│  ─────────────                                                         │
│                                                                         │
│  FIGMA                                                                  │
│  ✓ Browser-based, collaborative                                       │
│  ✓ Free tier available                                                │
│  ✓ Large community, plugins                                           │
│  ✓ Design + prototype in one                                          │
│  Best for: Most teams, web/mobile                                      │
│                                                                         │
│  SKETCH                                                                 │
│  ✓ Mac-native, fast                                                   │
│  ✓ Established ecosystem                                              │
│  ✗ Mac only, needs plugins for prototyping                            │
│  Best for: Mac-based design teams                                      │
│                                                                         │
│  ADOBE XD                                                               │
│  ✓ Adobe integration                                                  │
│  ✓ Voice prototyping                                                  │
│  ✗ Smaller community                                                  │
│  Best for: Adobe ecosystem users                                       │
│                                                                         │
│  FRAMER                                                                 │
│  ✓ Code components                                                    │
│  ✓ Advanced interactions                                              │
│  ✗ Steeper learning curve                                             │
│  Best for: Complex interactions, code-savvy                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SPECIALIZED:                                                           │
│  ────────────                                                          │
│  • ProtoPie: Advanced interactions, sensors                           │
│  • Principle: Animation-focused                                        │
│  • Origami Studio (Facebook): Complex prototypes                      │
│  • InVision: Presentation, feedback                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CODED PROTOTYPES:                                                     │
│  ─────────────────                                                     │
│  • CodePen / CodeSandbox: Quick web                                   │
│  • Storybook: Component library                                        │
│  • React/Vue/Flutter: Full prototype                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Testing Prototypes

```
USABILITY TESTING DENGAN PROTOTYPE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TESTING SETUP:                                                         │
│                                                                         │
│  1. PARTICIPANTS                                                       │
│     • 5 users cukup untuk menemukan ~80% masalah                      │
│     • Rekrut dari target user                                         │
│     • Satu sesi 30-60 menit                                           │
│                                                                         │
│  2. TASKS                                                              │
│     • Berikan skenario, bukan instruksi                               │
│     • "Anda ingin membeli sepatu, bagaimana caranya?"                 │
│     • Bukan "Klik tombol cart lalu checkout"                          │
│                                                                         │
│  3. FACILITATION                                                       │
│     • Think aloud protocol                                             │
│     • Don't lead or help                                               │
│     • Ask "what are you thinking?"                                     │
│     • Observe behavior, not just words                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SCRIPT TEMPLATE:                                                      │
│                                                                         │
│  INTRO:                                                                │
│  "Kami sedang testing desain, bukan kemampuan Anda.                   │
│   Tidak ada jawaban benar atau salah.                                  │
│   Tolong sampaikan apa yang Anda pikirkan."                           │
│                                                                         │
│  TASKS:                                                                │
│  "Bayangkan Anda ingin... Bagaimana Anda akan melakukannya?"          │
│                                                                         │
│  PROBING:                                                              │
│  "Apa yang Anda harapkan terjadi?"                                    │
│  "Mengapa Anda klik itu?"                                             │
│  "Apa yang Anda cari?"                                                │
│                                                                         │
│  CLOSING:                                                              │
│  "Apa kesan pertama Anda?"                                            │
│  "Apa yang paling membingungkan?"                                     │
│  "Ada saran?"                                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  METRICS:                                                               │
│                                                                         │
│  • Task completion rate                                                │
│  • Time on task                                                        │
│  • Error rate                                                          │
│  • User satisfaction (post-task rating)                               │
│  • Qualitative observations                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Latihan

### Latihan 1: Paper Prototype
Buat paper prototype untuk aplikasi food delivery (5 screens: Home, Restaurant list, Menu, Cart, Checkout). Lakukan test dengan 2-3 teman.

### Latihan 2: Wireframe to Mockup
Buat wireframe untuk halaman product detail e-commerce, lalu transformasi menjadi high-fidelity mockup menggunakan Figma.

### Latihan 3: Interactive Prototype
Buat prototype interaktif untuk onboarding flow aplikasi fitness (3-4 screens dengan transisi).

---

## 9. Ringkasan

```
RINGKASAN PROTOTYPING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI                                                               │
│  Representasi produk untuk eksplorasi, komunikasi, dan testing         │
│                                                                         │
│  FIDELITY SPECTRUM                                                     │
│  Sketch → Paper → Wireframe → Mockup → Interactive Prototype          │
│                                                                         │
│  LOW-FIDELITY                                                          │
│  • Quick, cheap, disposable                                            │
│  • Testing concepts & flow                                             │
│  • Users feel comfortable criticizing                                  │
│                                                                         │
│  HIGH-FIDELITY                                                         │
│  • Realistic visual & interaction                                      │
│  • Usability testing                                                   │
│  • Developer handoff                                                   │
│                                                                         │
│  TECHNIQUES                                                             │
│  • Paper prototyping                                                   │
│  • Wizard of Oz (human simulates system)                              │
│  • Component-based (reusable elements)                                 │
│                                                                         │
│  PROCESS                                                                │
│  Define → Create → Test → Learn → Iterate                              │
│                                                                         │
│  KEY TOOLS                                                              │
│  • Low-fi: Paper, Balsamiq, Whimsical                                 │
│  • High-fi: Figma, Sketch, Adobe XD                                   │
│  • Advanced: Framer, ProtoPie                                         │
│                                                                         │
│  TESTING                                                               │
│  • 5 users finds ~80% of issues                                       │
│  • Give scenarios, not instructions                                    │
│  • Think aloud protocol                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Snyder, C. "Paper Prototyping"
2. Buxton, B. "Sketching User Experiences"
3. Warfel, T.Z. "Prototyping: A Practitioner's Guide"
4. Houde, S. & Hill, C. "What do Prototypes Prototype?"
5. Figma Documentation
