# Pengantar Python untuk Data Science
**Persona:** Dr. Budi Hartono, S.Kom., M.Kom., Ph.D.
**Mata Kuliah:** Pemrograman Dasar Sains Data
**Kode:** 01056
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Beginner to Intermediate
**Keywords:** Python, programming, syntax, variables, data types, operators, input/output

---

## 1. Mengapa Python untuk Data Science?

```
WHY PYTHON FOR DATA SCIENCE?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Python adalah bahasa pemrograman #1 untuk Data Science.              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEUNGGULAN PYTHON:                                                    │
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐         │
│  │   EASY TO       │  │   RICH          │  │   LARGE         │         │
│  │   LEARN         │  │   ECOSYSTEM     │  │   COMMUNITY     │         │
│  │                 │  │                 │  │                 │         │
│  │ Sintaks mudah   │  │ NumPy, Pandas   │  │ Stack Overflow  │         │
│  │ dibaca seperti  │  │ Matplotlib      │  │ GitHub, Kaggle  │         │
│  │ bahasa Inggris  │  │ Scikit-learn    │  │ Tutorials       │         │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘         │
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐         │
│  │   VERSATILE     │  │   FREE &        │  │   INDUSTRY      │         │
│  │                 │  │   OPEN SOURCE   │  │   STANDARD      │         │
│  │                 │  │                 │  │                 │         │
│  │ Web, Desktop,   │  │ Gratis, banyak  │  │ Google, Meta,   │         │
│  │ ML, Automation  │  │ kontributor     │  │ Netflix, etc.   │         │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DATA SCIENCE ECOSYSTEM:                                               │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  DATA MANIPULATION    VISUALIZATION      MACHINE LEARNING        │ │
│  │  ────────────────     ─────────────      ────────────────        │ │
│  │  • NumPy              • Matplotlib       • Scikit-learn          │ │
│  │  • Pandas             • Seaborn          • TensorFlow            │ │
│  │  • SciPy              • Plotly           • PyTorch               │ │
│  │                                                                    │ │
│  │  DEEP LEARNING        BIG DATA           NOTEBOOKS               │ │
│  │  ────────────         ────────           ─────────               │ │
│  │  • Keras              • PySpark          • Jupyter               │ │
│  │  • PyTorch            • Dask             • Google Colab          │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Instalasi dan Setup

```
PYTHON SETUP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OPTION 1: ANACONDA (Recommended)                                      │
│  ────────────────────────────────                                      │
│                                                                         │
│  1. Download dari: https://www.anaconda.com/download                  │
│  2. Install (include Jupyter, NumPy, Pandas, etc.)                    │
│  3. Open Anaconda Navigator atau terminal                             │
│                                                                         │
│  # Check version                                                       │
│  python --version                                                      │
│  conda --version                                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OPTION 2: PYTHON + PIP                                                │
│  ─────────────────────────                                             │
│                                                                         │
│  1. Download dari: https://www.python.org/downloads                   │
│  2. Install packages dengan pip:                                      │
│                                                                         │
│  pip install numpy pandas matplotlib seaborn scikit-learn jupyter     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OPTION 3: GOOGLE COLAB (Cloud)                                        │
│  ──────────────────────────────                                        │
│                                                                         │
│  1. Buka: https://colab.research.google.com                           │
│  2. Login dengan Google account                                       │
│  3. Semua library sudah terinstall!                                   │
│  4. Free GPU/TPU untuk training                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IDE OPTIONS:                                                          │
│                                                                         │
│  • VS Code (free, extensible)                                         │
│  • PyCharm (powerful, IDE complete)                                   │
│  • Jupyter Notebook (interactive, great for EDA)                     │
│  • Spyder (included in Anaconda)                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Hello World & Basics

