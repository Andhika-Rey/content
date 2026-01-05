# Data Manipulation with Pandas
**Persona:** Dr. Budi Hartono, S.Kom., M.Kom., Ph.D.
**Mata Kuliah:** Pemrograman Dasar Sains Data
**Kode:** 01056
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** missing values, merge, join, groupby, pivot, apply, transform, data cleaning

---

## 1. Handling Missing Values

```python
# HANDLING MISSING VALUES

import pandas as pd
import numpy as np

df = pd.DataFrame({
    'A': [1, 2, np.nan, 4, 5],
    'B': [np.nan, 2, 3, np.nan, 5],
    'C': [1, 2, 3, 4, 5],
    'D': ['a', np.nan, 'c', 'd', np.nan]
})

# ═══════════════════════════════════════════════════════════════════
# DETECTING MISSING VALUES
# ═══════════════════════════════════════════════════════════════════
print(df.isna())          # True where NaN
print(df.isnull())        # Same as isna()
print(df.notna())         # True where not NaN

# Count missing values
print(df.isna().sum())              # Per column
print(df.isna().sum().sum())        # Total
print(df.isna().mean() * 100)       # Percentage per column

# Check if any missing
print(df.isna().any())              # Any missing per column
print(df.isna().any().any())        # Any missing in entire df

# ═══════════════════════════════════════════════════════════════════
# DROPPING MISSING VALUES
# ═══════════════════════════════════════════════════════════════════
# Drop rows with any NaN
df_clean = df.dropna()

# Drop rows where all values are NaN
df_clean = df.dropna(how='all')

# Drop rows with NaN in specific columns
df_clean = df.dropna(subset=['A', 'B'])

# Drop columns with any NaN
df_clean = df.dropna(axis=1)

# Keep rows with at least n non-NaN values
df_clean = df.dropna(thresh=3)

# ═══════════════════════════════════════════════════════════════════
# FILLING MISSING VALUES
# ═══════════════════════════════════════════════════════════════════
# Fill with constant
df_filled = df.fillna(0)                    # All NaN → 0
df_filled = df.fillna({'A': 0, 'B': -1})    # Different per column

# Fill with statistics
df_filled = df.fillna(df.mean())            # Column mean
df_filled = df.fillna(df.median())          # Column median
df_filled = df.fillna(df.mode().iloc[0])    # Mode

# Forward fill (use previous value)
df_filled = df.fillna(method='ffill')
df_filled = df.ffill()                      # Same

# Backward fill (use next value)
df_filled = df.fillna(method='bfill')
df_filled = df.bfill()                      # Same

# Limit number of fills
df_filled = df.fillna(method='ffill', limit=1)

# ═══════════════════════════════════════════════════════════════════
# INTERPOLATION
# ═══════════════════════════════════════════════════════════════════
df = pd.DataFrame({
    'value': [1, np.nan, np.nan, 4, 5, np.nan, 7]
})

# Linear interpolation
df_interp = df.interpolate()               # Default: linear
df_interp = df.interpolate(method='linear')

# Other methods
df_interp = df.interpolate(method='polynomial', order=2)
df_interp = df.interpolate(method='spline', order=3)

# For time series
df_interp = df.interpolate(method='time')

# ═══════════════════════════════════════════════════════════════════
# REPLACING VALUES
# ═══════════════════════════════════════════════════════════════════
df = pd.DataFrame({
    'A': [1, 999, 3, -1, 5],
    'B': ['yes', 'no', 'N/A', 'yes', 'unknown']
})

# Replace specific values
df = df.replace(999, np.nan)
df = df.replace(-1, 0)
df = df.replace(['N/A', 'unknown'], np.nan)

# Replace with dictionary
df = df.replace({'yes': 1, 'no': 0})

# Replace per column
df = df.replace({'A': {999: np.nan}, 'B': {'N/A': 'missing'}})
```

---

## 2. Merging and Joining

