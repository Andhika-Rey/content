# Grafis Digital
**Persona:** Ir. Made Sudarma, S.Sn., M.Ds.
**Mata Kuliah:** Animasi dan Multimedia
**Code:** 00007
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Fundamental
**Keywords:** grafis, raster, vektor, pixel, resolusi, RGB, CMYK, compression, format

---

## 1. Pendahuluan

```
GRAFIS DIGITAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Grafis Digital = Representasi visual yang dibuat atau         │   │
│  │  dimanipulasi menggunakan komputer                              │   │
│  │                                                                  │   │
│  │  • Gambar statis (berbeda dengan video/animasi)                │   │
│  │  • Disimpan dalam format file digital                          │   │
│  │  • Dapat diedit dan dimanipulasi                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DUA JENIS UTAMA:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │        RASTER (Bitmap)              VEKTOR                     │   │
│  │        ───────────────              ──────                     │   │
│  │        Berbasis pixel               Berbasis matematika        │   │
│  │        ┌──┬──┬──┬──┐               ┌────────────┐              │   │
│  │        │░░│▓▓│▓▓│░░│               │   /\       │              │   │
│  │        ├──┼──┼──┼──┤               │  /  \      │              │   │
│  │        │▓▓│██│██│▓▓│               │ /    \     │              │   │
│  │        └──┴──┴──┴──┘               └────────────┘              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Grafis Raster (Bitmap)

```
RASTER / BITMAP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Gambar terdiri dari PIXEL (Picture Element)                 │   │
│  │  • Grid persegi panjang berisi titik-titik warna               │   │
│  │  • Setiap pixel memiliki posisi dan nilai warna                │   │
│  │                                                                  │   │
│  │  Contoh grid 8×6 pixel:                                        │   │
│  │  ┌──┬──┬──┬──┬──┬──┬──┬──┐                                    │   │
│  │  │░░│░░│░░│░░│░░│░░│░░│░░│                                    │   │
│  │  ├──┼──┼──┼──┼──┼──┼──┼──┤                                    │   │
│  │  │░░│░░│▓▓│▓▓│▓▓│▓▓│░░│░░│                                    │   │
│  │  ├──┼──┼──┼──┼──┼──┼──┼──┤                                    │   │
│  │  │░░│▓▓│██│██│██│██│▓▓│░░│                                    │   │
│  │  ├──┼──┼──┼──┼──┼──┼──┼──┤                                    │   │
│  │  │░░│▓▓│██│██│██│██│▓▓│░░│                                    │   │
│  │  ├──┼──┼──┼──┼──┼──┼──┼──┤                                    │   │
│  │  │░░│░░│▓▓│▓▓│▓▓│▓▓│░░│░░│                                    │   │
│  │  ├──┼──┼──┼──┼──┼──┼──┼──┤                                    │   │
│  │  │░░│░░│░░│░░│░░│░░│░░│░░│                                    │   │
│  │  └──┴──┴──┴──┴──┴──┴──┴──┘                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  • Resolution dependent (tergantung resolusi)                         │
│  • Blur jika di-zoom/enlarge                                          │
│  • File size besar                                                    │
│  • Cocok untuk: foto, gambar kompleks dengan gradasi                 │
│                                                                         │
│  SOFTWARE:                                                              │
│  • Adobe Photoshop                                                    │
│  • GIMP (free)                                                        │
│  • Affinity Photo                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Grafis Vektor

