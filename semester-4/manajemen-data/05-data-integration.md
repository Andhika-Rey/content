# Data Integration (ETL)
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Manajemen Data
**Code:** 01102
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** ETL, data integration, data pipeline, extract, transform, load, CDC

---

## 1. Pendahuluan

```
DATA INTEGRATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA INTEGRATION?                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Proses MENGGABUNGKAN data dari berbagai SUMBER ke dalam      │   │
│  │   satu VIEW atau SISTEM yang terpadu"                          │   │
│  │                                                                  │   │
│  │  ┌──────────┐                                                   │   │
│  │  │   CRM    │──┐                                                │   │
│  │  └──────────┘  │      ┌─────────────────┐    ┌──────────────┐  │   │
│  │  ┌──────────┐  │      │                 │    │   Unified    │  │   │
│  │  │   ERP    │──┼────► │  INTEGRATION    │───►│   Data View  │  │   │
│  │  └──────────┘  │      │                 │    │              │  │   │
│  │  ┌──────────┐  │      └─────────────────┘    └──────────────┘  │   │
│  │  │   Web    │──┘                                                │   │
│  │  └──────────┘                                                   │   │
│  │                                                                  │   │
│  │  Mengapa Data Integration Penting:                              │   │
│  │  ✓ Single source of truth                                     │   │
│  │  ✓ Better decision making                                     │   │
│  │  ✓ Eliminate data silos                                       │   │
│  │  ✓ Improved operational efficiency                            │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep ETL dan data integration                           │
│  • Mengenal teknik-teknik data integration                            │
│  • Memahami data pipeline dan best practices                          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Konsep ETL

```
ETL: EXTRACT, TRANSFORM, LOAD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU ETL?                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │   SOURCES              ETL PROCESS              TARGET          │   │
│  │  ┌────────┐                                    ┌────────────┐   │   │
│  │  │Database│──┐      ┌───────────────────┐      │            │   │   │
│  │  └────────┘  │      │                   │      │   DATA     │   │   │
│  │  ┌────────┐  │ E    │    T              │  L   │ WAREHOUSE  │   │   │
│  │  │  API   │──┼─────►│                   ├─────►│   atau     │   │   │
│  │  └────────┘  │      │                   │      │ DATA LAKE  │   │   │
│  │  ┌────────┐  │      └───────────────────┘      │            │   │   │
│  │  │  File  │──┘                                 └────────────┘   │   │
│  │  └────────┘                                                     │   │
│  │                                                                  │   │
│  │  E = EXTRACT  : Ambil data dari sources                        │   │
│  │  T = TRANSFORM: Ubah format, clean, validate                   │   │
│  │  L = LOAD     : Simpan ke destination                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  1. EXTRACT                                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Sumber Data:                                                   │   │
│  │  • Databases (SQL/NoSQL)                                       │   │
│  │  • Files (CSV, JSON, XML, Excel)                               │   │
│  │  • APIs (REST, SOAP)                                           │   │
│  │  • Applications (ERP, CRM)                                     │   │
│  │  • Streaming (Kafka, IoT)                                      │   │
│  │                                                                  │   │
│  │  Extraction Types:                                              │   │
│  │  • Full Extraction: Semua data setiap kali                    │   │
│  │  • Incremental: Hanya data yang berubah                       │   │
│  │  • CDC (Change Data Capture): Real-time changes               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. TRANSFORM                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Common Transformations:                                        │   │
│  │  • Data Cleaning    : Handle NULL, duplicates, typos          │   │
│  │  • Data Validation  : Check constraints, format               │   │
│  │  • Data Conversion  : Type casting, encoding                  │   │
│  │  • Standardization  : Consistent format (date, phone)         │   │
│  │  • Aggregation      : SUM, AVG, COUNT                         │   │
│  │  • Enrichment       : Add derived/calculated fields           │   │
│  │  • Joining          : Combine from multiple sources           │   │
│  │  • Filtering        : Remove irrelevant data                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. LOAD                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Load Types:                                                    │   │
│  │  • Full Load     : Replace all data                           │   │
│  │  • Incremental   : Append/Update only changes                 │   │
│  │  • Upsert        : Insert or Update if exists                 │   │
│  │                                                                  │   │
│  │  Destinations:                                                  │   │
│  │  • Data Warehouse (Snowflake, BigQuery)                       │   │
│  │  • Data Lake (S3, ADLS)                                        │   │
│  │  • Database (PostgreSQL, MySQL)                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. ETL vs ELT