```
MERGE TYPES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  LEFT JOIN:                    RIGHT JOIN:                             │
│  ┌───────┐ ┌───────┐          ┌───────┐ ┌───────┐                     │
│  │███████│ │   B   │          │   A   │ │███████│                     │
│  │███A███│─┼───────┤          ├───────┼─│███B███│                     │
│  │███████│ │       │          │       │ │███████│                     │
│  └───────┘ └───────┘          └───────┘ └───────┘                     │
│  All from A + matching B      Matching A + all from B                 │
│                                                                         │
│  INNER JOIN:                   OUTER JOIN (FULL):                      │
│  ┌───────┐ ┌───────┐          ┌───────┐ ┌───────┐                     │
│  │   A   │ │   B   │          │███████│ │███████│                     │
│  ├───────┼─┼███████┤          │███A███│─┼███B███│                     │
│  │       │ │       │          │███████│ │███████│                     │
│  └───────┘ └───────┘          └───────┘ └───────┘                     │
│  Only matching rows           All from both                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```python
# MERGING DATAFRAMES

import pandas as pd

# Sample DataFrames
df1 = pd.DataFrame({
    'id': [1, 2, 3, 4],
    'name': ['Alice', 'Bob', 'Charlie', 'David']
})

df2 = pd.DataFrame({
    'id': [2, 3, 4, 5],
    'score': [85, 90, 78, 95]
})

# ═══════════════════════════════════════════════════════════════════
# MERGE (SQL-style join)
# ═══════════════════════════════════════════════════════════════════
# Inner join (default)
merged = pd.merge(df1, df2, on='id')

# Left join
merged = pd.merge(df1, df2, on='id', how='left')

# Right join
merged = pd.merge(df1, df2, on='id', how='right')

# Outer join (full)
merged = pd.merge(df1, df2, on='id', how='outer')

# ═══════════════════════════════════════════════════════════════════
# MERGE OPTIONS
# ═══════════════════════════════════════════════════════════════════
# Different column names
df1 = pd.DataFrame({'user_id': [1, 2], 'name': ['A', 'B']})
df2 = pd.DataFrame({'customer_id': [1, 2], 'score': [80, 90]})

merged = pd.merge(df1, df2, left_on='user_id', right_on='customer_id')

# Multiple keys
merged = pd.merge(df1, df2, on=['col1', 'col2'])

# Handle duplicate column names
merged = pd.merge(df1, df2, on='id', suffixes=('_left', '_right'))

# Indicator column (shows source)
merged = pd.merge(df1, df2, on='id', how='outer', indicator=True)
# _merge: 'left_only', 'right_only', 'both'

# ═══════════════════════════════════════════════════════════════════
# JOIN (Index-based)
# ═══════════════════════════════════════════════════════════════════
df1 = df1.set_index('id')
df2 = df2.set_index('id')

joined = df1.join(df2, how='inner')

# ═══════════════════════════════════════════════════════════════════
# CONCATENATION
# ═══════════════════════════════════════════════════════════════════
df1 = pd.DataFrame({'A': [1, 2], 'B': [3, 4]})
df2 = pd.DataFrame({'A': [5, 6], 'B': [7, 8]})

# Vertical (row-wise)
concat_v = pd.concat([df1, df2], axis=0, ignore_index=True)

# Horizontal (column-wise)
concat_h = pd.concat([df1, df2], axis=1)

# With keys (hierarchical index)
concat_keys = pd.concat([df1, df2], keys=['first', 'second'])

# ═══════════════════════════════════════════════════════════════════
# APPEND (deprecated in newer pandas, use concat)
# ═══════════════════════════════════════════════════════════════════
# result = df1.append(df2, ignore_index=True)  # Old way
result = pd.concat([df1, df2], ignore_index=True)  # New way
```

---

## 3. GroupBy Operations

```python
# GROUPBY OPERATIONS

import pandas as pd
import numpy as np

df = pd.DataFrame({
    'category': ['A', 'A', 'B', 'B', 'A', 'B'],
    'subcategory': ['X', 'Y', 'X', 'Y', 'X', 'Y'],
    'value': [10, 20, 30, 40, 50, 60],
    'quantity': [1, 2, 3, 4, 5, 6]
})

# ═══════════════════════════════════════════════════════════════════
# BASIC GROUPBY
# ═══════════════════════════════════════════════════════════════════
# Group by single column
grouped = df.groupby('category')

# Apply aggregate function
print(grouped.sum())
print(grouped.mean())
print(grouped.count())
print(grouped.min())
print(grouped.max())

# Specific column
print(df.groupby('category')['value'].sum())
print(df.groupby('category')['value'].mean())

