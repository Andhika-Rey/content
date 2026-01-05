# Data Warehouse
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Manajemen Data
**Code:** 01102
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** data warehouse, dimensional modeling, star schema, snowflake, OLAP, fact table, dimension

---

## 1. Pendahuluan

```
DATA WAREHOUSE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA WAREHOUSE?                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Sistem yang MENGUMPULKAN dan MENYIMPAN data dari berbagai    │   │
│  │   sumber untuk mendukung ANALISIS dan PELAPORAN bisnis"        │   │
│  │                                                                  │   │
│  │  Definisi Bill Inmon (Father of Data Warehouse):               │   │
│  │  "Subject-oriented, Integrated, Time-variant, Non-volatile     │   │
│  │   collection of data to support management decisions"          │   │
│  │                                                                  │   │
│  │  ┌─────────┐                           ┌─────────────────────┐ │   │
│  │  │  CRM    │──┐                        │                     │ │   │
│  │  └─────────┘  │      ┌───────────┐     │  ┌───────────────┐  │ │   │
│  │  ┌─────────┐  ├─ETL─►│   DATA    │────►│  │   Reports     │  │ │   │
│  │  │  ERP    │──┤      │ WAREHOUSE │     │  │   Dashboards  │  │ │   │
│  │  └─────────┘  │      └───────────┘     │  │   Analytics   │  │ │   │
│  │  ┌─────────┐  │                        │  └───────────────┘  │ │   │
│  │  │  Sales  │──┘                        └─────────────────────┘ │   │
│  │  └─────────┘                                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep dan karakteristik data warehouse                   │
│  • Menguasai dimensional modeling                                     │
│  • Memahami Star Schema dan Snowflake Schema                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Karakteristik Data Warehouse

```
KARAKTERISTIK DATA WAREHOUSE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  4 KARAKTERISTIK UTAMA (Bill Inmon):                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. SUBJECT-ORIENTED                                            │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Diorganisir berdasarkan SUBJEK bisnis utama         │ │   │
│  │     │ • Bukan berdasarkan aplikasi atau proses              │ │   │
│  │     │ • Contoh: Customer, Product, Sales, Inventory         │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. INTEGRATED                                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Data dari BERBAGAI sumber digabung                  │ │   │
│  │     │ • Format, naming, struktur di-STANDARDISASI           │ │   │
│  │     │ • Contoh: "M/F" dan "Male/Female" → unified format    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. TIME-VARIANT                                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Data historis DISIMPAN (5-10 tahun)                 │ │   │
│  │     │ • Setiap record punya TIME element                    │ │   │
│  │     │ • Memungkinkan analisis TREND                         │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. NON-VOLATILE                                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Data TIDAK berubah setelah di-load                  │ │   │
│  │     │ • Hanya operasi LOAD dan READ                         │ │   │
│  │     │ • Tidak ada UPDATE/DELETE seperti OLTP                │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OLTP vs OLAP:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek          │  OLTP              │  OLAP (Warehouse)     │    │
│  │─────────────────┼────────────────────┼───────────────────────│    │
│  │  Purpose        │  Daily operations  │  Analysis & Reports   │    │
│  │  Data           │  Current           │  Historical           │    │
│  │  Operations     │  INSERT/UPDATE     │  SELECT (read-heavy)  │    │
│  │  Users          │  Clerks, staff     │  Analysts, managers   │    │
│  │  Query          │  Simple, specific  │  Complex, aggregate   │    │
│  │  Design         │  Normalized (3NF)  │  Denormalized         │    │
│  │  Response       │  Milliseconds      │  Seconds to minutes   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Data Warehouse Architecture

