# Mini Project: Data Analysis End-to-End
**Persona:** Dr. Budi Hartono, S.Kom., M.Kom., Ph.D.
**Mata Kuliah:** Pemrograman Dasar Sains Data
**Kode:** 01056
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate to Advanced
**Keywords:** project, end-to-end, data analysis, EDA, visualization, insight, reporting

---

## 1. Project Overview

```
MINI PROJECT: SALES DATA ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Proyek ini mengintegrasikan seluruh skills yang telah dipelajari:    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    ┌───────────┐    ┌───────────┐    ┌───────────┐             │   │
│  │    │   DATA    │───►│   DATA    │───►│    EDA    │             │   │
│  │    │  LOADING  │    │  CLEANING │    │           │             │   │
│  │    └───────────┘    └───────────┘    └───────────┘             │   │
│  │         │                                  │                     │   │
│  │         │                                  ▼                     │   │
│  │         │         ┌───────────┐    ┌───────────┐               │   │
│  │         │         │  INSIGHT  │◄───│ VISUALIZA │               │   │
│  │         └────────►│  & REPORT │    │   TION    │               │   │
│  │                   └───────────┘    └───────────┘               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SKILLS YANG DIAPLIKASIKAN:                                            │
│                                                                         │
│  ✓ Python basics (variables, functions, control flow)                │
│  ✓ File handling (CSV, JSON)                                         │
│  ✓ NumPy (numerical operations)                                      │
│  ✓ Pandas (data manipulation)                                        │
│  ✓ Data cleaning (missing values, duplicates)                        │
│  ✓ Data transformation (groupby, pivot)                              │
│  ✓ Data visualization (Matplotlib, Seaborn)                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Dataset dan Setup

```python
# SETUP DAN GENERATE DATASET

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from datetime import datetime, timedelta

# Set style
sns.set_style("whitegrid")
plt.rcParams['figure.figsize'] = (10, 6)

# ═══════════════════════════════════════════════════════════════════
# GENERATE SAMPLE DATASET - SALES DATA
# ═══════════════════════════════════════════════════════════════════
np.random.seed(42)

# Parameters
n_transactions = 1000
start_date = datetime(2024, 1, 1)

# Generate data
dates = [start_date + timedelta(days=np.random.randint(0, 365)) for _ in range(n_transactions)]
products = np.random.choice(['Laptop', 'Mouse', 'Keyboard', 'Monitor', 'Headset'], n_transactions)
categories = {'Laptop': 'Electronics', 'Mouse': 'Accessories', 'Keyboard': 'Accessories', 
              'Monitor': 'Electronics', 'Headset': 'Accessories'}
regions = np.random.choice(['Jakarta', 'Bandung', 'Surabaya', 'Medan', 'Bali'], n_transactions)
quantities = np.random.randint(1, 10, n_transactions)

# Price varies by product
price_map = {'Laptop': 12000000, 'Mouse': 250000, 'Keyboard': 750000, 
             'Monitor': 3500000, 'Headset': 500000}
prices = [price_map[p] * np.random.uniform(0.85, 1.15) for p in products]

# Create DataFrame
df = pd.DataFrame({
    'transaction_id': range(1, n_transactions + 1),
    'date': dates,
    'product': products,
    'category': [categories[p] for p in products],
    'region': regions,
    'quantity': quantities,
    'unit_price': prices
})

# Calculate total
df['total_sales'] = df['quantity'] * df['unit_price']

# Add some missing values randomly
mask = np.random.random(n_transactions) < 0.05
df.loc[mask, 'region'] = np.nan

# Add duplicates
df_with_duplicates = pd.concat([df, df.sample(50)], ignore_index=True)

# Save to CSV
df_with_duplicates.to_csv('sales_data.csv', index=False)
print("Dataset saved to 'sales_data.csv'")
print(f"Shape: {df_with_duplicates.shape}")
```

---

## 3. Step 1: Data Loading dan Initial Exploration

```python
# STEP 1: DATA LOADING & INITIAL EXPLORATION

import pandas as pd
import numpy as np

# ═══════════════════════════════════════════════════════════════════
# LOAD DATA
# ═══════════════════════════════════════════════════════════════════
df = pd.read_csv('sales_data.csv', parse_dates=['date'])

print("=" * 60)
print("DATA LOADING & INITIAL EXPLORATION")
print("=" * 60)

