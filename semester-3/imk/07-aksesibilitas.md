# Aksesibilitas (Accessibility)
**Persona:** Dr. Maya Sari, S.Kom., M.T.
**Mata Kuliah:** Interaksi Manusia dan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** accessibility, a11y, WCAG, screen reader, assistive technology, inclusive design, disability, universal design

---

## 1. Pengantar Aksesibilitas

### 1.1 Definisi dan Pentingnya

```
AKSESIBILITAS DIGITAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Aksesibilitas adalah design produk, devices, services, atau           │
│  environments untuk dapat digunakan oleh orang dengan disabilitas      │
│                                                                         │
│  "a11y" = a + 11 letters + y = accessibility                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA PENTING:                                                       │
│                                                                         │
│  1. MORAL IMPERATIVE                                                   │
│     Setiap orang berhak mengakses informasi dan layanan               │
│     "The power of the Web is in its universality" - Tim Berners-Lee   │
│                                                                         │
│  2. LEGAL REQUIREMENT                                                  │
│     • ADA (Americans with Disabilities Act)                           │
│     • EU Web Accessibility Directive                                   │
│     • UU No. 8/2016 tentang Penyandang Disabilitas (Indonesia)        │
│                                                                         │
│  3. BUSINESS CASE                                                      │
│     • 15% populasi dunia = 1 billion orang punya disabilitas          │
│     • $8 trillion spending power globally                             │
│     • Aging population semakin besar                                  │
│                                                                         │
│  4. SEO & QUALITY                                                      │
│     • Better semantics = better SEO                                   │
│     • Accessible sites = better for everyone                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DISABILITY TYPES:                                                     │
│                                                                         │
│  VISUAL          AUDITORY        MOTOR           COGNITIVE             │
│  • Blind         • Deaf          • Limited       • Learning            │
│  • Low vision    • Hard of         mobility        disabilities        │
│  • Color blind     hearing       • Tremors       • Memory              │
│                                  • No fine       • Attention           │
│                                    motor                               │
│                                                                         │
│  PERMANENT       TEMPORARY       SITUATIONAL                           │
│  ─────────────────────────────────────────────                         │
│  One arm         Arm injury      Holding baby                          │
│  Blind           Eye surgery     Bright sunlight                       │
│  Deaf            Ear infection   Noisy environment                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Inclusive Design vs Universal Design

```
INCLUSIVE DESIGN VS UNIVERSAL DESIGN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  UNIVERSAL DESIGN (7 Principles)                                       │
│  ─────────────────────────────────                                     │
│  Design for the widest range of people possible                        │
│                                                                         │
│  1. Equitable Use                                                      │
│  2. Flexibility in Use                                                 │
│  3. Simple and Intuitive                                               │
│  4. Perceptible Information                                            │
│  5. Tolerance for Error                                                │
│  6. Low Physical Effort                                                │
│  7. Size and Space for Approach and Use                               │
│                                                                         │
│  Example: Curb cuts (ramps) for wheelchairs                           │
│  → Juga membantu: strollers, suitcases, bicycles                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INCLUSIVE DESIGN                                                      │
│  ─────────────────                                                     │
│  Design WITH people who have diverse abilities                         │
│  "Nothing about us without us"                                         │
│                                                                         │
│  MICROSOFT'S INCLUSIVE DESIGN PRINCIPLES:                              │
│                                                                         │
│  1. RECOGNIZE EXCLUSION                                                │
│     Exclusion happens when we solve problems using our own biases     │
│                                                                         │
│  2. LEARN FROM DIVERSITY                                               │
│     Human beings are the real experts in adapting                     │
│                                                                         │
│  3. SOLVE FOR ONE, EXTEND TO MANY                                      │
│     Design for edge cases → benefits everyone                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CURB CUT EFFECT:                                                      │
│                                                                         │
│  Desain untuk disabilitas → membantu semua orang                      │
│                                                                         │
│  • Captions → helps deaf users, ESL, noisy environments               │
│  • Good contrast → helps low vision, sunlight viewing                │
│  • Keyboard nav → helps motor disabilities, power users               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. WCAG (Web Content Accessibility Guidelines)

### 2.1 WCAG Structure