```python
# PYTHON BASICS

# ═══════════════════════════════════════════════════════════════════
# HELLO WORLD
# ═══════════════════════════════════════════════════════════════════
print("Hello, World!")
print("Selamat datang di Python untuk Data Science!")

# ═══════════════════════════════════════════════════════════════════
# COMMENTS
# ═══════════════════════════════════════════════════════════════════
# This is a single-line comment

"""
This is a
multi-line comment
or docstring
"""

# ═══════════════════════════════════════════════════════════════════
# PRINT FUNCTION
# ═══════════════════════════════════════════════════════════════════
print("Hello")                          # Basic print
print("Hello", "World")                 # Multiple arguments
print("Hello", "World", sep="-")        # Custom separator: Hello-World
print("Line1", end=" ")                 # Custom end (no newline)
print("Line2")                          # Output: Line1 Line2

# ═══════════════════════════════════════════════════════════════════
# INDENTATION (VERY IMPORTANT!)
# ═══════════════════════════════════════════════════════════════════
# Python uses indentation (4 spaces) instead of braces {}

if True:
    print("This is indented")           # Correct
    print("Still inside if")            # Also correct

# print("Wrong indentation")  # IndentationError!
```

---

## 4. Variables & Data Types

```python
# VARIABLES AND DATA TYPES

# ═══════════════════════════════════════════════════════════════════
# VARIABLES
# ═══════════════════════════════════════════════════════════════════
# Python is dynamically typed - no need to declare type

# Variable assignment
x = 10
name = "Alice"
price = 99.99
is_active = True

# Multiple assignment
a, b, c = 1, 2, 3
x = y = z = 0

# ═══════════════════════════════════════════════════════════════════
# BASIC DATA TYPES
# ═══════════════════════════════════════════════════════════════════

# 1. Integer (int) - whole numbers
age = 25
population = 1000000
negative = -42

print(type(age))      # <class 'int'>

# 2. Float - decimal numbers
height = 1.75
temperature = -3.14
scientific = 2.5e6    # 2,500,000

print(type(height))   # <class 'float'>

# 3. String (str) - text
name = "Python"
greeting = 'Hello'
multiline = """This is
a multiline
string"""

print(type(name))     # <class 'str'>

# 4. Boolean (bool) - True/False
is_valid = True
has_data = False

print(type(is_valid)) # <class 'bool'>

# 5. None - represents absence of value
result = None
print(type(result))   # <class 'NoneType'>

# ═══════════════════════════════════════════════════════════════════
# TYPE CHECKING & CONVERSION
# ═══════════════════════════════════════════════════════════════════
x = 10
print(type(x))        # Check type

# Type conversion (casting)
a = int("42")         # String to int: 42
b = float("3.14")     # String to float: 3.14
c = str(100)          # Int to string: "100"
d = bool(1)           # Int to bool: True
e = bool(0)           # Int to bool: False
```

---

## 5. Operators

```
OPERATORS IN PYTHON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ARITHMETIC OPERATORS                                               │
│  ───────────────────────                                               │
│                                                                         │
│  ┌──────────┬──────────────────────────────────────────────────────┐   │
│  │ Operator │ Description           │ Example      │ Result       │   │
│  ├──────────┼──────────────────────────────────────────────────────┤   │
│  │    +     │ Addition              │ 10 + 3       │ 13           │   │
│  │    -     │ Subtraction           │ 10 - 3       │ 7            │   │
│  │    *     │ Multiplication        │ 10 * 3       │ 30           │   │
│  │    /     │ Division (float)      │ 10 / 3       │ 3.333...     │   │
│  │    //    │ Floor Division        │ 10 // 3      │ 3            │   │
│  │    %     │ Modulus (remainder)   │ 10 % 3       │ 1            │   │
│  │    **    │ Exponentiation        │ 10 ** 3      │ 1000         │   │
│  └──────────┴──────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. COMPARISON OPERATORS                                               │
│  ───────────────────────                                               │
│                                                                         │
│  ┌──────────┬──────────────────────────────────────────────────────┐   │
│  │ Operator │ Description           │ Example      │ Result       │   │
│  ├──────────┼──────────────────────────────────────────────────────┤   │
│  │    ==    │ Equal                 │ 5 == 5       │ True         │   │
│  │    !=    │ Not equal             │ 5 != 3       │ True         │   │
│  │    >     │ Greater than          │ 5 > 3        │ True         │   │
│  │    <     │ Less than             │ 5 < 3        │ False        │   │
│  │    >=    │ Greater or equal      │ 5 >= 5       │ True         │   │
│  │    <=    │ Less or equal         │ 5 <= 3       │ False        │   │
│  └──────────┴──────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. LOGICAL OPERATORS                                                  │
│  ───────────────────                                                   │
│                                                                         │
│  ┌──────────┬──────────────────────────────────────────────────────┐   │
│  │ Operator │ Description           │ Example                     │   │
│  ├──────────┼──────────────────────────────────────────────────────┤   │
│  │   and    │ Both must be True     │ True and False → False     │   │
│  │   or     │ At least one True     │ True or False  → True      │   │
│  │   not    │ Negation              │ not True       → False     │   │
│  └──────────┴──────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. ASSIGNMENT OPERATORS                                               │
│  ───────────────────────                                               │
│                                                                         │
│  x = 10      │  x += 5  → x = 15    │  x -= 3  → x = 7              │
│  x *= 2  → x = 20   │  x /= 4  → x = 2.5   │  x //= 2 → x = 5      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Strings

```python
# STRING OPERATIONS

