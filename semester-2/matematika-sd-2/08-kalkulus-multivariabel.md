# Kalkulus Multivariabel
**Persona:** Dr. Ednawati Rainarli, S.Si., M.Si.
**Mata Kuliah:** Matematika Sains Data 2
**Kode:** 01157
**SKS:** 3
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** turunan parsial, gradien, jacobian, hessian, chain rule, optimisasi

---

## 1. Pendahuluan

```
KALKULUS MULTIVARIABEL UNTUK DATA SCIENCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA PENTING?                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Machine Learning = OPTIMISASI                                  │   │
│  │                                                                  │   │
│  │  Loss Function: L(w₁, w₂, ..., wₙ)                             │   │
│  │                                                                  │   │
│  │  Tujuan: Cari w⃗ yang meminimalkan L                            │   │
│  │                                                                  │   │
│  │  Metode: Gradient Descent                                       │   │
│  │  → Butuh: Turunan parsial (Gradien)                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ALUR:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Fungsi 1 variabel    →    Fungsi banyak variabel              │   │
│  │  f(x)                       f(x₁, x₂, ..., xₙ)                 │   │
│  │                                                                  │   │
│  │  Turunan df/dx        →    Turunan parsial ∂f/∂xᵢ              │   │
│  │                             Gradien ∇f                          │   │
│  │                                                                  │   │
│  │  f'(x) = 0            →    ∇f = 0⃗ (titik kritis)               │   │
│  │                                                                  │   │
│  │  f''(x)               →    Hessian H                            │   │
│  │  (konkaf/konveks)          (definit positif/negatif)           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Fungsi Banyak Variabel

```
FUNGSI BANYAK VARIABEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NOTASI:                                                                │
│  f: ℝⁿ → ℝ                                                             │
│  f(x⃗) = f(x₁, x₂, ..., xₙ)                                             │
│                                                                         │
│  CONTOH:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. f(x, y) = x² + y²                                          │   │
│  │     Paraboloid (mangkok)                                        │   │
│  │                                                                  │   │
│  │  2. f(x, y) = xy                                                │   │
│  │     Saddle surface (pelana)                                     │   │
│  │                                                                  │   │
│  │  3. f(x, y, z) = x² + 2y² + 3z²                                │   │
│  │     Ellipsoid dalam 3D                                          │   │
│  │                                                                  │   │
│  │  4. Loss function:                                              │   │
│  │     L(w, b) = Σᵢ (yᵢ - (wxᵢ + b))²                             │   │
│  │     Mean Squared Error untuk regresi linear                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI (2 variabel):                                              │
│                                                                         │
│           z = f(x,y)                                                    │
│               │                                                         │
│               │    ___                                                  │
│               │   /   \     ← surface                                  │
│               │  /     \                                               │
│               │─────────────── y                                       │
│              /                                                          │
│             /                                                           │
│            x                                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Turunan Parsial

