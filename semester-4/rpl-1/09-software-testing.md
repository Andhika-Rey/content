# Software Testing Fundamentals
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Rekayasa Perangkat Lunak I
**Code:** 01101
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** software testing, unit test, integration test, test case, black-box, white-box, TDD

---

## 1. Pendahuluan

```
SOFTWARE TESTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SOFTWARE TESTING?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Proses EVALUASI sistem atau komponen untuk menentukan        │   │
│  │   apakah memenuhi requirements yang ditentukan dan untuk       │   │
│  │   mengidentifikasi DEFECTS"                                     │   │
│  │                                                                  │   │
│  │  Testing ≠ Debugging                                           │   │
│  │  • Testing: MENEMUKAN defects                                  │   │
│  │  • Debugging: MEMPERBAIKI defects                              │   │
│  │                                                                  │   │
│  │       ┌─────────────────────────────────────────────────┐      │   │
│  │       │                                                  │      │   │
│  │       │  "Testing can only show the PRESENCE of bugs,  │      │   │
│  │       │   not their ABSENCE"                            │      │   │
│  │       │                                                  │      │   │
│  │       │   - Edsger Dijkstra                             │      │   │
│  │       │                                                  │      │   │
│  │       └─────────────────────────────────────────────────┘      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MENGAPA TESTING PENTING?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  COST OF FIXING BUGS:                                          │   │
│  │                                                                  │   │
│  │  Requirements  ▓░░░░░░░░░░░░░░░░░░░░░░░░  $1                   │   │
│  │  Design        ▓▓▓░░░░░░░░░░░░░░░░░░░░░░  $5                   │   │
│  │  Coding        ▓▓▓▓▓▓▓░░░░░░░░░░░░░░░░░░  $10                  │   │
│  │  Testing       ▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░░░░░░░░░  $20                  │   │
│  │  Production    ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  $100+               │   │
│  │                                                                  │   │
│  │  Semakin LAMBAT bug ditemukan → Semakin MAHAL memperbaiki     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep dan jenis-jenis testing                            │
│  • Mampu membuat test case yang efektif                               │
│  • Mengenal teknik black-box dan white-box testing                    │
│  • Memahami Test-Driven Development (TDD)                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Level Testing

```
LEVEL / JENIS TESTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TESTING PYRAMID:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                         /\                                      │   │
│  │                        /  \                                     │   │
│  │                       /    \                                    │   │
│  │                      / E2E  \    ← End-to-End / UI Tests       │   │
│  │                     /________\      (Few, Slow, Expensive)      │   │
│  │                    /          \                                 │   │
│  │                   / Integration\  ← Integration Tests          │   │
│  │                  /______________\    (Medium amount)            │   │
│  │                 /                \                              │   │
│  │                /    Unit Tests    \ ← Unit Tests               │   │
│  │               /____________________ \   (Many, Fast, Cheap)     │   │
│  │                                                                  │   │
│  │  Semakin ke bawah: LEBIH BANYAK, LEBIH CEPAT, LEBIH MURAH     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  1. UNIT TESTING                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menguji UNIT TERKECIL dari kode (function, method, class)"  │   │
│  │                                                                  │   │
│  │  Karakteristik:                                                 │   │
│  │  • Isolated (tidak bergantung komponen lain)                   │   │
│  │  • Fast (milidetik per test)                                   │   │
│  │  • Repeatable                                                  │   │
│  │  • Automated                                                   │   │
│  │                                                                  │   │
│  │  Contoh (Python pytest):                                       │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  def test_calculate_discount():                          │  │   │
│  │  │      product = Product(price=100)                        │  │   │
│  │  │      discount = calculate_discount(product, 10)          │  │   │
│  │  │      assert discount == 10.0                             │  │   │
│  │  │                                                           │  │   │
│  │  │  def test_calculate_discount_zero():                     │  │   │
│  │  │      product = Product(price=100)                        │  │   │
│  │  │      discount = calculate_discount(product, 0)           │  │   │
│  │  │      assert discount == 0                                │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  Tools: pytest, unittest (Python), JUnit (Java), Jest (JS)    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. INTEGRATION TESTING                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menguji INTERAKSI antar komponen/modules"                    │   │
│  │                                                                  │   │
│  │  ┌──────────┐     ┌──────────┐     ┌──────────┐               │   │
│  │  │ Module A │────►│ Module B │────►│ Database │               │   │
│  │  └──────────┘     └──────────┘     └──────────┘               │   │
│  │        └─────────────────┴─────────────────┘                   │   │
│  │                Integration Test Scope                          │   │
│  │                                                                  │   │
│  │  Contoh:                                                        │   │
│  │  • API endpoint dengan database                                │   │
│  │  • Service dengan external API                                 │   │
│  │  • Multiple microservices                                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. SYSTEM TESTING                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menguji KESELURUHAN SISTEM sebagai satu kesatuan"           │   │
│  │                                                                  │   │
│  │  • Functional testing (fitur)                                  │   │
│  │  • Non-functional testing (performance, security)             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. ACCEPTANCE TESTING (UAT)                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menguji apakah sistem memenuhi KEBUTUHAN BISNIS"             │   │
│  │                                                                  │   │
│  │  • Dilakukan oleh end-user / stakeholder                      │   │
│  │  • Based on acceptance criteria                               │   │
│  │  • Go/No-Go decision                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Jenis Testing Berdasarkan Tujuan

