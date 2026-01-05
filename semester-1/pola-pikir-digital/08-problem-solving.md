# Problem Solving Strategies
**Persona:** Dr. Andi Wijaya, S.Kom., M.Cs.
**Mata Kuliah:** Pola Pikir Digital
**Kode:** 01151
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** problem solving, strategi pemecahan masalah, heuristics, debugging, analytical thinking

---

## 1. Pendahuluan

```
PROBLEM SOLVING STRATEGIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Problem Solving adalah inti dari Computational Thinking. Materi ini   │
│  membahas berbagai strategi dan teknik sistematis untuk menyelesaikan  │
│  masalah secara efektif.                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "The formulation of a problem is often more essential than its        │
│  solution."                                                            │
│                                              - Albert Einstein         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MENGAPA STRATEGI PENTING?                                             │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memberikan framework berpikir yang terstruktur               │   │
│  │ • Menghindari pendekatan trial-and-error yang tidak efisien    │   │
│  │ • Membantu mengidentifikasi akar masalah                       │   │
│  │ • Meningkatkan kemampuan adaptasi ke berbagai domain           │   │
│  │ • Mempercepat proses penyelesaian masalah                      │   │
│  │ • Membangun kemampuan analisis yang transferable               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Framework Problem Solving

### 2.1 Polya's Four Steps

```
POLYA'S FOUR STEPS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  George Polya (1887-1985) mengembangkan framework klasik untuk         │
│  pemecahan masalah matematika yang berlaku universal.                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│      ┌───────────────────────────────────────────────────────┐         │
│      │                                                        │         │
│      │    ┌──────────────────────────────────────────────┐   │         │
│      │    │  1. UNDERSTAND THE PROBLEM                   │   │         │
│      │    │     (Pahami Masalahnya)                      │   │         │
│      │    │                                               │   │         │
│      │    │  • Apa yang diketahui?                       │   │         │
│      │    │  • Apa yang ditanyakan?                      │   │         │
│      │    │  • Apa saja batasan/constraint?              │   │         │
│      │    │  • Bisakah diilustrasikan dengan diagram?    │   │         │
│      │    └──────────────────────────────────────────────┘   │         │
│      │                         │                              │         │
│      │                         ▼                              │         │
│      │    ┌──────────────────────────────────────────────┐   │         │
│      │    │  2. DEVISE A PLAN                             │   │         │
│      │    │     (Susun Rencana)                          │   │         │
│      │    │                                               │   │         │
│      │    │  • Pernah melihat masalah serupa?            │   │         │
│      │    │  • Strategi apa yang bisa digunakan?         │   │         │
│      │    │  • Bisa di-break down?                       │   │         │
│      │    │  • Apakah ada pola?                          │   │         │
│      │    └──────────────────────────────────────────────┘   │         │
│      │                         │                              │         │
│      │                         ▼                              │         │
│      │    ┌──────────────────────────────────────────────┐   │         │
│      │    │  3. CARRY OUT THE PLAN                       │   │         │
│      │    │     (Jalankan Rencana)                       │   │         │
│      │    │                                               │   │         │
│      │    │  • Eksekusi langkah demi langkah            │   │         │
│      │    │  • Verifikasi setiap langkah                │   │         │
│      │    │  • Jika stuck, kembali ke step 2            │   │         │
│      │    └──────────────────────────────────────────────┘   │         │
│      │                         │                              │         │
│      │                         ▼                              │         │
│      │    ┌──────────────────────────────────────────────┐   │         │
│      │    │  4. LOOK BACK                                 │   │         │
│      │    │     (Evaluasi & Refleksi)                    │   │         │
│      │    │                                               │   │         │
│      │    │  • Apakah hasilnya benar?                    │   │         │
│      │    │  • Bisa diselesaikan dengan cara lain?       │   │         │
│      │    │  • Bisa digeneralisasi?                      │   │         │
│      │    │  • Apa yang dipelajari?                      │   │         │
│      │    └──────────────────────────────────────────────┘   │         │
│      │                                                        │         │
│      └───────────────────────────────────────────────────────┘         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Computational Thinking Framework

