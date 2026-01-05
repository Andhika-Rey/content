# Evaluasi Usability (Usability Evaluation)
**Persona:** Dr. Maya Sari, S.Kom., M.T.
**Mata Kuliah:** Interaksi Manusia dan Komputer
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate
**Keywords:** usability evaluation, usability testing, heuristic evaluation, user research, metrics, A/B testing, eye tracking, think aloud

---

## 1. Pengantar Evaluasi Usability

### 1.1 Mengapa Evaluasi?

```
PENTINGNYA EVALUASI USABILITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Evaluasi usability adalah proses mengukur sejauh mana                 │
│  produk dapat digunakan oleh user tertentu untuk mencapai              │
│  tujuan tertentu secara efektif, efisien, dan memuaskan                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  GOALS OF EVALUATION:                                                  │
│                                                                         │
│  1. ASSESS USABILITY                                                   │
│     "Seberapa mudah produk ini digunakan?"                             │
│     Benchmark dan tracking improvement                                  │
│                                                                         │
│  2. IDENTIFY PROBLEMS                                                  │
│     "Dimana user kesulitan?"                                           │
│     Temukan pain points dan usability issues                           │
│                                                                         │
│  3. COMPARE DESIGNS                                                    │
│     "Desain mana yang lebih baik?"                                     │
│     A/B testing, competitive analysis                                  │
│                                                                         │
│  4. VALIDATE DECISIONS                                                 │
│     "Apakah solusi kita bekerja?"                                      │
│     Confirm atau refute assumptions                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WHEN TO EVALUATE:                                                     │
│                                                                         │
│     Discovery    Design      Develop      Launch      Post              │
│        │           │            │           │         Launch           │
│        ▼           ▼            ▼           ▼           ▼              │
│     ┌────┐     ┌────┐        ┌────┐     ┌────┐     ┌────┐             │
│     │User│     │Proto│       │Beta│     │Live│     │Iter│             │
│     │Rsrch│    │Test│        │Test│     │Test│     │ate │             │
│     └────┘     └────┘        └────┘     └────┘     └────┘             │
│                                                                         │
│  → Evaluasi bukan event sekali, tapi continuous process               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Jenis Metode Evaluasi

```
KLASIFIKASI METODE EVALUASI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BERDASARKAN PARTISIPAN:                                            │
│                                                                         │
│  USER-BASED (dengan user nyata)     EXPERT-BASED (tanpa user)         │
│  • Usability testing                • Heuristic evaluation             │
│  • Field studies                    • Cognitive walkthrough            │
│  • A/B testing                      • Formal inspection                │
│  • Surveys                                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. BERDASARKAN SETTINGS:                                              │
│                                                                         │
│  LAB-BASED                          FIELD-BASED                        │
│  • Controlled environment           • Real context                     │
│  • Observation facility             • Natural behavior                 │
│  • Screen recording                 • Environmental factors            │
│                                                                         │
│  REMOTE                             IN-PERSON                          │
│  • Moderated (sync)                 • Face-to-face                     │
│  • Unmoderated (async)              • Direct observation               │
│  • Scale easily                     • Rich interactions                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. BERDASARKAN DATA:                                                  │
│                                                                         │
│  QUALITATIVE                        QUANTITATIVE                       │
│  • "Mengapa" dan "bagaimana"        • "Berapa" dan "seberapa"          │
│  • Observations, interviews         • Metrics, statistics              │
│  • Rich insights                    • Comparable numbers               │
│  • Small sample OK                  • Larger sample needed             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CHOOSING THE RIGHT METHOD:                                            │
│                                                                         │
│                    Early Design         Late Design                    │
│                    (exploration)        (validation)                   │
│                    ────────────         ─────────────                  │
│  Qualitative       ★★★★★               ★★★☆☆                          │
│  Quantitative      ★★☆☆☆               ★★★★★                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Heuristic Evaluation

### 2.1 Jakob Nielsen's 10 Heuristics