```
JENIS TESTING BERDASARKAN TUJUAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FUNCTIONAL TESTING:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Menguji apakah sistem berfungsi sesuai requirements          │   │
│  │                                                                  │   │
│  │  • Smoke Testing: Quick test fitur utama                       │   │
│  │  • Sanity Testing: Quick test after bug fix                   │   │
│  │  • Regression Testing: Test setelah perubahan                 │   │
│  │  • Exploratory Testing: Ad-hoc testing                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  NON-FUNCTIONAL TESTING:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. PERFORMANCE TESTING                                         │   │
│  │     ┌───────────────────────────────────────────────────────┐  │   │
│  │     │ Type          │ Tujuan                               │  │   │
│  │     │───────────────┼───────────────────────────────────────│  │   │
│  │     │ Load Testing  │ Test dengan expected load            │  │   │
│  │     │ Stress Testing│ Test batas maksimal sistem           │  │   │
│  │     │ Spike Testing │ Test sudden increase load            │  │   │
│  │     │ Soak Testing  │ Test extended period                 │  │   │
│  │     └───────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  2. SECURITY TESTING                                            │   │
│  │     • Vulnerability scanning                                   │   │
│  │     • Penetration testing                                      │   │
│  │     • OWASP Top 10 testing                                    │   │
│  │                                                                  │   │
│  │  3. USABILITY TESTING                                           │   │
│  │     • User experience                                          │   │
│  │     • Accessibility                                            │   │
│  │                                                                  │   │
│  │  4. COMPATIBILITY TESTING                                       │   │
│  │     • Browser compatibility                                    │   │
│  │     • Device compatibility                                     │   │
│  │     • OS compatibility                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MAINTENANCE TESTING:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  REGRESSION TESTING                                             │   │
│  │  "Memastikan perubahan baru tidak merusak fitur existing"     │   │
│  │                                                                  │   │
│  │  Kapan dilakukan:                                               │   │
│  │  • Setelah bug fix                                             │   │
│  │  • Setelah fitur baru                                          │   │
│  │  • Setelah refactoring                                         │   │
│  │  • Sebelum release                                             │   │
│  │                                                                  │   │
│  │  Best Practice: Automasi regression tests                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Black-Box Testing

```
BLACK-BOX TESTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Testing TANPA melihat internal code"                         │   │
│  │                                                                  │   │
│  │        INPUT           ┌─────────────────┐          OUTPUT     │   │
│  │  ─────────────────────►│   BLACK BOX     │─────────────────►   │   │
│  │                        │   (Unknown)     │                     │   │
│  │                        └─────────────────┘                     │   │
│  │                                                                  │   │
│  │  Fokus pada: Behavior, Input/Output                            │   │
│  │  Siapa: Tester, QA                                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEKNIK BLACK-BOX:                                                      │
│                                                                         │
│  1. EQUIVALENCE PARTITIONING                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Membagi input ke dalam KELAS EQUIVALENT"                     │   │
│  │                                                                  │   │
│  │  Contoh: Age input (valid: 18-60)                              │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │     Invalid     │      Valid       │     Invalid      │    │   │
│  │  │     (< 18)      │     (18-60)      │      (> 60)      │    │   │
│  │  │─────────────────┼──────────────────┼──────────────────│    │   │
│  │  │  Test: 10       │   Test: 30       │    Test: 70      │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Cukup test SATU nilai dari tiap partisi                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. BOUNDARY VALUE ANALYSIS                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Test di BATAS partisi (bugs sering di boundary)"            │   │
│  │                                                                  │   │
│  │  Contoh: Age 18-60                                              │   │
│  │                                                                  │   │
│  │       17    18    19    ...    59    60    61                  │   │
│  │        │     │     │           │     │     │                   │   │
│  │        ▼     ▼     ▼           ▼     ▼     ▼                   │   │
│  │      Invalid│Valid│           Valid│Valid│Invalid             │   │
│  │             │     │                 │     │                    │   │
│  │        Boundary        ...      Boundary                       │   │
│  │                                                                  │   │
│  │  Test values: 17, 18, 19, 59, 60, 61                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. DECISION TABLE TESTING                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Untuk kondisi dengan multiple rules/ kombinasi"              │   │
│  │                                                                  │   │
│  │  Contoh: Login System                                          │   │
│  │  ┌────────────────┬────────┬────────┬────────┬────────┐       │   │
│  │  │   Conditions   │ Rule 1 │ Rule 2 │ Rule 3 │ Rule 4 │       │   │
│  │  ├────────────────┼────────┼────────┼────────┼────────┤       │   │
│  │  │ Valid Username │   T    │   T    │   F    │   F    │       │   │
│  │  │ Valid Password │   T    │   F    │   T    │   F    │       │   │
│  │  ├────────────────┼────────┼────────┼────────┼────────┤       │   │
│  │  │   Action       │ Login  │ Error  │ Error  │ Error  │       │   │
│  │  │                │Success │  Msg   │  Msg   │  Msg   │       │   │
│  │  └────────────────┴────────┴────────┴────────┴────────┘       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. White-Box Testing