# ═══════════════════════════════════════════════════════════════════
# BASIC INFO
# ═══════════════════════════════════════════════════════════════════
print("\n1. BASIC INFO")
print("-" * 40)
print(f"Shape: {df.shape[0]} rows, {df.shape[1]} columns")
print(f"\nColumns: {list(df.columns)}")

# ═══════════════════════════════════════════════════════════════════
# DATA TYPES
# ═══════════════════════════════════════════════════════════════════
print("\n2. DATA TYPES")
print("-" * 40)
print(df.dtypes)

# ═══════════════════════════════════════════════════════════════════
# FIRST FEW ROWS
# ═══════════════════════════════════════════════════════════════════
print("\n3. FIRST 5 ROWS")
print("-" * 40)
print(df.head())

# ═══════════════════════════════════════════════════════════════════
# LAST FEW ROWS
# ═══════════════════════════════════════════════════════════════════
print("\n4. LAST 5 ROWS")
print("-" * 40)
print(df.tail())

# ═══════════════════════════════════════════════════════════════════
# DESCRIPTIVE STATISTICS
# ═══════════════════════════════════════════════════════════════════
print("\n5. DESCRIPTIVE STATISTICS (Numeric)")
print("-" * 40)
print(df.describe())

# ═══════════════════════════════════════════════════════════════════
# CATEGORICAL COLUMNS
# ═══════════════════════════════════════════════════════════════════
print("\n6. CATEGORICAL COLUMN SUMMARY")
print("-" * 40)
for col in ['product', 'category', 'region']:
    print(f"\n{col.upper()}:")
    print(df[col].value_counts())

# ═══════════════════════════════════════════════════════════════════
# DATE RANGE
# ═══════════════════════════════════════════════════════════════════
print("\n7. DATE RANGE")
print("-" * 40)
print(f"From: {df['date'].min()}")
print(f"To: {df['date'].max()}")
print(f"Period: {(df['date'].max() - df['date'].min()).days} days")
```

---

## 4. Step 2: Data Cleaning

```python
# STEP 2: DATA CLEANING

import pandas as pd
import numpy as np

print("=" * 60)
print("DATA CLEANING")
print("=" * 60)

# ═══════════════════════════════════════════════════════════════════
# 1. CHECK MISSING VALUES
# ═══════════════════════════════════════════════════════════════════
print("\n1. MISSING VALUES")
print("-" * 40)

missing = df.isnull().sum()
missing_pct = (df.isnull().sum() / len(df) * 100).round(2)

missing_df = pd.DataFrame({
    'Missing Count': missing,
    'Missing %': missing_pct
})
print(missing_df[missing_df['Missing Count'] > 0])

# Handle missing values
print("\n   → Filling missing 'region' with mode...")
df['region'] = df['region'].fillna(df['region'].mode()[0])

# Verify
print(f"   → Missing values after cleaning: {df.isnull().sum().sum()}")

# ═══════════════════════════════════════════════════════════════════
# 2. CHECK DUPLICATES
# ═══════════════════════════════════════════════════════════════════
print("\n2. DUPLICATE ROWS")
print("-" * 40)

duplicates = df.duplicated().sum()
print(f"Duplicate rows found: {duplicates}")

if duplicates > 0:
    print("   → Removing duplicates...")
    df = df.drop_duplicates()
    print(f"   → Shape after removing: {df.shape}")

# ═══════════════════════════════════════════════════════════════════
# 3. CHECK DATA TYPES
# ═══════════════════════════════════════════════════════════════════
print("\n3. DATA TYPE VERIFICATION")
print("-" * 40)

# Ensure date is datetime
if df['date'].dtype != 'datetime64[ns]':
    df['date'] = pd.to_datetime(df['date'])
    print("   → Converted 'date' to datetime")

# Ensure numeric columns are proper type
numeric_cols = ['quantity', 'unit_price', 'total_sales']
for col in numeric_cols:
    df[col] = pd.to_numeric(df[col], errors='coerce')

print("   → All numeric columns verified")

# ═══════════════════════════════════════════════════════════════════
# 4. CHECK FOR OUTLIERS
# ═══════════════════════════════════════════════════════════════════
print("\n4. OUTLIER DETECTION")
print("-" * 40)

