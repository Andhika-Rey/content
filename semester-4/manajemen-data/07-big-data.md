# Big Data
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Manajemen Data
**Code:** 01102
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** big data, hadoop, spark, mapreduce, distributed computing, data lake

---

## 1. Pendahuluan

```
BIG DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU BIG DATA?                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Data yang TERLALU BESAR, CEPAT, atau KOMPLEKS untuk          │   │
│  │   diproses oleh metode tradisional"                            │   │
│  │                                                                  │   │
│  │  Scale Comparison:                                              │   │
│  │  ┌────────────────────────────────────────────────────────┐    │   │
│  │  │  Traditional DB     │  Big Data                       │    │   │
│  │  │  ───────────────────┼─────────────────────────────────│    │   │
│  │  │  Gigabytes          │  Petabytes - Exabytes           │    │   │
│  │  │  Structured         │  Structured + Unstructured      │    │   │
│  │  │  Single server      │  Distributed cluster            │    │   │
│  │  │  Batch processing   │  Real-time + Batch              │    │   │
│  │  └────────────────────────────────────────────────────────┘    │   │
│  │                                                                  │   │
│  │  Data Size Units:                                               │   │
│  │  KB → MB → GB → TB → PB → EB → ZB                             │   │
│  │  (1 PB = 1,000 TB = 1,000,000 GB)                              │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami karakteristik Big Data (5V)                               │
│  • Mengenal Hadoop ecosystem                                          │
│  • Memahami Apache Spark dan distributed computing                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Karakteristik Big Data (5V)

```
KARAKTERISTIK BIG DATA: 5V

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │                      ┌─────────────┐                            │   │
│  │                      │   VOLUME    │                            │   │
│  │                      └──────┬──────┘                            │   │
│  │                             │                                   │   │
│  │    ┌──────────┐       ┌─────┴─────┐       ┌──────────┐         │   │
│  │    │ VELOCITY │───────│  5V's of  │───────│  VARIETY │         │   │
│  │    └──────────┘       │ BIG DATA  │       └──────────┘         │   │
│  │                       └─────┬─────┘                             │   │
│  │                             │                                   │   │
│  │    ┌──────────┐       ┌─────┴─────┐                            │   │
│  │    │ VERACITY │───────┤           ├───────┌──────────┐         │   │
│  │    └──────────┘       │           │       │  VALUE   │         │   │
│  │                       └───────────┘       └──────────┘         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  1. VOLUME (Ukuran)                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Jumlah data yang SANGAT BESAR                               │   │
│  │  • Terabytes hingga Petabytes                                  │   │
│  │  • Contoh: Facebook 500+ PB, YouTube 500 jam video/menit      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. VELOCITY (Kecepatan)                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • Kecepatan data DIHASILKAN dan DIPROSES                      │   │
│  │  • Real-time atau near real-time                               │   │
│  │  • Contoh: Stock market, social media feeds, IoT sensors      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. VARIETY (Keragaman)                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • BERBAGAI jenis dan format data                              │   │
│  │  • Structured, Semi-structured, Unstructured                   │   │
│  │  • Contoh: Text, images, video, logs, JSON, sensor data       │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  4. VERACITY (Kebenaran)                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • KUALITAS dan AKURASI data                                   │   │
│  │  • Dealing with uncertainty                                    │   │
│  │  • Contoh: Noise, missing values, inconsistencies             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  5. VALUE (Nilai)                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  • MANFAAT bisnis yang didapat                                 │   │
│  │  • ROI dari big data initiatives                               │   │
│  │  • Contoh: Better decisions, new revenue, cost reduction      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Distributed Computing