```
CT PROBLEM SOLVING FRAMEWORK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                    ┌─────────────────────────────┐                     │
│                    │       MASALAH BESAR         │                     │
│                    └─────────────┬───────────────┘                     │
│                                  │                                      │
│                                  ▼                                      │
│         ┌────────────────────────────────────────────────┐             │
│         │              1. DEKOMPOSISI                    │             │
│         │   Pecah masalah menjadi bagian-bagian kecil    │             │
│         └────────────────────────┬───────────────────────┘             │
│                                  │                                      │
│              ┌───────────────────┼───────────────────┐                 │
│              ▼                   ▼                   ▼                 │
│         ┌────────┐          ┌────────┐          ┌────────┐            │
│         │Sub-    │          │Sub-    │          │Sub-    │            │
│         │problem │          │problem │          │problem │            │
│         │   1    │          │   2    │          │   3    │            │
│         └───┬────┘          └───┬────┘          └───┬────┘            │
│             │                   │                   │                  │
│             └───────────────────┼───────────────────┘                  │
│                                 ▼                                      │
│         ┌────────────────────────────────────────────────┐             │
│         │           2. PATTERN RECOGNITION               │             │
│         │   Identifikasi pola dan kesamaan               │             │
│         └────────────────────────┬───────────────────────┘             │
│                                  │                                      │
│                                  ▼                                      │
│         ┌────────────────────────────────────────────────┐             │
│         │              3. ABSTRAKSI                      │             │
│         │   Fokus pada yang penting, abaikan detail     │             │
│         └────────────────────────┬───────────────────────┘             │
│                                  │                                      │
│                                  ▼                                      │
│         ┌────────────────────────────────────────────────┐             │
│         │           4. DESAIN ALGORITMA                  │             │
│         │   Buat langkah-langkah penyelesaian           │             │
│         └────────────────────────┬───────────────────────┘             │
│                                  │                                      │
│                                  ▼                                      │
│                    ┌─────────────────────────────┐                     │
│                    │          SOLUSI             │                     │
│                    └─────────────────────────────┘                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Heuristics (Teknik Pemecahan Masalah)

### 3.1 Strategi Umum

| Heuristic | Deskripsi | Kapan Digunakan |
|-----------|-----------|-----------------|
| **Trial and Error** | Coba berbagai solusi | Masalah sederhana, opsi terbatas |
| **Divide and Conquer** | Pecah jadi subproblem | Masalah besar dan kompleks |
| **Working Backwards** | Mulai dari goal | Goal jelas, path tidak |
| **Analogy** | Gunakan solusi masalah serupa | Masalah mirip pernah diselesaikan |
| **Simplification** | Sederhanakan dulu | Masalah terlalu kompleks |
| **Brainstorming** | Generate banyak ide | Butuh kreativitas |

### 3.2 Detail Heuristics

```
HEURISTICS DETAIL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DIVIDE AND CONQUER                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Masalah Besar                                                  │   │
│  │       │                                                          │   │
│  │       ▼                                                          │   │
│  │  ┌─────────┬─────────┬─────────┐                                │   │
│  │  │ Sub 1   │ Sub 2   │ Sub 3   │   ← DIVIDE                    │   │
│  │  └────┬────┴────┬────┴────┬────┘                                │   │
│  │       │         │         │                                      │   │
│  │       ▼         ▼         ▼                                      │   │
│  │  ┌─────────┬─────────┬─────────┐                                │   │
│  │  │ Sol 1   │ Sol 2   │ Sol 3   │   ← CONQUER                   │   │
│  │  └────┬────┴────┬────┴────┬────┘                                │   │
│  │       │         │         │                                      │   │
│  │       └─────────┼─────────┘                                      │   │
│  │                 ▼                                                │   │
│  │         Solusi Gabungan            ← COMBINE                    │   │
│  │                                                                  │   │
│  │  Contoh: Merge Sort, Binary Search                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. WORKING BACKWARDS                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  [GOAL]                                                         │   │
│  │     ↑                                                            │   │
│  │  Langkah apa yang menuju ke goal?                               │   │
│  │     ↑                                                            │   │
│  │  Langkah sebelumnya apa?                                        │   │
│  │     ↑                                                            │   │
│  │  Dan seterusnya...                                              │   │
│  │     ↑                                                            │   │
│  │  [START]                                                        │   │
│  │                                                                  │   │
│  │  Contoh: Membuktikan teorema, planning project                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. ANALOGY / PATTERN MATCHING                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   Masalah Baru         Masalah Sebelumnya                       │   │
│  │        │                      │                                  │   │
│  │        ▼                      ▼                                  │   │
│  │   ┌─────────┐            ┌─────────┐                            │   │
│  │   │ Fitur A │────────────│ Fitur A'│  → SAMA                   │   │
│  │   │ Fitur B │────────────│ Fitur B'│  → SAMA                   │   │
│  │   │ Fitur C │      ?     │ Fitur C'│  → Solusi dulu?           │   │
│  │   └─────────┘            └────┬────┘                            │   │
│  │                               │                                  │   │
│  │   Adaptasi solusi ←───────────┘                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. SIMPLIFICATION                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Masalah Kompleks    →    Versi Sederhana    →    Solusi       │   │
│  │                                                      │          │   │
│  │                                                      ▼          │   │
│  │  Masalah Asli       ←────────────────────────   Adaptasi       │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • Coba dengan input kecil dulu                                │   │
│  │  • Hilangkan constraint, selesaikan, tambahkan kembali         │   │
│  │  • Asumsikan ideal condition                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Systematic Debugging

