# Visualisasi Data
**Persona:** Dr. Maya Kartika, S.Si., M.Sc., Ph.D.
**Mata Kuliah:** Pengantar Sains Data
**Kode:** 01055
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Intermediate
**Keywords:** data visualization, matplotlib, seaborn, plotly, chart types, visual encoding, storytelling

---

## 1. Pentingnya Visualisasi Data

```
WHY DATA VISUALIZATION?

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "A picture is worth a thousand words."                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RAW DATA:                         VISUALIZATION:                      │
│                                                                         │
│  x: 1, 2, 3, 4, 5, 6              │     ●                             │
│  y: 2, 4, 5, 4, 6, 7              │   ●   ●                           │
│                                    │ ●       ●                         │
│  ❓ What's the trend?              │●          ●                       │
│                                    └──────────────                     │
│                                    ✓ Trend is clear!                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PURPOSES OF VISUALIZATION:                                            │
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐         │
│  │    EXPLORE      │  │   COMMUNICATE   │  │     EXPLAIN     │         │
│  │                 │  │                 │  │                 │         │
│  │ Find patterns   │  │ Share insights  │  │ Tell stories   │         │
│  │ Spot anomalies  │  │ Present results │  │ Support claims │         │
│  │ Generate ideas  │  │ Inform decisions│  │ Educate others │         │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANSCOMBE'S QUARTET:                                                   │
│                                                                         │
│  4 datasets dengan statistik IDENTIK:                                 │
│  Mean X = 9, Mean Y = 7.5, Variance Y = 4.12, Correlation = 0.816    │
│                                                                         │
│  TAPI kalau divisualisasikan → SANGAT BERBEDA!                        │
│                                                                         │
│   Dataset I      Dataset II     Dataset III    Dataset IV              │
│    ●              ●  ●            ●              ●                     │
│   ● ●            ●    ●          ●              ●                     │
│  ●   ●          ●      ●        ●  ●            ●                     │
│                 ●        ●     ●                ●        ●             │
│                                                                         │
│  → Visualisasi mengungkap apa yang statistik tidak bisa!              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Principles of Effective Visualization

```
PRINCIPLES OF GOOD DATA VIZ

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CLARITY - Be clear, not clever                                     │
│     ─────────────────────────────                                      │
│     • Show data, not decoration                                       │
│     • Remove unnecessary elements                                     │
│     • Use clear labels and titles                                     │
│                                                                         │
│  2. ACCURACY - Don't mislead                                           │
│     ────────────────────────                                           │
│     • Start axes at zero (usually)                                    │
│     • Use appropriate scales                                          │
│     • Don't truncate or cherry-pick                                   │
│                                                                         │
│  3. EFFICIENCY - Maximize data-to-ink ratio                           │
│     ───────────────────────────────────────                            │
│     • Remove chartjunk (unnecessary graphics)                         │
│     • Simplify gridlines                                              │
│     • Use white space effectively                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON MISTAKES:                                                      │
│                                                                         │
│  ✗ 3D charts (distort perception)                                    │
│  ✗ Pie charts with too many slices                                   │
│  ✗ Dual Y-axes (confusing)                                           │
│  ✗ Rainbow color schemes                                              │
│  ✗ Truncated axes (misleading trends)                                │
│  ✗ Missing labels/titles                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DATA-INK RATIO (Edward Tufte):                                        │
│                                                                         │
│                    Data-Ink                                            │
│  Data-Ink Ratio = ────────────                                        │
│                    Total Ink                                           │
│                                                                         │
│  Goal: Maximize data-ink, minimize non-data-ink                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Chart Selection Guide