```
WCAG OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HISTORY:                                                               │
│  • WCAG 1.0 (1999)                                                     │
│  • WCAG 2.0 (2008)                                                     │
│  • WCAG 2.1 (2018) - Mobile, cognitive, low vision                    │
│  • WCAG 2.2 (2023) - Additional criteria                              │
│  • WCAG 3.0 (in development)                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRUCTURE:                                                             │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  4 PRINCIPLES (POUR)                                            │   │
│  │  ├── Perceivable                                                │   │
│  │  ├── Operable                                                   │   │
│  │  ├── Understandable                                             │   │
│  │  └── Robust                                                     │   │
│  │                                                                 │   │
│  │  13 GUIDELINES                                                  │   │
│  │  └── Under each principle                                       │   │
│  │                                                                 │   │
│  │  ~80 SUCCESS CRITERIA                                           │   │
│  │  └── Testable statements                                        │   │
│  │                                                                 │   │
│  │  TECHNIQUES & FAILURES                                          │   │
│  │  └── How to meet criteria                                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONFORMANCE LEVELS:                                                   │
│                                                                         │
│  LEVEL A (Minimum)                                                     │
│  Basic accessibility features                                          │
│  "Must have" requirements                                              │
│                                                                         │
│  LEVEL AA (Recommended)                                                │
│  Addresses major barriers                                              │
│  Required by most laws/policies                                        │
│  ← Target untuk sebagian besar website                               │
│                                                                         │
│  LEVEL AAA (Enhanced)                                                  │
│  Highest level of accessibility                                        │
│  Not typically required for entire sites                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 POUR Principles

```
POUR - 4 PRINSIP WCAG

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PERCEIVABLE                                                        │
│  ─────────────                                                         │
│  Informasi dapat dipersepsikan oleh pengguna                           │
│                                                                         │
│  Guidelines:                                                            │
│  1.1 Text Alternatives                                                 │
│      • Alt text untuk images                                          │
│      • Transcripts untuk audio                                        │
│                                                                         │
│  1.2 Time-based Media                                                  │
│      • Captions untuk video                                           │
│      • Audio description                                              │
│                                                                         │
│  1.3 Adaptable                                                         │
│      • Content dapat disajikan berbagai cara                          │
│      • Proper heading structure                                       │
│                                                                         │
│  1.4 Distinguishable                                                   │
│      • Sufficient color contrast                                      │
│      • Resizable text                                                 │
│      • Audio control                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. OPERABLE                                                           │
│  ────────────                                                          │
│  Interface dapat dioperasikan oleh pengguna                            │
│                                                                         │
│  Guidelines:                                                            │
│  2.1 Keyboard Accessible                                               │
│      • All functionality via keyboard                                 │
│      • No keyboard trap                                               │
│                                                                         │
│  2.2 Enough Time                                                       │
│      • Time limits adjustable                                         │
│      • Pause, stop, hide                                              │
│                                                                         │
│  2.3 Seizures and Physical Reactions                                   │
│      • No flashing >3 times/second                                    │
│                                                                         │
│  2.4 Navigable                                                         │
│      • Skip links                                                     │
│      • Page titles                                                    │
│      • Focus order                                                    │
│      • Link purpose                                                   │
│                                                                         │
│  2.5 Input Modalities                                                  │
│      • Pointer gestures                                               │
│      • Target size                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  3. UNDERSTANDABLE                                                     │
│  ──────────────────                                                    │
│  Informasi dan operasi dapat dipahami                                  │
│                                                                         │
│  Guidelines:                                                            │
│  3.1 Readable                                                          │
│      • Language of page                                               │
│      • Unusual words explained                                        │
│      • Abbreviations expanded                                         │
│                                                                         │
│  3.2 Predictable                                                       │
│      • Consistent navigation                                          │
│      • Consistent identification                                      │
│      • No unexpected changes                                          │
│                                                                         │
│  3.3 Input Assistance                                                  │
│      • Error identification                                           │
│      • Labels/instructions                                            │
│      • Error prevention                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. ROBUST                                                             │
│  ──────────                                                            │
│  Konten dapat diinterpretasi oleh berbagai assistive technologies     │
│                                                                         │
│  Guidelines:                                                            │
│  4.1 Compatible                                                        │
│      • Valid HTML                                                     │
│      • Proper ARIA usage                                              │
│      • Status messages                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Assistive Technologies

### 3.1 Types of Assistive Technologies

