# Responsive Web Design
**Persona:** Eko Budi Setiawan, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Web 1
**Kode:** 01155
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Intermediate
**Keywords:** responsive, media query, mobile-first, viewport, breakpoint, fluid, adaptive

---

## 1. Pendahuluan

```
RESPONSIVE WEB DESIGN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Responsive Web Design adalah pendekatan desain web yang membuat       │
│  halaman MENYESUAIKAN tampilan ke berbagai ukuran layar.               │
│                                                                         │
│  ┌─────────┐    ┌───────────────┐    ┌────────────────────────────┐   │
│  │ ▓▓▓▓▓▓▓ │    │  ▓▓▓▓▓▓▓▓▓▓▓  │    │  ▓▓▓▓▓▓▓▓▓  ▓▓▓▓▓▓▓▓▓▓▓  │   │
│  │ ─────── │    │  ─────────────│    │  ─────────  ───────────── │   │
│  │ ─────── │    │  ──────  ─────│    │  ──────     ─────  ─────  │   │
│  │ ─────── │    │  ──────  ─────│    │  ──────     ─────  ─────  │   │
│  └─────────┘    └───────────────┘    └────────────────────────────┘   │
│    Mobile           Tablet                    Desktop                  │
│                                                                         │
│  3 PILAR RESPONSIVE DESIGN:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Fluid Grids     - Layout berbasis persentase                │   │
│  │  2. Flexible Images - Gambar yang menyesuaikan                  │   │
│  │  3. Media Queries   - CSS rules berdasarkan kondisi             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami konsep responsive web design                        │   │
│  │ • Menggunakan viewport meta tag                                │   │
│  │ • Menguasai CSS Media Queries                                  │   │
│  │ • Menerapkan mobile-first approach                             │   │
│  │ • Membuat gambar dan media yang responsive                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Viewport Meta Tag

```
VIEWPORT META TAG

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Viewport adalah area tampilan di browser.                             │
│  WAJIB ditambahkan untuk responsive design!                            │
│                                                                         │
│  SINTAKS:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <head>                                                         │   │
│  │    <meta name="viewport"                                        │   │
│  │          content="width=device-width, initial-scale=1.0">       │   │
│  │  </head>                                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENJELASAN:                                                           │
│  ┌───────────────────────┬─────────────────────────────────────────┐   │
│  │     Property          │  Fungsi                                 │   │
│  ├───────────────────────┼─────────────────────────────────────────┤   │
│  │ width=device-width    │  Lebar = lebar perangkat               │   │
│  │ initial-scale=1.0     │  Zoom awal 100%                        │   │
│  │ maximum-scale=1.0     │  Batas zoom maksimal (opsional)        │   │
│  │ user-scalable=no      │  Nonaktifkan zoom (tidak disarankan)   │   │
│  └───────────────────────┴─────────────────────────────────────────┘   │
│                                                                         │
│  TANPA vs DENGAN VIEWPORT:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  TANPA viewport meta:                                           │   │
│  │  • Browser menggunakan viewport default (biasanya 980px)       │   │
│  │  • Halaman tampak kecil/zoom out di mobile                     │   │
│  │                                                                  │   │
│  │  DENGAN viewport meta:                                          │   │
│  │  • Viewport = lebar device                                      │   │
│  │  • 1 CSS pixel = 1 device pixel (approx)                       │   │
│  │  • Media queries bekerja dengan benar                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Media Queries

