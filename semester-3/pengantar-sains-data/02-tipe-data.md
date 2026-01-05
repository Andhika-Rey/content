# Tipe Data dan Sumber Data
**Persona:** Dr. Maya Kartika, S.Si., M.Sc., Ph.D.
**Mata Kuliah:** Pengantar Sains Data
**Kode:** 01055
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Beginner
**Keywords:** data types, structured data, unstructured data, semi-structured, CSV, JSON, XML, data sources, databases, APIs

---

## 1. Klasifikasi Data

```
KLASIFIKASI DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATA dapat diklasifikasikan berdasarkan:                              │
│  • STRUKTUR (structured, semi-structured, unstructured)                │
│  • TIPE (numerik, kategorikal)                                         │
│  • SKALA (nominal, ordinal, interval, ratio)                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BERDASARKAN STRUKTUR:                                                 │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                                                                │    │
│  │           80-90% of all data is UNSTRUCTURED!                 │    │
│  │                                                                │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐│    │
│  │  │  STRUCTURED  │  │    SEMI-     │  │    UNSTRUCTURED     ││    │
│  │  │    (~10%)    │  │  STRUCTURED  │  │       (~80%)        ││    │
│  │  │              │  │   (~10%)     │  │                     ││    │
│  │  │ • Tables     │  │ • JSON       │  │ • Text documents   ││    │
│  │  │ • Spreadsheet│  │ • XML        │  │ • Images           ││    │
│  │  │ • SQL DB     │  │ • Logs       │  │ • Videos           ││    │
│  │  │              │  │ • NoSQL      │  │ • Audio            ││    │
│  │  │              │  │              │  │ • Social media     ││    │
│  │  └──────────────┘  └──────────────┘  └──────────────────────┘│    │
│  │                                                                │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Structured Data

```
STRUCTURED DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Data yang terorganisir dalam FORMAT TETAP dengan SCHEMA yang jelas.   │
│  Mudah dicari dan dianalisis.                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH: Tabel Database                                                │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │   ID   │   Name    │   Age   │   City      │   Salary    │      │  │
│  ├────────┼───────────┼─────────┼─────────────┼─────────────┤      │  │
│  │   1    │   Andi    │   25    │   Jakarta   │   8000000   │      │  │
│  │   2    │   Budi    │   30    │   Bandung   │   9500000   │      │  │
│  │   3    │   Citra   │   28    │   Surabaya  │   8500000   │      │  │
│  │   4    │   Dewi    │   35    │   Jakarta   │   12000000  │      │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  Characteristics:                                                      │
│  • Fixed schema (columns defined)                                      │
│  • Each row has same structure                                         │
│  • Easy to query with SQL                                              │
│  • Stored in relational databases                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  STORAGE:                                                              │
│  • Relational Database (MySQL, PostgreSQL, Oracle)                    │
│  • Spreadsheets (Excel, Google Sheets)                                │
│  • CSV files                                                           │
│                                                                         │
│  ADVANTAGES:                                                           │
│  ✓ Easy to search and analyze                                         │
│  ✓ Well-suited for SQL queries                                        │
│  ✓ Consistent format                                                  │
│                                                                         │
│  DISADVANTAGES:                                                        │
│  ✗ Schema must be defined upfront                                     │
│  ✗ Schema changes can be difficult                                    │
│  ✗ Limited flexibility                                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Semi-Structured Data

