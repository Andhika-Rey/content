# Computational Geometry
**Persona:** Dr. Rudi Hartono, S.Kom., M.Cs.
**Mata Kuliah:** Analisis dan Strategi Algoritma
**SKS:**2
**Semester:** 3
**Tanggal:** 2025-12-13
**Level:** Intermediate to Advanced
**Keywords:** computational geometry, convex hull, line intersection, polygon, closest pair, sweep line, cross product, dot product

---

## 1. Dasar-Dasar Geometri Komputasi

### 1.1 Representasi Titik dan Vektor

```python
# REPRESENTASI DASAR

import math

class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __repr__(self):
        return f"({self.x}, {self.y})"
    
    def __eq__(self, other):
        return self.x == other.x and self.y == other.y
    
    def __sub__(self, other):
        """Vektor dari other ke self"""
        return Vector(self.x - other.x, self.y - other.y)
    
    def __add__(self, vec):
        """Point + Vector = Point"""
        return Point(self.x + vec.x, self.y + vec.y)


class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __repr__(self):
        return f"<{self.x}, {self.y}>"
    
    def magnitude(self):
        """Panjang vektor"""
        return math.sqrt(self.x ** 2 + self.y ** 2)
    
    def normalize(self):
        """Unit vector"""
        mag = self.magnitude()
        return Vector(self.x / mag, self.y / mag)
    
    def __mul__(self, scalar):
        """Scalar multiplication"""
        return Vector(self.x * scalar, self.y * scalar)
    
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)


# Contoh
p1 = Point(1, 2)
p2 = Point(4, 6)
v = p2 - p1  # Vector dari p1 ke p2
print(f"Vektor {p1} → {p2}: {v}")
print(f"Magnitude: {v.magnitude()}")
```

### 1.2 Operasi Vektor Penting

```
OPERASI VEKTOR FUNDAMENTAL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DOT PRODUCT (Perkalian Titik)                                      │
│  ─────────────────────────────────                                     │
│  A · B = Ax*Bx + Ay*By = |A||B|cos(θ)                                 │
│                                                                         │
│      B                                                                  │
│     /                                                                   │
│    / θ                                                                 │
│   /──────A                                                              │
│                                                                         │
│  Kegunaan:                                                              │
│  • Menghitung sudut antara dua vektor                                  │
│  • Menentukan apakah vektor tegak lurus (dot = 0)                      │
│  • Proyeksi vektor                                                     │
│                                                                         │
│  Jika A · B > 0: sudut < 90°                                          │
│  Jika A · B = 0: sudut = 90° (tegak lurus)                            │
│  Jika A · B < 0: sudut > 90°                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. CROSS PRODUCT (Perkalian Silang) - 2D                              │
│  ─────────────────────────────────────────                             │
│  A × B = Ax*By - Ay*Bx = |A||B|sin(θ)                                 │
│                                                                         │
│  Kegunaan PALING PENTING dalam geometri komputasi:                     │
│  • Menentukan orientasi (kiri/kanan/collinear)                        │
│  • Menghitung luas segitiga/polygon                                    │
│  • Cek apakah titik di dalam polygon                                   │
│                                                                         │
│  Jika A × B > 0: B di sebelah KIRI A (counter-clockwise)              │
│  Jika A × B = 0: A dan B collinear                                    │
│  Jika A × B < 0: B di sebelah KANAN A (clockwise)                     │
│                                                                         │
│                 B (cross > 0)                                           │
│                /                                                        │
│               /                                                         │
│  ────────────A────────────                                             │
│               \                                                        │
│                \                                                        │
│                 B' (cross < 0)                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```python
# IMPLEMENTASI DOT DAN CROSS PRODUCT

def dot(v1, v2):
    """Dot product dua vektor"""
    return v1.x * v2.x + v1.y * v2.y


def cross(v1, v2):
    """Cross product dua vektor (hasil skalar di 2D)"""
    return v1.x * v2.y - v1.y * v2.x


def cross_points(o, a, b):
    """
    Cross product dari vektor OA dan OB
    Menentukan orientasi titik O, A, B
    """
    return (a.x - o.x) * (b.y - o.y) - (a.y - o.y) * (b.x - o.x)


