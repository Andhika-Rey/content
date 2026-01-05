# Data Visualization Basics
**Persona:** Dr. Budi Hartono, S.Kom., M.Kom., Ph.D.
**Mata Kuliah:** Pemrograman Dasar Sains Data
**Kode:** 01056
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Beginner to Intermediate
**Keywords:** Matplotlib, Seaborn, plotting, chart, visualization, histogram, scatter, bar chart

---

## 1. Data Visualization Overview

```
DATA VISUALIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "A picture is worth a thousand words."                               │
│                                                                         │
│  Visualisasi data membantu kita MEMAHAMI dan MENGKOMUNIKASIKAN data. │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PYTHON VISUALIZATION LIBRARIES:                                       │
│                                                                         │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐             │
│  │  MATPLOTLIB   │  │   SEABORN     │  │   PLOTLY      │             │
│  │               │  │               │  │               │             │
│  │  Low-level,   │  │  Statistical  │  │  Interactive  │             │
│  │  flexible,    │  │  visualization│  │  web-based    │             │
│  │  foundation   │  │  beautiful    │  │  dashboards   │             │
│  └───────────────┘  └───────────────┘  └───────────────┘             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CHOOSE THE RIGHT CHART:                                               │
│                                                                         │
│  ┌────────────────────┬─────────────────────────────────────────────┐ │
│  │ Purpose            │ Chart Type                                  │ │
│  ├────────────────────┼─────────────────────────────────────────────┤ │
│  │ Comparison         │ Bar Chart, Grouped Bar                      │ │
│  │ Distribution       │ Histogram, Box Plot, KDE                    │ │
│  │ Relationship       │ Scatter Plot, Line Plot                     │ │
│  │ Composition        │ Pie Chart, Stacked Bar                      │ │
│  │ Trend over Time    │ Line Chart, Area Chart                      │ │
│  │ Correlation        │ Heatmap, Pair Plot                          │ │
│  └────────────────────┴─────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Matplotlib Basics

```python
# MATPLOTLIB BASICS

import matplotlib.pyplot as plt
import numpy as np

# ═══════════════════════════════════════════════════════════════════
# BASIC LINE PLOT
# ═══════════════════════════════════════════════════════════════════
x = [1, 2, 3, 4, 5]
y = [2, 4, 6, 8, 10]

plt.plot(x, y)
plt.show()

# With labels
plt.plot(x, y)
plt.xlabel('X Axis')
plt.ylabel('Y Axis')
plt.title('Simple Line Plot')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# FIGURE AND AXES
# ═══════════════════════════════════════════════════════════════════
# Method 1: Simple (state-based)
plt.figure(figsize=(10, 6))
plt.plot(x, y)
plt.title('Title')
plt.show()

# Method 2: Object-oriented (recommended)
fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(x, y)
ax.set_xlabel('X Axis')
ax.set_ylabel('Y Axis')
ax.set_title('Object-Oriented Style')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# LINE STYLES AND COLORS
# ═══════════════════════════════════════════════════════════════════
x = np.linspace(0, 10, 100)

plt.figure(figsize=(10, 6))

plt.plot(x, np.sin(x), 'b-', label='sin(x)')       # Blue solid
plt.plot(x, np.cos(x), 'r--', label='cos(x)')      # Red dashed
plt.plot(x, np.tan(x), 'g:', label='tan(x)')       # Green dotted

# Line styles: '-' solid, '--' dashed, ':' dotted, '-.' dash-dot
# Colors: 'b' blue, 'r' red, 'g' green, 'y' yellow, 'k' black

# With more control
plt.plot(x, np.sin(2*x), 
    color='purple', 
    linestyle='--', 
    linewidth=2, 
    marker='o',
    markersize=4,
    label='sin(2x)')

plt.legend()
plt.grid(True)
plt.show()

# ═══════════════════════════════════════════════════════════════════
# MULTIPLE PLOTS (Subplots)
# ═══════════════════════════════════════════════════════════════════
fig, axes = plt.subplots(2, 2, figsize=(12, 8))

# axes[row, col]
axes[0, 0].plot(x, np.sin(x))
axes[0, 0].set_title('Sin(x)')

axes[0, 1].plot(x, np.cos(x))
axes[0, 1].set_title('Cos(x)')

