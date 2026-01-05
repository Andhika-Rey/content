# Stack (Tumpukan)
**Persona:** Galih Hermawan, S.Kom., M.T.
**Mata Kuliah:** Algoritma dan Struktur Data 2
**Kode:** 01158
**SKS:** 4
**Semester:** 2
**Tanggal:** 2025-12-18
**Level:** Fundamental
**Keywords:** stack, LIFO, push, pop, peek, expression, backtracking

---

## 1. Pendahuluan

```
STACK - STRUKTUR DATA LIFO

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Stack adalah struktur data linear yang mengikuti prinsip              │
│  LIFO (Last In First Out)                                              │
│                                                                         │
│  ANALOGI DUNIA NYATA:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   Tumpukan Piring    Tumpukan Buku    Browser History           │   │
│  │                                                                  │   │
│  │      ┌─────┐           ┌─────┐        ┌───────────────┐         │   │
│  │      │ ═══ │ ← TOP     │█████│        │ Page 3 ← TOP │         │   │
│  │      │ ═══ │           │█████│        │ Page 2       │         │   │
│  │      │ ═══ │           │█████│        │ Page 1       │         │   │
│  │      └─────┘           └─────┘        └───────────────┘         │   │
│  │                                                                  │   │
│  │  Piring terakhir ditaruh = yang pertama diambil                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OPERASI UTAMA:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  push(x)  : Memasukkan elemen x ke TOP stack                   │   │
│  │  pop()    : Menghapus dan mengembalikan elemen TOP             │   │
│  │  peek()   : Melihat elemen TOP tanpa menghapus                 │   │
│  │  isEmpty(): Cek apakah stack kosong                            │   │
│  │  isFull() : Cek apakah stack penuh (untuk array)              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI OPERASI:                                                   │
│                                                                         │
│    PUSH(10)    PUSH(20)    PUSH(30)    POP()       POP()              │
│     ┌───┐       ┌───┐       ┌───┐      ┌───┐       ┌───┐              │
│     │   │       │   │       │30←│      │   │       │   │              │
│     │   │       │20←│       │20 │      │20←│       │   │              │
│     │10←│       │10 │       │10 │      │10 │       │10←│              │
│     └───┘       └───┘       └───┘      └───┘       └───┘              │
│      TOP         TOP         TOP        TOP         TOP               │
│                                        return 30   return 20          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Implementasi dengan Array

```
STACK MENGGUNAKAN ARRAY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR DATA:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  #define MAX_SIZE 100                                           │   │
│  │                                                                  │   │
│  │  typedef struct {                                               │   │
│  │      int data[MAX_SIZE];                                        │   │
│  │      int top;              // index elemen teratas             │   │
│  │  } Stack;                                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INISIALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void initStack(Stack *s) {                                     │   │
│  │      s->top = -1;    // stack kosong                           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI ARRAY:                                                     │
│                                                                         │
│   Index:  [0]    [1]    [2]    [3]    [4]   ...   [99]                │
│          ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┐                  │
│   data:  │ 10  │ 20  │ 30  │     │     │ ... │     │                  │
│          └─────┴─────┴─────┴─────┴─────┴─────┴─────┘                  │
│                         ↑                                              │
│                      top = 2                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Operasi Stack (Array)

```
OPERASI STACK - IMPLEMENTASI ARRAY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. isEmpty() dan isFull()                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int isEmpty(Stack *s) {                                        │   │
│  │      return s->top == -1;                                       │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  int isFull(Stack *s) {                                         │   │
│  │      return s->top == MAX_SIZE - 1;                             │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. PUSH                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void push(Stack *s, int value) {                               │   │
│  │      if (isFull(s)) {                                           │   │
│  │          printf("Stack Overflow!\n");                           │   │
│  │          return;                                                 │   │
│  │      }                                                          │   │
│  │      s->top++;                   // naikkan top                 │   │
│  │      s->data[s->top] = value;    // simpan di top              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. POP                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int pop(Stack *s) {                                            │   │
│  │      if (isEmpty(s)) {                                          │   │
│  │          printf("Stack Underflow!\n");                          │   │
│  │          return -1;    // atau error handling lain             │   │
│  │      }                                                          │   │
│  │      int value = s->data[s->top];   // ambil nilai             │   │
│  │      s->top--;                      // turunkan top            │   │
│  │      return value;                                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. PEEK                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int peek(Stack *s) {                                           │   │
│  │      if (isEmpty(s)) {                                          │   │
│  │          printf("Stack is empty!\n");                           │   │
│  │          return -1;                                             │   │
│  │      }                                                          │   │
│  │      return s->data[s->top];   // return tanpa hapus           │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPLEKSITAS: Semua operasi O(1)                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Implementasi dengan Linked List

```
STACK MENGGUNAKAN LINKED LIST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  STRUKTUR DATA:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  typedef struct Node {                                          │   │
│  │      int data;                                                  │   │
│  │      struct Node *next;                                         │   │
│  │  } Node;                                                        │   │
│  │                                                                  │   │
│  │  typedef struct {                                               │   │
│  │      Node *top;                                                 │   │
│  │  } Stack;                                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALISASI:                                                           │
│                                                                         │
│       top                                                               │
│        │                                                                │
│        ▼                                                                │
│      ┌────┬────┐   ┌────┬────┐   ┌────┬────┐                           │
│      │ 30 │  ●─┼──→│ 20 │  ●─┼──→│ 10 │NULL│                           │
│      └────┴────┘   └────┴────┘   └────┴────┘                           │
│                                                                         │
│  PUSH = insert di head (O(1))                                          │
│  POP = delete dari head (O(1))                                         │
│                                                                         │
│  KEUNTUNGAN:                                                            │
│  • Ukuran dinamis (tidak perlu MAX_SIZE)                               │
│  • Tidak ada overflow (selama ada memori)                              │
│                                                                         │
│  KEKURANGAN:                                                            │
│  • Overhead memory (pointer per node)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Operasi Stack (Linked List)

```
OPERASI STACK - IMPLEMENTASI LINKED LIST

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INISIALISASI:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void initStack(Stack *s) {                                     │   │
│  │      s->top = NULL;                                             │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  │  int isEmpty(Stack *s) {                                        │   │
│  │      return s->top == NULL;                                     │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PUSH (Insert at Head):                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  void push(Stack *s, int value) {                               │   │
│  │      Node *newNode = (Node*) malloc(sizeof(Node));             │   │
│  │      if (newNode == NULL) {                                     │   │
│  │          printf("Memory allocation failed!\n");                │   │
│  │          return;                                                 │   │
│  │      }                                                          │   │
│  │      newNode->data = value;                                     │   │
│  │      newNode->next = s->top;    // point ke top lama           │   │
│  │      s->top = newNode;          // update top                  │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POP (Delete from Head):                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int pop(Stack *s) {                                            │   │
│  │      if (isEmpty(s)) {                                          │   │
│  │          printf("Stack Underflow!\n");                          │   │
│  │          return -1;                                             │   │
│  │      }                                                          │   │
│  │      Node *temp = s->top;                                       │   │
│  │      int value = temp->data;                                    │   │
│  │      s->top = s->top->next;    // update top                   │   │
│  │      free(temp);               // dealokasi node               │   │
│  │      return value;                                              │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PEEK:                                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  int peek(Stack *s) {                                           │   │
│  │      if (isEmpty(s)) return -1;                                 │   │
│  │      return s->top->data;                                       │   │
│  │  }                                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Aplikasi: Balanced Parentheses

```
APLIKASI 1: CEK KURUNG SEIMBANG

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Cek apakah ekspresi memiliki kurung yang seimbang                     │
│  "({[]})" → VALID                                                      │
│  "([)]"   → INVALID                                                    │
│  "(()"    → INVALID                                                    │
│                                                                         │
│  ALGORITMA:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Jika karakter = kurung BUKA → PUSH ke stack                │   │
│  │  2. Jika karakter = kurung TUTUP:                              │   │
│  │     - Jika stack kosong → INVALID                              │   │
│  │     - POP dari stack                                            │   │
│  │     - Jika tidak cocok → INVALID                               │   │
│  │  3. Di akhir, jika stack kosong → VALID                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: "({[]})"                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Char   Action       Stack                                      │   │
│  │  ────────────────────────────                                   │   │
│  │  '('    PUSH         [(]                                        │   │
│  │  '{'    PUSH         [(, {]                                     │   │
│  │  '['    PUSH         [(, {, []                                  │   │
│  │  ']'    POP '['      [(, {]       ← '[' matches ']' ✓          │   │
│  │  '}'    POP '{'      [(]          ← '{' matches '}' ✓          │   │
│  │  ')'    POP '('      []           ← '(' matches ')' ✓          │   │
│  │                                                                  │   │
│  │  Stack kosong → VALID ✓                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IMPLEMENTASI:                                                          │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  int isBalanced(char *expr) {                                          │
│      Stack s; initStack(&s);                                           │
│                                                                         │
│      for (int i = 0; expr[i] != '\0'; i++) {                           │
│          if (expr[i] == '(' || expr[i] == '{' || expr[i] == '[') {    │
│              push(&s, expr[i]);                                        │
│          }                                                              │
│          else if (expr[i] == ')' || expr[i] == '}' || expr[i]==']') { │
│              if (isEmpty(&s)) return 0;                                │
│              char top = pop(&s);                                       │
│              if (!isMatch(top, expr[i])) return 0;                     │
│          }                                                              │
│      }                                                                 │
│      return isEmpty(&s);                                               │
│  }                                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Aplikasi: Infix to Postfix

```
APLIKASI 2: KONVERSI INFIX KE POSTFIX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NOTASI EKSPRESI:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  INFIX:    A + B * C      (operator di antara operand)         │   │
│  │  PREFIX:   + A * B C      (operator sebelum operand)           │   │
│  │  POSTFIX:  A B C * +      (operator setelah operand)           │   │
│  │                                                                  │   │
│  │  Postfix mudah dievaluasi dengan stack!                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PRIORITAS OPERATOR:                                                    │
│     ^         : 3 (tertinggi)                                          │
│     * /       : 2                                                       │
│     + -       : 1 (terendah)                                            │
│                                                                         │
│  ALGORITMA SHUNTING YARD:                                               │
│  ─────────────────────────────────────────────────────────────────     │
│  1. Jika OPERAND → langsung ke output                                  │
│  2. Jika '(' → PUSH ke stack                                           │
│  3. Jika ')' → POP sampai '(' (buang '(')                              │
│  4. Jika OPERATOR:                                                      │
│     - POP operator dengan prioritas >= operator ini ke output          │
│     - PUSH operator ini                                                 │
│  5. Di akhir, POP semua operator ke output                             │
│                                                                         │
│  CONTOH: A + B * C → A B C * +                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Token   Action          Stack     Output                       │   │
│  │  ─────────────────────────────────────────────                  │   │
│  │  A       output          []        A                            │   │
│  │  +       push            [+]       A                            │   │
│  │  B       output          [+]       A B                          │   │
│  │  *       push (pri > +)  [+, *]    A B                          │   │
│  │  C       output          [+, *]    A B C                        │   │
│  │  END     pop all         []        A B C * +                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: (A + B) * C → A B + C *                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Token   Action          Stack     Output                       │   │
│  │  ─────────────────────────────────────────────                  │   │
│  │  (       push            [(]       -                            │   │
│  │  A       output          [(]       A                            │   │
│  │  +       push            [(, +]    A                            │   │
│  │  B       output          [(, +]    A B                          │   │
│  │  )       pop until (     []        A B +                        │   │
│  │  *       push            [*]       A B +                        │   │
│  │  C       output          [*]       A B + C                      │   │
│  │  END     pop all         []        A B + C *                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Aplikasi: Postfix Evaluation

```
APLIKASI 3: EVALUASI POSTFIX

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITMA:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Jika OPERAND → PUSH ke stack                                │   │
│  │  2. Jika OPERATOR:                                              │   │
│  │     - POP dua operand (b = pop, a = pop)                       │   │
│  │     - Hitung: result = a OPERATOR b                            │   │
│  │     - PUSH result ke stack                                      │   │
│  │  3. Hasil akhir = top of stack                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: "2 3 4 * +" = 2 + (3 * 4) = 14                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Token   Action              Stack                              │   │
│  │  ──────────────────────────────────────                         │   │
│  │  2       push                [2]                                │   │
│  │  3       push                [2, 3]                             │   │
│  │  4       push                [2, 3, 4]                          │   │
│  │  *       pop 4,3 → 3*4=12    [2, 12]                            │   │
│  │  +       pop 12,2 → 2+12=14  [14]                               │   │
│  │                                                                  │   │
│  │  Hasil: 14 ✓                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IMPLEMENTASI:                                                          │
│  ─────────────────────────────────────────────────────────────────     │
│                                                                         │
│  int evaluatePostfix(char *expr) {                                     │
│      Stack s; initStack(&s);                                           │
│                                                                         │
│      for (int i = 0; expr[i] != '\0'; i++) {                           │
│          if (isdigit(expr[i])) {                                       │
│              push(&s, expr[i] - '0');                                  │
│          }                                                              │
│          else if (isOperator(expr[i])) {                               │
│              int b = pop(&s);                                          │
│              int a = pop(&s);                                          │
│              int result = applyOp(a, b, expr[i]);                      │
│              push(&s, result);                                         │
│          }                                                              │
│      }                                                                 │
│      return pop(&s);                                                   │
│  }                                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Aplikasi Lain

```
APLIKASI LAIN STACK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. FUNCTION CALL STACK (REKURSI)                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  factorial(3)                                                   │   │
│  │    → factorial(2)                                               │   │
│  │       → factorial(1)                                            │   │
│  │          → return 1                                             │   │
│  │       → return 2 * 1 = 2                                        │   │
│  │    → return 3 * 2 = 6                                           │   │
│  │                                                                  │   │
│  │  Stack: [factorial(3)] → [factorial(3), factorial(2)] → ...    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. UNDO/REDO                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Undo Stack: [action1, action2, action3]                        │   │
│  │  Redo Stack: []                                                 │   │
│  │                                                                  │   │
│  │  User clicks UNDO:                                              │   │
│  │  → pop action3 dari undo stack                                  │   │
│  │  → push action3 ke redo stack                                   │   │
│  │  → reverse action3                                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. BROWSER BACK/FORWARD                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Back Stack:    [google, youtube, github]                       │   │
│  │  Forward Stack: []                                              │   │
│  │  Current:       stackoverflow                                    │   │
│  │                                                                  │   │
│  │  User clicks BACK:                                              │   │
│  │  → push current ke forward stack                                │   │
│  │  → pop dari back stack → jadi current                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. DFS (Depth First Search)                                            │
│  5. Backtracking (maze, sudoku solver)                                  │
│  6. Syntax parsing (compiler)                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. STACK                                                               │
│     • Struktur LIFO (Last In First Out)                               │
│     • Operasi: push, pop, peek, isEmpty                               │
│                                                                         │
│  2. IMPLEMENTASI                                                        │
│     ┌─────────────────────────┬────────────────────────┐              │
│     │        ARRAY            │     LINKED LIST        │              │
│     ├─────────────────────────┼────────────────────────┤              │
│     │ Ukuran tetap            │ Ukuran dinamis        │              │
│     │ Akses O(1)              │ Akses O(1)             │              │
│     │ Ada overflow            │ Tidak ada overflow    │              │
│     │ Cache friendly          │ Overhead pointer      │              │
│     └─────────────────────────┴────────────────────────┘              │
│                                                                         │
│  3. KOMPLEKSITAS                                                        │
│     │ Semua operasi: O(1)                                             │
│                                                                         │
│  4. APLIKASI                                                            │
│     • Balanced parentheses                                             │
│     • Infix to postfix conversion                                      │
│     • Postfix evaluation                                               │
│     • Function call (rekursi)                                          │
│     • Undo/Redo                                                        │
│     • Browser history                                                  │
│     • DFS, Backtracking                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Latihan

```
LATIHAN

1. Implementasikan stack menggunakan array dengan operasi:
   push, pop, peek, isEmpty, isFull, display

2. Implementasikan stack menggunakan linked list.

3. Tulis program untuk mengecek apakah string "{[()]}"
   memiliki kurung seimbang.

4. Konversi infix ke postfix:
   a. A * B + C
   b. (A + B) * (C - D)
   c. A + B * C / D - E

5. Evaluasi ekspresi postfix:
   a. 5 3 2 * +
   b. 2 3 + 4 *
   c. 5 1 2 + 4 * + 3 -

6. Implementasikan program Undo/Redo sederhana untuk
   text editor menggunakan dua stack.

7. Tulis fungsi untuk membalik string menggunakan stack.

8. Implementasikan DFS untuk graph menggunakan stack
   (bukan rekursi).
```

---

## 12. Referensi

1. Cormen, T. H. et al. (2009). *Introduction to Algorithms*. MIT Press.
2. Sedgewick, R. (2011). *Algorithms in C*. Addison-Wesley.
3. Weiss, M. A. (2014). *Data Structures and Algorithm Analysis in C*. Pearson.

---

## 13. Topik Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Queue (Antrian) dan Deque**
- Konsep FIFO (First In First Out)
- Implementasi dengan array (circular) dan linked list
- Operasi: enqueue, dequeue, front, rear
- Variasi: Deque, Priority Queue
