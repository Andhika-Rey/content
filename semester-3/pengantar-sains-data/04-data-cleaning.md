# Data Cleaning
**Persona:** Dr. Maya Kartika, S.Si., M.Sc., Ph.D.
**Mata Kuliah:** Pengantar Sains Data
**Kode:** 01055
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** data cleaning, missing values, duplicates, outliers, data quality, imputation, data transformation, Pandas

---

## 1. Pentingnya Data Cleaning

```
WHY DATA CLEANING MATTERS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "Data scientists spend 80% of their time cleaning data"              │
│                                                - CrowdFlower Survey    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  GARBAGE IN, GARBAGE OUT (GIGO)                                        │
│                                                                         │
│  ┌─────────────┐         ┌─────────────┐         ┌─────────────┐       │
│  │   DIRTY     │ ──────► │   MODEL     │ ──────► │   WRONG     │       │
│  │    DATA     │         │             │         │  INSIGHTS   │       │
│  └─────────────┘         └─────────────┘         └─────────────┘       │
│        ✗                                               ✗               │
│                                                                         │
│  ┌─────────────┐         ┌─────────────┐         ┌─────────────┐       │
│  │   CLEAN     │ ──────► │   MODEL     │ ──────► │  ACCURATE   │       │
│  │    DATA     │         │             │         │  INSIGHTS   │       │
│  └─────────────┘         └─────────────┘         └─────────────┘       │
│        ✓                                               ✓               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON DATA QUALITY ISSUES:                                           │
│                                                                         │
│  1. Missing Values     - NULL, NaN, empty strings                     │
│  2. Duplicates         - Same records appear multiple times           │
│  3. Inconsistent Data  - "Jakarta" vs "JKT" vs "JAKARTA"              │
│  4. Wrong Data Types   - "25" (string) instead of 25 (int)            │
│  5. Outliers           - Extreme/unusual values                       │
│  6. Invalid Data       - Age = -5, Email without "@"                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Data Cleaning Pipeline

```
DATA CLEANING PIPELINE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│    ┌─────────────────────────────────────────────────────────────┐     │
│    │                    DATA CLEANING PIPELINE                    │     │
│    └─────────────────────────────────────────────────────────────┘     │
│                               │                                         │
│    ┌──────────────────────────┼──────────────────────────┐             │
│    │                          ▼                          │             │
│    │  1. ┌─────────────────────────────────────────┐    │             │
│    │     │     INITIAL INSPECTION                  │    │             │
│    │     │     df.info(), df.describe(), df.head() │    │             │
│    │     └─────────────────────────────────────────┘    │             │
│    │                          │                          │             │
│    │                          ▼                          │             │
│    │  2. ┌─────────────────────────────────────────┐    │             │
│    │     │     HANDLE MISSING VALUES               │    │             │
│    │     │     Drop or Impute                      │    │             │
│    │     └─────────────────────────────────────────┘    │             │
│    │                          │                          │             │
│    │                          ▼                          │             │
│    │  3. ┌─────────────────────────────────────────┐    │             │
│    │     │     REMOVE DUPLICATES                   │    │             │
│    │     │     df.drop_duplicates()                │    │             │
│    │     └─────────────────────────────────────────┘    │             │
│    │                          │                          │             │
│    │                          ▼                          │             │
│    │  4. ┌─────────────────────────────────────────┐    │             │
│    │     │     FIX DATA TYPES                      │    │             │
│    │     │     astype(), to_datetime()             │    │             │
│    │     └─────────────────────────────────────────┘    │             │
│    │                          │                          │             │
│    │                          ▼                          │             │
│    │  5. ┌─────────────────────────────────────────┐    │             │
│    │     │     HANDLE OUTLIERS                     │    │             │
│    │     │     IQR, Z-score                        │    │             │
│    │     └─────────────────────────────────────────┘    │             │
│    │                          │                          │             │
│    │                          ▼                          │             │
│    │  6. ┌─────────────────────────────────────────┐    │             │
│    │     │     STANDARDIZE & TRANSFORM             │    │             │
│    │     │     Encoding, Scaling                   │    │             │
│    │     └─────────────────────────────────────────┘    │             │
│    │                          │                          │             │
│    └──────────────────────────┼──────────────────────────┘             │
│                               ▼                                         │
│                        CLEAN DATA                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Handling Missing Values

