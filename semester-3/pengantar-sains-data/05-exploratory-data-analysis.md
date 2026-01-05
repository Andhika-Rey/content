# Exploratory Data Analysis (EDA)
**Persona:** Dr. Maya Kartika, S.Si., M.Sc., Ph.D.
**Mata Kuliah:** Pengantar Sains Data
**Kode:** 01055
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** EDA, exploratory data analysis, univariate, bivariate, correlation, distribution, Pandas, Matplotlib, Seaborn

---

## 1. Apa itu EDA?

```
EXPLORATORY DATA ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  EDA adalah proses menganalisis dataset untuk:                         │
│  • Memahami struktur dan karakteristik data                           │
│  • Menemukan pola, anomali, dan hubungan                              │
│  • Memformulasikan hipotesis                                           │
│  • Mempersiapkan data untuk modeling                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│                         EDA GOALS                                      │
│                                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐   │
│  │  SUMMARIZE  │  │   DETECT    │  │    FIND     │  │   PREPARE   │   │
│  │    DATA     │  │  ANOMALIES  │  │  PATTERNS   │  │    FOR ML   │   │
│  │             │  │             │  │             │  │             │   │
│  │ Statistics  │  │  Outliers   │  │ Correlation │  │  Features   │   │
│  │ Distribution│  │   Missing   │  │   Trends    │  │  Selection  │   │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EDA PROCESS:                                                          │
│                                                                         │
│  1. UNDERSTAND DATA STRUCTURE                                          │
│     • Dimensions, types, columns                                      │
│                                                                         │
│  2. UNIVARIATE ANALYSIS                                                │
│     • Analyze each variable individually                              │
│                                                                         │
│  3. BIVARIATE ANALYSIS                                                 │
│     • Analyze relationships between pairs                             │
│                                                                         │
│  4. MULTIVARIATE ANALYSIS                                              │
│     • Analyze multiple variables together                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Initial Data Inspection

```
INITIAL DATA INSPECTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  import pandas as pd                                                   │
│  import numpy as np                                                    │
│  import matplotlib.pyplot as plt                                       │
│  import seaborn as sns                                                 │
│                                                                         │
│  # Load sample dataset                                                 │
│  df = sns.load_dataset('tips')                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BASIC STRUCTURE:                                                      │
│                                                                         │
│  df.shape              # (244, 7) → 244 rows, 7 columns               │
│  df.columns            # Column names                                  │
│  df.dtypes             # Data types                                    │
│  df.head()             # First 5 rows                                  │
│  df.tail()             # Last 5 rows                                   │
│  df.sample(5)          # Random 5 rows                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DATA INFO:                                                            │
│                                                                         │
│  df.info()                                                             │
│                                                                         │
│  Output:                                                               │
│  <class 'pandas.core.frame.DataFrame'>                                │
│  RangeIndex: 244 entries, 0 to 243                                    │
│  Data columns (total 7 columns):                                       │
│   #   Column      Non-Null Count  Dtype                               │
│  ---  ------      --------------  -----                               │
│   0   total_bill  244 non-null    float64                             │
│   1   tip         244 non-null    float64                             │
│   2   sex         244 non-null    category                            │
│   3   smoker      244 non-null    category                            │
│   4   day         244 non-null    category                            │
│   5   time        244 non-null    category                            │
│   6   size        244 non-null    int64                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SUMMARY STATISTICS:                                                   │
│                                                                         │
│  df.describe()         # Numeric columns only                         │
│  df.describe(include='all')  # All columns                            │
│                                                                         │
│  ┌──────────────┬──────────────┬─────────────┬──────────────┐          │
│  │              │  total_bill  │     tip     │     size     │          │
│  ├──────────────┼──────────────┼─────────────┼──────────────┤          │
│  │ count        │   244.00     │   244.00    │   244.00     │          │
│  │ mean         │    19.79     │     3.00    │     2.57     │          │
│  │ std          │     8.90     │     1.38    │     0.95     │          │
│  │ min          │     3.07     │     1.00    │     1.00     │          │
│  │ 25%          │    13.35     │     2.00    │     2.00     │          │
│  │ 50% (median) │    17.80     │     2.90    │     2.00     │          │
│  │ 75%          │    24.13     │     3.56    │     3.00     │          │
│  │ max          │    50.81     │    10.00    │     6.00     │          │
│  └──────────────┴──────────────┴─────────────┴──────────────┘          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Univariate Analysis

