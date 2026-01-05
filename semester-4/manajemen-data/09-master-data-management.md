# Master Data Management
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Manajemen Data
**Code:** 01102
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** MDM, master data, data quality, data governance, golden record, data steward

---

## 1. Pendahuluan

```
MASTER DATA MANAGEMENT (MDM)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU MASTER DATA MANAGEMENT?                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Proses, governance, dan tools untuk memastikan MASTER DATA   │   │
│  │   yang KONSISTEN, AKURAT, dan TERPERCAYA di seluruh organisasi"│   │
│  │                                                                  │   │
│  │  Master Data = Data entities KUNCI yang digunakan bersama     │   │
│  │  di berbagai aplikasi dan departemen                          │   │
│  │                                                                  │   │
│  │  ┌─────────────────────────────────────────────────────────┐   │   │
│  │  │                    MASTER DATA                          │   │   │
│  │  │  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌─────────┐ │   │   │
│  │  │  │ Customers │ │ Products  │ │ Employees │ │Suppliers│ │   │   │
│  │  │  └─────┬─────┘ └─────┬─────┘ └─────┬─────┘ └────┬────┘ │   │   │
│  │  │        │             │             │            │       │   │   │
│  │  │        └─────────────┴─────────────┴────────────┘       │   │   │
│  │  │                          │                              │   │   │
│  │  │                   ┌──────┴──────┐                       │   │   │
│  │  │           Used by │ ERP │ CRM │ HR │ Sales │ Finance  │   │   │
│  │  │                   └─────────────┘                       │   │   │
│  │  └─────────────────────────────────────────────────────────┘   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami konsep Master Data dan MDM                                │
│  • Menguasai Data Quality Management                                  │
│  • Memahami Data Governance implementation                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Types of Data

```
TYPES OF DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  KATEGORI DATA DALAM ORGANISASI:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. MASTER DATA                                                 │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Data entities KUNCI bisnis                          │ │   │
│  │     │ • Shared across multiple systems                      │ │   │
│  │     │ • Rarely changes                                      │ │   │
│  │     │ • Contoh: Customer, Product, Employee, Supplier       │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. REFERENCE DATA                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Data untuk KLASIFIKASI dan LOOKUP                   │ │   │
│  │     │ • Standardized codes and values                       │ │   │
│  │     │ • Contoh: Country codes, Currency, Status codes       │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. TRANSACTIONAL DATA                                          │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Data dari EVENTS bisnis                             │ │   │
│  │     │ • High volume, time-stamped                           │ │   │
│  │     │ • Contoh: Orders, Payments, Shipments                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. METADATA                                                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Data ABOUT data                                     │ │   │
│  │     │ • Describes structure, meaning, lineage               │ │   │
│  │     │ • Contoh: Table definitions, data dictionaries        │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  RELATIONSHIP:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │    MASTER DATA        REFERENCE DATA       TRANSACTIONAL        │   │
│  │    ┌──────────┐       ┌────────────┐       ┌────────────┐       │   │
│  │    │ Customer │ uses  │  Country   │       │   Order    │       │   │
│  │    │ Product  │──────►│  Currency  │◄──────│  Payment   │       │   │
│  │    └──────────┘       └────────────┘       └────────────┘       │   │
│  │         │                                        │              │   │
│  │         └────────────────────────────────────────┘              │   │
│  │              Transaction references Master Data                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. MDM Challenges