```
HANDLING MISSING VALUES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DETECTING MISSING VALUES:                                             │
│  ─────────────────────────                                             │
│                                                                         │
│  import pandas as pd                                                   │
│  import numpy as np                                                    │
│                                                                         │
│  # Check missing values                                                │
│  df.isnull()               # Boolean mask                              │
│  df.isnull().sum()         # Count per column                          │
│  df.isnull().sum().sum()   # Total count                               │
│                                                                         │
│  # Percentage of missing                                               │
│  (df.isnull().sum() / len(df)) * 100                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRATEGIES:                                                           │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Strategy     │ When to Use                                      │   │
│  ├──────────────┼──────────────────────────────────────────────────┤   │
│  │ DROP ROWS    │ Small % missing, random missing                  │   │
│  │ DROP COLUMNS │ High % missing (>50%), column not important      │   │
│  │ IMPUTE       │ Preserve data, missing not random                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. DROPPING:                                                          │
│  ─────────────                                                         │
│                                                                         │
│  # Drop rows with ANY missing value                                    │
│  df.dropna()                                                           │
│                                                                         │
│  # Drop rows where ALL values are missing                              │
│  df.dropna(how='all')                                                  │
│                                                                         │
│  # Drop rows if missing in specific column                             │
│  df.dropna(subset=['column_name'])                                     │
│                                                                         │
│  # Keep rows with at least N non-null values                           │
│  df.dropna(thresh=3)                                                   │
│                                                                         │
│  # Drop columns with missing values                                    │
│  df.dropna(axis=1)                                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.1 Imputation Methods

```
IMPUTATION METHODS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  2. IMPUTATION (Fill with estimated values):                           │
│  ──────────────────────────────────────────                            │
│                                                                         │
│  # Fill with constant value                                            │
│  df['col'].fillna(0)                                                   │
│  df['col'].fillna('Unknown')                                           │
│                                                                         │
│  # Fill with MEAN (for numerical, normally distributed)               │
│  df['col'].fillna(df['col'].mean())                                    │
│                                                                         │
│  # Fill with MEDIAN (for numerical, skewed distribution)              │
│  df['col'].fillna(df['col'].median())                                  │
│                                                                         │
│  # Fill with MODE (for categorical)                                   │
│  df['col'].fillna(df['col'].mode()[0])                                 │
│                                                                         │
│  # Forward fill (use previous value)                                  │
│  df['col'].fillna(method='ffill')                                      │
│                                                                         │
│  # Backward fill (use next value)                                     │
│  df['col'].fillna(method='bfill')                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  WHEN TO USE EACH:                                                     │
│                                                                         │
│  ┌────────────────┬─────────────────────────────────────────────────┐  │
│  │ Method         │ Best For                                        │  │
│  ├────────────────┼─────────────────────────────────────────────────┤  │
│  │ Mean           │ Normal distribution, no outliers               │  │
│  │ Median         │ Skewed data, outliers present                  │  │
│  │ Mode           │ Categorical data                               │  │
│  │ Forward/Back   │ Time series data                               │  │
│  │ 0 or constant  │ When 0 has meaning (e.g., "no purchase")       │  │
│  └────────────────┴─────────────────────────────────────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  USING SKLEARN:                                                        │
│  ──────────────                                                        │
│                                                                         │
│  from sklearn.impute import SimpleImputer                              │
│                                                                         │
│  # Mean imputation                                                     │
│  imputer = SimpleImputer(strategy='mean')                              │
│  df_imputed = imputer.fit_transform(df[['col1', 'col2']])              │
│                                                                         │
│  # Strategies: 'mean', 'median', 'most_frequent', 'constant'          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Removing Duplicates