```
UNIVARIATE ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Analisis SATU variabel untuk memahami distribusi dan karakteristik.  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  NUMERICAL VARIABLES:                                                  │
│  ────────────────────                                                  │
│                                                                         │
│  # Statistics                                                          │
│  df['total_bill'].mean()      # Mean                                   │
│  df['total_bill'].median()    # Median                                 │
│  df['total_bill'].mode()      # Mode                                   │
│  df['total_bill'].std()       # Standard deviation                    │
│  df['total_bill'].var()       # Variance                               │
│  df['total_bill'].skew()      # Skewness                               │
│  df['total_bill'].kurtosis()  # Kurtosis                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HISTOGRAMS:                                                           │
│  ───────────                                                           │
│                                                                         │
│  # Basic histogram                                                     │
│  plt.hist(df['total_bill'], bins=20, edgecolor='black')                │
│  plt.xlabel('Total Bill')                                              │
│  plt.ylabel('Frequency')                                               │
│  plt.title('Distribution of Total Bill')                               │
│  plt.show()                                                            │
│                                                                         │
│  # Seaborn histogram with KDE                                          │
│  sns.histplot(df['total_bill'], kde=True)                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BOX PLOTS:                                                            │
│  ──────────                                                            │
│                                                                         │
│  # Detect outliers                                                     │
│  sns.boxplot(x=df['total_bill'])                                       │
│                                                                         │
│     ●   ← Outlier                                                      │
│     │                                                                  │
│  ───┼─────────────────  ← Upper whisker                               │
│  ┌──┴──────────────────┐                                               │
│  │          │          │  Q3                                           │
│  │          │──────────│  Median                                       │
│  │          │          │  Q1                                           │
│  └──────────┴──────────┘                                               │
│  ───────────────────────  ← Lower whisker                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.1 Categorical Variables

```
CATEGORICAL VARIABLE ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  VALUE COUNTS:                                                         │
│  ─────────────                                                         │
│                                                                         │
│  df['day'].value_counts()                                              │
│                                                                         │
│  Sat     87                                                            │
│  Sun     76                                                            │
│  Thur    62                                                            │
│  Fri     19                                                            │
│                                                                         │
│  # Percentage                                                          │
│  df['day'].value_counts(normalize=True) * 100                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BAR CHARTS:                                                           │
│  ───────────                                                           │
│                                                                         │
│  # Simple bar chart                                                    │
│  df['day'].value_counts().plot(kind='bar')                             │
│  plt.xlabel('Day')                                                     │
│  plt.ylabel('Count')                                                   │
│  plt.title('Number of Bills by Day')                                   │
│  plt.xticks(rotation=0)                                                │
│                                                                         │
│  # Seaborn countplot                                                   │
│  sns.countplot(x='day', data=df, order=['Thur','Fri','Sat','Sun'])    │
│                                                                         │
│         │                                                              │
│      87 │  ████████████████████████                                    │
│      76 │  ████████████████████                                        │
│      62 │  ████████████████                                            │
│      19 │  █████                                                       │
│         └─────────────────────────                                     │
│           Thur   Fri   Sat   Sun                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PIE CHARTS (use sparingly):                                           │
│  ─────────────────────────                                             │
│                                                                         │
│  df['day'].value_counts().plot(kind='pie', autopct='%1.1f%%')          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Bivariate Analysis