```
DATA WAREHOUSE ARCHITECTURE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ARSITEKTUR TIPIKAL:                                                    │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DATA SOURCES        ETL           DW LAYERS         CONSUMERS  │   │
│  │  ────────────      ──────        ──────────────      ─────────  │   │
│  │  ┌─────────┐                    ┌──────────────┐                │   │
│  │  │   ERP   │──┐               ┌─┤  STAGING     │                │   │
│  │  └─────────┘  │    ┌──────┐   │ │  (Raw data)  │                │   │
│  │  ┌─────────┐  ├───►│ ETL  │───┤ └──────────────┘    ┌────────┐ │   │
│  │  │   CRM   │──┤    │      │   │ ┌──────────────┐    │  BI    │ │   │
│  │  └─────────┘  │    └──────┘   ├─┤    DW        ├───►│Reports │ │   │
│  │  ┌─────────┐  │               │ │ (Integrated) │    │Dashboard│ │   │
│  │  │  Files  │──┘               │ └──────────────┘    └────────┘ │   │
│  │  └─────────┘                  │ ┌──────────────┐    ┌────────┐ │   │
│  │                               └─┤  DATA MARTS  ├───►│  ML/AI │ │   │
│  │                                 │ (Department) │    └────────┘ │   │
│  │                                 └──────────────┘                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  LAYERS:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. STAGING LAYER (Raw)                                         │   │
│  │     • Temporary storage for extracted data                     │   │
│  │     • Data as-is from sources                                  │   │
│  │                                                                  │   │
│  │  2. DATA WAREHOUSE LAYER (Integrated)                          │   │
│  │     • Cleansed, transformed, integrated data                   │   │
│  │     • Enterprise-wide view                                     │   │
│  │                                                                  │   │
│  │  3. DATA MART LAYER (Departmental)                             │   │
│  │     • Subset of DW for specific department/use case           │   │
│  │     • Sales Mart, Finance Mart, Marketing Mart                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Dimensional Modeling

```
DIMENSIONAL MODELING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DIMENSIONAL MODELING?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Teknik desain database untuk DATA WAREHOUSE yang             │   │
│  │   dioptimalkan untuk QUERY dan PELAPORAN"                      │   │
│  │                                                                  │   │
│  │  Dikembangkan oleh: Ralph Kimball                              │   │
│  │                                                                  │   │
│  │  Komponen:                                                      │   │
│  │  • FACT TABLE     : Metrics, measures (numbers)               │   │
│  │  • DIMENSION TABLE: Context, descriptive attributes           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  FACT TABLE vs DIMENSION TABLE:                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  FACT TABLE (Tabel Fakta)                                      │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • Berisi MEASURES/METRICS (angka yang diukur)             ││   │
│  │  │ • Contoh: sales_amount, quantity, revenue                 ││   │
│  │  │ • Berelasi ke banyak dimension tables (FK)                ││   │
│  │  │ • Biasanya BESAR (jutaan/milyaran rows)                   ││   │
│  │  │                                                            ││   │
│  │  │  ┌─────────────────────────────────────────────────────┐  ││   │
│  │  │  │               FACT_SALES                            │  ││   │
│  │  │  ├─────────────────────────────────────────────────────┤  ││   │
│  │  │  │ date_key (FK) │ product_key (FK) │ customer_key(FK)│  ││   │
│  │  │  │ store_key(FK) │ quantity         │ unit_price      │  ││   │
│  │  │  │ total_amount  │ discount         │ profit          │  ││   │
│  │  │  └─────────────────────────────────────────────────────┘  ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  DIMENSION TABLE (Tabel Dimensi)                                │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • Berisi ATRIBUT deskriptif (context)                     ││   │
│  │  │ • Contoh: product_name, customer_name, city              ││   │
│  │  │ • Biasanya KECIL (ratusan/ribuan rows)                   ││   │
│  │  │                                                            ││   │
│  │  │  ┌──────────────────────────────────────────────────────┐ ││   │
│  │  │  │            DIM_PRODUCT                               │ ││   │
│  │  │  ├──────────────────────────────────────────────────────┤ ││   │
│  │  │  │ product_key (PK) │ product_name │ category          │ ││   │
│  │  │  │ brand            │ color        │ size              │ ││   │
│  │  │  └──────────────────────────────────────────────────────┘ ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Star Schema