def orientation(p, q, r):
    """
    Orientasi dari tiga titik P, Q, R
    Return:
        > 0: Counter-clockwise (belok kiri)
        < 0: Clockwise (belok kanan)
        = 0: Collinear (segaris)
    """
    val = cross_points(p, q, r)
    if val > 0:
        return 1   # CCW
    elif val < 0:
        return -1  # CW
    else:
        return 0   # Collinear


# Contoh
p = Point(0, 0)
q = Point(1, 1)
r1 = Point(2, 0)  # Di kanan garis PQ
r2 = Point(0, 2)  # Di kiri garis PQ
r3 = Point(2, 2)  # Collinear dengan PQ

print(f"Orientation P-Q-R1: {orientation(p, q, r1)}")  # -1 (CW)
print(f"Orientation P-Q-R2: {orientation(p, q, r2)}")  # 1 (CCW)
print(f"Orientation P-Q-R3: {orientation(p, q, r3)}")  # 0 (Collinear)
```

### 1.3 Jarak dan Luas

```python
# JARAK DAN LUAS

def distance(p1, p2):
    """Jarak Euclidean antara dua titik"""
    return math.sqrt((p1.x - p2.x) ** 2 + (p1.y - p2.y) ** 2)


def distance_squared(p1, p2):
    """Jarak kuadrat (untuk menghindari sqrt)"""
    return (p1.x - p2.x) ** 2 + (p1.y - p2.y) ** 2


def triangle_area(p1, p2, p3):
    """
    Luas segitiga dari tiga titik menggunakan cross product
    Luas = 0.5 * |cross(P1P2, P1P3)|
    """
    return abs(cross_points(p1, p2, p3)) / 2


def polygon_area(points):
    """
    Luas polygon menggunakan Shoelace formula
    Points harus dalam urutan (CW atau CCW)
    """
    n = len(points)
    area = 0
    for i in range(n):
        j = (i + 1) % n
        area += points[i].x * points[j].y
        area -= points[j].x * points[i].y
    return abs(area) / 2


# Contoh
p1, p2, p3 = Point(0, 0), Point(4, 0), Point(2, 3)
print(f"Luas segitiga: {triangle_area(p1, p2, p3)}")  # 6.0

square = [Point(0, 0), Point(4, 0), Point(4, 4), Point(0, 4)]
print(f"Luas persegi: {polygon_area(square)}")  # 16.0
```

---

## 2. Interseksi Garis

### 2.1 Cek Interseksi Dua Segmen

```
INTERSEKSI SEGMEN GARIS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  SEGMEN AB dan CD berpotongan jika:                                   │
│  1. A dan B di sisi BERBEDA dari garis CD, DAN                        │
│  2. C dan D di sisi BERBEDA dari garis AB                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KASUS 1: Berpotongan                                                   │
│                                                                         │
│       A        C                                                        │
│        \      /                                                         │
│         \    /                                                          │
│          \  /                                                           │
│           \/                                                            │
│           /\                                                            │
│          /  \                                                           │
│         /    \                                                          │
│        D      B                                                         │
│                                                                         │
│  orient(C,D,A) dan orient(C,D,B) berbeda tanda ✓                      │
│  orient(A,B,C) dan orient(A,B,D) berbeda tanda ✓                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KASUS 2: Tidak berpotongan                                            │
│                                                                         │
│       A                                                                 │
│        \      C───────D                                                │
│         \                                                               │
│          \                                                              │
│           B                                                             │
│                                                                         │
│  KASUS KHUSUS: Collinear                                               │
│  Perlu cek apakah range overlap                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```python
# CEK INTERSEKSI SEGMEN

def on_segment(p, q, r):
    """
    Cek apakah titik q ada di segmen pr
    Asumsi: p, q, r collinear
    """
    return (min(p.x, r.x) <= q.x <= max(p.x, r.x) and
            min(p.y, r.y) <= q.y <= max(p.y, r.y))


def segments_intersect(p1, q1, p2, q2):
    """
    Cek apakah segmen P1Q1 dan P2Q2 berpotongan
    """
    o1 = orientation(p1, q1, p2)
    o2 = orientation(p1, q1, q2)
    o3 = orientation(p2, q2, p1)
    o4 = orientation(p2, q2, q1)
    
    # Kasus umum
    if o1 != o2 and o3 != o4:
        return True
    
    # Kasus khusus: collinear
    if o1 == 0 and on_segment(p1, p2, q1):
        return True
    if o2 == 0 and on_segment(p1, q2, q1):
        return True
    if o3 == 0 and on_segment(p2, p1, q2):
        return True
    if o4 == 0 and on_segment(p2, q1, q2):
        return True
    
    return False


def line_intersection(p1, q1, p2, q2):
    """
    Titik interseksi dua garis (bukan segmen)
    Return None jika paralel
    """
    a1 = q1.y - p1.y
    b1 = p1.x - q1.x
    c1 = a1 * p1.x + b1 * p1.y
    
    a2 = q2.y - p2.y
    b2 = p2.x - q2.x
    c2 = a2 * p2.x + b2 * p2.y
    
    det = a1 * b2 - a2 * b1
    
    if det == 0:
        return None  # Paralel
    
    x = (b2 * c1 - b1 * c2) / det
    y = (a1 * c2 - a2 * c1) / det
    
    return Point(x, y)


# Contoh
p1, q1 = Point(1, 1), Point(10, 1)
p2, q2 = Point(1, 2), Point(10, 2)
print(f"Intersect (paralel): {segments_intersect(p1, q1, p2, q2)}")  # False

p3, q3 = Point(10, 0), Point(0, 10)
p4, q4 = Point(0, 0), Point(10, 10)
print(f"Intersect (X): {segments_intersect(p3, q3, p4, q4)}")  # True
```

