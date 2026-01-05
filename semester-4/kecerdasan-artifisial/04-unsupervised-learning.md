# Unsupervised Learning
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Kecerdasan Artifisial untuk Sains Data
**Code:** 01104
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** unsupervised learning, clustering, k-means, hierarchical, dbscan, pca, dimensionality reduction

---

## 1. Pendahuluan

```
UNSUPERVISED LEARNING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU UNSUPERVISED LEARNING?                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Learning from UNLABELED DATA to discover hidden patterns,    │   │
│  │   structures, or groupings in the data"                        │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │  SUPERVISED:        UNSUPERVISED:                         ││   │
│  │  │  ┌──────────────┐   ┌──────────────┐                      ││   │
│  │  │  │ X (features) │   │ X (features) │                      ││   │
│  │  │  │ Y (labels)   │   │ NO LABELS!   │                      ││   │
│  │  │  └──────────────┘   └──────────────┘                      ││   │
│  │  │        │                   │                               ││   │
│  │  │        ▼                   ▼                               ││   │
│  │  │  Predict labels     Find patterns                         ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MAIN TASKS:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CLUSTERING                                                  │   │
│  │     Group similar data points together                         │   │
│  │     Example: Customer segmentation                             │   │
│  │                                                                  │   │
│  │  2. DIMENSIONALITY REDUCTION                                   │   │
│  │     Reduce number of features while preserving information    │   │
│  │     Example: Compress 100 features → 2 for visualization      │   │
│  │                                                                  │   │
│  │  3. ANOMALY DETECTION                                          │   │
│  │     Identify unusual/outlier data points                       │   │
│  │     Example: Fraud detection, system monitoring               │   │
│  │                                                                  │   │
│  │  4. ASSOCIATION RULE LEARNING                                  │   │
│  │     Find relationships between variables                      │   │
│  │     Example: Market basket analysis                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep clustering dan algoritma-algoritmanya               │
│  • Menguasai K-Means, Hierarchical, dan DBSCAN                         │
│  • Memahami PCA dan t-SNE untuk dimensionality reduction              │
│  • Mampu mengimplementasikan unsupervised learning dengan Python      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Clustering Overview

```
CLUSTERING OVERVIEW

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS CLUSTERING?                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Grouping data points such that points in the SAME cluster   │   │
│  │   are more SIMILAR to each other than to those in other clusters"│  │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │   BEFORE (raw data)        AFTER (clustered)              ││   │
│  │  │                                                            ││   │
│  │  │   ○ ○     ○                ┌─────┐     ┌─────┐            ││   │
│  │  │    ○ ○    ○ ○              │○ ○  │     │○ ○ ○│            ││   │
│  │  │   ○    ○ ○ ○               │ ○ ○ │     │ ○ ○ │            ││   │
│  │  │     ○ ○     ○              └─────┘     └─────┘            ││   │
│  │  │   ○ ○ ○ ○ ○ ○                                              ││   │
│  │  │    ○ ○   ○ ○                    ┌─────┐                   ││   │
│  │  │                                 │○ ○ ○│                   ││   │
│  │  │                                 │ ○ ○ │                   ││   │
│  │  │                                 └─────┘                   ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APPLICATIONS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Customer segmentation (marketing)                           │   │
│  │  • Image segmentation (computer vision)                       │   │
│  │  • Document grouping (NLP)                                     │   │
│  │  • Genome analysis (bioinformatics)                           │   │
│  │  • Social network analysis                                     │   │
│  │  • Anomaly detection                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TYPES OF CLUSTERING:                                                   │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Type            │ Method           │ Example                 │    │
│  │──────────────────┼──────────────────┼─────────────────────────│    │
│  │  Partitioning    │ Divide into K    │ K-Means, K-Medoids     │    │
│  │  Hierarchical    │ Tree of clusters │ Agglomerative, Divisive│    │
│  │  Density-based   │ Dense regions    │ DBSCAN, OPTICS         │    │
│  │  Model-based     │ Probability dist │ Gaussian Mixture       │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. K-Means Clustering

