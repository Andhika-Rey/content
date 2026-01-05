# CSS Dasar
**Persona:** Eko Budi Setiawan, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Web 1
**Kode:** 01155
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Fundamental
**Keywords:** CSS, selector, properties, color, font, background, box model, styling

---

## 1. Pendahuluan

```
CSS (CASCADING STYLE SHEETS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CSS adalah bahasa untuk mendesain tampilan halaman web.               │
│  CSS memisahkan KONTEN (HTML) dari PRESENTASI (tampilan).              │
│                                                                         │
│  TANPA CSS:                          DENGAN CSS:                       │
│  ┌─────────────────────┐            ┌─────────────────────┐            │
│  │ Teks hitam          │            │ ████████████████████│            │
│  │ Background putih    │            │ ░░ Warna, Font,    ░░│            │
│  │ Font default        │    →      │ ░░ Layout modern   ░░│            │
│  │ Tidak menarik       │            │ ░░ Animasi, dll    ░░│            │
│  └─────────────────────┘            │ ████████████████████│            │
│                                     └─────────────────────┘            │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami cara menghubungkan CSS ke HTML                      │   │
│  │ • Menguasai selector CSS (element, class, id)                  │   │
│  │ • Menggunakan properties dasar (color, font, background)       │   │
│  │ • Memahami konsep Box Model                                    │   │
│  │ • Menggunakan units dan values CSS                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Cara Menghubungkan CSS ke HTML

```
3 CARA MENAMBAHKAN CSS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. INLINE CSS (di dalam tag):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <p style="color: red; font-size: 20px;">Teks merah</p>         │   │
│  │                                                                  │   │
│  │  ❌ Tidak direkomendasikan - sulit di-maintain                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. INTERNAL CSS (di dalam <style>):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <head>                                                         │   │
│  │    <style>                                                      │   │
│  │      p {                                                        │   │
│  │        color: red;                                              │   │
│  │        font-size: 20px;                                         │   │
│  │      }                                                          │   │
│  │    </style>                                                     │   │
│  │  </head>                                                        │   │
│  │                                                                  │   │
│  │  ⚠️ OK untuk prototyping, tidak ideal untuk produksi           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. EXTERNAL CSS (file terpisah) - DIREKOMENDASIKAN:                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- Di HTML -->                                               │   │
│  │  <head>                                                         │   │
│  │    <link rel="stylesheet" href="styles.css">                    │   │
│  │  </head>                                                        │   │
│  │                                                                  │   │
│  │  /* Di styles.css */                                            │   │
│  │  p {                                                            │   │
│  │    color: red;                                                  │   │
│  │    font-size: 20px;                                             │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  ✅ Best practice - reusable, cacheable, maintainable          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Sintaks CSS

```
SINTAKS DASAR CSS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR:                                                             │
│                                                                         │
│    selector {                                                          │
│      property: value;                                                  │
│      property: value;                                                  │
│    }                                                                   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    h1 {                    ← Selector (target elemen)           │   │
│  │      color: blue;          ← Property: value;                   │   │
│  │      font-size: 24px;      ← Property: value;                   │   │
│  │      margin-bottom: 10px;  ← Property: value;                   │   │
│  │    }                       ← Closing brace                      │   │
│  │    └──────────────────┘                                         │   │
│  │         Declaration block                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMENTAR CSS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Ini adalah komentar satu baris */                           │   │
│  │                                                                  │   │
│  │  /*                                                             │   │
│  │   * Ini adalah komentar                                         │   │
│  │   * multi-baris                                                 │   │
│  │   */                                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. CSS Selectors

```
CSS SELECTORS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BASIC SELECTORS:                                                      │
│  ┌───────────────────┬─────────────────────────────────────────────┐   │
│  │    Selector       │  Penjelasan                                 │   │
│  ├───────────────────┼─────────────────────────────────────────────┤   │
│  │ *                 │  Universal - semua elemen                  │   │
│  │ element           │  Tag HTML (p, h1, div, a)                  │   │
│  │ .class            │  Class attribute                           │   │
│  │ #id               │  ID attribute                              │   │
│  │ [attr]            │  Attribute selector                        │   │
│  └───────────────────┴─────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Universal selector */                                       │   │
│  │  * { margin: 0; padding: 0; }                                   │   │
│  │                                                                  │   │
│  │  /* Element selector */                                         │   │
│  │  p { color: black; }                                            │   │
│  │  h1 { font-size: 32px; }                                        │   │
│  │                                                                  │   │
│  │  /* Class selector (.) */                                       │   │
│  │  .highlight { background: yellow; }                             │   │
│  │  .btn { padding: 10px 20px; }                                   │   │
│  │                                                                  │   │
│  │  /* ID selector (#) */                                          │   │
│  │  #header { height: 80px; }                                      │   │
│  │  #main-content { width: 960px; }                                │   │
│  │                                                                  │   │
│  │  /* Attribute selector */                                       │   │
│  │  [type="text"] { border: 1px solid gray; }                      │   │
│  │  [href^="https"] { color: green; }                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMBINATOR SELECTORS:                                                 │
│  ┌───────────────────┬─────────────────────────────────────────────┐   │
│  │    Selector       │  Penjelasan                                 │   │
│  ├───────────────────┼─────────────────────────────────────────────┤   │
│  │ A B               │  Descendant (B di dalam A)                 │   │
│  │ A > B             │  Direct child (B anak langsung A)          │   │
│  │ A + B             │  Adjacent sibling (B setelah A)            │   │
│  │ A ~ B             │  General sibling (B saudara A)             │   │
│  │ A, B              │  Grouping (A dan B)                        │   │
│  └───────────────────┴─────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH COMBINATOR:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Descendant: p di dalam div */                               │   │
│  │  div p { color: gray; }                                         │   │
│  │                                                                  │   │
│  │  /* Direct child: li langsung di dalam ul */                    │   │
│  │  ul > li { list-style: none; }                                  │   │
│  │                                                                  │   │
│  │  /* Adjacent sibling: p tepat setelah h1 */                     │   │
│  │  h1 + p { margin-top: 0; }                                      │   │
│  │                                                                  │   │
│  │  /* Grouping: h1, h2, h3 semua sama */                          │   │
│  │  h1, h2, h3 { font-family: Arial; }                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PSEUDO-CLASS SELECTORS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  a:hover { color: red; }        /* Saat mouse hover */          │   │
│  │  a:visited { color: purple; }   /* Link sudah dikunjungi */     │   │
│  │  input:focus { outline: blue; } /* Saat fokus */                │   │
│  │  li:first-child { font-weight: bold; }                          │   │
│  │  li:last-child { border: none; }                                │   │
│  │  li:nth-child(2) { color: red; }                                │   │
│  │  li:nth-child(odd) { background: #f0f0f0; }                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Specificity (Prioritas)

```
CSS SPECIFICITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Ketika ada konflik, CSS menggunakan SPECIFICITY untuk menentukan     │
│  style mana yang dipakai.                                              │
│                                                                         │
│  URUTAN PRIORITAS (Rendah → Tinggi):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Element selector       (p, div, h1)           = 0,0,1      │   │
│  │  2. Class/pseudo-class     (.class, :hover)       = 0,1,0      │   │
│  │  3. ID selector            (#id)                  = 1,0,0      │   │
│  │  4. Inline style           (style="...")          = 1,0,0,0    │   │
│  │  5. !important                                    = Tertinggi   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PERHITUNGAN:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  p                         = 0,0,1 (1 element)                 │   │
│  │  .intro                    = 0,1,0 (1 class)                   │   │
│  │  p.intro                   = 0,1,1 (1 class + 1 element)       │   │
│  │  #header                   = 1,0,0 (1 id)                      │   │
│  │  #header .nav li           = 1,1,1 (1 id + 1 class + 1 elem)   │   │
│  │  #header .nav li a:hover   = 1,2,2                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH KONFLIK:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* CSS */                                                      │   │
│  │  p { color: blue; }           /* 0,0,1 */                       │   │
│  │  .text { color: green; }      /* 0,1,0 - MENANG */              │   │
│  │  #intro { color: red; }       /* 1,0,0 - MENANG lebih tinggi */ │   │
│  │                                                                  │   │
│  │  <!-- HTML -->                                                  │   │
│  │  <p class="text" id="intro">Warna?</p>                          │   │
│  │                                                                  │   │
│  │  Hasil: MERAH (karena #id punya specificity tertinggi)         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ⚠️ HINDARI !important - sulit di-debug dan di-maintain!              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Color & Background

```
COLOR DAN BACKGROUND

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FORMAT WARNA:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Named colors */                                             │   │
│  │  color: red;                                                    │   │
│  │  color: blue;                                                   │   │
│  │  color: transparent;                                            │   │
│  │                                                                  │   │
│  │  /* Hexadecimal */                                              │   │
│  │  color: #ff0000;      /* Red */                                 │   │
│  │  color: #f00;         /* Shorthand */                           │   │
│  │  color: #ff000080;    /* With alpha (50% opacity) */            │   │
│  │                                                                  │   │
│  │  /* RGB */                                                      │   │
│  │  color: rgb(255, 0, 0);                                         │   │
│  │  color: rgba(255, 0, 0, 0.5);    /* With alpha */               │   │
│  │                                                                  │   │
│  │  /* HSL (Hue, Saturation, Lightness) */                         │   │
│  │  color: hsl(0, 100%, 50%);       /* Red */                      │   │
│  │  color: hsla(0, 100%, 50%, 0.5); /* With alpha */               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BACKGROUND PROPERTIES:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Warna background */                                         │   │
│  │  background-color: #f0f0f0;                                     │   │
│  │                                                                  │   │
│  │  /* Gambar background */                                        │   │
│  │  background-image: url('bg.jpg');                               │   │
│  │  background-repeat: no-repeat;   /* repeat, repeat-x, repeat-y*/│   │
│  │  background-position: center;    /* top, bottom, left, right */ │   │
│  │  background-size: cover;         /* contain, 100%, auto */      │   │
│  │  background-attachment: fixed;   /* scroll, local */            │   │
│  │                                                                  │   │
│  │  /* Shorthand */                                                │   │
│  │  background: #f0f0f0 url('bg.jpg') no-repeat center/cover;      │   │
│  │                                                                  │   │
│  │  /* Gradient */                                                 │   │
│  │  background: linear-gradient(to right, #ff0000, #0000ff);       │   │
│  │  background: radial-gradient(circle, #fff, #000);               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Typography (Font)

```
TYPOGRAPHY / FONT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FONT PROPERTIES:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Font family */                                              │   │
│  │  font-family: Arial, Helvetica, sans-serif;                     │   │
│  │  font-family: 'Times New Roman', serif;                         │   │
│  │  font-family: 'Courier New', monospace;                         │   │
│  │                                                                  │   │
│  │  /* Font size */                                                │   │
│  │  font-size: 16px;                                               │   │
│  │  font-size: 1.2em;                                              │   │
│  │  font-size: 1rem;                                               │   │
│  │                                                                  │   │
│  │  /* Font weight */                                              │   │
│  │  font-weight: normal;    /* 400 */                              │   │
│  │  font-weight: bold;      /* 700 */                              │   │
│  │  font-weight: 100-900;                                          │   │
│  │                                                                  │   │
│  │  /* Font style */                                               │   │
│  │  font-style: normal;                                            │   │
│  │  font-style: italic;                                            │   │
│  │                                                                  │   │
│  │  /* Shorthand */                                                │   │
│  │  font: italic bold 16px/1.5 Arial, sans-serif;                  │   │
│  │        └────┘ └──┘ └──┘ └─┘ └──────────────────┘                │   │
│  │        style weight size line-height family                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEXT PROPERTIES:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  text-align: left | center | right | justify;                   │   │
│  │  text-decoration: none | underline | line-through | overline;   │   │
│  │  text-transform: none | uppercase | lowercase | capitalize;     │   │
│  │  text-indent: 20px;                                             │   │
│  │  letter-spacing: 2px;                                           │   │
│  │  word-spacing: 4px;                                             │   │
│  │  line-height: 1.5;                                              │   │
│  │  white-space: normal | nowrap | pre | pre-wrap;                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GOOGLE FONTS:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <!-- Di HTML <head> -->                                        │   │
│  │  <link href="https://fonts.googleapis.com/css2?                 │   │
│  │        family=Roboto:wght@400;700&display=swap"                 │   │
│  │        rel="stylesheet">                                        │   │
│  │                                                                  │   │
│  │  /* Di CSS */                                                   │   │
│  │  body { font-family: 'Roboto', sans-serif; }                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Box Model

```
CSS BOX MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Setiap elemen HTML adalah sebuah "box" dengan 4 area:                 │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                         MARGIN                                     │ │
│  │   ┌───────────────────────────────────────────────────────────┐   │ │
│  │   │                      BORDER                               │   │ │
│  │   │   ┌───────────────────────────────────────────────────┐   │   │ │
│  │   │   │                  PADDING                          │   │   │ │
│  │   │   │   ┌───────────────────────────────────────────┐   │   │   │ │
│  │   │   │   │                                           │   │   │   │ │
│  │   │   │   │              CONTENT                      │   │   │   │ │
│  │   │   │   │         (width x height)                  │   │   │   │ │
│  │   │   │   │                                           │   │   │   │ │
│  │   │   │   └───────────────────────────────────────────┘   │   │   │ │
│  │   │   └───────────────────────────────────────────────────┘   │   │ │
│  │   └───────────────────────────────────────────────────────────┘   │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  PROPERTIES:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Width & Height */                                           │   │
│  │  width: 300px;                                                  │   │
│  │  height: 200px;                                                 │   │
│  │  max-width: 100%;                                               │   │
│  │  min-height: 50px;                                              │   │
│  │                                                                  │   │
│  │  /* Padding (jarak dalam) */                                    │   │
│  │  padding: 10px;               /* semua sisi */                  │   │
│  │  padding: 10px 20px;          /* atas-bawah, kiri-kanan */      │   │
│  │  padding: 10px 20px 15px 25px;/* atas, kanan, bawah, kiri */    │   │
│  │  padding-top: 10px;                                             │   │
│  │  padding-right: 20px;                                           │   │
│  │  padding-bottom: 15px;                                          │   │
│  │  padding-left: 25px;                                            │   │
│  │                                                                  │   │
│  │  /* Margin (jarak luar) */                                      │   │
│  │  margin: 10px;                                                  │   │
│  │  margin: 10px auto;           /* Center horizontally */         │   │
│  │  margin-top: 20px;                                              │   │
│  │                                                                  │   │
│  │  /* Border */                                                   │   │
│  │  border: 1px solid black;                                       │   │
│  │  border-width: 2px;                                             │   │
│  │  border-style: solid | dashed | dotted | double | none;         │   │
│  │  border-color: #333;                                            │   │
│  │  border-radius: 5px;          /* Rounded corners */             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BOX-SIZING:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Default: content-box */                                     │   │
│  │  /* Total width = width + padding + border */                   │   │
│  │  width: 300px;                                                  │   │
│  │  padding: 20px;                                                 │   │
│  │  border: 5px;                                                   │   │
│  │  /* Total = 300 + 40 + 10 = 350px */                            │   │
│  │                                                                  │   │
│  │  /* Recommended: border-box */                                  │   │
│  │  box-sizing: border-box;                                        │   │
│  │  /* Total width = width (termasuk padding & border) */          │   │
│  │                                                                  │   │
│  │  /* Best practice: set global */                                │   │
│  │  *, *::before, *::after {                                       │   │
│  │    box-sizing: border-box;                                      │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Display Property

```
DISPLAY PROPERTY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NILAI DISPLAY:                                                        │
│  ┌───────────────────┬─────────────────────────────────────────────┐   │
│  │    Value          │  Perilaku                                   │   │
│  ├───────────────────┼─────────────────────────────────────────────┤   │
│  │ block             │  Satu baris penuh, bisa set width/height   │   │
│  │ inline            │  Mengalir seperti teks, tidak bisa w/h     │   │
│  │ inline-block      │  Inline tapi bisa set width/height         │   │
│  │ none              │  Elemen disembunyikan (tidak ada di DOM)   │   │
│  │ flex              │  Flexbox container                         │   │
│  │ grid              │  Grid container                            │   │
│  │ table             │  Berperilaku seperti table                 │   │
│  └───────────────────┴─────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Block elements: div, p, h1-h6, section, header, footer */   │   │
│  │  div { display: block; }                                        │   │
│  │                                                                  │   │
│  │  /* Inline elements: span, a, strong, em */                     │   │
│  │  span { display: inline; }                                      │   │
│  │                                                                  │   │
│  │  /* Inline-block: untuk navigasi, buttons */                    │   │
│  │  .nav-item { display: inline-block; }                           │   │
│  │                                                                  │   │
│  │  /* Hide element */                                             │   │
│  │  .hidden { display: none; }                                     │   │
│  │                                                                  │   │
│  │  /* Visibility (tetap ambil ruang) */                           │   │
│  │  .invisible { visibility: hidden; }                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Units (Satuan)

```
CSS UNITS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ABSOLUTE UNITS:                                                       │
│  ┌───────────────┬─────────────────────────────────────────────────┐   │
│  │    Unit       │  Penjelasan                                     │   │
│  ├───────────────┼─────────────────────────────────────────────────┤   │
│  │ px            │  Pixels - paling umum                          │   │
│  │ pt            │  Points (1pt = 1/72 inch) - untuk print        │   │
│  │ cm, mm, in    │  Centimeter, millimeter, inch                  │   │
│  └───────────────┴─────────────────────────────────────────────────┘   │
│                                                                         │
│  RELATIVE UNITS (direkomendasikan untuk responsive):                   │
│  ┌───────────────┬─────────────────────────────────────────────────┐   │
│  │    Unit       │  Penjelasan                                     │   │
│  ├───────────────┼─────────────────────────────────────────────────┤   │
│  │ %             │  Persentase dari parent                        │   │
│  │ em            │  Relatif ke font-size parent                   │   │
│  │ rem           │  Relatif ke font-size root (html)              │   │
│  │ vw            │  1% viewport width                             │   │
│  │ vh            │  1% viewport height                            │   │
│  │ vmin          │  1% dari viewport terkecil                     │   │
│  │ vmax          │  1% dari viewport terbesar                     │   │
│  └───────────────┴─────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  html { font-size: 16px; }  /* Base size */                     │   │
│  │                                                                  │   │
│  │  /* rem - konsisten */                                          │   │
│  │  h1 { font-size: 2rem; }    /* 32px */                          │   │
│  │  p { font-size: 1rem; }     /* 16px */                          │   │
│  │                                                                  │   │
│  │  /* Viewport units */                                           │   │
│  │  .hero { height: 100vh; }   /* Full screen height */            │   │
│  │  .container { width: 80vw; }                                    │   │
│  │                                                                  │   │
│  │  /* Percentage */                                               │   │
│  │  .sidebar { width: 25%; }                                       │   │
│  │  .main { width: 75%; }                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RINGKASAN CHAPTER 4

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CSS mengontrol tampilan visual halaman web.                          │
│                                                                         │
│  CARA MENAMBAHKAN CSS:                                                 │
│  • Inline (tidak direkomendasikan)                                    │
│  • Internal (<style> di head)                                         │
│  • External (file .css terpisah) - BEST PRACTICE                      │
│                                                                         │
│  SELECTORS:                                                            │
│  • Element (p, h1), Class (.class), ID (#id)                          │
│  • Combinators (descendant, child, sibling)                           │
│  • Pseudo-class (:hover, :first-child)                                │
│                                                                         │
│  PROPERTIES DASAR:                                                     │
│  • Color: hex, rgb, hsl                                               │
│  • Background: color, image, gradient                                 │
│  • Font: family, size, weight, style                                  │
│  • Text: align, decoration, transform                                 │
│                                                                         │
│  BOX MODEL:                                                            │
│  • Content → Padding → Border → Margin                                │
│  • Gunakan box-sizing: border-box                                     │
│                                                                         │
│  UNITS:                                                                │
│  • Absolute: px, pt                                                   │
│  • Relative: %, em, rem, vw, vh                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

### Latihan 1: Styling Text
Buat halaman dengan heading dan paragraf, lalu styling:
- Font family berbeda untuk heading dan paragraf
- Warna berbeda untuk masing-masing
- Line-height dan letter-spacing

### Latihan 2: Box Model
Buat 3 div dengan class berbeda, masing-masing dengan:
- Padding, margin, border berbeda
- Background color berbeda
- Border-radius

### Latihan 3: Card Component
Buat card component dengan:
- Background putih/abu-abu
- Border-radius untuk rounded corners
- Shadow (box-shadow)
- Padding internal

---

## 13. Referensi

1. MDN Web Docs. "CSS Reference." Mozilla.
2. W3Schools. "CSS Tutorial."
3. CSS-Tricks. "A Complete Guide to CSS."

---

## 14. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**CSS Layout**
- Flexbox
- CSS Grid
- Positioning (static, relative, absolute, fixed)
- Float dan Clear
