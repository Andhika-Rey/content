# CSS Layout
**Persona:** Eko Budi Setiawan, S.Kom., M.T.
**Mata Kuliah:** Pemrograman Web 1
**Kode:** 01155
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-15
**Level:** Intermediate
**Keywords:** layout, flexbox, grid, positioning, float, display, container, responsive

---

## 1. Pendahuluan

```
CSS LAYOUT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Layout CSS mengatur POSISI dan SUSUNAN elemen di halaman web.         │
│                                                                         │
│  METODE LAYOUT:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Normal Flow     - Default HTML                             │   │
│  │  2. Float           - Tradisional (legacy)                     │   │
│  │  3. Positioning     - Absolute, relative, fixed                │   │
│  │  4. Flexbox         - 1 dimensi (row/column) ⭐                │   │
│  │  5. CSS Grid        - 2 dimensi (rows & columns) ⭐            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami normal flow dan display property                    │   │
│  │ • Menguasai CSS Flexbox untuk layout 1D                        │   │
│  │ • Menguasai CSS Grid untuk layout 2D                           │   │
│  │ • Menggunakan positioning (relative, absolute, fixed)          │   │
│  │ • Membuat layout halaman yang kompleks                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Flexbox

### 2.1 Konsep Dasar

```
FLEXBOX - FLEXIBLE BOX LAYOUT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Flexbox adalah layout 1 DIMENSI - mengatur item dalam ROW atau COLUMN.│
│                                                                         │
│  STRUKTUR:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <div class="container">    ← Flex Container (parent)          │   │
│  │    <div class="item">1</div>  ← Flex Item (child)              │   │
│  │    <div class="item">2</div>                                    │   │
│  │    <div class="item">3</div>                                    │   │
│  │  </div>                                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAKTIFKAN FLEXBOX:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .container {                                                   │   │
│  │    display: flex;    /* atau inline-flex */                     │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AXIS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  flex-direction: row (default)                                  │   │
│  │  ┌──────────────────────────────────────────────────────────┐   │   │
│  │  │ [1] ───▶ [2] ───▶ [3]     MAIN AXIS (horizontal)        │   │   │
│  │  │  │                                                       │   │   │
│  │  │  ▼                                                       │   │   │
│  │  │ CROSS AXIS (vertical)                                    │   │   │
│  │  └──────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  flex-direction: column                                         │   │
│  │  ┌────────────────────┐                                         │   │
│  │  │ [1]     MAIN AXIS  │                                         │   │
│  │  │  │      (vertical) │                                         │   │
│  │  │  ▼                 │                                         │   │
│  │  │ [2]                │──▶ CROSS AXIS (horizontal)              │   │
│  │  │  │                 │                                         │   │
│  │  │  ▼                 │                                         │   │
│  │  │ [3]                │                                         │   │
│  │  └────────────────────┘                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Container Properties

```
FLEX CONTAINER PROPERTIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. flex-direction:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  flex-direction: row;            [1] [2] [3] →                 │   │
│  │  flex-direction: row-reverse;    ← [3] [2] [1]                 │   │
│  │  flex-direction: column;         [1]                            │   │
│  │                                  [2]                            │   │
│  │                                  [3] ↓                          │   │
│  │  flex-direction: column-reverse; [3]                            │   │
│  │                                  [2]                            │   │
│  │                                  [1] ↑                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. justify-content (Main Axis):                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  flex-start:       |[1][2][3]          |                       │   │
│  │  flex-end:         |          [1][2][3]|                       │   │
│  │  center:           |    [1][2][3]      |                       │   │
│  │  space-between:    |[1]    [2]    [3]  |                       │   │
│  │  space-around:     | [1]  [2]  [3]     |                       │   │
│  │  space-evenly:     |  [1]  [2]  [3]    |                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. align-items (Cross Axis):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  flex-start:   ┌──────────────┐         stretch:  ┌──────────┐ │   │
│  │                │[1][2][3]     │                   │[1][2][3] │ │   │
│  │                │              │                   │[ ][ ][ ] │ │   │
│  │                └──────────────┘                   │[ ][ ][ ] │ │   │
│  │                                                   └──────────┘ │   │
│  │  flex-end:     ┌──────────────┐         center:   ┌──────────┐ │   │
│  │                │              │                   │          │ │   │
│  │                │[1][2][3]     │                   │[1][2][3] │ │   │
│  │                └──────────────┘                   └──────────┘ │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. flex-wrap:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  nowrap:       [1][2][3][4][5][6]  (semua 1 baris, bisa overflow)│  │
│  │  wrap:         [1][2][3][4]                                     │   │
│  │                [5][6]               (pindah baris jika penuh)   │   │
│  │  wrap-reverse: [5][6]                                           │   │
│  │                [1][2][3][4]                                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. gap:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  gap: 10px;              /* row-gap dan column-gap */           │   │
│  │  gap: 10px 20px;         /* row-gap, column-gap */              │   │
│  │  row-gap: 10px;                                                 │   │
│  │  column-gap: 20px;                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Item Properties

```
FLEX ITEM PROPERTIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. flex-grow (kemampuan membesar):                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .item { flex-grow: 0; }   /* Default: tidak membesar */        │   │
│  │  .item { flex-grow: 1; }   /* Membesar mengisi ruang */         │   │
│  │                                                                  │   │
│  │  [  1  ] [  2  ] [  3  ]   flex-grow: 0 untuk semua             │   │
│  │  [    1    ][    2    ][    3    ]  flex-grow: 1 untuk semua   │   │
│  │  [1] [      2       ] [3]  flex-grow: 1 hanya untuk item 2     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. flex-shrink (kemampuan mengecil):                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .item { flex-shrink: 1; }  /* Default: bisa mengecil */        │   │
│  │  .item { flex-shrink: 0; }  /* Tidak bisa mengecil */           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. flex-basis (ukuran awal):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .item { flex-basis: auto; }  /* Default: sesuai content */     │   │
│  │  .item { flex-basis: 200px; } /* Ukuran awal 200px */           │   │
│  │  .item { flex-basis: 25%; }   /* 25% dari container */          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. flex (shorthand):                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  flex: flex-grow flex-shrink flex-basis;                        │   │
│  │                                                                  │   │
│  │  flex: 1;          /* flex: 1 1 0 */                            │   │
│  │  flex: auto;       /* flex: 1 1 auto */                         │   │
│  │  flex: none;       /* flex: 0 0 auto */                         │   │
│  │  flex: 0 1 200px;  /* grow:0, shrink:1, basis:200px */          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. align-self (override align-items):                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .item-2 { align-self: flex-end; }                              │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────┐                                 │   │
│  │  │[1]          [3]           │                                 │   │
│  │  │                           │                                 │   │
│  │  │        [2]                │  item-2 di bawah               │   │
│  │  └────────────────────────────┘                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  6. order (urutan tampilan):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Default: order: 0 */                                        │   │
│  │  .item-1 { order: 3; }                                          │   │
│  │  .item-2 { order: 1; }                                          │   │
│  │  .item-3 { order: 2; }                                          │   │
│  │                                                                  │   │
│  │  Tampilan: [2] [3] [1]  (urutan berdasarkan order)             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. CSS Grid

### 3.1 Konsep Dasar

```
CSS GRID - 2D LAYOUT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CSS Grid adalah layout 2 DIMENSI - mengatur ROWS dan COLUMNS.         │
│                                                                         │
│  STRUKTUR:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  <div class="grid-container">                                   │   │
│  │    <div class="grid-item">1</div>                               │   │
│  │    <div class="grid-item">2</div>                               │   │
│  │    <div class="grid-item">3</div>                               │   │
│  │    <div class="grid-item">4</div>                               │   │
│  │  </div>                                                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAKTIFKAN GRID:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .grid-container {                                              │   │
│  │    display: grid;    /* atau inline-grid */                     │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TERMINOLOGI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │     Column 1    Column 2    Column 3                            │   │
│  │         │           │           │                               │   │
│  │         ▼           ▼           ▼                               │   │
│  │  ┌──────────┬──────────┬──────────┐ ← Row 1                     │   │
│  │  │  Cell    │  Cell    │  Cell    │                             │   │
│  │  ├──────────┼──────────┼──────────┤ ← Row 2                     │   │
│  │  │  Cell    │  Cell    │  Cell    │                             │   │
│  │  └──────────┴──────────┴──────────┘                             │   │
│  │       ↑                                                         │   │
│  │   Grid Line                                                     │   │
│  │                                                                  │   │
│  │  • Grid Line: garis pemisah (1, 2, 3, ...)                     │   │
│  │  • Grid Track: space antara 2 garis (row/column)               │   │
│  │  • Grid Cell: 1 kotak                                          │   │
│  │  • Grid Area: gabungan beberapa cell                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Container Properties

```
GRID CONTAINER PROPERTIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. grid-template-columns & grid-template-rows:                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .container {                                                   │   │
│  │    display: grid;                                               │   │
│  │    grid-template-columns: 200px 200px 200px;   /* 3 kolom */   │   │
│  │    grid-template-rows: 100px 100px;            /* 2 baris */   │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  /* Menggunakan fr (fractional unit) */                         │   │
│  │  grid-template-columns: 1fr 2fr 1fr;  /* 1:2:1 ratio */        │   │
│  │                                                                  │   │
│  │  /* Menggunakan repeat() */                                     │   │
│  │  grid-template-columns: repeat(3, 1fr);      /* 3 x 1fr */     │   │
│  │  grid-template-columns: repeat(4, 100px);    /* 4 x 100px */   │   │
│  │                                                                  │   │
│  │  /* auto-fill dan auto-fit (responsive) */                      │   │
│  │  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); │   │
│  │  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));  │   │
│  │                                                                  │   │
│  │  /* Kombinasi */                                                │   │
│  │  grid-template-columns: 200px 1fr 2fr;                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. gap:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  gap: 20px;              /* row dan column gap sama */          │   │
│  │  gap: 10px 20px;         /* row-gap 10px, column-gap 20px */    │   │
│  │  row-gap: 10px;                                                 │   │
│  │  column-gap: 20px;                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. justify-items & align-items:                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  justify-items: start | end | center | stretch;                 │   │
│  │  /* Horizontal alignment dalam cell */                          │   │
│  │                                                                  │   │
│  │  align-items: start | end | center | stretch;                   │   │
│  │  /* Vertical alignment dalam cell */                            │   │
│  │                                                                  │   │
│  │  place-items: center center;  /* shorthand */                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. justify-content & align-content:                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Jika grid lebih kecil dari container */                     │   │
│  │  justify-content: start | end | center | space-between |       │   │
│  │                   space-around | space-evenly;                  │   │
│  │  align-content: start | end | center | space-between |         │   │
│  │                 space-around | space-evenly;                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Item Properties