axes[1, 0].plot(x, np.exp(x))
axes[1, 0].set_title('Exp(x)')

axes[1, 1].plot(x, np.log(x+1))
axes[1, 1].set_title('Log(x)')

plt.tight_layout()     # Adjust spacing
plt.show()

# ═══════════════════════════════════════════════════════════════════
# SAVING FIGURES
# ═══════════════════════════════════════════════════════════════════
fig, ax = plt.subplots()
ax.plot(x, y)

fig.savefig('plot.png', dpi=300, bbox_inches='tight')
fig.savefig('plot.pdf')
fig.savefig('plot.svg')
```

---

## 3. Common Plot Types

```python
# COMMON PLOT TYPES

import matplotlib.pyplot as plt
import numpy as np

# ═══════════════════════════════════════════════════════════════════
# BAR CHART
# ═══════════════════════════════════════════════════════════════════
categories = ['A', 'B', 'C', 'D', 'E']
values = [25, 40, 35, 55, 30]

plt.figure(figsize=(8, 5))
plt.bar(categories, values, color='steelblue', edgecolor='black')
plt.xlabel('Category')
plt.ylabel('Value')
plt.title('Bar Chart')
plt.show()

# Horizontal bar
plt.barh(categories, values, color='coral')
plt.show()

# Grouped bar
x = np.arange(len(categories))
width = 0.35
values2 = [30, 25, 40, 35, 45]

fig, ax = plt.subplots()
ax.bar(x - width/2, values, width, label='Group 1')
ax.bar(x + width/2, values2, width, label='Group 2')
ax.set_xticks(x)
ax.set_xticklabels(categories)
ax.legend()
plt.show()

# ═══════════════════════════════════════════════════════════════════
# HISTOGRAM
# ═══════════════════════════════════════════════════════════════════
data = np.random.randn(1000)

plt.figure(figsize=(8, 5))
plt.hist(data, bins=30, color='skyblue', edgecolor='black', alpha=0.7)
plt.xlabel('Value')
plt.ylabel('Frequency')
plt.title('Histogram')
plt.show()

# With density
plt.hist(data, bins=30, density=True, alpha=0.7)
plt.show()

# ═══════════════════════════════════════════════════════════════════
# SCATTER PLOT
# ═══════════════════════════════════════════════════════════════════
x = np.random.rand(50)
y = x + np.random.rand(50) * 0.5
sizes = np.random.rand(50) * 500
colors = np.random.rand(50)

plt.figure(figsize=(8, 5))
plt.scatter(x, y, s=sizes, c=colors, alpha=0.6, cmap='viridis')
plt.colorbar(label='Color Value')
plt.xlabel('X')
plt.ylabel('Y')
plt.title('Scatter Plot')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# PIE CHART
# ═══════════════════════════════════════════════════════════════════
sizes = [35, 25, 25, 15]
labels = ['Product A', 'Product B', 'Product C', 'Product D']
colors = ['#ff9999','#66b3ff','#99ff99','#ffcc99']
explode = (0.1, 0, 0, 0)  # Explode first slice

plt.figure(figsize=(8, 8))
plt.pie(sizes, explode=explode, labels=labels, colors=colors,
        autopct='%1.1f%%', shadow=True, startangle=90)
plt.title('Pie Chart')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# BOX PLOT
# ═══════════════════════════════════════════════════════════════════
data = [np.random.randn(100) for _ in range(4)]

plt.figure(figsize=(8, 5))
plt.boxplot(data, labels=['A', 'B', 'C', 'D'])
plt.ylabel('Value')
plt.title('Box Plot')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# AREA PLOT
# ═══════════════════════════════════════════════════════════════════
x = np.arange(1, 11)
y1 = np.random.randint(1, 10, 10)
y2 = np.random.randint(1, 10, 10)

plt.figure(figsize=(8, 5))
plt.fill_between(x, y1, alpha=0.5, label='Series 1')
plt.fill_between(x, y2, alpha=0.5, label='Series 2')
plt.legend()
plt.title('Area Plot')
plt.show()
```

---

## 4. Seaborn Introduction

```python
# SEABORN - Statistical Data Visualization

import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

