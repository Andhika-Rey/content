# Pengantar Animasi 3D
**Persona:** Ir. Made Sudarma, S.Sn., M.Ds.
**Mata Kuliah:** Animasi dan Multimedia
**Code:** 00007
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-19
**Level:** Intermediate
**Keywords:** 3D, modeling, texturing, rigging, rendering, animation, CGI, mesh, polygon

---

## 1. Pendahuluan

```
ANIMASI 3D

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Animasi 3D = Animasi yang dibuat dalam ruang tiga dimensi     │   │
│  │               (memiliki lebar, tinggi, dan KEDALAMAN)           │   │
│  │                                                                  │   │
│  │  Objek dibuat sebagai model digital 3D yang bisa dilihat      │   │
│  │  dari berbagai sudut pandang                                   │   │
│  │                                                                  │   │
│  │       ┌─────────┐                                               │   │
│  │      /│        /│                                               │   │
│  │     / │       / │   ← Objek memiliki volume                    │   │
│  │    /  │      /  │     dan depth                                │   │
│  │   ┌───┼─────┐   │                                               │   │
│  │   │   └─────┼───┘                                               │   │
│  │   │  /      │  /                                                │   │
│  │   │ /       │ /                                                 │   │
│  │   └─────────┘                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PENGGUNAAN:                                                            │
│  • Film CGI (Pixar, DreamWorks, Disney)                               │
│  • Video Games                                                        │
│  • Arsitektur dan Visualisasi Produk                                  │
│  • Medical dan Scientific Visualization                               │
│  • Virtual Reality (VR) / Augmented Reality (AR)                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep Dasar 3D

```
KONSEP DASAR 3D

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KOORDINAT 3D:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │            Y (Up)                                               │   │
│  │            │                                                    │   │
│  │            │                                                    │   │
│  │            │                                                    │   │
│  │            └─────────── X (Right)                              │   │
│  │           /                                                     │   │
│  │          /                                                      │   │
│  │         /                                                       │   │
│  │        Z (Forward/Depth)                                        │   │
│  │                                                                  │   │
│  │  Setiap titik memiliki posisi (X, Y, Z)                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MESH (Jaring):                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Mesh = Kumpulan titik, garis, dan bidang yang membentuk      │   │
│  │         permukaan objek 3D                                      │   │
│  │                                                                  │   │
│  │  Komponen:                                                      │   │
│  │  • VERTEX (titik): Posisi dalam ruang 3D                       │   │
│  │  • EDGE (garis): Menghubungkan dua vertex                      │   │
│  │  • FACE/POLYGON (bidang): Area yang dibatasi edges            │   │
│  │                                                                  │   │
│  │      Vertex ●───────────● Vertex                               │   │
│  │             │\    FACE  │                                      │   │
│  │             │ \    1    │                                      │   │
│  │        EDGE │  \        │ EDGE                                 │   │
│  │             │   \       │                                      │   │
│  │             │    \      │                                      │   │
│  │             │ FACE\     │                                      │   │
│  │             │   2  \    │                                      │   │
│  │      Vertex ●───────────● Vertex                               │   │
│  │                   EDGE                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Pipeline Produksi 3D

```
3D PRODUCTION PIPELINE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                                                                 │    │
│  │  1. MODELING                                                    │    │
│  │     ↓                                                           │    │
│  │  2. UV MAPPING                                                  │    │
│  │     ↓                                                           │    │
│  │  3. TEXTURING / SHADING                                         │    │
│  │     ↓                                                           │    │
│  │  4. RIGGING (untuk karakter)                                    │    │
│  │     ↓                                                           │    │
│  │  5. ANIMATION                                                   │    │
│  │     ↓                                                           │    │
│  │  6. LIGHTING                                                    │    │
│  │     ↓                                                           │    │
│  │  7. RENDERING                                                   │    │
│  │     ↓                                                           │    │
│  │  8. COMPOSITING / POST-PRODUCTION                               │    │
│  │                                                                 │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Modeling

```
3D MODELING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Proses membuat bentuk/geometri objek 3D                               │
│                                                                         │
│  TEKNIK MODELING:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BOX MODELING:                                               │   │
│  │     • Mulai dari primitive (cube, sphere, cylinder)            │   │
│  │     • Extrude, subdivide, manipulasi vertex                    │   │
│  │     • Paling umum digunakan                                    │   │
│  │                                                                  │   │
│  │     □ → ⬡ → bentuk kompleks                                    │   │
│  │                                                                  │   │
│  │  2. SCULPTING:                                                  │   │
│  │     • Seperti memahat tanah liat digital                       │   │
│  │     • High detail, organic shapes                              │   │
│  │     • Untuk karakter, creatures                                │   │
│  │                                                                  │   │
│  │  3. PROCEDURAL:                                                 │   │
│  │     • Dibuat dengan algoritma/node                             │   │
│  │     • Terrain, fractal patterns                                │   │
│  │                                                                  │   │
│  │  4. NURBS / CURVES:                                             │   │
│  │     • Berdasarkan kurva matematis                              │   │
│  │     • Smooth surfaces, industrial design                       │   │
│  │                                                                  │   │
│  │  5. PHOTOGRAMMETRY / 3D SCAN:                                   │   │
│  │     • Capture objek nyata                                      │   │
│  │     • Menggunakan foto atau scanner                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TOPOLOGY:                                                              │
│  • Cara polygon tersusun di permukaan                                 │
│  • QUADS (4 sisi) preferred untuk deformasi                          │
│  • Hindari TRIANGLES dan NGONS pada area animasi                     │
│  • Edge loops mengikuti aliran otot                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. UV Mapping dan Texturing