```
WHITE-BOX TESTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Testing dengan MELIHAT internal code structure"              │   │
│  │                                                                  │   │
│  │        INPUT           ┌─────────────────┐          OUTPUT     │   │
│  │  ─────────────────────►│   WHITE BOX     │─────────────────►   │   │
│  │                        │  if/else/loop   │                     │   │
│  │                        │  (Code visible) │                     │   │
│  │                        └─────────────────┘                     │   │
│  │                                                                  │   │
│  │  Fokus pada: Code paths, branches, conditions                  │   │
│  │  Siapa: Developer                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEKNIK WHITE-BOX:                                                      │
│                                                                         │
│  1. STATEMENT COVERAGE                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Setiap STATEMENT dieksekusi minimal sekali"                  │   │
│  │                                                                  │   │
│  │  def process(a, b):        │ Test: a=5, b=3                    │   │
│  │      if a > b:             │ ✓ Line executed                  │   │
│  │          result = a - b    │ ✓ Line executed                  │   │
│  │      else:                 │                                   │   │
│  │          result = b - a    │ ✗ Never executed                 │   │
│  │      return result         │ ✓ Line executed                  │   │
│  │                            │                                   │   │
│  │  Coverage: 4/5 = 80%       │ Need another test: a=3, b=5     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. BRANCH COVERAGE                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Setiap BRANCH (true/false) dieksekusi"                      │   │
│  │                                                                  │   │
│  │  if (condition):                                                │   │
│  │       │                                                         │   │
│  │       ├──► True branch  ✓                                     │   │
│  │       └──► False branch ✓                                     │   │
│  │                                                                  │   │
│  │  Membutuhkan minimal 2 test cases                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. PATH COVERAGE                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Setiap PATH yang mungkin dieksekusi"                        │   │
│  │                                                                  │   │
│  │         START                                                   │   │
│  │           │                                                     │   │
│  │           ▼                                                     │   │
│  │      ┌────◇────┐                                               │   │
│  │      │         │                                                │   │
│  │      ▼         ▼                                                │   │
│  │    Path A   Path B                                             │   │
│  │      │         │                                                │   │
│  │      ▼         ▼                                                │   │
│  │      ┌────◇────┐                                               │   │
│  │      │         │                                                │   │
│  │      ▼         ▼                                                │   │
│  │   Path C    Path D                                             │   │
│  │      │         │                                                │   │
│  │      └────┬────┘                                               │   │
│  │           ▼                                                     │   │
│  │          END                                                    │   │
│  │                                                                  │   │
│  │  Paths: A→C, A→D, B→C, B→D (4 test cases)                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CODE COVERAGE METRICS:                                                 │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Metric            │ Target  │ Deskripsi                      │    │
│  │────────────────────┼─────────┼────────────────────────────────│    │
│  │  Statement Coverage│  > 80%  │ % statements executed          │    │
│  │  Branch Coverage   │  > 75%  │ % branches executed            │    │
│  │  Path Coverage     │  varies │ % paths executed               │    │
│  │  Function Coverage │  > 90%  │ % functions called             │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Test Case Design

```
TEST CASE DESIGN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU TEST CASE?                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Set of INPUTS, PRECONDITIONS, EXPECTED RESULTS untuk         │   │
│  │   menguji satu kondisi/fungsionalitas tertentu"                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEMPLATE TEST CASE:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ TEST CASE ID     : TC-LOGIN-001                           ││   │
│  │  │ Test Case Name   : Valid User Login                       ││   │
│  │  │ Module           : Authentication                         ││   │
│  │  │ Priority         : High                                   ││   │
│  │  │ Created By       : John Doe                               ││   │
│  │  │ Created Date     : 2025-12-20                             ││   │
│  │  ├────────────────────────────────────────────────────────────┤│   │
│  │  │ PRECONDITIONS:                                            ││   │
│  │  │ • User is registered in system                           ││   │
│  │  │ • User is on login page                                  ││   │
│  │  │ • Account is active                                      ││   │
│  │  ├────────────────────────────────────────────────────────────┤│   │
│  │  │ TEST DATA:                                                ││   │
│  │  │ • Email: test@example.com                                ││   │
│  │  │ • Password: Test@1234                                    ││   │
│  │  ├────────────────────────────────────────────────────────────┤│   │
│  │  │ TEST STEPS:                                               ││   │
│  │  │ 1. Navigate to login page                                ││   │
│  │  │ 2. Enter valid email                                     ││   │
│  │  │ 3. Enter valid password                                  ││   │
│  │  │ 4. Click "Login" button                                  ││   │
│  │  ├────────────────────────────────────────────────────────────┤│   │
│  │  │ EXPECTED RESULT:                                          ││   │
│  │  │ • User is successfully logged in                         ││   │
│  │  │ • Redirect to dashboard page                             ││   │
│  │  │ • Welcome message displayed                              ││   │
│  │  ├────────────────────────────────────────────────────────────┤│   │
│  │  │ ACTUAL RESULT: ________________ (diisi saat testing)     ││   │
│  │  │ STATUS: Pass / Fail / Blocked                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BEST PRACTICES:                                                        │
│  • Test case ID unik dan consistent                                   │
│  • Clear dan unambiguous steps                                        │
│  • Expected result specific dan measurable                            │
│  • Independent (tidak bergantung test case lain)                      │
│  • Reusable                                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Test Plan