```
ETL vs ELT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ETL (Extract, Transform, Load):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Source ──► Extract ──► Transform ──► Load ──► Target          │   │
│  │                            ↑                                    │   │
│  │                    (Transformation                              │   │
│  │                     di staging area)                            │   │
│  │                                                                  │   │
│  │  • Transform SEBELUM load ke destination                       │   │
│  │  • Processing di ETL server (terpisah)                         │   │
│  │  • Cocok untuk: On-premise, structured data                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ELT (Extract, Load, Transform):                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Source ──► Extract ──► Load ──► Transform ──► Ready           │   │
│  │                                      ↑                          │   │
│  │                              (Transform di                      │   │
│  │                               data warehouse)                   │   │
│  │                                                                  │   │
│  │  • Load DULU raw data, transform di destination               │   │
│  │  • Leverage cloud warehouse power (BigQuery, Snowflake)       │   │
│  │  • Cocok untuk: Cloud, big data, data lake                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERBANDINGAN:                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Aspek           │  ETL               │  ELT                  │    │
│  │──────────────────┼────────────────────┼───────────────────────│    │
│  │  Transform       │  Before load       │  After load           │    │
│  │  Processing      │  ETL server        │  Target system        │    │
│  │  Data Volume     │  Moderate          │  Very large           │    │
│  │  Speed           │  Slower            │  Faster (parallel)    │    │
│  │  Flexibility     │  Less flexible     │  More flexible        │    │
│  │  Cost            │  Infrastructure    │  Compute on demand    │    │
│  │  Best for        │  On-premise        │  Cloud                │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Data Pipeline

```
DATA PIPELINE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA PIPELINE?                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Serangkaian PROSES yang memindahkan data dari source ke     │   │
│  │   destination dengan TRANSFORMASI di sepanjang jalan"          │   │
│  │                                                                  │   │
│  │  ETL = Satu pipeline sederhana                                 │   │
│  │  Data Pipeline = Bisa lebih kompleks dengan banyak steps      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  KOMPONEN DATA PIPELINE:                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────┐    ┌───────┐    ┌───────┐    ┌───────┐    ┌───────┐│   │
│  │  │SOURCE │───►│INGEST │───►│PROCESS│───►│ STORE │───►│CONSUME││   │
│  │  └───────┘    └───────┘    └───────┘    └───────┘    └───────┘│   │
│  │                                                                  │   │
│  │  1. Source   : Database, APIs, Files, Streaming               │   │
│  │  2. Ingest   : Collect dan staging data                       │   │
│  │  3. Process  : Transform, clean, validate                     │   │
│  │  4. Store    : Data warehouse, lake, database                 │   │
│  │  5. Consume  : BI, Reports, ML, Applications                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  JENIS DATA PIPELINE:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. BATCH PIPELINE                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Proses data dalam interval (hourly, daily)          │ │   │
│  │     │ • Contoh: Daily sales report                          │ │   │
│  │     │ • Tools: Apache Spark, AWS Glue                       │ │   │
│  │     │                                                        │ │   │
│  │     │ Schedule: ┌──┐ ┌──┐ ┌──┐                              │ │   │
│  │     │           │1h│ │1h│ │1h│ ──► Process                  │ │   │
│  │     │           └──┘ └──┘ └──┘                              │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. STREAMING PIPELINE                                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Proses data real-time saat tiba                     │ │   │
│  │     │ • Contoh: Fraud detection, live dashboard             │ │   │
│  │     │ • Tools: Apache Kafka, Flink, Kinesis                 │ │   │
│  │     │                                                        │ │   │
│  │     │ Stream: ─────────────────────► Process continuously   │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Change Data Capture (CDC)