```
UV MAPPING & TEXTURING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  UV MAPPING:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • "Membuka" permukaan 3D menjadi flat 2D                      │   │
│  │  • U = horizontal, V = vertical (bukan X,Y karena sudah dipakai)│   │
│  │  • Seperti "pola baju" untuk objek 3D                          │   │
│  │                                                                  │   │
│  │  ┌─────────┐    UV Unwrap    ┌───────────────┐                 │   │
│  │  │   3D    │     ────────►   │      UV       │                 │   │
│  │  │  Cube   │                 │     Layout    │                 │   │
│  │  └─────────┘                 │   ┌─┬─┬─┬─┐   │                 │   │
│  │                              │   ├─┼─┼─┼─┤   │                 │   │
│  │                              │   └─┴─┴─┴─┘   │                 │   │
│  │                              └───────────────┘                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEXTURE MAPS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • DIFFUSE/ALBEDO: Warna dasar objek                           │   │
│  │  • NORMAL MAP: Detail permukaan tanpa menambah polygon         │   │
│  │  • ROUGHNESS: Seberapa kasar/halus permukaan                   │   │
│  │  • METALLIC: Seberapa metalik                                  │   │
│  │  • AMBIENT OCCLUSION: Bayangan di celah-celah                  │   │
│  │  • HEIGHT/DISPLACEMENT: Ketinggian permukaan                   │   │
│  │  • EMISSION: Bagian yang bercahaya                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PBR (Physically Based Rendering):                                      │
│  • Material yang bereaksi realistis terhadap cahaya                   │
│  • Standar modern untuk game dan film                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Rigging

```
RIGGING (SKELETAL ANIMATION)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Membuat "kerangka" (skeleton) untuk menggerakkan model 3D            │
│                                                                         │
│  KOMPONEN RIG:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BONES/JOINTS:                                               │   │
│  │     • "Tulang" yang menggerakkan mesh                          │   │
│  │     • Memiliki hierarchy (parent-child)                        │   │
│  │                                                                  │   │
│  │           ●──Head                                               │   │
│  │           │                                                     │   │
│  │       ●───┴───●  ← Arms                                        │   │
│  │           │                                                     │   │
│  │           ●──Spine                                              │   │
│  │           │                                                     │   │
│  │       ●───┴───●  ← Legs                                        │   │
│  │       │       │                                                 │   │
│  │       ●       ●  ← Feet                                        │   │
│  │                                                                  │   │
│  │  2. SKINNING/WEIGHT PAINTING:                                   │   │
│  │     • Menentukan vertex mana yang mengikuti bone mana          │   │
│  │     • Weight: 0.0 (tidak ikut) - 1.0 (100% ikut)               │   │
│  │                                                                  │   │
│  │  3. CONTROLS:                                                   │   │
│  │     • UI untuk animator (tidak render)                         │   │
│  │     • Sliders untuk ekspresi wajah                             │   │
│  │     • FK (Forward Kinematics) vs IK (Inverse Kinematics)      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FK vs IK:                                                              │
│  • FK: Gerakkan dari root ke tip (bahu → siku → tangan)              │
│  • IK: Posisikan endpoint, sistem hitung rotasi (tangan langsung)    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Animasi 3D

