# Control Flow: Conditional & Loops
**Persona:** Dr. Budi Hartono, S.Kom., M.Kom., Ph.D.
**Mata Kuliah:** Pemrograman Dasar Sains Data
**Kode:** 01056
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Beginner to Intermediate
**Keywords:** if, elif, else, for loop, while loop, break, continue, conditional, iteration

---

## 1. Overview Control Flow

```
CONTROL FLOW IN PYTHON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Control flow menentukan URUTAN eksekusi statement dalam program.     │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │           ┌───────────────┐                                     │   │
│  │           │   START       │                                     │   │
│  │           └───────┬───────┘                                     │   │
│  │                   │                                             │   │
│  │           ┌───────▼───────┐                                     │   │
│  │           │  SEQUENTIAL   │  ← Default: line by line           │   │
│  │           └───────┬───────┘                                     │   │
│  │                   │                                             │   │
│  │      ┌────────────┼────────────┐                               │   │
│  │      │            │            │                               │   │
│  │  ┌───▼───┐   ┌────▼────┐   ┌───▼───┐                          │   │
│  │  │ IF    │   │  FOR    │   │ WHILE │                          │   │
│  │  │ ELSE  │   │  LOOP   │   │ LOOP  │                          │   │
│  │  │       │   │         │   │       │                          │   │
│  │  │Branch │   │Iterate  │   │Repeat │                          │   │
│  │  │based  │   │over     │   │while  │                          │   │
│  │  │on     │   │sequence │   │condi- │                          │   │
│  │  │condi- │   │         │   │tion   │                          │   │
│  │  │tion   │   │         │   │true   │                          │   │
│  │  └───────┘   └─────────┘   └───────┘                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Conditional Statements

```python
# CONDITIONAL STATEMENTS: if, elif, else

# ═══════════════════════════════════════════════════════════════════
# BASIC IF STATEMENT
# ═══════════════════════════════════════════════════════════════════
age = 18

if age >= 18:
    print("You are an adult")
    
# ═══════════════════════════════════════════════════════════════════
# IF-ELSE
# ═══════════════════════════════════════════════════════════════════
age = 15

if age >= 18:
    print("You are an adult")
else:
    print("You are a minor")

# ═══════════════════════════════════════════════════════════════════
# IF-ELIF-ELSE
# ═══════════════════════════════════════════════════════════════════
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
elif score >= 60:
    grade = "D"
else:
    grade = "F"

print(f"Grade: {grade}")    # Grade: B

# ═══════════════════════════════════════════════════════════════════
# NESTED IF
# ═══════════════════════════════════════════════════════════════════
age = 25
has_license = True

if age >= 18:
    if has_license:
        print("You can drive")
    else:
        print("You need a license")
else:
    print("You are too young to drive")

# ═══════════════════════════════════════════════════════════════════
# MULTIPLE CONDITIONS
# ═══════════════════════════════════════════════════════════════════
# Using 'and' - both must be True
age = 25
income = 50000

if age >= 21 and income >= 30000:
    print("Eligible for credit card")

# Using 'or' - at least one must be True
is_student = True
is_senior = False

if is_student or is_senior:
    print("Discount available")

# Using 'not' - negation
is_banned = False

if not is_banned:
    print("Access granted")

# Combined
if (age >= 18 and income >= 30000) or is_student:
    print("Special offer available")
```

---

## 3. Conditional Flowchart

```
CONDITIONAL FLOW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  IF-ELSE:                                                              │
│                                                                         │
│              ┌─────────────┐                                           │
│              │  condition  │                                           │
│              └──────┬──────┘                                           │
│                     │                                                  │
│           ┌────────┴────────┐                                         │
│           │                 │                                         │
│       True│             False│                                        │
│           ▼                 ▼                                         │
│     ┌───────────┐     ┌───────────┐                                   │
│     │ if block  │     │else block │                                   │
│     └─────┬─────┘     └─────┬─────┘                                   │
│           │                 │                                         │
│           └────────┬────────┘                                         │
│                    ▼                                                  │
│             ┌────────────┐                                            │
│             │ continue   │                                            │
│             └────────────┘                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  IF-ELIF-ELSE:                                                         │
│                                                                         │
│              ┌─────────────┐                                           │
│              │ condition1  │                                           │
│              └──────┬──────┘                                           │
│            True┌────┴────┐False                                       │
│                │         │                                            │
│          ┌─────▼─────┐   ▼                                            │
│          │ if block  │ ┌─────────────┐                                │
│          └───────────┘ │ condition2  │                                │
│                        └──────┬──────┘                                │
│                      True┌────┴────┐False                             │
│                          │         │                                  │
│                    ┌─────▼─────┐   ▼                                  │
│                    │elif block │ ┌───────────┐                        │
│                    └───────────┘ │else block │                        │
│                                  └───────────┘                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Ternary Operator