```
CHOOSING THE RIGHT CHART

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT DO YOU WANT TO SHOW?                                             │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  COMPARISON              DISTRIBUTION           RELATIONSHIP      │ │
│  │  ────────────            ────────────           ────────────      │ │
│  │  Compare values          Show spread            Show correlation  │ │
│  │                          of data                                  │ │
│  │  • Bar chart             • Histogram            • Scatter plot    │ │
│  │  • Column chart          • Box plot             • Bubble chart    │ │
│  │  • Grouped bar           • Violin plot          • Heatmap         │ │
│  │                          • Density plot                            │ │
│  │                                                                    │ │
│  │  COMPOSITION             TREND                                     │ │
│  │  ───────────             ─────                                     │ │
│  │  Part of whole           Change over time                          │ │
│  │                                                                    │ │
│  │  • Pie chart             • Line chart                              │ │
│  │  • Stacked bar           • Area chart                              │ │
│  │  • Treemap               • Sparkline                               │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  QUICK REFERENCE:                                                      │
│                                                                         │
│  ┌────────────────────┬─────────────────────────────────────────────┐  │
│  │ Purpose            │ Chart Type                                  │  │
│  ├────────────────────┼─────────────────────────────────────────────┤  │
│  │ Compare categories │ Bar chart (horizontal for many categories) │  │
│  │ Show trend         │ Line chart                                  │  │
│  │ Show distribution  │ Histogram, Box plot                        │  │
│  │ Show correlation   │ Scatter plot                               │  │
│  │ Part of whole      │ Pie (≤5 slices), Stacked bar               │  │
│  │ Compare 2 numerics │ Scatter plot                               │  │
│  │ Show hierarchy     │ Treemap                                    │  │
│  │ Geographic data    │ Map, Choropleth                            │  │
│  └────────────────────┴─────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Matplotlib Basics

```
MATPLOTLIB - The Foundation

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Matplotlib = library visualisasi dasar dan paling fleksibel.         │
│                                                                         │
│  pip install matplotlib                                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BASIC STRUCTURE:                                                      │
│                                                                         │
│  import matplotlib.pyplot as plt                                       │
│  import numpy as np                                                    │
│                                                                         │
│  # Data                                                                │
│  x = [1, 2, 3, 4, 5]                                                   │
│  y = [2, 4, 6, 8, 10]                                                  │
│                                                                         │
│  # Create plot                                                         │
│  plt.plot(x, y)                                                        │
│  plt.xlabel('X Axis')                                                  │
│  plt.ylabel('Y Axis')                                                  │
│  plt.title('My First Plot')                                            │
│  plt.show()                                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ANATOMY OF A MATPLOTLIB FIGURE:                                       │
│                                                                         │
│  ┌──────────────────────────────────────────┐                          │
│  │  FIGURE (container)                      │                          │
│  │  ┌────────────────────────────────────┐  │                          │
│  │  │  AXES (actual plot)               │  │                          │
│  │  │     Title                          │  │                          │
│  │  │  Y  ┌─────────────────────────┐   │  │                          │
│  │  │  L  │                         │   │  │                          │
│  │  │  a  │   Plot Area             │   │  │                          │
│  │  │  b  │         ●●●●            │   │  │                          │
│  │  │  e  │       ●                 │   │  │                          │
│  │  │  l  │     ●                   │   │  │                          │
│  │  │     └─────────────────────────┘   │  │                          │
│  │  │           X Label                  │  │                          │
│  │  └────────────────────────────────────┘  │                          │
│  └──────────────────────────────────────────┘                          │
│                                                                         │
│  fig, ax = plt.subplots()  # Object-oriented interface                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.1 Basic Chart Types

```python
# MATPLOTLIB BASIC CHARTS

import matplotlib.pyplot as plt
import numpy as np

# Sample data
categories = ['A', 'B', 'C', 'D', 'E']
values = [25, 40, 30, 55, 45]
x = np.linspace(0, 10, 100)
y = np.sin(x)

# Create 2x2 subplots
fig, axes = plt.subplots(2, 2, figsize=(12, 10))

# 1. LINE CHART
axes[0, 0].plot(x, y, color='blue', linewidth=2)
axes[0, 0].set_title('Line Chart')
axes[0, 0].set_xlabel('X')
axes[0, 0].set_ylabel('sin(x)')
axes[0, 0].grid(True, alpha=0.3)

# 2. BAR CHART
axes[0, 1].bar(categories, values, color='steelblue', edgecolor='black')
axes[0, 1].set_title('Bar Chart')
axes[0, 1].set_xlabel('Category')
axes[0, 1].set_ylabel('Value')

# 3. SCATTER PLOT
np.random.seed(42)
scatter_x = np.random.randn(50)
scatter_y = scatter_x + np.random.randn(50) * 0.5
axes[1, 0].scatter(scatter_x, scatter_y, alpha=0.7, c='green')
axes[1, 0].set_title('Scatter Plot')
axes[1, 0].set_xlabel('X')
axes[1, 0].set_ylabel('Y')

# 4. HISTOGRAM
data = np.random.normal(0, 1, 1000)
axes[1, 1].hist(data, bins=30, color='purple', edgecolor='black', alpha=0.7)
axes[1, 1].set_title('Histogram')
axes[1, 1].set_xlabel('Value')
axes[1, 1].set_ylabel('Frequency')

plt.tight_layout()
plt.savefig('basic_charts.png', dpi=150)
plt.show()
```

