# Mobile UX Design
**Persona:** Dr. Maya Sari, S.Kom., M.T.
**Mata Kuliah:** Interaksi Manusia dan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** mobile UX, responsive design, touch interface, gestures, iOS, Android, Material Design, Human Interface Guidelines

---

## 1. Pengantar Mobile UX

### 1.1 Mobile vs Desktop

```
PERBEDAAN MOBILE DAN DESKTOP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                    MOBILE              DESKTOP                         │
│                    ──────              ───────                         │
│                                                                         │
│  SCREEN SIZE       Small (4-7")        Large (13-27"+)                │
│                    ┌────────┐          ┌─────────────────┐            │
│                    │        │          │                 │            │
│                    │        │          │                 │            │
│                    └────────┘          │                 │            │
│                                        └─────────────────┘            │
│                                                                         │
│  INPUT             Touch (finger)      Mouse + Keyboard               │
│                    Imprecise           Precise                        │
│                    ~44pt target        ~24px target                   │
│                                                                         │
│  CONTEXT           On-the-go           Desk/stationary                │
│                    Distracted          Focused                        │
│                    Short sessions      Longer sessions                │
│                                                                         │
│  ORIENTATION       Portrait mainly     Landscape mainly               │
│                    Can rotate          Fixed                          │
│                                                                         │
│  CONNECTIVITY      Variable (LTE/3G)   Stable (WiFi/ethernet)         │
│                    May be offline      Always online                  │
│                                                                         │
│  HARDWARE          Camera, GPS,        Limited sensors                │
│                    accelerometer,      More processing                │
│                    biometrics          power                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IMPLIKASI DESAIN:                                                     │
│                                                                         │
│  • Prioritize content (less space)                                    │
│  • Larger touch targets                                               │
│  • Single-column layouts                                              │
│  • Optimize for speed                                                 │
│  • Consider offline support                                           │
│  • Leverage device capabilities                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Mobile-First Design

```
MOBILE-FIRST APPROACH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  Desain untuk mobile terlebih dahulu,                                  │
│  kemudian enhance untuk screen yang lebih besar                        │
│                                                                         │
│  Traditional (Desktop-first):                                          │
│  Desktop → Tablet → Mobile (shrink down)                              │
│                                                                         │
│  Mobile-first:                                                          │
│  Mobile → Tablet → Desktop (enhance up)                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA MOBILE-FIRST:                                                 │
│                                                                         │
│  1. FOKUS PADA ESSENTIALS                                              │
│     Small screen → forces prioritization                              │
│     Apa yang BENAR-BENAR penting?                                     │
│                                                                         │
│  2. PERFORMANCE                                                        │
│     Mobile constraints → lean code                                    │
│     Tidak load assets yang tidak perlu                                │
│                                                                         │
│  3. PROGRESSIVE ENHANCEMENT                                            │
│     Baseline untuk semua                                              │
│     Enhancements for capable devices                                  │
│                                                                         │
│  4. MOBILE TRAFFIC DOMINANCE                                           │
│     ~60% of web traffic is mobile (2024)                              │
│     Mobile users expect good experience                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CSS MOBILE-FIRST:                                                     │
│                                                                         │
│  /* Base styles = Mobile */                                            │
│  .container {                                                          │
│    width: 100%;                                                        │
│    padding: 16px;                                                      │
│  }                                                                      │
│                                                                         │
│  /* Tablet and up */                                                   │
│  @media (min-width: 768px) {                                          │
│    .container {                                                        │
│      width: 750px;                                                     │
│      padding: 24px;                                                    │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
│  /* Desktop and up */                                                  │
│  @media (min-width: 1024px) {                                         │
│    .container {                                                        │
│      width: 960px;                                                     │
│    }                                                                    │
│  }                                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Touch Interface Design

### 2.1 Touch Target Size

```
TOUCH TARGET SIZE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MINIMUM TOUCH TARGET:                                                 │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────┐      │
│  │                                                              │      │
│  │   Apple HIG:    44 × 44 pt (~7mm)                           │      │
│  │   Material:     48 × 48 dp (~7mm)                           │      │
│  │   WCAG 2.5.5:   44 × 44 CSS px                              │      │
│  │                                                              │      │
│  └──────────────────────────────────────────────────────────────┘      │
│                                                                         │
│  VISUAL:                                                                │
│                                                                         │
│  ┌──────────────────────────┐                                          │
│  │   ┌────────────────────┐ │                                          │
│  │   │                    │ │  Visual element (icon/text)             │
│  │   │        24dp        │ │                                          │
│  │   │                    │ │                                          │
│  │   └────────────────────┘ │                                          │
│  │                          │  Touch target (invisible)               │
│  │          48dp            │                                          │
│  └──────────────────────────┘                                          │
│                                                                         │
│  → Touch target bisa lebih besar dari elemen visual                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SPACING BETWEEN TARGETS:                                              │
│                                                                         │
│  Minimum 8dp gap between touch targets                                 │
│                                                                         │
│  ✗ WRONG:                      ✓ CORRECT:                             │
│  ┌───┐┌───┐┌───┐              ┌───┐  ┌───┐  ┌───┐                    │
│  │ A ││ B ││ C │              │ A │  │ B │  │ C │                    │
│  └───┘└───┘└───┘              └───┘  └───┘  └───┘                    │
│  (no gap = mis-taps)          (8dp gap = safe)                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  THUMB ZONES (ONE-HANDED USE):                                         │
│                                                                         │
│      ┌────────────────────┐                                            │
│      │  ░░░░░░░░░░░░░░░░  │  HARD TO REACH                            │
│      │  ░░░░░░░░░░░░░░░░  │  (top left corner)                        │
│      │  ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒  │                                            │
│      │  ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒  │  OK ZONE                                  │
│      │  ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  │                                            │
│      │  ████████████████  │  EASY ZONE                                 │
│      │  ████████████████  │  (bottom, right edge)                      │
│      │          👍        │                                            │
│      └────────────────────┘                                            │
│                                                                         │
│  → Primary actions di easy zone (bottom)                              │
│  → Navigation di top atau bottom bar                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Common Gestures

```
TOUCH GESTURES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BASIC GESTURES:                                                       │
│                                                                         │
│  TAP                     DOUBLE TAP               LONG PRESS            │
│    ●                       ● ●                      ●━━━                │
│    ↓                       ↓↓                       (hold)              │
│  Select, activate       Zoom, quick action      Context menu           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MOVEMENT GESTURES:                                                    │
│                                                                         │
│  SWIPE/FLICK             DRAG                    PAN                   │
│    ●───→                   ●                       ●═══●                │
│    Quick flick           ─═○═─                    Two fingers          │
│  Scroll, dismiss,        Move/reorder           Move canvas            │
│  navigate                                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MULTI-TOUCH:                                                          │
│                                                                         │
│  PINCH                    SPREAD                  ROTATE               │
│    ●←  →●                  ●→  ←●                  ↷ ● ●                │
│    Zoom out              Zoom in                 Rotate element        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PLATFORM GESTURES:                                                    │
│                                                                         │
│  iOS:                                                                   │
│  • Edge swipe right → Back                                            │
│  • Swipe down from top → Notifications                                │
│  • Swipe up from bottom → Home/app switcher                           │
│                                                                         │
│  Android:                                                               │
│  • Back button/gesture                                                 │
│  • Swipe down → Notification shade                                    │
│  • App-specific back gestures                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  GESTURE DESIGN TIPS:                                                  │
│                                                                         │
│  ✓ Provide visual feedback                                            │
│  ✓ Don't rely on gestures alone (add visible controls)               │
│  ✓ Follow platform conventions                                        │
│  ✓ Make gestures reversible                                          │
│  ✗ Don't conflict with system gestures                               │
│  ✗ Don't require complex gestures for core actions                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Mobile Navigation Patterns

### 3.1 Navigation Patterns

```
MOBILE NAVIGATION PATTERNS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. TAB BAR (iOS) / BOTTOM NAVIGATION (Android)                        │
│  ──────────────────────────────────────────────                        │
│  Best for: 3-5 top-level destinations                                  │
│                                                                         │
│  ┌────────────────────────────────────────────────┐                    │
│  │                                                │                    │
│  │                 CONTENT                        │                    │
│  │                                                │                    │
│  │                                                │                    │
│  ├────────────────────────────────────────────────┤                    │
│  │ 🏠      📋      🔔      👤                   │                    │
│  │ Home   Feed   Notif   Profile                │                    │
│  └────────────────────────────────────────────────┘                    │
│                                                                         │
│  ✓ Always visible                                                     │
│  ✓ Easy to switch                                                     │
│  ✗ Takes bottom space                                                 │
│  ✗ Limited to 5 items max                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. HAMBURGER MENU (NAVIGATION DRAWER)                                 │
│  ──────────────────────────────────────                                │
│  Best for: Many destinations, secondary nav                           │
│                                                                         │
│  ┌────────────────────────────────────────────────┐                    │
│  │ ≡  App Title                              🔔  │                    │
│  ├────────────────────────────────────────────────┤                    │
│  │                                                │                    │
│  │                 CONTENT                        │                    │
│  │                                                │                    │
│  └────────────────────────────────────────────────┘                    │
│                                                                         │
│  Opens:                                                                 │
│  ┌──────────────────┬─────────────────────────────┐                    │
│  │  👤 User Name    │                             │                    │
│  │  ─────────────── │         (dimmed)            │                    │
│  │  🏠 Home         │                             │                    │
│  │  ⚙️ Settings     │                             │                    │
│  │  📞 Contact      │                             │                    │
│  │  🚪 Logout       │                             │                    │
│  └──────────────────┴─────────────────────────────┘                    │
│                                                                         │
│  ✓ Saves screen space                                                 │
│  ✗ Hidden = less discoverable                                        │
│  ✗ Extra tap required                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. TAB NAVIGATION (TOP)                                               │
│  ────────────────────────                                              │
│  Best for: Related content, swipeable views                           │
│                                                                         │
│  ┌────────────────────────────────────────────────┐                    │
│  │ App Title                                      │                    │
│  ├────────────────────────────────────────────────┤                    │
│  │  Tab 1  │  Tab 2  │  Tab 3                    │                    │
│  │ ────────                                       │                    │
│  ├────────────────────────────────────────────────┤                    │
│  │                                                │                    │
│  │  Content for Tab 1                            │                    │
│  │  ←─────────── swipe ───────────→              │                    │
│  │                                                │                    │
│  └────────────────────────────────────────────────┘                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Navigation Best Practices

```
NAVIGATION BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CLEAR HIERARCHY                                                    │
│  ──────────────────                                                    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                         App                                     │   │
│  │       ┌─────────────────┼─────────────────┐                    │   │
│  │       ↓                 ↓                 ↓                    │   │
│  │    Tab 1             Tab 2             Tab 3                   │   │
│  │       │                 │                 │                    │   │
│  │       ↓                 ↓                 ↓                    │   │
│  │   Detail 1          Detail 2          Detail 3                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Keep depth shallow (max 3-4 levels)                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. BACK NAVIGATION                                                    │
│  ──────────────────                                                    │
│                                                                         │
│  iOS: Left edge swipe, back button in nav bar                         │
│  ┌────────────────────────────────────────────────┐                    │
│  │ ← Settings       Profile                      │                    │
│  └────────────────────────────────────────────────┘                    │
│                                                                         │
│  Android: System back button/gesture                                   │
│  ┌────────────────────────────────────────────────┐                    │
│  │ ←  Profile                                    │                    │
│  └────────────────────────────────────────────────┘                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. CURRENT LOCATION                                                   │
│  ───────────────────                                                   │
│                                                                         │
│  User harus selalu tahu dimana mereka berada                           │
│                                                                         │
│  • Highlighted tab/menu item                                          │
│  • Page title in header                                               │
│  • Breadcrumbs (for web)                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. SHORTCUTS FOR COMMON ACTIONS                                       │
│  ────────────────────────────────                                      │
│                                                                         │
│  FAB (Floating Action Button) untuk primary action                    │
│                                                                         │
│  ┌────────────────────────────────────────────────┐                    │
│  │                                                │                    │
│  │                   CONTENT                      │                    │
│  │                                                │                    │
│  │                                           ╭─╮  │                    │
│  │                                           │+│  │ FAB               │
│  │                                           ╰─╯  │                    │
│  ├────────────────────────────────────────────────┤                    │
│  │ 🏠      📋      🔔      👤                   │                    │
│  └────────────────────────────────────────────────┘                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Platform Guidelines

### 4.1 iOS Human Interface Guidelines

```
iOS HUMAN INTERFACE GUIDELINES (HIG)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DESIGN THEMES:                                                        │
│                                                                         │
│  1. CLARITY                                                            │
│     • Text legible at every size                                      │
│     • Icons precise and clear                                         │
│     • Subtle design                                                   │
│                                                                         │
│  2. DEFERENCE                                                          │
│     • Content is king                                                 │
│     • UI should not compete with content                              │
│     • Translucent, blurred backgrounds                               │
│                                                                         │
│  3. DEPTH                                                              │
│     • Distinct visual layers                                          │
│     • Motion conveys hierarchy                                        │
│     • Touch reveals depth                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UI ELEMENTS:                                                          │
│                                                                         │
│  NAVIGATION BAR:                                                       │
│  ┌────────────────────────────────────────────────┐                    │
│  │ ← Back        Title              Action        │                    │
│  └────────────────────────────────────────────────┘                    │
│                                                                         │
│  TAB BAR:                                                               │
│  ┌────────────────────────────────────────────────┐                    │
│  │ ⚪ Label   ⚪ Label   ● Label   ⚪ Label      │                    │
│  └────────────────────────────────────────────────┘                    │
│                                                                         │
│  SEARCH BAR:                                                            │
│  ┌────────────────────────────────────────────────┐                    │
│  │ 🔍 Search...                            Cancel │                    │
│  └────────────────────────────────────────────────┘                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  iOS SPECIFIC:                                                         │
│                                                                         │
│  • SF Symbols for icons                                               │
│  • SF Pro font family                                                 │
│  • Safe area for notch/home indicator                                 │
│  • Haptic feedback                                                    │
│  • Face ID / Touch ID integration                                     │
│  • Widget and Live Activities                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPOGRAPHY SCALE:                                                     │
│                                                                         │
│  Style            Size (pt)  Weight                                    │
│  ────────────────────────────────────                                  │
│  Large Title      34         Bold                                      │
│  Title 1          28         Bold                                      │
│  Title 2          22         Bold                                      │
│  Title 3          20         Semibold                                  │
│  Headline         17         Semibold                                  │
│  Body             17         Regular                                   │
│  Callout          16         Regular                                   │
│  Subhead          15         Regular                                   │
│  Footnote         13         Regular                                   │
│  Caption 1        12         Regular                                   │
│  Caption 2        11         Regular                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Material Design (Android)

```
MATERIAL DESIGN (Google/Android)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MATERIAL METAPHOR:                                                    │
│                                                                         │
│  Inspired by paper and ink                                             │
│  • Surfaces have depth (elevation → shadows)                          │
│  • Content "printed" on surfaces                                      │
│  • Motion is meaningful                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ELEVATION:                                                             │
│                                                                         │
│  Component              Elevation (dp)                                  │
│  ─────────────────────────────────                                     │
│  Dialog                 24                                              │
│  Modal bottom sheet     16                                              │
│  Navigation drawer      16                                              │
│  FAB                    6                                               │
│  Card (resting)         2                                               │
│  Button (resting)       2                                               │
│  App bar               4                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  GRID SYSTEM:                                                          │
│                                                                         │
│  8dp grid (4dp for small elements)                                     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓ ▓  │   │
│  │   8   16  24  32  40  48  56  64  72  80  ...                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Padding: 16dp (phone), 24dp (tablet)                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMPONENTS:                                                           │
│                                                                         │
│  APP BAR:                                                               │
│  ┌────────────────────────────────────────────────┐                    │
│  │ ≡  Title                           🔍  ⋮     │                    │
│  └────────────────────────────────────────────────┘                    │
│                                                                         │
│  FAB (Floating Action Button):                                         │
│  ╭───────╮                                                              │
│  │   +   │  Primary action                                             │
│  ╰───────╯  56dp diameter                                              │
│                                                                         │
│  BOTTOM NAVIGATION:                                                    │
│  ┌────────────────────────────────────────────────┐                    │
│  │  ●        ○        ○        ○        ○        │                    │
│  │Label   Label   Label   Label   Label          │                    │
│  └────────────────────────────────────────────────┘                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MATERIAL 3 (M3):                                                      │
│                                                                         │
│  • Dynamic Color (from wallpaper)                                     │
│  • Updated components                                                  │
│  • Enhanced accessibility                                             │
│  • Larger touch targets                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Mobile Form Design

```
MOBILE FORM DESIGN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INPUT FIELDS:                                                         │
│                                                                         │
│  TOP-ALIGNED LABELS (recommended for mobile):                          │
│  ┌─────────────────────────────────────┐                               │
│  │ Email                               │                               │
│  │ ┌─────────────────────────────────┐ │                               │
│  │ │ user@example.com                │ │                               │
│  │ └─────────────────────────────────┘ │                               │
│  │                                     │                               │
│  │ Password                            │                               │
│  │ ┌─────────────────────────────────┐ │                               │
│  │ │ ●●●●●●●●                    👁️ │ │                               │
│  │ └─────────────────────────────────┘ │                               │
│  └─────────────────────────────────────┘                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INPUT TYPES (trigger correct keyboard):                               │
│                                                                         │
│  type="email"      → @ key prominent                                  │
│  type="tel"        → Number pad                                       │
│  type="number"     → Number pad                                       │
│  type="url"        → .com shortcut                                    │
│  type="search"     → Search submit button                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEYBOARD SPECIFICS:                                                   │
│                                                                         │
│  inputmode="numeric"   → Numbers only (no decimals)                   │
│  inputmode="decimal"   → Numbers with decimal point                   │
│  autocomplete="email"  → Email suggestions                            │
│  autocomplete="cc-number" → Credit card                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BEST PRACTICES:                                                       │
│                                                                         │
│  1. MINIMIZE INPUT                                                     │
│     • Use selection instead of typing                                 │
│     • Autofill when possible                                          │
│     • Smart defaults                                                  │
│                                                                         │
│  2. INLINE VALIDATION                                                  │
│     • Validate as user types/leaves field                             │
│     • Show errors below field                                         │
│     • Use icons + color + text                                        │
│                                                                         │
│  3. CHUNKING                                                           │
│     • Break long forms into steps                                     │
│     • Show progress indicator                                         │
│                                                                         │
│  Step 1 of 3                                                           │
│  [████████░░░░░░░░░░░░░░]  33%                                        │
│                                                                         │
│  4. STICKY SUBMIT BUTTON                                               │
│     • Keep submit button visible                                      │
│     • Bottom of screen or floating                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Mobile Performance

```
MOBILE PERFORMANCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERFORMANCE MATTERS:                                                  │
│                                                                         │
│  • 53% users abandon if load > 3 seconds                              │
│  • 1 second delay = 7% conversion drop                                │
│  • Mobile networks are variable                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OPTIMIZATION STRATEGIES:                                              │
│                                                                         │
│  1. REDUCE PAYLOAD                                                     │
│     • Compress images (WebP, AVIF)                                    │
│     • Lazy load below-fold content                                    │
│     • Minify CSS/JS                                                   │
│     • Remove unused code                                              │
│                                                                         │
│  2. PERCEIVED PERFORMANCE                                              │
│     • Skeleton screens                                                │
│     • Progressive image loading                                       │
│     • Optimistic UI updates                                           │
│                                                                         │
│     ┌───────────────────────────────────┐                              │
│     │ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │  Loading...                  │
│     │ ░░░░░░░░░░░░░                    │                              │
│     │ ░░░░░░░░░░░░░░░░░░░░░░          │                              │
│     └───────────────────────────────────┘                              │
│                      ↓                                                  │
│     ┌───────────────────────────────────┐                              │
│     │ Title of the Article              │  Loaded                      │
│     │ By Author Name                    │                              │
│     │ Content here...                   │                              │
│     └───────────────────────────────────┘                              │
│                                                                         │
│  3. OFFLINE SUPPORT                                                    │
│     • Service Workers                                                 │
│     • Cache critical assets                                           │
│     • Offline-first approach                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CORE WEB VITALS:                                                      │
│                                                                         │
│  LCP (Largest Contentful Paint)        Good: < 2.5s                    │
│  FID (First Input Delay)               Good: < 100ms                   │
│  CLS (Cumulative Layout Shift)         Good: < 0.1                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TESTING TOOLS:                                                         │
│                                                                         │
│  • Google Lighthouse                                                   │
│  • WebPageTest                                                         │
│  • Chrome DevTools (Network throttling)                               │
│  • Real device testing                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Latihan

### Latihan 1: Touch Target Audit
Ambil screenshot aplikasi mobile favorit. Ukur touch targets dengan ruler. Apakah memenuhi standar 44pt/48dp?

### Latihan 2: Navigation Redesign
Pilih aplikasi dengan hamburger menu. Redesain menggunakan bottom navigation. Pertimbangkan pro dan cons.

### Latihan 3: Form Optimization
Buat redesain form registrasi yang mobile-friendly. Terapkan input types, keyboard optimization, dan chunking.

---

## 8. Ringkasan

```
RINGKASAN MOBILE UX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MOBILE VS DESKTOP                                                     │
│  • Smaller screen, touch input, variable connectivity                 │
│  • Context: on-the-go, distracted, short sessions                     │
│                                                                         │
│  TOUCH TARGET                                                          │
│  • Minimum 44pt (iOS) / 48dp (Android)                                │
│  • 8dp spacing between targets                                        │
│  • Consider thumb zones                                               │
│                                                                         │
│  NAVIGATION                                                            │
│  • Tab bar/bottom nav: 3-5 primary destinations                       │
│  • Hamburger: many items, secondary nav                               │
│  • Keep hierarchy shallow (3-4 levels max)                            │
│                                                                         │
│  PLATFORM GUIDELINES                                                   │
│  • iOS HIG: Clarity, Deference, Depth                                 │
│  • Material Design: Elevation, 8dp grid, FAB                          │
│                                                                         │
│  FORMS                                                                  │
│  • Use correct input types (keyboard optimization)                    │
│  • Top-aligned labels                                                 │
│  • Chunk long forms                                                   │
│                                                                         │
│  PERFORMANCE                                                           │
│  • Target < 3 second load                                             │
│  • Skeleton screens for perceived speed                               │
│  • Offline support                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Apple Human Interface Guidelines
2. Material Design Guidelines (Google)
3. Nielsen Norman Group Mobile UX articles
4. "Don't Make Me Think, Revisited" - Steve Krug
5. Web.dev (Performance guidelines)