---

## 3. Convex Hull

### 3.1 Konsep Convex Hull

```
CONVEX HULL

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DEFINISI:                                                              │
│  Convex Hull adalah polygon convex TERKECIL yang mengandung            │
│  semua titik yang diberikan                                            │
│                                                                         │
│  ANALOGI:                                                               │
│  Bayangkan titik-titik sebagai paku di papan.                          │
│  Convex hull = bentuk karet gelang yang diregangkan                    │
│  mengelilingi semua paku.                                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│  Titik input:           Convex Hull:                                   │
│                                                                         │
│      •    •                 ●────●                                     │
│        •                   /      \                                     │
│     •      •              /   •    \                                    │
│         •                /  •   •   \                                   │
│      •      •           ●────────────●                                 │
│                                                                         │
│  • = titik dalam        ● = titik di hull                              │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  ALGORITMA:                                                             │
│  • Gift Wrapping (Jarvis March): O(nh)                                │
│  • Graham Scan: O(n log n)                                             │
│  • Divide and Conquer: O(n log n)                                      │
│  • Monotone Chain (Andrew's): O(n log n)                              │
│                                                                         │
│  n = jumlah titik, h = jumlah titik di hull                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Graham Scan

```python
# GRAHAM SCAN ALGORITHM

def graham_scan(points):
    """
    Compute Convex Hull menggunakan Graham Scan
    Return: list titik di hull dalam urutan CCW
    """
    if len(points) < 3:
        return points[:]
    
    # Step 1: Cari titik dengan y terkecil (jika sama, x terkecil)
    start = min(points, key=lambda p: (p.y, p.x))
    
    # Step 2: Sort berdasarkan polar angle dari start
    def polar_angle(p):
        return math.atan2(p.y - start.y, p.x - start.x)
    
    sorted_points = sorted(points, key=lambda p: (polar_angle(p), distance(start, p)))
    
    # Step 3: Build hull dengan stack
    hull = []
    
    for p in sorted_points:
        # Pop selama ada "right turn" (atau collinear)
        while len(hull) >= 2 and orientation(hull[-2], hull[-1], p) <= 0:
            hull.pop()
        hull.append(p)
    
    return hull


# Contoh
points = [
    Point(0, 3), Point(1, 1), Point(2, 2), Point(4, 4),
    Point(0, 0), Point(1, 2), Point(3, 1), Point(3, 3)
]