# ═══════════════════════════════════════════════════════════════════
# STRING CREATION
# ═══════════════════════════════════════════════════════════════════
s1 = "Hello, World!"
s2 = 'Python'
s3 = """Multi-line
string"""

# ═══════════════════════════════════════════════════════════════════
# STRING INDEXING & SLICING
# ═══════════════════════════════════════════════════════════════════
text = "Python"
#       P  y  t  h  o  n
#       0  1  2  3  4  5   (positive index)
#      -6 -5 -4 -3 -2 -1   (negative index)

print(text[0])       # P (first character)
print(text[-1])      # n (last character)
print(text[0:3])     # Pyt (slice from 0 to 2)
print(text[2:])      # thon (from index 2 to end)
print(text[:3])      # Pyt (from start to index 2)
print(text[::2])     # Pto (every 2nd character)
print(text[::-1])    # nohtyP (reverse)

# ═══════════════════════════════════════════════════════════════════
# STRING METHODS
# ═══════════════════════════════════════════════════════════════════
text = "  Hello, World!  "

# Case methods
print(text.upper())       # "  HELLO, WORLD!  "
print(text.lower())       # "  hello, world!  "
print(text.title())       # "  Hello, World!  "
print(text.capitalize())  # "  hello, world!  "

# Whitespace
print(text.strip())       # "Hello, World!" (remove leading/trailing spaces)
print(text.lstrip())      # "Hello, World!  " (left strip)
print(text.rstrip())      # "  Hello, World!" (right strip)

# Search & Replace
print(text.find("World")) # 9 (index where found)
print(text.replace("World", "Python"))  # "  Hello, Python!  "

# Split & Join
sentence = "apple,banana,cherry"
fruits = sentence.split(",")      # ['apple', 'banana', 'cherry']
print("-".join(fruits))           # "apple-banana-cherry"

# Check methods
print("hello".isalpha())    # True (only letters)
print("123".isdigit())      # True (only digits)
print("hello123".isalnum()) # True (letters and digits)

# ═══════════════════════════════════════════════════════════════════
# STRING FORMATTING
# ═══════════════════════════════════════════════════════════════════
name = "Alice"
age = 25
gpa = 3.856

# Method 1: f-strings (Recommended - Python 3.6+)
print(f"Name: {name}, Age: {age}")
print(f"GPA: {gpa:.2f}")          # Format to 2 decimal places

# Method 2: format() method
print("Name: {}, Age: {}".format(name, age))
print("Name: {n}, Age: {a}".format(n=name, a=age))

# Method 3: %-formatting (old style)
print("Name: %s, Age: %d" % (name, age))
print("GPA: %.2f" % gpa)

# ═══════════════════════════════════════════════════════════════════
# STRING CONCATENATION
# ═══════════════════════════════════════════════════════════════════
first = "Hello"
second = "World"

# Using +
full = first + " " + second    # "Hello World"

# Using join (more efficient for multiple strings)
words = ["Hello", "World", "Python"]
result = " ".join(words)       # "Hello World Python"
```

---

## 7. Input and Output

```python
# INPUT AND OUTPUT