```
ASSISTIVE TECHNOLOGIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SCREEN READERS                                                        │
│  ───────────────                                                       │
│  Software yang membaca konten layar dengan suara                       │
│                                                                         │
│  Popular:                                                               │
│  • JAWS (Windows, paid)                                               │
│  • NVDA (Windows, free)                                               │
│  • VoiceOver (Mac/iOS, built-in)                                      │
│  • TalkBack (Android, built-in)                                       │
│                                                                         │
│  How it works:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Website → Accessibility Tree → Screen Reader → Speech         │   │
│  │                                                                 │   │
│  │  <h1>Welcome</h1>                                               │   │
│  │       ↓                                                         │   │
│  │  "Heading level 1: Welcome"                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SCREEN MAGNIFIERS                                                     │
│  ─────────────────                                                     │
│  Memperbesar bagian layar                                              │
│                                                                         │
│  ┌─────────────────────────────────────────┐                           │
│  │ Normal View:   │ Magnified (400%):     │                           │
│  │                │                        │                           │
│  │ small text     │     ████              │                           │
│  │ on screen      │     ████              │                           │
│  │                │     small              │                           │
│  └─────────────────────────────────────────┘                           │
│                                                                         │
│  • ZoomText, MAGic (Windows)                                          │
│  • Built-in Zoom (Mac, Windows)                                       │
│  • Magnifier (Windows)                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ALTERNATIVE INPUT DEVICES                                             │
│  ──────────────────────────                                            │
│                                                                         │
│  SWITCH DEVICES:                                                        │
│  One or two buttons to navigate                                        │
│  ○ = Single switch → scans through options                           │
│                                                                         │
│  EYE TRACKING:                                                          │
│  Control dengan mata                                                   │
│  👁️ → cursor follows gaze                                             │
│                                                                         │
│  VOICE CONTROL:                                                         │
│  • Dragon NaturallySpeaking                                           │
│  • Voice Control (Mac/iOS)                                            │
│  • Voice Access (Android)                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OTHER TECHNOLOGIES:                                                   │
│                                                                         │
│  • Braille displays: Refreshable tactile output                       │
│  • High contrast modes: System-level color changes                    │
│  • Text-to-speech: Read selected text aloud                          │
│  • Dyslexia fonts: OpenDyslexic, Lexie Readable                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Screen Reader Behavior

```
BAGAIMANA SCREEN READER BEKERJA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  READING ORDER:                                                         │
│  Screen reader membaca berdasarkan DOM order, bukan visual order       │
│                                                                         │
│  Visual:                    DOM/Reading Order:                         │
│  ┌─────────────────┐       1. Header                                   │
│  │     HEADER      │       2. Navigation                               │
│  ├─────┬───────────┤       3. Sidebar                                  │
│  │ NAV │  CONTENT  │       4. Content                                  │
│  ├─────┴───────────┤       5. Footer                                   │
│  │     FOOTER      │                                                   │
│  └─────────────────┘                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NAVIGATION METHODS:                                                   │
│                                                                         │
│  User dapat navigate dengan:                                           │
│  • Arrow keys: Character by character                                  │
│  • H key: Jump to next heading                                        │
│  • Tab: Jump to next focusable element                                │
│  • T key: Next table                                                  │
│  • L key: Next list                                                   │
│  • F key: Next form field                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WHAT GETS READ:                                                       │
│                                                                         │
│  <button>Submit</button>                                               │
│  → "Submit, button"                                                   │
│                                                                         │
│  <a href="...">Click here</a>                                          │
│  → "Click here, link"                                                 │
│                                                                         │
│  <img src="cat.jpg" alt="Orange cat sleeping">                         │
│  → "Orange cat sleeping, image"                                       │
│                                                                         │
│  <img src="cat.jpg">  (no alt)                                        │
│  → "cat.jpg, image" (or skipped)                                      │
│                                                                         │
│  <div>Important text</div>                                              │
│  → "Important text"                                                   │
│                                                                         │
│  <div role="button">Click me</div>                                     │
│  → "Click me, button"                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Praktik Aksesibilitas

### 4.1 Text Alternatives