```
GRID ITEM PROPERTIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. grid-column & grid-row:                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Grid Line 1  2  3  4 */                                     │   │
│  │  /*           |--|--|--|  */                                    │   │
│  │                                                                  │   │
│  │  .item {                                                        │   │
│  │    grid-column: 1 / 3;    /* dari line 1 sampai 3 (2 kolom) */ │   │
│  │    grid-row: 1 / 2;       /* dari line 1 sampai 2 (1 baris) */ │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  /* Shorthand */                                                │   │
│  │  grid-column: 1 / span 2; /* mulai 1, span 2 kolom */          │   │
│  │  grid-row: 2 / span 3;    /* mulai 2, span 3 baris */          │   │
│  │                                                                  │   │
│  │  /* Single value */                                             │   │
│  │  grid-column: 2;          /* di kolom 2 */                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. grid-area:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Shorthand: row-start / col-start / row-end / col-end */    │   │
│  │  .item { grid-area: 1 / 1 / 3 / 4; }                            │   │
│  │                                                                  │   │
│  │  /* Atau dengan nama area */                                    │   │
│  │  .container {                                                   │   │
│  │    grid-template-areas:                                         │   │
│  │      "header header header"                                     │   │
│  │      "sidebar main main"                                        │   │
│  │      "footer footer footer";                                    │   │
│  │  }                                                              │   │
│  │  .header { grid-area: header; }                                 │   │
│  │  .sidebar { grid-area: sidebar; }                               │   │
│  │  .main { grid-area: main; }                                     │   │
│  │  .footer { grid-area: footer; }                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. justify-self & align-self:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .item {                                                        │   │
│  │    justify-self: start | end | center | stretch;               │   │
│  │    align-self: start | end | center | stretch;                 │   │
│  │    place-self: center center;  /* shorthand */                 │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Positioning

```
CSS POSITIONING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  POSITION VALUES:                                                      │
│  ┌───────────────┬─────────────────────────────────────────────────┐   │
│  │    Value      │  Perilaku                                       │   │
│  ├───────────────┼─────────────────────────────────────────────────┤   │
│  │ static        │  Default, normal flow                          │   │
│  │ relative      │  Relatif ke posisi normal                      │   │
│  │ absolute      │  Relatif ke ancestor positioned                │   │
│  │ fixed         │  Relatif ke viewport (tidak scroll)            │   │
│  │ sticky        │  Kombinasi relative & fixed                    │   │
│  └───────────────┴─────────────────────────────────────────────────┘   │
│                                                                         │
│  1. RELATIVE:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .box {                                                         │   │
│  │    position: relative;                                          │   │
│  │    top: 20px;     /* geser 20px dari atas */                   │   │
│  │    left: 30px;    /* geser 30px dari kiri */                   │   │
│  │  }                                                              │   │
│  │  /* Elemen bergeser TAPI ruang aslinya tetap ada */            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. ABSOLUTE:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .parent {                                                      │   │
│  │    position: relative;  /* Jadi reference point */             │   │
│  │  }                                                              │   │
│  │  .child {                                                       │   │
│  │    position: absolute;                                          │   │
│  │    top: 0;                                                      │   │
│  │    right: 0;                                                    │   │
│  │  }                                                              │   │
│  │  /* Child berada di pojok kanan atas parent */                 │   │
│  │  /* Keluar dari normal flow */                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. FIXED:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .navbar {                                                      │   │
│  │    position: fixed;                                             │   │
│  │    top: 0;                                                      │   │
│  │    left: 0;                                                     │   │
│  │    right: 0;                                                    │   │
│  │    height: 60px;                                                │   │
│  │  }                                                              │   │
│  │  /* Navbar tetap di atas meskipun scroll */                    │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. STICKY:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .section-header {                                              │   │
│  │    position: sticky;                                            │   │
│  │    top: 0;                                                      │   │
│  │  }                                                              │   │
│  │  /* Normal sampai scroll mencapai top: 0, lalu fixed */        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Z-INDEX (Layer):                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .element {                                                     │   │
│  │    position: relative;  /* z-index hanya work dengan position */│  │
│  │    z-index: 10;         /* Lebih tinggi = di depan */          │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Layout Praktis

```
LAYOUT PRAKTIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CENTERING ELEMENT:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /* Flexbox centering */                                        │   │
│  │  .parent {                                                      │   │
│  │    display: flex;                                               │   │
│  │    justify-content: center;                                     │   │
│  │    align-items: center;                                         │   │
│  │    height: 100vh;                                               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  /* Grid centering */                                           │   │
│  │  .parent {                                                      │   │
│  │    display: grid;                                               │   │
│  │    place-items: center;                                         │   │
│  │    height: 100vh;                                               │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  /* Absolute centering */                                       │   │
│  │  .child {                                                       │   │
│  │    position: absolute;                                          │   │
│  │    top: 50%;                                                    │   │
│  │    left: 50%;                                                   │   │
│  │    transform: translate(-50%, -50%);                            │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HOLY GRAIL LAYOUT:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ┌───────────────────────────────────────────────┐              │   │
│  │  │                   HEADER                      │              │   │
│  │  ├────────┬──────────────────────────┬──────────┤              │   │
│  │  │        │                          │          │              │   │
│  │  │  NAV   │         MAIN             │  ASIDE   │              │   │
│  │  │        │                          │          │              │   │
│  │  ├────────┴──────────────────────────┴──────────┤              │   │
│  │  │                   FOOTER                      │              │   │
│  │  └───────────────────────────────────────────────┘              │   │
│  │                                                                  │   │
│  │  .container {                                                   │   │
│  │    display: grid;                                               │   │
│  │    grid-template-columns: 200px 1fr 200px;                      │   │
│  │    grid-template-rows: auto 1fr auto;                           │   │
│  │    grid-template-areas:                                         │   │
│  │      "header header header"                                     │   │
│  │      "nav main aside"                                           │   │
│  │      "footer footer footer";                                    │   │
│  │    min-height: 100vh;                                           │   │
│  │  }                                                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CARD GRID:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  .cards {                                                       │   │
│  │    display: grid;                                               │   │
│  │    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); │   │
│  │    gap: 20px;                                                   │   │
│  │  }                                                              │   │
│  │  /* Responsive tanpa media query! */                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Rangkuman

```
RINGKASAN CHAPTER 5

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FLEXBOX (1D Layout):                                                  │
│  • Container: display: flex, flex-direction, justify-content,         │
│    align-items, flex-wrap, gap                                        │
│  • Item: flex-grow, flex-shrink, flex-basis, order, align-self        │
│  • Gunakan untuk: navbar, card row, centering                         │
│                                                                         │
│  CSS GRID (2D Layout):                                                 │
│  • Container: display: grid, grid-template-columns/rows,              │
│    grid-template-areas, gap                                           │
│  • Item: grid-column, grid-row, grid-area, justify-self, align-self  │
│  • Gunakan untuk: page layout, dashboard, gallery                     │
│                                                                         │
│  POSITIONING:                                                          │
│  • static: default                                                    │
│  • relative: geser dari posisi normal                                 │
│  • absolute: relatif ke positioned ancestor                          │
│  • fixed: relatif ke viewport                                         │
│  • sticky: kombinasi relative + fixed                                 │
│                                                                         │
│  TIPS:                                                                 │
│  • Flexbox untuk komponen 1D (navbar, buttons)                        │
│  • Grid untuk layout keseluruhan halaman                              │
│  • Bisa kombinasikan keduanya!                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Latihan

### Latihan 1: Navbar dengan Flexbox
Buat navbar horizontal dengan logo di kiri dan menu di kanan.

### Latihan 2: Card Layout dengan Grid
Buat layout 3 kolom cards yang responsive (auto-fit).

### Latihan 3: Holy Grail Layout
Buat layout lengkap dengan header, sidebar, main, aside, footer.

---

## 8. Referensi

1. CSS-Tricks. "A Complete Guide to Flexbox."
2. CSS-Tricks. "A Complete Guide to CSS Grid."
3. MDN Web Docs. "CSS Layout."

---

## 9. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Responsive Web Design**
- Media Queries
- Mobile-first approach
- Viewport units
- Responsive images