---

## 5. Seaborn for Statistical Plots

```
SEABORN - Statistical Visualization

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Seaborn = high-level interface built on Matplotlib.                  │
│  • Better aesthetics by default                                       │
│  • Works seamlessly with Pandas DataFrames                            │
│  • Statistical plots built-in                                         │
│                                                                         │
│  pip install seaborn                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  import seaborn as sns                                                 │
│  import pandas as pd                                                   │
│                                                                         │
│  # Set theme                                                           │
│  sns.set_theme(style="whitegrid")                                      │
│                                                                         │
│  # Load sample dataset                                                 │
│  tips = sns.load_dataset('tips')                                       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SEABORN PLOT TYPES:                                                   │
│                                                                         │
│  RELATIONAL:                                                           │
│  • sns.scatterplot()   - Scatter with hue/size                        │
│  • sns.lineplot()      - Lines with confidence intervals              │
│  • sns.relplot()       - Figure-level for facets                      │
│                                                                         │
│  DISTRIBUTION:                                                         │
│  • sns.histplot()      - Histogram                                    │
│  • sns.kdeplot()       - Kernel density                               │
│  • sns.boxplot()       - Box plot                                     │
│  • sns.violinplot()    - Violin plot                                  │
│                                                                         │
│  CATEGORICAL:                                                          │
│  • sns.barplot()       - Bar with error bars                          │
│  • sns.countplot()     - Count of categories                          │
│  • sns.stripplot()     - Scatter for categorical                      │
│  • sns.swarmplot()     - Non-overlapping scatter                      │
│                                                                         │
│  MATRIX:                                                               │
│  • sns.heatmap()       - Heatmap                                      │
│  • sns.clustermap()    - Clustered heatmap                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.1 Seaborn Examples

```python
# SEABORN VISUALIZATION EXAMPLES

import seaborn as sns
import matplotlib.pyplot as plt

# Load tips dataset
tips = sns.load_dataset('tips')

# Set theme
sns.set_theme(style="whitegrid", palette="husl")

fig, axes = plt.subplots(2, 3, figsize=(15, 10))

# 1. SCATTER with hue
sns.scatterplot(data=tips, x='total_bill', y='tip', 
                hue='smoker', style='time', ax=axes[0, 0])
axes[0, 0].set_title('Scatter with Hue & Style')

# 2. BOX PLOT
sns.boxplot(data=tips, x='day', y='total_bill', hue='sex', ax=axes[0, 1])
axes[0, 1].set_title('Box Plot by Category')

# 3. VIOLIN PLOT
sns.violinplot(data=tips, x='day', y='total_bill', ax=axes[0, 2])
axes[0, 2].set_title('Violin Plot')

# 4. BAR PLOT (shows mean with CI)
sns.barplot(data=tips, x='day', y='total_bill', hue='sex', ax=axes[1, 0])
axes[1, 0].set_title('Bar Plot with CI')

# 5. COUNT PLOT
sns.countplot(data=tips, x='day', hue='time', ax=axes[1, 1])
axes[1, 1].set_title('Count Plot')

# 6. HISTOGRAM with KDE
sns.histplot(data=tips, x='total_bill', kde=True, ax=axes[1, 2])
axes[1, 2].set_title('Histogram with KDE')

