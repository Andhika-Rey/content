# Functions in Python
**Persona:** Dr. Budi Hartono, S.Kom., M.Kom., Ph.D.
**Mata Kuliah:** Pemrograman Dasar Sains Data
**Kode:** 01056
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Beginner to Intermediate
**Keywords:** function, def, parameters, arguments, return, lambda, scope, recursion, decorators

---

## 1. Apa itu Function?

```
FUNCTIONS IN PYTHON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Function = blok kode yang dapat digunakan kembali (reusable).        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WHY USE FUNCTIONS?                                                    │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │    REUSABILITY    │  │   MODULARITY      │  │   ABSTRACTION     │  │
│  │                   │  │                   │  │                   │  │
│  │  Write once,      │  │  Break program    │  │  Hide complex     │  │
│  │  use many times   │  │  into smaller     │  │  implementation   │  │
│  │                   │  │  manageable parts │  │  details          │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐                         │
│  │   READABILITY     │  │   TESTABILITY     │                         │
│  │                   │  │                   │                         │
│  │  Code is easier   │  │  Easier to test   │                         │
│  │  to understand    │  │  individual parts │                         │
│  │                   │  │                   │                         │
│  └───────────────────┘  └───────────────────┘                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FUNCTION ANATOMY:                                                     │
│                                                                         │
│  def function_name(parameters):                                       │
│      """Docstring: describes what function does"""                    │
│      # Function body                                                  │
│      return result                                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INPUT (parameters) ──► PROCESS (body) ──► OUTPUT (return)           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Basic Functions

```python
# DEFINING AND CALLING FUNCTIONS

# ═══════════════════════════════════════════════════════════════════
# SIMPLE FUNCTION (No parameters, no return)
# ═══════════════════════════════════════════════════════════════════
def greet():
    """Print a greeting message"""
    print("Hello, World!")

# Call the function
greet()                    # Output: Hello, World!

# ═══════════════════════════════════════════════════════════════════
# FUNCTION WITH PARAMETERS
# ═══════════════════════════════════════════════════════════════════
def greet_person(name):
    """Greet a person by name"""
    print(f"Hello, {name}!")

greet_person("Alice")      # Output: Hello, Alice!
greet_person("Bob")        # Output: Hello, Bob!

# ═══════════════════════════════════════════════════════════════════
# FUNCTION WITH RETURN VALUE
# ═══════════════════════════════════════════════════════════════════
def add(a, b):
    """Return the sum of two numbers"""
    return a + b

result = add(3, 5)
print(result)              # Output: 8

# Can use directly in expressions
print(add(10, 20) * 2)     # Output: 60

# ═══════════════════════════════════════════════════════════════════
# MULTIPLE RETURN VALUES (as tuple)
# ═══════════════════════════════════════════════════════════════════
def get_stats(numbers):
    """Return min, max, and average of numbers"""
    return min(numbers), max(numbers), sum(numbers) / len(numbers)

minimum, maximum, average = get_stats([1, 2, 3, 4, 5])
print(f"Min: {minimum}, Max: {maximum}, Avg: {average}")
# Output: Min: 1, Max: 5, Avg: 3.0

# ═══════════════════════════════════════════════════════════════════
# EARLY RETURN
# ═══════════════════════════════════════════════════════════════════
def is_even(n):
    """Check if number is even"""
    if n % 2 == 0:
        return True
    return False

# Shorter version
def is_even(n):
    return n % 2 == 0
```

---

## 3. Parameters and Arguments

```python
# PARAMETERS vs ARGUMENTS
# Parameter = variable in function definition
# Argument = value passed when calling function

# ═══════════════════════════════════════════════════════════════════
# POSITIONAL ARGUMENTS
# ═══════════════════════════════════════════════════════════════════
def greet(first_name, last_name):
    print(f"Hello, {first_name} {last_name}!")

greet("John", "Doe")       # Position matters!
greet("Doe", "John")       # Different output