```
HANDLING DUPLICATES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DETECTING DUPLICATES:                                                 │
│  ─────────────────────                                                 │
│                                                                         │
│  # Check for duplicate rows                                            │
│  df.duplicated()                  # Boolean Series                     │
│  df.duplicated().sum()            # Count of duplicates                │
│                                                                         │
│  # Show duplicate rows                                                 │
│  df[df.duplicated()]                                                   │
│                                                                         │
│  # Check duplicates based on specific columns                          │
│  df.duplicated(subset=['col1', 'col2'])                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  REMOVING DUPLICATES:                                                  │
│  ────────────────────                                                  │
│                                                                         │
│  # Remove exact duplicate rows (keep first)                            │
│  df.drop_duplicates()                                                  │
│                                                                         │
│  # Keep last occurrence                                                │
│  df.drop_duplicates(keep='last')                                       │
│                                                                         │
│  # Remove all duplicates (keep none)                                   │
│  df.drop_duplicates(keep=False)                                        │
│                                                                         │
│  # Based on specific columns                                           │
│  df.drop_duplicates(subset=['id', 'email'])                            │
│                                                                         │
│  # Modify in place                                                     │
│  df.drop_duplicates(inplace=True)                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EXAMPLE:                                                              │
│                                                                         │
│  Original:                         After drop_duplicates():            │
│  ┌────┬──────┬─────┐              ┌────┬──────┬─────┐                  │
│  │ id │ name │ age │              │ id │ name │ age │                  │
│  ├────┼──────┼─────┤              ├────┼──────┼─────┤                  │
│  │ 1  │ Andi │ 25  │              │ 1  │ Andi │ 25  │                  │
│  │ 2  │ Budi │ 30  │              │ 2  │ Budi │ 30  │                  │
│  │ 1  │ Andi │ 25  │ ← duplicate  │ 3  │ Citra│ 28  │                  │
│  │ 3  │ Citra│ 28  │              └────┴──────┴─────┘                  │
│  └────┴──────┴─────┘                                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Data Type Conversion

```
DATA TYPE CONVERSION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHECK DATA TYPES:                                                     │
│  ─────────────────                                                     │
│                                                                         │
│  df.dtypes               # Data types of all columns                   │
│  df['col'].dtype         # Data type of specific column                │
│                                                                         │
│  Common Pandas dtypes:                                                 │
│  - int64, int32         (integers)                                     │
│  - float64              (decimals)                                     │
│  - object               (strings/mixed)                                │
│  - bool                 (True/False)                                   │
│  - datetime64           (dates)                                        │
│  - category             (categorical)                                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONVERTING TYPES:                                                     │
│  ─────────────────                                                     │
│                                                                         │
│  # String to numeric                                                   │
│  df['col'] = pd.to_numeric(df['col'], errors='coerce')                 │
│  # errors='coerce' converts invalid values to NaN                     │
│                                                                         │
│  # To integer                                                          │
│  df['col'] = df['col'].astype(int)                                     │
│                                                                         │
│  # To float                                                            │
│  df['col'] = df['col'].astype(float)                                   │
│                                                                         │
│  # To string                                                           │
│  df['col'] = df['col'].astype(str)                                     │
│                                                                         │
│  # To category (saves memory for repeated values)                      │
│  df['col'] = df['col'].astype('category')                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONVERTING DATES:                                                     │
│  ─────────────────                                                     │
│                                                                         │
│  # String to datetime                                                  │
│  df['date'] = pd.to_datetime(df['date'])                               │
│                                                                         │
│  # With format specification                                           │
│  df['date'] = pd.to_datetime(df['date'], format='%d/%m/%Y')            │
│                                                                         │
│  # Extract components                                                  │
│  df['year'] = df['date'].dt.year                                       │
│  df['month'] = df['date'].dt.month                                     │
│  df['day'] = df['date'].dt.day                                         │
│  df['weekday'] = df['date'].dt.day_name()                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Handling Outliers

