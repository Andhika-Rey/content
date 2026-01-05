# Visualisasi Data (Data Visualization)
**Persona:** Dr. Maya Sari, S.Kom., M.T.
**Mata Kuliah:** Interaksi Manusia dan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** data visualization, charts, graphs, infographics, dashboard, visual encoding, perception, storytelling with data

---

## 1. Pengantar Visualisasi Data

### 1.1 Definisi dan Tujuan

```
VISUALISASI DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Visualisasi data adalah representasi grafis dari informasi dan data   │
│  menggunakan elemen visual seperti chart, grafik, dan peta             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA VISUALISASI?                                                  │
│                                                                         │
│  Data mentah:                                                          │
│  Q1: 125, Q2: 180, Q3: 210, Q4: 195                                   │
│                                                                         │
│  Visualisasi:                                                           │
│  Q1  ████████░░░░░░░░░░░░░  125                                        │
│  Q2  ████████████░░░░░░░░░  180                                        │
│  Q3  ██████████████░░░░░░░  210  ← Tertinggi!                         │
│  Q4  █████████████░░░░░░░░  195                                        │
│                                                                         │
│  Insight langsung terlihat!                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TUJUAN VISUALISASI:                                                   │
│                                                                         │
│  1. EXPLORATORY (Eksplorasi)                                           │
│     Menemukan pola dan insight dalam data                              │
│     "Apa yang data ini ceritakan?"                                     │
│                                                                         │
│  2. EXPLANATORY (Penjelasan)                                           │
│     Mengkomunikasikan temuan kepada audiens                            │
│     "Ini yang perlu Anda ketahui"                                      │
│                                                                         │
│  3. CONFIRMATORY (Konfirmasi)                                          │
│     Memvalidasi hipotesis atau asumsi                                  │
│     "Apakah dugaan kita benar?"                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MANFAAT:                                                               │
│  • Mempercepat pemahaman                                               │
│  • Mengungkap pola tersembunyi                                         │
│  • Mendukung pengambilan keputusan                                     │
│  • Memorable dan persuasif                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Sejarah Singkat

```
EVOLUSI VISUALISASI DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1700s: AWAL MULA                                                      │
│  William Playfair - "Father of Statistical Graphics"                   │
│  • Pertama kali membuat bar chart (1786)                              │
│  • Pertama kali membuat pie chart (1801)                              │
│  • Pertama kali membuat line chart                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1800s: PETA DAN STATISTIK                                             │
│  • Florence Nightingale: Polar area diagram (1858)                    │
│  • Charles Minard: Napoleon's march map (1869)                        │
│  • John Snow: Cholera map of London (1854)                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1900s: STANDARISASI                                                   │
│  • Edward Tufte: "The Visual Display of Quantitative Information"     │
│  • Jacques Bertin: Semiology of Graphics                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2000s-NOW: ERA DIGITAL                                                │
│  • Interactive visualizations (D3.js, Tableau)                        │
│  • Real-time dashboards                                                │
│  • Big data visualization                                              │
│  • VR/AR data visualization                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Visual Encoding

### 2.1 Channels Visual