# ═══════════════════════════════════════════════════════════════════
# USER INPUT
# ═══════════════════════════════════════════════════════════════════
# input() always returns a string!

name = input("Enter your name: ")
print(f"Hello, {name}!")

# Converting input to number
age = int(input("Enter your age: "))
height = float(input("Enter your height: "))

print(f"You are {age} years old and {height}m tall.")

# ═══════════════════════════════════════════════════════════════════
# MULTIPLE INPUTS
# ═══════════════════════════════════════════════════════════════════
# Input: "1 2 3"
numbers = input("Enter three numbers: ").split()
a, b, c = map(int, numbers)
print(f"Sum: {a + b + c}")

# ═══════════════════════════════════════════════════════════════════
# FORMATTED OUTPUT
# ═══════════════════════════════════════════════════════════════════
# Alignment and padding
name = "Alice"
score = 95.5

print(f"{'Name':<10} {'Score':>10}")   # Left and right align
print(f"{name:<10} {score:>10.2f}")    # "Alice           95.50"

# Number formatting
big_num = 1234567890
print(f"{big_num:,}")           # "1,234,567,890" (thousands separator)
print(f"{big_num:_}")           # "1_234_567_890" (underscore separator)

# Percentage
rate = 0.856
print(f"Rate: {rate:.1%}")      # "Rate: 85.6%"

# Binary, Octal, Hex
num = 255
print(f"Binary: {num:b}")       # "11111111"
print(f"Octal: {num:o}")        # "377"
print(f"Hex: {num:x}")          # "ff"

# ═══════════════════════════════════════════════════════════════════
# FILE I/O BASICS (Preview)
# ═══════════════════════════════════════════════════════════════════
# Writing to file
with open("output.txt", "w") as f:
    f.write("Hello, World!\n")
    f.write("Python is great!")

# Reading from file
with open("output.txt", "r") as f:
    content = f.read()
    print(content)
```

---

## 8. Python Zen

```
THE ZEN OF PYTHON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Ketik di Python: import this                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  "Beautiful is better than ugly."                                      │
│  "Explicit is better than implicit."                                   │
│  "Simple is better than complex."                                      │
│  "Complex is better than complicated."                                 │
│  "Flat is better than nested."                                         │
│  "Sparse is better than dense."                                        │
│  "Readability counts."                                                 │
│  "Special cases aren't special enough to break the rules."            │
│  "Although practicality beats purity."                                │
│  "Errors should never pass silently."                                 │
│  "Unless explicitly silenced."                                         │
│  "In the face of ambiguity, refuse the temptation to guess."         │
│  "There should be one-- and preferably only one --obvious way to do it"│
│  "Although that way may not be obvious at first unless you're Dutch." │
│  "Now is better than never."                                           │
│  "Although never is often better than *right* now."                   │
│  "If the implementation is hard to explain, it's a bad idea."         │
│  "If the implementation is easy to explain, it may be a good idea."   │
│  "Namespaces are one honking great idea -- let's do more of those!"   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEY TAKEAWAYS:                                                        │
│                                                                         │
│  ✓ Write readable code                                                │
│  ✓ Keep it simple                                                     │
│  ✓ Be explicit about intent                                           │
│  ✓ Follow conventions (PEP 8)                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. PEP 8 Style Guide