```
10 USABILITY HEURISTICS (NIELSEN)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  #1 VISIBILITY OF SYSTEM STATUS                                        │
│  ────────────────────────────────                                      │
│  Sistem harus selalu memberi tahu user apa yang terjadi                │
│                                                                         │
│  ✓ Loading indicator                                                   │
│  ✓ Progress bar saat upload                                           │
│  ✓ "Saving..." notification                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  #2 MATCH BETWEEN SYSTEM AND REAL WORLD                                │
│  ────────────────────────────────────────                              │
│  Gunakan bahasa dan konsep yang familiar bagi user                     │
│                                                                         │
│  ✓ "Shopping cart" bukan "item buffer"                                │
│  ✓ Calendar dengan visualisasi bulan                                  │
│  ✗ "Execute SQL query" untuk non-technical user                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  #3 USER CONTROL AND FREEDOM                                           │
│  ────────────────────────────────                                      │
│  Berikan "emergency exit" untuk keluar dari state yang tidak diinginkan│
│                                                                         │
│  ✓ Undo / Redo                                                        │
│  ✓ Cancel button                                                      │
│  ✓ Back navigation                                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  #4 CONSISTENCY AND STANDARDS                                          │
│  ────────────────────────────────                                      │
│  Ikuti konvensi platform dan industri                                  │
│                                                                         │
│  ✓ Blue underlined text = link                                        │
│  ✓ Floppy disk icon = save                                            │
│  ✓ X button di top-right = close                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  #5 ERROR PREVENTION                                                   │
│  ────────────────────                                                  │
│  Lebih baik mencegah error daripada menampilkan error message          │
│                                                                         │
│  ✓ Disable button sampai form valid                                   │
│  ✓ Confirmation dialog untuk destructive action                       │
│  ✓ Autocomplete untuk input yang terbatas                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  #6 RECOGNITION RATHER THAN RECALL                                     │
│  ──────────────────────────────────                                    │
│  Minimize memory load dengan menampilkan opsi yang visible             │
│                                                                         │
│  ✓ Dropdown menu (recognize) vs command line (recall)                 │
│  ✓ Recently used / Recent files                                       │
│  ✓ Breadcrumbs untuk navigasi                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  #7 FLEXIBILITY AND EFFICIENCY OF USE                                  │
│  ──────────────────────────────────────                                │
│  Accelerators untuk power users, tanpa mengganggu novice               │
│                                                                         │
│  ✓ Keyboard shortcuts (Ctrl+S)                                        │
│  ✓ Recent/favorite items                                              │
│  ✓ Customizable interface                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  #8 AESTHETIC AND MINIMALIST DESIGN                                    │
│  ────────────────────────────────────                                  │
│  Setiap informasi tambahan berkompetisi dengan informasi penting       │
│                                                                         │
│  ✓ Remove unnecessary elements                                        │
│  ✓ Progressive disclosure                                             │
│  ✓ White space                                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  #9 HELP USERS RECOGNIZE, DIAGNOSE, AND RECOVER FROM ERRORS            │
│  ────────────────────────────────────────────────────────────          │
│  Error messages harus jelas dan konstruktif                            │
│                                                                         │
│  ✗ "Error 404"                                                        │
│  ✓ "Page not found. Did you mean [suggestion]?"                       │
│                                                                         │
│  ✗ "Invalid input"                                                    │
│  ✓ "Password must be at least 8 characters"                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  #10 HELP AND DOCUMENTATION                                            │
│  ──────────────────────────                                            │
│  Idealnya tidak perlu dokumentasi, tapi sediakan bila diperlukan       │
│                                                                         │
│  ✓ Contextual help (tooltips, inline hints)                          │
│  ✓ Searchable help center                                             │
│  ✓ Task-oriented documentation                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Conducting Heuristic Evaluation

```
PROSES HEURISTIC EVALUATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PARTICIPANTS:                                                          │
│  3-5 evaluators (usability experts)                                    │
│  More evaluators = more issues found (diminishing returns)             │
│                                                                         │
│      Number of   │  % of Issues                                        │
│      Evaluators  │  Found                                              │
│      ────────────┼────────────                                         │
│          1       │   35%                                               │
│          3       │   60%                                               │
│          5       │   75%                                               │
│         10       │   90%                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PROCESS:                                                               │
│                                                                         │
│  1. BRIEFING (30 min)                                                  │
│     • Penjelasan produk dan user                                       │
│     • Scope evaluasi                                                   │
│     • Review heuristics                                                │
│                                                                         │
│  2. INDIVIDUAL EVALUATION (1-2 hours)                                  │
│     • Setiap evaluator bekerja sendiri                                │
│     • Explore seluruh interface                                        │
│     • Catat violations dengan severity                                 │
│                                                                         │
│  3. AGGREGATION                                                        │
│     • Kumpulkan semua findings                                         │
│     • Remove duplicates                                                │
│     • Discuss severity ratings                                         │
│                                                                         │
│  4. DEBRIEFING                                                         │
│     • Prioritize issues                                                │
│     • Discuss solutions                                                │
│     • Create action plan                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SEVERITY RATING:                                                      │
│                                                                         │
│  0 = Not a usability problem                                           │
│  1 = Cosmetic only (fix if time)                                      │
│  2 = Minor problem (low priority)                                      │
│  3 = Major problem (high priority)                                     │
│  4 = Catastrophe (must fix before release)                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FINDING FORMAT:                                                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────┐     │
│  │ Issue: Users cannot find the search function                  │     │
│  │                                                               │     │
│  │ Heuristic: #1 Visibility of System Status                    │     │
│  │                                                               │     │
│  │ Location: Homepage, top navigation                           │     │
│  │                                                               │     │
│  │ Severity: 3 (Major)                                          │     │
│  │                                                               │     │
│  │ Recommendation: Move search to prominent position,           │     │
│  │                 add search icon                              │     │
│  └───────────────────────────────────────────────────────────────┘     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Usability Testing

