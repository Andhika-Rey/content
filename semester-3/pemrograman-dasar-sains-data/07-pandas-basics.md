# Pandas Basics
**Persona:** Dr. Budi Hartono, S.Kom., M.Kom., Ph.D.
**Mata Kuliah:** Pemrograman Dasar Sains Data
**Kode:** 01056
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Beginner to Intermediate
**Keywords:** Pandas, DataFrame, Series, data analysis, CSV, Excel, indexing, selection

---

## 1. Apa itu Pandas?

```
PANDAS - PYTHON DATA ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Pandas adalah library untuk analisis dan manipulasi data tabular.    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KEY FEATURES:                                                         │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │   DATAFRAME       │  │   DATA LOADING    │  │   DATA CLEANING   │  │
│  │                   │  │                   │  │                   │  │
│  │  2D labeled data  │  │  CSV, Excel,      │  │  Missing values,  │  │
│  │  structure (like  │  │  SQL, JSON, etc.  │  │  duplicates,      │  │
│  │  Excel/SQL table) │  │                   │  │  type conversion  │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │   SELECTION       │  │   AGGREGATION     │  │   MERGING         │  │
│  │                   │  │                   │  │                   │  │
│  │  Select rows,     │  │  groupby, pivot,  │  │  join, merge,     │  │
│  │  columns, filter  │  │  statistics       │  │  concatenate      │  │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TWO MAIN DATA STRUCTURES:                                             │
│                                                                         │
│  SERIES (1D)                   DATAFRAME (2D)                          │
│  ┌─────┬───────┐              ┌─────┬───────┬───────┬───────┐         │
│  │index│ value │              │     │ col_A │ col_B │ col_C │         │
│  ├─────┼───────┤              ├─────┼───────┼───────┼───────┤         │
│  │  0  │  10   │              │  0  │  1    │  a    │ True  │         │
│  │  1  │  20   │              │  1  │  2    │  b    │ False │         │
│  │  2  │  30   │              │  2  │  3    │  c    │ True  │         │
│  └─────┴───────┘              └─────┴───────┴───────┴───────┘         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Series

```python
# PANDAS SERIES - 1D Labeled Array

import pandas as pd
import numpy as np

# ═══════════════════════════════════════════════════════════════════
# CREATING SERIES
# ═══════════════════════════════════════════════════════════════════
# From list
s = pd.Series([10, 20, 30, 40, 50])
print(s)
# 0    10
# 1    20
# 2    30
# 3    40
# 4    50
# dtype: int64

# With custom index
s = pd.Series([10, 20, 30], index=['a', 'b', 'c'])
print(s)
# a    10
# b    20
# c    30

# From dictionary
data = {'apple': 100, 'banana': 200, 'cherry': 150}
s = pd.Series(data)
print(s)

# From NumPy array
s = pd.Series(np.random.randn(5))

# ═══════════════════════════════════════════════════════════════════
# SERIES ATTRIBUTES
# ═══════════════════════════════════════════════════════════════════
s = pd.Series([10, 20, 30], index=['a', 'b', 'c'], name='values')

print(s.values)       # [10 20 30] (numpy array)
print(s.index)        # Index(['a', 'b', 'c'], dtype='object')
print(s.dtype)        # int64
print(s.name)         # 'values'
print(s.shape)        # (3,)
print(len(s))         # 3

# ═══════════════════════════════════════════════════════════════════
# ACCESSING ELEMENTS
# ═══════════════════════════════════════════════════════════════════
s = pd.Series([10, 20, 30, 40], index=['a', 'b', 'c', 'd'])

# By label
print(s['a'])         # 10
print(s[['a', 'c']])  # Multiple labels

# By position
print(s.iloc[0])      # 10 (first)
print(s.iloc[-1])     # 40 (last)
print(s.iloc[0:2])    # First two

# By label (explicit)
print(s.loc['a'])     # 10
print(s.loc['a':'c']) # a, b, c (inclusive!)

# Boolean indexing
print(s[s > 20])      # Elements > 20

# ═══════════════════════════════════════════════════════════════════
# SERIES OPERATIONS
# ═══════════════════════════════════════════════════════════════════
s = pd.Series([1, 2, 3, 4, 5])