### 4.1 Debugging Mental Model

```
DEBUGGING MENTAL MODEL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Debugging adalah proses menemukan dan memperbaiki error/bug.          │
│  Butuh pendekatan sistematis, bukan random guessing.                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│              ┌────────────────────────────────────────┐                │
│              │         1. REPRODUCE                   │                │
│              │    Pastikan bisa diulang tingkah       │                │
│              │    error-nya secara konsisten          │                │
│              └───────────────────┬────────────────────┘                │
│                                  │                                      │
│                                  ▼                                      │
│              ┌────────────────────────────────────────┐                │
│              │         2. ISOLATE                     │                │
│              │    Persempit area yang mungkin         │                │
│              │    menyebabkan error                   │                │
│              └───────────────────┬────────────────────┘                │
│                                  │                                      │
│                                  ▼                                      │
│              ┌────────────────────────────────────────┐                │
│              │         3. IDENTIFY                    │                │
│              │    Temukan root cause dari error       │                │
│              └───────────────────┬────────────────────┘                │
│                                  │                                      │
│                                  ▼                                      │
│              ┌────────────────────────────────────────┐                │
│              │         4. FIX                         │                │
│              │    Perbaiki bug tanpa menimbulkan     │                │
│              │    bug baru                            │                │
│              └───────────────────┬────────────────────┘                │
│                                  │                                      │
│                                  ▼                                      │
│              ┌────────────────────────────────────────┐                │
│              │         5. TEST                        │                │
│              │    Verifikasi fix dan pastikan        │                │
│              │    tidak ada regression                │                │
│              └────────────────────────────────────────┘                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Teknik Debugging

```
TEKNIK DEBUGGING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BINARY SEARCH DEBUGGING                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Line 1   ───┐                                                  │   │
│  │  Line 2      │                                                  │   │
│  │  Line 3      │ ← Cek di tengah: Error? YES                     │   │
│  │  Line 4      │           │                                      │   │
│  │  Line 5   ───┘           ▼ Fokus ke atas                       │   │
│  │  Line 6   ───┐                                                  │   │
│  │  Line 7      │ ← BUG ADA DI SINI! (ditemukan)                  │   │
│  │  Line 8   ───┘                                                  │   │
│  │  Line 9                                                         │   │
│  │  Line 10                                                        │   │
│  │                                                                  │   │
│  │  Efisiensi: O(log n) vs O(n) untuk linear search               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. RUBBER DUCK DEBUGGING                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Jelaskan kode line-by-line kepada "bebek karet"                │   │
│  │  (atau objek/orang lain).                                       │   │
│  │                                                                  │   │
│  │  Mengapa efektif?                                               │   │
│  │  • Memaksa untuk verbalisasi asumsi                            │   │
│  │  • Menemukan logical gaps saat menjelaskan                     │   │
│  │  • Sering menemukan bug saat menjelaskan                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. PRINT DEBUGGING                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Tambahkan PRINT statement untuk melihat nilai variabel        │   │
│  │  di berbagai titik eksekusi.                                    │   │
│  │                                                                  │   │
│  │  FUNCTION process(data)                                         │   │
│  │      PRINT "Input:", data                                       │   │
│  │      SET result = transform(data)                               │   │
│  │      PRINT "After transform:", result                           │   │
│  │      SET final = validate(result)                               │   │
│  │      PRINT "After validate:", final                             │   │
│  │      RETURN final                                               │   │
│  │  ENDFUNCTION                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. TRACE TABLE                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Catat nilai variabel di setiap langkah:                        │   │
│  │                                                                  │   │
│  │  ┌──────┬───────┬───────┬───────┐                               │   │
│  │  │ Step │   i   │  sum  │ array │                               │   │
│  │  ├──────┼───────┼───────┼───────┤                               │   │
│  │  │  1   │   0   │   0   │ [2,3] │                               │   │
│  │  │  2   │   0   │   2   │ [2,3] │                               │   │
│  │  │  3   │   1   │   2   │ [2,3] │                               │   │
│  │  │  4   │   1   │   5   │ [2,3] │   ← Check if correct         │   │
│  │  └──────┴───────┴───────┴───────┘                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.3 Common Bug Types