### 3.1 Planning Usability Test

```
MERENCANAKAN USABILITY TEST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KEY COMPONENTS:                                                       │
│                                                                         │
│  1. RESEARCH QUESTIONS                                                 │
│     Apa yang ingin kita ketahui?                                       │
│     • Can users complete checkout?                                    │
│     • How long does onboarding take?                                  │
│     • Where do users get confused?                                    │
│                                                                         │
│  2. PARTICIPANTS                                                       │
│     • Who: Target users (persona match)                               │
│     • How many: 5 users finds ~85% issues                             │
│     • Recruitment: User panel, customers, ads                         │
│                                                                         │
│     ┌───────────────────────────────────────────────────────┐          │
│     │ # Users │  Issues Found                               │          │
│     │────────────────────────────────────────────────────── │          │
│     │    0    │ ░░░░░░░░░░░░░░░░░░░░  0%                   │          │
│     │    1    │ █████░░░░░░░░░░░░░░░  31%                  │          │
│     │    3    │ ███████████░░░░░░░░░  65%                  │          │
│     │    5    │ ██████████████████░░  85%                  │          │
│     │   10    │ ████████████████████  95%                  │          │
│     └───────────────────────────────────────────────────────┘          │
│                                                                         │
│  3. TASKS                                                              │
│     Realistic scenarios user akan lakukan                              │
│     • Specific, measurable                                             │
│     • Representative of real use                                       │
│                                                                         │
│     ✗ "Click the blue button"  (leading)                              │
│     ✓ "Find a hotel in Bali for next weekend" (natural)              │
│                                                                         │
│  4. METRICS                                                            │
│     • Success rate                                                     │
│     • Time on task                                                     │
│     • Error rate                                                       │
│     • Satisfaction score                                              │
│                                                                         │
│  5. SETUP                                                              │
│     • Environment (lab, remote)                                        │
│     • Equipment (screen recording, eye tracker)                       │
│     • Facilitator guide                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Conducting the Test

```
MENJALANKAN USABILITY TEST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SESSION STRUCTURE (60 MIN):                                           │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  0-5 min   │ Welcome & Setup                                     │  │
│  │            │ • Greeting, consent                                 │  │
│  │            │ • Explain process                                   │  │
│  │            │ • "We're testing the product, not you"             │  │
│  ├────────────┼─────────────────────────────────────────────────────┤  │
│  │  5-10 min  │ Background Questions                                │  │
│  │            │ • Demographics                                      │  │
│  │            │ • Relevant experience                               │  │
│  ├────────────┼─────────────────────────────────────────────────────┤  │
│  │ 10-50 min  │ Tasks                                               │  │
│  │            │ • Give scenario                                     │  │
│  │            │ • Observe, take notes                               │  │
│  │            │ • Think aloud                                       │  │
│  ├────────────┼─────────────────────────────────────────────────────┤  │
│  │ 50-60 min  │ Debrief                                             │  │
│  │            │ • Post-task questionnaire (SUS)                    │  │
│  │            │ • Open questions                                    │  │
│  │            │ • Thank you, compensation                          │  │
│  └────────────┴─────────────────────────────────────────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  THINK ALOUD PROTOCOL:                                                 │
│                                                                         │
│  User verbalize thoughts saat mengerjakan task                         │
│                                                                         │
│  FACILITATOR:                                                          │
│  "Please think aloud as you work - tell me what you're              │
│   looking at, thinking, and doing."                                   │
│                                                                         │
│  USER:                                                                 │
│  "OK so I'm looking for the cart... I see this icon here...         │
│   hmm it's not obvious... ah ok I found it..."                       │
│                                                                         │
│  FACILITATOR PROBES:                                                   │
│  • "What are you thinking?"                                           │
│  • "What are you looking for?"                                        │
│  • "What did you expect to happen?"                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FACILITATOR RULES:                                                    │
│                                                                         │
│  ✓ Be neutral, don't react to mistakes                               │
│  ✓ Don't lead or give hints                                          │
│  ✓ Ask open-ended questions                                          │
│  ✓ Let user struggle (within reason)                                 │
│  ✓ Take detailed notes                                               │
│                                                                         │
│  ✗ "Did you see the button there?" (leading)                        │
│  ✓ "What are you looking for?" (neutral)                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Remote Usability Testing