# Arithmetic (element-wise)
print(s + 10)         # Add 10 to each
print(s * 2)          # Multiply by 2

# Statistics
print(s.sum())        # 15
print(s.mean())       # 3.0
print(s.std())        # 1.58
print(s.min())        # 1
print(s.max())        # 5
print(s.describe())   # Summary statistics

# Apply function
print(s.apply(lambda x: x ** 2))  # Square each
```

---

## 3. DataFrame

```python
# PANDAS DATAFRAME - 2D Labeled Data Structure

import pandas as pd

# ═══════════════════════════════════════════════════════════════════
# CREATING DATAFRAME
# ═══════════════════════════════════════════════════════════════════
# From dictionary
data = {
    'name': ['Alice', 'Bob', 'Charlie', 'David'],
    'age': [25, 30, 35, 28],
    'city': ['Jakarta', 'Bandung', 'Surabaya', 'Medan']
}

df = pd.DataFrame(data)
print(df)
#       name  age      city
# 0    Alice   25   Jakarta
# 1      Bob   30   Bandung
# 2  Charlie   35  Surabaya
# 3    David   28     Medan

# With custom index
df = pd.DataFrame(data, index=['a', 'b', 'c', 'd'])

# From list of dictionaries
data = [
    {'name': 'Alice', 'age': 25},
    {'name': 'Bob', 'age': 30},
    {'name': 'Charlie', 'age': 35}
]
df = pd.DataFrame(data)

# From 2D NumPy array
import numpy as np
arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
df = pd.DataFrame(arr, columns=['A', 'B', 'C'])

# ═══════════════════════════════════════════════════════════════════
# DATAFRAME ATTRIBUTES
# ═══════════════════════════════════════════════════════════════════
print(df.shape)       # (3, 3) - rows, columns
print(df.columns)     # Index(['A', 'B', 'C'])
print(df.index)       # RangeIndex(start=0, stop=3, step=1)
print(df.dtypes)      # Data type of each column
print(df.values)      # 2D numpy array
print(df.info())      # Summary info
print(df.describe())  # Statistical summary

# ═══════════════════════════════════════════════════════════════════
# VIEWING DATA
# ═══════════════════════════════════════════════════════════════════
print(df.head())      # First 5 rows
print(df.head(3))     # First 3 rows
print(df.tail())      # Last 5 rows
print(df.sample(2))   # Random 2 rows
```

---

## 4. Loading and Saving Data

```python
# LOADING AND SAVING DATA

import pandas as pd

# ═══════════════════════════════════════════════════════════════════
# READING CSV
# ═══════════════════════════════════════════════════════════════════
# Basic read
df = pd.read_csv('data.csv')

# Common parameters
df = pd.read_csv('data.csv',
    sep=',',                    # Delimiter
    header=0,                   # Row number for column names
    names=['col1', 'col2'],     # Custom column names
    index_col='id',             # Use column as index
    usecols=['col1', 'col2'],   # Read specific columns
    dtype={'age': int},         # Specify data types
    na_values=['NA', 'N/A'],    # Values to treat as NaN
    parse_dates=['date_col'],   # Parse as datetime
    nrows=100,                  # Read first 100 rows
    skiprows=5,                 # Skip first 5 rows
    encoding='utf-8'            # File encoding
)

# ═══════════════════════════════════════════════════════════════════
# READING EXCEL
# ═══════════════════════════════════════════════════════════════════
df = pd.read_excel('data.xlsx')

# With options
df = pd.read_excel('data.xlsx',
    sheet_name='Sheet1',        # Specific sheet
    header=0,
    usecols='A:C',              # Columns A to C
    engine='openpyxl'           # For .xlsx files
)

# Read all sheets
all_sheets = pd.read_excel('data.xlsx', sheet_name=None)
# Returns dict: {'Sheet1': df1, 'Sheet2': df2, ...}

# ═══════════════════════════════════════════════════════════════════
# READING JSON
# ═══════════════════════════════════════════════════════════════════
df = pd.read_json('data.json')

