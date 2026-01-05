# Struktur Data Python
**Persona:** Dr. Budi Hartono, S.Kom., M.Kom., Ph.D.
**Mata Kuliah:** Pemrograman Dasar Sains Data
**Kode:** 01056
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Beginner to Intermediate
**Keywords:** list, tuple, dictionary, set, data structures, collections, indexing, slicing

---

## 1. Overview Struktur Data

```
PYTHON DATA STRUCTURES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Python memiliki 4 built-in collection data types:                    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐    │   │
│  │  │   LIST    │  │   TUPLE   │  │ DICTIONARY│  │    SET    │    │   │
│  │  │   [1,2,3] │  │   (1,2,3) │  │ {"a": 1}  │  │   {1,2,3} │    │   │
│  │  │           │  │           │  │           │  │           │    │   │
│  │  │ Ordered   │  │ Ordered   │  │ Ordered*  │  │ Unordered │    │   │
│  │  │ Mutable   │  │ Immutable │  │ Mutable   │  │ Mutable   │    │   │
│  │  │ Indexed   │  │ Indexed   │  │ Key-based │  │ No Index  │    │   │
│  │  │ Duplicates│  │ Duplicates│  │ Unique Key│  │ No Dupes  │    │   │
│  │  └───────────┘  └───────────┘  └───────────┘  └───────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  *Dictionary ordered since Python 3.7+                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMPARISON TABLE:                                                     │
│                                                                         │
│  ┌────────────┬─────────┬───────────┬─────────┬───────────┐           │
│  │ Feature    │  List   │   Tuple   │  Dict   │    Set    │           │
│  ├────────────┼─────────┼───────────┼─────────┼───────────┤           │
│  │ Syntax     │ [a,b,c] │ (a,b,c)   │ {k:v}   │ {a,b,c}   │           │
│  │ Ordered    │   ✓     │    ✓      │   ✓*    │    ✗      │           │
│  │ Mutable    │   ✓     │    ✗      │   ✓     │    ✓      │           │
│  │ Duplicates │   ✓     │    ✓      │ Keys ✗  │    ✗      │           │
│  │ Indexed    │   ✓     │    ✓      │ By key  │    ✗      │           │
│  └────────────┴─────────┴───────────┴─────────┴───────────┘           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. List

```python
# LIST - Ordered, Mutable, Allows Duplicates

# ═══════════════════════════════════════════════════════════════════
# CREATING LISTS
# ═══════════════════════════════════════════════════════════════════
# Empty list
empty = []
empty = list()

# List with elements
numbers = [1, 2, 3, 4, 5]
fruits = ["apple", "banana", "cherry"]
mixed = [1, "hello", 3.14, True, None]

# Nested list
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]

# List from range
nums = list(range(1, 11))     # [1, 2, 3, ..., 10]

# List comprehension
squares = [x**2 for x in range(1, 6)]  # [1, 4, 9, 16, 25]

# ═══════════════════════════════════════════════════════════════════
# ACCESSING ELEMENTS
# ═══════════════════════════════════════════════════════════════════
fruits = ["apple", "banana", "cherry", "date", "elderberry"]
#          [0]       [1]       [2]       [3]      [4]
#         [-5]      [-4]      [-3]      [-2]     [-1]

print(fruits[0])      # "apple" (first element)
print(fruits[-1])     # "elderberry" (last element)
print(fruits[1:4])    # ["banana", "cherry", "date"] (slice)
print(fruits[::2])    # ["apple", "cherry", "elderberry"] (every 2nd)
print(fruits[::-1])   # Reverse list

# ═══════════════════════════════════════════════════════════════════
# MODIFYING LISTS
# ═══════════════════════════════════════════════════════════════════
numbers = [1, 2, 3, 4, 5]

# Change element
numbers[0] = 10               # [10, 2, 3, 4, 5]

# Change range
numbers[1:3] = [20, 30]       # [10, 20, 30, 4, 5]

# Add elements
numbers.append(6)             # Add to end: [10, 20, 30, 4, 5, 6]
numbers.insert(0, 0)          # Insert at index: [0, 10, 20, 30, 4, 5, 6]
numbers.extend([7, 8, 9])     # Add multiple: [0, 10, 20, 30, 4, 5, 6, 7, 8, 9]

# Remove elements
numbers.remove(10)            # Remove first occurrence of value
popped = numbers.pop()        # Remove and return last element
popped = numbers.pop(0)       # Remove and return element at index
del numbers[0]                # Delete element at index
numbers.clear()               # Remove all elements