# Set style
sns.set_style("whitegrid")    # white, dark, whitegrid, darkgrid, ticks
sns.set_palette("husl")       # deep, muted, pastel, bright, dark, colorblind

# Load sample dataset
tips = sns.load_dataset('tips')
iris = sns.load_dataset('iris')

# ═══════════════════════════════════════════════════════════════════
# DISTRIBUTION PLOTS
# ═══════════════════════════════════════════════════════════════════
# Histogram with KDE
plt.figure(figsize=(8, 5))
sns.histplot(tips['total_bill'], kde=True, bins=20)
plt.title('Distribution of Total Bill')
plt.show()

# KDE plot only
plt.figure(figsize=(8, 5))
sns.kdeplot(tips['total_bill'], shade=True)
plt.show()

# Distribution by category
plt.figure(figsize=(8, 5))
sns.histplot(data=tips, x='total_bill', hue='sex', kde=True)
plt.show()

# ═══════════════════════════════════════════════════════════════════
# CATEGORICAL PLOTS
# ═══════════════════════════════════════════════════════════════════
# Count plot (bar chart of counts)
plt.figure(figsize=(8, 5))
sns.countplot(data=tips, x='day', hue='sex')
plt.title('Count by Day and Sex')
plt.show()

# Bar plot (with error bars)
plt.figure(figsize=(8, 5))
sns.barplot(data=tips, x='day', y='total_bill', hue='sex')
plt.title('Average Bill by Day and Sex')
plt.show()

# Box plot
plt.figure(figsize=(8, 5))
sns.boxplot(data=tips, x='day', y='total_bill', hue='sex')
plt.title('Bill Distribution by Day')
plt.show()

# Violin plot
plt.figure(figsize=(8, 5))
sns.violinplot(data=tips, x='day', y='total_bill', hue='sex', split=True)
plt.title('Violin Plot')
plt.show()

# Strip plot (scatter for categorical)
plt.figure(figsize=(8, 5))
sns.stripplot(data=tips, x='day', y='total_bill', jitter=True, alpha=0.6)
plt.show()

# Swarm plot (non-overlapping)
plt.figure(figsize=(8, 5))
sns.swarmplot(data=tips, x='day', y='total_bill', hue='sex')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# RELATIONAL PLOTS
# ═══════════════════════════════════════════════════════════════════
# Scatter plot
plt.figure(figsize=(8, 5))
sns.scatterplot(data=tips, x='total_bill', y='tip', hue='sex', size='size')
plt.title('Tip vs Total Bill')
plt.show()

# Line plot
fmri = sns.load_dataset('fmri')
plt.figure(figsize=(8, 5))
sns.lineplot(data=fmri, x='timepoint', y='signal', hue='event')
plt.show()

# Regression plot
plt.figure(figsize=(8, 5))
sns.regplot(data=tips, x='total_bill', y='tip')
plt.title('Tip vs Total Bill with Regression')
plt.show()

# lmplot (with faceting)
sns.lmplot(data=tips, x='total_bill', y='tip', hue='sex', col='time')
plt.show()
```

---

## 5. Correlation and Heatmaps

```python
# CORRELATION AND HEATMAPS

import seaborn as sns
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

# ═══════════════════════════════════════════════════════════════════
# CORRELATION HEATMAP
# ═══════════════════════════════════════════════════════════════════
# Create sample data
df = pd.DataFrame({
    'A': np.random.randn(100),
    'B': np.random.randn(100),
    'C': np.random.randn(100),
    'D': np.random.randn(100)
})
df['E'] = df['A'] + df['B'] * 0.5  # Correlated with A and B

# Calculate correlation
corr = df.corr()

# Basic heatmap
plt.figure(figsize=(8, 6))
sns.heatmap(corr, annot=True, cmap='coolwarm', center=0)
plt.title('Correlation Matrix')
plt.show()

# Enhanced heatmap
plt.figure(figsize=(8, 6))
sns.heatmap(corr, 
    annot=True, 
    fmt='.2f',              # Format annotations
    cmap='RdBu_r',          # Red-Blue colormap
    center=0,               # Center color at 0
    square=True,            # Square cells
    linewidths=0.5,         # Line between cells
    vmin=-1, vmax=1         # Value range
)
plt.title('Correlation Heatmap')
plt.show()