# ═══════════════════════════════════════════════════════════════════
# MULTIPLE AGGREGATIONS
# ═══════════════════════════════════════════════════════════════════
# Using agg()
result = df.groupby('category').agg({
    'value': ['sum', 'mean', 'max'],
    'quantity': ['sum', 'count']
})
print(result)

# Named aggregations
result = df.groupby('category').agg(
    total_value=('value', 'sum'),
    avg_value=('value', 'mean'),
    count=('quantity', 'count')
)

# Custom aggregation
result = df.groupby('category').agg(
    range_value=('value', lambda x: x.max() - x.min())
)

# ═══════════════════════════════════════════════════════════════════
# GROUP BY MULTIPLE COLUMNS
# ═══════════════════════════════════════════════════════════════════
result = df.groupby(['category', 'subcategory']).sum()

# Reset index
result = df.groupby(['category', 'subcategory']).sum().reset_index()

# As columns (unstacking)
result = df.groupby(['category', 'subcategory'])['value'].sum().unstack()

# ═══════════════════════════════════════════════════════════════════
# ITERATE OVER GROUPS
# ═══════════════════════════════════════════════════════════════════
for name, group in df.groupby('category'):
    print(f"Group: {name}")
    print(group)
    print("---")

# Get specific group
group_a = df.groupby('category').get_group('A')

# ═══════════════════════════════════════════════════════════════════
# TRANSFORM (Same shape as original)
# ═══════════════════════════════════════════════════════════════════
# Add group mean as new column
df['group_mean'] = df.groupby('category')['value'].transform('mean')

# Normalize within group
df['normalized'] = df.groupby('category')['value'].transform(
    lambda x: (x - x.mean()) / x.std()
)

# Rank within group
df['rank'] = df.groupby('category')['value'].rank(ascending=False)

# ═══════════════════════════════════════════════════════════════════
# FILTER (Keep/remove groups)
# ═══════════════════════════════════════════════════════════════════
# Keep groups where sum > 50
filtered = df.groupby('category').filter(lambda x: x['value'].sum() > 50)

# Keep groups with more than 2 rows
filtered = df.groupby('category').filter(lambda x: len(x) > 2)
```

---

## 4. Pivot Tables

```python
# PIVOT TABLES

import pandas as pd

df = pd.DataFrame({
    'date': ['2024-01', '2024-01', '2024-02', '2024-02', '2024-01', '2024-02'],
    'region': ['North', 'South', 'North', 'South', 'North', 'South'],
    'product': ['A', 'A', 'A', 'A', 'B', 'B'],
    'sales': [100, 150, 200, 180, 120, 90],
    'quantity': [10, 15, 20, 18, 12, 9]
})

# ═══════════════════════════════════════════════════════════════════
# PIVOT
# ═══════════════════════════════════════════════════════════════════
# Simple pivot
pivot = df.pivot(index='date', columns='region', values='sales')
print(pivot)
#         North  South
# 2024-01   100    150
# 2024-02   200    180

# ═══════════════════════════════════════════════════════════════════
# PIVOT TABLE (with aggregation)
# ═══════════════════════════════════════════════════════════════════
# Basic pivot table
pivot_table = pd.pivot_table(df, 
    values='sales',
    index='date', 
    columns='region',
    aggfunc='sum'
)

# Multiple aggregations
pivot_table = pd.pivot_table(df,
    values='sales',
    index='date',
    columns='region',
    aggfunc=['sum', 'mean', 'count']
)

# Multiple values
pivot_table = pd.pivot_table(df,
    values=['sales', 'quantity'],
    index='date',
    columns='region',
    aggfunc='sum'
)

# With margins (totals)
pivot_table = pd.pivot_table(df,
    values='sales',
    index='date',
    columns='region',
    aggfunc='sum',
    margins=True,
    margins_name='Total'
)

# Multiple index levels
pivot_table = pd.pivot_table(df,
    values='sales',
    index=['date', 'product'],
    columns='region',
    aggfunc='sum'
)

# ═══════════════════════════════════════════════════════════════════
# MELT (Unpivot)
# ═══════════════════════════════════════════════════════════════════
# Wide to long format
wide_df = pd.DataFrame({
    'name': ['Alice', 'Bob'],
    'math': [85, 90],
    'english': [92, 88],
    'science': [78, 95]
})