| Bug Type | Deskripsi | Contoh | Cara Deteksi |
|----------|-----------|--------|--------------|
| **Off-by-One** | Index salah ±1 | `for i < n` vs `i <= n` | Cek edge cases |
| **Infinite Loop** | Loop tidak berhenti | Lupa increment | Trace execution |
| **Null Reference** | Akses null object | `obj.prop` when obj=null | Null check |
| **Logic Error** | Kondisi salah | `>` seharusnya `<` | Verify dengan examples |
| **Type Error** | Type mismatch | String + Integer | Type checking |

---

## 5. Analytical Thinking

### 5.1 Root Cause Analysis

```
ROOT CAUSE ANALYSIS (5 WHYS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Teknik 5 Whys: Tanya "Mengapa?" berulang kali untuk menemukan        │
│  akar masalah yang sebenarnya.                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Website loading lambat                                        │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PROBLEM: Website loading lambat                                │   │
│  │     │                                                            │   │
│  │     ▼                                                            │   │
│  │  WHY 1: Database query lambat                                   │   │
│  │     │                                                            │   │
│  │     ▼                                                            │   │
│  │  WHY 2: Query tidak teroptimasi                                 │   │
│  │     │                                                            │   │
│  │     ▼                                                            │   │
│  │  WHY 3: Tidak ada index di tabel                               │   │
│  │     │                                                            │   │
│  │     ▼                                                            │   │
│  │  WHY 4: Developer tidak tahu perlu index                        │   │
│  │     │                                                            │   │
│  │     ▼                                                            │   │
│  │  WHY 5: Tidak ada code review untuk query                       │   │
│  │     │                                                            │   │
│  │     ▼                                                            │   │
│  │  ROOT CAUSE: Tidak ada proses review untuk database             │   │
│  │                                                                  │   │
│  │  SOLUTION: Implementasi mandatory query review                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Fishbone Diagram

```
FISHBONE DIAGRAM (ISHIKAWA)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Digunakan untuk mengidentifikasi semua kemungkinan penyebab masalah.  │
│                                                                         │
│                                                                         │
│      PEOPLE           PROCESS          TECHNOLOGY                      │
│         │                │                  │                          │
│         │   ┌────────────┼──────────────┐   │                          │
│    ─────┴───┤            │              ├───┴─────                     │
│             │            │              │                              │
│             │            │              │                              │
│             │            │              │          ┌──────────────┐   │
│    ─────────┼────────────┼──────────────┼──────────┤   PROBLEM    │   │
│             │            │              │          │  Website     │   │
│             │            │              │          │  Lambat      │   │
│    ─────┬───┤            │              ├───┬──────└──────────────┘   │
│         │   └────────────┼──────────────┘   │                          │
│         │                │                  │                          │
│         │                │                  │                          │
│    ENVIRONMENT      DATA/CONTENT       INFRASTRUCTURE                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  Kategori yang dianalisis:                                             │
│  • People: Skill, training, staffing                                  │
│  • Process: Workflow, procedures                                       │
│  • Technology: Tools, software                                         │
│  • Environment: External factors                                       │
│  • Data: Quality, volume                                               │
│  • Infrastructure: Hardware, network                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Problem Solving Mindset