```
VISUAL ENCODING CHANNELS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Data di-encode menjadi atribut visual (channels)                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  QUANTITATIVE ACCURACY (Berurut dari paling akurat):                   │
│                                                                         │
│  1. POSITION (Common Scale)     █                                      │
│     Paling akurat               ██                                     │
│                                 ████                                   │
│                                                                         │
│  2. POSITION (Non-aligned)      █       ██     ████                   │
│                                                                         │
│  3. LENGTH                      ─── vs ───────                        │
│                                                                         │
│  4. ANGLE / SLOPE              /   vs  \                              │
│                                                                         │
│  5. AREA                       ○  vs  ◯                               │
│                                (sulit dibandingkan)                    │
│                                                                         │
│  6. VOLUME                     Paling sulit!                           │
│                                                                         │
│  7. COLOR SATURATION           ░ ▒ ▓ █                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CATEGORICAL CHANNELS:                                                 │
│                                                                         │
│  1. POSITION                   ● di sini vs ● di sana                 │
│                                                                         │
│  2. COLOR HUE                  ● ● ● ● (berbeda kategori)             │
│                                                                         │
│  3. SHAPE                      ● ■ ▲ ◆                                │
│                                                                         │
│  4. TEXTURE                    ░░░ ▒▒▒ ▓▓▓                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IMPLIKASI DESIGN:                                                     │
│                                                                         │
│  ✓ Gunakan position/length untuk data kuantitatif penting             │
│  ✓ Gunakan color hue untuk kategori (maks ~7 warna)                   │
│  ✗ Hindari 3D charts (volume sulit diperkirakan)                      │
│  ✗ Hindari pie chart untuk banyak kategori                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Pre-attentive Attributes

```
PRE-ATTENTIVE PROCESSING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Atribut visual yang diproses oleh otak dalam <200ms                   │
│  (sebelum conscious attention)                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Temukan angka 5:                                                       │
│                                                                         │
│  TANPA pre-attentive:                                                  │
│  9 7 1 3 2 4 6 8 5 2 3 1 7 8 9 4 6 2 3 1    ← Butuh waktu!            │
│                                                                         │
│  DENGAN pre-attentive (color):                                         │
│  9 7 1 3 2 4 6 8 5 2 3 1 7 8 9 4 6 2 3 1    ← Langsung terlihat!      │
│                    ↑                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PRE-ATTENTIVE ATTRIBUTES:                                             │
│                                                                         │
│  FORM:                                                                  │
│  • Length        ─── vs ──────                                        │
│  • Width         ═   vs  ═══                                          │
│  • Size          ●   vs   ●                                           │
│  • Shape         ●   vs  ■                                            │
│  • Orientation   |   vs  ─                                            │
│  • Curvature     )   vs  ]                                            │
│  • Enclosure     [●] vs  ●                                            │
│  • Added marks   ●̸   vs  ●                                            │
│                                                                         │
│  COLOR:                                                                │
│  • Hue           ● vs ●                                               │
│  • Intensity     ● vs ○                                               │
│                                                                         │
│  SPATIAL POSITION:                                                     │
│  • 2D position   ●⠀ vs ⠀●                                             │
│                                                                         │
│  MOTION:                                                                │
│  • Flicker       ⚫ vs ○ (blinking)                                    │
│  • Direction     →  vs ←                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  GUNAKAN UNTUK:                                                        │
│  • Highlight data penting                                              │
│  • Menunjukkan anomali                                                 │
│  • Membedakan kategori                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Jenis-Jenis Chart

### 3.1 Comparison Charts