hull = graham_scan(points)
print("Convex Hull:", hull)
```

### 3.3 Andrew's Monotone Chain

```python
# ANDREW'S MONOTONE CHAIN ALGORITHM
# Lebih robust secara numerik dibanding Graham Scan

def monotone_chain(points):
    """
    Compute Convex Hull menggunakan Monotone Chain
    Return: list titik di hull dalam urutan CCW
    """
    if len(points) < 3:
        return points[:]
    
    # Sort by x, then by y
    sorted_points = sorted(points, key=lambda p: (p.x, p.y))
    
    # Build lower hull
    lower = []
    for p in sorted_points:
        while len(lower) >= 2 and orientation(lower[-2], lower[-1], p) <= 0:
            lower.pop()
        lower.append(p)
    
    # Build upper hull
    upper = []
    for p in reversed(sorted_points):
        while len(upper) >= 2 and orientation(upper[-2], upper[-1], p) <= 0:
            upper.pop()
        upper.append(p)
    
    # Gabungkan (hapus titik duplikat di ujung)
    return lower[:-1] + upper[:-1]


# Visualisasi proses
"""
MONOTONE CHAIN PROCESS

Sorted points: P1(0,0), P2(1,2), P3(2,1), P4(3,3), P5(4,0)

Lower Hull (kiri ke kanan):
Step 1: [P1]
Step 2: [P1, P2]
Step 3: [P1, P3]  # P2 dihapus (right turn)
Step 4: [P1, P3, P4]
Step 5: [P1, P3, P5]  # P4 dihapus

Upper Hull (kanan ke kiri):
Step 1: [P5]
Step 2: [P5, P4]
Step 3: [P5, P4, P2]
Step 4: [P5, P4, P2, P1]

Final: [P1, P3, P5, P4, P2]
"""

# Contoh
points = [
    Point(0, 0), Point(1, 2), Point(2, 1),
    Point(3, 3), Point(4, 0), Point(2, 2)
]

hull = monotone_chain(points)
print("Convex Hull (Monotone Chain):", hull)
print(f"Luas Hull: {polygon_area(hull)}")
```

---

## 4. Point in Polygon

### 4.1 Ray Casting Algorithm

```
POINT IN POLYGON - RAY CASTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP:                                                               │
│  Tarik ray dari titik ke kanan (atau arah lain).                       │
│  Hitung berapa kali ray memotong sisi polygon.                         │
│                                                                         │
│  Jika GANJIL  → titik di DALAM                                        │
│  Jika GENAP   → titik di LUAR                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH:                                                                │
│                                                                         │
│     ┌──────────┐                                                        │
│     │          │                                                        │
│     │  P1  ----│--------→ (1 intersection = dalam)                    │
│     │          │                                                        │
│     └──────────┘                                                        │
│                                                                         │
│  P2  ──────────|────|────→ (2 intersections = luar)                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  KASUS KHUSUS:                                                          │
│  • Ray melewati vertex → hitung sebagai 0.5 atau gunakan               │
│    aturan khusus (vertex di bawah ray = hitung)                        │
│  • Titik di sisi polygon → dianggap di dalam atau luar               │
│    (tergantung konvensi)                                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

```python
# POINT IN POLYGON - Ray Casting

def point_in_polygon(point, polygon):
    """
    Cek apakah point ada di dalam polygon
    Menggunakan ray casting algorithm
    """
    n = len(polygon)
    inside = False
    
    px, py = point.x, point.y
    
    j = n - 1
    for i in range(n):
        xi, yi = polygon[i].x, polygon[i].y
        xj, yj = polygon[j].x, polygon[j].y
        
        # Cek jika ray horizontal dari point memotong sisi ij
        if ((yi > py) != (yj > py) and
            px < (xj - xi) * (py - yi) / (yj - yi) + xi):
            inside = not inside
        
        j = i
    
    return inside


# POINT IN CONVEX POLYGON - O(log n) dengan binary search
def point_in_convex_polygon(point, polygon):
    """
    Cek point di convex polygon dengan O(log n)
    Polygon harus dalam urutan CCW
    """
    n = len(polygon)
    if n < 3:
        return False
    
    # Cek apakah point di sisi kiri semua edge
    for i in range(n):
        if orientation(polygon[i], polygon[(i + 1) % n], point) < 0:
            return False
    
    return True


# Contoh
polygon = [Point(0, 0), Point(5, 0), Point(5, 5), Point(0, 5)]

p1 = Point(2, 2)  # Dalam
p2 = Point(6, 2)  # Luar
p3 = Point(5, 2)  # Di sisi

print(f"P1 in polygon: {point_in_polygon(p1, polygon)}")  # True
print(f"P2 in polygon: {point_in_polygon(p2, polygon)}")  # False
```

