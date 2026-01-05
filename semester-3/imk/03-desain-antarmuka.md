# Desain Antarmuka (Interface Design)
**Persona:** Dr. Maya Sari, S.Kom., M.T.
**Mata Kuliah:** Interaksi Manusia dan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** interface design, UI components, layout, typography, color theory, visual hierarchy, design patterns, responsive design

---

## 1. Prinsip Desain Antarmuka

### 1.1 Prinsip Dasar

```
PRINSIP-PRINSIP DESAIN ANTARMUKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CLARITY (Kejelasan)                                                │
│  ─────────────────────                                                 │
│  Antarmuka harus jelas dan mudah dipahami                              │
│                                                                         │
│  ✓ Label yang deskriptif                                              │
│  ✓ Ikon dengan makna jelas                                            │
│  ✓ Feedback yang informatif                                           │
│  ✗ Jargon teknis yang membingungkan                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. CONSISTENCY (Konsistensi)                                          │
│  ────────────────────────────                                          │
│  Elemen serupa harus berperilaku serupa                                │
│                                                                         │
│  INTERNAL: Konsisten dalam aplikasi                                    │
│  • Same button style everywhere                                        │
│  • Same terminology                                                    │
│  • Same interaction patterns                                           │
│                                                                         │
│  EXTERNAL: Konsisten dengan platform/konvensi                          │
│  • Ctrl+S untuk save (Windows)                                        │
│  • Cmd+S untuk save (Mac)                                              │
│  • Hamburger menu = navigation                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. FEEDBACK                                                           │
│  ──────────                                                            │
│  Sistem harus merespons setiap aksi user                               │
│                                                                         │
│  • Visual: Button berubah saat hover/click                            │
│  • Auditory: Sound saat notification                                  │
│  • Haptic: Vibration pada mobile                                      │
│                                                                         │
│  Response Time Guidelines:                                              │
│  • 0.1 sec: Instant feeling                                           │
│  • 1.0 sec: Uninterrupted thinking                                    │
│  • 10 sec: Keep attention (show progress)                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. AFFORDANCE                                                         │
│  ─────────────                                                         │
│  Desain yang menunjukkan cara penggunaannya                            │
│                                                                         │
│  [  Button  ]  ← Raised, looks clickable                               │
│                                                                         │
│  Slider: ○───────●───────○ ← Shows drag interaction                   │
│                                                                         │
│  Link: Underlined text suggests clickability                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  5. SIMPLICITY                                                         │
│  ─────────────                                                         │
│  "Perfection is achieved not when there is nothing more to add,        │
│   but when there is nothing left to take away" - Antoine de Saint-Exup│
│                                                                         │
│  ✓ Remove unnecessary elements                                        │
│  ✓ Progressive disclosure                                             │
│  ✓ Focus on primary tasks                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Prinsip Visual Design

```
PRINSIP VISUAL DESIGN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. VISUAL HIERARCHY                                                   │
│  ────────────────────                                                  │
│  Mengatur elemen berdasarkan tingkat kepentingan                       │
│                                                                         │
│  ╔═══════════════════════════════════════════╗                         │
│  ║         MAIN HEADLINE                     ║  ← Largest, boldest    │
│  ╠═══════════════════════════════════════════╣                         │
│  ║    Secondary heading here                 ║  ← Medium size         │
│  ╠═══════════════════════════════════════════╣                         │
│  ║    Body text with regular weight and      ║  ← Normal size         │
│  ║    size for detailed content...           ║                        │
│  ╠═══════════════════════════════════════════╣                         │
│  ║         [Primary CTA]  [Secondary]        ║  ← Action emphasis     │
│  ╚═══════════════════════════════════════════╝                         │
│                                                                         │
│  Tools untuk hierarchy:                                                 │
│  • Size & Scale                                                        │
│  • Color & Contrast                                                    │
│  • Typography weight                                                   │
│  • Whitespace                                                          │
│  • Position                                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. BALANCE                                                            │
│  ───────────                                                           │
│  Distribusi visual yang seimbang                                       │
│                                                                         │
│  SYMMETRICAL:        ASYMMETRICAL:                                     │
│  ┌───┬───┬───┐       ┌─────────┬───┐                                  │
│  │ A │ B │ C │       │  Large  │ S │                                  │
│  └───┴───┴───┘       │  Item   │ M │                                  │
│  (formal, stable)    └─────────┴───┘                                  │
│                      (dynamic, interesting)                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. CONTRAST                                                           │
│  ───────────                                                           │
│  Perbedaan yang membuat elemen menonjol                                │
│                                                                         │
│  • Light vs Dark                                                       │
│  • Large vs Small                                                      │
│  • Thick vs Thin                                                       │
│  • Colorful vs Neutral                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. ALIGNMENT                                                          │
│  ────────────                                                          │
│  Elemen yang aligned menciptakan visual connection                     │
│                                                                         │
│  ✗ Random placement:    ✓ Aligned:                                    │
│     Name: [____]          Name:    [__________]                        │
│   Email: [______]         Email:   [__________]                        │
│      Phone: [___]         Phone:   [__________]                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  5. PROXIMITY                                                          │
│  ────────────                                                          │
│  Elemen yang terkait harus berdekatan                                  │
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────┐                              │
│  │ Username        │  │ Remember me     │                              │
│  │ [____________] │  │ [ ] Keep logged │                              │
│  │                 │  │                 │                              │
│  │ Password        │  │ [  Login  ]     │                              │
│  │ [____________] │  │                 │                              │
│  └─────────────────┘  └─────────────────┘                              │
│     Input Group          Action Group                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Elemen Antarmuka