```
OUTLIER DETECTION AND HANDLING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OUTLIER = data point significantly different from others.             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DETECTION METHODS:                                                    │
│                                                                         │
│  1. VISUAL (Box Plot):                                                 │
│  ─────────────────────                                                 │
│                                                                         │
│  import matplotlib.pyplot as plt                                       │
│  df['col'].plot(kind='box')                                            │
│  plt.show()                                                            │
│                                                                         │
│        ┌───┐      ← Outliers (points beyond whiskers)                 │
│        │   │                                                           │
│     ───┼───┼───   ← Upper whisker (Q3 + 1.5*IQR)                      │
│     ┌──┴───┴──┐                                                        │
│     │         │   ← Q3 (75th percentile)                              │
│     │    ─    │   ← Median (Q2)                                       │
│     │         │   ← Q1 (25th percentile)                              │
│     └─────────┘                                                        │
│     ───────────   ← Lower whisker (Q1 - 1.5*IQR)                      │
│        ●          ← Outliers                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. IQR METHOD:                                                        │
│  ───────────────                                                       │
│                                                                         │
│  Q1 = df['col'].quantile(0.25)                                         │
│  Q3 = df['col'].quantile(0.75)                                         │
│  IQR = Q3 - Q1                                                         │
│                                                                         │
│  lower_bound = Q1 - 1.5 * IQR                                          │
│  upper_bound = Q3 + 1.5 * IQR                                          │
│                                                                         │
│  # Identify outliers                                                   │
│  outliers = df[(df['col'] < lower_bound) | (df['col'] > upper_bound)]  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. Z-SCORE METHOD:                                                    │
│  ──────────────────                                                    │
│                                                                         │
│  from scipy import stats                                               │
│                                                                         │
│  z_scores = stats.zscore(df['col'])                                    │
│  outliers = df[abs(z_scores) > 3]  # More than 3 std from mean        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.1 Handling Outliers

```
OUTLIER HANDLING STRATEGIES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OPTION 1: REMOVE OUTLIERS                                             │
│  ─────────────────────────                                             │
│                                                                         │
│  # Using IQR method                                                    │
│  df_clean = df[(df['col'] >= lower_bound) & (df['col'] <= upper_bound)]│
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OPTION 2: CAP/CLIP VALUES (Winsorization)                             │
│  ─────────────────────────────────────────                             │
│                                                                         │
│  # Replace outliers with boundary values                               │
│  df['col'] = df['col'].clip(lower=lower_bound, upper=upper_bound)     │
│                                                                         │
│  Before: [1, 2, 3, 4, 5, 100]  ← 100 is outlier                       │
│  After:  [1, 2, 3, 4, 5, 7.5]  ← 100 clipped to upper_bound           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OPTION 3: TRANSFORM (Log transformation)                             │
│  ────────────────────────────────────────                              │
│                                                                         │
│  # Reduces impact of extreme values                                   │
│  df['col_log'] = np.log1p(df['col'])  # log(1 + x)                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OPTION 4: KEEP BUT FLAG                                               │
│  ───────────────────────                                               │
│                                                                         │
│  # Create indicator column                                             │
│  df['is_outlier'] = (df['col'] < lower_bound) | (df['col'] > upper)   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ⚠ IMPORTANT: Not all outliers should be removed!                    │
│  • Could be legitimate extreme values                                 │
│  • Could be data entry errors (fix, not remove)                       │
│  • Could be important for analysis (fraud detection)                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. String Cleaning

```
STRING DATA CLEANING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  COMMON STRING ISSUES:                                                 │
│                                                                         │
│  • Leading/trailing whitespace: "  Jakarta  "                         │
│  • Inconsistent case: "Jakarta" vs "jakarta" vs "JAKARTA"             │
│  • Special characters: "Café" vs "Cafe"                               │
│  • Extra spaces: "New  York" (double space)                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STRING METHODS:                                                       │
│  ───────────────                                                       │
│                                                                         │
│  # Remove whitespace                                                   │
│  df['col'] = df['col'].str.strip()         # Both sides               │
│  df['col'] = df['col'].str.lstrip()        # Left only                │
│  df['col'] = df['col'].str.rstrip()        # Right only               │
│                                                                         │
│  # Case conversion                                                     │
│  df['col'] = df['col'].str.lower()         # lowercase                │
│  df['col'] = df['col'].str.upper()         # UPPERCASE                │
│  df['col'] = df['col'].str.title()         # Title Case               │
│                                                                         │
│  # Replace values                                                      │
│  df['col'] = df['col'].str.replace('old', 'new')                       │
│  df['col'] = df['col'].str.replace(r'\s+', ' ', regex=True)  # spaces │
│                                                                         │
│  # Extract patterns (regex)                                            │
│  df['phone'] = df['text'].str.extract(r'(\d{10})')                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STANDARDIZATION EXAMPLE:                                              │
│  ────────────────────────                                              │
│                                                                         │
│  # Standardize city names                                              │
│  df['city'] = (df['city']                                              │
│                .str.strip()                                            │
│                .str.lower()                                            │
│                .str.replace(r'\s+', ' ', regex=True)                   │
│                .str.title())                                           │
│                                                                         │
│  # Map variations to standard values                                   │
│  city_map = {                                                          │
│      'jkt': 'Jakarta',                                                 │
│      'jakrta': 'Jakarta',                                              │
│      'bdg': 'Bandung'                                                  │
│  }                                                                     │
│  df['city'] = df['city'].replace(city_map)                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Complete Cleaning Example

```python
# COMPLETE DATA CLEANING EXAMPLE