# From JSON string
json_str = '[{"name": "Alice", "age": 25}, {"name": "Bob", "age": 30}]'
df = pd.read_json(json_str)

# ═══════════════════════════════════════════════════════════════════
# READING SQL
# ═══════════════════════════════════════════════════════════════════
import sqlite3

conn = sqlite3.connect('database.db')
df = pd.read_sql('SELECT * FROM users', conn)
df = pd.read_sql_table('users', conn)
df = pd.read_sql_query('SELECT name, age FROM users WHERE age > 25', conn)
conn.close()

# ═══════════════════════════════════════════════════════════════════
# SAVING DATA
# ═══════════════════════════════════════════════════════════════════
# To CSV
df.to_csv('output.csv', index=False)

# To Excel
df.to_excel('output.xlsx', sheet_name='Data', index=False)

# To JSON
df.to_json('output.json', orient='records', indent=4)

# To SQL
conn = sqlite3.connect('database.db')
df.to_sql('users', conn, if_exists='replace', index=False)
conn.close()
```

---

## 5. Selection and Indexing

```python
# SELECTION AND INDEXING

import pandas as pd

df = pd.DataFrame({
    'name': ['Alice', 'Bob', 'Charlie', 'David'],
    'age': [25, 30, 35, 28],
    'city': ['Jakarta', 'Bandung', 'Surabaya', 'Medan'],
    'salary': [50000, 60000, 70000, 55000]
})

# ═══════════════════════════════════════════════════════════════════
# SELECTING COLUMNS
# ═══════════════════════════════════════════════════════════════════
# Single column (returns Series)
print(df['name'])
print(df.name)                    # Dot notation (if no spaces)

# Multiple columns (returns DataFrame)
print(df[['name', 'age']])

# ═══════════════════════════════════════════════════════════════════
# SELECTING ROWS BY POSITION (.iloc)
# ═══════════════════════════════════════════════════════════════════
print(df.iloc[0])                 # First row (Series)
print(df.iloc[[0, 2]])            # Rows 0 and 2 (DataFrame)
print(df.iloc[0:3])               # First 3 rows
print(df.iloc[-1])                # Last row

# Rows and columns by position
print(df.iloc[0, 1])              # Row 0, column 1
print(df.iloc[0:2, 0:2])          # First 2 rows, first 2 columns
print(df.iloc[:, 0])              # All rows, first column

# ═══════════════════════════════════════════════════════════════════
# SELECTING ROWS BY LABEL (.loc)
# ═══════════════════════════════════════════════════════════════════
# Set index first
df.set_index('name', inplace=True)

print(df.loc['Alice'])            # Row with index 'Alice'
print(df.loc[['Alice', 'Bob']])   # Multiple rows
print(df.loc['Alice':'Charlie'])  # Range (inclusive!)

# Rows and columns by label
print(df.loc['Alice', 'age'])     # Specific cell
print(df.loc['Alice':'Bob', 'age':'city'])  # Range

# Reset index
df.reset_index(inplace=True)

# ═══════════════════════════════════════════════════════════════════
# BOOLEAN INDEXING (FILTERING)
# ═══════════════════════════════════════════════════════════════════
# Single condition
print(df[df['age'] > 28])

# Multiple conditions (use & for AND, | for OR)
print(df[(df['age'] > 25) & (df['salary'] > 55000)])
print(df[(df['city'] == 'Jakarta') | (df['city'] == 'Bandung')])

# Using isin()
cities = ['Jakarta', 'Bandung']
print(df[df['city'].isin(cities)])

# Using query() - more readable
print(df.query('age > 28 and salary > 55000'))
print(df.query('city in @cities'))   # Use @ for variables

# ═══════════════════════════════════════════════════════════════════
# CONDITIONAL SELECTION
# ═══════════════════════════════════════════════════════════════════
# Select specific columns for filtered rows
print(df.loc[df['age'] > 28, ['name', 'salary']])

# Using where (keeps shape, fills with NaN)
print(df.where(df['age'] > 28))

# Using mask (opposite of where)
print(df.mask(df['age'] > 28))
```

---

## 6. Modifying DataFrames

```python
# MODIFYING DATAFRAMES

import pandas as pd