def detect_outliers_iqr(data, column):
    Q1 = data[column].quantile(0.25)
    Q3 = data[column].quantile(0.75)
    IQR = Q3 - Q1
    lower = Q1 - 1.5 * IQR
    upper = Q3 + 1.5 * IQR
    outliers = data[(data[column] < lower) | (data[column] > upper)]
    return len(outliers), lower, upper

for col in ['quantity', 'unit_price', 'total_sales']:
    n_outliers, lower, upper = detect_outliers_iqr(df, col)
    print(f"{col}: {n_outliers} outliers (bounds: {lower:.2f} - {upper:.2f})")

# ═══════════════════════════════════════════════════════════════════
# 5. ADD DERIVED COLUMNS
# ═══════════════════════════════════════════════════════════════════
print("\n5. FEATURE ENGINEERING")
print("-" * 40)

# Extract date components
df['year'] = df['date'].dt.year
df['month'] = df['date'].dt.month
df['month_name'] = df['date'].dt.month_name()
df['day_of_week'] = df['date'].dt.dayofweek
df['day_name'] = df['date'].dt.day_name()
df['quarter'] = df['date'].dt.quarter

print("   → Added: year, month, month_name, day_of_week, day_name, quarter")

# ═══════════════════════════════════════════════════════════════════
# 6. FINAL CLEAN DATA SUMMARY
# ═══════════════════════════════════════════════════════════════════
print("\n6. CLEANED DATA SUMMARY")
print("-" * 40)
print(f"Final shape: {df.shape}")
print(f"Columns: {list(df.columns)}")

# Save cleaned data
df.to_csv('sales_data_cleaned.csv', index=False)
print("\n✓ Cleaned data saved to 'sales_data_cleaned.csv'")
```

---

## 5. Step 3: Exploratory Data Analysis (EDA)

```python
# STEP 3: EXPLORATORY DATA ANALYSIS (EDA)

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Load cleaned data
df = pd.read_csv('sales_data_cleaned.csv', parse_dates=['date'])

print("=" * 60)
print("EXPLORATORY DATA ANALYSIS (EDA)")
print("=" * 60)

# ═══════════════════════════════════════════════════════════════════
# 1. SALES OVERVIEW
# ═══════════════════════════════════════════════════════════════════
print("\n1. SALES OVERVIEW")
print("-" * 40)

total_revenue = df['total_sales'].sum()
total_transactions = len(df)
avg_transaction = df['total_sales'].mean()
total_quantity = df['quantity'].sum()

print(f"Total Revenue: Rp {total_revenue:,.0f}")
print(f"Total Transactions: {total_transactions:,}")
print(f"Average Transaction Value: Rp {avg_transaction:,.0f}")
print(f"Total Quantity Sold: {total_quantity:,}")

# ═══════════════════════════════════════════════════════════════════
# 2. SALES BY PRODUCT
# ═══════════════════════════════════════════════════════════════════
print("\n2. SALES BY PRODUCT")
print("-" * 40)

product_sales = df.groupby('product').agg({
    'total_sales': 'sum',
    'quantity': 'sum',
    'transaction_id': 'count'
}).rename(columns={'transaction_id': 'n_transactions'})

product_sales = product_sales.sort_values('total_sales', ascending=False)
product_sales['revenue_pct'] = (product_sales['total_sales'] / total_revenue * 100).round(2)
print(product_sales)

# ═══════════════════════════════════════════════════════════════════
# 3. SALES BY REGION
# ═══════════════════════════════════════════════════════════════════
print("\n3. SALES BY REGION")
print("-" * 40)

region_sales = df.groupby('region').agg({
    'total_sales': 'sum',
    'quantity': 'sum',
    'transaction_id': 'count'
}).rename(columns={'transaction_id': 'n_transactions'})

region_sales = region_sales.sort_values('total_sales', ascending=False)
region_sales['revenue_pct'] = (region_sales['total_sales'] / total_revenue * 100).round(2)
print(region_sales)

# ═══════════════════════════════════════════════════════════════════
# 4. SALES BY CATEGORY
# ═══════════════════════════════════════════════════════════════════
print("\n4. SALES BY CATEGORY")
print("-" * 40)

category_sales = df.groupby('category')['total_sales'].sum()
category_sales = category_sales.sort_values(ascending=False)
print(category_sales)

# ═══════════════════════════════════════════════════════════════════
# 5. MONTHLY TREND
# ═══════════════════════════════════════════════════════════════════
print("\n5. MONTHLY SALES TREND")
print("-" * 40)