### 2.1 Komponen Input

```
KOMPONEN INPUT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TEXT INPUT                                                             │
│  ───────────                                                           │
│                                                                         │
│  Single line:                                                           │
│  ┌───────────────────────────────────────────┐                         │
│  │ Enter your email...                       │                         │
│  └───────────────────────────────────────────┘                         │
│                                                                         │
│  Multi-line (textarea):                                                │
│  ┌───────────────────────────────────────────┐                         │
│  │ Write your message here...                │                         │
│  │                                           │                         │
│  │                                           │                         │
│  └───────────────────────────────────────────┘                         │
│                                                                         │
│  With validation:                                                       │
│  Email *                                                                │
│  ┌───────────────────────────────────────────┐                         │
│  │ invalid-email                             │                         │
│  └───────────────────────────────────────────┘                         │
│  ⚠️ Please enter a valid email address                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SELECTION CONTROLS                                                    │
│  ───────────────────                                                   │
│                                                                         │
│  Checkbox (multiple selection):                                        │
│  [✓] Option A                                                          │
│  [✓] Option B                                                          │
│  [ ] Option C                                                          │
│                                                                         │
│  Radio buttons (single selection):                                     │
│  (●) Option 1                                                          │
│  (○) Option 2                                                          │
│  (○) Option 3                                                          │
│                                                                         │
│  Toggle/Switch:                                                         │
│  Dark Mode   ○────● ON                                                 │
│  Notifications ●────○ OFF                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DROPDOWN & SELECT                                                     │
│  ─────────────────                                                     │
│                                                                         │
│  Standard dropdown:                                                     │
│  ┌─────────────────────────────────┬──┐                                │
│  │ Select an option...             │▼│                                │
│  └─────────────────────────────────┴──┘                                │
│                                                                         │
│  Searchable dropdown:                                                   │
│  ┌─────────────────────────────────┬──┐                                │
│  │ 🔍 Search countries...          │▼│                                │
│  ├─────────────────────────────────────┤                               │
│  │ Afghanistan                         │                               │
│  │ Albania                             │                               │
│  │ Algeria                             │                               │
│  │ ...                                 │                               │
│  └─────────────────────────────────────┘                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SLIDERS                                                               │
│  ────────                                                              │
│                                                                         │
│  Continuous:                                                            │
│  Volume  ○═══════●═══════════○  75%                                   │
│                                                                         │
│  Discrete:                                                              │
│  Rating  ●     ●     ●     ○     ○                                    │
│          1     2     3     4     5                                      │
│                                                                         │
│  Range:                                                                 │
│  Price   ●══════════════════●                                         │
│          $50              $500                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Komponen Navigasi

```
KOMPONEN NAVIGASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NAVIGATION BAR                                                        │
│  ───────────────                                                       │
│                                                                         │
│  Desktop:                                                               │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ [Logo]   Home   Products▼   About   Contact     🔍   [Login]   │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  Mobile (Hamburger):                                                    │
│  ┌──────────────────────┐                                              │
│  │ [☰]    [Logo]   [🔍] │                                             │
│  └──────────────────────┘                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BREADCRUMBS                                                           │
│  ───────────                                                           │
│                                                                         │
│  Home > Products > Electronics > Smartphones                           │
│                                                                         │
│  Use case: Deep hierarchy, help user understand location               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TABS                                                                   │
│  ─────                                                                 │
│                                                                         │
│  ┌─────────┬─────────┬─────────┐───────────────────┐                   │
│  │ General │ Profile │ Security│                   │                   │
│  ├─────────┴─────────┴─────────┴───────────────────┤                   │
│  │                                                 │                   │
│  │  Tab content here...                            │                   │
│  │                                                 │                   │
│  └─────────────────────────────────────────────────┘                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SIDEBAR                                                               │
│  ────────                                                              │
│                                                                         │
│  ┌────────────────┬────────────────────────────────────────────┐       │
│  │ 📊 Dashboard   │                                            │       │
│  │ 👤 Users       │     Main Content Area                      │       │
│  │ 📦 Products    │                                            │       │
│  │ 📈 Analytics   │                                            │       │
│  │ ⚙️ Settings   │                                            │       │
│  └────────────────┴────────────────────────────────────────────┘       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PAGINATION                                                            │
│  ───────────                                                           │
│                                                                         │
│  [<] [1] [2] [3] ... [10] [>]                                         │
│                                                                         │
│  Or: Load More button                                                  │
│  Or: Infinite scroll                                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BOTTOM NAVIGATION (Mobile)                                            │
│  ──────────────────────────                                            │
│                                                                         │
│  ┌─────────────────────────────────────┐                               │
│  │   🏠      🔍      ➕      👤      ⚙️   │                            │
│  │  Home  Search   Add   Profile Settings│                             │
│  └─────────────────────────────────────┘                               │
│                                                                         │
│  Best practices:                                                        │
│  • 3-5 items max                                                       │
│  • Most important actions                                              │
│  • Clear icons with labels                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Komponen Feedback