# ═══════════════════════════════════════════════════════════════════
# LIST METHODS
# ═══════════════════════════════════════════════════════════════════
nums = [3, 1, 4, 1, 5, 9, 2, 6]

# Sorting
nums.sort()                   # Sort in place (ascending)
nums.sort(reverse=True)       # Sort descending
sorted_nums = sorted(nums)    # Return new sorted list (original unchanged)

# Reversing
nums.reverse()                # Reverse in place
reversed_nums = nums[::-1]    # Return new reversed list

# Finding
print(nums.index(4))          # Index of first occurrence
print(nums.count(1))          # Count occurrences
print(len(nums))              # Length of list
print(max(nums))              # Maximum value
print(min(nums))              # Minimum value
print(sum(nums))              # Sum of all elements

# Copying
copy1 = nums.copy()           # Shallow copy
copy2 = nums[:]               # Shallow copy
copy3 = list(nums)            # Shallow copy

import copy
deep = copy.deepcopy(matrix)  # Deep copy (for nested lists)
```

---

## 3. Tuple

```python
# TUPLE - Ordered, Immutable, Allows Duplicates

# ═══════════════════════════════════════════════════════════════════
# CREATING TUPLES
# ═══════════════════════════════════════════════════════════════════
# Empty tuple
empty = ()
empty = tuple()

# Tuple with elements
coordinates = (10, 20)
rgb = (255, 128, 0)
mixed = (1, "hello", 3.14)

# Single element tuple (note the comma!)
single = (5,)                 # Correct
not_tuple = (5)               # This is just int 5

# Tuple without parentheses (packing)
point = 3, 4, 5               # Same as (3, 4, 5)

# From list
tuple_from_list = tuple([1, 2, 3])

# ═══════════════════════════════════════════════════════════════════
# ACCESSING ELEMENTS
# ═══════════════════════════════════════════════════════════════════
colors = ("red", "green", "blue", "yellow")

print(colors[0])              # "red"
print(colors[-1])             # "yellow"
print(colors[1:3])            # ("green", "blue")

# ═══════════════════════════════════════════════════════════════════
# TUPLE UNPACKING
# ═══════════════════════════════════════════════════════════════════
# Basic unpacking
x, y, z = (10, 20, 30)
print(x, y, z)                # 10 20 30

# Swap values
a, b = 1, 2
a, b = b, a                   # Swap! a=2, b=1

# Extended unpacking
first, *rest = (1, 2, 3, 4, 5)
print(first)                  # 1
print(rest)                   # [2, 3, 4, 5]

first, *middle, last = (1, 2, 3, 4, 5)
print(first, middle, last)    # 1 [2, 3, 4] 5

# ═══════════════════════════════════════════════════════════════════
# TUPLE METHODS & OPERATIONS
# ═══════════════════════════════════════════════════════════════════
t = (1, 2, 2, 3, 4, 2)

print(t.count(2))             # 3 (count occurrences)
print(t.index(3))             # 3 (index of first occurrence)
print(len(t))                 # 6
print(max(t))                 # 4
print(min(t))                 # 1

# Concatenation
t1 = (1, 2)
t2 = (3, 4)
t3 = t1 + t2                  # (1, 2, 3, 4)

# Repetition
t4 = t1 * 3                   # (1, 2, 1, 2, 1, 2)

# Membership
print(2 in t)                 # True
print(10 not in t)            # True

# ═══════════════════════════════════════════════════════════════════
# WHY USE TUPLES?
# ═══════════════════════════════════════════════════════════════════
#
# 1. IMMUTABILITY - Safer, can't accidentally modify
# 2. HASHABLE - Can be used as dictionary keys
# 3. SLIGHTLY FASTER than lists
# 4. SEMANTIC - Signal that data shouldn't change
#
# Use cases:
# - Coordinates: (x, y), (lat, lon)
# - RGB colors: (255, 128, 0)
# - Database records
# - Function return values
```

---

## 4. Dictionary

```python
# DICTIONARY - Key-Value Pairs, Ordered (3.7+), Mutable, Unique Keys

# ═══════════════════════════════════════════════════════════════════
# CREATING DICTIONARIES
# ═══════════════════════════════════════════════════════════════════
# Empty dict
empty = {}
empty = dict()

# Dict with elements
student = {
    "name": "Alice",
    "age": 21,
    "major": "Data Science",
    "gpa": 3.8
}

# Using dict() constructor
person = dict(name="Bob", age=25, city="Jakarta")