```
DISTRIBUTED COMPUTING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MENGAPA DISTRIBUTED?                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Problem: Data terlalu besar untuk 1 mesin                     │   │
│  │  Solution: Bagi data ke BANYAK mesin (cluster)                 │   │
│  │                                                                  │   │
│  │  VERTICAL SCALING         HORIZONTAL SCALING                    │   │
│  │  (Scale Up)               (Scale Out)                           │   │
│  │  ┌─────────────┐          ┌───┐ ┌───┐ ┌───┐                    │   │
│  │  │             │          │ N │ │ N │ │ N │                    │   │
│  │  │    BIG      │    vs    │ o │ │ o │ │ o │                    │   │
│  │  │   SERVER    │          │ d │ │ d │ │ d │                    │   │
│  │  │             │          │ e │ │ e │ │ e │                    │   │
│  │  └─────────────┘          └───┘ └───┘ └───┘                    │   │
│  │                                                                  │   │
│  │  Big Data → Horizontal Scaling (add more commodity servers)    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KONSEP DISTRIBUTED:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DATA PARTITIONING                                              │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │    BIG DATA                                                ││   │
│  │  │  ┌────────────────────────────────────────────────────┐   ││   │
│  │  │  │                100 TB DATA                         │   ││   │
│  │  │  └────────────────────────────────────────────────────┘   ││   │
│  │  │                         │                                  ││   │
│  │  │            ┌────────────┼────────────┐                    ││   │
│  │  │            ▼            ▼            ▼                    ││   │
│  │  │       ┌────────┐   ┌────────┐   ┌────────┐               ││   │
│  │  │       │Node 1  │   │Node 2  │   │Node 3  │               ││   │
│  │  │       │ 33 TB  │   │ 33 TB  │   │ 34 TB  │               ││   │
│  │  │       └────────┘   └────────┘   └────────┘               ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  PARALLEL PROCESSING                                            │   │
│  │  • Proses data secara bersamaan di semua nodes                │   │
│  │  • Hasil digabung (aggregate)                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Hadoop Ecosystem

```
HADOOP ECOSYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU HADOOP?                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Open-source framework untuk DISTRIBUTED STORAGE dan          │   │
│  │   PROCESSING dari big data menggunakan commodity hardware"     │   │
│  │                                                                  │   │
│  │  Dikembangkan oleh: Doug Cutting (Yahoo!, 2006)                │   │
│  │  Berdasarkan: Google File System & MapReduce papers            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HADOOP CORE COMPONENTS:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. HDFS (Hadoop Distributed File System)                      │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Distributed storage system                           │ │   │
│  │     │ • Data dibagi ke blocks (128MB default)               │ │   │
│  │     │ • Replication (3x) untuk fault tolerance              │ │   │
│  │     │                                                        │ │   │
│  │     │  NameNode (Master)                                    │ │   │
│  │     │     ├── DataNode 1 (Slave)                           │ │   │
│  │     │     ├── DataNode 2 (Slave)                           │ │   │
│  │     │     └── DataNode 3 (Slave)                           │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. YARN (Yet Another Resource Negotiator)                     │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Resource management & job scheduling                 │ │   │
│  │     │ • Allocates CPU, memory to applications               │ │   │
│  │     │ • Resource Manager + Node Managers                    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. MAPREDUCE                                                   │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Programming model untuk processing                   │ │   │
│  │     │ • MAP: Process data in parallel                       │ │   │
│  │     │ • REDUCE: Aggregate results                           │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  HADOOP ECOSYSTEM TOOLS:                                                │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Tool          │ Purpose                                      │    │
│  │────────────────┼──────────────────────────────────────────────│    │
│  │  Hive          │ SQL query on Hadoop (HiveQL)                │    │
│  │  Pig           │ High-level scripting (Pig Latin)            │    │
│  │  HBase         │ NoSQL database on HDFS                      │    │
│  │  Sqoop         │ Import/export RDBMS ↔ Hadoop               │    │
│  │  Flume         │ Log collection and aggregation             │    │
│  │  Oozie         │ Workflow scheduling                        │    │
│  │  Zookeeper     │ Coordination service                       │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. MapReduce

