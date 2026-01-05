# NumPy Basics
**Persona:** Dr. Budi Hartono, S.Kom., M.Kom., Ph.D.
**Mata Kuliah:** Pemrograman Dasar Sains Data
**Kode:** 01056
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Beginner to Intermediate
**Keywords:** NumPy, ndarray, array, vectorization, broadcasting, matrix, linear algebra

---

## 1. Apa itu NumPy?

```
NUMPY - NUMERICAL PYTHON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NumPy adalah library fundamental untuk computing numerik di Python.  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WHY NUMPY?                                                            │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │      FAST         │  │   MEMORY          │  │   VECTORIZED      │  │
│  │                   │  │   EFFICIENT       │  │   OPERATIONS      │  │
│  │  Implemented in   │  │                   │  │                   │  │
│  │  C, much faster   │  │  Contiguous       │  │  No explicit      │  │
│  │  than pure Python │  │  memory layout    │  │  loops needed     │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SPEED COMPARISON:                                                     │
│                                                                         │
│  Python List:  for loop over 1M elements → ~500 ms                    │
│  NumPy Array:  vectorized operation     → ~5 ms (100x faster!)       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FOUNDATION FOR DATA SCIENCE:                                          │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    Pandas      Scikit-learn    TensorFlow      Matplotlib       │   │
│  │       │              │              │              │            │   │
│  │       └──────────────┴──────────────┴──────────────┘            │   │
│  │                          │                                       │   │
│  │                    ┌─────▼─────┐                                │   │
│  │                    │   NumPy   │   ← Foundation                 │   │
│  │                    └───────────┘                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Creating Arrays

```python
# NUMPY ARRAYS

import numpy as np

# ═══════════════════════════════════════════════════════════════════
# CREATING ARRAYS
# ═══════════════════════════════════════════════════════════════════
# From Python list
arr = np.array([1, 2, 3, 4, 5])
print(arr)                    # [1 2 3 4 5]
print(type(arr))              # <class 'numpy.ndarray'>

# 2D array (matrix)
matrix = np.array([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
])
print(matrix)

# 3D array
cube = np.array([
    [[1, 2], [3, 4]],
    [[5, 6], [7, 8]]
])

# ═══════════════════════════════════════════════════════════════════
# ARRAY CREATION FUNCTIONS
# ═══════════════════════════════════════════════════════════════════
# Zeros and ones
zeros = np.zeros((3, 4))      # 3x4 matrix of zeros
ones = np.ones((2, 3))        # 2x3 matrix of ones
full = np.full((2, 2), 7)     # 2x2 matrix filled with 7

# Identity matrix
identity = np.eye(3)          # 3x3 identity matrix

# Range
arr = np.arange(0, 10, 2)     # [0, 2, 4, 6, 8] (start, stop, step)
arr = np.linspace(0, 1, 5)    # [0, 0.25, 0.5, 0.75, 1] (evenly spaced)

# Random
rand = np.random.rand(3, 3)           # Uniform [0, 1)
randn = np.random.randn(3, 3)         # Standard normal
randint = np.random.randint(0, 10, (3, 3))  # Random integers

# Empty and like
empty = np.empty((2, 3))              # Uninitialized
zeros_like = np.zeros_like(matrix)    # Same shape as matrix

# ═══════════════════════════════════════════════════════════════════
# DATA TYPES
# ═══════════════════════════════════════════════════════════════════
# Specify dtype
arr_int = np.array([1, 2, 3], dtype=np.int32)
arr_float = np.array([1, 2, 3], dtype=np.float64)
arr_bool = np.array([1, 0, 1], dtype=np.bool_)

# Common dtypes
# int8, int16, int32, int64
# float16, float32, float64
# bool_, complex64

# Check and convert dtype
print(arr.dtype)              # int64
arr_converted = arr.astype(np.float32)
```

---

## 3. Array Attributes

```python
# ARRAY ATTRIBUTES