---

## 5. Closest Pair of Points

### 5.1 Konsep

```
CLOSEST PAIR OF POINTS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH:                                                               │
│  Diberikan n titik, temukan pasangan dengan jarak terdekat             │
│                                                                         │
│  PENDEKATAN:                                                            │
│  • Brute Force: O(n²) - coba semua pasangan                           │
│  • Divide and Conquer: O(n log n)                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DIVIDE AND CONQUER:                                                    │
│                                                                         │
│  1. Sort titik berdasarkan x                                           │
│                                                                         │
│  2. DIVIDE: Bagi menjadi dua bagian sama besar                         │
│                                                                         │
│      •    •  │  •      •                                                │
│        •     │     •                                                    │
│     •     •  │  •   •                                                   │
│             L│R                                                         │
│                                                                         │
│  3. CONQUER: Rekursif cari closest pair di L dan R                     │
│     δL = closest di L                                                   │
│     δR = closest di R                                                   │
│     δ = min(δL, δR)                                                    │
│                                                                         │
│  4. COMBINE: Cek pasangan yang cross boundary                          │
│     Hanya perlu cek titik dalam strip ±δ dari garis tengah            │
│                                                                         │
│        δ  │  δ                                                         │
│      ────│────                                                         │
│       •  │  •  ← Hanya ini perlu dicek                                │
│         │                                                               │
│                                                                         │
│  KEY INSIGHT: Dalam strip, setiap titik hanya perlu                   │
│  dibandingkan dengan maks 7 titik berikutnya (sorted by y)             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Implementasi

```python
# CLOSEST PAIR OF POINTS - Divide and Conquer

def closest_pair(points):
    """
    Temukan pasangan titik terdekat
    Return: (distance, point1, point2)
    """
    def brute_force(pts):
        min_dist = float('inf')
        pair = (None, None)
        n = len(pts)
        for i in range(n):
            for j in range(i + 1, n):
                d = distance(pts[i], pts[j])
                if d < min_dist:
                    min_dist = d
                    pair = (pts[i], pts[j])
        return min_dist, pair[0], pair[1]
    
    def closest_strip(strip, d):
        """Cek pasangan dalam strip"""
        min_dist = d
        pair = (None, None)
        
        # Sort by y
        strip.sort(key=lambda p: p.y)
        
        n = len(strip)
        for i in range(n):
            # Hanya cek 7 titik berikutnya
            for j in range(i + 1, min(i + 8, n)):
                if strip[j].y - strip[i].y >= min_dist:
                    break
                d_ij = distance(strip[i], strip[j])
                if d_ij < min_dist:
                    min_dist = d_ij
                    pair = (strip[i], strip[j])
        
        return min_dist, pair[0], pair[1]
    
    def closest_recursive(pts_x, pts_y):
        n = len(pts_x)
        
        # Base case
        if n <= 3:
            return brute_force(pts_x)
        
        mid = n // 2
        mid_point = pts_x[mid]
        
        # Divide
        left_x = pts_x[:mid]
        right_x = pts_x[mid:]
        
        left_y = [p for p in pts_y if p.x <= mid_point.x]
        right_y = [p for p in pts_y if p.x > mid_point.x]
        
        # Conquer
        dl, p1l, p2l = closest_recursive(left_x, left_y)
        dr, p1r, p2r = closest_recursive(right_x, right_y)
        
        if dl < dr:
            d, p1, p2 = dl, p1l, p2l
        else:
            d, p1, p2 = dr, p1r, p2r
        
        # Combine: cek strip
        strip = [p for p in pts_y if abs(p.x - mid_point.x) < d]
        ds, p1s, p2s = closest_strip(strip, d)
        
        if ds < d:
            return ds, p1s, p2s
        return d, p1, p2
    
    # Main
    pts_x = sorted(points, key=lambda p: p.x)
    pts_y = sorted(points, key=lambda p: p.y)
    
    return closest_recursive(pts_x, pts_y)