```
CSS MEDIA QUERIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Media Queries memungkinkan CSS berbeda untuk kondisi berbeda.         │
│                                                                         │
│  SINTAKS DASAR:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  @media media-type and (condition) {                            │   │
│  │    /* CSS rules */                                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  /* Contoh */                                                   │   │
│  │  @media screen and (max-width: 768px) {                         │   │
│  │    .container {                                                 │   │
│  │      width: 100%;                                               │   │
│  │      padding: 10px;                                             │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MEDIA TYPES:                                                          │
│  ┌───────────────┬─────────────────────────────────────────────────┐   │
│  │    Type       │  Penjelasan                                     │   │
│  ├───────────────┼─────────────────────────────────────────────────┤   │
│  │ all           │  Semua device (default)                        │   │
│  │ screen        │  Layar komputer, tablet, phone                 │   │
│  │ print         │  Saat mencetak halaman                         │   │
│  │ speech        │  Screen readers                                │   │
│  └───────────────┴─────────────────────────────────────────────────┘   │
│                                                                         │
│  MEDIA FEATURES:                                                       │
│  ┌───────────────┬─────────────────────────────────────────────────┐   │
│  │   Feature     │  Penjelasan                                     │   │
│  ├───────────────┼─────────────────────────────────────────────────┤   │
│  │ width         │  Lebar viewport                                │   │
│  │ min-width     │  Minimal lebar                                 │   │
│  │ max-width     │  Maksimal lebar                                │   │
│  │ height        │  Tinggi viewport                               │   │
│  │ orientation   │  portrait atau landscape                       │   │
│  │ aspect-ratio  │  Rasio width/height                            │   │
│  │ resolution    │  Resolusi layar (dpi)                          │   │
│  │ hover         │  Apakah device bisa hover                      │   │
│  │ prefers-color-scheme │  Dark/light mode preference            │   │
│  └───────────────┴─────────────────────────────────────────────────┘   │
│                                                                         │
│  LOGICAL OPERATORS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* AND - semua kondisi harus terpenuhi */                      │   │
│  │  @media screen and (min-width: 768px) and (max-width: 1024px) { │   │
│  │    /* Tablet only */                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  /* OR (comma) - salah satu kondisi */                          │   │
│  │  @media screen and (max-width: 600px), print {                  │   │
│  │    /* Mobile atau print */                                      │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  /* NOT - negasi */                                             │   │
│  │  @media not print {                                             │   │
│  │    /* Bukan print */                                            │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Breakpoints

```
BREAKPOINTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Breakpoint adalah titik di mana layout berubah.                       │
│                                                                         │
│  COMMON BREAKPOINTS:                                                   │
│  ┌───────────────────┬─────────────────────────────────────────────┐   │
│  │    Device         │  Breakpoint                                 │   │
│  ├───────────────────┼─────────────────────────────────────────────┤   │
│  │ Extra Small       │  < 576px    (phones portrait)              │   │
│  │ Small             │  ≥ 576px    (phones landscape)             │   │
│  │ Medium            │  ≥ 768px    (tablets)                      │   │
│  │ Large             │  ≥ 992px    (desktops)                     │   │
│  │ Extra Large       │  ≥ 1200px   (large desktops)               │   │
│  │ XXL               │  ≥ 1400px   (extra large screens)          │   │
│  └───────────────────┴─────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH PENGGUNAAN:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Mobile first approach */                                    │   │
│  │  .container { width: 100%; padding: 15px; }                     │   │
│  │                                                                  │   │
│  │  /* Tablet */                                                   │   │
│  │  @media (min-width: 768px) {                                    │   │
│  │    .container { width: 750px; margin: 0 auto; }                 │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  /* Desktop */                                                  │   │
│  │  @media (min-width: 992px) {                                    │   │
│  │    .container { width: 970px; }                                 │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  /* Large Desktop */                                            │   │
│  │  @media (min-width: 1200px) {                                   │   │
│  │    .container { width: 1170px; }                                │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │   0      576     768      992      1200     1400    ∞           │   │
│  │   │───────│───────│────────│────────│────────│──────▶          │   │
│  │   │  XS   │  SM   │   MD   │   LG   │   XL   │  XXL  │          │   │
│  │                                                                  │   │
│  │  Mobile      Tablet       Desktop        Large Desktop           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Mobile-First vs Desktop-First

```
MOBILE-FIRST vs DESKTOP-FIRST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MOBILE-FIRST (Recommended) ⭐:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Base styles = Mobile */                                     │   │
│  │  .nav { display: block; }                                       │   │
│  │  .nav-item { width: 100%; }                                     │   │
│  │                                                                  │   │
│  │  /* Progressively enhance untuk layar lebih besar */            │   │
│  │  @media (min-width: 768px) {                                    │   │
│  │    .nav { display: flex; }                                      │   │
│  │    .nav-item { width: auto; }                                   │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  Keuntungan:                                                    │   │
│  │  • Performa lebih baik di mobile                               │   │
│  │  • CSS lebih ringan                                            │   │
│  │  • Progressive enhancement                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DESKTOP-FIRST:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Base styles = Desktop */                                    │   │
│  │  .nav { display: flex; }                                        │   │
│  │  .nav-item { width: auto; }                                     │   │
│  │                                                                  │   │
│  │  /* Override untuk layar lebih kecil */                         │   │
│  │  @media (max-width: 767px) {                                    │   │
│  │    .nav { display: block; }                                     │   │
│  │    .nav-item { width: 100%; }                                   │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  Kelemahan:                                                     │   │
│  │  • Mobile harus download CSS yang tidak dipakai                │   │
│  │  • Graceful degradation                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBEDAAN:                                                            │
│  ┌──────────────────────────┬──────────────────────────────────────┐   │
│  │      Mobile-First        │        Desktop-First                 │   │
│  ├──────────────────────────┼──────────────────────────────────────┤   │
│  │ Menggunakan min-width   │ Menggunakan max-width               │   │
│  │ Base = mobile           │ Base = desktop                      │   │
│  │ Add features naik       │ Remove features turun               │   │
│  │ Progressive enhancement │ Graceful degradation                │   │
│  └──────────────────────────┴──────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Responsive Images

```
RESPONSIVE IMAGES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FLUID IMAGES (max-width):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  img {                                                          │   │
│  │    max-width: 100%;                                             │   │
│  │    height: auto;                                                │   │
│  │  }                                                              │   │
│  │  /* Gambar tidak melebihi container */                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SRCSET (Multiple sources):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <img src="small.jpg"                                           │   │
│  │       srcset="small.jpg 480w,                                   │   │
│  │               medium.jpg 800w,                                  │   │
│  │               large.jpg 1200w"                                  │   │
│  │       sizes="(max-width: 600px) 480px,                          │   │
│  │              (max-width: 1000px) 800px,                         │   │
│  │              1200px"                                            │   │
│  │       alt="Responsive image">                                   │   │
│  │  /* Browser memilih gambar yang sesuai */                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. PICTURE ELEMENT (Art Direction):                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <picture>                                                      │   │
│  │    <source media="(min-width: 1024px)"                          │   │
│  │            srcset="hero-desktop.jpg">                           │   │
│  │    <source media="(min-width: 768px)"                           │   │
│  │            srcset="hero-tablet.jpg">                            │   │
│  │    <img src="hero-mobile.jpg" alt="Hero image">                 │   │
│  │  </picture>                                                     │   │
│  │  /* Gambar berbeda untuk breakpoint berbeda */                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. BACKGROUND IMAGES:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .hero {                                                        │   │
│  │    background-image: url('mobile.jpg');                         │   │
│  │    background-size: cover;                                      │   │
│  │    background-position: center;                                 │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  @media (min-width: 768px) {                                    │   │
│  │    .hero { background-image: url('desktop.jpg'); }              │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Responsive Typography

```
RESPONSIVE TYPOGRAPHY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MEDIA QUERIES:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  html { font-size: 14px; }                                      │   │
│  │                                                                  │   │
│  │  @media (min-width: 768px) {                                    │   │
│  │    html { font-size: 16px; }                                    │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  @media (min-width: 1200px) {                                   │   │
│  │    html { font-size: 18px; }                                    │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  h1 { font-size: 2rem; }  /* Otomatis scale */                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. CLAMP() FUNCTION (Modern):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* clamp(minimum, preferred, maximum) */                       │   │
│  │  h1 {                                                           │   │
│  │    font-size: clamp(1.5rem, 4vw, 3rem);                         │   │
│  │  }                                                              │   │
│  │  /* Min 1.5rem, ideal 4vw, max 3rem */                          │   │
│  │                                                                  │   │
│  │  p {                                                            │   │
│  │    font-size: clamp(1rem, 2.5vw, 1.25rem);                      │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. VIEWPORT UNITS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  h1 { font-size: 5vw; }        /* 5% viewport width */          │   │
│  │                                                                  │   │
│  │  /* Dengan calc() untuk min size */                             │   │
│  │  h1 { font-size: calc(16px + 2vw); }                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LINE-LENGTH (Readability):                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  p {                                                            │   │
│  │    max-width: 65ch;    /* 65 karakter per baris */              │   │
│  │    /* Ideal: 45-75 karakter */                                  │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Responsive Navigation

```
RESPONSIVE NAVIGATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HAMBURGER MENU PATTERN:                                               │
│                                                                         │
│  DESKTOP:                           MOBILE:                            │
│  ┌────────────────────────────┐    ┌─────────────────────┐             │
│  │ LOGO  [Home][About][Contact]│    │ LOGO           ☰   │             │
│  └────────────────────────────┘    └─────────────────────┘             │
│                                        ↓ click                          │
│                                    ┌─────────────────────┐             │
│                                    │ LOGO           ✕   │             │
│                                    ├─────────────────────┤             │
│                                    │ Home                │             │
│                                    │ About               │             │
│                                    │ Contact             │             │
│                                    └─────────────────────┘             │
│                                                                         │
│  HTML:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <nav class="navbar">                                           │   │
│  │    <div class="logo">Logo</div>                                 │   │
│  │    <button class="menu-toggle" aria-label="Menu">☰</button>     │   │
│  │    <ul class="nav-menu">                                        │   │
│  │      <li><a href="#">Home</a></li>                              │   │
│  │      <li><a href="#">About</a></li>                             │   │
│  │      <li><a href="#">Contact</a></li>                           │   │
│  │    </ul>                                                        │   │
│  │  </nav>                                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CSS:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Mobile first */                                             │   │
│  │  .navbar { display: flex; justify-content: space-between; }     │   │
│  │  .menu-toggle { display: block; }                               │   │
│  │  .nav-menu {                                                    │   │
│  │    display: none;                                               │   │
│  │    position: absolute;                                          │   │
│  │    top: 60px;                                                   │   │
│  │    width: 100%;                                                 │   │
│  │  }                                                              │   │
│  │  .nav-menu.active { display: block; }                           │   │
│  │                                                                  │   │
│  │  /* Desktop */                                                  │   │
│  │  @media (min-width: 768px) {                                    │   │
│  │    .menu-toggle { display: none; }                              │   │
│  │    .nav-menu {                                                  │   │
│  │      display: flex;                                             │   │
│  │      position: static;                                          │   │
│  │      width: auto;                                               │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Modern CSS Features

```
FITUR CSS MODERN UNTUK RESPONSIVE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CONTAINER QUERIES (Baru!):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .card-container {                                              │   │
│  │    container-type: inline-size;                                 │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  @container (min-width: 400px) {                                │   │
│  │    .card { flex-direction: row; }                               │   │
│  │  }                                                              │   │
│  │  /* Style berdasarkan ukuran CONTAINER, bukan viewport */       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. PREFERS-COLOR-SCHEME (Dark Mode):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  :root {                                                        │   │
│  │    --bg-color: #ffffff;                                         │   │
│  │    --text-color: #333333;                                       │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  @media (prefers-color-scheme: dark) {                          │   │
│  │    :root {                                                      │   │
│  │      --bg-color: #1a1a1a;                                       │   │
│  │      --text-color: #ffffff;                                     │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  body {                                                         │   │
│  │    background: var(--bg-color);                                 │   │
│  │    color: var(--text-color);                                    │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. PREFERS-REDUCED-MOTION:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  @media (prefers-reduced-motion: reduce) {                      │   │
│  │    * {                                                          │   │
│  │      animation: none !important;                                │   │
│  │      transition: none !important;                               │   │
│  │    }                                                            │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. ASPECT-RATIO:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .video-container {                                             │   │
│  │    aspect-ratio: 16 / 9;                                        │   │
│  │    width: 100%;                                                 │   │
│  │  }                                                              │   │
│  │  /* Menjaga rasio tanpa padding hack */                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RINGKASAN CHAPTER 6

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RESPONSIVE WEB DESIGN:                                                │
│  • Desain yang menyesuaikan ke berbagai ukuran layar                  │
│  • 3 Pilar: Fluid grids, Flexible images, Media queries               │
│                                                                         │
│  VIEWPORT META TAG:                                                    │
│  • WAJIB: <meta name="viewport" content="width=device-width,          │
│           initial-scale=1.0">                                         │
│                                                                         │
│  MEDIA QUERIES:                                                        │
│  • @media (condition) { ... }                                         │
│  • min-width (mobile-first) atau max-width (desktop-first)            │
│                                                                         │
│  BREAKPOINTS UMUM:                                                     │
│  • Mobile: < 576px                                                    │
│  • Tablet: 768px                                                      │
│  • Desktop: 992px                                                     │
│  • Large: 1200px                                                      │
│                                                                         │
│  MOBILE-FIRST ⭐:                                                      │
│  • Mulai dari mobile, tambah fitur dengan min-width                   │
│  • Performa lebih baik                                                │
│                                                                         │
│  RESPONSIVE IMAGES:                                                    │
│  • max-width: 100%; height: auto;                                     │
│  • srcset dan picture untuk multiple sources                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

### Latihan 1: Media Queries
Buat halaman dengan layout 3 kolom di desktop, 2 kolom di tablet, 1 kolom di mobile.

### Latihan 2: Responsive Navigation
Implementasikan hamburger menu yang muncul di mobile.

### Latihan 3: Responsive Card Grid
Buat card grid yang responsive menggunakan CSS Grid auto-fit.

---

## 12. Referensi

1. MDN Web Docs. "Responsive Design."
2. Google Developers. "Responsive Web Design Basics."
3. CSS-Tricks. "A Complete Guide to CSS Media Queries."

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**JavaScript Introduction**
- Apa itu JavaScript
- Variables dan Data Types
- Operators dan Expressions
- Control Structures