```
MDM CHALLENGES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  MASALAH TANPA MDM:                                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DATA SILOS                                                  │   │
│  │     ┌───────┐    ┌───────┐    ┌───────┐                        │   │
│  │     │  ERP  │    │  CRM  │    │  HR   │                        │   │
│  │     │───────│    │───────│    │───────│                        │   │
│  │     │John D │    │J. Doe │    │Doe, J │  ← Same customer,      │   │
│  │     │Jakarta│    │JKT    │    │DKI    │    different formats   │   │
│  │     └───────┘    └───────┘    └───────┘                        │   │
│  │                                                                  │   │
│  │  2. DUPLICATE RECORDS                                           │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ ID   │ Name         │ Email                           │ │   │
│  │     │──────┼──────────────┼─────────────────────────────────│ │   │
│  │     │ 101  │ John Doe     │ john@email.com                  │ │   │
│  │     │ 203  │ J. Doe       │ john.doe@email.com              │ │   │
│  │     │ 305  │ Johnny Doe   │ johnd@email.com                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │     Same person, 3 records!                                    │   │
│  │                                                                  │   │
│  │  3. INCONSISTENT DATA                                           │   │
│  │     • Sales: Revenue = $1,000,000                              │   │
│  │     • Finance: Revenue = $950,000                              │   │
│  │     → Which is correct?                                        │   │
│  │                                                                  │   │
│  │  4. POOR DATA QUALITY                                           │   │
│  │     • Missing values, invalid formats                          │   │
│  │     • Outdated information                                     │   │
│  │     • Wrong data entry                                         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  IMPACT:                                                                │
│  • Poor decision making                                               │
│  • Failed regulatory compliance                                       │
│  • Customer dissatisfaction                                           │
│  • Operational inefficiency                                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. MDM Architecture

```
MDM ARCHITECTURE STYLES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. REGISTRY STYLE                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────┐  ┌───────┐  ┌───────┐                               │   │
│  │  │System1│  │System2│  │System3│  ← Data stays in sources     │   │
│  │  │ Data  │  │ Data  │  │ Data  │                               │   │
│  │  └───┬───┘  └───┬───┘  └───┬───┘                               │   │
│  │      │          │          │                                    │   │
│  │      ▼          ▼          ▼                                    │   │
│  │  ┌────────────────────────────────┐                            │   │
│  │  │   MDM REGISTRY (Index/Links)   │  ← Only stores references │   │
│  │  │   ID mappings, no actual data  │                            │   │
│  │  └────────────────────────────────┘                            │   │
│  │                                                                  │   │
│  │  Pro: Low risk, minimal change                                 │   │
│  │  Con: No single source of truth                                │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  2. CONSOLIDATION STYLE (Hub)                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────┐  ┌───────┐  ┌───────┐                               │   │
│  │  │System1│  │System2│  │System3│                               │   │
│  │  └───┬───┘  └───┬───┘  └───┬───┘                               │   │
│  │      │          │          │                                    │   │
│  │      └──────────┼──────────┘                                    │   │
│  │                 ▼                                               │   │
│  │  ┌────────────────────────────────┐                            │   │
│  │  │       MDM HUB                  │  ← Golden records stored   │   │
│  │  │   Single source of truth      │    for analytics           │   │
│  │  └────────────────────────────────┘                            │   │
│  │                                                                  │   │
│  │  Pro: Clean data for analytics                                 │   │
│  │  Con: Data still duplicated in sources                        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  3. CENTRALIZED STYLE (Coexistence)                                     │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌────────────────────────────────┐                            │   │
│  │  │       MDM HUB                  │  ← Master repository       │   │
│  │  │   Golden Record maintained    │                             │   │
│  │  └───────────┬────────────────────┘                            │   │
│  │              │ Sync                                             │   │
│  │      ┌───────┼───────┐                                         │   │
│  │      ▼       ▼       ▼                                         │   │
│  │  ┌───────┐┌───────┐┌───────┐                                   │   │
│  │  │System1││System2││System3│                                   │   │
│  │  └───────┘└───────┘└───────┘                                   │   │
│  │                                                                  │   │
│  │  Pro: Bi-directional sync, single truth                       │   │
│  │  Con: Complex implementation                                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Golden Record