df = pd.DataFrame({
    'name': ['Alice', 'Bob', 'Charlie'],
    'age': [25, 30, 35],
    'city': ['Jakarta', 'Bandung', 'Surabaya']
})

# ═══════════════════════════════════════════════════════════════════
# ADDING COLUMNS
# ═══════════════════════════════════════════════════════════════════
# New column with scalar
df['country'] = 'Indonesia'

# New column from calculation
df['birth_year'] = 2024 - df['age']

# New column from other columns
df['info'] = df['name'] + ' from ' + df['city']

# Using assign (returns new DataFrame)
df = df.assign(
    age_next = df['age'] + 1,
    is_adult = df['age'] >= 21
)

# Insert at specific position
df.insert(1, 'id', [101, 102, 103])

# ═══════════════════════════════════════════════════════════════════
# MODIFYING VALUES
# ═══════════════════════════════════════════════════════════════════
# Single value
df.loc[0, 'age'] = 26

# Multiple values
df.loc[df['name'] == 'Bob', 'city'] = 'Semarang'

# Entire column
df['age'] = df['age'] + 1

# Using apply
df['name'] = df['name'].apply(lambda x: x.upper())

# Using replace
df['city'] = df['city'].replace('Jakarta', 'DKI Jakarta')
df['city'] = df['city'].replace({'Bandung': 'Kota Bandung', 'Surabaya': 'Kota Surabaya'})

# ═══════════════════════════════════════════════════════════════════
# ADDING ROWS
# ═══════════════════════════════════════════════════════════════════
# Using loc
df.loc[len(df)] = ['David', 28, 'Medan', 'Indonesia', 1996, 'David from Medan', 29, True, 104]

# Using concat
new_row = pd.DataFrame([['Eve', 32, 'Bali']], columns=['name', 'age', 'city'])
df = pd.concat([df, new_row], ignore_index=True)

# ═══════════════════════════════════════════════════════════════════
# REMOVING COLUMNS AND ROWS
# ═══════════════════════════════════════════════════════════════════
# Remove columns
df = df.drop('country', axis=1)           # Single column
df = df.drop(['info', 'birth_year'], axis=1)  # Multiple columns

# Remove rows
df = df.drop(0, axis=0)                   # Row with index 0
df = df.drop([0, 2], axis=0)              # Multiple rows

# In place
df.drop('column_name', axis=1, inplace=True)

# Using del
del df['column_name']

# Pop (returns the column)
removed_col = df.pop('column_name')

# ═══════════════════════════════════════════════════════════════════
# RENAMING
# ═══════════════════════════════════════════════════════════════════
# Rename columns
df = df.rename(columns={'name': 'full_name', 'age': 'years'})

# Rename all columns
df.columns = ['col1', 'col2', 'col3']

# Rename index
df = df.rename(index={0: 'a', 1: 'b'})
```

---

## 7. Data Types

```python
# DATA TYPES IN PANDAS

import pandas as pd
import numpy as np

df = pd.DataFrame({
    'int_col': [1, 2, 3],
    'float_col': [1.1, 2.2, 3.3],
    'str_col': ['a', 'b', 'c'],
    'bool_col': [True, False, True],
    'date_str': ['2024-01-01', '2024-02-01', '2024-03-01'],
    'mixed': [1, 'two', 3.0]
})

# ═══════════════════════════════════════════════════════════════════
# CHECK DATA TYPES
# ═══════════════════════════════════════════════════════════════════
print(df.dtypes)
# int_col       int64
# float_col   float64
# str_col      object
# bool_col       bool
# date_str     object
# mixed        object

print(df.info())    # More detailed info

# ═══════════════════════════════════════════════════════════════════
# CONVERT DATA TYPES
# ═══════════════════════════════════════════════════════════════════
# Using astype
df['int_col'] = df['int_col'].astype('float64')
df['float_col'] = df['float_col'].astype('int32')
df['str_col'] = df['str_col'].astype('string')  # Modern string type

# Convert to numeric (with error handling)
df['mixed'] = pd.to_numeric(df['mixed'], errors='coerce')  # Invalid → NaN

# Convert to datetime
df['date'] = pd.to_datetime(df['date_str'])