```
CHANGE DATA CAPTURE (CDC)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU CDC?                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Teknik untuk mendeteksi dan CAPTURE PERUBAHAN data          │   │
│  │   (INSERT, UPDATE, DELETE) secara real-time"                   │   │
│  │                                                                  │   │
│  │  ┌──────────────┐      CDC      ┌──────────────┐               │   │
│  │  │   SOURCE     │──────────────►│  DESTINATION │               │   │
│  │  │   DATABASE   │  (changes)    │              │               │   │
│  │  └──────────────┘               └──────────────┘               │   │
│  │                                                                  │   │
│  │  Hanya sync PERUBAHAN, bukan full data (efisien!)             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  METODE CDC:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. TIMESTAMP-BASED                                             │   │
│  │     • Check kolom updated_at, modified_date                   │   │
│  │     • SELECT * WHERE updated_at > last_sync                   │   │
│  │     • Pro: Simple | Con: Can't detect deletes                 │   │
│  │                                                                  │   │
│  │  2. TRIGGER-BASED                                               │   │
│  │     • Database triggers log changes to audit table            │   │
│  │     • Pro: Accurate | Con: Performance overhead               │   │
│  │                                                                  │   │
│  │  3. LOG-BASED                                                   │   │
│  │     • Read database transaction logs (binlog, WAL)            │   │
│  │     • Pro: Real-time, no overhead | Con: Complex setup        │   │
│  │     • Tools: Debezium, Maxwell                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CDC DENGAN DEBEZIUM:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌────────┐    ┌──────────┐    ┌───────┐    ┌────────────┐    │   │
│  │  │ MySQL  │───►│ Debezium │───►│ Kafka │───►│ Consumer   │    │   │
│  │  │ (binlog)│    │          │    │       │    │ (DW/App)   │    │   │
│  │  └────────┘    └──────────┘    └───────┘    └────────────┘    │   │
│  │                                                                  │   │
│  │  Debezium reads MySQL binlog → Publish ke Kafka → Consume     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Data Integration Patterns

```
DATA INTEGRATION PATTERNS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. POINT-TO-POINT                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    ┌───┐     ┌───┐                                             │   │
│  │    │ A │────►│ B │    Direct connection antar sistem          │   │
│  │    └───┘     └───┘                                             │   │
│  │      │         │      Pro: Simple untuk 2 sistem              │   │
│  │      └────┬────┘      Con: Spaghetti jika banyak sistem       │   │
│  │           ▼                                                     │   │
│  │         ┌───┐                                                   │   │
│  │         │ C │                                                   │   │
│  │         └───┘                                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. HUB-AND-SPOKE (Centralized)                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │        ┌───┐       ┌───┐                                       │   │
│  │        │ A │       │ B │                                       │   │
│  │        └─┬─┘       └─┬─┘                                       │   │
│  │          │   ┌───┐   │      Central hub untuk integrasi       │   │
│  │          └──►│HUB│◄──┘      Pro: Manageable, central control  │   │
│  │          ┌──►│   │◄──┐      Con: Single point of failure      │   │
│  │          │   └───┘   │                                         │   │
│  │        ┌─┴─┐       ┌─┴─┐                                       │   │
│  │        │ C │       │ D │                                       │   │
│  │        └───┘       └───┘                                       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. PUBLISH-SUBSCRIBE (Event-Driven)                                    │   
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  Publishers       Message Broker       Subscribers             │   │
│  │   ┌───┐          ┌─────────────┐         ┌───┐                 │   │
│  │   │ A │─publish─►│    KAFKA    │─subscribe│ X │                 │   │
│  │   └───┘          │   / MQ      │         └───┘                 │   │
│  │   ┌───┐          │             │         ┌───┐                 │   │
│  │   │ B │─publish─►│  (Topics)   │─subscribe│ Y │                 │   │
│  │   └───┘          └─────────────┘         └───┘                 │   │
│  │                                                                  │   │
│  │  Pro: Decoupled, scalable                                      │   │
│  │  Con: Eventual consistency, complexity                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Data Integration Tools