```python
# TERNARY OPERATOR (Conditional Expression)

# Syntax: value_if_true if condition else value_if_false

# ═══════════════════════════════════════════════════════════════════
# BASIC USAGE
# ═══════════════════════════════════════════════════════════════════
age = 20

# Traditional if-else
if age >= 18:
    status = "adult"
else:
    status = "minor"

# Ternary operator (same result)
status = "adult" if age >= 18 else "minor"

print(status)    # "adult"

# ═══════════════════════════════════════════════════════════════════
# EXAMPLES
# ═══════════════════════════════════════════════════════════════════
# Max of two numbers
a, b = 10, 20
max_val = a if a > b else b    # 20

# Absolute value
x = -5
abs_val = x if x >= 0 else -x  # 5

# Even or odd
num = 7
parity = "even" if num % 2 == 0 else "odd"

# Pass or fail
score = 75
result = "Pass" if score >= 60 else "Fail"

# ═══════════════════════════════════════════════════════════════════
# NESTED TERNARY (use sparingly!)
# ═══════════════════════════════════════════════════════════════════
score = 85
grade = "A" if score >= 90 else "B" if score >= 80 else "C" if score >= 70 else "F"

# Better: use regular if-elif for complex conditions
```

---

## 5. For Loop

```python
# FOR LOOP - Iterate over a sequence

# ═══════════════════════════════════════════════════════════════════
# BASIC FOR LOOP
# ═══════════════════════════════════════════════════════════════════
# Iterate over list
fruits = ["apple", "banana", "cherry"]

for fruit in fruits:
    print(fruit)
# Output:
# apple
# banana
# cherry

# Iterate over string
for char in "Python":
    print(char)

# Iterate over range
for i in range(5):       # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6):    # 1, 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2): # 0, 2, 4, 6, 8 (step 2)
    print(i)

for i in range(5, 0, -1): # 5, 4, 3, 2, 1 (reverse)
    print(i)

# ═══════════════════════════════════════════════════════════════════
# ENUMERATE - Get index and value
# ═══════════════════════════════════════════════════════════════════
fruits = ["apple", "banana", "cherry"]

for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")
# Output:
# 0: apple
# 1: banana
# 2: cherry

# Start index from 1
for index, fruit in enumerate(fruits, start=1):
    print(f"{index}: {fruit}")

# ═══════════════════════════════════════════════════════════════════
# ZIP - Iterate over multiple sequences
# ═══════════════════════════════════════════════════════════════════
names = ["Alice", "Bob", "Charlie"]
ages = [25, 30, 35]

for name, age in zip(names, ages):
    print(f"{name} is {age} years old")

# With three or more
scores = [85, 90, 78]
for name, age, score in zip(names, ages, scores):
    print(f"{name}, {age}, scored {score}")

# ═══════════════════════════════════════════════════════════════════
# ITERATING DICTIONARIES
# ═══════════════════════════════════════════════════════════════════
student = {"name": "Alice", "age": 21, "major": "DS"}

# Keys
for key in student:
    print(key)

# Values
for value in student.values():
    print(value)

# Key-value pairs
for key, value in student.items():
    print(f"{key}: {value}")

# ═══════════════════════════════════════════════════════════════════
# NESTED LOOPS
# ═══════════════════════════════════════════════════════════════════
# Multiplication table
for i in range(1, 4):
    for j in range(1, 4):
        print(f"{i} x {j} = {i*j}")
    print("---")

# Iterate 2D list (matrix)
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

for row in matrix:
    for item in row:
        print(item, end=" ")
    print()
# Output:
# 1 2 3
# 4 5 6
# 7 8 9
```

---

## 6. While Loop