# Mask upper triangle
mask = np.triu(np.ones_like(corr, dtype=bool))
plt.figure(figsize=(8, 6))
sns.heatmap(corr, mask=mask, annot=True, cmap='coolwarm')
plt.title('Lower Triangle Correlation')
plt.show()

# ═══════════════════════════════════════════════════════════════════
# PAIR PLOT
# ═══════════════════════════════════════════════════════════════════
iris = sns.load_dataset('iris')

# Basic pair plot
sns.pairplot(iris)
plt.show()

# With hue (color by category)
sns.pairplot(iris, hue='species')
plt.show()

# Customized
sns.pairplot(iris, 
    hue='species',
    diag_kind='kde',        # kde on diagonal
    corner=True,            # Only lower triangle
    plot_kws={'alpha': 0.6}
)
plt.show()

# ═══════════════════════════════════════════════════════════════════
# CLUSTER MAP
# ═══════════════════════════════════════════════════════════════════
# Hierarchical clustering heatmap
sns.clustermap(corr, 
    annot=True, 
    cmap='coolwarm',
    figsize=(8, 8)
)
plt.show()
```

---

## 6. Pandas Built-in Plotting

```python
# PANDAS PLOTTING

import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

# Create sample data
df = pd.DataFrame({
    'A': np.random.randn(100).cumsum(),
    'B': np.random.randn(100).cumsum(),
    'C': np.random.randn(100).cumsum()
}, index=pd.date_range('2024-01-01', periods=100))

# ═══════════════════════════════════════════════════════════════════
# LINE PLOT
# ═══════════════════════════════════════════════════════════════════
df.plot(figsize=(10, 5), title='Line Plot')
plt.show()

# Single column
df['A'].plot(figsize=(10, 5))
plt.show()

# ═══════════════════════════════════════════════════════════════════
# BAR PLOT
# ═══════════════════════════════════════════════════════════════════
df_bar = pd.DataFrame({
    'Category': ['A', 'B', 'C', 'D'],
    'Value': [25, 40, 35, 55]
}).set_index('Category')

df_bar.plot(kind='bar', figsize=(8, 5))
plt.show()

# Horizontal bar
df_bar.plot(kind='barh', figsize=(8, 5))
plt.show()

# ═══════════════════════════════════════════════════════════════════
# HISTOGRAM
# ═══════════════════════════════════════════════════════════════════
df['A'].plot(kind='hist', bins=20, figsize=(8, 5))
plt.show()

# Multiple columns
df.plot(kind='hist', bins=20, alpha=0.5, figsize=(8, 5))
plt.show()

# ═══════════════════════════════════════════════════════════════════
# SCATTER PLOT
# ═══════════════════════════════════════════════════════════════════
df.plot(kind='scatter', x='A', y='B', figsize=(8, 5))
plt.show()

# With size and color
df['size'] = np.abs(df['C']) * 10
df.plot(kind='scatter', x='A', y='B', s='size', c='C', 
        cmap='viridis', figsize=(8, 5))
plt.show()

# ═══════════════════════════════════════════════════════════════════
# BOX PLOT
# ═══════════════════════════════════════════════════════════════════
df[['A', 'B', 'C']].plot(kind='box', figsize=(8, 5))
plt.show()

# ═══════════════════════════════════════════════════════════════════
# AREA PLOT
# ═══════════════════════════════════════════════════════════════════
df_area = df.abs()  # Use absolute values
df_area.plot(kind='area', stacked=True, alpha=0.5, figsize=(10, 5))
plt.show()

# ═══════════════════════════════════════════════════════════════════
# PIE CHART
# ═══════════════════════════════════════════════════════════════════
df_pie = pd.Series([35, 25, 25, 15], 
                   index=['A', 'B', 'C', 'D'], 
                   name='Products')
df_pie.plot(kind='pie', autopct='%1.1f%%', figsize=(8, 8))
plt.show()
```

---

## 7. Plot Customization

```python
# PLOT CUSTOMIZATION

import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 10, 100)
y = np.sin(x)

# ═══════════════════════════════════════════════════════════════════
# FIGURE SIZE AND DPI
# ═══════════════════════════════════════════════════════════════════
fig, ax = plt.subplots(figsize=(12, 6), dpi=100)
ax.plot(x, y)
plt.show()