```
PEP 8 - PYTHON STYLE GUIDE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NAMING CONVENTIONS:                                                   │
│  ───────────────────                                                   │
│                                                                         │
│  Variables/Functions:  snake_case                                      │
│  Classes:              PascalCase (CapWords)                          │
│  Constants:            UPPER_SNAKE_CASE                               │
│  Private:              _single_leading_underscore                     │
│  Protected:            __double_leading_underscore                    │
│                                                                         │
│  # Good                                                                │
│  user_name = "Alice"                                                   │
│  total_count = 100                                                     │
│  MAX_SIZE = 1000                                                       │
│                                                                         │
│  class DataProcessor:                                                  │
│      def process_data(self):                                          │
│          pass                                                          │
│                                                                         │
│  # Bad                                                                 │
│  userName = "Alice"          # camelCase not preferred                │
│  TotalCount = 100            # PascalCase for variable                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INDENTATION & SPACING:                                                │
│  ──────────────────────                                                │
│                                                                         │
│  • Use 4 spaces per indentation level (not tabs)                      │
│  • Limit lines to 79 characters (or 99 in some teams)                │
│  • Use blank lines to separate functions and classes                  │
│  • Put spaces around operators: x = 1 + 2                             │
│                                                                         │
│  # Good                                                                │
│  x = 1 + 2                                                             │
│  my_list = [1, 2, 3]                                                   │
│  result = function(arg1, arg2)                                        │
│                                                                         │
│  # Bad                                                                 │
│  x=1+2                                                                 │
│  my_list=[1,2,3]                                                       │
│  result=function(arg1,arg2)                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IMPORTS:                                                              │
│  ────────                                                              │
│                                                                         │
│  # Good - separate lines                                              │
│  import os                                                             │
│  import sys                                                            │
│  from collections import defaultdict                                  │
│                                                                         │
│  # Bad - multiple on one line                                         │
│  import os, sys                                                        │
│                                                                         │
│  # Order: standard library, third-party, local                        │
│  import os                    # Standard library                      │
│  import numpy as np           # Third-party                           │
│  from my_module import func   # Local                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Variables and Operators

```
SOAL:

1. Buat program yang:
   - Menyimpan nama, umur, dan tinggi badan dalam variabel
   - Menampilkan semua informasi dengan format yang rapi

2. Buat program kalkulator sederhana:
   - Input 2 angka dari user
   - Tampilkan hasil penjumlahan, pengurangan, perkalian, dan pembagian

3. Hitung BMI (Body Mass Index):
   - Input: berat (kg) dan tinggi (m)
   - BMI = berat / (tinggi^2)
   - Tampilkan BMI dengan 2 desimal

4. Konversi suhu:
   - Input: suhu dalam Celsius
   - Konversi ke Fahrenheit: F = (C × 9/5) + 32
   - Konversi ke Kelvin: K = C + 273.15
```

### Latihan 2: String Manipulation

```
SOAL:

1. Input nama lengkap, pisahkan menjadi first name dan last name
2. Buat fungsi yang menghitung jumlah huruf vokal dalam string
3. Reverse sebuah string tanpa menggunakan [::-1]
4. Input kalimat, ubah setiap kata menjadi Title Case
```

---

## 11. Rangkuman

```
RINGKASAN PENGANTAR PYTHON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. WHY PYTHON                                                         │
│     • Simple syntax, large ecosystem                                  │
│     • Industry standard for Data Science                              │
│                                                                         │
│  2. SETUP                                                              │
│     • Anaconda (recommended)                                          │
│     • Google Colab (cloud)                                            │
│                                                                         │
│  3. BASICS                                                             │
│     • print(), comments, indentation                                  │
│     • Variables (no type declaration)                                 │
│                                                                         │
│  4. DATA TYPES                                                         │
│     • int, float, str, bool, None                                    │
│     • type() for checking, casting for conversion                    │
│                                                                         │
│  5. OPERATORS                                                          │
│     • Arithmetic: + - * / // % **                                    │
│     • Comparison: == != > < >= <=                                    │
│     • Logical: and or not                                            │
│                                                                         │
│  6. STRINGS                                                            │
│     • Indexing: s[0], s[-1]                                          │
│     • Slicing: s[start:end:step]                                     │
│     • Methods: upper(), lower(), split(), join()                     │
│     • f-strings for formatting                                        │
│                                                                         │
│  7. INPUT/OUTPUT                                                       │
│     • input() returns string                                          │
│     • print() with f-strings                                          │
│                                                                         │
│  8. STYLE                                                              │
│     • PEP 8 conventions                                               │
│     • snake_case for variables                                        │
│     • Readable, explicit code                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Referensi

1. Python Official Documentation: https://docs.python.org/3/
2. PEP 8 Style Guide: https://peps.python.org/pep-0008/
3. W3Schools Python Tutorial: https://www.w3schools.com/python/

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Data Structures: List, Tuple, Dictionary, Set**
- List operations and methods
- Tuple immutability
- Dictionary key-value pairs
- Set operations