import numpy as np

arr = np.array([[1, 2, 3, 4],
                [5, 6, 7, 8],
                [9, 10, 11, 12]])

# ═══════════════════════════════════════════════════════════════════
# SHAPE AND DIMENSIONS
# ═══════════════════════════════════════════════════════════════════
print(arr.shape)      # (3, 4) - 3 rows, 4 columns
print(arr.ndim)       # 2 - number of dimensions
print(arr.size)       # 12 - total number of elements
print(arr.dtype)      # int64 - data type
print(arr.itemsize)   # 8 - bytes per element
print(arr.nbytes)     # 96 - total bytes (size × itemsize)

# ═══════════════════════════════════════════════════════════════════
# SHAPE VISUALIZATION
# ═══════════════════════════════════════════════════════════════════
#
#   1D Array: shape = (5,)
#   [1, 2, 3, 4, 5]
#   └───────────────┘
#          5
#
#   2D Array: shape = (3, 4)
#   [[1,  2,  3,  4],     │ 3 rows
#    [5,  6,  7,  8],     │
#    [9, 10, 11, 12]]     │
#    └────────────┘
#        4 columns
#
#   3D Array: shape = (2, 3, 4)
#   [[[...], [...], [...]],    │ 2 "blocks"
#    [[...], [...], [...]]]    │
#           └─────────┘
#            3 × 4 each
```

---

## 4. Array Indexing and Slicing

```python
# INDEXING AND SLICING

import numpy as np

# ═══════════════════════════════════════════════════════════════════
# 1D ARRAY INDEXING
# ═══════════════════════════════════════════════════════════════════
arr = np.array([10, 20, 30, 40, 50])
#                0   1   2   3   4
#               -5  -4  -3  -2  -1

print(arr[0])         # 10 (first)
print(arr[-1])        # 50 (last)
print(arr[1:4])       # [20, 30, 40] (slice)
print(arr[::2])       # [10, 30, 50] (every 2nd)
print(arr[::-1])      # [50, 40, 30, 20, 10] (reverse)

# ═══════════════════════════════════════════════════════════════════
# 2D ARRAY INDEXING
# ═══════════════════════════════════════════════════════════════════
matrix = np.array([
    [1, 2, 3, 4],
    [5, 6, 7, 8],
    [9, 10, 11, 12]
])
#  row 0: [1,  2,  3,  4]
#  row 1: [5,  6,  7,  8]
#  row 2: [9, 10, 11, 12]
#  col:    0   1   2   3

# Single element: matrix[row, col]
print(matrix[0, 0])       # 1
print(matrix[1, 2])       # 7
print(matrix[-1, -1])     # 12

# Entire row or column
print(matrix[0])          # [1, 2, 3, 4] (first row)
print(matrix[0, :])       # [1, 2, 3, 4] (same)
print(matrix[:, 0])       # [1, 5, 9] (first column)
print(matrix[:, -1])      # [4, 8, 12] (last column)

# Slicing
print(matrix[0:2, 1:3])   # [[2, 3], [6, 7]]
print(matrix[1:, :2])     # [[5, 6], [9, 10]]

# ═══════════════════════════════════════════════════════════════════
# FANCY INDEXING
# ═══════════════════════════════════════════════════════════════════
arr = np.array([10, 20, 30, 40, 50])

# Index with array
indices = np.array([0, 2, 4])
print(arr[indices])       # [10, 30, 50]

# Index with list
print(arr[[0, 2, 4]])     # [10, 30, 50]

# 2D fancy indexing
matrix = np.array([[1, 2], [3, 4], [5, 6]])
print(matrix[[0, 2], 0])  # [1, 5] (rows 0 and 2, column 0)

# ═══════════════════════════════════════════════════════════════════
# BOOLEAN INDEXING
# ═══════════════════════════════════════════════════════════════════
arr = np.array([1, 2, 3, 4, 5, 6, 7, 8])

