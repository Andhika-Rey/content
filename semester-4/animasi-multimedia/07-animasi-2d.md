# Animasi 2D
**Persona:** Ir. Made Sudarma, S.Sn., M.Ds.
**Mata Kuliah:** Animasi dan Multimedia
**Code:** 00007
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** animasi 2D, frame-by-frame, tweening, keyframe, in-between, motion graphics

---

## 1. Pendahuluan

```
ANIMASI 2D

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Animasi 2D = Animasi yang dibuat dalam ruang dua dimensi      │   │
│  │               (hanya memiliki tinggi dan lebar, tanpa depth)    │   │
│  │                                                                  │   │
│  │  Objek digambar/dimanipulasi pada bidang datar (flat)          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SEJARAH:                                                               │
│  • 1906: "Humorous Phases of Funny Faces" - animasi pertama          │
│  • 1928: Mickey Mouse (Steamboat Willie)                              │
│  • 1937: Snow White - feature film animasi pertama                   │
│  • 1990s: Digital replacement untuk traditional                       │
│  • 2000s+: Digital 2D animation berkembang pesat                      │
│                                                                         │
│  PENGGUNAAN:                                                            │
│  • Film animasi dan kartun                                            │
│  • Motion graphics                                                    │
│  • Explainer videos                                                   │
│  • UI/UX animation                                                    │
│  • Social media content                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Jenis Animasi 2D

```
JENIS-JENIS ANIMASI 2D

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. TRADITIONAL (CEL ANIMATION)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Digambar tangan frame-by-frame                               │   │
│  │  • Setiap frame adalah gambar baru                             │   │
│  │  • Sangat time-consuming                                        │   │
│  │  • Contoh: Film Disney klasik, Studio Ghibli                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. DIGITAL FRAME-BY-FRAME                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Digambar digital frame-by-frame                              │   │
│  │  • Sama dengan traditional, tapi di tablet/komputer            │   │
│  │  • Lebih mudah undo/edit                                        │   │
│  │  • Contoh: Animasi indie, web series                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. CUT-OUT / PUPPET ANIMATION                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Karakter dibagi jadi parts terpisah                         │   │
│  │  • Parts digerakkan (rotate, translate)                        │   │
│  │  • Lebih cepat dari frame-by-frame                             │   │
│  │  • Contoh: South Park, banyak web animation                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. MOTION GRAPHICS                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Animasi shapes, text, dan graphic elements                  │   │
│  │  • Fokus pada movement dan transition                          │   │
│  │  • Sering digunakan untuk UI, explainers, titles              │   │
│  │  • Contoh: Logo reveal, infographics, UI animation            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Frame-by-Frame Animation

```
FRAME-BY-FRAME ANIMATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Setiap frame digambar secara individual                            │
│  • Memberikan kontrol PENUH atas gerakan                              │
│  • Hasil paling organic dan expressive                                │
│                                                                         │
│  WORKFLOW:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ROUGH ANIMATION (Sketsa kasar)                              │   │
│  │     [Sketch 1] → [Sketch 2] → [Sketch 3] → ...                 │   │
│  │                                                                  │   │
│  │  2. CLEAN-UP (Rapikan garis)                                    │   │
│  │     [Clean 1] → [Clean 2] → [Clean 3] → ...                    │   │
│  │                                                                  │   │
│  │  3. COLORING (Pewarnaan)                                        │   │
│  │     [Color 1] → [Color 2] → [Color 3] → ...                    │   │
│  │                                                                  │   │
│  │  4. COMPOSITING (Gabungkan dengan background)                   │   │
│  │     [Final 1] → [Final 2] → [Final 3] → ...                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TIMING:                                                                │
│  • 24 fps: 24 gambar per detik (film standard)                        │
│  • "On ones": 24 gambar baru per detik (butuh 1440 gambar/menit)     │
│  • "On twos": 12 gambar baru per detik (lebih common)                │
│  • "On threes": 8 gambar baru per detik (anime style)                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Keyframe dan In-Between

```
KEYFRAME DAN IN-BETWEEN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KEYFRAME (Key Pose):                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Frame PENTING yang menentukan pose utama                    │   │
│  │  • Dibuat oleh Lead/Key Animator                               │   │
│  │  • Menentukan arah, timing, dan feel animasi                   │   │
│  │                                                                  │   │
│  │  Jenis keyframe:                                                │   │
│  │  • EXTREME: Pose paling jauh dari gerakan                      │   │
│  │  • BREAKDOWN: Pose antara dua extreme                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IN-BETWEEN (Tweening manual):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Frame ANTARA keyframes                                       │   │
│  │  • Dibuat oleh In-betweener (assistant animator)               │   │
│  │  • Mengisi transisi antar keyframe                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ILUSTRASI:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Frame:    1     2     3     4     5     6     7     8     9   │   │
│  │            ↓     ↓     ↓     ↓     ↓     ↓     ↓     ↓     ↓   │   │
│  │           [K1]  [IB]  [IB]  [BD]  [IB]  [IB]  [K2]  [IB]  [K3] │   │
│  │                                                                  │   │
│  │  K  = Keyframe (Extreme)                                        │   │
│  │  BD = Breakdown                                                 │   │
│  │  IB = In-between                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Tweening (Interpolation)