```
KOMPONEN FEEDBACK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALERTS / NOTIFICATIONS                                                │
│  ───────────────────────                                               │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ✅ Success: Your changes have been saved.                   [×]│   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ⚠️ Warning: You have unsaved changes.                       [×]│   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ❌ Error: Unable to save. Please try again.                 [×]│   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ℹ️ Info: A new version is available.              [Update Now]│   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TOAST NOTIFICATIONS                                                   │
│  ────────────────────                                                  │
│  Temporary, auto-dismiss notifications                                  │
│                                                                         │
│                              ┌────────────────────────┐                │
│                              │ ✓ File uploaded       │                │
│  Main Content                │                       │                │
│                              └────────────────────────┘                │
│                              (disappears after 3-5 sec)                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROGRESS INDICATORS                                                   │
│  ────────────────────                                                  │
│                                                                         │
│  Determinate (known duration):                                         │
│  Uploading...                                                          │
│  ████████████████░░░░░░░░░░░░░░░░ 60%                                  │
│                                                                         │
│  Indeterminate (unknown duration):                                     │
│  Loading...                                                            │
│  ○ ○ ○  or  ⟳  or  ████▒▒▒▒████                                       │
│                                                                         │
│  Skeleton loading:                                                      │
│  ┌─────────────────────────────────────┐                               │
│  │ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│                              │
│  │ ░░░░░░░░░░░░░░░░░░               │                               │
│  │ ░░░░░░░░░░░░░░░░░░░░░░░           │                               │
│  └─────────────────────────────────────┘                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MODALS / DIALOGS                                                      │
│  ─────────────────                                                     │
│                                                                         │
│  ┌─────────────────────────────────────────────┐                       │
│  │  Delete Item?                           [×] │                       │
│  ├─────────────────────────────────────────────┤                       │
│  │                                             │                       │
│  │  Are you sure you want to delete this item? │                       │
│  │  This action cannot be undone.              │                       │
│  │                                             │                       │
│  ├─────────────────────────────────────────────┤                       │
│  │              [Cancel]    [Delete]           │                       │
│  └─────────────────────────────────────────────┘                       │
│                                                                         │
│  Best practices:                                                        │
│  • Use sparingly (interrupts flow)                                     │
│  • Clear title and message                                             │
│  • Primary action on right                                             │
│  • Allow Escape to close                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Tipografi

### 3.1 Prinsip Tipografi

```
TIPOGRAFI DALAM UI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FONT FAMILIES                                                         │
│  ─────────────                                                         │
│                                                                         │
│  SERIF: Formal, traditional, print                                     │
│  "Times New Roman, Georgia"                                            │
│                                                                         │
│  SANS-SERIF: Modern, clean, digital-friendly                          │
│  "Helvetica, Arial, Roboto, Inter"                                     │
│                                                                         │
│  MONOSPACE: Code, technical content                                    │
│  "Courier, Fira Code, JetBrains Mono"                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPE SCALE                                                            │
│  ───────────                                                           │
│                                                                         │
│  Header 1    │ 32px / 2rem      Bold                                   │
│  ─────────────────────────────────────                                 │
│  Header 2    │ 24px / 1.5rem    Bold                                   │
│  ─────────────────────────────────────                                 │
│  Header 3    │ 20px / 1.25rem   Semi-bold                              │
│  ─────────────────────────────────────                                 │
│  Body        │ 16px / 1rem      Regular                                │
│  ─────────────────────────────────────                                 │
│  Small       │ 14px / 0.875rem  Regular                                │
│  ─────────────────────────────────────                                 │
│  Caption     │ 12px / 0.75rem   Regular                                │
│                                                                         │
│  Golden ratio: 1.618 atau scale: 1.2, 1.25, 1.333                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LINE HEIGHT (Leading)                                                 │
│  ──────────────────────                                                │
│                                                                         │
│  Headlines: 1.1 - 1.2 × font-size                                     │
│  Body text: 1.4 - 1.6 × font-size                                     │
│                                                                         │
│  Too tight:                    Good:                                   │
│  Lorem ipsum dolor sit         Lorem ipsum dolor sit                   │
│  amet, consectetur             amet, consectetur                       │
│  adipiscing elit. Sed          adipiscing elit. Sed                    │
│  do eiusmod tempor.            do eiusmod tempor.                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LINE LENGTH                                                           │
│  ───────────                                                           │
│  Optimal: 45-75 characters per line                                    │
│  Max readable: 80-90 characters                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FONT PAIRING                                                          │
│  ─────────────                                                         │
│                                                                         │
│  ✓ Contrasting but harmonious                                         │
│    Sans-serif headers + Serif body                                     │
│    Bold headers + Light body                                           │
│                                                                         │
│  ✗ Too similar (no contrast)                                          │
│  ✗ More than 2-3 fonts                                                │
│                                                                         │
│  Popular combinations:                                                  │
│  • Playfair Display + Source Sans Pro                                 │
│  • Montserrat + Merriweather                                          │
│  • Roboto + Roboto Slab                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Teori Warna

