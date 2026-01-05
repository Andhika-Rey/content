# Vektor dan Operasi Vektor
**Persona:** Dr. Ednawati Rainarli, S.Si., M.Si.
**Mata Kuliah:** Matematika Sains Data 2
**Kode:** 01157
**SKS:** 3
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Fundamental
**Keywords:** vektor, proyeksi, cross product, sudut vektor, cosine similarity

---

## 1. Pendahuluan

```
VEKTOR DALAM DATA SCIENCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  REPRESENTASI DATA SEBAGAI VEKTOR:                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Satu sampel data = Satu vektor                                 │   │
│  │                                                                  │   │
│  │  Contoh: Data mahasiswa                                          │   │
│  │  ┌──────────────────────────────────────────────────────────┐   │   │
│  │  │  IPK = 3.5, Semester = 4, SKS = 80                       │   │   │
│  │  │                                                           │   │   │
│  │  │  → v⃗ = [3.5, 4, 80]                                      │   │   │
│  │  └──────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  │  Contoh: Word embedding                                          │   │
│  │  ┌──────────────────────────────────────────────────────────┐   │   │
│  │  │  "kucing" → [0.2, -0.5, 0.8, 0.1, ...]  (300 dimensi)   │   │   │
│  │  └──────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERASI VEKTOR DI DATA SCIENCE:                                        │
│  • Similarity: mengukur kemiripan data                                 │
│  • Proyeksi: reduksi dimensi (PCA)                                     │
│  • Transformasi: normalisasi, standarisasi                             │
│  • Gradien: optimisasi model                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Review Operasi Vektor Dasar

```
OPERASI VEKTOR DASAR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Diberikan: u⃗ = [u₁, u₂, ..., uₙ] dan v⃗ = [v₁, v₂, ..., vₙ]          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  OPERASI           │  RUMUS                │  HASIL             │   │
│  ├─────────────────────────────────────────────────────────────────┤   │
│  │  Penjumlahan       │  u⃗ + v⃗               │  [u₁+v₁, u₂+v₂,...]│   │
│  │  Pengurangan       │  u⃗ - v⃗               │  [u₁-v₁, u₂-v₂,...]│   │
│  │  Perkalian Skalar  │  c × u⃗               │  [cu₁, cu₂, ...]   │   │
│  │  Dot Product       │  u⃗ · v⃗               │  Σ uᵢvᵢ (skalar)   │   │
│  │  Norma L2          │  ‖u⃗‖                 │  √(Σ uᵢ²)          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  u⃗ = [3, 4]    v⃗ = [1, 2]                                             │
│                                                                         │
│  u⃗ + v⃗ = [4, 6]                                                        │
│  u⃗ - v⃗ = [2, 2]                                                        │
│  2u⃗ = [6, 8]                                                           │
│  u⃗ · v⃗ = 3×1 + 4×2 = 11                                               │
│  ‖u⃗‖ = √(9 + 16) = 5                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Sudut Antara Dua Vektor

```
SUDUT ANTARA VEKTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              u⃗ · v⃗                                              │   │
│  │  cos(θ) = ─────────────                                          │   │
│  │            ‖u⃗‖ × ‖v⃗‖                                            │   │
│  │                                                                  │   │
│  │  θ = arccos(cos(θ))                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│       y                                                                  │
│       │     v⃗                                                          │
│       │    /                                                            │
│       │   /                                                             │
│       │  /  θ                                                           │
│       │ / ────── u⃗                                                     │
│       │/________________________ x                                      │
│                                                                         │
│  CONTOH:                                                                │
│  u⃗ = [1, 0]    v⃗ = [1, 1]                                             │
│                                                                         │
│  u⃗ · v⃗ = 1×1 + 0×1 = 1                                                │
│  ‖u⃗‖ = 1                                                               │
│  ‖v⃗‖ = √2                                                              │
│                                                                         │
│  cos(θ) = 1 / (1 × √2) = 1/√2 = 0.707                                  │
│  θ = arccos(0.707) = 45°                                               │
│                                                                         │
│  KASUS KHUSUS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  θ = 0°    → cos(θ) = 1   → vektor searah                      │   │
│  │  θ = 90°   → cos(θ) = 0   → vektor ORTOGONAL (tegak lurus)    │   │
│  │  θ = 180°  → cos(θ) = -1  → vektor berlawanan arah            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Cosine Similarity

```
COSINE SIMILARITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Ukuran kemiripan dua vektor berdasarkan sudut di antaranya            │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                        u⃗ · v⃗                Σ uᵢvᵢ              │   │
│  │  cos_sim(u⃗, v⃗) = ──────────────── = ────────────────────       │   │
│  │                    ‖u⃗‖ × ‖v⃗‖        √(Σuᵢ²) × √(Σvᵢ²)         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RANGE:                                                                 │
│  • -1 ≤ cos_sim ≤ 1                                                    │
│  • cos_sim = 1: vektor identik (arah sama)                             │
│  • cos_sim = 0: vektor ortogonal (tidak mirip)                         │
│  • cos_sim = -1: vektor berlawanan                                     │
│                                                                         │
│  CONTOH - KEMIRIPAN DOKUMEN:                                            │
│  ─────────────────────────────────────────────────────────────────     │
│  Representasi bag-of-words:                                             │
│  Kata: ["data", "science", "machine", "learning"]                      │
│                                                                         │
│  Dokumen A: "data science data" → [2, 1, 0, 0]                         │
│  Dokumen B: "machine learning"  → [0, 0, 1, 1]                         │
│  Dokumen C: "data learning"     → [1, 0, 0, 1]                         │
│                                                                         │
│  cos_sim(A, B) = (0 + 0 + 0 + 0) / (√5 × √2) = 0                       │
│  → A dan B TIDAK mirip (ortogonal)                                     │
│                                                                         │
│  cos_sim(A, C) = (2×1 + 0 + 0 + 0) / (√5 × √2) = 2/√10 ≈ 0.63         │
│  → A dan C CUKUP mirip                                                  │
│                                                                         │
│  KEUNGGULAN:                                                            │
│  • Independen terhadap magnitude (panjang vektor)                      │
│  • Fokus pada "arah" atau pola, bukan skala                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Proyeksi Vektor