# ═══════════════════════════════════════════════════════════════════
# KEYWORD ARGUMENTS
# ═══════════════════════════════════════════════════════════════════
greet(first_name="John", last_name="Doe")    # Using keywords
greet(last_name="Doe", first_name="John")    # Order doesn't matter

# Mix positional and keyword (positional must come first)
greet("John", last_name="Doe")               # OK
# greet(first_name="John", "Doe")            # ERROR!

# ═══════════════════════════════════════════════════════════════════
# DEFAULT PARAMETERS
# ═══════════════════════════════════════════════════════════════════
def greet(name, greeting="Hello"):
    print(f"{greeting}, {name}!")

greet("Alice")                    # Hello, Alice!
greet("Alice", "Hi")              # Hi, Alice!
greet("Alice", greeting="Hey")    # Hey, Alice!

# Multiple defaults (defaults must be after non-defaults)
def create_user(username, role="user", active=True):
    return {"username": username, "role": role, "active": active}

print(create_user("alice"))
# {'username': 'alice', 'role': 'user', 'active': True}

print(create_user("bob", "admin"))
# {'username': 'bob', 'role': 'admin', 'active': True}

print(create_user("charlie", active=False))
# {'username': 'charlie', 'role': 'user', 'active': False}

# ═══════════════════════════════════════════════════════════════════
# *args - Variable Positional Arguments
# ═══════════════════════════════════════════════════════════════════
def sum_all(*numbers):
    """Sum any number of arguments"""
    total = 0
    for num in numbers:
        total += num
    return total

print(sum_all(1, 2, 3))           # 6
print(sum_all(1, 2, 3, 4, 5))     # 15
print(sum_all())                   # 0

# *args is a tuple
def print_args(*args):
    print(type(args))              # <class 'tuple'>
    print(args)

# ═══════════════════════════════════════════════════════════════════
# **kwargs - Variable Keyword Arguments
# ═══════════════════════════════════════════════════════════════════
def print_info(**kwargs):
    """Print key-value pairs"""
    for key, value in kwargs.items():
        print(f"{key}: {value}")

print_info(name="Alice", age=25, city="Jakarta")
# name: Alice
# age: 25
# city: Jakarta

# **kwargs is a dictionary
def show_kwargs(**kwargs):
    print(type(kwargs))            # <class 'dict'>
    print(kwargs)

# ═══════════════════════════════════════════════════════════════════
# COMBINING ALL TYPES
# ═══════════════════════════════════════════════════════════════════
def complex_func(a, b, *args, option="default", **kwargs):
    print(f"a: {a}, b: {b}")
    print(f"args: {args}")
    print(f"option: {option}")
    print(f"kwargs: {kwargs}")

complex_func(1, 2, 3, 4, 5, option="custom", x=10, y=20)
# a: 1, b: 2
# args: (3, 4, 5)
# option: custom
# kwargs: {'x': 10, 'y': 20}
```

---

## 4. Parameter Types Diagram

```
FUNCTION PARAMETERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  def func(a, b, *args, c="default", **kwargs):                        │
│       │  │    │          │            │                                │
│       │  │    │          │            └─ Keyword variable args        │
│       │  │    │          └─ Keyword-only with default                 │
│       │  │    └─ Variable positional args                             │
│       │  └─ Positional argument                                       │
│       └─ Positional argument                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ORDER OF PARAMETERS:                                                  │
│                                                                         │
│  1. Positional parameters (required)                                  │
│  2. *args (variable positional)                                       │
│  3. Keyword-only parameters (after *)                                 │
│  4. **kwargs (variable keyword)                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  UNPACKING ARGUMENTS:                                                  │
│                                                                         │
│  def add(a, b, c):                                                    │
│      return a + b + c                                                 │
│                                                                         │
│  # Unpack list/tuple                                                  │
│  numbers = [1, 2, 3]                                                  │
│  result = add(*numbers)        # Same as add(1, 2, 3)                │
│                                                                         │
│  # Unpack dictionary                                                  │
│  params = {"a": 1, "b": 2, "c": 3}                                   │
│  result = add(**params)        # Same as add(a=1, b=2, c=3)          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Lambda Functions