### 6.1 Growth Mindset

```
GROWTH MINDSET FOR PROBLEM SOLVING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────┐ ┌─────────────────────────────┐       │
│  │      FIXED MINDSET          │ │      GROWTH MINDSET         │       │
│  │         (Hindari)           │ │       (Kembangkan)          │       │
│  ├─────────────────────────────┤ ├─────────────────────────────┤       │
│  │ "Saya tidak bisa coding"    │ │ "Saya belum bisa, tapi      │       │
│  │                             │ │  sedang belajar"            │       │
│  ├─────────────────────────────┤ ├─────────────────────────────┤       │
│  │ "Masalah ini terlalu sulit" │ │ "Masalah ini menantang,     │       │
│  │                             │ │  saya perlu breakdown"      │       │
│  ├─────────────────────────────┤ ├─────────────────────────────┤       │
│  │ "Saya sudah gagal"          │ │ "Gagal berarti saya         │       │
│  │                             │ │  menemukan cara yang salah" │       │
│  ├─────────────────────────────┤ ├─────────────────────────────┤       │
│  │ "Orang lain lebih pintar"   │ │ "Saya bisa belajar dari     │       │
│  │                             │ │  orang lain"                │       │
│  ├─────────────────────────────┤ ├─────────────────────────────┤       │
│  │ "Ini di luar kemampuan saya"│ │ "Ini kesempatan untuk       │       │
│  │                             │ │  mengembangkan skill baru"  │       │
│  └─────────────────────────────┘ └─────────────────────────────┘       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Tips Mengatasi Stuck

```
KETIKA STUCK (MENTOK)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. TAKE A BREAK                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  "Diffuse mode" thinking seringkali menemukan solusi            │   │
│  │  saat istirahat. Otak terus bekerja di background.              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. EXPLAIN TO SOMEONE                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Sering kali solusi muncul saat menjelaskan masalah            │   │
│  │  ke orang lain (rubber duck debugging).                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. SIMPLIFY THE PROBLEM                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Coba dengan input yang lebih kecil                          │   │
│  │  • Hilangkan beberapa constraint                                │   │
│  │  • Selesaikan versi sederhana dulu                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. LOOK FOR SIMILAR PROBLEMS                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Cari di dokumentasi                                          │   │
│  │  • Tanya di forum/community                                     │   │
│  │  • Pelajari solusi masalah serupa                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. CHANGE PERSPECTIVE                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Coba pendekatan berbeda                                      │   │
│  │  • Lihat dari sudut pandang user                               │   │
│  │  • Tanya: "Bagaimana jika tidak ada constraint X?"             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Studi Kasus

### 7.1 Case Study: E-Commerce Order Problem