# Create boolean mask
mask = arr > 4
print(mask)               # [False False False False True True True True]

# Apply mask
print(arr[mask])          # [5, 6, 7, 8]
print(arr[arr > 4])       # [5, 6, 7, 8] (direct)

# Complex conditions
print(arr[(arr > 2) & (arr < 6)])   # [3, 4, 5]
print(arr[(arr < 3) | (arr > 6)])   # [1, 2, 7, 8]
```

---

## 5. Array Reshaping

```python
# RESHAPING ARRAYS

import numpy as np

# ═══════════════════════════════════════════════════════════════════
# RESHAPE
# ═══════════════════════════════════════════════════════════════════
arr = np.arange(12)       # [0, 1, 2, ..., 11]

# Reshape to 2D
matrix = arr.reshape(3, 4)    # 3 rows, 4 columns
print(matrix)
# [[ 0  1  2  3]
#  [ 4  5  6  7]
#  [ 8  9 10 11]]

# Use -1 for auto-calculate
matrix = arr.reshape(3, -1)   # 3 rows, auto columns
matrix = arr.reshape(-1, 4)   # auto rows, 4 columns

# ═══════════════════════════════════════════════════════════════════
# FLATTEN AND RAVEL
# ═══════════════════════════════════════════════════════════════════
matrix = np.array([[1, 2, 3], [4, 5, 6]])

# Flatten to 1D
flat = matrix.flatten()       # Returns copy
print(flat)                   # [1 2 3 4 5 6]

# Ravel - returns view if possible (more efficient)
raveled = matrix.ravel()      # Returns view

# ═══════════════════════════════════════════════════════════════════
# TRANSPOSE
# ═══════════════════════════════════════════════════════════════════
matrix = np.array([[1, 2, 3],
                   [4, 5, 6]])

# Transpose (swap rows and columns)
transposed = matrix.T
print(transposed)
# [[1 4]
#  [2 5]
#  [3 6]]

# Equivalent
transposed = np.transpose(matrix)

# ═══════════════════════════════════════════════════════════════════
# ADDING/REMOVING DIMENSIONS
# ═══════════════════════════════════════════════════════════════════
arr = np.array([1, 2, 3])     # Shape: (3,)

# Add dimension
row = arr[np.newaxis, :]      # Shape: (1, 3)
col = arr[:, np.newaxis]      # Shape: (3, 1)

# Using reshape
row = arr.reshape(1, -1)      # Shape: (1, 3)
col = arr.reshape(-1, 1)      # Shape: (3, 1)

# Expand dims
expanded = np.expand_dims(arr, axis=0)   # Shape: (1, 3)
expanded = np.expand_dims(arr, axis=1)   # Shape: (3, 1)

# Squeeze (remove dimensions of size 1)
squeezed = expanded.squeeze()            # Back to (3,)

# ═══════════════════════════════════════════════════════════════════
# STACKING AND SPLITTING
# ═══════════════════════════════════════════════════════════════════
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

# Vertical stack
vstack = np.vstack([a, b])
# [[1 2 3]
#  [4 5 6]]

# Horizontal stack
hstack = np.hstack([a, b])
# [1 2 3 4 5 6]

# Concatenate
concat = np.concatenate([a, b])          # Same as hstack for 1D
concat = np.concatenate([vstack, vstack], axis=0)  # Stack vertically

# Split
arr = np.array([1, 2, 3, 4, 5, 6])
split = np.split(arr, 3)      # [array([1,2]), array([3,4]), array([5,6])]
```

---

## 6. Array Operations

```python
# ARRAY OPERATIONS

import numpy as np

# ═══════════════════════════════════════════════════════════════════
# ARITHMETIC OPERATIONS (Element-wise)
# ═══════════════════════════════════════════════════════════════════
a = np.array([1, 2, 3, 4])
b = np.array([5, 6, 7, 8])