monthly_sales = df.groupby(['year', 'month']).agg({
    'total_sales': 'sum',
    'transaction_id': 'count'
}).rename(columns={'transaction_id': 'n_transactions'})

print(monthly_sales.head(12))

# ═══════════════════════════════════════════════════════════════════
# 6. DAY OF WEEK ANALYSIS
# ═══════════════════════════════════════════════════════════════════
print("\n6. SALES BY DAY OF WEEK")
print("-" * 40)

day_order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
day_sales = df.groupby('day_name')['total_sales'].agg(['sum', 'mean', 'count'])
day_sales = day_sales.reindex(day_order)
print(day_sales)

# ═══════════════════════════════════════════════════════════════════
# 7. CORRELATION ANALYSIS
# ═══════════════════════════════════════════════════════════════════
print("\n7. CORRELATION MATRIX")
print("-" * 40)

numeric_cols = ['quantity', 'unit_price', 'total_sales']
corr_matrix = df[numeric_cols].corr()
print(corr_matrix)
```

---

## 6. Step 4: Data Visualization

```python
# STEP 4: DATA VISUALIZATION

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Load data
df = pd.read_csv('sales_data_cleaned.csv', parse_dates=['date'])

# Set style
sns.set_style("whitegrid")
plt.rcParams['figure.figsize'] = (12, 6)

print("=" * 60)
print("DATA VISUALIZATION")
print("=" * 60)

# ═══════════════════════════════════════════════════════════════════
# 1. SALES BY PRODUCT (Bar Chart)
# ═══════════════════════════════════════════════════════════════════
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Total Sales
product_sales = df.groupby('product')['total_sales'].sum().sort_values(ascending=True)
product_sales.plot(kind='barh', ax=axes[0], color='steelblue')
axes[0].set_title('Total Sales by Product', fontsize=14, fontweight='bold')
axes[0].set_xlabel('Total Sales (Rp)')
axes[0].ticklabel_format(style='plain', axis='x')

# Quantity Sold
product_qty = df.groupby('product')['quantity'].sum().sort_values(ascending=True)
product_qty.plot(kind='barh', ax=axes[1], color='coral')
axes[1].set_title('Quantity Sold by Product', fontsize=14, fontweight='bold')
axes[1].set_xlabel('Quantity')

plt.tight_layout()
plt.savefig('viz_01_product_sales.png', dpi=150, bbox_inches='tight')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# 2. SALES BY REGION (Bar + Pie)
# ═══════════════════════════════════════════════════════════════════
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

region_sales = df.groupby('region')['total_sales'].sum()

# Bar Chart
region_sales.sort_values().plot(kind='barh', ax=axes[0], color='seagreen')
axes[0].set_title('Total Sales by Region', fontsize=14, fontweight='bold')
axes[0].set_xlabel('Total Sales (Rp)')

# Pie Chart
region_sales.plot(kind='pie', ax=axes[1], autopct='%1.1f%%', colors=sns.color_palette('husl', 5))
axes[1].set_title('Sales Distribution by Region', fontsize=14, fontweight='bold')
axes[1].set_ylabel('')

plt.tight_layout()
plt.savefig('viz_02_region_sales.png', dpi=150, bbox_inches='tight')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# 3. MONTHLY SALES TREND (Line Chart)
# ═══════════════════════════════════════════════════════════════════
fig, ax = plt.subplots(figsize=(12, 5))

monthly = df.groupby(df['date'].dt.to_period('M'))['total_sales'].sum()
monthly.index = monthly.index.to_timestamp()

monthly.plot(ax=ax, marker='o', linewidth=2, markersize=8, color='purple')
ax.set_title('Monthly Sales Trend', fontsize=14, fontweight='bold')
ax.set_xlabel('Month')
ax.set_ylabel('Total Sales (Rp)')
ax.ticklabel_format(style='plain', axis='y')

# Add trend line
z = np.polyfit(range(len(monthly)), monthly.values, 1)
p = np.poly1d(z)
ax.plot(monthly.index, p(range(len(monthly))), "r--", alpha=0.8, label='Trend')
ax.legend()

plt.savefig('viz_03_monthly_trend.png', dpi=150, bbox_inches='tight')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# 4. SALES BY DAY OF WEEK (Bar Chart)
# ═══════════════════════════════════════════════════════════════════
fig, ax = plt.subplots(figsize=(10, 5))