# ═══════════════════════════════════════════════════════════════════
# TITLES AND LABELS
# ═══════════════════════════════════════════════════════════════════
fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(x, y)

ax.set_title('Sin Wave', fontsize=16, fontweight='bold')
ax.set_xlabel('X Axis', fontsize=12)
ax.set_ylabel('Y Axis', fontsize=12)

# Suptitle (figure title)
fig.suptitle('Main Title', fontsize=18)
plt.show()

# ═══════════════════════════════════════════════════════════════════
# AXIS CUSTOMIZATION
# ═══════════════════════════════════════════════════════════════════
fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(x, y)

# Set axis limits
ax.set_xlim(0, 10)
ax.set_ylim(-1.5, 1.5)

# Set ticks
ax.set_xticks([0, 2, 4, 6, 8, 10])
ax.set_yticks([-1, -0.5, 0, 0.5, 1])

# Custom tick labels
ax.set_xticklabels(['0', '2π', '4π', '6π', '8π', '10π'])

# Tick parameters
ax.tick_params(axis='both', which='major', labelsize=10)

plt.show()

# ═══════════════════════════════════════════════════════════════════
# LEGEND
# ═══════════════════════════════════════════════════════════════════
fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(x, np.sin(x), label='sin(x)')
ax.plot(x, np.cos(x), label='cos(x)')

ax.legend(
    loc='upper right',      # Location
    fontsize=12,
    frameon=True,           # Frame border
    shadow=True,
    fancybox=True,          # Rounded corners
    ncol=2                  # Number of columns
)
plt.show()

# ═══════════════════════════════════════════════════════════════════
# GRID AND SPINES
# ═══════════════════════════════════════════════════════════════════
fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(x, y)

# Grid
ax.grid(True, linestyle='--', alpha=0.7)

# Remove spines
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)

plt.show()

# ═══════════════════════════════════════════════════════════════════
# ANNOTATIONS
# ═══════════════════════════════════════════════════════════════════
fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(x, y)

# Add text
ax.annotate('Maximum', 
    xy=(np.pi/2, 1),            # Point to annotate
    xytext=(np.pi/2 + 1, 1.2),  # Text position
    fontsize=12,
    arrowprops=dict(arrowstyle='->', color='red')
)

# Add horizontal/vertical lines
ax.axhline(y=0, color='gray', linestyle='--', alpha=0.5)
ax.axvline(x=np.pi, color='gray', linestyle='--', alpha=0.5)

plt.show()

# ═══════════════════════════════════════════════════════════════════
# COLOR PALETTES
# ═══════════════════════════════════════════════════════════════════
# Matplotlib colormaps
cmap = plt.cm.viridis        # viridis, plasma, inferno, magma
cmap = plt.cm.coolwarm       # diverging
cmap = plt.cm.Set1           # qualitative

# Use custom colors
colors = ['#1f77b4', '#ff7f0e', '#2ca02c', '#d62728', '#9467bd']
for i, color in enumerate(colors):
    plt.plot(x, np.sin(x + i), color=color, label=f'Line {i+1}')
plt.legend()
plt.show()
```

---

## 8. Exporting and Styling

```python
# EXPORTING AND STYLING

import matplotlib.pyplot as plt
import seaborn as sns
import numpy as np

# ═══════════════════════════════════════════════════════════════════
# MATPLOTLIB STYLES
# ═══════════════════════════════════════════════════════════════════
# Available styles
print(plt.style.available)

# Use style
plt.style.use('seaborn')
plt.style.use('ggplot')
plt.style.use('fivethirtyeight')
plt.style.use('dark_background')

# Reset to default
plt.style.use('default')

# Temporary style context
with plt.style.context('seaborn'):
    x = np.linspace(0, 10, 100)
    plt.plot(x, np.sin(x))
    plt.show()

# ═══════════════════════════════════════════════════════════════════
# SEABORN STYLES AND PALETTES
# ═══════════════════════════════════════════════════════════════════
# Set style
sns.set_style("whitegrid")    # white, dark, whitegrid, darkgrid, ticks

# Set context (scaling)
sns.set_context("paper")      # paper, notebook, talk, poster

# Set palette
sns.set_palette("husl")       # deep, muted, pastel, bright, dark, colorblind