```
CHART UNTUK PERBANDINGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BAR CHART (Horizontal)                                             │
│  ──────────────────────────                                            │
│  Membandingkan values across categories                                │
│                                                                         │
│  Product A  ████████████████████ 200                                   │
│  Product B  ██████████████ 140                                         │
│  Product C  ████████████████████████ 240                               │
│  Product D  ████████ 80                                                │
│                                                                         │
│  ✓ Bagus untuk: banyak kategori, label panjang                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. COLUMN CHART (Vertical)                                            │
│  ───────────────────────────                                           │
│  Membandingkan values, bisa menunjukkan time progression               │
│                                                                         │
│       ██                                                               │
│       ██     ██                                                        │
│  ██   ██     ██   ██                                                   │
│  ██   ██   ██  ██   ██                                                 │
│  Q1   Q2   Q3   Q4                                                     │
│                                                                         │
│  ✓ Bagus untuk: time series, fewer categories                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. GROUPED BAR CHART                                                  │
│  ─────────────────────                                                 │
│  Membandingkan multiple series                                         │
│                                                                         │
│         Q1        Q2        Q3                                         │
│        ██ ░░     ██ ░░     ██ ░░                                       │
│        ██ ░░     ██ ░░     ██ ░░                                       │
│        ██ ░░     ██ ░░     ██ ░░                                       │
│        ██ ░░                                                           │
│      2023  2024                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. STACKED BAR CHART                                                  │
│  ──────────────────────                                                │
│  Menunjukkan part-to-whole relationship                                │
│                                                                         │
│  Q1  ████████████░░░░░░░░░░████                                       │
│  Q2  ██████████░░░░░░░░░░░░░████                                      │
│  Q3  ████████████████░░░░░░░░░██                                      │
│           A          B      C                                          │
│                                                                         │
│  ⚠️ Sulit membandingkan middle segments                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Composition Charts

```
CHART UNTUK KOMPOSISI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PIE CHART                                                          │
│  ─────────────                                                         │
│  Menunjukkan proporsi dari keseluruhan                                 │
│                                                                         │
│         ╭──────╮                                                       │
│       ╱        ╲                                                       │
│      │    A     │   A: 45%                                             │
│      │  ╱─────╲ │   B: 30%                                             │
│      │ │   B   ││   C: 25%                                             │
│       ╲│  C   ╱                                                        │
│         ╰────╯                                                          │
│                                                                         │
│  ✓ Bagus untuk: ≤5 categories, showing majority                       │
│  ✗ Hindari: banyak slices, comparing exact values                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. DONUT CHART                                                        │
│  ───────────────                                                       │
│  Pie chart dengan hole di tengah                                       │
│                                                                         │
│        ╭────────╮                                                      │
│       ╱          ╲                                                     │
│      │   ╭────╮   │                                                    │
│      │   │ 75%│   │   ← Bisa tampilkan total/key metric               │
│      │   ╰────╯   │                                                    │
│       ╲          ╱                                                     │
│        ╰────────╯                                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. TREEMAP                                                            │
│  ───────────                                                           │
│  Hierarchical data dengan area proportional to value                   │
│                                                                         │
│  ┌───────────────────────┬─────────────┐                               │
│  │                       │             │                               │
│  │       Category A      │ Category B  │                               │
│  │         (50%)         │   (25%)     │                               │
│  │                       │             │                               │
│  ├─────────────┬─────────┼─────────────┤                               │
│  │   Cat C     │  Cat D  │  Cat E      │                               │
│  │   (12%)     │  (8%)   │  (5%)       │                               │
│  └─────────────┴─────────┴─────────────┘                               │
│                                                                         │
│  ✓ Bagus untuk: hierarchical data, space-efficient                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. STACKED AREA CHART                                                 │
│  ──────────────────────                                                │
│  Composition over time                                                  │
│                                                                         │
│      ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓                                               │
│     ░░░░░░░░░░░▓▓▓▓▓▓▓▓▓                                              │
│    ████░░░░░░░░░░▓▓▓▓▓▓▓▓                                             │
│   ██████████░░░░░░░░▓▓▓▓▓                                             │
│  ─────────────────────────                                             │
│   Jan  Feb  Mar  Apr  May                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Trend Charts