# ═══════════════════════════════════════════════════════════════════
# CATEGORICAL DATA
# ═══════════════════════════════════════════════════════════════════
df = pd.DataFrame({
    'grade': ['A', 'B', 'A', 'C', 'B', 'A']
})

# Convert to category (saves memory for repeated values)
df['grade'] = df['grade'].astype('category')

# Ordered category
df['grade'] = pd.Categorical(
    df['grade'], 
    categories=['C', 'B', 'A'], 
    ordered=True
)

# Now can compare
print(df['grade'] > 'B')  # Comparing order

# ═══════════════════════════════════════════════════════════════════
# DATETIME OPERATIONS
# ═══════════════════════════════════════════════════════════════════
df = pd.DataFrame({
    'date': pd.date_range('2024-01-01', periods=5, freq='D')
})

# Access datetime components
print(df['date'].dt.year)
print(df['date'].dt.month)
print(df['date'].dt.day)
print(df['date'].dt.dayofweek)   # Monday=0
print(df['date'].dt.day_name())  # 'Monday', etc.

# Date arithmetic
df['next_week'] = df['date'] + pd.Timedelta(days=7)
df['diff'] = df['next_week'] - df['date']
```

---

## 8. Basic Statistics

```python
# BASIC STATISTICS

import pandas as pd
import numpy as np

df = pd.DataFrame({
    'A': [1, 2, 3, 4, 5, np.nan],
    'B': [10, 20, 30, 40, 50, 60],
    'C': [100, 200, 300, 400, 500, 600]
})

# ═══════════════════════════════════════════════════════════════════
# DESCRIPTIVE STATISTICS
# ═══════════════════════════════════════════════════════════════════
print(df.describe())        # Summary for numeric columns
print(df.describe(include='all'))  # Include all types

# Individual statistics
print(df.mean())            # Mean of each column
print(df.median())          # Median
print(df.std())             # Standard deviation
print(df.var())             # Variance
print(df.min())             # Minimum
print(df.max())             # Maximum
print(df.sum())             # Sum
print(df.count())           # Non-null count

# Single column
print(df['A'].mean())

# With axis
print(df.mean(axis=0))      # Column means (default)
print(df.mean(axis=1))      # Row means

# ═══════════════════════════════════════════════════════════════════
# CORRELATION AND COVARIANCE
# ═══════════════════════════════════════════════════════════════════
print(df.corr())            # Correlation matrix
print(df.cov())             # Covariance matrix

# Correlation between specific columns
print(df['A'].corr(df['B']))

# ═══════════════════════════════════════════════════════════════════
# VALUE COUNTS
# ═══════════════════════════════════════════════════════════════════
df = pd.DataFrame({
    'category': ['A', 'B', 'A', 'C', 'B', 'A', 'A', 'B']
})

print(df['category'].value_counts())
# A    4
# B    3
# C    1

# Normalize to proportions
print(df['category'].value_counts(normalize=True))

# ═══════════════════════════════════════════════════════════════════
# UNIQUE VALUES
# ═══════════════════════════════════════════════════════════════════
print(df['category'].unique())      # ['A', 'B', 'C']
print(df['category'].nunique())     # 3 (number of unique)

# ═══════════════════════════════════════════════════════════════════
# CUMULATIVE FUNCTIONS
# ═══════════════════════════════════════════════════════════════════
df = pd.DataFrame({'A': [1, 2, 3, 4, 5]})

print(df['A'].cumsum())     # Cumulative sum
print(df['A'].cumprod())    # Cumulative product
print(df['A'].cummax())     # Cumulative max
print(df['A'].cummin())     # Cumulative min

# ═══════════════════════════════════════════════════════════════════
# RANKING
# ═══════════════════════════════════════════════════════════════════
df = pd.DataFrame({'score': [85, 90, 78, 92, 88]})

print(df['score'].rank())                    # Default rank
print(df['score'].rank(ascending=False))     # Descending rank
print(df['score'].rank(method='min'))        # Min rank for ties
```

---

## 9. Sorting

```python
# SORTING DATA

import pandas as pd