```
VEKTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Gambar dibuat dari PATHS (jalur matematika)                 │   │
│  │  • Menggunakan points, lines, curves, shapes                   │   │
│  │  • Deskripsi matematika: koordinat, kurva Bezier               │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  Lingkaran bukan kumpulan pixel,                               │   │
│  │  tapi rumus: (x-a)² + (y-b)² = r²                              │   │
│  │                                                                  │   │
│  │  Point A (10,20) ─── Line ───► Point B (50,80)                │   │
│  │         │                           │                          │   │
│  │         └── Curve (Bezier) ─────────┘                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KARAKTERISTIK:                                                         │
│  • Resolution independent (tidak blur saat zoom)                      │
│  • Scalable tanpa kehilangan kualitas                                 │
│  • File size kecil                                                    │
│  • Cocok untuk: logo, ikon, ilustrasi, typography                    │
│                                                                         │
│  SOFTWARE:                                                              │
│  • Adobe Illustrator                                                  │
│  • Inkscape (free)                                                    │
│  • Affinity Designer                                                  │
│  • Figma (web-based)                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Perbandingan Raster vs Vektor

```
RASTER vs VEKTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek         │   RASTER           │   VEKTOR                │    │
│  │  ──────────────┼────────────────────┼─────────────────────────│    │
│  │  Basis         │   Pixel            │   Matematika (path)     │    │
│  │  Scalability   │   Blur jika zoom   │   Tetap tajam           │    │
│  │  File Size     │   Besar            │   Kecil                 │    │
│  │  Editing       │   Pixel-level      │   Object-level          │    │
│  │  Detail        │   Sangat detail    │   Terbatas              │    │
│  │  Gradasi       │   Smooth           │   Perlu teknik khusus   │    │
│  │  Best For      │   Foto, artwork    │   Logo, ilustrasi       │    │
│  │  Format        │   JPG, PNG, GIF    │   SVG, AI, EPS          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ZOOM COMPARISON:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  RASTER (100%):    RASTER (400%):    VEKTOR (100% & 400%):    │   │
│  │  ┌────────┐        ┌────────────┐    ┌────────┐  ┌────────┐   │   │
│  │  │   O    │        │ ░▓▓▓▓▓░    │    │   O    │  │   O    │   │   │
│  │  │  /|\   │        │ ▓██████▓   │    │  /|\   │  │  /|\   │   │   │
│  │  │  / \   │        │ pixelated  │    │  / \   │  │  / \   │   │   │
│  │  └────────┘        └────────────┘    └────────┘  └────────┘   │   │
│  │                                       (tetap tajam)           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Resolusi dan Dimensi

```
RESOLUSI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PIXEL DIMENSION:                                                       │
│  • Ukuran gambar dalam pixel (width × height)                         │
│  • Contoh: 1920 × 1080 pixels                                         │
│                                                                         │
│  RESOLUTION (DPI/PPI):                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DPI = Dots Per Inch (untuk print)                             │   │
│  │  PPI = Pixels Per Inch (untuk screen)                          │   │
│  │                                                                  │   │
│  │  Semakin tinggi = semakin detail                               │   │
│  │                                                                  │   │
│  │  72 PPI:          300 DPI:                                      │   │
│  │  ┌──┬──┬──┬──┐    ┌┬┬┬┬┬┬┬┬┬┬┬┬┐                              │   │
│  │  ├──┼──┼──┼──┤    ├┼┼┼┼┼┼┼┼┼┼┼┼┤                              │   │
│  │  ├──┼──┼──┼──┤    (lebih rapat)                                │   │
│  │  └──┴──┴──┴──┘                                                  │   │
│  │  (kasar)                                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STANDAR RESOLUSI:                                                      │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Penggunaan          │   Resolusi                             │    │
│  │  ────────────────────┼────────────────────────────────────────│    │
│  │  Web/Screen          │   72-96 PPI                            │    │
│  │  Standard Print      │   150-200 DPI                          │    │
│  │  High Quality Print  │   300 DPI                              │    │
│  │  Large Format Print  │   150 DPI (dilihat dari jauh)          │    │
│  │  Professional Print  │   300-600 DPI                          │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Color Mode

```
COLOR MODE / COLOR SPACE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RGB (Red, Green, Blue):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • ADDITIVE color mixing                                       │   │
│  │  • Untuk SCREEN (monitor, TV, mobile)                          │   │
│  │  • Range: 0-255 per channel                                    │   │
│  │  • Total: 16.7 juta warna (256³)                               │   │
│  │                                                                  │   │
│  │        R + G + B = White                                        │   │
│  │        0 + 0 + 0 = Black                                        │   │
│  │                                                                  │   │
│  │  Contoh: RGB(255, 0, 0) = Merah murni                          │   │
│  │          RGB(0, 128, 255) = Biru muda                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CMYK (Cyan, Magenta, Yellow, Key/Black):                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • SUBTRACTIVE color mixing                                    │   │
│  │  • Untuk PRINT                                                  │   │
│  │  • Tinta menyerap cahaya                                       │   │
│  │                                                                  │   │
│  │        C + M + Y = Black (teoritis)                            │   │
│  │        K ditambahkan untuk black yang lebih pekat              │   │
│  │                                                                  │   │
│  │  ⚠️ Warna RGB tertentu tidak bisa dicetak persis di CMYK       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COLOR MODE LAINNYA:                                                    │
│  • Grayscale: Hitam-putih (256 shades)                                │
│  • Indexed: Palette terbatas (256 warna) - GIF                        │
│  • Lab: Device-independent, untuk color correction                    │
│  • HSB/HSL: Hue, Saturation, Brightness/Lightness                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Bit Depth