```
PROSES ANIMASI 3D

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TEKNIK ANIMASI:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. KEYFRAME ANIMATION:                                         │   │
│  │     • Set pose di frame tertentu                               │   │
│  │     • Software interpolasi otomatis                            │   │
│  │     • Sama dengan tweening di 2D                               │   │
│  │                                                                  │   │
│  │  2. MOTION CAPTURE (MoCap):                                     │   │
│  │     • Rekam gerakan aktor nyata                                │   │
│  │     • Transfer ke karakter 3D                                  │   │
│  │     • Digunakan di film dan game AAA                          │   │
│  │                                                                  │   │
│  │  3. PROCEDURAL ANIMATION:                                       │   │
│  │     • Gerakan dihasilkan algoritma                             │   │
│  │     • Physics simulation                                        │   │
│  │     • Crowd simulation                                          │   │
│  │                                                                  │   │
│  │  4. PHYSICS SIMULATION:                                         │   │
│  │     • Rigid body (benda keras)                                 │   │
│  │     • Soft body (benda lunak)                                  │   │
│  │     • Cloth (kain)                                             │   │
│  │     • Fluid (cairan)                                           │   │
│  │     • Hair/Fur                                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  12 PRINCIPLES TETAP BERLAKU!                                           │
│  Prinsip animasi sama, hanya medium berbeda                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Lighting dan Rendering

```
LIGHTING & RENDERING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  JENIS LIGHT:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. POINT LIGHT: Cahaya dari satu titik (lampu bohlam)         │   │
│  │        ● → → →                                                  │   │
│  │        ↓ ↘ ↓                                                   │   │
│  │                                                                  │   │
│  │  2. DIRECTIONAL: Cahaya paralel (matahari)                     │   │
│  │     ↓ ↓ ↓ ↓ ↓ ↓                                                │   │
│  │                                                                  │   │
│  │  3. SPOT LIGHT: Kerucut cahaya (spotlight)                     │   │
│  │         ●                                                       │   │
│  │        ╱ ╲                                                      │   │
│  │       ╱   ╲                                                     │   │
│  │                                                                  │   │
│  │  4. AREA LIGHT: Bidang yang memancarkan cahaya                 │   │
│  │     ▓▓▓▓▓▓▓                                                     │   │
│  │     ↓↓↓↓↓↓↓                                                     │   │
│  │                                                                  │   │
│  │  5. HDRI/Environment: 360° image untuk lighting                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RENDER ENGINES:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  REALTIME (untuk game/interactive):                            │   │
│  │  • Eevee (Blender)                                             │   │
│  │  • Unity, Unreal Engine                                        │   │
│  │                                                                  │   │
│  │  OFFLINE (untuk film/high quality):                            │   │
│  │  • Cycles (Blender)                                            │   │
│  │  • Arnold (Maya)                                               │   │
│  │  • V-Ray, RenderMan                                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Software Animasi 3D

```
SOFTWARE 3D

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INDUSTRY STANDARD:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • MAYA (Autodesk): Film & VFX industry standard               │   │
│  │  • 3DS MAX (Autodesk): Visualization, games                    │   │
│  │  • CINEMA 4D (Maxon): Motion graphics, broadcast               │   │
│  │  • HOUDINI (SideFX): VFX, procedural, simulations             │   │
│  │  • ZBRUSH (Pixologic): Digital sculpting                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FREE / AFFORDABLE:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • BLENDER: FREE, open-source, full-featured                  │   │
│  │    - Modeling, sculpting, animation, VFX, video editing       │   │
│  │    - Sangat recommended untuk belajar                          │   │
│  │                                                                  │   │
│  │  • SketchUp: Simple modeling, arsitektur                       │   │
│  │  • Daz Studio: Figure posing (free)                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GAME ENGINES:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Unity 3D: Mobile games, AR/VR                               │   │
│  │  • Unreal Engine: AAA games, real-time rendering              │   │
│  │  • Godot: Open-source game engine                              │   │
│  │                                                                  │   │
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
│  KONSEP DASAR:                                                          │
│  • Mesh: Vertex → Edge → Face/Polygon                                 │
│  • Koordinat: X (right), Y (up), Z (forward)                          │
│                                                                         │
│  PIPELINE:                                                              │
│  Modeling → UV → Texturing → Rigging → Animation → Lighting → Render  │
│                                                                         │
│  TEKNIK MODELING:                                                       │
│  • Box modeling, Sculpting, Procedural                                │
│                                                                         │
│  RIGGING:                                                               │
│  • Bones/Joints, Skinning, FK/IK                                      │
│                                                                         │
│  ANIMASI:                                                               │
│  • Keyframe, Motion Capture, Physics Simulation                       │
│                                                                         │
│  SOFTWARE:                                                              │
│  • Industry: Maya, 3DS Max, Houdini                                   │
│  • Free: Blender (highly recommended)                                 │
│  • Game: Unity, Unreal Engine                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Jelaskan komponen mesh: vertex, edge, dan face!

2. Apa itu UV mapping dan mengapa diperlukan?

3. Jelaskan perbedaan FK dan IK dalam rigging!

4. Bandingkan realtime vs offline rendering!

5. Download Blender dan buat model sederhana (kubus → meja)!
```

---

## 12. Referensi

1. Blender Documentation (blender.org)
2. 3D Primer for Game Developers - Pluralsight

---

## 13. Topik Selanjutnya

**Multimedia Interaktif**
- User interaction design
- Navigation dan menu
- Multimedia authoring
- Interactive elements