day_order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
day_sales = df.groupby('day_name')['total_sales'].mean().reindex(day_order)

colors = ['#ff9999' if day in ['Saturday', 'Sunday'] else '#66b3ff' for day in day_order]
day_sales.plot(kind='bar', ax=ax, color=colors)
ax.set_title('Average Sales by Day of Week', fontsize=14, fontweight='bold')
ax.set_xlabel('')
ax.set_ylabel('Average Sales (Rp)')
ax.set_xticklabels(day_order, rotation=45)

plt.tight_layout()
plt.savefig('viz_04_day_of_week.png', dpi=150, bbox_inches='tight')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# 5. DISTRIBUTION OF SALES (Histogram + KDE)
# ═══════════════════════════════════════════════════════════════════
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Total Sales Distribution
sns.histplot(df['total_sales'], bins=30, kde=True, ax=axes[0], color='steelblue')
axes[0].set_title('Distribution of Transaction Values', fontsize=14, fontweight='bold')
axes[0].set_xlabel('Total Sales (Rp)')
axes[0].ticklabel_format(style='plain', axis='x')

# Quantity Distribution  
sns.histplot(df['quantity'], bins=10, kde=True, ax=axes[1], color='coral')
axes[1].set_title('Distribution of Quantity Sold', fontsize=14, fontweight='bold')
axes[1].set_xlabel('Quantity')

plt.tight_layout()
plt.savefig('viz_05_distributions.png', dpi=150, bbox_inches='tight')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# 6. HEATMAP - SALES BY REGION AND PRODUCT
# ═══════════════════════════════════════════════════════════════════
fig, ax = plt.subplots(figsize=(10, 6))

pivot = df.pivot_table(values='total_sales', index='region', columns='product', aggfunc='sum')
sns.heatmap(pivot, annot=True, fmt=',.0f', cmap='YlOrRd', ax=ax)
ax.set_title('Sales Heatmap: Region vs Product', fontsize=14, fontweight='bold')

plt.tight_layout()
plt.savefig('viz_06_heatmap.png', dpi=150, bbox_inches='tight')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# 7. BOX PLOT - SALES BY CATEGORY
# ═══════════════════════════════════════════════════════════════════
fig, ax = plt.subplots(figsize=(10, 5))

sns.boxplot(data=df, x='category', y='total_sales', palette='Set2', ax=ax)
ax.set_title('Sales Distribution by Category', fontsize=14, fontweight='bold')
ax.set_xlabel('Category')
ax.set_ylabel('Total Sales (Rp)')
ax.ticklabel_format(style='plain', axis='y')

plt.tight_layout()
plt.savefig('viz_07_boxplot.png', dpi=150, bbox_inches='tight')
plt.show()

print("\n✓ All visualizations saved!")
```

---

## 7. Step 5: Key Insights dan Recommendations

```python
# STEP 5: KEY INSIGHTS & RECOMMENDATIONS

import pandas as pd
import numpy as np

df = pd.read_csv('sales_data_cleaned.csv', parse_dates=['date'])

print("=" * 70)
print("                    KEY INSIGHTS & RECOMMENDATIONS")
print("=" * 70)

# ═══════════════════════════════════════════════════════════════════
# INSIGHT 1: TOP PERFORMING PRODUCTS
# ═══════════════════════════════════════════════════════════════════
print("\n" + "=" * 70)
print("📊 INSIGHT 1: TOP PERFORMING PRODUCTS")
print("=" * 70)

product_perf = df.groupby('product').agg({
    'total_sales': 'sum',
    'quantity': 'sum',
    'transaction_id': 'count'
}).sort_values('total_sales', ascending=False)

total_revenue = df['total_sales'].sum()
top_product = product_perf.index[0]
top_revenue = product_perf.loc[top_product, 'total_sales']
top_pct = (top_revenue / total_revenue * 100)

print(f"\n✓ {top_product} adalah produk dengan revenue tertinggi:")
print(f"  - Revenue: Rp {top_revenue:,.0f} ({top_pct:.1f}% dari total)")
print(f"  - Quantity sold: {product_perf.loc[top_product, 'quantity']:,.0f}")

print("\n💡 RECOMMENDATION:")
print(f"  → Fokus pada promosi {top_product} untuk maksimalkan revenue")
print(f"  → Pertimbangkan bundle deals dengan produk accessories")