### 5.1 Proyeksi Skalar dan Vektor

```
PROYEKSI VEKTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  Proyeksi u⃗ ke v⃗ adalah "bayangan" u⃗ pada arah v⃗                     │
│                                                                         │
│  VISUALISASI:                                                           │
│       │      u⃗                                                         │
│       │     /│                                                          │
│       │    / │                                                          │
│       │   /  │                                                          │
│       │  /   │ (komponen tegak lurus)                                  │
│       │ /    ↓                                                          │
│       └─────────────────────────→ v⃗                                   │
│        ◄─────►                                                          │
│        proj_v⃗(u⃗) (proyeksi u⃗ ke v⃗)                                  │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PROYEKSI SKALAR (panjang):                                     │   │
│  │                  u⃗ · v⃗                                          │   │
│  │  comp_v⃗(u⃗) = ─────────                                          │   │
│  │                  ‖v⃗‖                                             │   │
│  │                                                                  │   │
│  │  PROYEKSI VEKTOR:                                                │   │
│  │                  u⃗ · v⃗                                          │   │
│  │  proj_v⃗(u⃗) = ───────── × v⃗                                      │   │
│  │                  ‖v⃗‖²                                            │   │
│  │                                                                  │   │
│  │              (u⃗ · v⃗)                                            │   │
│  │            = ───────── × v⃗                                       │   │
│  │              (v⃗ · v⃗)                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  u⃗ = [3, 4]    v⃗ = [1, 0]                                             │
│                                                                         │
│  u⃗ · v⃗ = 3                                                            │
│  ‖v⃗‖² = 1                                                              │
│                                                                         │
│  proj_v⃗(u⃗) = (3/1) × [1, 0] = [3, 0]                                  │
│                                                                         │
│  (Proyeksi [3,4] ke sumbu x adalah [3,0])                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Aplikasi Proyeksi

```
APLIKASI PROYEKSI DI DATA SCIENCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PRINCIPAL COMPONENT ANALYSIS (PCA)                                  │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  Data dimuat diproyeksikan ke "principal components"        │    │
│     │  untuk mengurangi dimensi sambil mempertahankan informasi  │    │
│     │                                                              │    │
│     │     Data asli             Setelah proyeksi                  │    │
│     │        ●●●                      ●                            │    │
│     │      ●●●●●                     ●●●                           │    │
│     │        ●●●                    ●●●●●                          │    │
│     │     (2D)          →         ●●●●●●●                          │    │
│     │                              (1D)                            │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. LEAST SQUARES REGRESSION                                            │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  Solusi: proyeksikan vektor y ke ruang kolom matriks X     │    │
│     │  ŷ = proj_X(y) = X(XᵀX)⁻¹Xᵀy                               │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3. ORTHOGONAL DECOMPOSITION                                            │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  u⃗ = proj_v⃗(u⃗) + u⃗_⊥                                       │    │
│     │                                                              │    │
│     │  Vektor = Komponen paralel + Komponen tegak lurus           │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Cross Product (Perkalian Silang)