```
SEMI-STRUCTURED DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Data yang memiliki TAGS atau MARKERS untuk memisahkan elemen,         │
│  tapi tidak memiliki schema yang ketat.                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH 1: JSON (JavaScript Object Notation)                           │
│                                                                         │
│  {                                                                      │
│    "students": [                                                       │
│      {                                                                 │
│        "id": 1,                                                        │
│        "name": "Andi",                                                 │
│        "courses": ["Math", "Physics"],                                │
│        "gpa": 3.5                                                      │
│      },                                                                │
│      {                                                                 │
│        "id": 2,                                                        │
│        "name": "Budi",                                                 │
│        "courses": ["Chemistry"],     ← Different structure OK!        │
│        "gpa": 3.8,                                                     │
│        "scholarship": true           ← Additional field OK!           │
│      }                                                                 │
│    ]                                                                   │
│  }                                                                      │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CONTOH 2: XML (eXtensible Markup Language)                            │
│                                                                         │
│  <?xml version="1.0" encoding="UTF-8"?>                                │
│  <students>                                                            │
│    <student id="1">                                                    │
│      <name>Andi</name>                                                 │
│      <age>25</age>                                                     │
│      <courses>                                                         │
│        <course>Math</course>                                           │
│        <course>Physics</course>                                        │
│      </courses>                                                        │
│    </student>                                                          │
│  </students>                                                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CHARACTERISTICS:                                                      │
│  • Self-describing with tags/markers                                  │
│  • Flexible schema (fields can vary)                                  │
│  • Hierarchical/nested structure possible                             │
│                                                                         │
│  STORAGE: NoSQL databases (MongoDB, Cassandra), Log files             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Unstructured Data

```
UNSTRUCTURED DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Data TANPA format atau struktur yang predefined.                      │
│  Paling banyak (80%+) tapi paling sulit dianalisis!                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TYPES OF UNSTRUCTURED DATA:                                           │
│                                                                         │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                                                                │    │
│  │  TEXT                          AUDIO                          │    │
│  │  ┌─────────────────────┐      ┌─────────────────────┐        │    │
│  │  │ Emails              │      │ ♪♫♪ Voice recordings│        │    │
│  │  │ Documents (Word)    │      │ ♪♫♪ Podcasts       │        │    │
│  │  │ Social media posts  │      │ ♪♫♪ Music files    │        │    │
│  │  │ Chats, Comments     │      └─────────────────────┘        │    │
│  │  └─────────────────────┘                                      │    │
│  │                                                                │    │
│  │  IMAGES                        VIDEO                          │    │
│  │  ┌─────────────────────┐      ┌─────────────────────┐        │    │
│  │  │ ┌───┐ Photos        │      │ ▶ Movies           │        │    │
│  │  │ │   │ Screenshots   │      │ ▶ YouTube videos   │        │    │
│  │  │ └───┘ Scanned docs  │      │ ▶ Surveillance     │        │    │
│  │  └─────────────────────┘      └─────────────────────┘        │    │
│  │                                                                │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CHALLENGES:                                                           │
│                                                                         │
│  ✗ Difficult to search                                                │
│  ✗ Hard to analyze with traditional tools                            │
│  ✗ Requires special techniques (NLP, Computer Vision)                │
│  ✗ Storage can be expensive                                          │
│                                                                         │
│  ANALYSIS TECHNIQUES:                                                  │
│                                                                         │
│  Text    → NLP (Natural Language Processing)                          │
│  Images  → Computer Vision, CNN                                       │
│  Audio   → Speech Recognition                                         │
│  Video   → Video Analytics, Object Detection                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Data Types in Statistics