# ═══════════════════════════════════════════════════════════════════
# INSIGHT 2: REGIONAL PERFORMANCE
# ═══════════════════════════════════════════════════════════════════
print("\n" + "=" * 70)
print("📊 INSIGHT 2: REGIONAL PERFORMANCE")
print("=" * 70)

region_perf = df.groupby('region')['total_sales'].agg(['sum', 'mean', 'count'])
region_perf.columns = ['total', 'avg', 'count']
region_perf = region_perf.sort_values('total', ascending=False)

top_region = region_perf.index[0]
bottom_region = region_perf.index[-1]

print(f"\n✓ Top performing region: {top_region}")
print(f"  - Total revenue: Rp {region_perf.loc[top_region, 'total']:,.0f}")
print(f"  - Transactions: {region_perf.loc[top_region, 'count']:,.0f}")

print(f"\n✓ Lowest performing region: {bottom_region}")
print(f"  - Total revenue: Rp {region_perf.loc[bottom_region, 'total']:,.0f}")
print(f"  - Transactions: {region_perf.loc[bottom_region, 'count']:,.0f}")

print("\n💡 RECOMMENDATION:")
print(f"  → Tingkatkan marketing effort di {bottom_region}")
print(f"  → Pelajari strategi sukses di {top_region} untuk replikasi")

# ═══════════════════════════════════════════════════════════════════
# INSIGHT 3: SALES PATTERN BY DAY
# ═══════════════════════════════════════════════════════════════════
print("\n" + "=" * 70)
print("📊 INSIGHT 3: SALES PATTERN BY DAY")
print("=" * 70)

day_sales = df.groupby('day_name')['total_sales'].mean()
day_order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
day_sales = day_sales.reindex(day_order)

best_day = day_sales.idxmax()
worst_day = day_sales.idxmin()

print(f"\n✓ Best sales day: {best_day}")
print(f"  - Average sales: Rp {day_sales[best_day]:,.0f}")

print(f"\n✓ Lowest sales day: {worst_day}")
print(f"  - Average sales: Rp {day_sales[worst_day]:,.0f}")

weekend_avg = (day_sales['Saturday'] + day_sales['Sunday']) / 2
weekday_avg = day_sales[['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday']].mean()

print(f"\n✓ Weekend vs Weekday:")
print(f"  - Weekend average: Rp {weekend_avg:,.0f}")
print(f"  - Weekday average: Rp {weekday_avg:,.0f}")

print("\n💡 RECOMMENDATION:")
print(f"  → Schedule promotions on {best_day} for maximum impact")
print(f"  → Consider special offers on {worst_day} to boost sales")

# ═══════════════════════════════════════════════════════════════════
# INSIGHT 4: MONTHLY TREND
# ═══════════════════════════════════════════════════════════════════
print("\n" + "=" * 70)
print("📊 INSIGHT 4: MONTHLY TREND")
print("=" * 70)

monthly = df.groupby(df['date'].dt.month)['total_sales'].sum()
best_month = monthly.idxmax()
worst_month = monthly.idxmin()

import calendar
print(f"\n✓ Best performing month: {calendar.month_name[best_month]}")
print(f"  - Revenue: Rp {monthly[best_month]:,.0f}")

print(f"\n✓ Lowest performing month: {calendar.month_name[worst_month]}")
print(f"  - Revenue: Rp {monthly[worst_month]:,.0f}")

# Trend analysis
growth = (monthly.iloc[-1] - monthly.iloc[0]) / monthly.iloc[0] * 100 if len(monthly) > 1 else 0

print(f"\n✓ Growth trend: {'+' if growth > 0 else ''}{growth:.1f}%")

print("\n💡 RECOMMENDATION:")
print(f"  → Prepare extra inventory for {calendar.month_name[best_month]}")
print(f"  → Plan clearance sales for {calendar.month_name[worst_month]}")

# ═══════════════════════════════════════════════════════════════════
# EXECUTIVE SUMMARY
# ═══════════════════════════════════════════════════════════════════
print("\n" + "=" * 70)
print("                        EXECUTIVE SUMMARY")
print("=" * 70)