```
STAR SCHEMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU STAR SCHEMA?                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Struktur database dengan SATU fact table di tengah           │   │
│  │   yang terhubung ke BEBERAPA dimension tables"                 │   │
│  │                                                                  │   │
│  │  Dinamakan STAR karena bentuknya seperti bintang               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH STAR SCHEMA - RETAIL SALES:                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │              ┌─────────────┐                                    │   │
│  │              │  DIM_DATE   │                                    │   │
│  │              ├─────────────┤                                    │   │
│  │              │ date_key    │                                    │   │
│  │              │ date        │                                    │   │
│  │              │ month       │                                    │   │
│  │              │ quarter     │                                    │   │
│  │              │ year        │                                    │   │
│  │              └──────┬──────┘                                    │   │
│  │                     │                                           │   │
│  │  ┌─────────────┐    │    ┌─────────────┐                       │   │
│  │  │DIM_PRODUCT  │    │    │DIM_CUSTOMER │                       │   │
│  │  ├─────────────┤    │    ├─────────────┤                       │   │
│  │  │ product_key │────┼────│ customer_key│                       │   │
│  │  │ name        │    │    │ name        │                       │   │
│  │  │ category    │  ┌─┴──┐ │ city        │                       │   │
│  │  │ brand       │  │FACT│ │ segment     │                       │   │
│  │  └─────────────┘  │SALE│ └─────────────┘                       │   │
│  │                   │    │                                        │   │
│  │              ┌────┴────┐                                        │   │
│  │              │quantity │                                        │   │
│  │              │revenue  │                                        │   │
│  │              │discount │                                        │   │
│  │              │profit   │                                        │   │
│  │              └────┬────┘                                        │   │
│  │                   │                                             │   │
│  │              ┌────┴────────┐                                    │   │
│  │              │  DIM_STORE  │                                    │   │
│  │              ├─────────────┤                                    │   │
│  │              │ store_key   │                                    │   │
│  │              │ store_name  │                                    │   │
│  │              │ city        │                                    │   │
│  │              │ region      │                                    │   │
│  │              └─────────────┘                                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KEUNTUNGAN STAR SCHEMA:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Simple to understand and navigate                          │   │
│  │  ✓ Fast query performance (fewer JOINs)                       │   │
│  │  ✓ Easy for BI tools to work with                             │   │
│  │  ✓ Denormalized for read optimization                         │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Snowflake Schema

```
SNOWFLAKE SCHEMA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SNOWFLAKE SCHEMA?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Star schema dimana DIMENSION tables di-NORMALIZE             │   │
│  │   menjadi beberapa tabel yang lebih kecil"                     │   │
│  │                                                                  │   │
│  │  Dinamakan SNOWFLAKE karena bentuknya seperti kristal salju   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH SNOWFLAKE:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌──────────┐                                                   │   │
│  │  │ CATEGORY │                                                   │   │
│  │  └────┬─────┘                                                   │   │
│  │       │                                                          │   │
│  │  ┌────┴───────┐    ┌────────────┐    ┌────────────┐            │   │
│  │  │DIM_PRODUCT │────│            │────│DIM_CUSTOMER│            │   │
│  │  └────────────┘    │  FACT_SALE │    └─────┬──────┘            │   │
│  │                    │            │          │                    │   │
│  │  ┌────────────┐    └────────────┘    ┌─────┴──────┐            │   │
│  │  │DIM_DATE    │                      │   CITY     │            │   │
│  │  └────┬───────┘                      └─────┬──────┘            │   │
│  │       │                                    │                    │   │
│  │  ┌────┴───────┐                      ┌─────┴──────┐            │   │
│  │  │   MONTH    │                      │  REGION    │            │   │
│  │  └────────────┘                      └────────────┘            │   │
│  │                                                                  │   │
│  │  Dimension tables dipecah (normalized)                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  STAR vs SNOWFLAKE:                                                     │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek          │  Star              │  Snowflake            │    │
│  │─────────────────┼────────────────────┼───────────────────────│    │
│  │  Normalization  │  Denormalized      │  Normalized           │    │
│  │  JOINs          │  Fewer             │  More                 │    │
│  │  Query Speed    │  Faster            │  Slower               │    │
│  │  Storage        │  More (redundant)  │  Less                 │    │
│  │  Complexity     │  Simple            │  Complex              │    │
│  │  Maintenance    │  Harder (update)   │  Easier               │    │
│  │  Recommendation │  Most common       │  Space-constrained    │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Slowly Changing Dimensions (SCD)