```
K-MEANS CLUSTERING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITHM:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. Choose K (number of clusters)                              │   │
│  │  2. Initialize K centroids randomly                            │   │
│  │  3. REPEAT until convergence:                                  │   │
│  │     a) ASSIGN each point to nearest centroid                  │   │
│  │     b) UPDATE centroids to mean of assigned points            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALIZATION:                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Step 1: Initialize          Step 2: Assign                   │   │
│  │  ┌──────────────────┐        ┌──────────────────┐             │   │
│  │  │ ○ ○   ★          │        │ ○ ○   ★          │             │   │
│  │  │  ○ ○    ○ ○      │        │  ○ ○  │ ○ ○      │             │   │
│  │  │     ○      ○     │   →    │     ○ │    ○     │             │   │
│  │  │  ○ ○      ○      │        │  ○ ○──┼─────○    │             │   │
│  │  │    ○ ★    ○      │        │    ○  ★    ○     │             │   │
│  │  └──────────────────┘        └──────────────────┘             │   │
│  │    ★ = centroid              Lines to nearest centroid        │   │
│  │                                                                  │   │
│  │  Step 3: Update              Step 4: Converged                │   │
│  │  ┌──────────────────┐        ┌──────────────────┐             │   │
│  │  │ ○ ○ ★            │        │ ○ ○ ★            │             │   │
│  │  │  ○ ○    ○ ○      │        │  ○ ○  │ ○ ○ ★   │             │   │
│  │  │     ○      ○     │   →    │     ○ │    ○     │             │   │
│  │  │  ○ ○      ○ ★    │        │  ○ ○  │    ○     │             │   │
│  │  │    ○      ○      │        │    ○  │    ○     │             │   │
│  │  └──────────────────┘        └──────────────────┘             │   │
│  │  Centroids moved             Clusters formed                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OBJECTIVE FUNCTION (Inertia):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  WCSS = Σᵢ Σₓ∈Cᵢ ||x - μᵢ||²                                  │   │
│  │                                                                  │   │
│  │  Within-Cluster Sum of Squares                                 │   │
│  │  Goal: MINIMIZE WCSS                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON IMPLEMENTATION:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.cluster import KMeans                            │   │
│  │  from sklearn.preprocessing import StandardScaler             │   │
│  │                                                                  │   │
│  │  # Scale features (important for K-Means!)                    │   │
│  │  scaler = StandardScaler()                                     │   │
│  │  X_scaled = scaler.fit_transform(X)                           │   │
│  │                                                                  │   │
│  │  # Fit K-Means                                                  │   │
│  │  kmeans = KMeans(n_clusters=3, random_state=42, n_init=10)    │   │
│  │  kmeans.fit(X_scaled)                                          │   │
│  │                                                                  │   │
│  │  # Get results                                                  │   │
│  │  labels = kmeans.labels_           # Cluster assignments      │   │
│  │  centroids = kmeans.cluster_centers_  # Centroid locations    │   │
│  │  inertia = kmeans.inertia_         # WCSS                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Choosing Optimal K

```
CHOOSING OPTIMAL K

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. ELBOW METHOD:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Plot WCSS vs K, look for "elbow" point                       │   │
│  │                                                                  │   │
│  │  WCSS ▲                                                        │   │
│  │       │╲                                                       │   │
│  │       │ ╲                                                      │   │
│  │       │  ╲                                                     │   │
│  │       │   ╲_____ ← ELBOW (optimal K)                          │   │
│  │       │        ╲_____                                          │   │
│  │       │              ╲_____                                    │   │
│  │       └───────────────────────────────► K                      │   │
│  │         1   2   3   4   5   6   7                              │   │
│  │                   ↑                                            │   │
│  │              K = 3 optimal                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. SILHOUETTE SCORE:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Silhouette(i) = (b - a) / max(a, b)                          │   │
│  │                                                                  │   │
│  │  Where:                                                         │   │
│  │  • a = mean distance to points in SAME cluster                │   │
│  │  • b = mean distance to points in NEAREST other cluster      │   │
│  │                                                                  │   │
│  │  Range: [-1, 1]                                                 │   │
│  │  • +1: Perfect clustering                                     │   │
│  │  •  0: Overlapping clusters                                   │   │
│  │  • -1: Wrong clustering                                       │   │
│  │                                                                  │   │
│  │  Choose K with HIGHEST average silhouette score               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.metrics import silhouette_score                  │   │
│  │                                                                  │   │
│  │  # Elbow method                                                 │   │
│  │  wcss = []                                                      │   │
│  │  K_range = range(1, 11)                                        │   │
│  │  for k in K_range:                                             │   │
│  │      kmeans = KMeans(n_clusters=k, random_state=42)           │   │
│  │      kmeans.fit(X_scaled)                                      │   │
│  │      wcss.append(kmeans.inertia_)                              │   │
│  │                                                                  │   │
│  │  plt.plot(K_range, wcss, marker='o')                          │   │
│  │  plt.xlabel('K')                                               │   │
│  │  plt.ylabel('WCSS')                                            │   │
│  │  plt.title('Elbow Method')                                     │   │
│  │  plt.show()                                                     │   │
│  │                                                                  │   │
│  │  # Silhouette score                                            │   │
│  │  for k in range(2, 11):                                        │   │
│  │      kmeans = KMeans(n_clusters=k, random_state=42)           │   │
│  │      labels = kmeans.fit_predict(X_scaled)                    │   │
│  │      score = silhouette_score(X_scaled, labels)               │   │
│  │      print(f"K={k}: Silhouette = {score:.3f}")                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Hierarchical Clustering

