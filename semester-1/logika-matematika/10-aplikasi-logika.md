# Aplikasi Logika dalam Ilmu Komputer
**Persona:** Dr. Made Suryani, S.Si., M.Sc.
**Mata Kuliah:** Logika Matematika
**Kode:** 01156
**SKS:** 2
**Semester:** 1
**Tanggal:** 2025-12-18
**Level:** Intermediate
**Keywords:** boolean algebra, digital circuits, SQL, artificial intelligence, formal verification, programming logic

---

## 1. Pendahuluan

```
APLIKASI LOGIKA DALAM ILMU KOMPUTER

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Logika matematika adalah FONDASI dari ilmu komputer modern.           │
│  Hampir setiap aspek komputasi menggunakan prinsip logika.             │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ • Memahami Boolean algebra dalam desain digital                 │   │
│  │ • Menerapkan logika dalam pemrograman                           │   │
│  │ • Menggunakan logika dalam query database (SQL)                 │   │
│  │ • Memahami peran logika dalam AI                                │   │
│  │ • Mengenal formal verification                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AREA APLIKASI:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Digital Circuit Design (Logic Gates)                        │   │
│  │  2. Programming Languages (Conditional Logic)                   │   │
│  │  3. Database Systems (SQL WHERE Clause)                         │   │
│  │  4. Artificial Intelligence (Expert Systems, ML)                │   │
│  │  5. Formal Verification (Program Correctness)                   │   │
│  │  6. Cryptography dan Security                                   │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Boolean Algebra dan Digital Design

```
LOGIC GATES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  GERBANG LOGIKA DASAR:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  NOT Gate (Inverter)    ──┬──>o──        ¬A                     │   │
│  │                           A                                      │   │
│  │                                                                  │   │
│  │  AND Gate               A──┬──╮                                 │   │
│  │                            │  ├──        A ∧ B                  │   │
│  │                         B──┴──╯                                 │   │
│  │                                                                  │   │
│  │  OR Gate                A──┬──╮                                 │   │
│  │                            │  ├──        A ∨ B                  │   │
│  │                         B──┴──╯                                 │   │
│  │                                                                  │   │
│  │  NAND Gate              A──┬──╮                                 │   │
│  │                            │  ├o──       ¬(A ∧ B)               │   │
│  │                         B──┴──╯                                 │   │
│  │                                                                  │   │
│  │  NOR Gate               A──┬──╮                                 │   │
│  │                            │  ├o──       ¬(A ∨ B)               │   │
│  │                         B──┴──╯                                 │   │
│  │                                                                  │   │
│  │  XOR Gate               A──┬──╮                                 │   │
│  │                            │ =1├──       A ⊕ B                  │   │
│  │                         B──┴──╯                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: HALF ADDER                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Half Adder menjumlahkan 2 bit:                                 │   │
│  │                                                                  │   │
│  │  Sum   = A ⊕ B     (XOR)                                        │   │
│  │  Carry = A ∧ B     (AND)                                        │   │
│  │                                                                  │   │
│  │  ┌───┬───┬─────┬───────┐                                        │   │
│  │  │ A │ B │ Sum │ Carry │                                        │   │
│  │  ├───┼───┼─────┼───────┤                                        │   │
│  │  │ 0 │ 0 │  0  │   0   │                                        │   │
│  │  │ 0 │ 1 │  1  │   0   │                                        │   │
│  │  │ 1 │ 0 │  1  │   0   │                                        │   │
│  │  │ 1 │ 1 │  0  │   1   │  ← 1 + 1 = 10 (binary)                │   │
│  │  └───┴───┴─────┴───────┘                                        │   │
│  │                                                                  │   │
│  │       A ──┬───────[XOR]──── Sum                                 │   │
│  │           │                                                      │   │
│  │       B ──┼────┬──[XOR]                                         │   │
│  │           │    │                                                 │   │
│  │           └────┴──[AND]──── Carry                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Logika dalam Pemrograman