# From list of tuples
pairs = [("a", 1), ("b", 2), ("c", 3)]
d = dict(pairs)               # {"a": 1, "b": 2, "c": 3}

# Dict comprehension
squares = {x: x**2 for x in range(1, 6)}  # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

# ═══════════════════════════════════════════════════════════════════
# ACCESSING VALUES
# ═══════════════════════════════════════════════════════════════════
student = {"name": "Alice", "age": 21, "major": "DS"}

# Using brackets (raises KeyError if not found)
print(student["name"])        # "Alice"

# Using get() (returns None or default if not found)
print(student.get("name"))    # "Alice"
print(student.get("gpa"))     # None
print(student.get("gpa", 0))  # 0 (default value)

# Get all keys, values, items
print(student.keys())         # dict_keys(['name', 'age', 'major'])
print(student.values())       # dict_values(['Alice', 21, 'DS'])
print(student.items())        # dict_items([('name', 'Alice'), ...])

# ═══════════════════════════════════════════════════════════════════
# MODIFYING DICTIONARIES
# ═══════════════════════════════════════════════════════════════════
student = {"name": "Alice", "age": 21}

# Add/Update single item
student["major"] = "Data Science"    # Add new key
student["age"] = 22                  # Update existing key

# Update multiple items
student.update({"gpa": 3.8, "year": 3})

# Remove items
del student["year"]                  # Delete key
removed = student.pop("age")         # Remove and return value
last = student.popitem()             # Remove and return last item
student.clear()                      # Remove all items

# ═══════════════════════════════════════════════════════════════════
# DICTIONARY METHODS
# ═══════════════════════════════════════════════════════════════════
d = {"a": 1, "b": 2, "c": 3}

# Check membership
print("a" in d)               # True (checks keys)
print(1 in d.values())        # True (checks values)

# Get with default
print(d.setdefault("d", 4))   # Returns 4, adds "d": 4 if not exists

# Copy
copy = d.copy()               # Shallow copy

# Create from keys
keys = ["x", "y", "z"]
new_dict = dict.fromkeys(keys, 0)    # {"x": 0, "y": 0, "z": 0}

# ═══════════════════════════════════════════════════════════════════
# ITERATING DICTIONARIES
# ═══════════════════════════════════════════════════════════════════
student = {"name": "Alice", "age": 21, "major": "DS"}

# Iterate keys
for key in student:
    print(key)

# Iterate values
for value in student.values():
    print(value)

# Iterate key-value pairs
for key, value in student.items():
    print(f"{key}: {value}")

# ═══════════════════════════════════════════════════════════════════
# NESTED DICTIONARIES
# ═══════════════════════════════════════════════════════════════════
users = {
    "user1": {
        "name": "Alice",
        "email": "alice@example.com",
        "scores": [85, 90, 88]
    },
    "user2": {
        "name": "Bob",
        "email": "bob@example.com",
        "scores": [75, 82, 79]
    }
}

print(users["user1"]["name"])         # "Alice"
print(users["user1"]["scores"][0])    # 85
```

---

## 5. Set

```python
# SET - Unordered, Mutable, No Duplicates

# ═══════════════════════════════════════════════════════════════════
# CREATING SETS
# ═══════════════════════════════════════════════════════════════════
# Empty set (NOT {} - that's empty dict!)
empty = set()

# Set with elements
fruits = {"apple", "banana", "cherry"}
numbers = {1, 2, 3, 4, 5}

# Duplicates are automatically removed!
unique = {1, 2, 2, 3, 3, 3}   # {1, 2, 3}

# From list (remove duplicates)
my_list = [1, 2, 2, 3, 3, 3, 4]
unique = set(my_list)         # {1, 2, 3, 4}

# Set comprehension
evens = {x for x in range(10) if x % 2 == 0}  # {0, 2, 4, 6, 8}

# ═══════════════════════════════════════════════════════════════════
# SET OPERATIONS
# ═══════════════════════════════════════════════════════════════════
a = {1, 2, 3, 4, 5}
b = {4, 5, 6, 7, 8}

# Union (all elements from both sets)
print(a | b)                  # {1, 2, 3, 4, 5, 6, 7, 8}
print(a.union(b))             # Same result

# Intersection (common elements)
print(a & b)                  # {4, 5}
print(a.intersection(b))      # Same result

# Difference (in a but not in b)
print(a - b)                  # {1, 2, 3}
print(a.difference(b))        # Same result