```
REMOTE USABILITY TESTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MODERATED REMOTE                                                      │
│  ─────────────────                                                     │
│  Facilitator hadir via video call                                      │
│                                                                         │
│  Tools:                                                                │
│  • Zoom, Google Meet (video)                                          │
│  • Lookback, UserTesting (specialized)                                │
│                                                                         │
│  Pros:                                                                 │
│  ✓ Real-time probing                                                  │
│  ✓ Can adapt on the fly                                               │
│  ✓ Rich qualitative data                                              │
│                                                                         │
│  Cons:                                                                 │
│  ✗ Scheduling coordination                                           │
│  ✗ Time-intensive                                                     │
│  ✗ Technology issues                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UNMODERATED REMOTE                                                    │
│  ───────────────────                                                   │
│  User mengerjakan task sendiri, direkam                               │
│                                                                         │
│  Tools:                                                                │
│  • UserTesting                                                         │
│  • Maze                                                                │
│  • UsabilityHub                                                        │
│  • Hotjar                                                              │
│                                                                         │
│  Pros:                                                                 │
│  ✓ Scalable (many users)                                              │
│  ✓ Fast turnaround                                                    │
│  ✓ Lower cost per user                                                │
│  ✓ Natural environment                                                │
│                                                                         │
│  Cons:                                                                 │
│  ✗ Can't probe deeper                                                 │
│  ✗ Less control                                                       │
│  ✗ May miss context                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMPARISON:                                                           │
│                                                                         │
│                      In-person  Remote     Remote                      │
│                                Moderated  Unmoderated                  │
│  ──────────────────────────────────────────────────────                │
│  Cost per user        High      Medium     Low                         │
│  Depth of insight     High      High       Medium                      │
│  Scale                Low       Medium     High                        │
│  Geographic reach     Low       High       High                        │
│  Setup complexity     High      Medium     Low                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Usability Metrics

### 4.1 Core Metrics

```
USABILITY METRICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  EFFECTIVENESS (Accuracy)                                              │
│  ─────────────────────────                                             │
│                                                                         │
│  TASK SUCCESS RATE                                                     │
│  Formula: (Successful completions / Total attempts) × 100%             │
│                                                                         │
│  Binary: Pass/Fail                                                      │
│  Partial: Weighted (complete=1, partial=0.5, fail=0)                   │
│                                                                         │
│  Example:                                                               │
│  • 4 out of 5 users completed checkout                                │
│  • Success rate = 80%                                                  │
│                                                                         │
│  Benchmark: Industry average varies by task complexity                 │
│             Aim for >90% for critical tasks                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EFFICIENCY (Speed)                                                    │
│  ──────────────────                                                    │
│                                                                         │
│  TIME ON TASK                                                          │
│  Waktu yang dibutuhkan untuk menyelesaikan task                        │
│                                                                         │
│  • Measure from task start to completion                               │
│  • Use geometric mean (more robust to outliers)                       │
│  • Compare to expert time atau baseline                               │
│                                                                         │
│  NUMBER OF ERRORS                                                      │
│  Kesalahan yang dibuat selama task                                     │
│                                                                         │
│  • Misclicks                                                           │
│  • Wrong paths                                                         │
│  • Backtracking                                                        │
│                                                                         │
│  NUMBER OF CLICKS/STEPS                                                │
│  Kompleksitas untuk mencapai goal                                      │
│                                                                         │
│  • Optimal path vs actual path                                        │
│  • Lostness = (N/S + R/N - 1) / 2                                    │
│    N = nodes visited, S = optimal, R = total nodes                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SATISFACTION                                                          │
│  ─────────────                                                         │
│                                                                         │
│  POST-TASK RATING                                                      │
│  "How easy was this task?" (1-7 scale)                                │
│                                                                         │
│  SUS (System Usability Scale)                                          │
│  10 questions, industry standard                                       │
│  Score 0-100, average ~68                                              │
│                                                                         │
│  NPS (Net Promoter Score)                                              │
│  "How likely to recommend?" (0-10)                                     │
│  = % Promoters (9-10) - % Detractors (0-6)                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.2 System Usability Scale (SUS)