```
BIVARIATE ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Analisis HUBUNGAN antara DUA variabel.                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPES OF RELATIONSHIPS:                                               │
│                                                                         │
│  1. Numerical vs Numerical  → Scatter plot, Correlation               │
│  2. Categorical vs Numerical → Box plot, Violin plot                  │
│  3. Categorical vs Categorical → Crosstab, Heatmap                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. NUMERICAL vs NUMERICAL:                                            │
│  ──────────────────────────                                            │
│                                                                         │
│  # Scatter plot                                                        │
│  plt.scatter(df['total_bill'], df['tip'])                              │
│  plt.xlabel('Total Bill')                                              │
│  plt.ylabel('Tip')                                                     │
│  plt.title('Total Bill vs Tip')                                        │
│                                                                         │
│  # Seaborn with regression line                                        │
│  sns.regplot(x='total_bill', y='tip', data=df)                         │
│                                                                         │
│     tip                                                                │
│      │                                      ●                          │
│   10 │                                  ●                              │
│      │                         ●    ●                                  │
│    5 │               ●  ● ● ● ●                                        │
│      │         ●● ●●●●●●                                               │
│    0 │────────────────────────────────  total_bill                    │
│        0    10    20    30    40    50                                 │
│                                                                         │
│  # Correlation coefficient                                             │
│  df['total_bill'].corr(df['tip'])    # 0.68                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.1 More Bivariate Plots

```
MORE BIVARIATE VISUALIZATIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  2. CATEGORICAL vs NUMERICAL:                                          │
│  ────────────────────────────                                          │
│                                                                         │
│  # Box plot by category                                                │
│  sns.boxplot(x='day', y='total_bill', data=df)                         │
│                                                                         │
│  # Violin plot (shows distribution)                                    │
│  sns.violinplot(x='day', y='total_bill', data=df)                      │
│                                                                         │
│  # Bar plot with mean                                                  │
│  sns.barplot(x='day', y='total_bill', data=df)  # Shows mean + CI     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. CATEGORICAL vs CATEGORICAL:                                        │
│  ──────────────────────────────                                        │
│                                                                         │
│  # Cross-tabulation                                                    │
│  pd.crosstab(df['sex'], df['smoker'])                                  │
│                                                                         │
│  smoker    Yes   No                                                    │
│  sex                                                                   │
│  Male      60    97                                                    │
│  Female    33    54                                                    │
│                                                                         │
│  # Heatmap of crosstab                                                 │
│  sns.heatmap(pd.crosstab(df['sex'], df['smoker']),                     │
│              annot=True, fmt='d', cmap='Blues')                        │
│                                                                         │
│  # Stacked bar chart                                                   │
│  pd.crosstab(df['sex'], df['smoker']).plot(kind='bar', stacked=True)  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  GROUPED ANALYSIS:                                                     │
│  ─────────────────                                                     │
│                                                                         │
│  # Mean by groups                                                      │
│  df.groupby('day')['total_bill'].mean()                                │
│  df.groupby(['day', 'time'])['total_bill'].mean()                      │
│                                                                         │
│  # Multiple aggregations                                               │
│  df.groupby('day')['total_bill'].agg(['mean', 'median', 'std'])        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Correlation Analysis

```
CORRELATION ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CORRELATION shows linear relationship between numerical variables.    │
│  Range: -1 (perfect negative) to +1 (perfect positive)                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CORRELATION TYPES:                                                    │
│                                                                         │
│  r = +1           r = -1           r = 0                              │
│  (Perfect +)      (Perfect -)      (No correlation)                   │
│                                                                         │
│      y │    ●      y │ ●           y │       ●                         │
│        │   ●         │  ●            │  ●         ●                    │
│        │  ●          │   ●           │    ●   ●                        │
│        │ ●           │    ●          │  ●       ●                      │
│        └──────x      └──────x        └──────────x                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CORRELATION MATRIX:                                                   │
│  ───────────────────                                                   │
│                                                                         │
│  # Calculate correlation matrix                                        │
│  corr_matrix = df[['total_bill', 'tip', 'size']].corr()                │
│  print(corr_matrix)                                                    │
│                                                                         │
│  ┌────────────┬────────────┬──────────┬──────────┐                     │
│  │            │ total_bill │   tip    │   size   │                     │
│  ├────────────┼────────────┼──────────┼──────────┤                     │
│  │ total_bill │   1.000    │  0.676   │  0.598   │                     │
│  │ tip        │   0.676    │  1.000   │  0.489   │                     │
│  │ size       │   0.598    │  0.489   │  1.000   │                     │
│  └────────────┴────────────┴──────────┴──────────┘                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CORRELATION HEATMAP:                                                  │
│  ────────────────────                                                  │
│                                                                         │
│  plt.figure(figsize=(8, 6))                                            │
│  sns.heatmap(corr_matrix,                                              │
│              annot=True,         # Show values                         │
│              cmap='coolwarm',    # Color palette                       │
│              center=0,           # Center color at 0                   │
│              vmin=-1, vmax=1)    # Range                               │
│  plt.title('Correlation Matrix')                                       │
│                                                                         │
│  # Pair plot (scatter matrix)                                          │
│  sns.pairplot(df[['total_bill', 'tip', 'size']])                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Distribution Analysis

```
DISTRIBUTION ANALYSIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  NORMAL DISTRIBUTION:                                                  │
│  ────────────────────                                                  │
│                                                                         │
│              ┌───────────────────────────────────────┐                 │
│              │             ╱╲                        │                 │
│              │            ╱  ╲                       │                 │
│              │           ╱    ╲                      │                 │
│              │          ╱      ╲                     │                 │
│              │         ╱        ╲                    │                 │
│              │        ╱          ╲                   │                 │
│              │       ╱            ╲                  │                 │
│              │     ╱                ╲                │                 │
│              │   ╱                    ╲              │                 │
│              │─╱──────────────────────────╲─        │                 │
│              │ μ-2σ  μ-σ   μ    μ+σ  μ+2σ          │                 │
│              └───────────────────────────────────────┘                 │
│                                                                         │
│  • Mean = Median = Mode                                               │
│  • 68% within 1σ, 95% within 2σ, 99.7% within 3σ                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SKEWNESS:                                                             │
│  ─────────                                                             │
│                                                                         │
│  Left-Skewed        Normal           Right-Skewed                     │
│  (Negative)                          (Positive)                        │
│                                                                         │
│       ╱╲                ╱╲                  ╱╲                          │
│      ╱  ╲              ╱  ╲                ╱  ╲                         │
│     ╱    ╲            ╱    ╲              ╱    ╲                        │
│    ╱      ╲          ╱      ╲            ╱      ╲                       │
│  ─╱────────╲──     ─╱────────╲─       ─╱────────╲───                   │
│  ◄─── tail                              tail ───►                      │
│  median < mean     median = mean     mean > median                     │
│                                                                         │
│  from scipy.stats import skew, kurtosis                               │
│  skew(df['total_bill'])      # > 0 right-skewed, < 0 left-skewed     │
│  kurtosis(df['total_bill'])  # Peakedness                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CHECK NORMALITY:                                                      │
│  ────────────────                                                      │
│                                                                         │
│  # Q-Q Plot                                                            │
│  from scipy import stats                                               │
│  stats.probplot(df['total_bill'], dist="norm", plot=plt)              │
│  plt.show()                                                            │
│                                                                         │
│  # Shapiro-Wilk test                                                   │
│  stat, p = stats.shapiro(df['total_bill'])                             │
│  if p > 0.05:                                                          │
│      print("Normally distributed")                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Multivariate Visualization