```
HIERARCHICAL CLUSTERING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  TYPES:                                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  AGGLOMERATIVE (Bottom-up):                                    │   │
│  │  • Start with each point as its own cluster                   │   │
│  │  • Merge closest clusters iteratively                         │   │
│  │  • Continue until one cluster remains                         │   │
│  │                                                                  │   │
│  │  DIVISIVE (Top-down):                                          │   │
│  │  • Start with all points in one cluster                       │   │
│  │  • Split clusters iteratively                                 │   │
│  │  • Continue until each point is its own cluster               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  AGGLOMERATIVE PROCESS:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ○ ○ ○ ○ ○     →    ○─○ ○─○ ○    →    ○─○ ○─○─○              │   │
│  │  A B C D E          A─B C─D E         A─B C─D─E              │   │
│  │                                                                  │   │
│  │       →    ○─○───○─○─○    →    ○─○─○─○─○                      │   │
│  │            A─B───C─D─E         A─B─C─D─E                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DENDROGRAM:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Distance ▲     ┌───────────────────┐                          │   │
│  │           │     │                   │                          │   │
│  │      5.0  │  ───┘                   └───                       │   │
│  │           │   │                       │                         │   │
│  │      3.0  │   │    ┌──────────────┐  │                         │   │
│  │           │   │    │              │  │                         │   │
│  │      2.0  │   ├────┘              └──┤                         │   │
│  │           │   │    │          │     │                          │   │
│  │      1.0  │   │ ───┘          └──   │                          │   │
│  │           │   │  │      │       │   │                          │   │
│  │      0    └───┴──┴──────┴───────┴───┴───                       │   │
│  │              A  B       C       D   E                          │   │
│  │                                                                  │   │
│  │  Horizontal cut at desired level gives clusters               │   │
│  │  Cut at 3.0 → 2 clusters: {A,B,C} and {D,E}                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LINKAGE METHODS:                                                       │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Method     │ Distance Between Clusters                       │    │
│  │─────────────┼─────────────────────────────────────────────────│    │
│  │  Single     │ MIN distance between any two points             │    │
│  │  Complete   │ MAX distance between any two points             │    │
│  │  Average    │ AVERAGE distance between all pairs              │    │
│  │  Ward       │ Minimize variance increase (like K-Means)       │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  PYTHON:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.cluster import AgglomerativeClustering          │   │
│  │  from scipy.cluster.hierarchy import dendrogram, linkage      │   │
│  │                                                                  │   │
│  │  # Fit clustering                                              │   │
│  │  hc = AgglomerativeClustering(n_clusters=3, linkage='ward')   │   │
│  │  labels = hc.fit_predict(X_scaled)                            │   │
│  │                                                                  │   │
│  │  # Create dendrogram                                           │   │
│  │  Z = linkage(X_scaled, method='ward')                         │   │
│  │  plt.figure(figsize=(10, 5))                                   │   │
│  │  dendrogram(Z)                                                 │   │
│  │  plt.title('Dendrogram')                                       │   │
│  │  plt.xlabel('Sample')                                          │   │
│  │  plt.ylabel('Distance')                                        │   │
│  │  plt.show()                                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. DBSCAN

```
DBSCAN (Density-Based Spatial Clustering)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CONCEPT:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Find clusters of HIGH DENSITY separated by LOW DENSITY      │   │
│  │   regions, without specifying number of clusters"             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PARAMETERS:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ε (epsilon): Radius of neighborhood                           │   │
│  │  MinPts: Minimum points to form dense region                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  POINT TYPES:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. CORE POINT: Has ≥ MinPts within ε radius                  │   │
│  │                                                                  │   │
│  │     ┌─────────────┐                                             │   │
│  │     │  ○ ○ ○      │   MinPts = 3, ε = radius                  │   │
│  │     │   ●  ○     │   ● = Core point (4 neighbors)            │   │
│  │     │  ○         │                                             │   │
│  │     └─────────────┘                                             │   │
│  │                                                                  │   │
│  │  2. BORDER POINT: Within ε of core point, but < MinPts        │   │
│  │                                                                  │   │
│  │     ┌─────────────┐                                             │   │
│  │     │  ○          │   ◐ = Border point (only 2 neighbors      │   │
│  │     │   ● ◐      │       but near core point)                 │   │
│  │     │  ○ ○       │                                             │   │
│  │     └─────────────┘                                             │   │
│  │                                                                  │   │
│  │  3. NOISE POINT: Not core, not border                          │   │
│  │                                                                  │   │
│  │          ×        × = Noise (isolated point)                   │   │
│  │      ┌─────────────┐                                           │   │
│  │      │  ○ ○ ●      │                                           │   │
│  │      └─────────────┘                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ALGORITHM:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. For each point:                                            │   │
│  │     - Find all points within ε radius                         │   │
│  │     - If ≥ MinPts → Core point                                │   │
│  │                                                                  │   │
│  │  2. Group connected core points into clusters                 │   │
│  │                                                                  │   │
│  │  3. Assign border points to nearest core point's cluster     │   │
│  │                                                                  │   │
│  │  4. Label remaining points as noise (-1)                      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ADVANTAGES:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ No need to specify K                                        │   │
│  │  ✓ Can find arbitrarily shaped clusters                       │   │
│  │  ✓ Robust to outliers (identifies them as noise)              │   │
│  │                                                                  │   │
│  │  K-MEANS             DBSCAN                                    │   │
│  │  ┌─────────┐        ┌─────────┐                               │   │
│  │  │ ── ──   │        │ ╭──╮    │                               │   │
│  │  │ ── ──   │   vs   │ ╰──╯    │  ← Can find                   │   │
│  │  │         │        │  ╭───╮  │    non-spherical              │   │
│  │  │         │        │  ╰───╯  │    clusters!                  │   │
│  │  └─────────┘        └─────────┘                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.cluster import DBSCAN                            │   │
│  │                                                                  │   │
│  │  dbscan = DBSCAN(eps=0.5, min_samples=5)                      │   │
│  │  labels = dbscan.fit_predict(X_scaled)                        │   │
│  │                                                                  │   │
│  │  # Number of clusters (excluding noise)                       │   │
│  │  n_clusters = len(set(labels)) - (1 if -1 in labels else 0)  │   │
│  │                                                                  │   │
│  │  # Number of noise points                                     │   │
│  │  n_noise = list(labels).count(-1)                             │   │
│  │                                                                  │   │
│  │  print(f"Clusters: {n_clusters}, Noise: {n_noise}")           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Clustering Comparison