```
SYSTEM USABILITY SCALE (SUS)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  10 QUESTIONS (1=Strongly Disagree, 5=Strongly Agree):                 │
│                                                                         │
│  1. I think that I would like to use this system frequently            │
│  2. I found the system unnecessarily complex                           │
│  3. I thought the system was easy to use                               │
│  4. I think that I would need support to use this system               │
│  5. I found the functions in this system well integrated               │
│  6. I thought there was too much inconsistency in the system          │
│  7. I imagine most people would learn to use this quickly             │
│  8. I found the system very cumbersome to use                          │
│  9. I felt very confident using the system                             │
│ 10. I needed to learn a lot before I could get going                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SCORING:                                                               │
│                                                                         │
│  Odd questions: score - 1                                              │
│  Even questions: 5 - score                                             │
│  Sum all, multiply by 2.5                                              │
│                                                                         │
│  Range: 0-100 (NOT a percentage!)                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INTERPRETING SUS SCORES:                                              │
│                                                                         │
│  Score   │  Grade  │  Adjective     │  Percentile                      │
│  ────────┼─────────┼────────────────┼─────────────                     │
│  80-100  │   A     │  Excellent     │  Top 10%                         │
│  68-79   │   B     │  Good          │  Above avg                       │
│  68      │   C     │  Average       │  50%                             │
│  51-67   │   D     │  Poor          │  Below avg                       │
│  0-50    │   F     │  Awful         │  Bottom 15%                      │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────┐        │
│  │  0        25        50        68       80       100       │        │
│  │  ├─────────┼─────────┼─────────┼────────┼────────┤        │        │
│  │  │  Awful  │  Poor   │  OK     │  Good  │ Excel  │        │        │
│  └────────────────────────────────────────────────────────────┘        │
│                                      ↑                                  │
│                                   Average                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Advanced Methods

### 5.1 Eye Tracking

```
EYE TRACKING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Teknologi yang melacak posisi mata dan gaze user                      │
│  Menunjukkan where users look dan how long                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OUTPUT TYPES:                                                         │
│                                                                         │
│  1. HEATMAPS                                                           │
│     Agregasi dari banyak users                                         │
│                                                                         │
│     ┌─────────────────────────────────────────┐                        │
│     │ LOGO     ███████████ Nav        🔍     │  Red = more attention  │
│     ├─────────────────────────────────────────┤                        │
│     │                                         │                        │
│     │   █████████████████                    │                        │
│     │   ████████████████████                 │                        │
│     │   ███████████████  ← Heavy attention  │                        │
│     │   ██▓▓▓░░░░░░░░░░                     │                        │
│     │   ░░░░░░░░░░░░░░░░ ← Ignored           │                        │
│     │                                         │                        │
│     └─────────────────────────────────────────┘                        │
│                                                                         │
│  2. GAZE PLOTS                                                         │
│     Path individual user                                               │
│                                                                         │
│     ┌─────────────────────────────────────────┐                        │
│     │   ①────②                               │                        │
│     │         │                               │                        │
│     │         ③────────④                     │                        │
│     │              │                          │                        │
│     │              ⑤                          │  Circle size = time   │
│     └─────────────────────────────────────────┘                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEY METRICS:                                                          │
│                                                                         │
│  • Fixations: Where eye stops (>100ms)                                │
│  • Saccades: Rapid movements between fixations                        │
│  • Time to first fixation: How quickly noticed                        │
│  • Total fixation duration: Overall attention                         │
│  • Area of Interest (AOI): Attention on specific region              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  USE CASES:                                                            │
│  ✓ Testing visual hierarchy                                           │
│  ✓ Advertising attention                                              │
│  ✓ Content placement effectiveness                                    │
│  ✓ Finding "dead zones"                                               │
│                                                                         │
│  TOOLS:                                                                 │
│  • Tobii (hardware)                                                    │
│  • EyeQuant (AI-predicted)                                            │
│  • RealEye, GazeRecorder (webcam-based)                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 A/B Testing