long_df = pd.melt(wide_df,
    id_vars=['name'],
    value_vars=['math', 'english', 'science'],
    var_name='subject',
    value_name='score'
)
print(long_df)
#     name  subject  score
# 0  Alice     math     85
# 1    Bob     math     90
# 2  Alice  english     92
# ...

# ═══════════════════════════════════════════════════════════════════
# STACK AND UNSTACK
# ═══════════════════════════════════════════════════════════════════
# Unstack: Move row index to columns
stacked = df.groupby(['date', 'region'])['sales'].sum()
unstacked = stacked.unstack()

# Stack: Move columns to row index
restacked = unstacked.stack()
```

---

## 5. Apply and Transform

```python
# APPLY, MAP, AND TRANSFORM

import pandas as pd
import numpy as np

df = pd.DataFrame({
    'name': ['alice', 'bob', 'charlie'],
    'age': [25, 30, 35],
    'salary': [50000, 60000, 70000]
})

# ═══════════════════════════════════════════════════════════════════
# APPLY (Flexible function application)
# ═══════════════════════════════════════════════════════════════════
# Apply to Series (element-wise)
df['name_upper'] = df['name'].apply(str.upper)
df['age_category'] = df['age'].apply(lambda x: 'young' if x < 30 else 'senior')

# Apply to DataFrame (column-wise by default)
df_numeric = df[['age', 'salary']]
print(df_numeric.apply(np.sum))         # Sum of each column
print(df_numeric.apply(np.sum, axis=1)) # Sum of each row

# Custom function
def get_tax(salary):
    if salary < 55000:
        return salary * 0.1
    else:
        return salary * 0.2

df['tax'] = df['salary'].apply(get_tax)

# Apply with multiple columns
def calc_bonus(row):
    if row['age'] > 30:
        return row['salary'] * 0.15
    return row['salary'] * 0.10

df['bonus'] = df.apply(calc_bonus, axis=1)

# ═══════════════════════════════════════════════════════════════════
# MAP (Series only, for mapping values)
# ═══════════════════════════════════════════════════════════════════
# Map with dictionary
gender_map = {'M': 'Male', 'F': 'Female'}
df['gender_full'] = df['gender'].map(gender_map)

# Map with Series
old_to_new = pd.Series(['A', 'B', 'C'], index=['alice', 'bob', 'charlie'])
df['grade'] = df['name'].map(old_to_new)

# Map with function
df['name_upper'] = df['name'].map(str.upper)

# ═══════════════════════════════════════════════════════════════════
# APPLYMAP (DataFrame, element-wise) - Now called map()
# ═══════════════════════════════════════════════════════════════════
df_numeric = df[['age', 'salary']]

# Apply function to every element (old way)
# df_formatted = df_numeric.applymap(lambda x: f"${x:,}")

# New way (pandas 2.1+)
df_formatted = df_numeric.map(lambda x: f"${x:,}")

# ═══════════════════════════════════════════════════════════════════
# VECTORIZED STRING OPERATIONS
# ═══════════════════════════════════════════════════════════════════
df = pd.DataFrame({
    'email': ['alice@example.com', 'bob@test.org', 'charlie@demo.net']
})

# String methods
df['upper'] = df['email'].str.upper()
df['lower'] = df['email'].str.lower()
df['domain'] = df['email'].str.split('@').str[1]
df['contains_example'] = df['email'].str.contains('example')
df['length'] = df['email'].str.len()
df['replaced'] = df['email'].str.replace('.com', '.org')

# ═══════════════════════════════════════════════════════════════════
# PIPE (Chain operations)
# ═══════════════════════════════════════════════════════════════════
def add_column(df, col_name, value):
    df[col_name] = value
    return df

def filter_rows(df, column, threshold):
    return df[df[column] > threshold]

# Chain functions
result = (df
    .pipe(add_column, 'country', 'Indonesia')
    .pipe(filter_rows, 'age', 25)
)
```

---

## 6. Handling Duplicates

```python
# HANDLING DUPLICATES

import pandas as pd

df = pd.DataFrame({
    'id': [1, 2, 2, 3, 3, 3],
    'name': ['Alice', 'Bob', 'Bob', 'Charlie', 'Charlie', 'Charlie'],
    'value': [10, 20, 20, 30, 31, 30]
})

# ═══════════════════════════════════════════════════════════════════
# DETECTING DUPLICATES
# ═══════════════════════════════════════════════════════════════════
# Check for duplicates
print(df.duplicated())                    # Per row
print(df.duplicated().sum())              # Count