### 4.1 Color Theory Basics

```
TEORI WARNA UNTUK UI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COLOR WHEEL                                                           │
│  ────────────                                                          │
│                                                                         │
│              Yellow                                                     │
│          ╱          ╲                                                  │
│      Yellow-        Yellow-                                            │
│      Green          Orange                                             │
│       │                 │                                              │
│    Green ─────────── Orange                                            │
│       │                 │                                              │
│      Cyan           Red-                                               │
│          ╲        Orange                                               │
│              Blue                                                       │
│          ╱          ╲                                                  │
│      Blue-          Violet                                             │
│      Cyan                                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COLOR HARMONIES                                                       │
│  ────────────────                                                      │
│                                                                         │
│  MONOCHROMATIC: Satu warna, variasi shade                              │
│  ■ ■ ■ ■ (light to dark blue)                                         │
│                                                                         │
│  COMPLEMENTARY: Berseberangan di color wheel                           │
│  ■ + ■ (Blue + Orange)                                                │
│  High contrast, vibrant                                                 │
│                                                                         │
│  ANALOGOUS: Bersebelahan di color wheel                                │
│  ■ ■ ■ (Blue, Blue-Green, Green)                                      │
│  Harmonious, comfortable                                                │
│                                                                         │
│  TRIADIC: 3 warna dengan jarak sama                                    │
│  ■ ■ ■ (Red, Yellow, Blue)                                            │
│  Balanced, vibrant                                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COLOR PROPERTIES                                                      │
│  ─────────────────                                                     │
│                                                                         │
│  HUE: The pure color (red, blue, green)                                │
│                                                                         │
│  SATURATION: Intensity (vibrant ↔ muted)                              │
│  ████████ High    ░░░░░░░░ Low                                        │
│                                                                         │
│  VALUE/BRIGHTNESS: Light ↔ Dark                                       │
│  ████████ Light   ░░░░░░░░ Dark                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Menggunakan Warna dalam UI

```
WARNA DALAM UI DESIGN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COLOR SYSTEM                                                          │
│  ─────────────                                                         │
│                                                                         │
│  PRIMARY: Brand color, main actions                                    │
│  ████ #2563EB (Blue)                                                  │
│                                                                         │
│  SECONDARY: Supporting actions                                         │
│  ████ #7C3AED (Purple)                                                │
│                                                                         │
│  NEUTRAL: Backgrounds, text, borders                                   │
│  ████ #1F2937 (Gray-900 - Text)                                       │
│  ████ #6B7280 (Gray-500 - Secondary text)                             │
│  ████ #F3F4F6 (Gray-100 - Background)                                 │
│  ████ #FFFFFF (White)                                                 │
│                                                                         │
│  SEMANTIC COLORS:                                                      │
│  ████ #10B981 Success (Green)                                         │
│  ████ #F59E0B Warning (Amber)                                         │
│  ████ #EF4444 Error (Red)                                             │
│  ████ #3B82F6 Info (Blue)                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  60-30-10 RULE                                                         │
│  ──────────────                                                        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│   │
│  │░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│   │
│  │░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│   │
│  │░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│   │
│  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓                                        │   │
│  │████                                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  60% Dominant (background, large areas)                                │
│  30% Secondary (cards, sections)                                       │
│  10% Accent (CTAs, highlights)                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTRAST RATIOS (WCAG 2.1)                                            │
│  ──────────────────────────                                            │
│                                                                         │
│  AA Standard:                                                           │
│  • Normal text: 4.5:1 minimum                                         │
│  • Large text (24px+): 3:1 minimum                                    │
│                                                                         │
│  AAA Standard:                                                          │
│  • Normal text: 7:1 minimum                                           │
│  • Large text: 4.5:1 minimum                                          │
│                                                                         │
│  Tools: WebAIM Contrast Checker, Stark plugin                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Layout dan Grid System