```
MULTIVARIATE VISUALIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Visualisasi lebih dari 2 variabel sekaligus.                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COLORED SCATTER PLOT:                                                 │
│  ─────────────────────                                                 │
│                                                                         │
│  # Color by category                                                   │
│  sns.scatterplot(x='total_bill', y='tip',                              │
│                  hue='smoker',       # Color                           │
│                  style='sex',        # Marker shape                    │
│                  size='size',        # Marker size                     │
│                  data=df)                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FACET GRID (Multiple plots):                                          │
│  ────────────────────────────                                          │
│                                                                         │
│  # One column per category                                             │
│  g = sns.FacetGrid(df, col='time', row='smoker')                       │
│  g.map(sns.scatterplot, 'total_bill', 'tip')                           │
│                                                                         │
│  ┌─────────────────┬─────────────────┐                                 │
│  │  Lunch/Smoker   │  Dinner/Smoker  │                                 │
│  │     ● ●         │      ● ●  ●     │                                 │
│  │   ●   ●●        │   ● ●●●●●       │                                 │
│  ├─────────────────┼─────────────────┤                                 │
│  │ Lunch/Non-smoker│Dinner/Non-smoker│                                 │
│  │    ●●●  ●       │   ●●●●●●●●      │                                 │
│  │  ●●●●●●         │  ●●●●●●●●●●     │                                 │
│  └─────────────────┴─────────────────┘                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PAIR PLOT WITH HUE:                                                   │
│  ───────────────────                                                   │
│                                                                         │
│  sns.pairplot(df, hue='sex',                                           │
│               vars=['total_bill', 'tip', 'size'],                      │
│               diag_kind='kde')                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. EDA Tools & Automation

```
AUTOMATED EDA TOOLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Instead of manual EDA, use automated profiling tools:                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. PANDAS PROFILING (ydata-profiling):                                │
│  ──────────────────────────────────────                                │
│                                                                         │
│  pip install ydata-profiling                                           │
│                                                                         │
│  from ydata_profiling import ProfileReport                             │
│                                                                         │
│  profile = ProfileReport(df, title="Tips Dataset Report")              │
│  profile.to_file("eda_report.html")                                    │
│                                                                         │
│  # Output contains:                                                    │
│  # - Overview (types, missing, duplicates)                            │
│  # - Variables (stats, distribution, frequent values)                 │
│  # - Correlations                                                      │
│  # - Missing values analysis                                          │
│  # - Warnings                                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. SWEETVIZ:                                                          │
│  ────────────                                                          │
│                                                                         │
│  pip install sweetviz                                                  │
│                                                                         │
│  import sweetviz as sv                                                 │
│                                                                         │
│  report = sv.analyze(df)                                               │
│  report.show_html("sweetviz_report.html")                              │
│                                                                         │
│  # Compare two datasets                                                │
│  comparison = sv.compare(train_df, test_df)                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. D-TALE:                                                            │
│  ──────────                                                            │
│                                                                         │
│  pip install dtale                                                     │
│                                                                         │
│  import dtale                                                          │
│  dtale.show(df)  # Opens interactive EDA in browser                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Complete EDA Example