# Basic arithmetic
print(a + b)      # [6 8 10 12]
print(a - b)      # [-4 -4 -4 -4]
print(a * b)      # [5 12 21 32]
print(a / b)      # [0.2 0.33 0.43 0.5]
print(a ** 2)     # [1 4 9 16]
print(a // 2)     # [0 1 1 2] (floor division)
print(a % 2)      # [1 0 1 0] (modulo)

# With scalar
print(a + 10)     # [11 12 13 14]
print(a * 2)      # [2 4 6 8]

# ═══════════════════════════════════════════════════════════════════
# COMPARISON OPERATIONS
# ═══════════════════════════════════════════════════════════════════
a = np.array([1, 2, 3, 4, 5])

print(a > 3)          # [False False False True True]
print(a == 3)         # [False False True False False]
print(a != 3)         # [True True False True True]

# Between arrays
b = np.array([1, 3, 2, 5, 4])
print(a > b)          # [False False True False True]

# ═══════════════════════════════════════════════════════════════════
# UNIVERSAL FUNCTIONS (ufuncs)
# ═══════════════════════════════════════════════════════════════════
a = np.array([1, 4, 9, 16])

# Math functions
print(np.sqrt(a))         # [1 2 3 4]
print(np.exp(a))          # [e^1 e^4 e^9 e^16]
print(np.log(a))          # Natural log
print(np.log10(a))        # Log base 10
print(np.abs(a))          # Absolute value
print(np.power(a, 2))     # Square

# Trigonometric
angles = np.array([0, np.pi/4, np.pi/2, np.pi])
print(np.sin(angles))
print(np.cos(angles))
print(np.tan(angles))

# Rounding
arr = np.array([1.2, 2.5, 3.7, 4.1])
print(np.round(arr))      # [1 2 4 4]
print(np.floor(arr))      # [1 2 3 4]
print(np.ceil(arr))       # [2 3 4 5]

# ═══════════════════════════════════════════════════════════════════
# AGGREGATE FUNCTIONS
# ═══════════════════════════════════════════════════════════════════
arr = np.array([1, 2, 3, 4, 5])

print(np.sum(arr))        # 15
print(np.prod(arr))       # 120
print(np.mean(arr))       # 3.0
print(np.std(arr))        # 1.414...
print(np.var(arr))        # 2.0
print(np.min(arr))        # 1
print(np.max(arr))        # 5
print(np.argmin(arr))     # 0 (index of min)
print(np.argmax(arr))     # 4 (index of max)

# For 2D arrays with axis
matrix = np.array([[1, 2, 3],
                   [4, 5, 6]])

print(np.sum(matrix))           # 21 (all)
print(np.sum(matrix, axis=0))   # [5 7 9] (column sums)
print(np.sum(matrix, axis=1))   # [6 15] (row sums)
```

---

## 7. Broadcasting

```
BROADCASTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Broadcasting = mekanisme NumPy untuk operasi array dengan shape      │
│  berbeda. NumPy "memperluas" array yang lebih kecil agar cocok.       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RULE 1: Jika dimensi berbeda, array dengan dimensi lebih sedikit     │
│          diberi 1 di sebelah kiri.                                    │
│                                                                         │
│  Shape (3,) + Shape (3, 4)                                            │
│        ↓                                                               │
│  Shape (1, 3) + Shape (3, 4)                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RULE 2: Array dengan dimension size 1 akan di-"stretch" untuk cocok. │
│                                                                         │
│  Shape (1, 3) + Shape (3, 4)                                          │
│        ↓                                                               │
│  Shape (3, 3) - ERROR! 3 != 4                                         │
│                                                                         │
│  Shape (1, 4) + Shape (3, 4)                                          │
│        ↓                                                               │
│  Shape (3, 4) + Shape (3, 4) ✓                                        │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  VISUALIZATION:                                                        │
│                                                                         │
│  A = [1, 2, 3]        Shape: (3,)                                     │
│  B = [[1],            Shape: (3, 1)                                   │
│       [2],                                                             │
│       [3]]                                                             │
│                                                                         │
│  A + B = [[1+1, 2+1, 3+1],    Shape: (3, 3)                          │
│           [1+2, 2+2, 3+2],                                            │
│           [1+3, 2+3, 3+3]]                                            │
│                                                                         │
│        = [[2, 3, 4],                                                  │
│           [3, 4, 5],                                                  │
│           [4, 5, 6]]                                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```python
# BROADCASTING EXAMPLES

import numpy as np

# Scalar broadcasting
arr = np.array([1, 2, 3])
print(arr + 10)           # [11, 12, 13]
# [1, 2, 3] + 10 → [1, 2, 3] + [10, 10, 10]

# 1D and 2D
a = np.array([1, 2, 3])
b = np.array([[1], [2], [3]])

print(a + b)
# [[2, 3, 4],
#  [3, 4, 5],
#  [4, 5, 6]]

# Practical: normalize data
data = np.array([[1, 2, 3],
                 [4, 5, 6]])

# Subtract column means
col_means = data.mean(axis=0)    # [2.5, 3.5, 4.5]
normalized = data - col_means
print(normalized)
# [[-1.5, -1.5, -1.5],
#  [ 1.5,  1.5,  1.5]]

# Practical: outer product
x = np.array([1, 2, 3])
y = np.array([10, 20])
outer = x[:, np.newaxis] * y     # Shape: (3, 1) * (2,) → (3, 2)
print(outer)
# [[10, 20],
#  [20, 40],
#  [30, 60]]
```

---

## 8. Linear Algebra

```python
# LINEAR ALGEBRA

import numpy as np

# ═══════════════════════════════════════════════════════════════════
# MATRIX MULTIPLICATION
# ═══════════════════════════════════════════════════════════════════
A = np.array([[1, 2],
              [3, 4]])

B = np.array([[5, 6],
              [7, 8]])

# Dot product / matrix multiplication
C = np.dot(A, B)
C = A @ B                 # Preferred (Python 3.5+)
print(C)
# [[19 22]
#  [43 50]]

# Element-wise multiplication (NOT matrix mult!)
print(A * B)
# [[ 5 12]
#  [21 32]]

# ═══════════════════════════════════════════════════════════════════
# VECTOR OPERATIONS
# ═══════════════════════════════════════════════════════════════════
v1 = np.array([1, 2, 3])
v2 = np.array([4, 5, 6])

# Dot product
dot = np.dot(v1, v2)      # 1*4 + 2*5 + 3*6 = 32

# Cross product
cross = np.cross(v1, v2)  # [2*6-3*5, 3*4-1*6, 1*5-2*4] = [-3, 6, -3]

# Norm (magnitude)
norm = np.linalg.norm(v1) # sqrt(1^2 + 2^2 + 3^2) = 3.74

# ═══════════════════════════════════════════════════════════════════
# MATRIX OPERATIONS
# ═══════════════════════════════════════════════════════════════════
A = np.array([[1, 2],
              [3, 4]])

# Transpose
print(A.T)

# Trace (sum of diagonal)
print(np.trace(A))        # 1 + 4 = 5

# Determinant
print(np.linalg.det(A))   # 1*4 - 2*3 = -2

# Inverse
print(np.linalg.inv(A))

# Rank
print(np.linalg.matrix_rank(A))

# ═══════════════════════════════════════════════════════════════════
# SOLVING LINEAR EQUATIONS
# ═══════════════════════════════════════════════════════════════════
# Solve Ax = b
# 2x + y = 5
# x + 3y = 7

A = np.array([[2, 1],
              [1, 3]])
b = np.array([5, 7])

x = np.linalg.solve(A, b)
print(x)                  # [1.6, 1.8]

# Verify
print(A @ x)              # [5, 7] ≈ b

# ═══════════════════════════════════════════════════════════════════
# EIGENVALUES AND EIGENVECTORS
# ═══════════════════════════════════════════════════════════════════
A = np.array([[4, 2],
              [1, 3]])

eigenvalues, eigenvectors = np.linalg.eig(A)
print("Eigenvalues:", eigenvalues)
print("Eigenvectors:\n", eigenvectors)
```

---

## 9. Statistical Functions

```python
# STATISTICAL FUNCTIONS

import numpy as np

# Sample data
data = np.array([23, 45, 67, 12, 34, 56, 78, 89, 90, 32])

# ═══════════════════════════════════════════════════════════════════
# BASIC STATISTICS
# ═══════════════════════════════════════════════════════════════════
print(f"Mean: {np.mean(data)}")           # 52.6
print(f"Median: {np.median(data)}")       # 50.5
print(f"Std Dev: {np.std(data)}")         # 26.14
print(f"Variance: {np.var(data)}")        # 683.44
print(f"Min: {np.min(data)}")             # 12
print(f"Max: {np.max(data)}")             # 90
print(f"Range: {np.ptp(data)}")           # 78 (peak to peak)

# ═══════════════════════════════════════════════════════════════════
# PERCENTILES AND QUANTILES
# ═══════════════════════════════════════════════════════════════════
print(f"25th percentile: {np.percentile(data, 25)}")
print(f"50th percentile: {np.percentile(data, 50)}")   # Same as median
print(f"75th percentile: {np.percentile(data, 75)}")
print(f"Quantiles: {np.quantile(data, [0.25, 0.5, 0.75])}")

# ═══════════════════════════════════════════════════════════════════
# CORRELATION AND COVARIANCE
# ═══════════════════════════════════════════════════════════════════
x = np.array([1, 2, 3, 4, 5])
y = np.array([2, 4, 5, 4, 5])

# Correlation coefficient
corr = np.corrcoef(x, y)
print(corr)
# [[1.   0.82]
#  [0.82 1.  ]]

# Covariance
cov = np.cov(x, y)
print(cov)

# ═══════════════════════════════════════════════════════════════════
# HISTOGRAM
# ═══════════════════════════════════════════════════════════════════
data = np.random.randn(1000)

# Get histogram
counts, bin_edges = np.histogram(data, bins=10)
print("Counts:", counts)
print("Bins:", bin_edges)

# ═══════════════════════════════════════════════════════════════════
# CUMULATIVE FUNCTIONS
# ═══════════════════════════════════════════════════════════════════
arr = np.array([1, 2, 3, 4, 5])

print(np.cumsum(arr))     # [1, 3, 6, 10, 15] (cumulative sum)
print(np.cumprod(arr))    # [1, 2, 6, 24, 120] (cumulative product)
print(np.diff(arr))       # [1, 1, 1, 1] (differences)
```

---

## 10. Random Module

```python
# NUMPY RANDOM

import numpy as np

# Set seed for reproducibility
np.random.seed(42)

# ═══════════════════════════════════════════════════════════════════
# RANDOM NUMBER GENERATION
# ═══════════════════════════════════════════════════════════════════
# Uniform distribution [0, 1)
rand = np.random.rand(3, 4)           # 3x4 array

# Standard normal distribution (mean=0, std=1)
randn = np.random.randn(3, 4)

# Random integers
randint = np.random.randint(0, 100, size=(3, 4))   # [0, 100)

# Random floats in range
uniform = np.random.uniform(10, 20, size=(3, 4))   # [10, 20)

# Normal distribution with custom mean and std
normal = np.random.normal(loc=50, scale=10, size=100)

# ═══════════════════════════════════════════════════════════════════
# RANDOM CHOICE AND SHUFFLE
# ═══════════════════════════════════════════════════════════════════
arr = np.array([10, 20, 30, 40, 50])

# Random choice
choice = np.random.choice(arr, size=3)                    # With replacement
choice = np.random.choice(arr, size=3, replace=False)     # Without replacement

# Weighted choice
weights = [0.1, 0.1, 0.3, 0.3, 0.2]
choice = np.random.choice(arr, size=3, p=weights)

# Shuffle (in place)
np.random.shuffle(arr)

# Permutation (returns new array)
perm = np.random.permutation(arr)

# ═══════════════════════════════════════════════════════════════════
# OTHER DISTRIBUTIONS
# ═══════════════════════════════════════════════════════════════════
# Binomial
binom = np.random.binomial(n=10, p=0.5, size=100)

# Poisson
poisson = np.random.poisson(lam=5, size=100)

# Exponential
exp = np.random.exponential(scale=1.0, size=100)

# ═══════════════════════════════════════════════════════════════════
# NEW RANDOM GENERATOR (Recommended for NumPy >= 1.17)
# ═══════════════════════════════════════════════════════════════════
rng = np.random.default_rng(seed=42)

# Same methods
rand = rng.random((3, 4))
integers = rng.integers(0, 100, size=(3, 4))
normal = rng.normal(0, 1, size=100)
choice = rng.choice([1, 2, 3, 4, 5], size=3)
```

---

## 11. Latihan

### Latihan 1: Array Operations

```
SOAL:

1. Buat array 1D berisi 20 angka random antara 1-100
   - Hitung mean, std, min, max
   - Reshape menjadi 4x5 matrix
   - Hitung sum per kolom dan per baris

2. Buat 3x3 matrix dengan angka 1-9
   - Transpose matrix
   - Hitung determinan dan inverse
   - Verify: A @ A_inv = Identity
```

### Latihan 2: Data Processing

```
SOAL:

1. Generate 1000 data points dari distribusi normal (mean=50, std=15)
   - Hitung statistik deskriptif
   - Filter data yang di dalam 2 std dari mean
   - Normalisasi data ke range [0, 1]

2. Buat outer product table perkalian 1-10
   - Buat 2 array [1, 2, ..., 10]
   - Gunakan broadcasting untuk membuat tabel 10x10
```

---

## 12. Rangkuman

```
RINGKASAN NUMPY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CREATING ARRAYS                                                    │
│     np.array(), np.zeros(), np.ones(), np.arange(), np.linspace()    │
│                                                                         │
│  2. ARRAY ATTRIBUTES                                                   │
│     shape, ndim, size, dtype                                          │
│                                                                         │
│  3. INDEXING & SLICING                                                 │
│     arr[i, j], arr[start:stop:step]                                   │
│     Boolean indexing: arr[arr > 5]                                    │
│                                                                         │
│  4. RESHAPING                                                          │
│     reshape(), flatten(), T (transpose), vstack(), hstack()          │
│                                                                         │
│  5. OPERATIONS                                                         │
│     Element-wise: +, -, *, /, **                                      │
│     Aggregate: sum(), mean(), std(), min(), max()                    │
│                                                                         │
│  6. BROADCASTING                                                       │
│     Automatic shape expansion for operations                          │
│                                                                         │
│  7. LINEAR ALGEBRA                                                     │
│     @ (matmul), np.dot(), np.linalg.inv(), np.linalg.solve()        │
│                                                                         │
│  8. STATISTICS                                                         │
│     mean, median, std, var, percentile, corrcoef                     │
│                                                                         │
│  9. RANDOM                                                             │
│     rand, randn, randint, normal, choice, shuffle                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 13. Referensi

1. NumPy Official Documentation: https://numpy.org/doc/
2. NumPy Quickstart: https://numpy.org/doc/stable/user/quickstart.html

---

## 14. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Pandas Basics**
- Series and DataFrame
- Data loading and exploration
- Selection and filtering
- Basic data manipulation