# Contoh
import random
points = [Point(random.randint(0, 100), random.randint(0, 100)) for _ in range(20)]

dist, p1, p2 = closest_pair(points)
print(f"Closest pair: {p1} and {p2}")
print(f"Distance: {dist:.4f}")

# Kompleksitas: O(n log n)
```

---

## 6. Sweep Line Algorithm

### 6.1 Konsep

```
SWEEP LINE ALGORITHM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PRINSIP:                                                               │
│  "Sapu" garis vertikal dari kiri ke kanan (atau atas ke bawah)        │
│  dan proses event yang terjadi                                         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Menemukan semua interseksi antar segmen                       │
│                                                                         │
│      │                                                                  │
│      │  ────────                                                       │
│      │     ╲                                                           │
│      │      ╲────────                                                  │
│      │       ╳                                                         │
│      │      ╱                                                          │
│      │     ╱                                                           │
│      │────────                                                         │
│      │                                                                  │
│   Sweep →→→                                                            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EVENTS:                                                                │
│  • Left endpoint: segmen mulai aktif                                   │
│  • Right endpoint: segmen tidak aktif                                  │
│  • Intersection: dua segmen berpotongan                                │
│                                                                         │
│  STRUKTUR DATA:                                                         │
│  • Event Queue: priority queue berdasarkan x-coordinate                │
│  • Status Structure: BST untuk segmen aktif, sorted by y               │
│                                                                         │
│  HANYA CEK INTERSEKSI ANTAR SEGMEN YANG BERTETANGGA DI BST!           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 6.2 Contoh: Rectangle Union Area

```python
# SWEEP LINE - RECTANGLE UNION AREA

from sortedcontainers import SortedList
import heapq

def rectangle_union_area(rectangles):
    """
    Hitung total area dari union beberapa rectangle
    rectangles: list of (x1, y1, x2, y2)
    """
    # Events: (x, type, y1, y2)
    # type: 0 = start (masuk), 1 = end (keluar)
    events = []
    
    for x1, y1, x2, y2 in rectangles:
        events.append((x1, 0, y1, y2))  # Start
        events.append((x2, 1, y1, y2))  # End
    
    events.sort()
    
    # Active y-intervals
    active = SortedList()
    
    def calculate_y_length():
        """Hitung total panjang y yang aktif"""
        if not active:
            return 0
        
        # Merge overlapping intervals
        total = 0
        current_start, current_end = active[0]
        
        for start, end in active[1:]:
            if start <= current_end:
                current_end = max(current_end, end)
            else:
                total += current_end - current_start
                current_start, current_end = start, end
        
        total += current_end - current_start
        return total
    
    total_area = 0
    prev_x = events[0][0]
    
    for x, event_type, y1, y2 in events:
        # Hitung area sejak x terakhir
        y_length = calculate_y_length()
        total_area += y_length * (x - prev_x)
        prev_x = x
        
        # Update active intervals
        if event_type == 0:  # Start
            active.add((y1, y2))
        else:  # End
            active.remove((y1, y2))
    
    return total_area


# Contoh
rectangles = [
    (1, 1, 3, 3),  # Rectangle 1
    (2, 2, 4, 4),  # Rectangle 2 (overlap)
    (5, 1, 6, 3),  # Rectangle 3 (terpisah)
]

area = rectangle_union_area(rectangles)
print(f"Union area: {area}")  # 4 + 3 + 2 = 9 (bukan 4 + 4 + 2)
```

---

## 7. Rotating Calipers

### 7.1 Diameter dan Antipodal Pairs