```
TURUNAN PARSIAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Turunan terhadap SATU variabel, variabel lain dianggap KONSTAN        │
│                                                                         │
│  NOTASI:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ∂f     ∂                                                       │   │
│  │  ── = ── f(x₁, x₂, ...)    atau    fₓᵢ  atau  ∂ᵢf              │   │
│  │  ∂xᵢ   ∂xᵢ                                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH 1:                                                              │
│  f(x, y) = x²y + 3xy² - 2y                                             │
│                                                                         │
│  ∂f                                                                     │
│  ── = 2xy + 3y²        (y dianggap konstan)                            │
│  ∂x                                                                     │
│                                                                         │
│  ∂f                                                                     │
│  ── = x² + 6xy - 2     (x dianggap konstan)                            │
│  ∂y                                                                     │
│                                                                         │
│  CONTOH 2:                                                              │
│  f(x, y) = eˣ sin(y)                                                   │
│                                                                         │
│  ∂f                                                                     │
│  ── = eˣ sin(y)                                                        │
│  ∂x                                                                     │
│                                                                         │
│  ∂f                                                                     │
│  ── = eˣ cos(y)                                                        │
│  ∂y                                                                     │
│                                                                         │
│  INTERPRETASI GEOMETRI:                                                 │
│  ∂f/∂x = slope bidang singgung searah sumbu x                          │
│  ∂f/∂y = slope bidang singgung searah sumbu y                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Gradien

```
GRADIEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Gradien adalah VEKTOR dari semua turunan parsial                      │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              ┌ ∂f/∂x₁ ┐                                         │   │
│  │              │ ∂f/∂x₂ │                                         │   │
│  │  ∇f(x⃗) =    │   ⋮    │    ∈ ℝⁿ                                 │   │
│  │              │ ∂f/∂xₙ │                                         │   │
│  │              └        ┘                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  f(x, y) = x² + y²                                                     │
│                                                                         │
│  ∂f/∂x = 2x                                                            │
│  ∂f/∂y = 2y                                                            │
│                                                                         │
│  ∇f(x, y) = [2x, 2y]ᵀ                                                  │
│                                                                         │
│  Di titik (1, 2): ∇f(1, 2) = [2, 4]ᵀ                                   │
│                                                                         │
│  SIFAT PENTING GRADIEN:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ∇f MENUNJUK ke arah KENAIKAN TERCEPAT                      │   │
│  │                                                                  │   │
│  │  2. -∇f MENUNJUK ke arah PENURUNAN TERCEPAT                    │   │
│  │     (digunakan di gradient descent)                             │   │
│  │                                                                  │   │
│  │  3. ‖∇f‖ = laju perubahan maksimum                             │   │
│  │                                                                  │   │
│  │  4. ∇f ⊥ level contour (garis ketinggian)                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│       y                                                                 │
│       │    ╲   ╲   ╲                                                  │
│       │     ╲   ╲●→∇f                                                 │
│       │      ╲   ╲                                                    │
│       │       ╲   ╲   level contours                                  │
│       └──────────────── x                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Chain Rule (Aturan Rantai)

```
CHAIN RULE MULTIVARIABEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KASUS 1: f(g(t))                                                       │
│  ─────────────────────────────────────────────────────────────────     │
│  f: ℝⁿ → ℝ, g: ℝ → ℝⁿ                                                  │
│  x⃗ = g(t) = [x₁(t), x₂(t), ..., xₙ(t)]                                 │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  d         ∂f dx₁   ∂f dx₂         ∂f dxₙ                       │   │
│  │  ── f(g(t)) = ─── ─── + ─── ─── + ... + ─── ───                │   │
│  │  dt        ∂x₁ dt   ∂x₂ dt         ∂xₙ dt                       │   │
│  │                                                                  │   │
│  │           = ∇f · g'(t)                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KASUS 2: Komposisi f(g(x⃗))                                            │
│  ─────────────────────────────────────────────────────────────────     │
│  f: ℝᵐ → ℝ, g: ℝⁿ → ℝᵐ                                                 │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ∂(f∘g)      ∂f  ∂g₁     ∂f  ∂g₂           ∂f  ∂gₘ             │   │
│  │  ────── = ─── ─── + ─── ─── + ... + ─── ───                    │   │
│  │   ∂xⱼ     ∂g₁ ∂xⱼ   ∂g₂ ∂xⱼ         ∂gₘ ∂xⱼ                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  f(u, v) = u² + v², u = x + y, v = xy                                  │
│                                                                         │
│  ∂f/∂x = ∂f/∂u · ∂u/∂x + ∂f/∂v · ∂v/∂x                                │
│        = 2u · 1 + 2v · y                                               │
│        = 2(x+y) + 2xy·y                                                │
│        = 2x + 2y + 2xy²                                                │
│                                                                         │
│  APLIKASI DI DEEP LEARNING:                                             │
│  Backpropagation = chain rule yang diterapkan berulang                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Jacobian

```
MATRIKS JACOBIAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Untuk fungsi vektor f⃗: ℝⁿ → ℝᵐ                                        │
│  f⃗(x⃗) = [f₁(x⃗), f₂(x⃗), ..., fₘ(x⃗)]ᵀ                                   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │          ┌ ∂f₁/∂x₁  ∂f₁/∂x₂  ...  ∂f₁/∂xₙ ┐                    │   │
│  │          │ ∂f₂/∂x₁  ∂f₂/∂x₂  ...  ∂f₂/∂xₙ │                    │   │
│  │  J(x⃗) = │    ⋮        ⋮      ⋱      ⋮     │   ∈ ℝᵐˣⁿ          │   │
│  │          │ ∂fₘ/∂x₁  ∂fₘ/∂x₂  ...  ∂fₘ/∂xₙ │                    │   │
│  │          └                                 ┘                    │   │
│  │                                                                  │   │
│  │  Baris i = gradien dari fᵢ (transposed)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH:                                                                │
│  f⃗(x, y) = [x²y, xy³]ᵀ                                                 │
│                                                                         │
│  J = ┌──────────────────────┐                                          │
│      │ ∂(x²y)/∂x  ∂(x²y)/∂y │   ┌────────────┐                         │
│      │ ∂(xy³)/∂x  ∂(xy³)/∂y │ = │ 2xy    x²  │                         │
│      └──────────────────────┘   │  y³   3xy² │                         │
│                                 └────────────┘                         │
│                                                                         │
│  INTERPRETASI:                                                          │
│  • Jacobian = "total derivative" untuk fungsi vektor                  │
│  • |det(J)| = faktor skala perubahan volume/area                       │
│                                                                         │
│  APLIKASI:                                                              │
│  • Change of variables (integral)                                      │
│  • Neural network layer: input → output mapping                        │
│  • Normalizing flows                                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Hessian