```
CLUSTERING COMPARISON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ALGORITHM COMPARISON:                                                  │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │ Aspect      │ K-Means    │ Hierarchical │ DBSCAN                │   │
│  │─────────────┼────────────┼──────────────┼───────────────────────│   │
│  │ Specify K   │ Yes        │ Optional     │ No                    │   │
│  │ Shape       │ Spherical  │ Any          │ Any                   │   │
│  │ Size        │ Similar    │ Any          │ Any                   │   │
│  │ Outliers    │ Affected   │ Affected     │ Robust (noise)        │   │
│  │ Complexity  │ O(n×K×t)   │ O(n²)        │ O(n log n)            │   │
│  │ Scalability │ Good       │ Poor         │ Good                  │   │
│  │ Deterministic│ No*       │ Yes          │ Yes                   │   │
│  └────────────────────────────────────────────────────────────────┘    │
│  * depends on initialization                                           │
│                                                                         │
│  VISUAL COMPARISON:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DATA:              K-MEANS:          DBSCAN:                  │   │
│  │  ┌──────────┐       ┌──────────┐      ┌──────────┐            │   │
│  │  │ ○○○      │       │ ▬▬▬      │      │ ○○○      │            │   │
│  │  │ ○○○○     │       │ ▬▬▬▬     │      │ ○○○○     │            │   │
│  │  │     ○    │       │     ▬    │      │     ×    │  ← noise   │   │
│  │  │  ×××     │       │  ▬▬▬     │      │  ×××     │            │   │
│  │  │   ×××    │       │   ▬▬▬    │      │   ×××    │            │   │
│  │  └──────────┘       └──────────┘      └──────────┘            │   │
│  │                                                                  │   │
│  │  K-Means: Forces K spherical clusters                         │   │
│  │  DBSCAN: Finds natural clusters, identifies noise             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  WHEN TO USE WHAT:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  K-MEANS:                                                       │   │
│  │  • Know approximate number of clusters                        │   │
│  │  • Clusters are roughly spherical and similar size            │   │
│  │  • Large datasets                                              │   │
│  │                                                                  │   │
│  │  HIERARCHICAL:                                                  │   │
│  │  • Want to explore different K values                         │   │
│  │  • Need dendrogram visualization                              │   │
│  │  • Small to medium datasets                                   │   │
│  │                                                                  │   │
│  │  DBSCAN:                                                        │   │
│  │  • Unknown number of clusters                                 │   │
│  │  • Clusters have irregular shapes                             │   │
│  │  • Data has outliers/noise                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Principal Component Analysis (PCA)

```
PRINCIPAL COMPONENT ANALYSIS (PCA)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS PCA?                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Linear transformation that finds PRINCIPAL COMPONENTS -      │   │
│  │   directions of MAXIMUM VARIANCE in data"                     │   │
│  │                                                                  │   │
│  │  Used for: Dimensionality reduction, Visualization,           │   │
│  │            Noise reduction, Feature extraction                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  INTUITION:                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Original 2D data:             PCA projection:                 │   │
│  │                                                                  │   │
│  │    X₂ ▲    ○  ○                PC1 (most variance)            │   │
│  │       │  ○  ○  ○               ─────────────────►              │   │
│  │       │ ○  ○  ○ ╲ PC1                                          │   │
│  │       │○  ○  ○   ╲             ○ ○ ○ ○ ○ ○ ○ ○               │   │
│  │       │ ○  ○ ╱    ╲                                            │   │
│  │       │○  ╱        ╲           Reduced to 1D while            │   │
│  │       │ ╱           PC2        preserving most info!          │   │
│  │       └──────────────────► X₁                                  │   │
│  │                                                                  │   │
│  │  PC1 = direction of highest variance                          │   │
│  │  PC2 = perpendicular to PC1, next highest variance            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ALGORITHM STEPS:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. STANDARDIZE data (mean=0, std=1)                          │   │
│  │  2. Compute COVARIANCE MATRIX                                  │   │
│  │  3. Find EIGENVECTORS and EIGENVALUES                         │   │
│  │  4. SORT by eigenvalue (descending)                           │   │
│  │  5. Select TOP K eigenvectors                                 │   │
│  │  6. TRANSFORM data to K dimensions                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  EXPLAINED VARIANCE:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Variance ▲                                                     │   │
│  │    40%    │ ███                                                │   │
│  │    30%    │ ███ ███                                            │   │
│  │    20%    │ ███ ███ ███                                        │   │
│  │    10%    │ ███ ███ ███ ███                                    │   │
│  │     0%    └─────────────────────────► Components               │   │
│  │            PC1  PC2  PC3  PC4                                  │   │
│  │                                                                  │   │
│  │  PC1 explains 40%, PC2 explains 30%, ...                      │   │
│  │  First 2 PCs explain 70% of total variance                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PYTHON:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.decomposition import PCA                        │   │
│  │  from sklearn.preprocessing import StandardScaler             │   │
│  │                                                                  │   │
│  │  # Standardize                                                  │   │
│  │  scaler = StandardScaler()                                     │   │
│  │  X_scaled = scaler.fit_transform(X)                           │   │
│  │                                                                  │   │
│  │  # PCA with 2 components                                      │   │
│  │  pca = PCA(n_components=2)                                    │   │
│  │  X_pca = pca.fit_transform(X_scaled)                         │   │
│  │                                                                  │   │
│  │  # Explained variance                                          │   │
│  │  print(f"Explained variance: {pca.explained_variance_ratio_}")│   │
│  │  print(f"Total: {sum(pca.explained_variance_ratio_):.2%}")   │   │
│  │                                                                  │   │
│  │  # Choose K to retain 95% variance                            │   │
│  │  pca_95 = PCA(n_components=0.95)                              │   │
│  │  X_pca_95 = pca_95.fit_transform(X_scaled)                   │   │
│  │  print(f"Components for 95%: {pca_95.n_components_}")        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. t-SNE and UMAP