```
TEXT ALTERNATIVES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALT TEXT FOR IMAGES                                                   │
│  ────────────────────                                                  │
│                                                                         │
│  INFORMATIVE IMAGES:                                                   │
│  Gambar yang menyampaikan informasi                                    │
│                                                                         │
│  <img src="pie-chart.png"                                              │
│       alt="Sales distribution: Product A 45%, B 30%, C 25%">          │
│                                                                         │
│  DECORATIVE IMAGES:                                                    │
│  Gambar murni dekorasi                                                 │
│                                                                         │
│  <img src="decorative-border.png" alt="">                              │
│  atau via CSS: background-image                                        │
│                                                                         │
│  FUNCTIONAL IMAGES:                                                    │
│  Gambar sebagai link/button                                            │
│                                                                         │
│  <a href="home.html">                                                  │
│    <img src="logo.png" alt="Company Name - Home">                     │
│  </a>                                                                   │
│                                                                         │
│  COMPLEX IMAGES:                                                       │
│  Charts, diagrams → long description                                  │
│                                                                         │
│  <figure>                                                               │
│    <img src="chart.png" alt="Q4 revenue chart">                       │
│    <figcaption>                                                        │
│      Q4 revenue increased 15% from Q3, reaching $2.5M...              │
│    </figcaption>                                                       │
│  </figure>                                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ALT TEXT BEST PRACTICES:                                              │
│                                                                         │
│  ✓ Describe the content/function, not appearance                     │
│  ✓ Be concise but meaningful                                          │
│  ✓ Don't start with "Image of" or "Picture of"                       │
│  ✓ Include text in images as part of alt                             │
│  ✓ For decorative: use alt="" (not missing alt)                      │
│                                                                         │
│  ✗ "img001.jpg"                                                       │
│  ✗ "image" or "photo"                                                 │
│  ✗ "Click here"                                                       │
│  ✗ Missing alt attribute entirely                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VIDEO CAPTIONS:                                                       │
│                                                                         │
│  CAPTIONS: Synchronized text of spoken content                        │
│  [Speaker]: "Welcome to our tutorial"                                  │
│  [Sound effect]: [Door slams]                                          │
│                                                                         │
│  TRANSCRIPTS: Full text version of audio/video                        │
│                                                                         │
│  AUDIO DESCRIPTION: Narration of visual content                       │
│  "A woman walks into a bright kitchen..."                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Keyboard Accessibility

```
KEYBOARD ACCESSIBILITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEMUA FUNGSI HARUS BISA DIAKSES DENGAN KEYBOARD                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STANDARD KEYBOARD NAVIGATION:                                         │
│                                                                         │
│  TAB         → Move to next focusable element                         │
│  SHIFT+TAB   → Move to previous element                               │
│  ENTER       → Activate link/button                                   │
│  SPACE       → Activate button, check checkbox                        │
│  ARROW KEYS  → Navigate within components                             │
│  ESCAPE      → Close modal, cancel                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FOCUS VISIBLE:                                                         │
│  User harus bisa melihat dimana focus saat ini                        │
│                                                                         │
│  ✗ JANGAN LAKUKAN INI:                                                │
│  :focus { outline: none; }                                             │
│                                                                         │
│  ✓ LAKUKAN INI:                                                       │
│  :focus {                                                              │
│    outline: 2px solid #005fcc;                                        │
│    outline-offset: 2px;                                                │
│  }                                                                      │
│                                                                         │
│  :focus-visible {                                                      │
│    /* Only show for keyboard users */                                  │
│  }                                                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FOCUSABLE ELEMENTS:                                                   │
│                                                                         │
│  Natively focusable:                                                   │
│  • <a href="...">                                                     │
│  • <button>                                                            │
│  • <input>, <select>, <textarea>                                      │
│  • Elements with tabindex="0"                                         │
│                                                                         │
│  NOT focusable by default:                                             │
│  • <div>, <span>                                                      │
│  • <p>, <h1>-<h6>                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TABINDEX:                                                              │
│                                                                         │
│  tabindex="0"   → Adds to tab order (in DOM order)                   │
│  tabindex="-1"  → Programmatically focusable, not in tab order       │
│  tabindex="1+"  → AVOID! Creates confusing order                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NO KEYBOARD TRAPS:                                                    │
│                                                                         │
│  User harus bisa keluar dari semua komponen                           │
│                                                                         │
│  MODAL DIALOG:                                                         │
│  • Focus trapped INSIDE modal (acceptable)                            │
│  • Must be able to close with ESC or close button                     │
│  • Return focus to trigger element when closed                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Color and Contrast