```
STUDI KASUS: PESANAN E-COMMERCE TIDAK DIPROSES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH: Customer melaporkan bahwa pesanan tidak diproses setelah    │
│  pembayaran berhasil.                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STEP 1: UNDERSTAND THE PROBLEM                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Customer membayar via transfer bank                         │   │
│  │  ✓ Status pembayaran: SUKSES                                   │   │
│  │  ✓ Status order: PENDING (tidak berubah ke PROCESSING)         │   │
│  │  ✓ Tidak semua order bermasalah, hanya beberapa                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 2: ISOLATE                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Cek pattern order yang bermasalah:                             │   │
│  │  • Waktu: Jam 11:00-13:00 (lunch time traffic tinggi)          │   │
│  │  • Payment: Bank tertentu saja                                  │   │
│  │  • Product: Tidak ada pola khusus                              │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 3: ROOT CAUSE ANALYSIS (5 WHYS)                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  WHY 1: Order status tidak update                              │   │
│  │  WHY 2: Callback dari payment gateway tidak diterima           │   │
│  │  WHY 3: Server timeout pada jam sibuk                          │   │
│  │  WHY 4: Server resource tidak cukup                            │   │
│  │  WHY 5: Tidak ada auto-scaling configured                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STEP 4: SOLUTION                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Immediate:                                                     │   │
│  │  • Tambah retry mechanism untuk callback                       │   │
│  │  • Cron job untuk cek payment status                           │   │
│  │                                                                  │   │
│  │  Long-term:                                                     │   │
│  │  • Implementasi auto-scaling                                   │   │
│  │  • Message queue untuk async processing                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Rangkuman

```
RINGKASAN PROBLEM SOLVING STRATEGIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FRAMEWORKS                                                         │
│     • Polya's 4 Steps: Understand, Plan, Execute, Review              │
│     • CT Framework: Decomposition, Pattern, Abstraction, Algorithm    │
│                                                                         │
│  2. HEURISTICS                                                         │
│     • Divide and Conquer                                              │
│     • Working Backwards                                               │
│     • Analogy/Pattern Matching                                        │
│     • Simplification                                                  │
│                                                                         │
│  3. DEBUGGING                                                          │
│     • Reproduce → Isolate → Identify → Fix → Test                    │
│     • Binary Search, Rubber Duck, Print, Trace Table                  │
│                                                                         │
│  4. ANALYTICAL THINKING                                                │
│     • Root Cause Analysis (5 Whys)                                    │
│     • Fishbone Diagram                                                │
│                                                                         │
│  5. MINDSET                                                            │
│     • Growth mindset                                                  │
│     • Embrace challenges                                              │
│     • Learn from failures                                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Latihan

### Latihan 1: Apply Polya's Steps

```
SOAL:

Gunakan Polya's Four Steps untuk menyelesaikan:

1. Mencari bilangan yang jika ditambah 5 lalu dikali 3,
   hasilnya sama dengan bilangan itu dikali 2 ditambah 20.

2. Sebuah e-commerce ingin memberikan diskon. Jika total
   belanja > 100rb, diskon 10%. Jika > 500rb, diskon 20%.
   Jika > 1jt, diskon 30%. Buat algoritmanya.
```

### Latihan 2: Root Cause Analysis

```
SOAL:

Lakukan 5 Whys analysis untuk masalah berikut:

1. Aplikasi mobile crash saat user upload foto

2. Report mingguan sering terlambat dikirim

3. User sering lupa password

Temukan root cause dan usulan solusinya.
```

### Latihan 3: Debugging Exercise

```
SOAL:

Debug pseudocode berikut:

FUNCTION hitungRataRata(numbers)
    SET sum = 0
    SET count = 0
    
    FOR i FROM 0 TO length(numbers) DO
        sum = sum + numbers[i]
    ENDFOR
    
    RETURN sum / count
ENDFUNCTION

Identifikasi bug-nya dan perbaiki!
```

---

## 10. Referensi

1. Polya, George. "How to Solve It." Princeton University Press.
2. Kahneman, Daniel. "Thinking, Fast and Slow." Farrar, Straus and Giroux.
3. Wing, Jeannette M. "Computational Thinking." *Communications of the ACM*.
4. Dweck, Carol. "Mindset: The New Psychology of Success."

---

## 11. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**CT dalam Kehidupan Sehari-hari**
- Aplikasi CT di berbagai bidang
- CT untuk produktivitas personal
- CT untuk pengambilan keputusan
- Case studies real-world