```
TWEENING - AUTOMATIC IN-BETWEENING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Komputer otomatis membuat frame antara (in-between)                │
│  • Animator hanya define keyframes                                    │
│  • Software menghitung transisi                                       │
│                                                                         │
│  JENIS TWEEN:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. POSITION TWEEN (Motion Tween)                               │   │
│  │     ●────────────────────────●                                  │   │
│  │     A                        B                                  │   │
│  │     Objek bergerak dari A ke B                                 │   │
│  │                                                                  │   │
│  │  2. SCALE TWEEN                                                 │   │
│  │     [●]  →  [●●●]  →  [●●●●●]                                  │   │
│  │     Objek membesar/mengecil                                    │   │
│  │                                                                  │   │
│  │  3. ROTATION TWEEN                                              │   │
│  │     | → / → ─ → \ → |                                         │   │
│  │     Objek berputar                                             │   │
│  │                                                                  │   │
│  │  4. OPACITY TWEEN (Fade)                                        │   │
│  │     ████ → ▓▓▓▓ → ░░░░ → ....                                  │   │
│  │     Objek fade in/out                                          │   │
│  │                                                                  │   │
│  │  5. SHAPE TWEEN (Morphing)                                      │   │
│  │     □ → ◇ → ○                                                  │   │
│  │     Bentuk berubah ke bentuk lain                              │   │
│  │                                                                  │   │
│  │  6. COLOR TWEEN                                                 │   │
│  │     [RED] → [ORANGE] → [YELLOW]                                │   │
│  │     Gradual color change                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Easing Curves

```
EASING CURVES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Mengontrol KECEPATAN tween                                         │
│  • Membuat gerakan terasa NATURAL (tidak linear)                      │
│  • Implementasi dari prinsip Slow In/Slow Out                        │
│                                                                         │
│  JENIS EASING:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  LINEAR (No easing):                                            │   │
│  │  ┌────────────────────────┐  Kecepatan konstan                 │   │
│  │  │            /           │  (robotic)                         │   │
│  │  │          /             │                                     │   │
│  │  │        /               │                                     │   │
│  │  │      /                 │                                     │   │
│  │  │    /                   │                                     │   │
│  │  │  /                     │                                     │   │
│  │  └────────────────────────┘                                    │   │
│  │                                                                  │   │
│  │  EASE OUT:                                                      │   │
│  │  ┌────────────────────────┐  Cepat di awal,                    │   │
│  │  │              ────────  │  lambat di akhir                   │   │
│  │  │          ───           │                                     │   │
│  │  │       ──               │                                     │   │
│  │  │    ─                   │                                     │   │
│  │  │  ─                     │                                     │   │
│  │  └────────────────────────┘                                    │   │
│  │                                                                  │   │
│  │  EASE IN:                                                       │   │
│  │  ┌────────────────────────┐  Lambat di awal,                   │   │
│  │  │                    /   │  cepat di akhir                    │   │
│  │  │                  /     │                                     │   │
│  │  │                /       │                                     │   │
│  │  │              ─         │                                     │   │
│  │  │  ──────────            │                                     │   │
│  │  └────────────────────────┘                                    │   │
│  │                                                                  │   │
│  │  EASE IN-OUT:                                                   │   │
│  │  ┌────────────────────────┐  Lambat-cepat-lambat               │   │
│  │  │             ──────     │  (paling natural)                  │   │
│  │  │          ──            │                                     │   │
│  │  │        ─               │                                     │   │
│  │  │      ──                │                                     │   │
│  │  │  ─────                 │                                     │   │
│  │  └────────────────────────┘                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BEZIER CURVES:                                                         │
│  • Custom easing dengan kontrol penuh                                 │
│  • Menggunakan handle points untuk shape kurva                       │
│  • cubic-bezier(x1, y1, x2, y2) dalam CSS/After Effects              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Rigging dan Cut-Out