```python
# WHILE LOOP - Repeat while condition is True

# ═══════════════════════════════════════════════════════════════════
# BASIC WHILE LOOP
# ═══════════════════════════════════════════════════════════════════
count = 0

while count < 5:
    print(count)
    count += 1     # IMPORTANT: Update condition variable!
# Output: 0, 1, 2, 3, 4

# ═══════════════════════════════════════════════════════════════════
# WITH USER INPUT
# ═══════════════════════════════════════════════════════════════════
password = ""

while password != "secret":
    password = input("Enter password: ")
    
print("Access granted!")

# ═══════════════════════════════════════════════════════════════════
# INFINITE LOOP (with break)
# ═══════════════════════════════════════════════════════════════════
while True:                    # Infinite loop
    command = input("Enter command (q to quit): ")
    
    if command == "q":
        break                  # Exit loop
    
    print(f"Executing: {command}")

# ═══════════════════════════════════════════════════════════════════
# WHILE WITH ELSE
# ═══════════════════════════════════════════════════════════════════
# else executes when loop completes normally (not via break)

count = 0
while count < 3:
    print(count)
    count += 1
else:
    print("Loop completed normally")
# Output: 0, 1, 2, Loop completed normally

# ═══════════════════════════════════════════════════════════════════
# COMMON PATTERNS
# ═══════════════════════════════════════════════════════════════════
# Sum until limit
total = 0
num = 1
while total + num <= 100:
    total += num
    num += 1
print(f"Sum: {total}, last number: {num - 1}")

# Find first occurrence
numbers = [3, 7, 2, 8, 4, 9, 1]
i = 0
while i < len(numbers):
    if numbers[i] > 5:
        print(f"First number > 5: {numbers[i]} at index {i}")
        break
    i += 1
```

---

## 7. Loop Flow Diagram

```
LOOP FLOW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  FOR LOOP:                                                             │
│                                                                         │
│       ┌─────────────────────────────────────────────┐                  │
│       │                                             │                  │
│       ▼                                             │                  │
│  ┌─────────────┐    No     ┌───────────────┐       │                  │
│  │ More items? │──────────►│ Exit loop     │       │                  │
│  └──────┬──────┘           └───────────────┘       │                  │
│         │ Yes                                      │                  │
│         ▼                                          │                  │
│  ┌─────────────┐                                   │                  │
│  │ Get next    │                                   │                  │
│  │ item        │                                   │                  │
│  └──────┬──────┘                                   │                  │
│         ▼                                          │                  │
│  ┌─────────────┐                                   │                  │
│  │ Execute     │───────────────────────────────────┘                  │
│  │ loop body   │                                                      │
│  └─────────────┘                                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WHILE LOOP:                                                           │
│                                                                         │
│       ┌─────────────────────────────────────────────┐                  │
│       │                                             │                  │
│       ▼                                             │                  │
│  ┌─────────────┐    False   ┌───────────────┐      │                  │
│  │ Condition?  │───────────►│ Exit loop     │      │                  │
│  └──────┬──────┘            └───────────────┘      │                  │
│         │ True                                     │                  │
│         ▼                                          │                  │
│  ┌─────────────┐                                   │                  │
│  │ Execute     │───────────────────────────────────┘                  │
│  │ loop body   │                                                      │
│  └─────────────┘                                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Break, Continue, Pass

```python
# LOOP CONTROL: break, continue, pass

# ═══════════════════════════════════════════════════════════════════
# BREAK - Exit loop immediately
# ═══════════════════════════════════════════════════════════════════
# Find first even number
numbers = [1, 3, 5, 6, 7, 8, 9]

for num in numbers:
    if num % 2 == 0:
        print(f"First even: {num}")
        break
# Output: First even: 6

# Search in nested loop
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
target = 5
found = False

for i, row in enumerate(matrix):
    for j, val in enumerate(row):
        if val == target:
            print(f"Found at [{i}][{j}]")
            found = True
            break
    if found:
        break

# ═══════════════════════════════════════════════════════════════════
# CONTINUE - Skip to next iteration
# ═══════════════════════════════════════════════════════════════════
# Print only odd numbers
for i in range(1, 11):
    if i % 2 == 0:
        continue       # Skip even numbers
    print(i)
# Output: 1, 3, 5, 7, 9

# Skip invalid data
data = [1, -5, 3, None, 7, -2, 8]

for item in data:
    if item is None or item < 0:
        continue
    print(f"Processing: {item}")
# Output: Processing: 1, 3, 7, 8

# ═══════════════════════════════════════════════════════════════════
# PASS - Do nothing (placeholder)
# ═══════════════════════════════════════════════════════════════════
# Placeholder for future code
for i in range(5):
    if i < 3:
        pass           # TODO: implement later
    else:
        print(i)

# Empty function/class
def future_function():
    pass               # Will implement later

class EmptyClass:
    pass