### 5.1 Grid Systems

```
GRID SYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  12-COLUMN GRID                                                        │
│  ───────────────                                                       │
│                                                                         │
│  ┌─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┐                                            │
│  │1│2│3│4│5│6│7│8│9│10│11│12│                                          │
│  └─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴─┘                                            │
│                                                                         │
│  Full width (12 columns):                                               │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                        Header                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  Two columns (6+6):                                                     │
│  ┌─────────────────────────────┬─────────────────────────────┐         │
│  │         Column 1            │         Column 2            │         │
│  └─────────────────────────────┴─────────────────────────────┘         │
│                                                                         │
│  Sidebar layout (3+9):                                                  │
│  ┌─────────┬─────────────────────────────────────────────────┐         │
│  │         │                                                 │         │
│  │ Sidebar │              Main Content                       │         │
│  │         │                                                 │         │
│  └─────────┴─────────────────────────────────────────────────┘         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  GRID TERMINOLOGY                                                      │
│  ─────────────────                                                     │
│                                                                         │
│        Margin    Column   Gutter   Column    Margin                    │
│          │          │       │        │         │                       │
│          ▼          ▼       ▼        ▼         ▼                       │
│  ┌──────┬──────────┬───┬──────────┬──────┐                             │
│  │      │██████████│   │██████████│      │                             │
│  │      │██████████│   │██████████│      │                             │
│  │      │██████████│   │██████████│      │                             │
│  └──────┴──────────┴───┴──────────┴──────┘                             │
│                                                                         │
│  • Margin: Space outside grid                                          │
│  • Gutter: Space between columns (16px, 24px, 32px)                   │
│  • Column: Content area                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON BREAKPOINTS                                                    │
│  ───────────────────                                                   │
│                                                                         │
│  │ Mobile      │ Tablet      │ Desktop     │ Large       │            │
│  │ < 640px     │ 640-1024px  │ 1024-1280px │ > 1280px    │            │
│  │ 4 columns   │ 8 columns   │ 12 columns  │ 12 columns  │            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Layout Patterns

```
LAYOUT PATTERNS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SINGLE COLUMN                                                      │
│  ─────────────────                                                     │
│  ┌───────────────────────────┐                                         │
│  │         Header            │                                         │
│  ├───────────────────────────┤                                         │
│  │                           │                                         │
│  │         Content           │                                         │
│  │                           │                                         │
│  ├───────────────────────────┤                                         │
│  │         Footer            │                                         │
│  └───────────────────────────┘                                         │
│  Use: Mobile, landing pages, blog posts                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. TWO-COLUMN (Sidebar)                                               │
│  ────────────────────────                                              │
│  ┌───────────────────────────────────────┐                             │
│  │              Header                   │                             │
│  ├─────────┬─────────────────────────────┤                             │
│  │         │                             │                             │
│  │ Sidebar │        Main Content         │                             │
│  │         │                             │                             │
│  ├─────────┴─────────────────────────────┤                             │
│  │              Footer                   │                             │
│  └───────────────────────────────────────┘                             │
│  Use: Dashboards, documentation, admin panels                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. CARD LAYOUT / GRID                                                 │
│  ─────────────────────────                                             │
│  ┌─────────────────────────────────────────────────────────────┐       │
│  │                          Header                             │       │
│  ├─────────────────────────────────────────────────────────────┤       │
│  │ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐        │       │
│  │ │   Card   │ │   Card   │ │   Card   │ │   Card   │        │       │
│  │ │    1     │ │    2     │ │    3     │ │    4     │        │       │
│  │ └──────────┘ └──────────┘ └──────────┘ └──────────┘        │       │
│  │ ┌──────────┐ ┌──────────┐                                   │       │
│  │ │   Card   │ │   Card   │                                   │       │
│  │ │    5     │ │    6     │                                   │       │
│  │ └──────────┘ └──────────┘                                   │       │
│  └─────────────────────────────────────────────────────────────┘       │
│  Use: E-commerce, galleries, social feeds                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. HOLY GRAIL                                                         │
│  ──────────────                                                        │
│  ┌───────────────────────────────────────────────────────┐             │
│  │                       Header                          │             │
│  ├─────────┬───────────────────────────────────┬─────────┤             │
│  │         │                                   │         │             │
│  │  Left   │           Main Content            │  Right  │             │
│  │ Sidebar │                                   │ Sidebar │             │
│  │         │                                   │         │             │
│  ├─────────┴───────────────────────────────────┴─────────┤             │
│  │                       Footer                          │             │
│  └───────────────────────────────────────────────────────┘             │
│  Use: Complex applications, portals                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Responsive Design