# Symmetric Difference (in either but not both)
print(a ^ b)                  # {1, 2, 3, 6, 7, 8}
print(a.symmetric_difference(b))

# ═══════════════════════════════════════════════════════════════════
# MODIFYING SETS
# ═══════════════════════════════════════════════════════════════════
s = {1, 2, 3}

# Add elements
s.add(4)                      # {1, 2, 3, 4}

# Add multiple elements
s.update([5, 6, 7])           # {1, 2, 3, 4, 5, 6, 7}

# Remove elements
s.remove(7)                   # Raises KeyError if not found
s.discard(6)                  # No error if not found
popped = s.pop()              # Remove and return arbitrary element
s.clear()                     # Remove all elements

# ═══════════════════════════════════════════════════════════════════
# SET METHODS
# ═══════════════════════════════════════════════════════════════════
a = {1, 2, 3}
b = {1, 2}

print(len(a))                 # 3
print(2 in a)                 # True

# Subset and Superset
print(b.issubset(a))          # True (b ⊆ a)
print(a.issuperset(b))        # True (a ⊇ b)
print(b <= a)                 # True (subset)
print(a >= b)                 # True (superset)

# Disjoint (no common elements)
c = {4, 5, 6}
print(a.isdisjoint(c))        # True

# ═══════════════════════════════════════════════════════════════════
# FROZEN SET (Immutable Set)
# ═══════════════════════════════════════════════════════════════════
# Can be used as dictionary keys or set elements
fs = frozenset([1, 2, 3])
# fs.add(4)  # Error! Immutable
```

---

## 6. Set Operations Visualization

```
SET OPERATIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  A = {1, 2, 3, 4, 5}                B = {4, 5, 6, 7, 8}                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. UNION (A | B)                                                      │
│     All elements from both sets                                       │
│                                                                         │
│     ┌─────────────────────────────────────────────────────┐            │
│     │  ████████████████████████████████████████████████   │            │
│     │  █  A  █████████████████████████████████  B  █      │            │
│     │  █ 1,2,3 ██████ 4,5 █████████████████ 6,7,8 █       │            │
│     │  ████████████████████████████████████████████████   │            │
│     └─────────────────────────────────────────────────────┘            │
│     Result: {1, 2, 3, 4, 5, 6, 7, 8}                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. INTERSECTION (A & B)                                               │
│     Common elements                                                    │
│                                                                         │
│     ┌─────────────────────────────────────────────────────┐            │
│     │           ░░░░░░░░████████████░░░░░░░░░             │            │
│     │      A    ░░░░░░░░█   4,5    █░░░░░░░░░  B          │            │
│     │           ░░░░░░░░████████████░░░░░░░░░             │            │
│     └─────────────────────────────────────────────────────┘            │
│     Result: {4, 5}                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. DIFFERENCE (A - B)                                                 │
│     In A but not in B                                                 │
│                                                                         │
│     ┌─────────────────────────────────────────────────────┐            │
│     │  ████████████████░░░░░░░░░░░░░░░░░░░░░░             │            │
│     │  █ 1, 2, 3  █░░░░░░░░░░░░░░░░░░░░░░░░░░  B          │            │
│     │  ████████████████░░░░░░░░░░░░░░░░░░░░░░             │            │
│     └─────────────────────────────────────────────────────┘            │
│     Result: {1, 2, 3}                                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. SYMMETRIC DIFFERENCE (A ^ B)                                       │
│     In either but not both                                            │
│                                                                         │
│     ┌─────────────────────────────────────────────────────┐            │
│     │  ████████████████░░░░░░░░░░████████████████         │            │
│     │  █ 1, 2, 3  █░░░░░░░░░░░░░░█  6, 7, 8  █            │            │
│     │  ████████████████░░░░░░░░░░████████████████         │            │
│     └─────────────────────────────────────────────────────┘            │
│     Result: {1, 2, 3, 6, 7, 8}                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. List Comprehension