```
TEST PLAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU TEST PLAN?                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Dokumen yang mendefinisikan SCOPE, APPROACH, RESOURCES,      │   │
│  │   dan SCHEDULE dari testing activities"                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN TEST PLAN:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. TEST PLAN IDENTIFIER                                        │   │
│  │     • Nama dan versi dokumen                                   │   │
│  │                                                                  │   │
│  │  2. INTRODUCTION                                                │   │
│  │     • Tujuan testing                                           │   │
│  │     • Background project                                       │   │
│  │                                                                  │   │
│  │  3. TEST ITEMS                                                  │   │
│  │     • Fitur yang akan di-test                                  │   │
│  │     • Fitur yang TIDAK di-test                                 │   │
│  │                                                                  │   │
│  │  4. FEATURES TO BE TESTED                                       │   │
│  │     • List fitur/modul                                         │   │
│  │     • Prioritas testing                                        │   │
│  │                                                                  │   │
│  │  5. APPROACH                                                    │   │
│  │     • Testing methodology                                       │   │
│  │     • Types of testing                                         │   │
│  │     • Tools yang digunakan                                     │   │
│  │                                                                  │   │
│  │  6. PASS/FAIL CRITERIA                                          │   │
│  │     • Kriteria sukses/gagal                                    │   │
│  │     • Exit criteria                                            │   │
│  │                                                                  │   │
│  │  7. TEST ENVIRONMENT                                            │   │
│  │     • Hardware/Software requirements                           │   │
│  │     • Test data                                                │   │
│  │                                                                  │   │
│  │  8. SCHEDULE                                                    │   │
│  │     • Timeline testing                                         │   │
│  │     • Milestones                                               │   │
│  │                                                                  │   │
│  │  9. RESOURCES                                                   │   │
│  │     • Team members                                             │   │
│  │     • Roles and responsibilities                               │   │
│  │                                                                  │   │
│  │  10. RISKS AND CONTINGENCIES                                    │   │
│  │      • Potential risks                                         │   │
│  │      • Mitigation plans                                        │   │
│  │                                                                  │   │
│  │  11. APPROVALS                                                  │   │
│  │      • Sign-off                                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Test-Driven Development (TDD)

```
TEST-DRIVEN DEVELOPMENT (TDD)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU TDD?                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Development approach dimana TEST ditulis SEBELUM code"       │   │
│  │                                                                  │   │
│  │  Traditional: Code → Test                                      │   │
│  │  TDD:         Test → Code → Refactor                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RED-GREEN-REFACTOR CYCLE:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              ┌─────────────────────────────────┐                │   │
│  │              │                                 │                │   │
│  │              ▼                                 │                │   │
│  │       ┌──────────────┐                        │                │   │
│  │       │     RED      │  ← Write FAILING test  │                │   │
│  │       │  (Test Fails)│                        │                │   │
│  │       └──────┬───────┘                        │                │   │
│  │              │                                 │                │   │
│  │              ▼                                 │                │   │
│  │       ┌──────────────┐                        │                │   │
│  │       │    GREEN     │  ← Write MINIMAL code  │                │   │
│  │       │ (Test Passes)│    to pass the test   │                │   │
│  │       └──────┬───────┘                        │                │   │
│  │              │                                 │                │   │
│  │              ▼                                 │                │   │
│  │       ┌──────────────┐                        │                │   │
│  │       │   REFACTOR   │  ← Improve code       │                │   │
│  │       │ (Clean Code) │    (keep tests green)  │                │   │
│  │       └──────┬───────┘                        │                │   │
│  │              │                                 │                │   │
│  │              └─────────────────────────────────┘                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH TDD:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  STEP 1: RED - Write failing test                              │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  def test_add_two_numbers():                             │  │   │
│  │  │      result = add(2, 3)                                  │  │   │
│  │  │      assert result == 5  # FAIL: add() doesn't exist    │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  STEP 2: GREEN - Write minimal code to pass                   │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  def add(a, b):                                          │  │   │
│  │  │      return a + b  # PASS: test now passes              │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  │  STEP 3: REFACTOR - Improve if needed                         │   │
│  │  ┌──────────────────────────────────────────────────────────┐  │   │
│  │  │  def add(a: int, b: int) -> int:                        │  │   │
│  │  │      """Add two integers and return the sum."""          │  │   │
│  │  │      return a + b                                        │  │   │
│  │  └──────────────────────────────────────────────────────────┘  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MANFAAT TDD:                                                           │
│  ✓ Better code design (testable code)                                 │
│  ✓ Living documentation                                               │
│  ✓ Confidence saat refactoring                                        │
│  ✓ Fewer bugs in production                                           │
│  ✓ Focus on requirements                                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Defect Management