```
STATISTICAL DATA TYPES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                              DATA                                      │
│                                │                                       │
│                ┌───────────────┴───────────────┐                      │
│                │                               │                      │
│           QUALITATIVE                     QUANTITATIVE               │
│          (Categorical)                     (Numerical)               │
│                │                               │                      │
│        ┌───────┴───────┐               ┌───────┴───────┐             │
│        │               │               │               │             │
│     NOMINAL        ORDINAL         DISCRETE      CONTINUOUS         │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. NOMINAL (Categorical, No Order)                                    │
│     ────────────────────────────────                                   │
│     • Categories without inherent order                               │
│     • Examples: Gender, Color, Country, Blood type                    │
│     • Operations: Count, Mode                                          │
│                                                                         │
│     ["Red", "Blue", "Green"]  ← No order relationship                 │
│                                                                         │
│  2. ORDINAL (Categorical, Ordered)                                     │
│     ────────────────────────────────                                   │
│     • Categories WITH natural order                                   │
│     • Intervals between values not equal                              │
│     • Examples: Education level, Satisfaction rating                  │
│     • Operations: Comparison, Median                                   │
│                                                                         │
│     ["SD", "SMP", "SMA", "S1", "S2"]  ← Has order!                    │
│     ["Disagree", "Neutral", "Agree"]                                  │
│                                                                         │
│  3. DISCRETE (Numerical, Countable)                                    │
│     ────────────────────────────────                                   │
│     • Whole numbers, finite/countable values                          │
│     • Examples: Number of students, Age (years), Items sold          │
│     • Operations: All mathematical operations                         │
│                                                                         │
│     [0, 1, 2, 3, 4, 5, ...]  ← Integers                              │
│                                                                         │
│  4. CONTINUOUS (Numerical, Measurable)                                 │
│     ────────────────────────────────                                   │
│     • Can take any value within a range                               │
│     • Infinite possible values                                        │
│     • Examples: Height, Weight, Temperature, Time                     │
│     • Operations: All mathematical operations                         │
│                                                                         │
│     [170.5, 65.3, 36.8, ...]  ← Decimals possible                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Scales of Measurement

```
SCALES OF MEASUREMENT (NOIR)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────┬────────────────┬─────────────────┬─────────────────────┐ │
│  │  Scale   │ Properties     │ Example         │ Operations          │ │
│  ├──────────┼────────────────┼─────────────────┼─────────────────────┤ │
│  │ Nominal  │ Identity       │ Gender:         │ =, ≠                │ │
│  │          │                │ Male, Female    │ Mode                │ │
│  ├──────────┼────────────────┼─────────────────┼─────────────────────┤ │
│  │ Ordinal  │ Identity       │ Satisfaction:   │ =, ≠, <, >          │ │
│  │          │ + Order        │ Low, Med, High  │ Mode, Median        │ │
│  ├──────────┼────────────────┼─────────────────┼─────────────────────┤ │
│  │ Interval │ Identity       │ Temperature:    │ =, ≠, <, >, +, -    │ │
│  │          │ + Order        │ 20°C, 30°C      │ Mean, Std dev       │ │
│  │          │ + Equal units  │ (0°C ≠ no temp) │                     │ │
│  ├──────────┼────────────────┼─────────────────┼─────────────────────┤ │
│  │ Ratio    │ Identity       │ Height:         │ All operations      │ │
│  │          │ + Order        │ 170cm, 180cm    │ Mean, ×, ÷          │ │
│  │          │ + Equal units  │ (0cm = no ht)   │ Geometric mean      │ │
│  │          │ + True zero    │                 │                     │ │
│  └──────────┴────────────────┴─────────────────┴─────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INTERVAL vs RATIO:                                                    │
│                                                                         │
│  INTERVAL (Temperature in Celsius):                                    │
│  • 0°C is NOT absence of temperature                                  │
│  • Cannot say "40°C is twice as hot as 20°C"                          │
│                                                                         │
│  RATIO (Temperature in Kelvin, Weight, Height):                        │
│  • 0 represents TRUE absence                                          │
│  • Can say "100kg is twice as heavy as 50kg"                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  INCREASING COMPLEXITY:                                                │
│                                                                         │
│  Nominal ─► Ordinal ─► Interval ─► Ratio                              │
│     ◄───────────────────────────────────►                              │
│   Less info                        More info                          │
│   Fewer operations                 More operations                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Data Formats