plt.tight_layout()
plt.savefig('seaborn_examples.png', dpi=150)
plt.show()
```

---

## 6. Correlation Heatmap

```
CORRELATION HEATMAP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Heatmap untuk visualisasi korelasi antar variabel.                   │
│                                                                         │
│  import seaborn as sns                                                 │
│  import matplotlib.pyplot as plt                                       │
│  import pandas as pd                                                   │
│                                                                         │
│  # Load dataset                                                        │
│  tips = sns.load_dataset('tips')                                       │
│                                                                         │
│  # Calculate correlation matrix                                        │
│  corr = tips[['total_bill', 'tip', 'size']].corr()                     │
│                                                                         │
│  # Create heatmap                                                      │
│  plt.figure(figsize=(8, 6))                                            │
│  sns.heatmap(corr,                                                     │
│              annot=True,         # Show values                         │
│              cmap='coolwarm',    # Color palette                       │
│              center=0,           # Center at 0                         │
│              vmin=-1, vmax=1,    # Range                               │
│              square=True,        # Square cells                        │
│              linewidths=0.5)     # Cell borders                        │
│  plt.title('Correlation Heatmap')                                      │
│  plt.show()                                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  OUTPUT:                                                               │
│                                                                         │
│  ┌─────────────┬─────────────┬──────────┬─────────┐                    │
│  │             │ total_bill  │   tip    │  size   │                    │
│  ├─────────────┼─────────────┼──────────┼─────────┤                    │
│  │ total_bill  │    1.00     │   0.68   │  0.60   │  ← Strong          │
│  │ tip         │    0.68     │   1.00   │  0.49   │  ← Moderate        │
│  │ size        │    0.60     │   0.49   │  1.00   │                    │
│  └─────────────┴─────────────┴──────────┴─────────┘                    │
│                                                                         │
│  COLOR INTERPRETATION:                                                 │
│  • Red  = Positive correlation                                        │
│  • Blue = Negative correlation                                        │
│  • White/Light = No correlation                                       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Interactive Visualization with Plotly

```
PLOTLY - Interactive Charts

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Plotly = library untuk visualisasi INTERAKTIF.                       │
│  • Zoom, pan, hover                                                   │
│  • Export ke HTML                                                      │
│  • Works in Jupyter notebooks                                          │
│                                                                         │
│  pip install plotly                                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PLOTLY EXPRESS (Quick, simple):                                       │
│  ─────────────────────────────                                         │
│                                                                         │
│  import plotly.express as px                                           │
│                                                                         │
│  # Scatter plot                                                        │
│  fig = px.scatter(tips, x='total_bill', y='tip',                       │
│                   color='sex', size='size',                            │
│                   hover_name='day',                                    │
│                   title='Interactive Scatter')                         │
│  fig.show()                                                            │
│                                                                         │
│  # Line chart                                                          │
│  fig = px.line(data, x='date', y='value',                              │
│                color='category', markers=True)                         │
│                                                                         │
│  # Bar chart                                                           │
│  fig = px.bar(data, x='category', y='value',                           │
│               color='group', barmode='group')                          │
│                                                                         │
│  # Histogram                                                           │
│  fig = px.histogram(tips, x='total_bill', nbins=30)                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SAVE TO HTML:                                                         │
│  ─────────────                                                         │
│                                                                         │
│  fig.write_html('interactive_chart.html')                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PLOTLY GRAPH OBJECTS (More control):                                  │
│  ─────────────────────────────────────                                 │
│                                                                         │
│  import plotly.graph_objects as go                                     │
│                                                                         │
│  fig = go.Figure()                                                     │
│  fig.add_trace(go.Scatter(x=x, y=y, mode='lines+markers'))            │
│  fig.update_layout(title='Custom Chart')                               │
│  fig.show()                                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Color Theory for Data Viz

```
COLOR IN DATA VISUALIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TYPES OF COLOR SCALES:                                                │
│                                                                         │
│  1. SEQUENTIAL                                                         │
│     ───────────                                                        │
│     For ordered data (low → high)                                     │
│                                                                         │
│     ░░░▒▒▒▓▓▓███  Light → Dark                                        │
│                                                                         │
│     Examples: Blues, Greens, Reds                                     │
│     Use: Temperature, population, density                              │
│                                                                         │
│  2. DIVERGING                                                          │
│     ──────────                                                         │
│     For data with meaningful center (e.g., 0, mean)                   │
│                                                                         │
│     ███▓▓░░░▒▒███                                                     │
│     Blue ← 0 → Red                                                    │
│                                                                         │
│     Examples: RdBu, coolwarm                                          │
│     Use: Correlation, deviation from average                          │
│                                                                         │
│  3. CATEGORICAL                                                        │
│     ───────────                                                        │
│     For distinct categories (no order)                                │
│                                                                         │
│     ■ ■ ■ ■ ■ ■  Different colors per category                        │
│                                                                         │
│     Examples: Set1, Set2, husl                                        │
│     Use: Groups, labels                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COLOR ACCESSIBILITY:                                                  │
│                                                                         │
│  • ~8% of men are colorblind                                          │
│  • Avoid red-green only distinctions                                  │
│  • Use colorblind-friendly palettes                                   │
│  • Add patterns or labels as backup                                   │
│                                                                         │
│  # Colorblind-friendly palettes in Seaborn:                           │
│  sns.color_palette("colorblind")                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Complete Visualization Example