```
t-SNE AND UMAP

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  t-SNE (t-Distributed Stochastic Neighbor Embedding):                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Non-linear dimensionality reduction for VISUALIZATION"       │   │
│  │                                                                  │   │
│  │  • Preserves LOCAL structure (nearby points stay nearby)      │   │
│  │  • Great for visualizing high-dimensional data                │   │
│  │  • NOT for dimension reduction as preprocessing               │   │
│  │                                                                  │   │
│  │  MNIST Digits with t-SNE:                                      │   │
│  │  ┌────────────────────────────────────────┐                    │   │
│  │  │                                        │                    │   │
│  │  │   0 0 0      1 1 1      2 2 2         │  Each digit       │   │
│  │  │   0 0 0       1 1       2 2 2         │  forms a          │   │
│  │  │   0 0 0      1 1 1      2 2 2         │  cluster!         │   │
│  │  │                                        │                    │   │
│  │  │      3 3 3         4 4 4              │                    │   │
│  │  │      3 3 3         4 4 4              │                    │   │
│  │  │                                        │                    │   │
│  │  └────────────────────────────────────────┘                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEY PARAMETER: Perplexity                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Balance between local and global structure                 │   │
│  │  • Typical values: 5-50                                        │   │
│  │  • Higher = more global structure                              │   │
│  │  • Lower = more local structure                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  UMAP (Uniform Manifold Approximation and Projection):                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Faster than t-SNE                                           │   │
│  │  • Better preserves global structure                          │   │
│  │  • Can be used for general dimensionality reduction           │   │
│  │  • More consistent across runs                                 │   │
│  │                                                                  │   │
│  │  Key parameter: n_neighbors (similar to perplexity)           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  COMPARISON:                                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspect        │ PCA        │ t-SNE      │ UMAP               │    │
│  │────────────────┼────────────┼────────────┼────────────────────│    │
│  │  Type          │ Linear     │ Non-linear │ Non-linear         │    │
│  │  Speed         │ Fast       │ Slow       │ Fast               │    │
│  │  Global struct │ Preserved  │ Lost       │ Preserved          │    │
│  │  Local struct  │ Some       │ Excellent  │ Excellent          │    │
│  │  Reproducible  │ Yes        │ No*        │ More consistent    │    │
│  │  Use case      │ General DR │ Visualization│ Both             │    │
│  └────────────────────────────────────────────────────────────────┘    │
│  * stochastic, varies between runs                                     │
│                                                                         │
│  PYTHON:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from sklearn.manifold import TSNE                             │   │
│  │  import umap                                                    │   │
│  │                                                                  │   │
│  │  # t-SNE                                                        │   │
│  │  tsne = TSNE(n_components=2, perplexity=30, random_state=42)  │   │
│  │  X_tsne = tsne.fit_transform(X)                               │   │
│  │                                                                  │   │
│  │  # UMAP                                                         │   │
│  │  reducer = umap.UMAP(n_components=2, n_neighbors=15)          │   │
│  │  X_umap = reducer.fit_transform(X)                            │   │
│  │                                                                  │   │
│  │  # Visualize                                                    │   │
│  │  plt.scatter(X_tsne[:, 0], X_tsne[:, 1], c=labels, cmap='tab10')│  │
│  │  plt.title('t-SNE Visualization')                              │   │
│  │  plt.show()                                                     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Anomaly Detection

```
ANOMALY DETECTION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  WHAT IS ANOMALY DETECTION?                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Identify data points that are SIGNIFICANTLY DIFFERENT        │   │
│  │   from the majority of the data"                               │   │
│  │                                                                  │   │
│  │  Also called: Outlier detection, Novelty detection             │   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │                                                            ││   │
│  │  │    ○ ○ ○ ○                                                 ││   │
│  │  │   ○ ○ ○ ○ ○                                                ││   │
│  │  │  ○ ○ ● ○ ○ ○       ★ ← ANOMALY                             ││   │
│  │  │   ○ ○ ○ ○ ○                                                ││   │
│  │  │    ○ ○ ○ ○                                                 ││   │
│  │  │                        ★ ← ANOMALY                         ││   │
│  │  │                                                            ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  APPLICATIONS:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  • Fraud detection (credit card, insurance)                   │   │
│  │  • Network intrusion detection                                 │   │
│  │  • Manufacturing defects                                       │   │
│  │  • Medical diagnosis                                           │   │
│  │  • System health monitoring                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  METHODS:                                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ISOLATION FOREST                                           │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Isolates anomalies by random partitioning           │ │   │
│  │     │ • Anomalies = isolated quickly (short path)           │ │   │
│  │     │ • Normal = isolated slowly (long path)                │ │   │
│  │     │                                                        │ │   │
│  │     │ from sklearn.ensemble import IsolationForest          │ │   │
│  │     │ iso = IsolationForest(contamination=0.1)              │ │   │
│  │     │ predictions = iso.fit_predict(X) # -1=anomaly, 1=normal│ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. LOCAL OUTLIER FACTOR (LOF)                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Compares local density of point to neighbors        │ │   │
│  │     │ • Low density relative to neighbors = anomaly         │ │   │
│  │     │                                                        │ │   │
│  │     │ from sklearn.neighbors import LocalOutlierFactor      │ │   │
│  │     │ lof = LocalOutlierFactor(n_neighbors=20)              │ │   │
│  │     │ predictions = lof.fit_predict(X)                      │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. ONE-CLASS SVM                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Learns boundary around normal data                  │ │   │
│  │     │ • Points outside boundary = anomaly                   │ │   │
│  │     │                                                        │ │   │
│  │     │ from sklearn.svm import OneClassSVM                   │ │   │
│  │     │ oc_svm = OneClassSVM(nu=0.1)                          │ │   │
│  │     │ predictions = oc_svm.fit_predict(X)                   │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. DBSCAN (noise points = anomalies)                         │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Points labeled as -1 (noise) can be treated as anomalies│ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 11. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  UNSUPERVISED LEARNING:                                                 │
│  • Learning from unlabeled data                                       │
│  • Discover hidden patterns/structure                                 │
│                                                                         │
│  CLUSTERING:                                                            │
│  • K-Means: Partitioning, specify K, spherical clusters              │
│  • Hierarchical: Dendrogram, no K needed, linkage methods            │
│  • DBSCAN: Density-based, finds arbitrary shapes, handles noise      │
│                                                                         │
│  CHOOSING K:                                                            │
│  • Elbow method: Plot WCSS vs K, find elbow point                    │
│  • Silhouette score: Measure cluster quality [-1, 1]                 │
│                                                                         │
│  DIMENSIONALITY REDUCTION:                                              │
│  • PCA: Linear, find principal components, explained variance        │
│  • t-SNE: Non-linear, visualization, perplexity parameter            │
│  • UMAP: Faster than t-SNE, better global structure                  │
│                                                                         │
│  ANOMALY DETECTION:                                                     │
│  • Isolation Forest: Random partitioning                             │
│  • LOF: Local density comparison                                      │
│  • One-Class SVM: Learn normal boundary                              │
│                                                                         │
│  KEY INSIGHT:                                                           │
│  • Always scale features before clustering/DR                        │
│  • No single "best" algorithm - depends on data                      │
│  • Validate clusters with domain knowledge                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Latihan

```
LATIHAN

1. Jelaskan perbedaan Supervised dan Unsupervised Learning!

2. Bagaimana algoritma K-Means bekerja?

3. Sebutkan 2 cara untuk menentukan jumlah cluster optimal!

4. Apa perbedaan antara K-Means, Hierarchical, dan DBSCAN?

5. Jelaskan cara kerja PCA!

6. Kapan menggunakan t-SNE vs PCA?

7. Sebutkan 3 metode Anomaly Detection dan cara kerjanya!

8. Mengapa feature scaling penting untuk clustering?
```

---

## 13. Referensi

1. Géron, A. - Hands-On Machine Learning with Scikit-Learn
2. James, G. - An Introduction to Statistical Learning
3. Murphy, K. - Machine Learning: A Probabilistic Perspective

---

## 14. Topik Selanjutnya

**Neural Networks**
- Perceptron and Multilayer Perceptron
- Activation Functions
- Backpropagation
- Training Neural Networks