```
CROSS PRODUCT (KHUSUS ℝ³)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Cross product menghasilkan vektor yang TEGAK LURUS terhadap           │
│  kedua vektor operan                                                    │
│                                                                         │
│  RUMUS:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │         ┌────┐   ┌────┐   ┌───────────────────────┐             │   │
│  │         │ u₁ │   │ v₁ │   │ u₂v₃ - u₃v₂          │             │   │
│  │  u⃗ × v⃗ = │ u₂ │ × │ v₂ │ = │ u₃v₁ - u₁v₃          │             │   │
│  │         │ u₃ │   │ v₃ │   │ u₁v₂ - u₂v₁          │             │   │
│  │         └────┘   └────┘   └───────────────────────┘             │   │
│  │                                                                  │   │
│  │  Menggunakan determinan:                                         │   │
│  │         │ i⃗   j⃗   k⃗  │                                         │   │
│  │  u⃗ × v⃗ = │ u₁  u₂  u₃ │                                         │   │
│  │         │ v₁  v₂  v₃ │                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  u⃗ = [1, 2, 3]    v⃗ = [4, 5, 6]                                       │
│                                                                         │
│  u⃗ × v⃗ = [(2×6 - 3×5), (3×4 - 1×6), (1×5 - 2×4)]                     │
│        = [(12 - 15), (12 - 6), (5 - 8)]                                │
│        = [-3, 6, -3]                                                   │
│                                                                         │
│  SIFAT:                                                                 │
│  • u⃗ × v⃗ ⊥ u⃗ dan u⃗ × v⃗ ⊥ v⃗                                          │
│  • ‖u⃗ × v⃗‖ = ‖u⃗‖ ‖v⃗‖ sin(θ) = luas paralelogram                    │
│  • u⃗ × v⃗ = -(v⃗ × u⃗) (anti-komutatif)                                 │
│  • u⃗ × u⃗ = 0⃗                                                          │
│                                                                         │
│  VISUALISASI:                                                           │
│       z                                                                  │
│       │  u⃗ × v⃗                                                        │
│       │  ↑                                                              │
│       │  │                                                              │
│       │  │    v⃗                                                        │
│       │  │   /                                                          │
│       │  │  /                                                           │
│       │  │ /                                                            │
│       │  │/___________________→ u⃗                                      │
│       │                                                                  │
│       └─────────────────────── y                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Jarak Antar Vektor

```
JARAK ANTAR VEKTOR

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. EUCLIDEAN DISTANCE (L2)                                             │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │                   ____________________                       │    │
│     │  d(u⃗, v⃗) = ‖u⃗ - v⃗‖₂ = ╲╱ Σᵢ (uᵢ - vᵢ)²                    │    │
│     │                                                              │    │
│     │  Contoh: u⃗ = [1, 2], v⃗ = [4, 6]                             │    │
│     │  d = √[(4-1)² + (6-2)²] = √[9 + 16] = √25 = 5               │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  2. MANHATTAN DISTANCE (L1)                                             │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  d(u⃗, v⃗) = ‖u⃗ - v⃗‖₁ = Σᵢ |uᵢ - vᵢ|                         │    │
│     │                                                              │    │
│     │  Contoh: u⃗ = [1, 2], v⃗ = [4, 6]                             │    │
│     │  d = |4-1| + |6-2| = 3 + 4 = 7                              │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  3. COSINE DISTANCE                                                     │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │  d(u⃗, v⃗) = 1 - cos_sim(u⃗, v⃗)                                │    │
│     │                                                              │    │
│     │  Range: 0 ≤ d ≤ 2                                           │    │
│     │  d = 0: identik, d = 1: ortogonal, d = 2: berlawanan        │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  VISUALISASI (2D):                                                      │
│       y                                                                  │
│       │                                                                  │
│     6 ├─────────────────● v⃗                                            │
│       │                /│                                               │
│       │               / │                                               │
│       │  Euclidean  /  │ Manhattan                                     │
│       │           /    │ (jalur lurus)                                 │
│     2 ├─────● u⃗ /      │                                               │
│       │        └───────┘                                               │
│       └─────────────────────── x                                        │
│             1         4                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Vektor Ortogonal dan Ortonormal