```python
# COMPLETE DATA VISUALIZATION PROJECT

import matplotlib.pyplot as plt
import seaborn as sns
import pandas as pd
import numpy as np

# Load dataset
tips = sns.load_dataset('tips')

# Set style
plt.style.use('seaborn-v0_8-whitegrid')
sns.set_palette("husl")

# Create figure with custom layout
fig = plt.figure(figsize=(16, 12))

# ═══════════════════════════════════════════════════════════════════
# 1. OVERALL DISTRIBUTION
# ═══════════════════════════════════════════════════════════════════
ax1 = fig.add_subplot(2, 3, 1)
sns.histplot(tips['total_bill'], kde=True, ax=ax1, color='steelblue')
ax1.axvline(tips['total_bill'].mean(), color='red', linestyle='--', 
            label=f'Mean: ${tips["total_bill"].mean():.2f}')
ax1.set_title('Distribution of Total Bill', fontsize=12, fontweight='bold')
ax1.set_xlabel('Total Bill ($)')
ax1.legend()

# ═══════════════════════════════════════════════════════════════════
# 2. COMPARISON BY DAY
# ═══════════════════════════════════════════════════════════════════
ax2 = fig.add_subplot(2, 3, 2)
day_order = ['Thur', 'Fri', 'Sat', 'Sun']
sns.boxplot(data=tips, x='day', y='total_bill', order=day_order, ax=ax2)
ax2.set_title('Total Bill by Day', fontsize=12, fontweight='bold')
ax2.set_xlabel('Day of Week')
ax2.set_ylabel('Total Bill ($)')

# ═══════════════════════════════════════════════════════════════════
# 3. RELATIONSHIP: Bill vs Tip
# ═══════════════════════════════════════════════════════════════════
ax3 = fig.add_subplot(2, 3, 3)
sns.regplot(data=tips, x='total_bill', y='tip', ax=ax3,
            scatter_kws={'alpha': 0.5})
corr = tips['total_bill'].corr(tips['tip'])
ax3.set_title(f'Bill vs Tip (r = {corr:.2f})', fontsize=12, fontweight='bold')
ax3.set_xlabel('Total Bill ($)')
ax3.set_ylabel('Tip ($)')

# ═══════════════════════════════════════════════════════════════════
# 4. COMPOSITION: Time of Day
# ═══════════════════════════════════════════════════════════════════
ax4 = fig.add_subplot(2, 3, 4)
time_counts = tips['time'].value_counts()
colors = ['#ff9999', '#66b3ff']
ax4.pie(time_counts, labels=time_counts.index, autopct='%1.1f%%',
        colors=colors, startangle=90, explode=[0.02, 0])
ax4.set_title('Lunch vs Dinner', fontsize=12, fontweight='bold')

# ═══════════════════════════════════════════════════════════════════
# 5. GROUPED COMPARISON
# ═══════════════════════════════════════════════════════════════════
ax5 = fig.add_subplot(2, 3, 5)
sns.barplot(data=tips, x='day', y='tip', hue='sex', 
            order=day_order, ax=ax5)
ax5.set_title('Average Tip by Day & Gender', fontsize=12, fontweight='bold')
ax5.set_xlabel('Day of Week')
ax5.set_ylabel('Average Tip ($)')
ax5.legend(title='Gender')

# ═══════════════════════════════════════════════════════════════════
# 6. HEATMAP
# ═══════════════════════════════════════════════════════════════════
ax6 = fig.add_subplot(2, 3, 6)
pivot = tips.pivot_table(values='tip', index='day', columns='time', 
                         aggfunc='mean')
pivot = pivot.reindex(day_order)
sns.heatmap(pivot, annot=True, fmt='.2f', cmap='YlGnBu', ax=ax6)
ax6.set_title('Average Tip: Day × Time', fontsize=12, fontweight='bold')

# ═══════════════════════════════════════════════════════════════════
# FINAL TOUCHES
# ═══════════════════════════════════════════════════════════════════
fig.suptitle('Restaurant Tips Data Analysis', fontsize=16, fontweight='bold', y=1.02)
plt.tight_layout()
plt.savefig('complete_visualization.png', dpi=150, bbox_inches='tight')
plt.show()
```