```python
# LAMBDA - Anonymous (nameless) functions

# ═══════════════════════════════════════════════════════════════════
# BASIC SYNTAX
# ═══════════════════════════════════════════════════════════════════
# lambda arguments: expression

# Regular function
def square(x):
    return x ** 2

# Lambda equivalent
square = lambda x: x ** 2

print(square(5))           # 25

# ═══════════════════════════════════════════════════════════════════
# LAMBDA EXAMPLES
# ═══════════════════════════════════════════════════════════════════
# Multiple arguments
add = lambda x, y: x + y
print(add(3, 5))           # 8

# No arguments
greet = lambda: "Hello!"
print(greet())             # Hello!

# With conditionals
is_even = lambda x: "even" if x % 2 == 0 else "odd"
print(is_even(4))          # even

# ═══════════════════════════════════════════════════════════════════
# LAMBDA WITH BUILT-IN FUNCTIONS
# ═══════════════════════════════════════════════════════════════════
# sorted() with key
students = [("Alice", 85), ("Bob", 92), ("Charlie", 78)]

# Sort by score
sorted_by_score = sorted(students, key=lambda x: x[1])
print(sorted_by_score)     
# [('Charlie', 78), ('Alice', 85), ('Bob', 92)]

# Sort by name
sorted_by_name = sorted(students, key=lambda x: x[0])

# ═══════════════════════════════════════════════════════════════════
# LAMBDA WITH map(), filter(), reduce()
# ═══════════════════════════════════════════════════════════════════
numbers = [1, 2, 3, 4, 5]

# map() - Apply function to each element
squares = list(map(lambda x: x**2, numbers))
print(squares)             # [1, 4, 9, 16, 25]

# filter() - Keep elements that satisfy condition
evens = list(filter(lambda x: x % 2 == 0, numbers))
print(evens)               # [2, 4]

# reduce() - Reduce list to single value
from functools import reduce
product = reduce(lambda x, y: x * y, numbers)
print(product)             # 120 (1*2*3*4*5)

# ═══════════════════════════════════════════════════════════════════
# WHEN TO USE LAMBDA?
# ═══════════════════════════════════════════════════════════════════
#
# ✓ Short, simple operations (one expression)
# ✓ Used once, no need to name
# ✓ As argument to higher-order functions (map, filter, sorted)
#
# ✗ Complex logic
# ✗ Multiple statements
# ✗ Need docstring or clear naming
```

---

## 6. Scope and Namespaces

```python
# SCOPE - Where a variable is accessible

# ═══════════════════════════════════════════════════════════════════
# LOCAL vs GLOBAL SCOPE
# ═══════════════════════════════════════════════════════════════════
global_var = "I am global"

def my_function():
    local_var = "I am local"
    print(global_var)      # Can access global
    print(local_var)       # Can access local

my_function()
print(global_var)          # Can access global
# print(local_var)         # ERROR! local_var not defined here

# ═══════════════════════════════════════════════════════════════════
# LEGB RULE (Order of lookup)
# ═══════════════════════════════════════════════════════════════════
# L - Local (inside current function)
# E - Enclosing (inside enclosing functions)
# G - Global (module level)
# B - Built-in (Python built-ins)

x = "global"               # Global

def outer():
    x = "enclosing"        # Enclosing
    
    def inner():
        x = "local"        # Local
        print(x)           # Prints: local
    
    inner()

outer()

# ═══════════════════════════════════════════════════════════════════
# MODIFYING GLOBAL VARIABLES
# ═══════════════════════════════════════════════════════════════════
counter = 0

def increment():
    global counter         # Declare as global
    counter += 1

increment()
print(counter)             # 1

# Without 'global', this creates a new local variable
def bad_increment():
    counter = counter + 1  # ERROR! Unbound local variable

# ═══════════════════════════════════════════════════════════════════
# NONLOCAL (for nested functions)
# ═══════════════════════════════════════════════════════════════════
def outer():
    x = 10
    
    def inner():
        nonlocal x         # Refer to enclosing scope
        x = 20
    
    inner()
    print(x)               # 20 (modified by inner)

outer()

# ═══════════════════════════════════════════════════════════════════
# BEST PRACTICE: Avoid global variables!
# ═══════════════════════════════════════════════════════════════════
# Bad
total = 0
def add_to_total(n):
    global total
    total += n

# Good - use parameters and return values
def add(current_total, n):
    return current_total + n

total = add(total, 5)
```