```
RIGGING / CUT-OUT ANIMATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  • Karakter dibagi menjadi PARTS terpisah                             │
│  • Parts dihubungkan dengan BONES/JOINTS                              │
│  • Animator menggerakkan bones, bukan menggambar ulang                │
│                                                                         │
│  STRUKTUR RIG:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           ┌─────┐  ← Head                                       │   │
│  │           │  ○  │                                               │   │
│  │           └──┬──┘                                               │   │
│  │              │  ← Neck bone                                     │   │
│  │         ┌────┴────┐  ← Body/Torso                               │   │
│  │        ╱│         │╲                                            │   │
│  │   Arm ╱ │         │ ╲ Arm                                       │   │
│  │      ╱  │         │  ╲                                          │   │
│  │     ●   └────┬────┘   ●  ← Hands                                │   │
│  │              │                                                   │   │
│  │         ╱────┴────╲                                             │   │
│  │        ╱           ╲  ← Legs                                    │   │
│  │       ●             ●  ← Feet                                   │   │
│  │                                                                  │   │
│  │   Setiap ● adalah JOINT                                         │   │
│  │   Garis adalah BONES                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEUNTUNGAN:                                                            │
│  • LEBIH CEPAT dari frame-by-frame                                    │
│  • Konsisten (model tidak berubah)                                    │
│  • Mudah direvisi                                                     │
│                                                                         │
│  KEKURANGAN:                                                            │
│  • Gerakan bisa terasa "stiff"                                        │
│  • Kurang organic dibanding frame-by-frame                           │
│  • Perlu planning yang baik saat membuat rig                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Software Animasi 2D

```
SOFTWARE ANIMASI 2D

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FRAME-BY-FRAME:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Toon Boom Harmony: Industry standard, fullfeature            │   │
│  │  • TVPaint: Traditional-feel, professional                      │   │
│  │  • Clip Studio Paint: Affordable, manga/anime focus            │   │
│  │  • Procreate (iPad): Good for rough animation                  │   │
│  │  • Krita (Free): Open-source, good animation tools             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CUT-OUT / RIGGING:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Toon Boom Harmony: Best-in-class rigging                    │   │
│  │  • Moho (Anime Studio): Excellent bone system                  │   │
│  │  • Spine: 2D skeletal for games                                │   │
│  │  • Dragonbones (Free): Game-focused rigging                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MOTION GRAPHICS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Adobe After Effects: Industry standard                      │   │
│  │  • Apple Motion: Mac alternative                               │   │
│  │  • DaVinci Resolve Fusion: Free, powerful                      │   │
│  │  • Cavalry: Modern, procedural                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FREE OPTIONS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • OpenToonz: Professional-grade, free                         │   │
│  │  • Synfig: Vector animation, open-source                      │   │
│  │  • Pencil2D: Simple frame-by-frame                             │   │
│  │  • Krita: Painting + animation                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Workflow Animasi 2D

```
PRODUCTION PIPELINE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PRE-PRODUCTION:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Script/Story                                                  │   │
│  │  • Storyboard                                                    │   │
│  │  • Character Design                                              │   │
│  │  • Background Design                                             │   │
│  │  • Animatic (storyboard + timing + audio)                       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│            ↓                                                            │
│  2. PRODUCTION:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Layout                                                        │   │
│  │  • Key Animation (Keyframes)                                     │   │
│  │  • In-between (atau tweening)                                   │   │
│  │  • Clean-up                                                      │   │
│  │  • Coloring                                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│            ↓                                                            │
│  3. POST-PRODUCTION:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Compositing                                                   │   │
│  │  • Effects (VFX)                                                 │   │
│  │  • Sound Design                                                  │   │
│  │  • Music                                                         │   │
│  │  • Final Render/Export                                           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS ANIMASI 2D:                                                      │
│  • Frame-by-frame: Setiap frame digambar                              │
│  • Cut-out/Puppet: Parts digerakkan                                   │
│  • Motion Graphics: Shapes dan text                                   │
│                                                                         │
│  KONSEP PENTING:                                                        │
│  • Keyframe: Pose utama yang penting                                  │
│  • In-between: Frame antara keyframes                                 │
│  • Tweening: Komputer buat in-between otomatis                        │
│                                                                         │
│  EASING:                                                                │
│  • Linear: Robotic                                                    │
│  • Ease In: Lambat di awal                                            │
│  • Ease Out: Lambat di akhir                                          │
│  • Ease In-Out: Paling natural                                        │
│                                                                         │
│  SOFTWARE:                                                              │
│  • Frame-by-frame: Toon Boom, TVPaint, Krita                         │
│  • Rigging: Spine, Moho                                               │
│  • Motion Graphics: After Effects                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan perbedaan frame-by-frame dan tweening animation!

2. Apa itu keyframe dan in-between?

3. Bandingkan 4 jenis easing curves!

4. Apa keuntungan dan kerugian cut-out/rigging animation?

5. Buat animasi bouncing ball sederhana menggunakan tweening!
```

---

## 12. Referensi

1. Williams, Richard - The Animator's Survival Kit
2. Toon Boom Documentation

---

## 13. Topik Selanjutnya

**Pengantar Animasi 3D**
- Modeling basics
- Texturing
- Rigging 3D
- Rendering