### 6.1 Prinsip Responsive

```
RESPONSIVE DESIGN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Design yang menyesuaikan layout berdasarkan ukuran layar              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MOBILE FIRST vs DESKTOP FIRST                                         │
│                                                                         │
│  MOBILE FIRST (Recommended):                                           │
│  • Design untuk mobile dahulu                                          │
│  • Progressively enhance untuk layar besar                             │
│  • Focus on essential content                                          │
│                                                                         │
│  Mobile          Tablet           Desktop                              │
│  ┌─────┐        ┌─────────┐      ┌───────────────┐                     │
│  │  □  │   →    │  □   □  │  →   │  □   □   □    │                    │
│  │  □  │        │  □   □  │      │               │                     │
│  │  □  │        │         │      │               │                     │
│  └─────┘        └─────────┘      └───────────────┘                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RESPONSIVE PATTERNS                                                   │
│                                                                         │
│  1. FLUID GRIDS                                                        │
│     Gunakan % atau fr, bukan fixed px                                  │
│                                                                         │
│  2. FLEXIBLE IMAGES                                                    │
│     max-width: 100%; height: auto;                                     │
│                                                                         │
│  3. MEDIA QUERIES                                                      │
│     @media (min-width: 768px) { ... }                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTENT ADAPTATION                                                    │
│                                                                         │
│  REFLOW: Columns stack vertically                                     │
│  Desktop:  [A][B][C]  →  Mobile: [A]                                  │
│                                  [B]                                   │
│                                  [C]                                   │
│                                                                         │
│  REVEAL/HIDE: Show/hide elements                                       │
│  Desktop: Full menu visible                                            │
│  Mobile: Hamburger menu                                                │
│                                                                         │
│  RESIZE: Make elements smaller/larger                                  │
│  Desktop: Large hero image                                             │
│  Mobile: Smaller hero or cropped                                       │
│                                                                         │
│  REPOSITION: Move elements                                             │
│  Desktop: Sidebar on left                                              │
│  Mobile: Navigation at bottom                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Design Patterns

### 7.1 Common UI Patterns

```
COMMON UI DESIGN PATTERNS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORM PATTERNS                                                         │
│  ─────────────                                                         │
│                                                                         │
│  INLINE VALIDATION:                                                     │
│  Email *                                                                │
│  ┌─────────────────────────────────┐                                   │
│  │ user@example.com                │ ✓                                 │
│  └─────────────────────────────────┘                                   │
│                                                                         │
│  PASSWORD STRENGTH:                                                     │
│  Password                                                               │
│  ┌─────────────────────────────────┐                                   │
│  │ ••••••••••                      │                                   │
│  └─────────────────────────────────┘                                   │
│  ████████░░░░░░░░ Strong                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WIZARD / STEPPER:                                                     │
│  ───────────────────                                                   │
│  ●━━━━━━○━━━━━━○━━━━━━○                                               │
│  Step 1  Step 2  Step 3  Step 4                                        │
│  Account Details  Payment  Review                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAZY REGISTRATION:                                                    │
│  ──────────────────                                                    │
│  Let users explore before requiring signup                              │
│  1. Browse products (no account)                                       │
│  2. Add to cart (no account)                                           │
│  3. Checkout → Create account / Guest checkout                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROGRESSIVE DISCLOSURE:                                               │
│  ────────────────────────                                              │
│  Show only essential info initially                                    │
│                                                                         │
│  ┌─────────────────────────────────────┐                               │
│  │ Basic Options                       │                               │
│  │ [✓] Enable feature                  │                               │
│  │                                     │                               │
│  │ ▶ Advanced Options                  │ ← Collapsed by default       │
│  └─────────────────────────────────────┘                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UNDO / FORGIVING ACTIONS:                                             │
│  ──────────────────────────                                            │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────┐           │
│  │ Message deleted.                              [Undo]   │           │
│  └─────────────────────────────────────────────────────────┘           │
│                                                                         │
│  Instead of "Are you sure?" → Do it, but allow undo                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EMPTY STATES:                                                         │
│  ──────────────                                                        │
│  ┌─────────────────────────────────────────────────────────┐           │
│  │                                                         │           │
│  │                    📭                                   │           │
│  │               No messages yet                           │           │
│  │                                                         │           │
│  │        Start a conversation with someone!               │           │
│  │                                                         │           │
│  │              [Send First Message]                       │           │
│  │                                                         │           │
│  └─────────────────────────────────────────────────────────┘           │
│                                                                         │
│  Elements: Icon, title, description, CTA                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Latihan