# ═══════════════════════════════════════════════════════════════════
# COMPARISON
# ═══════════════════════════════════════════════════════════════════
#
# break     → EXIT loop completely
# continue  → SKIP current iteration, go to next
# pass      → DO NOTHING, continue execution
#
```

---

## 9. Loop with Else

```python
# LOOP WITH ELSE

# ═══════════════════════════════════════════════════════════════════
# ELSE BLOCK EXECUTES WHEN LOOP COMPLETES NORMALLY (no break)
# ═══════════════════════════════════════════════════════════════════

# FOR-ELSE Example: Search
numbers = [1, 3, 5, 7, 9]
target = 4

for num in numbers:
    if num == target:
        print(f"Found: {target}")
        break
else:
    print(f"Not found: {target}")
# Output: Not found: 4

# ═══════════════════════════════════════════════════════════════════
# PRACTICAL USE CASE: Prime Number Check
# ═══════════════════════════════════════════════════════════════════
def is_prime(n):
    if n < 2:
        return False
    
    for i in range(2, int(n ** 0.5) + 1):
        if n % i == 0:
            return False    # Found divisor, not prime
    else:
        return True         # No divisor found, it's prime

print(is_prime(17))  # True
print(is_prime(18))  # False

# ═══════════════════════════════════════════════════════════════════
# WHILE-ELSE Example
# ═══════════════════════════════════════════════════════════════════
attempts = 0
max_attempts = 3

while attempts < max_attempts:
    password = input("Enter password: ")
    if password == "secret":
        print("Access granted!")
        break
    attempts += 1
else:
    print("Too many failed attempts. Account locked.")
```

---

## 10. Common Loop Patterns

```python
# COMMON LOOP PATTERNS FOR DATA SCIENCE

# ═══════════════════════════════════════════════════════════════════
# 1. ACCUMULATOR PATTERN
# ═══════════════════════════════════════════════════════════════════
# Sum of numbers
numbers = [1, 2, 3, 4, 5]
total = 0                    # Initialize accumulator

for num in numbers:
    total += num             # Accumulate

print(f"Sum: {total}")       # 15

# Product
product = 1
for num in numbers:
    product *= num
print(f"Product: {product}") # 120

# ═══════════════════════════════════════════════════════════════════
# 2. COUNTER PATTERN
# ═══════════════════════════════════════════════════════════════════
# Count occurrences
text = "hello world"
vowel_count = 0

for char in text:
    if char in "aeiou":
        vowel_count += 1

print(f"Vowels: {vowel_count}")  # 3

# ═══════════════════════════════════════════════════════════════════
# 3. FILTER PATTERN
# ═══════════════════════════════════════════════════════════════════
numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# Get even numbers
evens = []
for num in numbers:
    if num % 2 == 0:
        evens.append(num)

print(evens)  # [2, 4, 6, 8, 10]

# Using list comprehension (preferred)
evens = [num for num in numbers if num % 2 == 0]

# ═══════════════════════════════════════════════════════════════════
# 4. TRANSFORM PATTERN
# ═══════════════════════════════════════════════════════════════════
numbers = [1, 2, 3, 4, 5]

# Square each number
squares = []
for num in numbers:
    squares.append(num ** 2)

print(squares)  # [1, 4, 9, 16, 25]

# Using list comprehension
squares = [num ** 2 for num in numbers]

# ═══════════════════════════════════════════════════════════════════
# 5. FIND MIN/MAX
# ═══════════════════════════════════════════════════════════════════
numbers = [34, 12, 78, 45, 23]

# Manual way
max_val = numbers[0]
for num in numbers[1:]:
    if num > max_val:
        max_val = num

print(f"Max: {max_val}")  # 78

# Using built-in (preferred)
print(max(numbers))
print(min(numbers))

# ═══════════════════════════════════════════════════════════════════
# 6. FREQUENCY COUNT
# ═══════════════════════════════════════════════════════════════════
words = ["apple", "banana", "apple", "cherry", "banana", "apple"]

frequency = {}
for word in words:
    if word in frequency:
        frequency[word] += 1
    else:
        frequency[word] = 1

print(frequency)  # {'apple': 3, 'banana': 2, 'cherry': 1}

# Using get()
frequency = {}
for word in words:
    frequency[word] = frequency.get(word, 0) + 1

# Using collections.Counter (best)
from collections import Counter
frequency = Counter(words)
```

---

## 11. Nested Control Flow

```python
# NESTED CONTROL FLOW