print(f"""
📈 PERFORMANCE HIGHLIGHTS:
   • Total Revenue: Rp {df['total_sales'].sum():,.0f}
   • Total Transactions: {len(df):,}
   • Average Transaction: Rp {df['total_sales'].mean():,.0f}
   
🏆 TOP PERFORMERS:
   • Best Product: {top_product}
   • Best Region: {top_region}
   • Best Day: {best_day}
   • Best Month: {calendar.month_name[best_month]}

📋 KEY ACTIONS:
   1. Focus marketing on {top_product} and {top_region}
   2. Increase presence in {bottom_region}
   3. Run promotions on {worst_day} to balance weekly sales
   4. Prepare for seasonality in {calendar.month_name[best_month]}
""")
```

---

## 8. Complete Project Code

```python
# COMPLETE PROJECT: SALES DATA ANALYSIS
# ═══════════════════════════════════════════════════════════════════

"""
MINI PROJECT: END-TO-END SALES DATA ANALYSIS
============================================

This project demonstrates a complete data analysis workflow:
1. Data Loading
2. Data Cleaning
3. Exploratory Data Analysis
4. Data Visualization
5. Insights & Recommendations

Author: [Your Name]
Date: 2024
"""

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from datetime import datetime
import warnings
warnings.filterwarnings('ignore')

# ═══════════════════════════════════════════════════════════════════
# CONFIGURATION
# ═══════════════════════════════════════════════════════════════════
DATA_FILE = 'sales_data.csv'
OUTPUT_DIR = 'output/'
FIGURE_DPI = 150

sns.set_style("whitegrid")
plt.rcParams['figure.figsize'] = (12, 6)

# ═══════════════════════════════════════════════════════════════════
# MAIN FUNCTIONS
# ═══════════════════════════════════════════════════════════════════

def load_data(filepath):
    """Load and parse data from CSV"""
    df = pd.read_csv(filepath, parse_dates=['date'])
    print(f"Loaded {len(df)} rows from {filepath}")
    return df

def clean_data(df):
    """Clean data: handle missing values, duplicates, types"""
    # Remove duplicates
    initial_rows = len(df)
    df = df.drop_duplicates()
    print(f"Removed {initial_rows - len(df)} duplicate rows")
    
    # Handle missing values
    df['region'] = df['region'].fillna(df['region'].mode()[0])
    
    # Feature engineering
    df['year'] = df['date'].dt.year
    df['month'] = df['date'].dt.month
    df['day_name'] = df['date'].dt.day_name()
    
    return df

def generate_summary(df):
    """Generate summary statistics"""
    summary = {
        'total_revenue': df['total_sales'].sum(),
        'total_transactions': len(df),
        'avg_transaction': df['total_sales'].mean(),
        'top_product': df.groupby('product')['total_sales'].sum().idxmax(),
        'top_region': df.groupby('region')['total_sales'].sum().idxmax()
    }
    return summary

def create_visualizations(df, output_dir):
    """Create and save all visualizations"""
    
    # 1. Product Sales Bar Chart
    fig, ax = plt.subplots(figsize=(10, 5))
    df.groupby('product')['total_sales'].sum().sort_values().plot(
        kind='barh', ax=ax, color='steelblue'
    )
    ax.set_title('Sales by Product')
    plt.tight_layout()
    plt.savefig(f'{output_dir}product_sales.png', dpi=FIGURE_DPI)
    plt.close()
    
    # 2. Monthly Trend
    fig, ax = plt.subplots(figsize=(12, 5))
    monthly = df.groupby(df['date'].dt.to_period('M'))['total_sales'].sum()
    monthly.plot(ax=ax, marker='o')
    ax.set_title('Monthly Sales Trend')
    plt.tight_layout()
    plt.savefig(f'{output_dir}monthly_trend.png', dpi=FIGURE_DPI)
    plt.close()
    
    print(f"Visualizations saved to {output_dir}")

def main():
    """Main execution function"""
    print("=" * 60)
    print("SALES DATA ANALYSIS PROJECT")
    print("=" * 60)
    
    # Step 1: Load Data
    print("\n[1/4] Loading data...")
    df = load_data(DATA_FILE)
    
    # Step 2: Clean Data
    print("\n[2/4] Cleaning data...")
    df = clean_data(df)
    
    # Step 3: Generate Summary
    print("\n[3/4] Generating summary...")
    summary = generate_summary(df)
    
    # Step 4: Create Visualizations
    print("\n[4/4] Creating visualizations...")
    create_visualizations(df, OUTPUT_DIR)
    
    # Print Results
    print("\n" + "=" * 60)
    print("ANALYSIS COMPLETE")
    print("=" * 60)
    print(f"\nTotal Revenue: Rp {summary['total_revenue']:,.0f}")
    print(f"Top Product: {summary['top_product']}")
    print(f"Top Region: {summary['top_region']}")