```python
# COMPLETE EDA WORKFLOW

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Load data
df = sns.load_dataset('tips')

# ═══════════════════════════════════════════════════════════════════════
# 1. DATA OVERVIEW
# ═══════════════════════════════════════════════════════════════════════
print("="*50)
print("DATA OVERVIEW")
print("="*50)
print(f"Shape: {df.shape}")
print(f"\nData Types:\n{df.dtypes}")
print(f"\nMissing Values:\n{df.isnull().sum()}")
print(f"\nBasic Statistics:\n{df.describe()}")

# ═══════════════════════════════════════════════════════════════════════
# 2. UNIVARIATE ANALYSIS
# ═══════════════════════════════════════════════════════════════════════
fig, axes = plt.subplots(2, 2, figsize=(12, 10))

# Histogram of total_bill
sns.histplot(df['total_bill'], kde=True, ax=axes[0, 0])
axes[0, 0].set_title('Distribution of Total Bill')

# Box plot of tip
sns.boxplot(y=df['tip'], ax=axes[0, 1])
axes[0, 1].set_title('Box Plot of Tip')

# Bar chart of day
df['day'].value_counts().plot(kind='bar', ax=axes[1, 0])
axes[1, 0].set_title('Count by Day')

# Pie chart of time
df['time'].value_counts().plot(kind='pie', autopct='%1.1f%%', ax=axes[1, 1])
axes[1, 1].set_title('Proportion by Time')

plt.tight_layout()
plt.savefig('univariate_analysis.png')

# ═══════════════════════════════════════════════════════════════════════
# 3. BIVARIATE & CORRELATION
# ═══════════════════════════════════════════════════════════════════════
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

# Scatter plot
sns.regplot(x='total_bill', y='tip', data=df, ax=axes[0])
axes[0].set_title(f'Total Bill vs Tip (r={df["total_bill"].corr(df["tip"]):.3f})')

# Correlation heatmap
corr = df[['total_bill', 'tip', 'size']].corr()
sns.heatmap(corr, annot=True, cmap='coolwarm', center=0, ax=axes[1])
axes[1].set_title('Correlation Matrix')

plt.tight_layout()
plt.savefig('bivariate_analysis.png')

print("\n" + "="*50)
print("EDA Complete! Visualizations saved.")
print("="*50)
```

---

## 10. Latihan

### Latihan 1: EDA Practice

```
SOAL:

Gunakan dataset 'titanic' dari Seaborn:
df = sns.load_dataset('titanic')

1. Lakukan initial inspection (shape, info, describe)
2. Univariate: Buat histogram untuk 'age' dan 'fare'
3. Univariate: Buat bar chart untuk 'class' dan 'sex'
4. Bivariate: Scatter plot 'age' vs 'fare', warnai berdasarkan 'survived'
5. Bivariate: Box plot 'fare' per 'class'
6. Hitung correlation matrix dan buat heatmap
7. Insight: Temukan 3 insight menarik dari data!
```

---

## 11. Rangkuman

```
RINGKASAN EDA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. INITIAL INSPECTION                                                 │
│     • shape, info(), describe(), head()                               │
│                                                                         │
│  2. UNIVARIATE ANALYSIS                                                │
│     • Numerical: Histogram, Box plot, Statistics                      │
│     • Categorical: Bar chart, Value counts, Pie chart                 │
│                                                                         │
│  3. BIVARIATE ANALYSIS                                                 │
│     • Num vs Num: Scatter plot, Correlation                           │
│     • Cat vs Num: Box plot, Violin plot                               │
│     • Cat vs Cat: Crosstab, Heatmap                                   │
│                                                                         │
│  4. CORRELATION                                                        │
│     • corr() for matrix                                               │
│     • Heatmap for visualization                                       │
│     • Pair plot for multiple variables                                │
│                                                                         │
│  5. DISTRIBUTION                                                       │
│     • Check normality (skewness, Q-Q plot)                            │
│     • Understand shape of data                                        │
│                                                                         │
│  6. TOOLS                                                              │
│     • ydata-profiling, Sweetviz, D-Tale                              │
│     • Automates comprehensive EDA                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Referensi

1. McKinney, W. (2022). *Python for Data Analysis* (3rd ed.). O'Reilly.
2. VanderPlas, J. (2016). *Python Data Science Handbook*. O'Reilly.
3. Seaborn Documentation: https://seaborn.pydata.org/

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Statistik Deskriptif**
- Measures of central tendency
- Measures of dispersion
- Probability distributions
- Hypothesis testing basics