# Custom palette
custom_palette = sns.color_palette("Blues", 5)
sns.set_palette(custom_palette)

# ═══════════════════════════════════════════════════════════════════
# SAVING FIGURES
# ═══════════════════════════════════════════════════════════════════
fig, ax = plt.subplots(figsize=(10, 6))
ax.plot(np.linspace(0, 10, 100), np.sin(np.linspace(0, 10, 100)))
ax.set_title('Sin Wave')

# PNG (for web, high quality)
fig.savefig('plot.png', dpi=300, bbox_inches='tight', 
            facecolor='white', transparent=False)

# PDF (for publications)
fig.savefig('plot.pdf', bbox_inches='tight')

# SVG (scalable)
fig.savefig('plot.svg', bbox_inches='tight')

# JPEG (smaller file size)
fig.savefig('plot.jpg', dpi=150, quality=85)

plt.close(fig)  # Close to free memory

# ═══════════════════════════════════════════════════════════════════
# PUBLICATION-READY SETTINGS
# ═══════════════════════════════════════════════════════════════════
# Set font sizes
plt.rcParams.update({
    'font.size': 12,
    'axes.titlesize': 14,
    'axes.labelsize': 12,
    'xtick.labelsize': 10,
    'ytick.labelsize': 10,
    'legend.fontsize': 10,
    'figure.titlesize': 16
})

# Set figure defaults
plt.rcParams.update({
    'figure.figsize': (8, 6),
    'figure.dpi': 100,
    'savefig.dpi': 300,
    'savefig.bbox': 'tight'
})
```

---

## 9. Latihan

### Latihan 1: Matplotlib

```
SOAL:

1. Buat line plot untuk data time series:
   - Generate 100 data points sin dan cos
   - Plot keduanya dengan warna dan style berbeda
   - Tambahkan legend, labels, title, grid

2. Buat subplot 2x2:
   - Bar chart
   - Histogram
   - Scatter plot
   - Box plot
   - Gunakan data yang berbeda untuk masing-masing
```

### Latihan 2: Seaborn

```
SOAL:

1. Load dataset 'tips' dari seaborn:
   - Buat histogram total_bill dengan KDE
   - Buat box plot total_bill per day
   - Buat scatter plot tip vs total_bill dengan hue=sex

2. Buat correlation heatmap:
   - Generate DataFrame dengan 5 kolom numerik
   - Hitung correlation matrix
   - Visualisasi dengan heatmap yang informatif
```

---

## 10. Rangkuman

```
RINGKASAN DATA VISUALIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. MATPLOTLIB                                                         │
│     • plt.plot(), plt.bar(), plt.hist(), plt.scatter()               │
│     • fig, ax = plt.subplots()                                        │
│     • ax.set_xlabel(), ax.set_title(), ax.legend()                   │
│                                                                         │
│  2. COMMON CHARTS                                                      │
│     • Line plot: trend, time series                                  │
│     • Bar chart: comparison                                          │
│     • Histogram: distribution                                        │
│     • Scatter: relationship                                          │
│     • Box plot: distribution summary                                 │
│     • Pie chart: composition                                         │
│                                                                         │
│  3. SEABORN                                                            │
│     • sns.histplot(), sns.boxplot(), sns.scatterplot()              │
│     • sns.countplot(), sns.barplot(), sns.violinplot()              │
│     • sns.heatmap(), sns.pairplot()                                  │
│                                                                         │
│  4. PANDAS PLOTTING                                                    │
│     • df.plot(kind='line/bar/hist/scatter/box')                     │
│     • Quick and convenient                                           │
│                                                                         │
│  5. CUSTOMIZATION                                                      │
│     • figsize, dpi, colors, labels, legends                         │
│     • Grid, spines, annotations                                      │
│                                                                         │
│  6. SAVING                                                             │
│     • savefig('plot.png', dpi=300, bbox_inches='tight')             │
│     • Formats: PNG, PDF, SVG, JPEG                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Referensi

1. Matplotlib Documentation: https://matplotlib.org/stable/contents.html
2. Seaborn Documentation: https://seaborn.pydata.org/

---

## 12. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Mini Project: Data Analysis**
- End-to-end data analysis project
- Combining all skills learned
- Creating insights and visualizations