```python
# LIST COMPREHENSION - Concise way to create lists

# ═══════════════════════════════════════════════════════════════════
# BASIC SYNTAX
# ═══════════════════════════════════════════════════════════════════
# [expression for item in iterable]

# Traditional loop
squares = []
for x in range(1, 6):
    squares.append(x**2)

# List comprehension
squares = [x**2 for x in range(1, 6)]  # [1, 4, 9, 16, 25]

# ═══════════════════════════════════════════════════════════════════
# WITH CONDITION
# ═══════════════════════════════════════════════════════════════════
# [expression for item in iterable if condition]

# Even numbers
evens = [x for x in range(10) if x % 2 == 0]  # [0, 2, 4, 6, 8]

# Filter strings
names = ["Alice", "Bob", "Charlie", "David"]
short_names = [n for n in names if len(n) <= 4]  # ["Bob"]

# ═══════════════════════════════════════════════════════════════════
# WITH IF-ELSE
# ═══════════════════════════════════════════════════════════════════
# [expr_if_true if condition else expr_if_false for item in iterable]

numbers = [1, 2, 3, 4, 5]
labels = ["even" if x % 2 == 0 else "odd" for x in numbers]
# ["odd", "even", "odd", "even", "odd"]

# ═══════════════════════════════════════════════════════════════════
# NESTED COMPREHENSION
# ═══════════════════════════════════════════════════════════════════
# Flatten nested list
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flat = [num for row in matrix for num in row]
# [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Create matrix
matrix = [[i+j for j in range(3)] for i in range(3)]
# [[0, 1, 2], [1, 2, 3], [2, 3, 4]]

# ═══════════════════════════════════════════════════════════════════
# OTHER COMPREHENSIONS
# ═══════════════════════════════════════════════════════════════════
# Dictionary comprehension
squares_dict = {x: x**2 for x in range(1, 6)}
# {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

# Set comprehension
unique_lengths = {len(word) for word in ["hello", "world", "hi"]}
# {2, 5}

# Generator expression (lazy evaluation, memory efficient)
gen = (x**2 for x in range(1000000))  # Doesn't create list in memory
```

---

## 8. Common Operations

```python
# COMMON OPERATIONS ACROSS DATA STRUCTURES

# ═══════════════════════════════════════════════════════════════════
# LENGTH
# ═══════════════════════════════════════════════════════════════════
my_list = [1, 2, 3, 4, 5]
my_tuple = (1, 2, 3)
my_dict = {"a": 1, "b": 2}
my_set = {1, 2, 3}

print(len(my_list))   # 5
print(len(my_tuple))  # 3
print(len(my_dict))   # 2
print(len(my_set))    # 3

# ═══════════════════════════════════════════════════════════════════
# MEMBERSHIP TESTING
# ═══════════════════════════════════════════════════════════════════
print(3 in my_list)         # True
print(3 in my_tuple)        # True
print("a" in my_dict)       # True (checks keys)
print(3 in my_set)          # True

# ═══════════════════════════════════════════════════════════════════
# ITERATION
# ═══════════════════════════════════════════════════════════════════
# List/Tuple
for item in my_list:
    print(item)

# Dictionary
for key, value in my_dict.items():
    print(f"{key}: {value}")

# Set
for item in my_set:
    print(item)

# With index (enumerate)
for i, item in enumerate(my_list):
    print(f"Index {i}: {item}")

# Multiple lists (zip)
names = ["Alice", "Bob"]
ages = [25, 30]
for name, age in zip(names, ages):
    print(f"{name} is {age}")

# ═══════════════════════════════════════════════════════════════════
# CONVERSION
# ═══════════════════════════════════════════════════════════════════
my_list = [1, 2, 3, 2, 1]

# List to Tuple
t = tuple(my_list)         # (1, 2, 3, 2, 1)

# List to Set (removes duplicates)
s = set(my_list)           # {1, 2, 3}

# Set to List
l = list(my_set)           # [1, 2, 3]

# Dict keys to List
keys_list = list(my_dict.keys())

# Dict values to List
values_list = list(my_dict.values())

# ═══════════════════════════════════════════════════════════════════
# SORTING
# ═══════════════════════════════════════════════════════════════════
unsorted = [3, 1, 4, 1, 5, 9, 2, 6]

# List - in place
unsorted.sort()                    # Modifies original

# Any iterable - returns new list
sorted_list = sorted(unsorted)     # Returns new sorted list
sorted_rev = sorted(unsorted, reverse=True)

# Custom key
names = ["Charlie", "Alice", "Bob"]
sorted_by_len = sorted(names, key=len)     # ["Bob", "Alice", "Charlie"]
sorted_alpha = sorted(names, key=str.lower)

# Sort dict by value
d = {"a": 3, "b": 1, "c": 2}
sorted_d = dict(sorted(d.items(), key=lambda x: x[1]))
# {"b": 1, "c": 2, "a": 3}
```

---

## 9. When to Use What?