```
COMMON DATA FORMATS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. CSV (Comma-Separated Values)                                       │
│  ──────────────────────────────────                                    │
│                                                                         │
│  id,name,age,city                                                      │
│  1,Andi,25,Jakarta                                                     │
│  2,Budi,30,Bandung                                                     │
│  3,Citra,28,Surabaya                                                   │
│                                                                         │
│  ✓ Simple, universal                                                  │
│  ✓ Human-readable                                                     │
│  ✗ No data types (all text)                                           │
│  ✗ No nested data                                                     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  2. JSON (JavaScript Object Notation)                                  │
│  ──────────────────────────────────────                                │
│                                                                         │
│  {                                                                      │
│    "id": 1,                                                            │
│    "name": "Andi",                                                     │
│    "skills": ["Python", "SQL"],                                        │
│    "address": {                                                        │
│      "city": "Jakarta",                                                │
│      "zip": "12345"                                                    │
│    }                                                                   │
│  }                                                                      │
│                                                                         │
│  ✓ Supports nesting                                                   │
│  ✓ Data types preserved                                               │
│  ✓ Web API standard                                                   │
│  ✗ Larger file size                                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  3. XML (eXtensible Markup Language)                                   │
│  ──────────────────────────────────────                                │
│                                                                         │
│  <employee>                                                            │
│    <id>1</id>                                                          │
│    <name>Andi</name>                                                   │
│    <department>IT</department>                                         │
│  </employee>                                                           │
│                                                                         │
│  ✓ Self-describing tags                                               │
│  ✓ Supports validation (XSD)                                          │
│  ✗ Verbose                                                            │
│  ✗ Being replaced by JSON                                             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  4. Parquet / Avro (Columnar Formats)                                  │
│  ──────────────────────────────────────                                │
│                                                                         │
│  ✓ Efficient for analytics (columnar storage)                         │
│  ✓ Compression built-in                                               │
│  ✓ Schema evolution                                                   │
│  ✗ Not human-readable                                                 │
│                                                                         │
│  Used in: Big Data (Spark, Hadoop)                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Data Sources

```
COMMON DATA SOURCES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                         DATA SOURCES                              │ │
│  ├───────────────────────────────────────────────────────────────────┤ │
│  │                                                                    │ │
│  │  1. DATABASES                                                     │ │
│  │     ┌─────────────────────────────────────────────────────────┐  │ │
│  │     │ • Relational: MySQL, PostgreSQL, SQLite, Oracle        │  │ │
│  │     │ • NoSQL: MongoDB, Cassandra, Redis                     │  │ │
│  │     │ • Data Warehouses: Snowflake, BigQuery, Redshift       │  │ │
│  │     └─────────────────────────────────────────────────────────┘  │ │
│  │                                                                    │ │
│  │  2. FILES                                                         │ │
│  │     ┌─────────────────────────────────────────────────────────┐  │ │
│  │     │ • CSV, Excel, JSON, XML                                 │  │ │
│  │     │ • Log files                                             │  │ │
│  │     │ • Parquet, Avro (Big Data)                             │  │ │
│  │     └─────────────────────────────────────────────────────────┘  │ │
│  │                                                                    │ │
│  │  3. APIs (Application Programming Interfaces)                    │ │
│  │     ┌─────────────────────────────────────────────────────────┐  │ │
│  │     │ • REST APIs                                             │  │ │
│  │     │ • Public APIs: Twitter, Weather, Stock market          │  │ │
│  │     │ • Internal company APIs                                 │  │ │
│  │     └─────────────────────────────────────────────────────────┘  │ │
│  │                                                                    │ │
│  │  4. WEB SCRAPING                                                  │ │
│  │     ┌─────────────────────────────────────────────────────────┐  │ │
│  │     │ • Extract data from websites                           │  │ │
│  │     │ • Tools: BeautifulSoup, Scrapy, Selenium               │  │ │
│  │     │ • ⚠ Check legal/ethical considerations!                │  │ │
│  │     └─────────────────────────────────────────────────────────┘  │ │
│  │                                                                    │ │
│  │  5. STREAMING DATA                                                │ │
│  │     ┌─────────────────────────────────────────────────────────┐  │ │
│  │     │ • Real-time feeds                                       │  │ │
│  │     │ • IoT sensors                                           │  │ │
│  │     │ • Apache Kafka, AWS Kinesis                            │  │ │
│  │     └─────────────────────────────────────────────────────────┘  │ │
│  │                                                                    │ │
│  │  6. PUBLIC DATASETS                                               │ │
│  │     ┌─────────────────────────────────────────────────────────┐  │ │
│  │     │ • Kaggle.com                                            │  │ │
│  │     │ • UCI Machine Learning Repository                      │  │ │
│  │     │ • Government open data (data.go.id)                    │  │ │
│  │     └─────────────────────────────────────────────────────────┘  │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Data Quality Dimensions