```python
# ROTATING CALIPERS
# Digunakan untuk mencari diameter (farthest pair) dari convex hull

def rotating_calipers(hull):
    """
    Temukan diameter (farthest pair) dari convex hull
    hull: list of points dalam urutan CCW
    """
    n = len(hull)
    if n < 2:
        return 0, None, None
    if n == 2:
        return distance(hull[0], hull[1]), hull[0], hull[1]
    
    # p adalah "bottom" caliper, q adalah "top" caliper
    p = 0  # Index titik dengan y minimum
    q = 0  # Index titik dengan y maximum
    
    for i in range(n):
        if hull[i].y < hull[p].y:
            p = i
        if hull[i].y > hull[q].y:
            q = i
    
    max_dist = 0
    best_pair = (None, None)
    
    # Rotate calipers
    for _ in range(2 * n):
        d = distance(hull[p], hull[q])
        if d > max_dist:
            max_dist = d
            best_pair = (hull[p], hull[q])
        
        # Tentukan yang mana yang dirotasi
        # Bandingkan sudut edge p→p+1 dengan edge q→q+1
        p_next = (p + 1) % n
        q_next = (q + 1) % n
        
        # Cross product untuk membandingkan sudut
        edge_p = hull[p_next] - hull[p]
        edge_q = hull[q_next] - hull[q]
        
        if cross(edge_p, edge_q) > 0:
            q = q_next
        else:
            p = p_next
    
    return max_dist, best_pair[0], best_pair[1]


# Contoh
hull = [Point(0, 0), Point(4, 0), Point(5, 3), Point(2, 5), Point(-1, 2)]
diameter, p1, p2 = rotating_calipers(hull)
print(f"Diameter: {diameter:.4f}")
print(f"Farthest pair: {p1} and {p2}")

# Kompleksitas: O(n) setelah convex hull dihitung
```

---

## 8. Latihan

### Latihan 1: Orientasi
Tentukan orientasi tiga titik A(0,0), B(4,4), C(1,2).

### Latihan 2: Convex Hull
Hitung convex hull dari titik-titik:
(0,3), (2,3), (1,1), (2,1), (3,0), (0,0), (3,3)

### Latihan 3: Line Intersection
Cek apakah segmen (0,0)-(4,4) dan (0,4)-(4,0) berpotongan.
Jika ya, temukan titik potongnya.

---

## 9. Ringkasan

```
RINGKASAN COMPUTATIONAL GEOMETRY

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OPERASI FUNDAMENTAL                                                   │
│  • Cross Product: Orientasi, Luas, Interseksi                         │
│  • Dot Product: Sudut, Proyeksi                                       │
│  • Distance: Jarak Euclidean                                          │
│                                                                         │
│  ALGORITMA PENTING                                                     │
│  ┌────────────────────────┬────────────────┬────────────────────────┐ │
│  │ Problem                │ Algorithm      │ Complexity             │ │
│  ├────────────────────────┼────────────────┼────────────────────────┤ │
│  │ Convex Hull            │ Graham Scan    │ O(n log n)             │ │
│  │                        │ Monotone Chain │ O(n log n)             │ │
│  │ Closest Pair           │ D&C            │ O(n log n)             │ │
│  │ Line Intersection      │ Orientation    │ O(1)                   │ │
│  │ Point in Polygon       │ Ray Casting    │ O(n)                   │ │
│  │ Point in Convex        │ Binary Search  │ O(log n)               │ │
│  │ Segment Intersection   │ Sweep Line     │ O((n+k) log n)         │ │
│  │ Diameter               │ Rotating Caliper│ O(n)                  │ │
│  └────────────────────────┴────────────────┴────────────────────────┘ │
│                                                                         │
│  TEKNIK UMUM                                                           │
│  • Sweep Line: Proses event dari kiri ke kanan                        │
│  • Rotating Calipers: Untuk masalah pada convex hull                  │
│  • Divide and Conquer: Closest pair, convex hull                      │
│                                                                         │
│  TIPS NUMERIK                                                          │
│  • Gunakan cross product untuk orientasi (hindari division)           │
│  • Gunakan distance squared untuk perbandingan jarak                  │
│  • Hati-hati floating point error                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Referensi

1. de Berg, M. et al. "Computational Geometry: Algorithms and Applications"
2. O'Rourke, J. "Computational Geometry in C"
3. Preparata, F. & Shamos, M. "Computational Geometry: An Introduction"
4. CLRS "Introduction to Algorithms" Chapter 33
5. CP-Algorithms - Geometry Section