df = pd.DataFrame({
    'name': ['Charlie', 'Alice', 'Bob', 'David'],
    'age': [35, 25, 30, 28],
    'salary': [70000, 50000, 60000, 55000]
})

# ═══════════════════════════════════════════════════════════════════
# SORT BY COLUMN VALUES
# ═══════════════════════════════════════════════════════════════════
# Single column
print(df.sort_values('age'))              # Ascending (default)
print(df.sort_values('age', ascending=False))  # Descending

# Multiple columns
print(df.sort_values(['age', 'salary']))

# Different order for each column
print(df.sort_values(['age', 'salary'], ascending=[True, False]))

# In place
df.sort_values('age', inplace=True)

# Reset index after sorting
df = df.sort_values('age').reset_index(drop=True)

# ═══════════════════════════════════════════════════════════════════
# SORT BY INDEX
# ═══════════════════════════════════════════════════════════════════
# Sort by row index
print(df.sort_index())
print(df.sort_index(ascending=False))

# Sort by column index
print(df.sort_index(axis=1))

# ═══════════════════════════════════════════════════════════════════
# NLARGEST AND NSMALLEST
# ═══════════════════════════════════════════════════════════════════
# Get top N
print(df.nlargest(3, 'salary'))    # Top 3 highest salary
print(df.nsmallest(2, 'age'))      # Bottom 2 youngest

# Multiple columns (tiebreaker)
print(df.nlargest(3, ['salary', 'age']))
```

---

## 10. Latihan

### Latihan 1: DataFrame Operations

```
SOAL:

1. Buat DataFrame mahasiswa dengan kolom: nim, nama, jurusan, ipk
   - Tambahkan 5 data mahasiswa
   - Filter mahasiswa dengan ipk > 3.5
   - Sort by ipk descending
   - Tambahkan kolom 'status' (lulus jika ipk >= 2.0)

2. Baca file CSV (atau buat dummy data) dan lakukan:
   - Tampilkan info dan describe
   - Filter berdasarkan kondisi tertentu
   - Hitung statistik dasar per kolom
```

### Latihan 2: Data Selection

```
SOAL:

1. Buat DataFrame dengan 100 baris data random
   - Kolom: id, value1 (random int 1-100), value2 (random float)
   - Select rows where value1 > 50 AND value2 < 0.5
   - Hitung mean value1 untuk filtered data

2. Praktikkan iloc vs loc:
   - Buat DataFrame dengan custom index (string)
   - Akses data dengan iloc (posisi) dan loc (label)
   - Pahami perbedaannya
```

---

## 11. Rangkuman

```
RINGKASAN PANDAS BASICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DATA STRUCTURES                                                    │
│     • Series: 1D labeled array                                        │
│     • DataFrame: 2D labeled table (like Excel/SQL)                    │
│                                                                         │
│  2. CREATING DATA                                                      │
│     pd.Series([...]), pd.DataFrame({...})                             │
│     pd.read_csv(), pd.read_excel(), pd.read_json()                   │
│                                                                         │
│  3. SELECTION                                                          │
│     df['col'], df[['col1', 'col2']]                                  │
│     df.iloc[row, col] - by position                                  │
│     df.loc[row, col] - by label                                      │
│     df[df['col'] > value] - boolean indexing                         │
│                                                                         │
│  4. MODIFICATION                                                       │
│     df['new_col'] = values                                            │
│     df.drop(), df.rename()                                            │
│     df.astype(), pd.to_datetime()                                     │
│                                                                         │
│  5. STATISTICS                                                         │
│     mean(), std(), min(), max(), describe()                          │
│     value_counts(), corr()                                            │
│                                                                         │
│  6. SORTING                                                            │
│     df.sort_values(), df.sort_index()                                │
│     df.nlargest(), df.nsmallest()                                    │
│                                                                         │
│  7. SAVING                                                             │
│     df.to_csv(), df.to_excel(), df.to_json()                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Referensi

1. Pandas Official Documentation: https://pandas.pydata.org/docs/
2. Pandas User Guide: https://pandas.pydata.org/docs/user_guide/

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Data Manipulation with Pandas**
- Handling missing values
- Merging and joining
- Groupby operations
- Pivot tables