```
CONDITIONAL LOGIC IN PROGRAMMING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IF-THEN-ELSE (Implikasi):                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Logika: if (p) then {q}                                     │   │
│  │  // Memodelkan: p → q                                           │   │
│  │                                                                  │   │
│  │  if (age >= 18) {                                               │   │
│  │      canVote = true;    // p → q                                │   │
│  │  } else {                                                        │   │
│  │      canVote = false;   // ¬p → ¬q (tidak selalu!)              │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BOOLEAN OPERATORS:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────┬────────────┬──────────────────┐            │   │
│  │  │    Logika       │   Python   │   JavaScript     │            │   │
│  │  ├─────────────────┼────────────┼──────────────────┤            │   │
│  │  │   ¬p (NOT)      │   not p    │   !p             │            │   │
│  │  │   p ∧ q (AND)   │   p and q  │   p && q         │            │   │
│  │  │   p ∨ q (OR)    │   p or q   │   p || q         │            │   │
│  │  └─────────────────┴────────────┴──────────────────┘            │   │
│  │                                                                  │   │
│  │  CONTOH:                                                         │   │
│  │  // "User valid jika logged in DAN verified"                    │   │
│  │  if (isLoggedIn && isVerified) {                                │   │
│  │      allowAccess();                                             │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  │  // Dengan De Morgan:                                            │   │
│  │  // ¬(isLoggedIn ∧ isVerified) ≡ ¬isLoggedIn ∨ ¬isVerified     │   │
│  │  if (!isLoggedIn || !isVerified) {                              │   │
│  │      denyAccess();                                              │   │
│  │  }                                                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SHORT-CIRCUIT EVALUATION:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // AND: Jika p FALSE, tidak perlu evaluasi q                   │   │
│  │  if (obj != null && obj.getValue() > 0) { ... }                 │   │
│  │  // Aman: obj.getValue() tidak dipanggil jika obj null          │   │
│  │                                                                  │   │
│  │  // OR: Jika p TRUE, tidak perlu evaluasi q                     │   │
│  │  if (isAdmin || hasPermission()) { ... }                        │   │
│  │  // Efisien: hasPermission() tidak dipanggil jika isAdmin       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Logika dalam Database (SQL)

```
SQL WHERE CLAUSE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SQL menggunakan logika predikat untuk query:                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SELECT * FROM users                                            │   │
│  │  WHERE age >= 18 AND status = 'active';                         │   │
│  │                                                                  │   │
│  │  Logika: ∀x (User(x) ∧ Age(x) ≥ 18 ∧ Status(x) = 'active')     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERATOR LOGIKA SQL:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────────────┬────────────────────────────────────┐      │   │
│  │  │    Operator      │           Contoh                    │      │   │
│  │  ├──────────────────┼────────────────────────────────────┤      │   │
│  │  │  AND             │  age >= 18 AND role = 'admin'      │      │   │
│  │  │  OR              │  dept = 'IT' OR dept = 'HR'        │      │   │
│  │  │  NOT             │  NOT (status = 'banned')           │      │   │
│  │  │  IN              │  city IN ('Jakarta', 'Surabaya')   │      │   │
│  │  │  BETWEEN         │  salary BETWEEN 5000 AND 10000     │      │   │
│  │  │  LIKE            │  name LIKE 'A%'                    │      │   │
│  │  │  EXISTS          │  EXISTS (SELECT * FROM ...)        │      │   │
│  │  └──────────────────┴────────────────────────────────────┘      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH KOMPLEKS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- "Cari user yang verified ATAU (premium DAN aktif)"          │   │
│  │  SELECT * FROM users                                            │   │
│  │  WHERE verified = 1                                             │   │
│  │     OR (is_premium = 1 AND last_login > '2024-01-01');         │   │
│  │                                                                  │   │
│  │  -- Kuantor eksistensial dengan EXISTS                          │   │
│  │  -- "Cari user yang punya order"                                │   │
│  │  SELECT * FROM users u                                          │   │
│  │  WHERE EXISTS (                                                 │   │
│  │      SELECT 1 FROM orders o WHERE o.user_id = u.id             │   │
│  │  );                                                              │   │
│  │                                                                  │   │
│  │  -- ∃x (Order(x) ∧ UserId(x) = u.id)                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPTIMISASI DENGAN DE MORGAN:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  -- Original:                                                    │   │
│  │  WHERE NOT (status = 'banned' OR role = 'guest')                │   │
│  │                                                                  │   │
│  │  -- Dengan De Morgan (lebih clear):                             │   │
│  │  WHERE status != 'banned' AND role != 'guest'                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Logika dalam Artificial Intelligence