```
MAPREDUCE PARADIGM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KONSEP MAPREDUCE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Divide and Conquer approach untuk distributed processing"    │   │
│  │                                                                  │   │
│  │  INPUT → SPLIT → MAP → SHUFFLE → REDUCE → OUTPUT               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH: WORD COUNT                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  INPUT:                                                         │   │
│  │  "Hello World Hello Hadoop World"                              │   │
│  │                                                                  │   │
│  │  STEP 1: SPLIT (bagi ke nodes)                                 │   │
│  │  ┌──────────────────┐    ┌──────────────────┐                  │   │
│  │  │"Hello World Hello"│    │"Hadoop World"    │                  │   │
│  │  └────────┬─────────┘    └────────┬─────────┘                  │   │
│  │           │                        │                            │   │
│  │  STEP 2: MAP (emit key-value pairs)                            │   │
│  │           ▼                        ▼                            │   │
│  │  ┌──────────────────┐    ┌──────────────────┐                  │   │
│  │  │ (Hello, 1)       │    │ (Hadoop, 1)      │                  │   │
│  │  │ (World, 1)       │    │ (World, 1)       │                  │   │
│  │  │ (Hello, 1)       │    └────────┬─────────┘                  │   │
│  │  └────────┬─────────┘             │                            │   │
│  │           │                        │                            │   │
│  │  STEP 3: SHUFFLE (group by key)                                │   │
│  │           └────────────┬───────────┘                            │   │
│  │                        ▼                                        │   │
│  │  ┌────────────────────────────────────────┐                    │   │
│  │  │ Hello  → [1, 1]                        │                    │   │
│  │  │ World  → [1, 1]                        │                    │   │
│  │  │ Hadoop → [1]                           │                    │   │
│  │  └────────────────────┬───────────────────┘                    │   │
│  │                        │                                        │   │
│  │  STEP 4: REDUCE (aggregate)                                    │   │
│  │                        ▼                                        │   │
│  │  ┌────────────────────────────────────────┐                    │   │
│  │  │ Hello  → 2                             │                    │   │
│  │  │ World  → 2                             │                    │   │
│  │  │ Hadoop → 1                             │                    │   │
│  │  └────────────────────────────────────────┘                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Apache Spark

```
APACHE SPARK

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU APACHE SPARK?                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Unified analytics engine untuk BIG DATA processing          │   │
│  │   dengan IN-MEMORY computing"                                  │   │
│  │                                                                  │   │
│  │  Kelebihan vs MapReduce:                                       │   │
│  │  • 100x faster (in-memory)                                    │   │
│  │  • Easier API (Python, Scala, Java, R)                        │   │
│  │  • Unified: Batch + Streaming + ML + Graph                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SPARK COMPONENTS:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                    SPARK CORE                           │   │   │
│  │  │              (RDD, Task Scheduling)                     │   │   │
│  │  └───────────────────────┬─────────────────────────────────┘   │   │
│  │            ┌─────────────┼─────────────┬─────────────┐         │   │
│  │   ┌────────┴───────┐ ┌───┴────┐ ┌──────┴─────┐ ┌─────┴────┐   │   │
│  │   │   SPARK SQL   │ │STREAMING│ │  MLlib     │ │ GraphX   │   │   │
│  │   │  (DataFrames) │ │(Real-  │ │  (Machine  │ │ (Graph   │   │   │
│  │   │               │ │ time)  │ │  Learning) │ │Processing│   │   │
│  │   └───────────────┘ └────────┘ └────────────┘ └──────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SPARK vs MAPREDUCE:                                                    │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspect          │  MapReduce       │  Spark                  │    │
│  │──────────────────┼──────────────────┼─────────────────────────│    │
│  │  Processing      │  Disk-based      │  In-memory              │    │
│  │  Speed           │  Slower          │  100x faster            │    │
│  │  Ease of Use     │  Complex Java    │  Simple APIs            │    │
│  │  Real-time       │  No              │  Yes (Streaming)        │    │
│  │  ML Support      │  Limited         │  MLlib built-in         │    │
│  │  Languages       │  Java            │  Python, Scala, R, Java │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  PYSPARK EXAMPLE:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  from pyspark.sql import SparkSession                          │   │
│  │                                                                  │   │
│  │  # Initialize                                                   │   │
│  │  spark = SparkSession.builder.appName("example").getOrCreate() │   │
│  │                                                                  │   │
│  │  # Read data                                                    │   │
│  │  df = spark.read.csv("large_file.csv", header=True)            │   │
│  │                                                                  │   │
│  │  # Transform                                                    │   │
│  │  result = df.filter(df.age > 18) \                             │   │
│  │              .groupBy("city") \                                 │   │
│  │              .count()                                           │   │
│  │                                                                  │   │
│  │  # Write output                                                 │   │
│  │  result.write.parquet("output/")                               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Data Lake

```
DATA LAKE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA LAKE?                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Centralized repository untuk menyimpan SEMUA data dalam     │   │
│  │   format RAW/NATIVE (structured, semi, unstructured)"         │   │
│  │                                                                  │   │
│  │  Schema-on-Read: Define schema saat membaca, bukan storing    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA WAREHOUSE vs DATA LAKE:                                           │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspect        │  Data Warehouse   │  Data Lake               │    │
│  │────────────────┼───────────────────┼──────────────────────────│    │
│  │  Data Type     │  Structured       │  All types (raw)         │    │
│  │  Schema        │  Schema-on-Write  │  Schema-on-Read          │    │
│  │  Users         │  Business analysts│  Data scientists         │    │
│  │  Processing    │  ETL              │  ELT                     │    │
│  │  Storage Cost  │  Higher           │  Lower                   │    │
│  │  Flexibility   │  Less             │  More                    │    │
│  │  Data Quality  │  Curated          │  Raw                     │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  DATA LAKE ARCHITECTURE:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │         ┌─────────────────────────────────────────────┐        │   │
│  │         │              DATA LAKE                       │        │   │
│  │         │  ┌─────────────────────────────────────────┐│        │   │
│  │  INGEST │  │ RAW ZONE (Landing)                      ││        │   │
│  │    ▼    │  │ Original data, no transformation       ││        │   │
│  │  ──────►│  ├─────────────────────────────────────────┤│ CONSUME│   │
│  │         │  │ PROCESSED ZONE (Curated)                ││   ▼    │   │
│  │         │  │ Cleaned, transformed, enriched         ││──────► │   │
│  │         │  ├─────────────────────────────────────────┤│        │   │
│  │         │  │ CONSUMPTION ZONE (Trusted)              ││        │   │
│  │         │  │ Ready for analytics, ML                ││        │   │
│  │         │  └─────────────────────────────────────────┘│        │   │
│  │         └─────────────────────────────────────────────┘        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CLOUD DATA LAKE PLATFORMS:                                             │
│  • AWS: S3 + Glue + Athena                                            │
│  • Azure: ADLS + Databricks                                           │
│  • GCP: Cloud Storage + BigQuery                                      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Big Data Use Cases

```
BIG DATA USE CASES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  INDUSTRY APPLICATIONS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. E-COMMERCE (Amazon, Tokopedia)                              │   │
│  │     • Recommendation engines                                   │   │
│  │     • Real-time pricing                                        │   │
│  │     • Customer behavior analysis                               │   │
│  │                                                                  │   │
│  │  2. FINANCE (Banks, Insurance)                                  │   │
│  │     • Fraud detection (real-time)                             │   │
│  │     • Risk assessment                                          │   │
│  │     • Algorithmic trading                                      │   │
│  │                                                                  │   │
│  │  3. HEALTHCARE                                                  │   │
│  │     • Disease prediction                                       │   │
│  │     • Drug discovery                                           │   │
│  │     • Patient monitoring (IoT)                                 │   │
│  │                                                                  │   │
│  │  4. SOCIAL MEDIA (Facebook, Twitter)                            │   │
│  │     • Sentiment analysis                                       │   │
│  │     • Content personalization                                  │   │
│  │     • Trending topics                                          │   │
│  │                                                                  │   │
│  │  5. TRANSPORTATION (Gojek, Grab)                                │   │
│  │     • Route optimization                                       │   │
│  │     • Surge pricing                                            │   │
│  │     • ETA prediction                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Rangkuman

```
RANGKUMAN

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  BIG DATA:                                                              │
│  • Data terlalu besar untuk metode tradisional                        │
│  • 5V: Volume, Velocity, Variety, Veracity, Value                     │
│                                                                         │
│  DISTRIBUTED COMPUTING:                                                 │
│  • Scale Out (horizontal) vs Scale Up (vertical)                      │
│  • Data partitioning + Parallel processing                            │
│                                                                         │
│  HADOOP:                                                                │
│  • HDFS: Distributed storage                                          │
│  • YARN: Resource management                                          │
│  • MapReduce: Processing paradigm                                     │
│                                                                         │
│  MAPREDUCE:                                                             │
│  • Split → Map → Shuffle → Reduce                                    │
│  • Divide and conquer approach                                        │
│                                                                         │
│  APACHE SPARK:                                                          │
│  • In-memory processing (100x faster)                                 │
│  • Unified: SQL, Streaming, ML, Graph                                 │
│  • APIs: Python, Scala, Java, R                                       │
│                                                                         │
│  DATA LAKE:                                                             │
│  • Raw data storage (all formats)                                     │
│  • Schema-on-Read                                                     │
│  • Zones: Raw → Processed → Consumption                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Jelaskan 5V dari Big Data dan berikan contoh masing-masing!

2. Apa perbedaan Vertical Scaling dan Horizontal Scaling?

3. Jelaskan komponen utama Hadoop (HDFS, YARN, MapReduce)!

4. Jelaskan proses MapReduce untuk menghitung average salary per department!

5. Apa kelebihan Apache Spark dibanding MapReduce?

6. Apa perbedaan Data Warehouse dan Data Lake?

7. Sebutkan 3 use case Big Data di industri yang berbeda!
```

---

## 11. Referensi

1. White, T. - Hadoop: The Definitive Guide
2. Karau, H. - Learning Spark
3. Apache Spark Documentation
4. Databricks Documentation

---

## 12. Topik Selanjutnya

**Data Security**
- Data Privacy & Protection
- Access Control
- Encryption