```
DATA QUALITY DIMENSIONS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  "Bad data costs businesses $12.9 million per year on average"        │
│                                          - Gartner Research            │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  6 KEY DIMENSIONS OF DATA QUALITY:                                     │
│                                                                         │
│  ┌────────────────┬────────────────────────────────────────────────┐   │
│  │ Dimension      │ Definition                                     │   │
│  ├────────────────┼────────────────────────────────────────────────┤   │
│  │ ACCURACY       │ Is the data correct and reliable?             │   │
│  │                │ Example: Is "age = 150" accurate?             │   │
│  ├────────────────┼────────────────────────────────────────────────┤   │
│  │ COMPLETENESS   │ Are there missing values?                     │   │
│  │                │ Example: 20% of emails are NULL               │   │
│  ├────────────────┼────────────────────────────────────────────────┤   │
│  │ CONSISTENCY    │ Is data the same across systems?              │   │
│  │                │ Example: "Jakarta" vs "JKT" vs "DKI Jakarta"  │   │
│  ├────────────────┼────────────────────────────────────────────────┤   │
│  │ TIMELINESS     │ Is data up-to-date?                           │   │
│  │                │ Example: Customer address from 5 years ago    │   │
│  ├────────────────┼────────────────────────────────────────────────┤   │
│  │ VALIDITY       │ Does data conform to rules/format?            │   │
│  │                │ Example: email must contain "@"               │   │
│  ├────────────────┼────────────────────────────────────────────────┤   │
│  │ UNIQUENESS     │ Are there duplicate records?                  │   │
│  │                │ Example: Same customer entered twice          │   │
│  └────────────────┴────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON DATA QUALITY ISSUES:                                           │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  Issue              │  Example                                   │ │
│  ├─────────────────────┼────────────────────────────────────────────│ │
│  │  Missing values     │  NULL, empty, "N/A"                       │ │
│  │  Duplicates         │  Same record twice                        │ │
│  │  Typos              │  "Jakrata" instead of "Jakarta"           │ │
│  │  Outliers           │  Age = -5 or Salary = 999999999           │ │
│  │  Wrong data types   │  "25" (string) vs 25 (integer)            │ │
│  │  Inconsistent format│  "01/12/2023" vs "2023-12-01"             │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  Remember: "GARBAGE IN, GARBAGE OUT"                                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Identifikasi Tipe Data

```
SOAL:

Tentukan tipe data untuk setiap kolom berikut:
(Pilih: Nominal, Ordinal, Discrete, Continuous)

1. Nama produk               : ___________
2. Rating bintang (1-5)      : ___________
3. Jumlah barang terjual     : ___________
4. Berat produk (kg)         : ___________
5. Kategori produk           : ___________
6. Tingkat kepuasan (rendah/sedang/tinggi) : ___________
7. Tanggal transaksi         : ___________
8. Harga produk (Rp)         : ___________
```

### Latihan 2: Format Data

```
SOAL:

Konversikan data berikut ke format JSON:

Mahasiswa:
- NIM: 123456
- Nama: Andi Pratama
- Jurusan: Teknik Informatika
- IPK: 3.75
- Mata Kuliah yang diambil: Basis Data, Algoritma, Jaringan
```

---

## 11. Rangkuman

```
RINGKASAN TIPE DATA DAN SUMBER DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BERDASARKAN STRUKTUR                                               │
│     • Structured: Tables, SQL databases                               │
│     • Semi-structured: JSON, XML                                      │
│     • Unstructured: Text, images, video (80%+ of all data)           │
│                                                                         │
│  2. STATISTICAL DATA TYPES                                             │
│     • Qualitative: Nominal, Ordinal                                   │
│     • Quantitative: Discrete, Continuous                              │
│                                                                         │
│  3. SCALES OF MEASUREMENT (NOIR)                                       │
│     • Nominal → Ordinal → Interval → Ratio                           │
│     • Each adds more properties and operations                        │
│                                                                         │
│  4. DATA FORMATS                                                       │
│     • CSV: Simple, tabular                                            │
│     • JSON: Flexible, nested, web standard                            │
│     • XML: Self-describing, validated                                 │
│     • Parquet/Avro: Big Data, columnar                               │
│                                                                         │
│  5. DATA SOURCES                                                       │
│     • Databases, Files, APIs, Web Scraping, Streaming                │
│                                                                         │
│  6. DATA QUALITY DIMENSIONS                                            │
│     • Accuracy, Completeness, Consistency                             │
│     • Timeliness, Validity, Uniqueness                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Referensi

1. McKinney, W. (2022). *Python for Data Analysis* (3rd ed.). O'Reilly Media.
2. Müller, A.C., & Guido, S. (2016). *Introduction to Machine Learning with Python*. O'Reilly.
3. Data Quality Documentation: https://www.dama.org/dmbok2

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Pengumpulan Data**
- Web APIs dan REST
- Web Scraping dengan Python
- Database queries
- Pandas untuk membaca berbagai format