if __name__ == "__main__":
    main()
```

---

## 9. Latihan Mandiri

### Project Assignment

```
TUGAS PROYEK AKHIR

Pilih salah satu dataset dan lakukan analisis end-to-end:

OPSI 1: E-Commerce Data
- Analisis pola pembelian customer
- Identifikasi produk terlaris
- Analisis customer segmentation

OPSI 2: Weather Data
- Analisis trend suhu dan curah hujan
- Korelasi antar variabel cuaca
- Prediksi sederhana

OPSI 3: Student Performance
- Analisis faktor yang mempengaruhi nilai
- Perbandingan performa antar kelompok
- Visualisasi distribusi nilai

DELIVERABLES:
1. Jupyter Notebook dengan kode lengkap
2. Minimum 5 visualisasi informatif
3. Executive summary (1 halaman)
4. Presentasi findings (5-10 slides)

KRITERIA PENILAIAN:
- Data cleaning completeness (20%)
- EDA depth and quality (25%)
- Visualization quality (25%)
- Insights and recommendations (20%)
- Code quality and documentation (10%)
```

---

## 10. Rangkuman Mata Kuliah

```
RANGKUMAN MATA KULIAH: PEMROGRAMAN DASAR SAINS DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PERTEMUAN 1-3: PYTHON FUNDAMENTALS                                    │
│  ─────────────────────────────────────────────────────────────────────  │
│  • Variables, data types, operators                                    │
│  • Lists, tuples, dictionaries, sets                                  │
│  • Control flow: if/elif/else, for, while                             │
│                                                                         │
│  PERTEMUAN 4-5: FUNCTIONS & FILE HANDLING                              │
│  ─────────────────────────────────────────────────────────────────────  │
│  • Functions, parameters, return values                               │
│  • Lambda, scope, decorators                                          │
│  • Reading/writing CSV, JSON, Pickle                                  │
│                                                                         │
│  PERTEMUAN 6: NUMPY                                                    │
│  ─────────────────────────────────────────────────────────────────────  │
│  • Arrays, indexing, slicing                                          │
│  • Vectorized operations, broadcasting                                │
│  • Linear algebra, statistics                                         │
│                                                                         │
│  PERTEMUAN 7-8: PANDAS                                                 │
│  ─────────────────────────────────────────────────────────────────────  │
│  • Series, DataFrame                                                  │
│  • Selection, filtering, modification                                 │
│  • GroupBy, merge, pivot tables                                      │
│  • Missing values, data cleaning                                      │
│                                                                         │
│  PERTEMUAN 9: DATA VISUALIZATION                                       │
│  ─────────────────────────────────────────────────────────────────────  │
│  • Matplotlib: line, bar, scatter, histogram                         │
│  • Seaborn: statistical visualization                                 │
│  • Customization and export                                           │
│                                                                         │
│  PERTEMUAN 10: MINI PROJECT                                            │
│  ─────────────────────────────────────────────────────────────────────  │
│  • End-to-end data analysis workflow                                  │
│  • Integration of all skills                                          │
│  • Generating insights and recommendations                            │
│                                                                         │
│  ═══════════════════════════════════════════════════════════════════  │
│                                                                         │
│  🎯 NEXT STEPS:                                                        │
│  • Machine Learning dengan Scikit-learn                               │
│  • Deep Learning dengan TensorFlow/PyTorch                            │
│  • Big Data dengan Spark                                              │
│  • Data Engineering dan Pipeline                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. Python Data Science Handbook - Jake VanderPlas
2. Pandas Documentation: https://pandas.pydata.org/docs/
3. Matplotlib Documentation: https://matplotlib.org/
4. Seaborn Documentation: https://seaborn.pydata.org/
5. Kaggle Datasets: https://www.kaggle.com/datasets

---

## 12. Penutup

Selamat! Anda telah menyelesaikan mata kuliah **Pemrograman Dasar Sains Data**. 

Dengan fondasi yang telah dibangun, Anda siap untuk melanjutkan ke topik yang lebih advanced seperti Machine Learning, Deep Learning, dan Big Data Processing.

**"The goal is to turn data into information, and information into insight."** - Carly Fiorina