```
CHART UNTUK TREND

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. LINE CHART                                                         │
│  ───────────────                                                       │
│  Menunjukkan perubahan over time                                       │
│                                                                         │
│  100 │                    ●                                            │
│   80 │         ●─────●───╱                                            │
│   60 │    ●───╱                                                        │
│   40 │   ╱                                                             │
│   20 │  ●                                                              │
│      └─────────────────────                                            │
│        Jan Feb Mar Apr May                                              │
│                                                                         │
│  ✓ Bagus untuk: continuous data, time series                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. MULTI-LINE CHART                                                   │
│  ────────────────────                                                  │
│  Membandingkan trends multiple series                                  │
│                                                                         │
│  100 │          ●═══●═══●  Series A                                   │
│   80 │     ●───●───●      Series B                                    │
│   60 │    ╱   ╲                                                        │
│   40 │   ●     ●                                                       │
│      └─────────────────                                                │
│                                                                         │
│  ⚠️ Maks 5-7 lines agar tidak cluttered                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. AREA CHART                                                         │
│  ───────────────                                                       │
│  Line chart dengan filled area                                         │
│                                                                         │
│  100 │                    ●                                            │
│   80 │         ●─────●───╱█                                           │
│   60 │    ●───╱██████████                                             │
│   40 │   ╱████████████████                                            │
│   20 │  ●█████████████████                                            │
│      └─────────────────────                                            │
│                                                                         │
│  ✓ Bagus untuk: menunjukkan volume/magnitude                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. SPARKLINE                                                          │
│  ────────────                                                          │
│  Minimal line chart, inline dengan text                                │
│                                                                         │
│  Revenue  ▁▂▃▅▆█▇▅▃▂▁▂▄▆█  +12%                                       │
│  Users    ▁▁▂▃▃▄▅▆▇▇██████  +45%                                       │
│  Churn    █▇▆▅▄▃▃▂▂▁▁▁▁▁▁  -8%                                        │
│                                                                         │
│  ✓ Bagus untuk: dashboards, tables, compact display                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.4 Distribution & Relationship Charts

```
CHART UNTUK DISTRIBUSI DAN HUBUNGAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. HISTOGRAM                                                          │
│  ─────────────                                                         │
│  Distribusi data dalam bins                                            │
│                                                                         │
│   Freq│      ██                                                        │
│       │    ████                                                        │
│       │   ██████                                                       │
│       │  ████████                                                      │
│       │ ██████████                                                     │
│       └─────────────                                                   │
│         0-10 10-20 20-30                                               │
│                                                                         │
│  ✓ Bagus untuk: distribusi, frequency                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. BOX PLOT (Box and Whisker)                                         │
│  ──────────────────────────────                                        │
│  Distribusi: median, quartiles, outliers                               │
│                                                                         │
│        ─────────────────────                                           │
│        │                   │                                           │
│   ├────┼───────────────────┼────┤  ●  outlier                         │
│        │                   │                                           │
│        ─────────────────────                                           │
│   min  Q1     median      Q3   max                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. SCATTER PLOT                                                       │
│  ────────────────                                                      │
│  Hubungan antara dua variabel                                          │
│                                                                         │
│   Y │           ●  ●                                                   │
│     │        ● ●  ●                                                    │
│     │      ●  ● ●                                                      │
│     │    ●  ●                                                          │
│     │  ● ●                                                             │
│     └────────────────                                                  │
│                   X                                                     │
│                                                                         │
│  ✓ Bagus untuk: correlation, clustering                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. BUBBLE CHART                                                       │
│  ────────────────                                                      │
│  Scatter plot + size untuk dimensi ketiga                              │
│                                                                         │
│   Y │           ◯                                                      │
│     │        ●     ◎                                                   │
│     │      ○                                                           │
│     │    ◎   ●                                                         │
│     │  ●                                                               │
│     └────────────────                                                  │
│                   X                                                     │
│     Size = Z value                                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  5. HEATMAP                                                            │
│  ───────────                                                           │
│  Matrix dengan color intensity                                         │
│                                                                         │
│       Mon Tue Wed Thu Fri                                              │
│   9am  ░   ░   ▒   ▓   █                                              │
│  12pm  ▒   ▓   █   █   ▓                                              │
│   3pm  ░   ▒   ▓   ▒   ░                                              │
│   6pm  ░   ░   ░   ░   ░                                              │
│                    █ = High traffic                                    │
│                                                                         │
│  ✓ Bagus untuk: patterns in 2D data, correlation matrices            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Prinsip Visualisasi Efektif

### 4.1 Data-Ink Ratio (Edward Tufte)