---

## 7. Scope Diagram

```
LEGB SCOPE RULE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  BUILT-IN (B)                                                    │   │
│  │  print(), len(), range(), etc.                                  │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐    │   │
│  │  │  GLOBAL (G)                                              │    │   │
│  │  │  Variables at module level                              │    │   │
│  │  │  x = "global"                                           │    │   │
│  │  │                                                          │    │   │
│  │  │  ┌─────────────────────────────────────────────────┐    │    │   │
│  │  │  │  ENCLOSING (E)                                  │    │    │   │
│  │  │  │  def outer():                                   │    │    │   │
│  │  │  │      x = "enclosing"                           │    │    │   │
│  │  │  │                                                  │    │    │   │
│  │  │  │  ┌─────────────────────────────────────────┐   │    │    │   │
│  │  │  │  │  LOCAL (L)                              │   │    │    │   │
│  │  │  │  │  def inner():                           │   │    │    │   │
│  │  │  │  │      x = "local"    ◄── Found here      │   │    │    │   │
│  │  │  │  │      print(x)           first!          │   │    │    │   │
│  │  │  │  │                                         │   │    │    │   │
│  │  │  │  └─────────────────────────────────────────┘   │    │    │   │
│  │  │  │                                                  │    │    │   │
│  │  │  └─────────────────────────────────────────────────┘    │    │   │
│  │  │                                                          │    │   │
│  │  └─────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Lookup Order: Local → Enclosing → Global → Built-in                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Recursion

```python
# RECURSION - Function that calls itself

# ═══════════════════════════════════════════════════════════════════
# FACTORIAL
# ═══════════════════════════════════════════════════════════════════
# n! = n × (n-1) × (n-2) × ... × 1
# 5! = 5 × 4 × 3 × 2 × 1 = 120

def factorial(n):
    # Base case - stops recursion
    if n <= 1:
        return 1
    
    # Recursive case
    return n * factorial(n - 1)

print(factorial(5))        # 120

# Trace:
# factorial(5) = 5 * factorial(4)
#              = 5 * (4 * factorial(3))
#              = 5 * (4 * (3 * factorial(2)))
#              = 5 * (4 * (3 * (2 * factorial(1))))
#              = 5 * (4 * (3 * (2 * 1)))
#              = 120

# ═══════════════════════════════════════════════════════════════════
# FIBONACCI
# ═══════════════════════════════════════════════════════════════════
# 0, 1, 1, 2, 3, 5, 8, 13, 21, ...
# F(n) = F(n-1) + F(n-2)

def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)

print([fibonacci(i) for i in range(10)])
# [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]

# ═══════════════════════════════════════════════════════════════════
# SUM OF LIST
# ═══════════════════════════════════════════════════════════════════
def sum_list(lst):
    if len(lst) == 0:          # Base case
        return 0
    return lst[0] + sum_list(lst[1:])

print(sum_list([1, 2, 3, 4, 5]))   # 15

# ═══════════════════════════════════════════════════════════════════
# RECURSION COMPONENTS
# ═══════════════════════════════════════════════════════════════════
#
# 1. BASE CASE - Condition to stop recursion
# 2. RECURSIVE CASE - Function calls itself with smaller input
# 3. PROGRESS - Each call moves toward base case
#
# WARNING: Without base case = infinite recursion = stack overflow!

# ═══════════════════════════════════════════════════════════════════
# ITERATION vs RECURSION
# ═══════════════════════════════════════════════════════════════════
# Factorial - iterative
def factorial_iter(n):
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result

# Usually iteration is more efficient (no function call overhead)
# Recursion is more elegant for tree-like structures
```

---

## 9. Decorators

```python
# DECORATORS - Modify function behavior