```
MATRIKS HESSIAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Matriks turunan parsial KEDUA untuk f: ℝⁿ → ℝ                         │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │          ┌ ∂²f/∂x₁²    ∂²f/∂x₁∂x₂  ...  ∂²f/∂x₁∂xₙ ┐           │   │
│  │          │ ∂²f/∂x₂∂x₁  ∂²f/∂x₂²    ...  ∂²f/∂x₂∂xₙ │           │   │
│  │  H(x⃗) = │      ⋮          ⋮        ⋱       ⋮       │ ∈ ℝⁿˣⁿ   │   │
│  │          │ ∂²f/∂xₙ∂x₁  ∂²f/∂xₙ∂x₂  ...  ∂²f/∂xₙ²   │           │   │
│  │          └                                          ┘           │   │
│  │                                                                  │   │
│  │  Hᵢⱼ = ∂²f / ∂xᵢ∂xⱼ                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SIFAT:                                                                 │
│  • H SIMETRIS (jika f kontinu): ∂²f/∂xᵢ∂xⱼ = ∂²f/∂xⱼ∂xᵢ               │
│                                                                         │
│  CONTOH:                                                                │
│  f(x, y) = x³ + xy² - 2y                                               │
│                                                                         │
│  ∂f/∂x = 3x² + y²     ∂f/∂y = 2xy - 2                                  │
│                                                                         │
│  ∂²f/∂x² = 6x         ∂²f/∂x∂y = 2y                                    │
│  ∂²f/∂y∂x = 2y        ∂²f/∂y² = 2x                                     │
│                                                                         │
│  H = ┌───────────┐                                                     │
│      │ 6x    2y  │                                                     │
│      │ 2y    2x  │                                                     │
│      └───────────┘                                                     │
│                                                                         │
│  APLIKASI DI OPTIMISASI:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Untuk titik kritis (∇f = 0):                                   │   │
│  │                                                                  │   │
│  │  • H definit POSITIF (semua λ > 0) → MINIMUM lokal             │   │
│  │  • H definit NEGATIF (semua λ < 0) → MAKSIMUM lokal            │   │
│  │  • H indefinit (λ campuran)        → SADDLE point              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Aplikasi: Gradient Descent

```
GRADIENT DESCENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TUJUAN:                                                                │
│  Mencari x⃗ yang MEMINIMALKAN f(x⃗)                                      │
│                                                                         │
│  ALGORITMA:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Inisialisasi x⃗⁽⁰⁾ (random atau heuristik)                   │   │
│  │                                                                  │   │
│  │  2. Iterasi sampai konvergen:                                   │   │
│  │                                                                  │   │
│  │     x⃗⁽ᵗ⁺¹⁾ = x⃗⁽ᵗ⁾ - α ∇f(x⃗⁽ᵗ⁾)                                 │   │
│  │                                                                  │   │
│  │     α = learning rate                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│     │                                                                   │
│     │    ╭──╮                                                          │
│   f │   ╱    ╲     x⁽⁰⁾                                                │
│     │  ╱      ╱ ← ───●                                                 │
│     │ ╱      │      │ -α∇f                                            │
│     │╱       │      ↓                                                  │
│     │        ●←─────●                                                  │
│     │       min   x⁽¹⁾                                                │
│     └─────────────────── x                                             │
│                                                                         │
│  CONTOH:                                                                │
│  f(x, y) = x² + y²                                                     │
│  ∇f = [2x, 2y]ᵀ                                                        │
│                                                                         │
│  Dengan α = 0.1, mulai dari (10, 10):                                  │
│  ┌────────────┬────────────────┬─────────────────────┐                 │
│  │ Iterasi    │ (x, y)         │ f(x, y)             │                 │
│  ├────────────┼────────────────┼─────────────────────┤                 │
│  │ 0          │ (10, 10)       │ 200                 │                 │
│  │ 1          │ (8, 8)         │ 128                 │                 │
│  │ 2          │ (6.4, 6.4)     │ 81.92               │                 │
│  │ ...        │ ...            │ ...                 │                 │
│  │ ∞          │ (0, 0)         │ 0 (minimum)         │                 │
│  └────────────┴────────────────┴─────────────────────┘                 │
│                                                                         │
│  VARIASI:                                                               │
│  • Stochastic GD (SGD): gunakan subset data                           │
│  • Mini-batch GD: gunakan batch kecil                                  │
│  • Momentum: tambahkan "inersia"                                       │
│  • Adam: adaptive learning rate                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. TURUNAN PARSIAL                                                     │
│     • ∂f/∂xᵢ = turunan dengan variabel lain konstan                   │
│                                                                         │
│  2. GRADIEN                                                             │
│     • ∇f = [∂f/∂x₁, ..., ∂f/∂xₙ]ᵀ                                      │
│     • Arah kenaikan tercepat                                           │
│     • Tegak lurus level contour                                        │
│                                                                         │
│  3. CHAIN RULE                                                          │
│     • df/dt = ∇f · dx⃗/dt                                               │
│     • Basis backpropagation                                             │
│                                                                         │
│  4. JACOBIAN                                                            │
│     • Matriks turunan untuk fungsi vektor                              │
│     • Jᵢⱼ = ∂fᵢ/∂xⱼ                                                    │
│                                                                         │
│  5. HESSIAN                                                             │
│     • Matriks turunan kedua                                             │
│     • Hᵢⱼ = ∂²f/∂xᵢ∂xⱼ                                                 │
│     • Menentukan jenis titik kritis                                    │
│                                                                         │
│  6. GRADIENT DESCENT                                                    │
│     • x⃗⁽ᵗ⁺¹⁾ = x⃗⁽ᵗ⁾ - α∇f                                             │
│     • Metode optimisasi paling fundamental di ML                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Hitung turunan parsial ∂f/∂x dan ∂f/∂y:
   a. f(x, y) = x³y² - 4xy + 2y
   b. f(x, y) = ln(x² + y²)
   c. f(x, y) = e^(xy) cos(x)

2. Hitung gradien dan evaluasi di titik yang diberikan:
   a. f(x, y) = x² - xy + y², titik (1, 2)
   b. f(x, y, z) = xyz, titik (1, 2, 3)

3. Hitung Jacobian:
   f⃗(x, y) = [x² + y, xy - y²]ᵀ

4. Hitung Hessian dan tentukan jenis titik kritis:
   f(x, y) = x² + y² - 2x - 4y + 5
   di titik kritis (1, 2)

5. Lakukan 3 iterasi gradient descent untuk:
   f(x, y) = (x - 1)² + (y - 2)²
   Mulai dari (5, 5) dengan α = 0.2

6. Gunakan chain rule untuk menghitung ∂f/∂t:
   f(x, y) = x²y, x = t², y = sin(t)
```

---

## 11. Referensi

1. Stewart, J. (2020). *Multivariable Calculus*. Cengage.
2. Boyd, S. & Vandenberghe, L. (2004). *Convex Optimization*. Cambridge.
3. Goodfellow, I. et al. (2016). *Deep Learning*. MIT Press.

---

## 12. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Optimisasi**
- Convex optimization
- Constrained optimization
- Lagrange multipliers
- Aplikasi di machine learning