```
CHOOSING THE RIGHT DATA STRUCTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DECISION TREE:                                                        │
│                                                                         │
│  Need to store collection of items?                                   │
│          │                                                             │
│          ├── Need KEY-VALUE pairs?                                    │
│          │       └── YES → Dictionary                                 │
│          │                                                             │
│          ├── Need UNIQUE items only?                                  │
│          │       └── YES → Set                                        │
│          │                                                             │
│          ├── Need items to be UNCHANGEABLE?                           │
│          │       └── YES → Tuple                                      │
│          │                                                             │
│          └── Need ORDERED, MODIFIABLE collection?                     │
│                  └── YES → List                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  USE CASES:                                                            │
│                                                                         │
│  LIST:                                                                 │
│  • Ordered collection of items                                        │
│  • Need to modify, add, remove items                                  │
│  • Allow duplicates                                                   │
│  • Example: shopping cart, to-do list                                │
│                                                                         │
│  TUPLE:                                                                │
│  • Fixed data that shouldn't change                                   │
│  • Function return values                                             │
│  • Dictionary keys (hashable)                                         │
│  • Example: coordinates, RGB colors, records                         │
│                                                                         │
│  DICTIONARY:                                                           │
│  • Fast lookup by key                                                 │
│  • Storing attributes/properties                                      │
│  • Counting occurrences                                               │
│  • Example: config, user profile, word count                         │
│                                                                         │
│  SET:                                                                  │
│  • Remove duplicates                                                  │
│  • Membership testing (faster than list)                             │
│  • Set operations (union, intersection)                              │
│  • Example: unique tags, finding common elements                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: List Operations

```
SOAL:

1. Buat list berisi 10 angka random
   - Urutkan dari kecil ke besar
   - Cari nilai max, min, dan rata-rata
   - Hapus semua angka genap

2. Given: words = ["apple", "banana", "cherry", "date"]
   - Ubah semua kata menjadi uppercase
   - Filter kata yang panjangnya > 5
   - Urutkan berdasarkan panjang kata
```

### Latihan 2: Dictionary Operations

```
SOAL:

1. Buat dictionary mahasiswa dengan key: nim, nama, jurusan, nilai
   - Tambahkan data 5 mahasiswa
   - Hitung rata-rata nilai
   - Tampilkan mahasiswa dengan nilai tertinggi

2. Given text: "ini adalah contoh teks teks ini adalah teks"
   - Hitung frekuensi setiap kata
   - Tampilkan 3 kata yang paling sering muncul
```

### Latihan 3: Set Operations

```
SOAL:

1. Given dua list students yang mengambil mata kuliah:
   math_students = ["Alice", "Bob", "Charlie", "David"]
   physics_students = ["Bob", "David", "Eve", "Frank"]
   
   - Siapa yang mengambil kedua mata kuliah?
   - Siapa yang hanya mengambil Math?
   - Siapa yang mengambil setidaknya satu mata kuliah?
```

---

## 11. Rangkuman

```
RINGKASAN STRUKTUR DATA PYTHON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. LIST [1, 2, 3]                                                     │
│     • Ordered, mutable, allows duplicates                             │
│     • append(), extend(), insert(), remove(), pop()                   │
│     • Slicing: list[start:end:step]                                   │
│                                                                         │
│  2. TUPLE (1, 2, 3)                                                    │
│     • Ordered, immutable, allows duplicates                           │
│     • Unpacking: a, b, c = tuple                                      │
│     • Use for fixed data, dict keys                                   │
│                                                                         │
│  3. DICTIONARY {"key": "value"}                                        │
│     • Key-value pairs, ordered (3.7+), mutable                        │
│     • get(), keys(), values(), items()                                │
│     • Fast lookup by key                                              │
│                                                                         │
│  4. SET {1, 2, 3}                                                      │
│     • Unordered, mutable, no duplicates                               │
│     • Union |, Intersection &, Difference -                           │
│     • Fast membership testing                                         │
│                                                                         │
│  5. COMPREHENSIONS                                                     │
│     • List: [expr for x in iterable if condition]                    │
│     • Dict: {k: v for x in iterable}                                  │
│     • Set: {expr for x in iterable}                                   │
│                                                                         │
│  6. COMMON OPERATIONS                                                  │
│     • len(), in, sorted(), enumerate(), zip()                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Referensi

1. Python Official Documentation: https://docs.python.org/3/tutorial/datastructures.html
2. Real Python - Data Structures: https://realpython.com/python-data-structures/

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Control Flow: Conditional & Loops**
- if, elif, else
- for loops
- while loops
- break, continue, pass