```
AI DAN LOGIC-BASED SYSTEMS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  EXPERT SYSTEMS (Rule-Based):                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Expert systems menggunakan aturan IF-THEN:                     │   │
│  │                                                                  │   │
│  │  RULE 1: IF fever AND cough THEN possible_flu                  │   │
│  │  RULE 2: IF possible_flu AND fatigue THEN likely_flu           │   │
│  │  RULE 3: IF likely_flu THEN recommend_rest                     │   │
│  │                                                                  │   │
│  │  Ini adalah chaining dari implikasi!                            │   │
│  │  (fever ∧ cough) → possible_flu                                │   │
│  │  (possible_flu ∧ fatigue) → likely_flu                         │   │
│  │  likely_flu → recommend_rest                                    │   │
│  │                                                                  │   │
│  │  Dengan Modus Ponens:                                           │   │
│  │  Jika fever=T, cough=T, fatigue=T                              │   │
│  │  → possible_flu=T → likely_flu=T → recommend_rest              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROLOG (Logic Programming):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  % Facts (proposisi dasar)                                      │   │
│  │  parent(tom, bob).       % Tom adalah parent Bob               │   │
│  │  parent(tom, lisa).      % Tom adalah parent Lisa              │   │
│  │  parent(bob, ann).       % Bob adalah parent Ann               │   │
│  │                                                                  │   │
│  │  % Rules (implikasi)                                            │   │
│  │  grandparent(X, Y) :- parent(X, Z), parent(Z, Y).              │   │
│  │  % ∀X,Y,Z: (parent(X,Z) ∧ parent(Z,Y)) → grandparent(X,Y)     │   │
│  │                                                                  │   │
│  │  % Query (dengan kuantor)                                       │   │
│  │  ?- grandparent(tom, ann).                                      │   │
│  │  % Jawab: true (karena parent(tom,bob), parent(bob,ann))       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SAT SOLVERS (Satisfiability):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SAT: Diberikan formula logika, cari nilai variabel yang       │   │
│  │       membuat formula TRUE (jika ada)                           │   │
│  │                                                                  │   │
│  │  Contoh: (p ∨ q) ∧ (¬p ∨ r) ∧ (¬q ∨ ¬r)                        │   │
│  │                                                                  │   │
│  │  SAT solver mencari: p=?, q=?, r=? yang memenuhi               │   │
│  │  Solusi: p=T, q=T, r=T                                         │   │
│  │                                                                  │   │
│  │  Aplikasi:                                                       │   │
│  │  • Hardware verification                                        │   │
│  │  • Scheduling problems                                          │   │
│  │  • Cryptography                                                  │   │
│  │  • AI planning                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Formal Verification

```
VERIFIKASI PROGRAM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  HOARE LOGIC (Precondition/Postcondition):                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  {P} S {Q}                                                       │   │
│  │                                                                  │   │
│  │  "Jika precondition P benar sebelum S,                          │   │
│  │   maka postcondition Q benar setelah S"                         │   │
│  │                                                                  │   │
│  │  CONTOH:                                                         │   │
│  │  {x = 5}          // Precondition                               │   │
│  │  x = x + 1;       // Statement                                  │   │
│  │  {x = 6}          // Postcondition                              │   │
│  │                                                                  │   │
│  │  CONTOH LEBIH KOMPLEKS:                                         │   │
│  │  {n > 0}                                                        │   │
│  │  i = 0;                                                         │   │
│  │  sum = 0;                                                       │   │
│  │  while (i < n) {                                                │   │
│  │      sum = sum + i;                                             │   │
│  │      i = i + 1;                                                 │   │
│  │  }                                                               │   │
│  │  {sum = n*(n-1)/2}  // Postcondition: sum of 0 to n-1          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ASSERTIONS IN CODE:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  def divide(a, b):                                              │   │
│  │      assert b != 0, "Divisor cannot be zero"  # Precondition   │   │
│  │      result = a / b                                             │   │
│  │      assert result * b == a  # Postcondition (simplified)      │   │
│  │      return result                                              │   │
│  │                                                                  │   │
│  │  // Assertions adalah proposisi yang harus TRUE                 │   │
│  │  // Jika FALSE, program error (kontradiksi terdeteksi)         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MODEL CHECKING:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Verifikasi otomatis bahwa sistem memenuhi spesifikasi:        │   │
│  │                                                                  │   │
│  │  □ (always)  - Selalu benar di semua state                     │   │
│  │  ◇ (eventually) - Akhirnya benar di suatu state                │   │
│  │                                                                  │   │
│  │  Contoh spesifikasi:                                            │   │
│  │  • □(request → ◇response)  "Request selalu direspons"          │   │
│  │  • □¬(deadlock)            "Tidak pernah deadlock"             │   │
│  │  • □(door_open → ¬engine_on) "Safety property"                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Logika dalam Security