```
DEFECT MANAGEMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BUG LIFECYCLE:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    ┌─────┐                                                      │   │
│  │    │ NEW │  ← Bug ditemukan                                    │   │
│  │    └──┬──┘                                                      │   │
│  │       │ assign                                                  │   │
│  │       ▼                                                         │   │
│  │    ┌──────────┐        ┌──────────┐                            │   │
│  │    │ ASSIGNED │───────►│ REJECTED │  ← Not a bug/duplicate    │   │
│  │    └────┬─────┘        └──────────┘                            │   │
│  │         │ start fix                                             │   │
│  │         ▼                                                       │   │
│  │    ┌──────────┐                                                 │   │
│  │    │   OPEN   │  ← Developer working on it                     │   │
│  │    └────┬─────┘                                                 │   │
│  │         │ fixed                                                 │   │
│  │         ▼                                                       │   │
│  │    ┌──────────┐        ┌──────────┐                            │   │
│  │    │  FIXED   │◄──────┤ REOPENED │  ← Bug still exists        │   │
│  │    └────┬─────┘        └──────────┘                            │   │
│  │         │ verify                    ▲                          │   │
│  │         ▼                           │                          │   │
│  │    ┌──────────┐                     │ failed                   │   │
│  │    │ VERIFIED │─────────────────────┘                          │   │
│  │    └────┬─────┘                                                 │   │
│  │         │ passed                                                │   │
│  │         ▼                                                       │   │
│  │    ┌──────────┐                                                 │   │
│  │    │  CLOSED  │  ← Bug resolved                                │   │
│  │    └──────────┘                                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BUG SEVERITY:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Level     │ Deskripsi                │ Contoh                │    │
│  │────────────┼──────────────────────────┼───────────────────────│    │
│  │  Critical  │ System crash, data loss  │ Cannot login          │    │
│  │  Major     │ Major feature broken     │ Checkout fails        │    │
│  │  Minor     │ Minor feature issue      │ Sorting incorrect     │    │
│  │  Trivial   │ Cosmetic issue           │ Typo, alignment       │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  BUG PRIORITY:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Level     │ Deskripsi                │ Timeline              │    │
│  │────────────┼──────────────────────────┼───────────────────────│    │
│  │  Urgent    │ Fix immediately          │ Same day              │    │
│  │  High      │ Fix ASAP                 │ 1-2 days              │    │
│  │  Medium    │ Fix in next release      │ Current sprint        │    │
│  │  Low       │ Fix when time permits    │ Future sprint         │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  BUG REPORT TEMPLATE:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Bug ID       : BUG-001                                        │   │
│  │  Title        : Login fails with valid credentials             │   │
│  │  Severity     : Critical                                       │   │
│  │  Priority     : Urgent                                         │   │
│  │  Environment  : Chrome 120, Windows 11                         │   │
│  │  Steps to Reproduce:                                           │   │
│  │    1. Navigate to login page                                   │   │
│  │    2. Enter valid email: test@test.com                        │   │
│  │    3. Enter valid password: Test@1234                         │   │
│  │    4. Click Login                                              │   │
│  │  Expected Result: User logged in                               │   │
│  │  Actual Result: Error 500 displayed                           │   │
│  │  Screenshot: [attached]                                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Automation Testing

```
AUTOMATION TESTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KAPAN AUTOMASI?                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  AUTOMATE:                                                      │   │
│  │  ✓ Regression tests (berulang)                                 │   │
│  │  ✓ Smoke/Sanity tests                                          │   │
│  │  ✓ Data-driven tests                                           │   │
│  │  ✓ Performance tests                                           │   │
│  │                                                                  │   │
│  │  MANUAL:                                                        │   │
│  │  ✗ Exploratory testing                                         │   │
│  │  ✗ Usability testing                                           │   │
│  │  ✗ One-time tests                                              │   │
│  │  ✗ Tests yang sering berubah                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TOOLS BY LEVEL:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  UNIT TESTING:                                                  │   │
│  │  • Python: pytest, unittest                                    │   │
│  │  • Java: JUnit, TestNG                                         │   │
│  │  • JavaScript: Jest, Mocha                                     │   │
│  │  • PHP: PHPUnit                                                │   │
│  │                                                                  │   │
│  │  INTEGRATION/API TESTING:                                       │   │
│  │  • Postman                                                     │   │
│  │  • REST Assured                                                │   │
│  │  • Requests (Python)                                           │   │
│  │                                                                  │   │
│  │  UI/E2E TESTING:                                                │   │
│  │  • Selenium                                                    │   │
│  │  • Cypress                                                     │   │
│  │  • Playwright                                                  │   │
│  │  • Puppeteer                                                   │   │
│  │                                                                  │   │
│  │  PERFORMANCE TESTING:                                           │   │
│  │  • JMeter                                                      │   │
│  │  • Locust                                                      │   │
│  │  • k6                                                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH AUTOMATION (Selenium + Python):                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from selenium import webdriver                                │   │
│  │  from selenium.webdriver.common.by import By                   │   │
│  │                                                                  │   │
│  │  def test_login():                                              │   │
│  │      driver = webdriver.Chrome()                               │   │
│  │      driver.get("https://example.com/login")                   │   │
│  │                                                                  │   │
│  │      # Enter credentials                                       │   │
│  │      driver.find_element(By.ID, "email").send_keys("test@x")  │   │
│  │      driver.find_element(By.ID, "password").send_keys("1234") │   │
│  │      driver.find_element(By.ID, "login-btn").click()          │   │
│  │                                                                  │   │
│  │      # Assert                                                  │   │
│  │      assert "Dashboard" in driver.title                        │   │
│  │                                                                  │   │
│  │      driver.quit()                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SOFTWARE TESTING:                                                      │
│  • Proses evaluasi untuk menemukan defects                            │
│  • Semakin awal ditemukan → semakin murah diperbaiki                 │
│                                                                         │
│  LEVEL TESTING (Pyramid):                                               │
│  • Unit Testing (banyak, cepat)                                       │
│  • Integration Testing                                                 │
│  • System Testing                                                      │
│  • Acceptance Testing (sedikit, lambat)                               │
│                                                                         │
│  BLACK-BOX vs WHITE-BOX:                                                │
│  • Black-box: Tanpa melihat code (behavior)                          │
│  • White-box: Dengan melihat code (structure)                        │
│                                                                         │
│  TEKNIK BLACK-BOX:                                                      │
│  • Equivalence Partitioning, Boundary Value, Decision Table          │
│                                                                         │
│  TEKNIK WHITE-BOX:                                                      │
│  • Statement Coverage, Branch Coverage, Path Coverage                 │
│                                                                         │
│  TEST-DRIVEN DEVELOPMENT:                                               │
│  • RED: Write failing test                                            │
│  • GREEN: Write code to pass                                          │
│  • REFACTOR: Improve code                                             │
│                                                                         │
│  DEFECT MANAGEMENT:                                                     │
│  • Lifecycle: New → Assigned → Open → Fixed → Verified → Closed      │
│  • Severity vs Priority                                               │
│                                                                         │
│  AUTOMATION:                                                            │
│  • Regression, performance → automate                                 │
│  • Exploratory, usability → manual                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan perbedaan antara Testing dan Debugging!

2. Gambarkan Testing Pyramid dan jelaskan setiap level-nya!

3. Untuk input "Nomor Telepon Indonesia" (08xxxxxxxxxx):
   - Tentukan partisi yang valid dan invalid
   - Tentukan boundary values yang perlu ditest

4. Apa perbedaan Black-Box dan White-Box testing?
   Berikan contoh teknik masing-masing!

5. Jelaskan langkah-langkah TDD (Red-Green-Refactor)
   dengan contoh kasus sederhana!

6. Buatlah 3 Test Case lengkap untuk fitur "Registrasi User"!

7. Apa perbedaan Bug Severity dan Bug Priority?
   Berikan contoh bug dengan severity tinggi tapi priority rendah!

8. Kapan sebaiknya menggunakan automation testing dan
   kapan manual testing? Berikan contoh!
```

---

## 13. Referensi

1. Myers, G. - The Art of Software Testing
2. Kaner, C. - Testing Computer Software
3. Beck, K. - Test-Driven Development
4. ISTQB Foundation Level Syllabus
5. Selenium Documentation

---

## 14. Topik Selanjutnya

**Dokumentasi Perangkat Lunak**
- Technical Documentation
- User Documentation
- API Documentation