# ═══════════════════════════════════════════════════════════════════
# BASIC DECORATOR
# ═══════════════════════════════════════════════════════════════════
def my_decorator(func):
    def wrapper():
        print("Before function call")
        func()
        print("After function call")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")

say_hello()
# Output:
# Before function call
# Hello!
# After function call

# @decorator is syntactic sugar for:
# say_hello = my_decorator(say_hello)

# ═══════════════════════════════════════════════════════════════════
# DECORATOR WITH ARGUMENTS
# ═══════════════════════════════════════════════════════════════════
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print("Before function call")
        result = func(*args, **kwargs)
        print("After function call")
        return result
    return wrapper

@my_decorator
def greet(name):
    print(f"Hello, {name}!")
    return f"Greeted {name}"

result = greet("Alice")
# Before function call
# Hello, Alice!
# After function call

# ═══════════════════════════════════════════════════════════════════
# PRACTICAL DECORATORS
# ═══════════════════════════════════════════════════════════════════
import time

# Timer decorator
def timer(func):
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

@timer
def slow_function():
    time.sleep(1)
    return "Done"

slow_function()
# slow_function took 1.0012 seconds

# ═══════════════════════════════════════════════════════════════════
# COMMON BUILT-IN DECORATORS
# ═══════════════════════════════════════════════════════════════════
class MyClass:
    @staticmethod
    def static_method():
        """Method that doesn't need class or instance"""
        return "I'm static"
    
    @classmethod
    def class_method(cls):
        """Method that receives class, not instance"""
        return f"I'm a method of {cls.__name__}"
    
    @property
    def my_property(self):
        """Access like attribute, not method"""
        return self._value
```

---

## 10. Docstrings and Annotations

```python
# DOCSTRINGS - Documentation for functions

# ═══════════════════════════════════════════════════════════════════
# BASIC DOCSTRING
# ═══════════════════════════════════════════════════════════════════
def calculate_bmi(weight, height):
    """
    Calculate Body Mass Index (BMI).
    
    Parameters:
    -----------
    weight : float
        Weight in kilograms
    height : float
        Height in meters
    
    Returns:
    --------
    float
        BMI value
    
    Examples:
    ---------
    >>> calculate_bmi(70, 1.75)
    22.86
    """
    return round(weight / (height ** 2), 2)

# Access docstring
print(calculate_bmi.__doc__)
help(calculate_bmi)

# ═══════════════════════════════════════════════════════════════════
# TYPE ANNOTATIONS (Python 3.5+)
# ═══════════════════════════════════════════════════════════════════
def add(a: int, b: int) -> int:
    """Add two integers and return the sum."""
    return a + b

def greet(name: str, times: int = 1) -> str:
    """Greet a person multiple times."""
    return (f"Hello, {name}! " * times).strip()

# More complex types
from typing import List, Dict, Tuple, Optional, Union

def process_data(data: List[int]) -> Tuple[int, int, float]:
    """Return min, max, and average of a list."""
    return min(data), max(data), sum(data) / len(data)

def find_user(user_id: int) -> Optional[Dict[str, str]]:
    """Return user dict if found, else None."""
    pass

def format_value(value: Union[int, float, str]) -> str:
    """Format any type of value as string."""
    return str(value)

# Note: Type annotations are HINTS, not enforced at runtime!
```

---

## 11. Common Functions for Data Science

```python
# USEFUL FUNCTIONS FOR DATA SCIENCE

# ═══════════════════════════════════════════════════════════════════
# STATISTICAL FUNCTIONS
# ═══════════════════════════════════════════════════════════════════
def mean(data):
    """Calculate mean/average"""
    return sum(data) / len(data)

def median(data):
    """Calculate median"""
    sorted_data = sorted(data)
    n = len(sorted_data)
    mid = n // 2
    
    if n % 2 == 0:
        return (sorted_data[mid - 1] + sorted_data[mid]) / 2
    return sorted_data[mid]

def variance(data):
    """Calculate variance"""
    avg = mean(data)
    return sum((x - avg) ** 2 for x in data) / len(data)