```
GOLDEN RECORD

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU GOLDEN RECORD?                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Single, authoritative version of a master data entity        │   │
│  │   yang merupakan BEST VERSION dari semua sumber"               │   │
│  │                                                                  │   │
│  │  Juga disebut: Master Record, Trusted Record                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  PROSES PEMBUATAN GOLDEN RECORD:                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SOURCE RECORDS:                                                │   │
│  │  ┌────────────────────────────────────────────────────────────┐│   │
│  │  │  ERP    │ CRM         │ E-Commerce                        ││   │
│  │  │─────────┼─────────────┼───────────────────────────────────││   │
│  │  │ J. Doe  │ John Doe    │ Johnny D                          ││   │
│  │  │ NULL    │ 081234567   │ 08123456789                       ││   │
│  │  │ Jakarta │ NULL        │ DKI Jakarta                       ││   │
│  │  │ 2020    │ 2023        │ 2024                              ││   │
│  │  └────────────────────────────────────────────────────────────┘│   │
│  │                        │                                        │   │
│  │                        ▼                                        │   │
│  │  ┌────────────────────────────────────────┐                    │   │
│  │  │         MATCH & MERGE                  │                    │   │
│  │  │  • Match: Find duplicate records      │                    │   │
│  │  │  • Merge: Combine into best version   │                    │   │
│  │  │  • Survivorship Rules                 │                    │   │
│  │  └────────────────────────────────────────┘                    │   │
│  │                        │                                        │   │
│  │                        ▼                                        │   │
│  │  ┌────────────────────────────────────────┐                    │   │
│  │  │        GOLDEN RECORD                   │                    │   │
│  │  │────────────────────────────────────────│                    │   │
│  │  │  Name:    John Doe (most complete)    │                    │   │
│  │  │  Phone:   08123456789 (most recent)   │                    │   │
│  │  │  City:    DKI Jakarta (most complete) │                    │   │
│  │  │  Source:  E-Commerce (2024)           │                    │   │
│  │  └────────────────────────────────────────┘                    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SURVIVORSHIP RULES:                                                    │
│  • Most recent wins                                                   │
│  • Most complete wins                                                 │
│  • Trusted source priority                                           │
│  • Longest value wins                                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Data Quality Management

```
DATA QUALITY MANAGEMENT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATA QUALITY DIMENSIONS:                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. ACCURACY         2. COMPLETENESS       3. CONSISTENCY       │   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐        │   │
│  │  │ Data matches │   │ All required │   │ Same value   │        │   │
│  │  │ reality      │   │ fields filled│   │ across systems│        │   │
│  │  └──────────────┘   └──────────────┘   └──────────────┘        │   │
│  │                                                                  │   │
│  │  4. TIMELINESS       5. UNIQUENESS        6. VALIDITY          │   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐        │   │
│  │  │ Data is      │   │ No duplicate │   │ Data conforms│        │   │
│  │  │ up-to-date   │   │ records      │   │ to rules     │        │   │
│  │  └──────────────┘   └──────────────┘   └──────────────┘        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA QUALITY PROCESS:                                                  │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────┐  ┌───────┐  ┌───────┐  ┌───────┐  ┌───────┐        │   │
│  │  │Profile│─►│Define │─►│Monitor│─►│Cleanse│─►│Enrich │        │   │
│  │  │       │  │Rules  │  │       │  │       │  │       │        │   │
│  │  └───────┘  └───────┘  └───────┘  └───────┘  └───────┘        │   │
│  │                                                                  │   │
│  │  1. Profile: Assess current data quality                      │   │
│  │  2. Define: Create quality rules and standards                │   │
│  │  3. Monitor: Track quality metrics over time                  │   │
│  │  4. Cleanse: Fix errors, standardize, deduplicate            │   │
│  │  5. Enrich: Add missing data from external sources           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA QUALITY RULES EXAMPLE:                                            │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Field        │ Rule                                          │    │
│  │───────────────┼───────────────────────────────────────────────│    │
│  │  Email        │ Must contain @ and valid domain               │    │
│  │  Phone        │ Must be 10-13 digits, start with 08          │    │
│  │  Birth Date   │ Must not be future date                       │    │
│  │  Customer ID  │ Must be unique                                │    │
│  │  Name         │ Cannot be null, max 100 chars                │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Data Governance