```
DATA-INK RATIO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Proporsi "tinta" yang digunakan untuk menampilkan data                │
│  vs total tinta pada grafik                                            │
│                                                                         │
│  Data-Ink Ratio = Data-Ink / Total Ink                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SEBELUM (Low data-ink ratio):                                         │
│                                                                         │
│  ╔════════════════════════════════════════════════╗                    │
│  ║  ┌──────────────────────────────────────────┐  ║                    │
│  ║  │ Monthly Revenue ($K)                     │  ║                    │
│  ║  │ 100├──────────────────────────────────┐ │  ║                    │
│  ║  │    │░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│ │  ║                    │
│  ║  │  80├───────██─────────────────────────┤ │  ║                    │
│  ║  │    │░░░░░░░██░░░░░░░░░░░░░░░░██░░░░░░░│ │  ║                    │
│  ║  │  60├───────██─────██─────────██───────┤ │  ║  ← Grid lines      │
│  ║  │    │░░██░░░██░░░░░██░░░░░░░░░██░░░░░░░│ │  ║  ← Background      │
│  ║  │  40├──██───██──██─██──██─────██───────┤ │  ║  ← Border          │
│  ║  │    │  Q1   Q2  Q3  Q4                 │ │  ║                    │
│  ║  │ └──────────────────────────────────────┘ │  ║                    │
│  ║  └──────────────────────────────────────────┘  ║                    │
│  ╚════════════════════════════════════════════════╝                    │
│                                                                         │
│  SESUDAH (High data-ink ratio):                                        │
│                                                                         │
│   Revenue ($K)                                                          │
│   100                                                                   │
│    80   ██                                                             │
│    60   ██        ██           ██                                      │
│    40 ──██────██──██────██─────██──                                   │
│         Q1   Q2   Q3    Q4                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PRINSIP:                                                               │
│  1. Hapus non-data ink (grid yang tidak perlu, borders)               │
│  2. Hapus redundant data ink (3D effects)                             │
│  3. Revise dan edit                                                    │
│                                                                         │
│  "Erase non-data ink, within reason"                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Chartjunk dan Lie Factor

```
MENGHINDARI CHARTJUNK DAN MISLEADING CHARTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHARTJUNK (Elements yang tidak menambah value):                       │
│                                                                         │
│  ✗ 3D effects                                                          │
│    ╱──────╲                                                            │
│   ╱   30%  ╲   ← Distorts perception                                  │
│  ╱─────────╲                                                           │
│                                                                         │
│  ✗ Unnecessary decorations                                             │
│  ✗ Background images                                                   │
│  ✗ Drop shadows                                                        │
│  ✗ Excessive grid lines                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LIE FACTOR (Misleading visualization):                                │
│                                                                         │
│  Lie Factor = Size of effect shown in graphic                          │
│               ────────────────────────────────                         │
│               Size of effect in data                                   │
│                                                                         │
│  CONTOH - Truncated Y-axis:                                            │
│                                                                         │
│  MISLEADING:             HONEST:                                       │
│   100│      ██           100│                                          │
│    98│  ██               50│                                          │
│    96│                     0│  ██  ██                                  │
│       A   B                   A    B                                   │
│                                                                         │
│  Terlihat 50% lebih tinggi    Perbedaan kecil, sesuai data            │
│  padahal hanya 2%!                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON LIES:                                                          │
│                                                                         │
│  1. Truncated axis (tidak mulai dari 0)                               │
│  2. Inconsistent intervals                                             │
│  3. Cherry-picking time ranges                                         │
│  4. Using area/volume when should use length                          │
│  5. Dual axes with different scales                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Dashboard Design

### 5.1 Prinsip Dashboard