def std_dev(data):
    """Calculate standard deviation"""
    return variance(data) ** 0.5

# ═══════════════════════════════════════════════════════════════════
# DATA PROCESSING FUNCTIONS
# ═══════════════════════════════════════════════════════════════════
def normalize(data):
    """Min-max normalization to [0, 1]"""
    min_val, max_val = min(data), max(data)
    return [(x - min_val) / (max_val - min_val) for x in data]

def standardize(data):
    """Z-score standardization"""
    avg = mean(data)
    std = std_dev(data)
    return [(x - avg) / std for x in data]

def remove_outliers(data, threshold=2):
    """Remove values beyond threshold standard deviations"""
    avg = mean(data)
    std = std_dev(data)
    return [x for x in data if abs((x - avg) / std) <= threshold]

# ═══════════════════════════════════════════════════════════════════
# UTILITY FUNCTIONS
# ═══════════════════════════════════════════════════════════════════
def chunk_list(lst, chunk_size):
    """Split list into chunks of specified size"""
    return [lst[i:i + chunk_size] for i in range(0, len(lst), chunk_size)]

def flatten(nested_list):
    """Flatten a nested list"""
    return [item for sublist in nested_list for item in sublist]

def unique(data):
    """Return unique values preserving order"""
    seen = set()
    return [x for x in data if not (x in seen or seen.add(x))]
```

---

## 12. Latihan

### Latihan 1: Basic Functions

```
SOAL:

1. Buat fungsi `celsius_to_fahrenheit(c)` dan `fahrenheit_to_celsius(f)`

2. Buat fungsi `is_prime(n)` yang mengembalikan True jika n prima

3. Buat fungsi `factorial(n)` menggunakan:
   a) Loop (iteratif)
   b) Recursion (rekursif)

4. Buat fungsi `fibonacci(n)` yang mengembalikan n bilangan Fibonacci pertama
```

### Latihan 2: Advanced Functions

```
SOAL:

1. Buat fungsi dengan *args:
   calculate_average(*numbers) → kembalikan rata-rata

2. Buat fungsi dengan **kwargs:
   create_profile(**info) → kembalikan formatted string profil

3. Buat decorator @timer yang mengukur waktu eksekusi fungsi

4. Buat fungsi lambda untuk sorting list of dicts:
   students = [{"name": "Alice", "grade": 85}, ...]
   Sort by grade descending
```

---

## 13. Rangkuman

```
RINGKASAN FUNCTIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BASIC FUNCTION                                                     │
│     def function_name(parameters):                                    │
│         return result                                                 │
│                                                                         │
│  2. PARAMETERS                                                         │
│     • Positional: func(a, b)                                         │
│     • Keyword: func(a=1, b=2)                                        │
│     • Default: def func(x, y=10)                                     │
│     • *args: variable positional                                     │
│     • **kwargs: variable keyword                                     │
│                                                                         │
│  3. LAMBDA                                                             │
│     lambda x: x ** 2                                                  │
│     Short, anonymous, single expression                              │
│                                                                         │
│  4. SCOPE (LEGB)                                                       │
│     Local → Enclosing → Global → Built-in                            │
│     Use 'global' and 'nonlocal' to modify outer scope               │
│                                                                         │
│  5. RECURSION                                                          │
│     Function calls itself                                             │
│     Must have: base case + recursive case + progress                 │
│                                                                         │
│  6. DECORATORS                                                         │
│     @decorator modifies function behavior                            │
│     Useful for timing, logging, validation                           │
│                                                                         │
│  7. DOCUMENTATION                                                      │
│     Docstrings: """Description"""                                    │
│     Type hints: def func(x: int) -> str                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 14. Referensi

1. Python Official Tutorial - Functions: https://docs.python.org/3/tutorial/controlflow.html#defining-functions
2. Real Python - Functions: https://realpython.com/defining-your-own-python-function/

---

## 15. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**File Handling**
- Reading and writing files
- CSV and JSON files
- Context managers (with statement)
- Working with directories