# Check specific columns
print(df.duplicated(subset=['id', 'name']))

# Mark first or last occurrence
print(df.duplicated(keep='first'))        # Mark all but first
print(df.duplicated(keep='last'))         # Mark all but last
print(df.duplicated(keep=False))          # Mark all duplicates

# ═══════════════════════════════════════════════════════════════════
# REMOVING DUPLICATES
# ═══════════════════════════════════════════════════════════════════
# Drop duplicates
df_unique = df.drop_duplicates()

# Drop based on specific columns
df_unique = df.drop_duplicates(subset=['id', 'name'])

# Keep first or last
df_unique = df.drop_duplicates(keep='first')   # Default
df_unique = df.drop_duplicates(keep='last')
df_unique = df.drop_duplicates(keep=False)     # Remove all duplicates

# In place
df.drop_duplicates(inplace=True)

# ═══════════════════════════════════════════════════════════════════
# FINDING DUPLICATE ROWS
# ═══════════════════════════════════════════════════════════════════
# Get duplicate rows
duplicates = df[df.duplicated(keep=False)]

# Get rows with duplicate IDs
duplicate_ids = df[df['id'].duplicated(keep=False)]
```

---

## 7. Window Functions

```python
# WINDOW FUNCTIONS

import pandas as pd
import numpy as np

df = pd.DataFrame({
    'date': pd.date_range('2024-01-01', periods=10),
    'value': [10, 12, 15, 14, 18, 20, 22, 19, 25, 23]
})

# ═══════════════════════════════════════════════════════════════════
# ROLLING WINDOW
# ═══════════════════════════════════════════════════════════════════
# Moving average
df['ma_3'] = df['value'].rolling(window=3).mean()

# Other rolling calculations
df['rolling_sum'] = df['value'].rolling(3).sum()
df['rolling_std'] = df['value'].rolling(3).std()
df['rolling_min'] = df['value'].rolling(3).min()
df['rolling_max'] = df['value'].rolling(3).max()

# Centered window
df['ma_centered'] = df['value'].rolling(3, center=True).mean()

# Custom function
df['rolling_range'] = df['value'].rolling(3).apply(lambda x: x.max() - x.min())

# ═══════════════════════════════════════════════════════════════════
# EXPANDING WINDOW
# ═══════════════════════════════════════════════════════════════════
# Cumulative calculations from start
df['cumsum'] = df['value'].expanding().sum()
df['cummax'] = df['value'].expanding().max()
df['cummin'] = df['value'].expanding().min()
df['cum_mean'] = df['value'].expanding().mean()

# ═══════════════════════════════════════════════════════════════════
# EXPONENTIAL WEIGHTED
# ═══════════════════════════════════════════════════════════════════
# Exponential moving average
df['ewm'] = df['value'].ewm(span=3).mean()

# With different parameters
df['ewm_alpha'] = df['value'].ewm(alpha=0.5).mean()

# ═══════════════════════════════════════════════════════════════════
# SHIFT AND DIFF
# ═══════════════════════════════════════════════════════════════════
# Shift values
df['lag_1'] = df['value'].shift(1)        # Previous value
df['lag_2'] = df['value'].shift(2)        # 2 periods ago
df['lead_1'] = df['value'].shift(-1)      # Next value

# Difference
df['diff_1'] = df['value'].diff(1)        # Difference from previous
df['pct_change'] = df['value'].pct_change()  # Percent change
```

---

## 8. Binning and Discretization

```python
# BINNING AND DISCRETIZATION

import pandas as pd
import numpy as np

df = pd.DataFrame({
    'age': [23, 35, 45, 18, 67, 52, 29, 41, 38, 55],
    'score': [85, 92, 78, 65, 88, 73, 95, 82, 70, 60]
})

# ═══════════════════════════════════════════════════════════════════
# CUT (Fixed bins)
# ═══════════════════════════════════════════════════════════════════
# Equal-width bins
df['age_bins'] = pd.cut(df['age'], bins=4)

# Custom bin edges
bins = [0, 18, 35, 50, 65, 100]
labels = ['Child', 'Young Adult', 'Adult', 'Middle Age', 'Senior']
df['age_group'] = pd.cut(df['age'], bins=bins, labels=labels)

# Without labels
df['age_bin_numeric'] = pd.cut(df['age'], bins=bins, labels=False)