```
VEKTOR ORTOGONAL DAN ORTONORMAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ORTOGONAL:                                                             │
│  Dua vektor ortogonal jika dot product = 0                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  u⃗ · v⃗ = 0   →   u⃗ ⊥ v⃗   (tegak lurus)                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Contoh: u⃗ = [1, 0] dan v⃗ = [0, 1]                                    │
│  u⃗ · v⃗ = 1×0 + 0×1 = 0  ✓ ortogonal                                   │
│                                                                         │
│  ORTONORMAL:                                                            │
│  Vektor-vektor yang ORTOGONAL dan masing-masing adalah UNIT VEKTOR    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  u⃗ᵢ · u⃗ⱼ = 0   untuk i ≠ j  (ortogonal)                         │   │
│  │  ‖u⃗ᵢ‖ = 1      untuk semua i  (unit vektor)                     │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BASIS ORTONORMAL STANDAR ℝ³:                                          │
│  e⃗₁ = [1, 0, 0]                                                        │
│  e⃗₂ = [0, 1, 0]                                                        │
│  e⃗₃ = [0, 0, 1]                                                        │
│                                                                         │
│  KEUNTUNGAN BASIS ORTONORMAL:                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Perhitungan proyeksi MUDAH: proj_u⃗(v⃗) = (u⃗ · v⃗)u⃗            │   │
│  │  • Matriks dengan kolom ortonormal: QᵀQ = I                    │   │
│  │  • Transformasi tidak mengubah panjang atau sudut              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROSES GRAM-SCHMIDT:                                                   │
│  Mengubah basis APAPUN menjadi basis ortonormal                        │
│                                                                         │
│  Input: {v⃗₁, v⃗₂}                                                       │
│  Output: {u⃗₁, u⃗₂} ortonormal                                           │
│                                                                         │
│  u⃗₁ = v⃗₁ / ‖v⃗₁‖                                                       │
│  u⃗₂' = v⃗₂ - proj_u⃗₁(v⃗₂)                                              │
│  u⃗₂ = u⃗₂' / ‖u⃗₂'‖                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. SUDUT ANTARA VEKTOR                                                 │
│     • cos(θ) = (u⃗ · v⃗) / (‖u⃗‖ × ‖v⃗‖)                                 │
│     • θ = 90° → ortogonal                                              │
│                                                                         │
│  2. COSINE SIMILARITY                                                   │
│     • Mengukur kemiripan berdasarkan arah, bukan magnitude             │
│     • Range: -1 (berlawanan) sampai 1 (identik)                        │
│     • Aplikasi: kemiripan dokumen, rekomendasi                         │
│                                                                         │
│  3. PROYEKSI                                                            │
│     • proj_v⃗(u⃗) = [(u⃗ · v⃗) / ‖v⃗‖²] × v⃗                              │
│     • Aplikasi: PCA, regression, dekomposisi ortogonal                 │
│                                                                         │
│  4. CROSS PRODUCT (ℝ³)                                                  │
│     • Menghasilkan vektor tegak lurus terhadap kedua operan            │
│     • ‖u⃗ × v⃗‖ = luas paralelogram                                     │
│                                                                         │
│  5. JARAK                                                               │
│     • Euclidean (L2): √Σ(uᵢ - vᵢ)²                                     │
│     • Manhattan (L1): Σ|uᵢ - vᵢ|                                       │
│     • Cosine distance: 1 - cos_sim                                     │
│                                                                         │
│  6. ORTOGONAL & ORTONORMAL                                              │
│     • Ortogonal: u⃗ · v⃗ = 0                                             │
│     • Ortonormal: ortogonal + unit vektor                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Diberikan u⃗ = [2, 1] dan v⃗ = [1, 3]
   a. Hitung sudut antara u⃗ dan v⃗
   b. Hitung cosine similarity
   c. Apakah u⃗ dan v⃗ ortogonal?

2. Hitung proyeksi u⃗ = [4, 3] ke v⃗ = [1, 0]
   a. Proyeksi skalar (panjang)
   b. Proyeksi vektor

3. Diberikan u⃗ = [1, 0, 2] dan v⃗ = [3, 1, 0]
   a. Hitung u⃗ × v⃗
   b. Verifikasi bahwa hasilnya ortogonal terhadap u⃗ dan v⃗

4. Hitung jarak antara p⃗ = [1, 2, 3] dan q⃗ = [4, 0, 5]
   a. Euclidean distance
   b. Manhattan distance

5. Gunakan proses Gram-Schmidt untuk membuat basis ortonormal
   dari {v⃗₁ = [3, 1], v⃗₂ = [2, 2]}

6. Tiga dokumen direpresentasikan:
   A = [1, 2, 0, 1]
   B = [2, 1, 1, 0]
   C = [0, 3, 0, 2]
   
   Hitung cosine similarity untuk semua pasangan.
   Dokumen mana yang paling mirip?
```

---

## 11. Referensi

1. Strang, G. (2016). *Introduction to Linear Algebra*. Wellesley-Cambridge.
2. Boyd, S. & Vandenberghe, L. (2018). *Introduction to Applied Linear Algebra*. Cambridge.
3. Aggarwal, C. C. (2018). *Linear Algebra and Optimization for Machine Learning*. Springer.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Matriks dan Operasi Matriks**
- Operasi matriks lanjutan
- Matriks transpose dan simetris
- Matriks segitiga dan diagonal
- Perkalian matriks-vektor