# ═══════════════════════════════════════════════════════════════════
# NESTED LOOPS WITH CONDITIONS
# ═══════════════════════════════════════════════════════════════════
# Print a triangle pattern
n = 5
for i in range(1, n + 1):
    for j in range(i):
        print("*", end="")
    print()
# Output:
# *
# **
# ***
# ****
# *****

# ═══════════════════════════════════════════════════════════════════
# DATA PROCESSING EXAMPLE
# ═══════════════════════════════════════════════════════════════════
students = [
    {"name": "Alice", "scores": [85, 90, 88]},
    {"name": "Bob", "scores": [75, 80, 72]},
    {"name": "Charlie", "scores": [90, 95, 92]}
]

for student in students:
    total = 0
    for score in student["scores"]:
        total += score
    avg = total / len(student["scores"])
    
    if avg >= 90:
        grade = "A"
    elif avg >= 80:
        grade = "B"
    else:
        grade = "C"
    
    print(f"{student['name']}: {avg:.1f} ({grade})")
# Output:
# Alice: 87.7 (B)
# Bob: 75.7 (C)
# Charlie: 92.3 (A)

# ═══════════════════════════════════════════════════════════════════
# MATRIX OPERATIONS
# ═══════════════════════════════════════════════════════════════════
# Transpose a matrix
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

rows = len(matrix)
cols = len(matrix[0])

transpose = []
for j in range(cols):
    new_row = []
    for i in range(rows):
        new_row.append(matrix[i][j])
    transpose.append(new_row)

print(transpose)
# [[1, 4, 7], [2, 5, 8], [3, 6, 9]]

# Using list comprehension
transpose = [[matrix[i][j] for i in range(rows)] for j in range(cols)]
```

---

## 12. Latihan

### Latihan 1: Conditionals

```
SOAL:

1. Buat program yang:
   - Input umur dan pengeluaran bulanan
   - Jika umur >= 21 dan pengeluaran < 3 juta → "Eligible for Basic Card"
   - Jika umur >= 25 dan pengeluaran >= 5 juta → "Eligible for Gold Card"
   - Jika umur >= 30 dan pengeluaran >= 10 juta → "Eligible for Platinum Card"
   - Selain itu → "Not eligible"

2. Buat kalkulator BMI:
   - Input: berat (kg), tinggi (cm)
   - BMI = berat / (tinggi/100)^2
   - Output kategori: Underweight (<18.5), Normal (18.5-24.9),
     Overweight (25-29.9), Obese (>=30)
```

### Latihan 2: Loops

```
SOAL:

1. FizzBuzz: Print angka 1-100, tapi:
   - Jika habis dibagi 3, print "Fizz"
   - Jika habis dibagi 5, print "Buzz"
   - Jika habis dibagi 3 dan 5, print "FizzBuzz"

2. Buat program untuk menghitung factorial:
   - Input: n
   - Output: n! (n factorial)

3. Buat program mencari bilangan prima dari 1-100

4. Given list of numbers, hitung:
   - Sum, Mean, Min, Max
   - Tanpa menggunakan built-in functions
```

---

## 13. Rangkuman

```
RINGKASAN CONTROL FLOW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CONDITIONAL STATEMENTS                                             │
│     • if / elif / else                                                │
│     • Ternary: value_if_true if condition else value_if_false         │
│     • Logical operators: and, or, not                                 │
│                                                                         │
│  2. FOR LOOP                                                           │
│     • Iterate over sequence: for item in sequence                     │
│     • range(start, stop, step)                                        │
│     • enumerate() - get index and value                               │
│     • zip() - iterate multiple sequences                              │
│                                                                         │
│  3. WHILE LOOP                                                         │
│     • Repeat while condition True                                     │
│     • while condition:                                                │
│     • Don't forget to update condition variable!                      │
│                                                                         │
│  4. LOOP CONTROL                                                       │
│     • break - exit loop                                               │
│     • continue - skip to next iteration                               │
│     • pass - do nothing (placeholder)                                 │
│                                                                         │
│  5. LOOP WITH ELSE                                                     │
│     • else executes if loop completes normally (no break)            │
│                                                                         │
│  6. COMMON PATTERNS                                                    │
│     • Accumulator, Counter, Filter, Transform                        │
│     • Frequency count                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 14. Referensi

1. Python Official Tutorial - Control Flow: https://docs.python.org/3/tutorial/controlflow.html
2. Real Python - Conditional Statements: https://realpython.com/python-conditional-statements/

---

## 15. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Functions**
- Defining functions
- Parameters and arguments
- Return values
- Lambda functions
- Scope and namespaces