```
A/B TESTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Controlled experiment dengan 2+ variants                              │
│  Randomly assign users, measure results                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SETUP:                                                                 │
│                                                                         │
│                    ALL USERS                                           │
│                        │                                                │
│             ┌──────────┴──────────┐                                    │
│             │                     │                                    │
│             ▼                     ▼                                    │
│        ┌─────────┐          ┌─────────┐                                │
│        │ Version │          │ Version │                                │
│        │    A    │          │    B    │                                │
│        │(Control)│          │(Variant)│                                │
│        └────┬────┘          └────┬────┘                                │
│             │                    │                                      │
│             ▼                    ▼                                      │
│        Measure KPI          Measure KPI                                 │
│             │                    │                                      │
│             └────────┬───────────┘                                      │
│                      ▼                                                  │
│              Statistical Analysis                                       │
│              "Is difference real?"                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEY CONCEPTS:                                                         │
│                                                                         │
│  HYPOTHESIS:                                                           │
│  "Changing button color from blue to green will                       │
│   increase click-through rate"                                         │
│                                                                         │
│  SAMPLE SIZE:                                                          │
│  Minimum users needed for statistical significance                     │
│  Depends on: baseline rate, expected lift, confidence level           │
│                                                                         │
│  STATISTICAL SIGNIFICANCE (p-value):                                   │
│  Probability result is due to chance                                   │
│  p < 0.05 = "significant" (95% confident)                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON MISTAKES:                                                      │
│                                                                         │
│  ✗ Stopping test too early (peeking)                                  │
│  ✗ Testing too many things at once                                    │
│  ✗ Ignoring sample size calculations                                  │
│  ✗ Testing for too short duration                                     │
│  ✗ Changing test mid-experiment                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TOOLS:                                                                 │
│  • Google Optimize (free)                                              │
│  • Optimizely                                                          │
│  • VWO                                                                 │
│  • LaunchDarkly (feature flags)                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Analyzing and Reporting

```
ANALYSIS AND REPORTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  QUALITATIVE ANALYSIS:                                                 │
│                                                                         │
│  1. AFFINITY DIAGRAMMING                                               │
│     Group observations into themes                                      │
│                                                                         │
│     ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │
│     │ Navigation  │  │ Search      │  │ Checkout    │                 │
│     │ Issues      │  │ Problems    │  │ Confusion   │                 │
│     │             │  │             │  │             │                 │
│     │ • Finding 1 │  │ • Finding 4 │  │ • Finding 7 │                 │
│     │ • Finding 2 │  │ • Finding 5 │  │ • Finding 8 │                 │
│     │ • Finding 3 │  │ • Finding 6 │  │             │                 │
│     └─────────────┘  └─────────────┘  └─────────────┘                 │
│                                                                         │
│  2. SEVERITY ASSESSMENT                                                │
│     Prioritize by impact and frequency                                 │
│                                                                         │
│                 FREQUENCY                                               │
│              Low         High                                           │
│         ┌──────────┬──────────┐                                        │
│    High │ Consider │ Critical │  IMPACT                                │
│         ├──────────┼──────────┤                                        │
│    Low  │ Backlog  │ Should   │                                        │
│         │          │ Fix      │                                        │
│         └──────────┴──────────┘                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  REPORT STRUCTURE:                                                     │
│                                                                         │
│  1. EXECUTIVE SUMMARY                                                  │
│     Key findings, 1 page                                               │
│                                                                         │
│  2. METHODOLOGY                                                        │
│     What we did, who participated                                      │
│                                                                         │
│  3. KEY FINDINGS                                                       │
│     Top issues dengan evidence                                         │
│     Video clips, quotes                                                │
│                                                                         │
│  4. METRICS                                                            │
│     Success rates, SUS score, etc                                      │
│                                                                         │
│  5. RECOMMENDATIONS                                                    │
│     Prioritized action items                                           │
│                                                                         │
│  6. APPENDIX                                                           │
│     Full data, screener, script                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Latihan