### Latihan 1: Visual Hierarchy
Redesign halaman artikel berita dengan menerapkan prinsip visual hierarchy. Tunjukkan penggunaan size, color, dan whitespace.

### Latihan 2: Color System
Buat color system untuk aplikasi mobile dengan primary, secondary, neutral, dan semantic colors. Pastikan memenuhi WCAG contrast requirements.

### Latihan 3: Responsive Layout
Sketsa layout responsive untuk portfolio website: mobile (1 kolom), tablet (2 kolom), desktop (3 kolom + sidebar).

---

## 9. Ringkasan

```
RINGKASAN DESAIN ANTARMUKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP DASAR                                                         │
│  • Clarity, Consistency, Feedback, Affordance, Simplicity              │
│                                                                         │
│  VISUAL DESIGN                                                         │
│  • Hierarchy: Guide user attention                                     │
│  • Balance, Contrast, Alignment, Proximity                             │
│                                                                         │
│  KOMPONEN UI                                                           │
│  • Input: Text, checkbox, radio, dropdown, slider                      │
│  • Navigation: Navbar, breadcrumbs, tabs, sidebar                      │
│  • Feedback: Alerts, toasts, progress, modals                          │
│                                                                         │
│  TIPOGRAFI                                                             │
│  • Type scale, line-height (1.4-1.6), 45-75 chars/line                │
│  • Max 2-3 fonts                                                       │
│                                                                         │
│  WARNA                                                                 │
│  • 60-30-10 rule                                                       │
│  • Contrast ratios: 4.5:1 normal, 3:1 large text                      │
│                                                                         │
│  LAYOUT                                                                 │
│  • 12-column grid                                                      │
│  • Patterns: Single column, sidebar, card, holy grail                  │
│                                                                         │
│  RESPONSIVE                                                            │
│  • Mobile-first                                                        │
│  • Reflow, reveal/hide, resize, reposition                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Lidwell, W. et al. "Universal Principles of Design"
2. Krug, S. "Don't Make Me Think"
3. Tidwell, J. "Designing Interfaces"
4. Material Design Guidelines (Google)
5. Human Interface Guidelines (Apple)