```
BIT DEPTH / COLOR DEPTH

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Jumlah bit yang digunakan untuk menyimpan warna per pixel          │
│  • Semakin tinggi = semakin banyak warna                              │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Bit Depth  │  Jumlah Warna        │  Penggunaan              │    │
│  │  ──────────┼─────────────────────┼─────────────────────────  │    │
│  │  1-bit     │  2 (B/W)            │  Line art, fax            │    │
│  │  8-bit     │  256                │  GIF, indexed             │    │
│  │  16-bit    │  65,536            │  High color               │    │
│  │  24-bit    │  16.7 million       │  True color (RGB)        │    │
│  │  32-bit    │  16.7M + alpha      │  RGBA (transparency)      │    │
│  │  48-bit    │  281 trillion       │  Professional photo       │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  24-BIT RGB:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┬──────────┬──────────┐                            │   │
│  │  │  8 bit   │  8 bit   │  8 bit   │  = 24 bit per pixel       │   │
│  │  │   RED    │  GREEN   │   BLUE   │                            │   │
│  │  │  0-255   │  0-255   │  0-255   │                            │   │
│  │  └──────────┴──────────┴──────────┘                            │   │
│  │                                                                  │   │
│  │  Total: 256 × 256 × 256 = 16,777,216 warna                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Format File Gambar

```
FORMAT FILE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RASTER FORMATS:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  JPEG (.jpg, .jpeg):                                           │   │
│  │  • Lossy compression                                           │   │
│  │  • Cocok untuk foto                                            │   │
│  │  • TIDAK support transparency                                  │   │
│  │  • Ukuran kecil                                                │   │
│  │                                                                  │   │
│  │  PNG (.png):                                                    │   │
│  │  • Lossless compression                                        │   │
│  │  • Support TRANSPARENCY (alpha channel)                        │   │
│  │  • Cocok untuk grafis, screenshot                             │   │
│  │  • Ukuran lebih besar dari JPEG                               │   │
│  │                                                                  │   │
│  │  GIF (.gif):                                                    │   │
│  │  • 256 warna maksimum                                          │   │
│  │  • Support animasi sederhana                                   │   │
│  │  • Support transparency (1-bit)                                │   │
│  │  • Cocok untuk ikon, animasi simple                           │   │
│  │                                                                  │   │
│  │  WebP (.webp):                                                  │   │
│  │  • Modern format by Google                                     │   │
│  │  • Lossy & lossless                                            │   │
│  │  • Support transparency & animation                           │   │
│  │  • Ukuran lebih kecil dari JPEG/PNG                           │   │
│  │                                                                  │   │
│  │  TIFF (.tif, .tiff):                                           │   │
│  │  • Lossless, high quality                                      │   │
│  │  • Untuk printing dan archiving                               │   │
│  │  • File size besar                                             │   │
│  │                                                                  │   │
│  │  BMP (.bmp):                                                    │   │
│  │  • Uncompressed                                                │   │
│  │  • File size sangat besar                                      │   │
│  │  • Jarang digunakan                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VECTOR FORMATS:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  SVG  : Scalable Vector Graphics (web standard)               │   │
│  │  AI   : Adobe Illustrator native                              │   │
│  │  EPS  : Encapsulated PostScript                               │   │
│  │  PDF  : Can contain vector graphics                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Image Compression