import pandas as pd
import numpy as np

# Load data
df = pd.read_csv('messy_data.csv')
print(f"Original shape: {df.shape}")

# 1. Initial inspection
print(df.info())
print(df.describe())

# 2. Handle missing values
print(f"\nMissing values:\n{df.isnull().sum()}")

# Drop rows where target is missing
df = df.dropna(subset=['target_column'])

# Impute numeric columns with median
numeric_cols = df.select_dtypes(include=[np.number]).columns
for col in numeric_cols:
    df[col].fillna(df[col].median(), inplace=True)

# Impute categorical with mode
cat_cols = df.select_dtypes(include=['object']).columns
for col in cat_cols:
    df[col].fillna(df[col].mode()[0], inplace=True)

# 3. Remove duplicates
print(f"\nDuplicates: {df.duplicated().sum()}")
df = df.drop_duplicates()

# 4. Fix data types
df['date'] = pd.to_datetime(df['date'])
df['price'] = pd.to_numeric(df['price'], errors='coerce')
df['category'] = df['category'].astype('category')

# 5. Handle outliers (IQR method for 'price')
Q1 = df['price'].quantile(0.25)
Q3 = df['price'].quantile(0.75)
IQR = Q3 - Q1
df = df[(df['price'] >= Q1 - 1.5*IQR) & (df['price'] <= Q3 + 1.5*IQR)]

# 6. Clean strings
df['city'] = df['city'].str.strip().str.title()

# Final check
print(f"\nCleaned shape: {df.shape}")
print(f"Missing values: {df.isnull().sum().sum()}")
print(f"Duplicates: {df.duplicated().sum()}")

# Save cleaned data
df.to_csv('cleaned_data.csv', index=False)
```

---

## 9. Latihan

### Latihan 1: Missing Values

```
SOAL:

Diberikan DataFrame berikut:

data = {
    'name': ['Andi', 'Budi', None, 'Dewi', 'Eka'],
    'age': [25, None, 30, 28, None],
    'salary': [5000000, 6000000, None, 7000000, 5500000],
    'city': ['Jakarta', 'Bandung', 'Surabaya', None, 'Jakarta']
}
df = pd.DataFrame(data)

1. Hitung persentase missing values per kolom
2. Isi missing 'age' dengan median
3. Isi missing 'salary' dengan mean
4. Isi missing 'city' dengan mode
5. Hapus baris dengan 'name' yang missing
```

### Latihan 2: Full Cleaning

```
SOAL:

Download dataset dari Kaggle dan lakukan:

1. Load dataset ke DataFrame
2. Identifikasi dan handle missing values
3. Remove duplicate rows
4. Convert data types yang sesuai
5. Detect dan handle outliers di numerical columns
6. Standardize string columns
7. Save hasil ke CSV baru
```

---

## 10. Rangkuman

```
RINGKASAN DATA CLEANING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MISSING VALUES                                                     │
│     • Detect: isnull(), isnull().sum()                                │
│     • Handle: dropna(), fillna(), impute                              │
│                                                                         │
│  2. DUPLICATES                                                         │
│     • Detect: duplicated()                                            │
│     • Handle: drop_duplicates()                                       │
│                                                                         │
│  3. DATA TYPES                                                         │
│     • Check: dtypes                                                   │
│     • Convert: astype(), to_numeric(), to_datetime()                  │
│                                                                         │
│  4. OUTLIERS                                                           │
│     • Detect: Box plot, IQR, Z-score                                  │
│     • Handle: Remove, Clip, Transform, Flag                          │
│                                                                         │
│  5. STRING CLEANING                                                    │
│     • strip(), lower(), upper(), title()                              │
│     • replace(), standardize with mapping                             │
│                                                                         │
│  6. BEST PRACTICES                                                     │
│     • Document all cleaning steps                                     │
│     • Keep original data                                              │
│     • Validate after each step                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. McKinney, W. (2022). *Python for Data Analysis* (3rd ed.). O'Reilly Media.
2. Pandas Documentation: https://pandas.pydata.org/docs/
3. Van Rossum, G. (2023). *Cleaning Messy Data with Python*.

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Exploratory Data Analysis (EDA)**
- Univariate analysis
- Bivariate analysis
- Correlation analysis
- Distribution analysis
- Data profiling tools