```
COLOR AND CONTRAST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COLOR CONTRAST REQUIREMENTS (WCAG):                                   │
│                                                                         │
│  AA (Minimum):                                                         │
│  • Normal text: 4.5:1                                                 │
│  • Large text (18pt/14pt bold): 3:1                                   │
│  • UI components: 3:1                                                 │
│                                                                         │
│  AAA (Enhanced):                                                       │
│  • Normal text: 7:1                                                   │
│  • Large text: 4.5:1                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                                                                │    │
│  │  ✓ PASS (7:1)         ✗ FAIL (2.5:1)                          │    │
│  │  ████████████         ░░░░░░░░░░░░                            │    │
│  │  Black on White       Light gray on white                     │    │
│  │  #000 on #FFF         #999 on #FFF                            │    │
│  │                                                                │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  TOOLS:                                                                 │
│  • WebAIM Contrast Checker                                            │
│  • Chrome DevTools Contrast Checker                                   │
│  • Stark (Figma plugin)                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DON'T RELY ON COLOR ALONE:                                            │
│                                                                         │
│  ✗ WRONG:                                                             │
│  Error fields shown only in red                                        │
│  Links only distinguished by color                                     │
│                                                                         │
│  ✓ CORRECT:                                                           │
│  Error fields: red color + icon + text message                        │
│  Links: color + underline                                             │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                                                                │    │
│  │  Email                    Email                                │    │
│  │  ┌──────────────┐        ┌──────────────┐                     │    │
│  │  │ invalid      │   →    │ invalid      │                     │    │
│  │  └──────────────┘        └──────────────┘                     │    │
│  │  (red border only)       ⚠️ Please enter valid email          │    │
│  │                          (red border + icon + message)         │    │
│  │                                                                │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COLOR BLINDNESS:                                                      │
│                                                                         │
│  ~8% of men, ~0.5% of women                                           │
│                                                                         │
│  Types:                                                                 │
│  • Protanopia (red-blind)                                             │
│  • Deuteranopia (green-blind)                                         │
│  • Tritanopia (blue-blind)                                            │
│                                                                         │
│  Avoid:                                                                 │
│  • Red/green only distinctions                                        │
│  • Color-coded charts without patterns                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.4 Semantic HTML and ARIA

```
SEMANTIC HTML AND ARIA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEMANTIC HTML                                                         │
│  ─────────────                                                         │
│  Use elements for their intended purpose                               │
│                                                                         │
│  ✗ NON-SEMANTIC:                                                      │
│  <div onclick="submit()">Submit</div>                                  │
│                                                                         │
│  ✓ SEMANTIC:                                                          │
│  <button type="submit">Submit</button>                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IMPORTANT SEMANTIC ELEMENTS:                                          │
│                                                                         │
│  LANDMARKS:                                                            │
│  <header>     → Site header                                           │
│  <nav>        → Navigation                                            │
│  <main>       → Main content (one per page)                          │
│  <aside>      → Sidebar/complementary                                 │
│  <footer>     → Site footer                                           │
│                                                                         │
│  HEADINGS:                                                              │
│  <h1> → <h6>   Proper hierarchy (don't skip levels)                  │
│                                                                         │
│  ✗ <h1> → <h3> (skipped h2)                                          │
│  ✓ <h1> → <h2> → <h3>                                                │
│                                                                         │
│  FORMS:                                                                 │
│  <label for="email">Email</label>                                      │
│  <input id="email" type="email">                                       │
│                                                                         │
│  <fieldset>                                                             │
│    <legend>Shipping Address</legend>                                   │
│    ...                                                                  │
│  </fieldset>                                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ARIA (Accessible Rich Internet Applications)                          │
│  ─────────────────────────────────────────────                         │
│  Menambah accessibility info untuk assistive tech                      │
│                                                                         │
│  RULES OF ARIA USE:                                                    │
│  1. If you can use native HTML, do that first                         │
│  2. Don't change native semantics                                      │
│  3. All interactive elements must be keyboard accessible              │
│  4. Don't use role="presentation" on focusable elements               │
│  5. All interactive elements must have accessible name                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON ARIA ATTRIBUTES:                                               │
│                                                                         │
│  aria-label        → Provides accessible name                         │
│  aria-labelledby   → Points to element with label                     │
│  aria-describedby  → Points to description                            │
│  aria-hidden       → Hides from assistive tech                        │
│  aria-expanded     → Indicates expandable state                       │
│  aria-pressed      → Toggle button state                              │
│  aria-live         → Announces dynamic content                        │
│                                                                         │
│  EXAMPLE:                                                               │
│  <button aria-expanded="false"                                          │
│          aria-controls="menu">                                          │
│    Menu ▼                                                               │
│  </button>                                                              │
│  <ul id="menu" hidden>...</ul>                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Testing Accessibility

```
ACCESSIBILITY TESTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  AUTOMATED TESTING                                                     │
│  ─────────────────                                                     │
│  Tools yang scan untuk issues                                          │
│                                                                         │
│  • axe DevTools (browser extension)                                   │
│  • WAVE (WebAIM)                                                       │
│  • Lighthouse (Chrome)                                                 │
│  • Pa11y (CLI)                                                        │
│                                                                         │
│  Catches: ~30-40% of issues                                           │
│  • Missing alt text                                                   │
│  • Color contrast                                                     │
│  • Missing labels                                                     │
│  • Invalid ARIA                                                       │
│                                                                         │
│  Can't catch:                                                          │
│  • Quality of alt text                                                │
│  • Keyboard usability                                                 │
│  • Logical reading order                                              │
│  • Focus management                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MANUAL TESTING                                                        │
│  ──────────────                                                        │
│                                                                         │
│  KEYBOARD TESTING:                                                     │
│  1. Put mouse away                                                     │
│  2. Tab through entire page                                           │
│  3. Can you access everything?                                        │
│  4. Is focus always visible?                                          │
│  5. Is order logical?                                                 │
│                                                                         │
│  SCREEN READER TESTING:                                                │
│  1. Turn on VoiceOver (Mac) or NVDA (Windows)                        │
│  2. Navigate the page                                                  │
│  3. Is content understandable?                                        │
│  4. Are images described?                                             │
│  5. Are forms labeled?                                                │
│                                                                         │
│  VISUAL TESTING:                                                       │
│  1. Zoom to 200% - is content still usable?                          │
│  2. Check high contrast mode                                          │
│  3. Simulate color blindness                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  USER TESTING                                                          │
│  ────────────                                                          │
│                                                                         │
│  Test with actual users with disabilities                              │
│  • Different disability types                                         │
│  • Different assistive technologies                                   │
│  • Real-world usage scenarios                                         │
│                                                                         │
│  "Nothing about us without us"                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Latihan

### Latihan 1: Accessibility Audit
Lakukan audit aksesibilitas pada website favorit menggunakan axe DevTools. Catat 10 issues dan kategorikan berdasarkan severity.

### Latihan 2: Keyboard Navigation
Coba navigasi website tanpa mouse (keyboard only). Catat dimana Anda kesulitan dan mengapa.

### Latihan 3: Alt Text
Buat alt text yang tepat untuk 5 jenis gambar berbeda: informative, decorative, functional, complex, dan text image.

---

## 7. Ringkasan

```
RINGKASAN AKSESIBILITAS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PENTINGNYA                                                            │
│  • Moral: Equal access to information                                  │
│  • Legal: Required by law in many countries                           │
│  • Business: 15% population has disability                            │
│                                                                         │
│  WCAG PRINCIPLES (POUR)                                                │
│  • Perceivable: Can users perceive content?                           │
│  • Operable: Can users operate interface?                             │
│  • Understandable: Can users understand?                              │
│  • Robust: Works with assistive tech?                                 │
│                                                                         │
│  CONFORMANCE LEVELS                                                    │
│  • A: Minimum                                                          │
│  • AA: Recommended (most common target)                               │
│  • AAA: Enhanced                                                       │
│                                                                         │
│  KEY PRACTICES                                                         │
│  • Alt text for images                                                │
│  • Keyboard accessible                                                │
│  • Color contrast 4.5:1 (text), 3:1 (large/UI)                       │
│  • Semantic HTML                                                       │
│  • ARIA when needed                                                   │
│                                                                         │
│  TESTING                                                               │
│  • Automated: axe, WAVE, Lighthouse (~40% issues)                     │
│  • Manual: Keyboard, screen reader                                    │
│  • User testing: With real disabled users                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. W3C Web Content Accessibility Guidelines (WCAG) 2.1
2. WebAIM (webaim.org)
3. Inclusive Design at Microsoft
4. A11y Project (a11yproject.com)
5. Deque University