---

## 10. Latihan

### Latihan 1: Chart Selection

```
SOAL:

Pilih jenis chart yang tepat untuk setiap skenario:

1. Perbandingan penjualan 5 produk berbeda
2. Trend harga saham selama 1 tahun
3. Distribusi usia pengunjung website
4. Hubungan antara lama belajar dan nilai ujian
5. Komposisi market share 4 perusahaan
6. Rata-rata gaji per departemen, dipisahkan gender
```

### Latihan 2: Visualization Project

```
SOAL:

Menggunakan dataset 'titanic' dari Seaborn:

1. Buat histogram untuk distribusi 'age'
2. Buat bar chart untuk 'class' vs survival rate
3. Buat scatter plot 'age' vs 'fare', warnai berdasarkan 'survived'
4. Buat heatmap korelasi untuk variabel numerik
5. Tambahkan judul, label, dan legend yang informatif
6. Export sebagai file PNG
```

---

## 11. Rangkuman

```
RINGKASAN VISUALISASI DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. PRINCIPLES                                                         │
│     • Clarity, Accuracy, Efficiency                                   │
│     • Maximize data-ink ratio                                         │
│     • Avoid chartjunk                                                 │
│                                                                         │
│  2. CHART SELECTION                                                    │
│     • Comparison: Bar chart                                           │
│     • Trend: Line chart                                               │
│     • Distribution: Histogram, Box plot                               │
│     • Relationship: Scatter plot                                      │
│     • Composition: Pie chart (≤5), Stacked bar                       │
│                                                                         │
│  3. MATPLOTLIB                                                         │
│     • Foundation library, most flexible                               │
│     • plt.plot(), plt.bar(), plt.scatter(), plt.hist()               │
│     • Figure and Axes objects                                         │
│                                                                         │
│  4. SEABORN                                                            │
│     • Statistical visualization                                       │
│     • Works with DataFrames                                           │
│     • Better defaults                                                 │
│                                                                         │
│  5. PLOTLY                                                             │
│     • Interactive charts                                              │
│     • Zoom, hover, pan                                                │
│     • Export to HTML                                                  │
│                                                                         │
│  6. COLOR                                                              │
│     • Sequential, Diverging, Categorical                              │
│     • Consider colorblind accessibility                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Referensi

1. Tufte, E. (2001). *The Visual Display of Quantitative Information*. Graphics Press.
2. Matplotlib Documentation: https://matplotlib.org/
3. Seaborn Documentation: https://seaborn.pydata.org/
4. Plotly Documentation: https://plotly.com/python/

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Pengantar Machine Learning**
- Supervised vs Unsupervised Learning
- Classification vs Regression
- Model training and evaluation
- Scikit-learn introduction