```
DATA GOVERNANCE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA GOVERNANCE?                                               │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Framework dari POLICIES, PROCESSES, dan PEOPLE untuk         │   │
│  │   memastikan data dikelola sebagai ASET strategis"             │   │
│  │                                                                  │   │
│  │  Data Governance = WHO can do WHAT to WHICH data               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  GOVERNANCE COMPONENTS:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ┌───────────────────────────────────────────────────────────┐ │   │
│  │  │                     DATA GOVERNANCE                       │ │   │
│  │  │  ┌─────────────┐ ┌─────────────┐ ┌─────────────────────┐ │ │   │
│  │  │  │   PEOPLE    │ │   PROCESS   │ │     TECHNOLOGY      │ │ │   │
│  │  │  │─────────────│ │─────────────│ │─────────────────────│ │ │   │
│  │  │  │Data Owner   │ │Policies     │ │Data Catalog         │ │ │   │
│  │  │  │Data Steward │ │Standards    │ │MDM Tools            │ │ │   │
│  │  │  │Data Custodian│ │Procedures   │ │Quality Tools        │ │ │   │
│  │  │  │Council      │ │Metrics      │ │Lineage Tools        │ │ │   │
│  │  │  └─────────────┘ └─────────────┘ └─────────────────────┘ │ │   │
│  │  └───────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA GOVERNANCE ROLES:                                                 │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DATA OWNER                                                     │   │
│  │  • Business leader accountable for data                        │   │
│  │  • Approves access, defines policies                          │   │
│  │  • Example: VP of Sales owns customer data                    │   │
│  │                                                                  │   │
│  │  DATA STEWARD                                                   │   │
│  │  • Day-to-day data quality management                         │   │
│  │  • Defines business rules, resolves issues                    │   │
│  │  • Example: Sales Ops manages customer data quality           │   │
│  │                                                                  │   │
│  │  DATA CUSTODIAN                                                 │   │
│  │  • Technical management of data                                │   │
│  │  • Database administration, security                          │   │
│  │  • Example: DBA team                                          │   │
│  │                                                                  │   │
│  │  DATA GOVERNANCE COUNCIL                                        │   │
│  │  • Cross-functional governance body                           │   │
│  │  • Sets policies, resolves conflicts                          │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Data Catalog & Lineage

```
DATA CATALOG & LINEAGE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATA CATALOG:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Searchable inventory of all data assets dalam organisasi"   │   │
│  │                                                                  │   │
│  │  Berisi:                                                        │   │
│  │  • Metadata (tables, columns, types)                          │   │
│  │  • Business definitions                                        │   │
│  │  • Data owners and stewards                                   │   │
│  │  • Quality metrics                                             │   │
│  │  • Usage statistics                                            │   │
│  │                                                                  │   │
│  │  Tools: Apache Atlas, Alation, Collibra, AWS Glue Catalog    │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  DATA LINEAGE:                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Visual representation of data flow - WHERE data comes from  │   │
│  │   and WHERE it goes (end-to-end)"                              │   │
│  │                                                                  │   │
│  │  ┌────────────┐    ┌──────────┐    ┌────────────┐              │   │
│  │  │   SOURCE   │───►│   ETL    │───►│    DW      │              │   │
│  │  │ (CRM.users)│    │(transform)│    │(dim_customer)            │   │
│  │  └────────────┘    └──────────┘    └──────┬─────┘              │   │
│  │                                           │                     │   │
│  │                                    ┌──────┴─────┐              │   │
│  │                                    │   REPORT   │              │   │
│  │                                    │ (Sales KPI)│              │   │
│  │                                    └────────────┘              │   │
│  │                                                                  │   │
│  │  Benefits:                                                      │   │
│  │  • Impact analysis (what happens if source changes?)          │   │
│  │  • Root cause analysis (where did bad data come from?)        │   │
│  │  • Regulatory compliance (data audit trail)                   │   │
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
│  MDM:                                                                   │
│  • Management of key business entities (Customer, Product)            │
│  • Ensure consistent, accurate, trusted data                          │
│                                                                         │
│  DATA TYPES:                                                            │
│  • Master Data: Core entities (Customer, Product)                     │
│  • Reference Data: Lookup/codes (Country, Currency)                   │
│  • Transactional: Events (Orders, Payments)                           │
│  • Metadata: Data about data                                          │
│                                                                         │
│  MDM ARCHITECTURE:                                                      │
│  • Registry: Index only, data stays in sources                       │
│  • Consolidation: Hub for analytics                                   │
│  • Centralized: Single source of truth                                │
│                                                                         │
│  GOLDEN RECORD:                                                         │
│  • Best version from all sources                                      │
│  • Match & Merge with survivorship rules                              │
│                                                                         │
│  DATA QUALITY:                                                          │
│  • 6 Dimensions: Accuracy, Completeness, Consistency,                 │
│    Timeliness, Uniqueness, Validity                                   │
│                                                                         │
│  DATA GOVERNANCE:                                                       │
│  • People: Owner, Steward, Custodian                                  │
│  • Process: Policies, Standards, Procedures                           │
│  • Technology: Catalog, MDM, Quality tools                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Jelaskan perbedaan Master Data, Reference Data, dan Transactional Data!

2. Apa masalah yang terjadi tanpa MDM? Berikan contoh!

3. Jelaskan 3 style MDM Architecture (Registry, Consolidation, Centralized)!

4. Apa itu Golden Record? Bagaimana proses pembuatannya?

5. Sebutkan 6 dimensi Data Quality dan berikan contoh rule masing-masing!

6. Jelaskan perbedaan Data Owner, Data Steward, dan Data Custodian!

7. Apa itu Data Catalog dan Data Lineage? Apa manfaatnya?
```

---

## 11. Referensi

1. Dreibelbis, A. - Enterprise Master Data Management
2. DAMA DMBOK 2 - Data Management Body of Knowledge
3. Informatica MDM Documentation
4. Collibra Documentation

---

## 12. Topik Selanjutnya

**Data Analytics**
- Descriptive Analytics
- Diagnostic Analytics
- Predictive Analytics
- Prescriptive Analytics