```
DASHBOARD DESIGN PRINCIPLES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Dashboard adalah visual display of most important information         │
│  needed to achieve objectives, consolidated on single screen           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPES OF DASHBOARDS:                                                  │
│                                                                         │
│  1. STRATEGIC (Executive)                                              │
│     • High-level KPIs                                                  │
│     • Trends over longer periods                                       │
│     • For: C-level, managers                                          │
│                                                                         │
│  2. OPERATIONAL                                                        │
│     • Real-time data                                                   │
│     • Immediate action needed                                          │
│     • For: Operations team                                             │
│                                                                         │
│  3. ANALYTICAL                                                         │
│     • Exploration and drill-down                                       │
│     • Complex interactions                                             │
│     • For: Analysts, data scientists                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  LAYOUT PATTERNS:                                                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  KPI  │  KPI  │  KPI  │  KPI  │  KPI  │   ← Key metrics        │   │
│  ├───────┴───────┴───────┴───────┴───────┤                         │   │
│  │                                       │                         │   │
│  │        Primary Visualization          │   ← Main insight        │   │
│  │                                       │                         │   │
│  ├───────────────────┬───────────────────┤                         │   │
│  │                   │                   │                         │   │
│  │   Secondary 1     │   Secondary 2     │   ← Supporting details  │   │
│  │                   │                   │                         │   │
│  └───────────────────┴───────────────────┘                         │   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BEST PRACTICES:                                                       │
│                                                                         │
│  ✓ One screen, no scrolling                                           │
│  ✓ Most important info di top-left (F-pattern reading)               │
│  ✓ Group related metrics                                              │
│  ✓ Use consistent color coding                                        │
│  ✓ Provide context (vs target, vs last period)                       │
│  ✓ Include last updated timestamp                                     │
│                                                                         │
│  ✗ Too many charts (cognitive overload)                               │
│  ✗ Unnecessary animations                                             │
│  ✗ Missing legends or labels                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 KPI Cards

```
KPI CARDS DESIGN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR KPI CARD:                                                    │
│                                                                         │
│  ┌─────────────────────────────────────┐                               │
│  │  Total Revenue                      │  ← Metric name                │
│  │                                     │                               │
│  │  $1,234,567                         │  ← Current value (prominent)  │
│  │                                     │                               │
│  │  ↑ 12.5% vs last month             │  ← Comparison (trend)         │
│  │                                     │                               │
│  │  ▁▂▃▅▆▇█▆▅▃                        │  ← Sparkline (optional)       │
│  └─────────────────────────────────────┘                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COLOR CODING:                                                         │
│                                                                         │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐                       │
│  │ Revenue     │ │ Expenses    │ │ Churn Rate  │                       │
│  │ $1.2M       │ │ $800K       │ │ 3.2%        │                       │
│  │ ↑ 15% 🟢    │ │ ↑ 5% 🔴     │ │ ↓ 1.5% 🟢  │                       │
│  └─────────────┘ └─────────────┘ └─────────────┘                       │
│                                                                         │
│  🟢 Green = Positive outcome (context-dependent!)                      │
│  🔴 Red = Negative outcome                                             │
│  🟡 Yellow = Warning / needs attention                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTEXT IS KEY:                                                       │
│                                                                         │
│  Revenue ↑ = Good (green)                                              │
│  Expenses ↑ = Bad (red)                                                │
│  Churn ↓ = Good (green)                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Storytelling with Data

### 6.1 Narrative Structure

```
STORYTELLING WITH DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "Numbers have an important story to tell.                             │
│   They rely on you to give them a clear and convincing voice."         │
│   - Stephen Few                                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRUKTUR NARASI:                                                      │
│                                                                         │
│  1. CONTEXT (Setting)                                                  │
│     "Apa situasi saat ini?"                                            │
│     Background, relevant information                                    │
│                                                                         │
│  2. CONFLICT / TENSION                                                 │
│     "Apa masalah atau peluang?"                                        │
│     Gap antara current state dan desired state                         │
│                                                                         │
│  3. RESOLUTION                                                         │
│     "Apa yang harus dilakukan?"                                        │
│     Recommendation, call to action                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│  CONTEXT:                                                               │
│  "Quarterly revenue has been growing steadily..."                      │
│     ▁▂▃▄▅▆▇                                                            │
│                                                                         │
│  CONFLICT:                                                              │
│  "But customer acquisition cost is rising faster..."                   │
│     ▁▂▄▆█████                                                          │
│                                                                         │
│  RESOLUTION:                                                            │
│  "We need to focus on retention vs acquisition."                       │
│  "Investing in customer success could reduce CAC by 30%"               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TECHNIQUES:                                                            │
│                                                                         │
│  • Start with the "So what?"                                           │
│  • Use annotation to highlight key points                              │
│  • Remove distractions                                                 │
│  • Use color strategically to draw attention                          │
│  • Guide the eye with visual cues                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Annotations

```
MENGGUNAKAN ANNOTATIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TANPA ANNOTATION:                                                     │
│                                                                         │
│  100│                    ●                                             │
│   80│         ●─────●───╱                                             │
│   60│    ●───╱                                                         │
│   40│   ╱                                                              │
│   20│  ●                                                               │
│      └─────────────────────                                            │
│        Jan Feb Mar Apr May                                              │
│                                                                         │
│  "Apa yang penting di sini?"                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DENGAN ANNOTATION:                                                    │
│                                                                         │
│  100│                    ●  ← New pricing launched                     │
│   80│         ●─────●───╱     +25% revenue                            │
│   60│    ●───╱                                                         │
│   40│   ╱ ← Marketing                                                 │
│   20│  ●    campaign                                                   │
│      └─────────────────────                                            │
│        Jan Feb Mar Apr May                                              │
│                                                                         │
│  Langsung jelas apa yang terjadi!                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TIPE ANNOTATIONS:                                                     │
│                                                                         │
│  • Callouts: Menyoroti data point spesifik                            │
│  • Reference lines: Targets, averages, benchmarks                      │
│  • Zones: Highlight time periods atau ranges                          │
│  • Titles & subtitles: Clear, action-oriented                         │
│                                                                         │
│  TIPS:                                                                  │
│  ✓ Write headlines, not labels                                        │
│    "Revenue grew 40%" not "Monthly Revenue"                            │
│                                                                         │
│  ✓ Be specific                                                         │
│    "Sales dropped after competitor launch" not "Sales down"            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Tools dan Teknologi