### Latihan 1: Heuristic Evaluation
Buat heuristic evaluation untuk website e-commerce populer. Temukan minimal 10 issues dan berikan severity rating.

### Latihan 2: Usability Test Plan
Buat test plan lengkap untuk aplikasi mobile banking. Termasuk research questions, participant criteria, 5 tasks, dan metrics.

### Latihan 3: SUS Questionnaire
Lakukan SUS survey terhadap 5 orang untuk aplikasi yang sering digunakan. Hitung SUS score dan interpretasikan.

---

## 8. Ringkasan

```
RINGKASAN EVALUASI USABILITY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  METODE                                                                 │
│  • Expert-based: Heuristic evaluation, cognitive walkthrough          │
│  • User-based: Usability testing, surveys                             │
│                                                                         │
│  HEURISTIC EVALUATION                                                  │
│  • 3-5 evaluators                                                      │
│  • Nielsen's 10 heuristics                                             │
│  • Severity ratings (0-4)                                              │
│                                                                         │
│  USABILITY TESTING                                                     │
│  • 5 users finds ~85% issues                                          │
│  • Think aloud protocol                                                │
│  • Don't lead participants                                             │
│                                                                         │
│  KEY METRICS                                                           │
│  • Task success rate                                                   │
│  • Time on task                                                        │
│  • Error rate                                                          │
│  • SUS score (avg=68, good>80)                                        │
│                                                                         │
│  ADVANCED METHODS                                                      │
│  • Eye tracking: Heatmaps, gaze plots                                 │
│  • A/B testing: Statistical comparison                                │
│                                                                         │
│  REPORTING                                                             │
│  • Prioritize by severity × frequency                                 │
│  • Include evidence (clips, quotes)                                   │
│  • Actionable recommendations                                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. Nielsen, J. "Usability Engineering"
2. Rubin, J. & Chisnell, D. "Handbook of Usability Testing"
3. Krug, S. "Rocket Surgery Made Easy"
4. Tullis, T. & Albert, B. "Measuring the User Experience"
5. Nielsen Norman Group articles (nngroup.com)