```
KEAMANAN DAN KRIPTOGRAFI

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ACCESS CONTROL LOGIC:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Role-Based Access Control (RBAC)                            │   │
│  │  Can_Access(user, resource) ↔                                   │   │
│  │      ∃role (HasRole(user, role) ∧ RoleHasAccess(role, resource))│   │
│  │                                                                  │   │
│  │  // Contoh:                                                      │   │
│  │  HasRole(alice, admin)                                          │   │
│  │  RoleHasAccess(admin, server)                                   │   │
│  │  ──────────────────────────────                                 │   │
│  │  ∴ Can_Access(alice, server)                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  XOR dalam ENKRIPSI:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  One-Time Pad menggunakan XOR:                                  │   │
│  │                                                                  │   │
│  │  Plaintext:    1 0 1 1 0 1 0 0                                 │   │
│  │  Key:          1 1 0 1 1 0 1 1                                 │   │
│  │  ────────────────────────── XOR                                 │   │
│  │  Ciphertext:   0 1 1 0 1 1 1 1                                 │   │
│  │                                                                  │   │
│  │  Dekripsi: Ciphertext XOR Key = Plaintext                      │   │
│  │                                                                  │   │
│  │  Properti: p ⊕ k ⊕ k = p (XOR dengan key dua kali = original) │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INPUT VALIDATION:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  // Validasi dengan konjungsi kondisi                           │   │
│  │  isValidInput(x) ↔                                              │   │
│  │      (length(x) > 0) ∧                                          │   │
│  │      (length(x) < 100) ∧                                        │   │
│  │      ¬containsScript(x) ∧                                       │   │
│  │      matchesPattern(x, allowedPattern)                          │   │
│  │                                                                  │   │
│  │  // Semua kondisi harus TRUE untuk input dianggap valid        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Logika dalam Machine Learning

```
LOGIKA DAN ML

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DECISION TREES (Pohon Keputusan):                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Decision tree adalah representasi visual dari aturan logika:   │   │
│  │                                                                  │   │
│  │                    [Age > 30?]                                   │   │
│  │                    /          \                                  │   │
│  │                  Yes           No                                │   │
│  │                  /               \                               │   │
│  │         [Income > 50K?]      [Student?]                         │   │
│  │          /       \           /        \                         │   │
│  │        Yes       No        Yes        No                        │   │
│  │        /         \         /           \                        │   │
│  │     [BUY]     [NO]     [BUY]        [NO]                        │   │
│  │                                                                  │   │
│  │  Dikonversi ke aturan logika:                                   │   │
│  │  (Age > 30 ∧ Income > 50K) → Buy                               │   │
│  │  (Age ≤ 30 ∧ Student) → Buy                                    │   │
│  │  (Age > 30 ∧ Income ≤ 50K) → No                                │   │
│  │  (Age ≤ 30 ∧ ¬Student) → No                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BOOLEAN CLASSIFICATION:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Classifier output: TRUE (class 1) atau FALSE (class 0)        │   │
│  │                                                                  │   │
│  │  Confusion Matrix menggunakan proposisi:                        │   │
│  │  • True Positive:  Predicted ∧ Actual                          │   │
│  │  • False Positive: Predicted ∧ ¬Actual                         │   │
│  │  • True Negative:  ¬Predicted ∧ ¬Actual                        │   │
│  │  • False Negative: ¬Predicted ∧ Actual                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FUZZY LOGIC:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Perluasan logika klasik: nilai kebenaran [0, 1]               │   │
│  │                                                                  │   │
│  │  tall(180cm) = 0.7  (70% tall)                                 │   │
│  │  warm(25°C) = 0.5   (50% warm)                                 │   │
│  │                                                                  │   │
│  │  Fuzzy AND: min(a, b)                                          │   │
│  │  Fuzzy OR:  max(a, b)                                          │   │
│  │  Fuzzy NOT: 1 - a                                               │   │
│  │                                                                  │   │
│  │  Aplikasi: Control systems, recommendation, NLP                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RINGKASAN CHAPTER 10

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APLIKASI LOGIKA DALAM CS:                                             │
│                                                                         │
│  ┌─────────────────────────┬───────────────────────────────────────┐   │
│  │  Area                   │  Penggunaan Logika                    │   │
│  ├─────────────────────────┼───────────────────────────────────────┤   │
│  │  Digital Design         │  Logic gates (AND, OR, NOT, XOR)     │   │
│  │  Programming            │  if-else, boolean operators           │   │
│  │  Database (SQL)         │  WHERE clause, EXISTS, IN            │   │
│  │  AI                     │  Expert systems, Prolog, SAT         │   │
│  │  Verification           │  Hoare logic, model checking         │   │
│  │  Security               │  Access control, XOR encryption      │   │
│  │  Machine Learning       │  Decision trees, classification      │   │
│  └─────────────────────────┴───────────────────────────────────────┘   │
│                                                                         │
│  KONSEP KUNCI:                                                         │
│  • Boolean algebra → digital circuits                                  │
│  • Implikasi → if-then statements                                      │
│  • Kuantor → SQL EXISTS, FOR ALL loops                                │
│  • De Morgan → simplifikasi kondisi                                    │
│  • Tautologi → aturan yang selalu valid                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Digital Circuit
Desain sirkuit logika untuk:
a) Full adder (Sum dan Carry untuk 3 bit input)
b) 2-to-1 Multiplexer