```
DATA INTEGRATION TOOLS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  OPEN-SOURCE TOOLS:                                                     │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Tool           │ Type        │ Best For                      │    │
│  │─────────────────┼─────────────┼───────────────────────────────│    │
│  │  Apache Airflow │ Orchestrator│ Workflow scheduling           │    │
│  │  Apache Spark   │ Processing  │ Big data batch processing    │    │
│  │  Apache Kafka   │ Streaming   │ Real-time data streaming     │    │
│  │  Apache NiFi    │ ETL         │ Visual data flow             │    │
│  │  dbt            │ Transform   │ SQL transformations          │    │
│  │  Debezium       │ CDC         │ Change data capture          │    │
│  │  Airbyte        │ ETL         │ Data connectors              │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  CLOUD/COMMERCIAL TOOLS:                                                │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Tool           │ Platform    │ Best For                      │    │
│  │─────────────────┼─────────────┼───────────────────────────────│    │
│  │  AWS Glue       │ AWS         │ Serverless ETL               │    │
│  │  Azure Data F.  │ Azure       │ Enterprise ETL               │    │
│  │  GCP Dataflow   │ GCP         │ Streaming/Batch              │    │
│  │  Fivetran       │ Cloud       │ Automated ELT connectors     │    │
│  │  Talend         │ Enterprise  │ Full integration suite       │    │
│  │  Informatica    │ Enterprise  │ Enterprise data management   │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  PYTHON EXAMPLE (Simple ETL):                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  import pandas as pd                                            │   │
│  │  from sqlalchemy import create_engine                          │   │
│  │                                                                  │   │
│  │  # EXTRACT                                                      │   │
│  │  source_engine = create_engine('mysql://source_db')            │   │
│  │  df = pd.read_sql('SELECT * FROM orders', source_engine)       │   │
│  │                                                                  │   │
│  │  # TRANSFORM                                                    │   │
│  │  df['total'] = df['quantity'] * df['price']                   │   │
│  │  df = df.dropna()                                               │   │
│  │  df['date'] = pd.to_datetime(df['date'])                       │   │
│  │                                                                  │   │
│  │  # LOAD                                                         │   │
│  │  target_engine = create_engine('postgresql://target_db')       │   │
│  │  df.to_sql('orders_clean', target_engine, if_exists='append')  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Best Practices

```
ETL BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATA QUALITY:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Validate data at every stage                               │   │
│  │  ✓ Implement data quality checks (null, format, range)        │   │
│  │  ✓ Handle errors gracefully (log, retry, alert)              │   │
│  │  ✓ Document data lineage                                      │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PERFORMANCE:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Use incremental loads (not full every time)                │   │
│  │  ✓ Parallelize when possible                                  │   │
│  │  ✓ Partition large tables                                     │   │
│  │  ✓ Schedule during off-peak hours                             │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RELIABILITY:                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Idempotent operations (re-runnable safely)                 │   │
│  │  ✓ Implement checkpoints                                      │   │
│  │  ✓ Monitor and alert on failures                              │   │
│  │  ✓ Keep audit logs                                            │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  MAINTAINABILITY:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  ✓ Modular design (reusable components)                       │   │
│  │  ✓ Version control your pipelines                             │   │
│  │  ✓ Document transformations                                   │   │
│  │  ✓ Test with sample data                                      │   │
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
│  DATA INTEGRATION:                                                      │
│  • Menggabungkan data dari berbagai sumber                            │
│  • Single source of truth                                             │
│                                                                         │
│  ETL:                                                                   │
│  • Extract: Ambil dari sources                                        │
│  • Transform: Clean, validate, enrich                                 │
│  • Load: Simpan ke destination                                        │
│                                                                         │
│  ETL vs ELT:                                                            │
│  • ETL: Transform before load (on-premise)                           │
│  • ELT: Load then transform (cloud, big data)                        │
│                                                                         │
│  DATA PIPELINE:                                                         │
│  • Batch: Scheduled intervals                                         │
│  • Streaming: Real-time continuous                                    │
│                                                                         │
│  CDC:                                                                   │
│  • Capture only changes (INSERT/UPDATE/DELETE)                       │
│  • Methods: Timestamp, Trigger, Log-based                            │
│                                                                         │
│  INTEGRATION PATTERNS:                                                  │
│  • Point-to-Point, Hub-and-Spoke, Publish-Subscribe                  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Jelaskan perbedaan ETL dan ELT! Kapan menggunakan masing-masing?

2. Sebutkan 5 jenis transformasi data dan berikan contoh!

3. Apa itu CDC? Jelaskan 3 metode CDC beserta kelebihan dan kekurangannya!

4. Bandingkan batch pipeline vs streaming pipeline!

5. Desain ETL pipeline untuk:
   - Source: CSV file sales harian
   - Transform: Clean nulls, calculate total
   - Load: PostgreSQL data warehouse

6. Jelaskan perbedaan pattern Point-to-Point, Hub-and-Spoke, dan Pub/Sub!
```

---

## 11. Referensi

1. Kimball, R. - The Data Warehouse ETL Toolkit
2. Kleppmann, M. - Designing Data-Intensive Applications
3. Apache Airflow Documentation
4. dbt Documentation

---

## 12. Topik Selanjutnya

**Data Warehouse**
- Data Warehouse Architecture
- Dimensional Modeling
- Star Schema dan Snowflake Schema