```
KOMPRESI GAMBAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LOSSY COMPRESSION:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Mengurangi ukuran dengan menghilangkan data                 │   │
│  │  • Data yang hilang TIDAK bisa dikembalikan                    │   │
│  │  • Semakin tinggi kompresi = semakin banyak artifak           │   │
│  │                                                                  │   │
│  │  Original (5MB) → JPEG Quality 80% (500KB) → Quality 20% (50KB)│   │
│  │  [Sharp]          [Slight loss]              [Artifacts]       │   │
│  │                                                                  │   │
│  │  Format: JPEG, WebP (lossy mode)                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LOSSLESS COMPRESSION:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Mengurangi ukuran TANPA kehilangan data                     │   │
│  │  • Data bisa dikembalikan sempurna                             │   │
│  │  • Kompresi tidak se-efektif lossy                             │   │
│  │                                                                  │   │
│  │  Original (5MB) → PNG (3MB)                                     │   │
│  │  [Sharp]          [Identical quality]                          │   │
│  │                                                                  │   │
│  │  Format: PNG, GIF, TIFF, WebP (lossless mode)                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KAPAN MENGGUNAKAN APA?                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Konten              │  Format yang Tepat                     │    │
│  │  ────────────────────┼────────────────────────────────────────│    │
│  │  Foto                │  JPEG, WebP (lossy)                    │    │
│  │  Logo/Ikon           │  PNG, SVG                              │    │
│  │  Screenshot          │  PNG                                   │    │
│  │  Grafis + transparan │  PNG, WebP                             │    │
│  │  Animasi sederhana   │  GIF, WebP, APNG                       │    │
│  │  Print quality       │  TIFF, PNG                             │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RASTER vs VEKTOR:                                                      │
│  • Raster: pixel-based, untuk foto, blur saat zoom                    │
│  • Vektor: math-based, untuk logo, scalable                           │
│                                                                         │
│  RESOLUSI:                                                              │
│  • Web: 72-96 PPI                                                     │
│  • Print: 300 DPI                                                     │
│                                                                         │
│  COLOR MODE:                                                            │
│  • RGB: Screen (additive)                                             │
│  • CMYK: Print (subtractive)                                          │
│                                                                         │
│  FORMAT:                                                                │
│  • JPEG: Foto, lossy, no transparency                                 │
│  • PNG: Grafis, lossless, transparency                                │
│  • SVG: Vektor, scalable, web                                         │
│  • WebP: Modern, efficient, both modes                                │
│                                                                         │
│  COMPRESSION:                                                           │
│  • Lossy: Ukuran kecil, kualitas berkurang                           │
│  • Lossless: Kualitas sama, ukuran lebih besar                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan perbedaan grafis raster dan vektor!

2. Kapan menggunakan RGB dan kapan CMYK?

3. Bandingkan format JPEG dan PNG!

4. Jelaskan perbedaan kompresi lossy dan lossless!

5. Gambar logo akan dicetak di berbagai ukuran.
   Format apa yang paling tepat? Jelaskan!
```

---

## 12. Referensi

1. Adobe Creative Cloud Documentation
2. W3C SVG Specification

---

## 13. Topik Selanjutnya

**Audio Digital**
- Konsep audio digital
- Sampling dan quantization
- Format audio
- Audio editing