### Latihan 2: SQL Query
Tulis SQL query untuk:
a) "Cari user yang premium DAN aktif dalam 30 hari terakhir"
b) "Cari produk yang tidak ada dalam kategori 'electronics' ATAU 'clothing'"

### Latihan 3: Prolog
Tulis aturan Prolog untuk:
a) sibling(X, Y) - X dan Y bersaudara
b) ancestor(X, Y) - X adalah nenek moyang Y

---

## 11. Referensi

1. Rosen, Kenneth H. "Discrete Mathematics and Its Applications."
2. Huth & Ryan. "Logic in Computer Science."
3. Russell & Norvig. "Artificial Intelligence: A Modern Approach."
4. Ben-Ari. "Mathematical Logic for Computer Science."

---

## 12. Kesimpulan Mata Kuliah

```
PENUTUP LOGIKA MATEMATIKA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Selamat! Anda telah menyelesaikan seluruh materi Logika Matematika.  │
│                                                                         │
│  TOPIK YANG DIPELAJARI:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  1. Pengantar Logika                                            │   │
│  │  2. Proposisi dan Notasi                                        │   │
│  │  3. Operator Logika (NOT, AND, OR, XOR)                         │   │
│  │  4. Tabel Kebenaran                                             │   │
│  │  5. Implikasi dan Biimplikasi                                   │   │
│  │  6. Tautologi, Kontradiksi, Kontingensi                         │   │
│  │  7. Aturan Inferensi                                            │   │
│  │  8. Logika Predikat                                             │   │
│  │  9. Metode Pembuktian                                           │   │
│  │  10. Aplikasi dalam Ilmu Komputer                               │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Logika adalah fondasi berpikir sistematis dalam programming,         │
│  database, AI, dan seluruh bidang ilmu komputer.                       │
│                                                                         │
│  "The laws of logic are the laws of thought." - George Boole          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

**Selamat! Anda telah menyelesaikan mata kuliah Logika Matematika.**