```
SLOWLY CHANGING DIMENSIONS (SCD)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU SCD?                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Teknik untuk menangani PERUBAHAN data dalam DIMENSION table" │   │
│  │                                                                  │   │
│  │  Contoh: Customer pindah alamat, Product berganti kategori    │   │
│  │  Bagaimana menyimpan ini di data warehouse?                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TIPE SCD:                                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SCD TYPE 1 (Overwrite)                                        │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • REPLACE nilai lama dengan nilai baru                    ││   │
│  │  │ • Tidak menyimpan history                                 ││   │
│  │  │                                                            ││   │
│  │  │ BEFORE: John, Jakarta                                     ││   │
│  │  │ AFTER:  John, Bandung  (Jakarta hilang)                   ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  SCD TYPE 2 (Add New Row)                                      │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • TAMBAH row baru untuk setiap perubahan                  ││   │
│  │  │ • Simpan FULL HISTORY                                     ││   │
│  │  │                                                            ││   │
│  │  │ ┌────┬──────┬────────┬───────────┬───────────┬────────┐  ││   │
│  │  │ │ id │ name │  city  │ start_date│  end_date │current │  ││   │
│  │  │ ├────┼──────┼────────┼───────────┼───────────┼────────┤  ││   │
│  │  │ │ 1  │ John │Jakarta │ 2020-01-01│ 2023-05-31│   N    │  ││   │
│  │  │ │ 1  │ John │Bandung │ 2023-06-01│ 9999-12-31│   Y    │  ││   │
│  │  │ └────┴──────┴────────┴───────────┴───────────┴────────┘  ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  │  SCD TYPE 3 (Add New Column)                                   │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │ • TAMBAH kolom untuk nilai sebelumnya                     ││   │
│  │  │ • Hanya simpan 1 versi sebelumnya                        ││   │
│  │  │                                                            ││   │
│  │  │ ┌────┬──────┬─────────────┬──────────────┐                ││   │
│  │  │ │ id │ name │current_city │ previous_city│                ││   │
│  │  │ ├────┼──────┼─────────────┼──────────────┤                ││   │
│  │  │ │ 1  │ John │  Bandung    │   Jakarta    │                ││   │
│  │  │ └────┴──────┴─────────────┴──────────────┘                ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Modern Data Warehouse

```
MODERN DATA WAREHOUSE (Cloud)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CLOUD DATA WAREHOUSE PLATFORMS:                                        │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Platform         │ Provider  │ Key Features                  │    │
│  │───────────────────┼───────────┼───────────────────────────────│    │
│  │  Snowflake        │ Multi     │ Separation compute/storage   │    │
│  │  BigQuery         │ Google    │ Serverless, ML built-in      │    │
│  │  Redshift         │ AWS       │ Columnar, scalable           │    │
│  │  Azure Synapse    │ Microsoft │ Integrated analytics         │    │
│  │  Databricks       │ Multi     │ Lakehouse, Apache Spark      │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  DATA LAKEHOUSE:                                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Kombinasi DATA LAKE + DATA WAREHOUSE"                         │   │
│  │                                                                  │   │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────────────┐ │   │
│  │  │  Data Lake  │ +  │  Warehouse  │ =  │    DATA LAKEHOUSE   │ │   │
│  │  │ (Raw, cheap)│    │(ACID, perf) │    │  (Best of both)     │ │   │
│  │  └─────────────┘    └─────────────┘    └─────────────────────┘ │   │
│  │                                                                  │   │
│  │  Features:                                                       │   │
│  │  • Store raw and processed data                                │   │
│  │  • ACID transactions on data lake                              │   │
│  │  • Schema enforcement                                          │   │
│  │  • BI and ML from same data                                    │   │
│  │                                                                  │   │
│  │  Technologies: Delta Lake, Apache Iceberg, Apache Hudi        │   │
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
│  DATA WAREHOUSE:                                                        │
│  • Sistem untuk analisis dan pelaporan                                │
│  • 4 Karakteristik: Subject-oriented, Integrated, Time-variant,      │
│    Non-volatile                                                        │
│                                                                         │
│  OLTP vs OLAP:                                                          │
│  • OLTP: Operasional, current data, simple queries                   │
│  • OLAP: Analytical, historical, complex queries                     │
│                                                                         │
│  DIMENSIONAL MODELING:                                                  │
│  • Fact Table: Measures (numbers, metrics)                           │
│  • Dimension Table: Context (descriptive attributes)                 │
│                                                                         │
│  SCHEMAS:                                                               │
│  • Star Schema: Denormalized, faster queries                         │
│  • Snowflake Schema: Normalized, less storage                        │
│                                                                         │
│  SCD (Slowly Changing Dimensions):                                      │
│  • Type 1: Overwrite (no history)                                    │
│  • Type 2: Add row (full history)                                    │
│  • Type 3: Add column (limited history)                              │
│                                                                         │
│  MODERN DW:                                                             │
│  • Cloud: Snowflake, BigQuery, Redshift                              │
│  • Lakehouse: Delta Lake, Iceberg                                    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Jelaskan 4 karakteristik Data Warehouse menurut Bill Inmon!

2. Apa perbedaan OLTP dan OLAP? Berikan contoh masing-masing!

3. Jelaskan perbedaan Fact Table dan Dimension Table!

4. Desain Star Schema untuk sistem reservasi hotel dengan:
   - Fact: Reservasi (jumlah malam, total harga)
   - Dimensions: Guest, Room, Date, Hotel

5. Apa perbedaan Star Schema dan Snowflake Schema?

6. Jelaskan SCD Type 1, 2, dan 3! Kapan menggunakan masing-masing?

7. Apa itu Data Lakehouse? Apa bedanya dengan Data Lake dan Data Warehouse?
```

---

## 11. Referensi

1. Kimball, R. - The Data Warehouse Toolkit
2. Inmon, W.H. - Building the Data Warehouse
3. Snowflake Documentation
4. Google BigQuery Documentation

---

## 12. Topik Selanjutnya

**Big Data**
- Big Data Concepts (3V/5V)
- Hadoop Ecosystem
- Apache Spark