```
TOOLS UNTUK VISUALISASI DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SPREADSHEET / BASIC:                                                  │
│  • Microsoft Excel                                                     │
│  • Google Sheets                                                       │
│  ✓ Easy to use, widely available                                      │
│  ✗ Limited customization                                              │
│                                                                         │
│  BI TOOLS:                                                              │
│  • Tableau                                                             │
│  • Power BI (Microsoft)                                                │
│  • Looker (Google)                                                     │
│  • Metabase (open source)                                             │
│  ✓ Interactive, no-code, enterprise features                         │
│  ✗ Cost, learning curve                                               │
│                                                                         │
│  PROGRAMMING LIBRARIES:                                                │
│  • D3.js (JavaScript) - Maximum flexibility                           │
│  • Chart.js (JavaScript) - Simple charts                              │
│  • Plotly (Python/JS) - Interactive                                   │
│  • Matplotlib/Seaborn (Python) - Statistical                         │
│  • ggplot2 (R) - Grammar of graphics                                  │
│  ✓ Full control, reproducible                                        │
│  ✗ Requires coding skills                                             │
│                                                                         │
│  INFOGRAPHIC / DESIGN:                                                 │
│  • Canva                                                               │
│  • Infogram                                                            │
│  • Piktochart                                                          │
│  ✓ Beautiful output, easy to use                                      │
│  ✗ Less data-driven, manual updates                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Latihan

### Latihan 1: Chart Selection
Untuk data berikut, tentukan chart type yang paling tepat:
1. Penjualan bulanan selama 2 tahun
2. Market share 5 kompetitor
3. Korelasi antara advertising spend dan revenue
4. Distribusi usia pelanggan

### Latihan 2: Redesign
Temukan contoh "bad chart" (chartjunk, misleading) dan redesign dengan prinsip yang benar.

### Latihan 3: Dashboard
Desain dashboard sederhana untuk toko e-commerce dengan 5 KPI utama.

---

## 9. Ringkasan

```
RINGKASAN VISUALISASI DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TUJUAN                                                                 │
│  • Exploratory: Menemukan insight                                      │
│  • Explanatory: Mengkomunikasikan temuan                               │
│                                                                         │
│  VISUAL ENCODING                                                       │
│  • Position > Length > Angle > Area (accuracy)                        │
│  • Pre-attentive: color, size, shape                                  │
│                                                                         │
│  CHART TYPES                                                           │
│  • Comparison: Bar, Column                                             │
│  • Composition: Pie, Treemap, Stacked                                 │
│  • Trend: Line, Area, Sparkline                                       │
│  • Distribution: Histogram, Box plot                                  │
│  • Relationship: Scatter, Bubble, Heatmap                             │
│                                                                         │
│  PRINSIP                                                               │
│  • High data-ink ratio                                                 │
│  • Avoid chartjunk dan lie factor                                     │
│  • Start axis at 0 (usually)                                          │
│  • Use annotations                                                     │
│                                                                         │
│  DASHBOARD                                                              │
│  • One screen, no scrolling                                            │
│  • Most important = top-left                                           │
│  • Context: vs target, vs previous                                    │
│                                                                         │
│  STORYTELLING                                                          │
│  • Context → Conflict → Resolution                                     │
│  • Headlines, not labels                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Tufte, E. "The Visual Display of Quantitative Information"
2. Few, S. "Show Me the Numbers"
3. Knaflic, C.N. "Storytelling with Data"
4. Cairo, A. "The Truthful Art"
5. Ware, C. "Information Visualization: Perception for Design"