# Include right/left edge
df['age_bin'] = pd.cut(df['age'], bins=bins, right=True)   # (18, 35]
df['age_bin'] = pd.cut(df['age'], bins=bins, right=False)  # [18, 35)

# ═══════════════════════════════════════════════════════════════════
# QCUT (Quantile-based bins)
# ═══════════════════════════════════════════════════════════════════
# Equal-frequency bins (same number of observations per bin)
df['score_quartile'] = pd.qcut(df['score'], q=4)

# With labels
df['score_quartile'] = pd.qcut(df['score'], q=4, labels=['Q1', 'Q2', 'Q3', 'Q4'])

# Custom quantiles
df['score_percentile'] = pd.qcut(df['score'], q=[0, 0.25, 0.5, 0.75, 1])

# ═══════════════════════════════════════════════════════════════════
# GET DUMMIES (One-hot encoding)
# ═══════════════════════════════════════════════════════════════════
df = pd.DataFrame({
    'color': ['red', 'blue', 'green', 'red', 'blue']
})

# One-hot encode
dummies = pd.get_dummies(df['color'])
print(dummies)
#    blue  green  red
# 0     0      0    1
# 1     1      0    0
# ...

# With prefix
dummies = pd.get_dummies(df['color'], prefix='color')

# Add to original DataFrame
df = pd.concat([df, dummies], axis=1)

# Drop first (avoid dummy variable trap)
dummies = pd.get_dummies(df['color'], drop_first=True)
```

---

## 9. Latihan

### Latihan 1: Data Cleaning

```
SOAL:

1. Buat DataFrame dengan missing values:
   - Buat data dengan berbagai tipe missing (np.nan, None)
   - Hitung persentase missing per kolom
   - Fill missing dengan berbagai strategi (mean, ffill, interpolate)
   - Bandingkan hasil

2. Buat DataFrame dengan duplicates:
   - Identifikasi duplicate rows
   - Hapus duplicates berdasarkan subset columns
   - Verifikasi hasilnya
```

### Latihan 2: GroupBy and Pivot

```
SOAL:

1. Buat data penjualan:
   - Kolom: date, region, product, sales, quantity
   - GroupBy region dan hitung total sales, avg quantity
   - Buat pivot table: index=date, columns=region, values=sales

2. Praktikkan window functions:
   - Buat time series data (10 hari)
   - Hitung 3-day moving average
   - Hitung pct_change
   - Plot hasilnya
```

---

## 10. Rangkuman

```
RINGKASAN DATA MANIPULATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MISSING VALUES                                                     │
│     isna(), dropna(), fillna(), interpolate()                         │
│     Forward/backward fill: ffill(), bfill()                           │
│                                                                         │
│  2. MERGING                                                            │
│     pd.merge() - SQL-style joins (inner, left, right, outer)         │
│     pd.concat() - Stack vertically or horizontally                    │
│     df.join() - Index-based merge                                     │
│                                                                         │
│  3. GROUPBY                                                            │
│     groupby().agg() - Multiple aggregations                          │
│     groupby().transform() - Same shape as original                   │
│     groupby().filter() - Filter groups                               │
│                                                                         │
│  4. PIVOT TABLES                                                       │
│     pd.pivot_table() - Aggregated pivot                              │
│     pd.melt() - Wide to long format                                  │
│     stack(), unstack()                                                │
│                                                                         │
│  5. APPLY FUNCTIONS                                                    │
│     apply() - Flexible function application                          │
│     map() - Map values in Series                                     │
│     pipe() - Chain operations                                        │
│                                                                         │
│  6. WINDOW FUNCTIONS                                                   │
│     rolling() - Moving window                                        │
│     expanding() - Cumulative                                         │
│     shift(), diff(), pct_change()                                    │
│                                                                         │
│  7. BINNING                                                            │
│     pd.cut() - Fixed bins                                            │
│     pd.qcut() - Quantile bins                                        │
│     pd.get_dummies() - One-hot encoding                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. Pandas User Guide - Merge: https://pandas.pydata.org/docs/user_guide/merging.html
2. Pandas User Guide - GroupBy: https://pandas.pydata.org/docs/user_guide/groupby.html

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Data Visualization Basics**
- Matplotlib fundamentals
- Seaborn for statistical plots
- Pandas built-in plotting
