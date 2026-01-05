# Pengantar Sains Data
**Persona:** Dr. Maya Kartika, S.Si., M.Sc., Ph.D.
**Mata Kuliah:** Pengantar Sains Data
**SKS:** 3
**Semester:** 3
**Kode:** 01055
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Beginner
**Keywords:** data science, big data, analytics, machine learning, data lifecycle, CRISP-DM, data-driven decision making

---

## 1. Apa itu Sains Data?

```
DEFINISI SAINS DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATA SCIENCE adalah bidang interdisipliner yang menggunakan           │
│  metode ilmiah, proses, algoritma, dan sistem untuk mengekstrak       │
│  PENGETAHUAN dan INSIGHT dari data terstruktur maupun tidak           │
│  terstruktur.                                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│                 THE DATA SCIENCE VENN DIAGRAM                          │
│                                                                         │
│                        ┌─────────────┐                                 │
│                       /               \                                │
│                      /   MATHEMATICS   \                               │
│                     /    & STATISTICS   \                              │
│                    /                     \                             │
│                   └──────────┬───────────┘                             │
│                             /│\                                        │
│                            / │ \                                       │
│               ┌───────────/  │  \───────────┐                         │
│              /           /   │   \           \                        │
│             /  Machine  /    │    \  Traditional \                    │
│            /  Learning /     │     \  Research    \                   │
│           /           /      │      \              \                  │
│          └───────────┘  ┌────┴────┐  └─────────────┘                  │
│                        │  DATA    │                                    │
│          ┌──────────┐  │ SCIENCE  │  ┌──────────────┐                 │
│         /            \ └────┬────┘  /                \                │
│        /  COMPUTER    \     │      /   DOMAIN         \               │
│       /   SCIENCE      \────┼─────/   EXPERTISE        \              │
│      /                  \   │    /                      \             │
│     └────────────────────\  │   /────────────────────────┘            │
│                           \ │  /                                       │
│                            \│ /                                        │
│                             \/                                         │
│                                                                         │
│  Data Science = Intersection of 3 domains:                            │
│  • Mathematics & Statistics                                            │
│  • Computer Science & Programming                                     │
│  • Domain Expertise (Business Knowledge)                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Mengapa Sains Data Penting?

```
PENTINGNYA SAINS DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  DATA EXPLOSION:                                                       │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  Data created per day (2023):     ~2.5 QUINTILLION bytes          │ │
│  │                                                                    │ │
│  │  90% of world's data was created in the last 2 years!            │ │
│  │                                                                    │ │
│  │  By 2025: 463 EXABYTES per day                                    │ │
│  │                                                                    │ │
│  │  Volume      ▲                                                    │ │
│  │              │                        ╱                           │ │
│  │              │                      ╱                             │ │
│  │              │                    ╱                               │ │
│  │              │                 ╱                                  │ │
│  │              │              ╱                                     │ │
│  │              │           ╱                                        │ │
│  │              │        ╱                                           │ │
│  │              │    ╱                                               │ │
│  │              │_╱__________________________________► Time          │ │
│  │            2010  2015  2020  2025                                 │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MANFAAT SAINS DATA:                                                   │
│                                                                         │
│  ┌────────────────────┬────────────────────────────────────────────┐   │
│  │ Industri           │ Aplikasi Data Science                      │   │
│  ├────────────────────┼────────────────────────────────────────────┤   │
│  │ Healthcare         │ Prediksi penyakit, drug discovery         │   │
│  │ Finance            │ Fraud detection, credit scoring           │   │
│  │ E-commerce         │ Recommendation systems, pricing           │   │
│  │ Manufacturing      │ Predictive maintenance, quality control   │   │
│  │ Transportation     │ Route optimization, autonomous vehicles   │   │
│  │ Entertainment      │ Content recommendation (Netflix, Spotify) │   │
│  │ Agriculture        │ Crop yield prediction, precision farming  │   │
│  │ Government         │ Policy analysis, public health monitoring │   │
│  └────────────────────┴────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  DATA-DRIVEN DECISION MAKING:                                          │
│                                                                         │
│  Traditional: Intuition → Decision                                     │
│  Data-Driven: Data → Analysis → Insight → Decision                    │
│                                                                         │
│  Companies using data-driven decisions are:                           │
│  • 5% more productive                                                 │
│  • 6% more profitable                                                 │
│  (MIT Sloan Management Review)                                        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Data Science vs Related Fields

```
DATA SCIENCE vs RELATED FIELDS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌──────────────────┬───────────────────────────────────────────────┐  │
│  │ Field            │ Focus                                         │  │
│  ├──────────────────┼───────────────────────────────────────────────┤  │
│  │ Data Science     │ Extract insights from data using              │  │
│  │                  │ stats, ML, and domain expertise              │  │
│  ├──────────────────┼───────────────────────────────────────────────┤  │
│  │ Data Analytics   │ Analyze historical data,                     │  │
│  │                  │ describe what happened                       │  │
│  ├──────────────────┼───────────────────────────────────────────────┤  │
│  │ Machine Learning │ Build models that learn from data            │  │
│  │                  │ to make predictions                          │  │
│  ├──────────────────┼───────────────────────────────────────────────┤  │
│  │ Data Engineering │ Build infrastructure to collect,             │  │
│  │                  │ store, and process data                      │  │
│  ├──────────────────┼───────────────────────────────────────────────┤  │
│  │ Business Intel.  │ Report and visualize data for                │  │
│  │                  │ business decisions                           │  │
│  ├──────────────────┼───────────────────────────────────────────────┤  │
│  │ Statistics       │ Mathematical foundation for                  │  │
│  │                  │ data analysis                                │  │
│  ├──────────────────┼───────────────────────────────────────────────┤  │
│  │ AI / Deep Learn. │ Simulate human intelligence,                 │  │
│  │                  │ neural networks                              │  │
│  └──────────────────┴───────────────────────────────────────────────┘  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  RELATIONSHIP HIERARCHY:                                               │
│                                                                         │
│     ┌─────────────────────────────────────────────────────────────┐    │
│     │                  ARTIFICIAL INTELLIGENCE                     │    │
│     │  ┌───────────────────────────────────────────────────────┐  │    │
│     │  │               MACHINE LEARNING                         │  │    │
│     │  │  ┌─────────────────────────────────────────────────┐  │  │    │
│     │  │  │            DEEP LEARNING                        │  │  │    │
│     │  │  │                                                  │  │  │    │
│     │  │  └─────────────────────────────────────────────────┘  │  │    │
│     │  └───────────────────────────────────────────────────────┘  │    │
│     └─────────────────────────────────────────────────────────────┘    │
│                                                                         │
│                         DATA SCIENCE                                   │
│     ┌────────────────────────┼────────────────────────┐                │
│     │                        │                        │                │
│     ▼                        ▼                        ▼                │
│  Statistics            Machine Learning         Domain Knowledge      │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Big Data: The 5 V's

```
BIG DATA CHARACTERISTICS (5 V's)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                              ┌───────────┐                             │
│                              │  VOLUME   │                             │
│                              │ (Amount)  │                             │
│                              └─────┬─────┘                             │
│                                    │                                   │
│              ┌───────────┐         │         ┌───────────┐            │
│              │ VELOCITY  │─────────┼─────────│  VARIETY  │            │
│              │  (Speed)  │         │         │  (Types)  │            │
│              └───────────┘    ┌────┴────┐    └───────────┘            │
│                               │   BIG   │                              │
│                               │   DATA  │                              │
│                               └────┬────┘                              │
│              ┌───────────┐         │         ┌───────────┐            │
│              │ VERACITY  │─────────┼─────────│   VALUE   │            │
│              │ (Quality) │         │         │ (Business)│            │
│              └───────────┘         │         └───────────┘            │
│                                    │                                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  1. VOLUME                                                             │
│     ─────────                                                          │
│     Jumlah data: Terabytes, Petabytes, Exabytes                       │
│     Example: Facebook generates 4 petabytes/day                       │
│                                                                         │
│  2. VELOCITY                                                           │
│     ──────────                                                         │
│     Kecepatan data masuk: real-time, streaming                        │
│     Example: Twitter ~6,000 tweets/second                             │
│                                                                         │
│  3. VARIETY                                                            │
│     ─────────                                                          │
│     Tipe data yang berbeda:                                           │
│     • Structured: database tables, spreadsheets                       │
│     • Semi-structured: JSON, XML, logs                                │
│     • Unstructured: text, images, videos, audio                       │
│                                                                         │
│  4. VERACITY                                                           │
│     ──────────                                                         │
│     Kualitas dan keakuratan data                                      │
│     "Garbage In, Garbage Out"                                         │
│     Example: Missing values, inconsistent data                        │
│                                                                         │
│  5. VALUE                                                              │
│     ───────                                                            │
│     Nilai bisnis yang bisa diekstrak dari data                        │
│     Tujuan akhir dari Big Data analytics                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Data Science Lifecycle

```
DATA SCIENCE LIFECYCLE

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │     ┌───────────────┐                                           │   │
│  │     │   1. PROBLEM  │                                           │   │
│  │     │  UNDERSTANDING│◄──────────────────────────────────┐      │   │
│  │     └───────┬───────┘                                   │      │   │
│  │             │                                           │      │   │
│  │             ▼                                           │      │   │
│  │     ┌───────────────┐                                   │      │   │
│  │     │   2. DATA     │                                   │      │   │
│  │     │  COLLECTION   │                                   │      │   │
│  │     └───────┬───────┘                                   │      │   │
│  │             │                                           │      │   │
│  │             ▼                                           │      │   │
│  │     ┌───────────────┐                                   │      │   │
│  │     │   3. DATA     │                                   │      │   │
│  │     │  PREPARATION  │ ◄── 80% of time!                 │      │   │
│  │     └───────┬───────┘                                   │      │   │
│  │             │                                           │      │   │
│  │             ▼                                           │      │   │
│  │     ┌───────────────┐                                   │      │   │
│  │     │   4. DATA     │                                   │      │   │
│  │     │  EXPLORATION  │                                   │      │   │
│  │     └───────┬───────┘                                   │      │   │
│  │             │                                           │      │   │
│  │             ▼                                           │      │   │
│  │     ┌───────────────┐                                   │      │   │
│  │     │  5. MODELING  │                                   │      │   │
│  │     │  & ANALYSIS   │                                   │      │   │
│  │     └───────┬───────┘                                   │      │   │
│  │             │                                           │      │   │
│  │             ▼                                           │      │   │
│  │     ┌───────────────┐                                   │      │   │
│  │     │ 6. EVALUATION │                                   │      │   │
│  │     │  & VALIDATION │───────────────────────────────────┘      │   │
│  │     └───────┬───────┘        (iterate)                          │   │
│  │             │                                                    │   │
│  │             ▼                                                    │   │
│  │     ┌───────────────┐                                           │   │
│  │     │ 7. DEPLOYMENT │                                           │   │
│  │     │ & MONITORING  │                                           │   │
│  │     └───────────────┘                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. CRISP-DM Framework

```
CRISP-DM (Cross-Industry Standard Process for Data Mining)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Framework paling populer untuk proyek data science.                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│                      ┌─────────────────────┐                           │
│                      │    Business         │                           │
│           ┌──────────│   Understanding     │──────────┐                │
│           │          └─────────────────────┘          │                │
│           │                    │                      │                │
│           │                    ▼                      │                │
│           │          ┌─────────────────────┐          │                │
│           │          │       Data          │          │                │
│           │          │   Understanding     │          │                │
│           │          └─────────────────────┘          │                │
│           │                    │                      │                │
│           ▼                    ▼                      ▼                │
│  ┌─────────────────┐  ┌─────────────────┐   ┌─────────────────┐       │
│  │   Deployment    │  │      Data       │   │    Modeling     │       │
│  │                 │◄─│   Preparation   │──►│                 │       │
│  └─────────────────┘  └─────────────────┘   └─────────────────┘       │
│           │                                          │                 │
│           │                                          │                 │
│           │          ┌─────────────────────┐         │                 │
│           └─────────►│     Evaluation      │◄────────┘                 │
│                      └─────────────────────┘                           │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PHASES:                                                               │
│                                                                         │
│  1. BUSINESS UNDERSTANDING                                             │
│     • Define objectives dan requirements                              │
│     • Translate ke data mining problem                                │
│                                                                         │
│  2. DATA UNDERSTANDING                                                 │
│     • Collect initial data                                            │
│     • Describe, explore, verify data quality                          │
│                                                                         │
│  3. DATA PREPARATION (paling time-consuming!)                         │
│     • Select, clean, construct, integrate data                        │
│     • Handle missing values, outliers                                 │
│                                                                         │
│  4. MODELING                                                           │
│     • Select modeling techniques                                      │
│     • Build and assess models                                         │
│                                                                         │
│  5. EVALUATION                                                         │
│     • Evaluate results against business objectives                    │
│     • Review process                                                  │
│                                                                         │
│  6. DEPLOYMENT                                                         │
│     • Plan, monitor, maintain deployment                              │
│     • Produce final report                                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Types of Analytics

```
TYPES OF DATA ANALYTICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Complexity & Value                                                    │
│       ▲                                                                │
│       │                                                                │
│       │                              ┌──────────────────────────────┐ │
│       │                              │  4. PRESCRIPTIVE             │ │
│       │                              │  "What should we do?"        │ │
│       │                              │  Optimization, Recommendation│ │
│       │                              └──────────────────────────────┘ │
│       │                                                                │
│       │                    ┌──────────────────────────────┐           │
│       │                    │  3. PREDICTIVE               │           │
│       │                    │  "What will happen?"         │           │
│       │                    │  Forecasting, ML models      │           │
│       │                    └──────────────────────────────┘           │
│       │                                                                │
│       │          ┌──────────────────────────────┐                     │
│       │          │  2. DIAGNOSTIC               │                     │
│       │          │  "Why did it happen?"        │                     │
│       │          │  Drill-down, Root cause      │                     │
│       │          └──────────────────────────────┘                     │
│       │                                                                │
│       │  ┌──────────────────────────────┐                             │
│       │  │  1. DESCRIPTIVE              │                             │
│       │  │  "What happened?"            │                             │
│       │  │  Reports, Dashboards         │                             │
│       │  └──────────────────────────────┘                             │
│       │                                                                │
│       └────────────────────────────────────────────────────────►      │
│                                              Insight Difficulty       │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  EXAMPLES:                                                             │
│                                                                         │
│  ┌──────────────┬────────────────────────────────────────────────────┐ │
│  │ Type         │ Example Question                                   │ │
│  ├──────────────┼────────────────────────────────────────────────────┤ │
│  │ Descriptive  │ What were last month's sales?                     │ │
│  │ Diagnostic   │ Why did sales drop in week 3?                     │ │
│  │ Predictive   │ What will sales be next quarter?                  │ │
│  │ Prescriptive │ What price should we set to maximize revenue?     │ │
│  └──────────────┴────────────────────────────────────────────────────┘ │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Data Science Tools & Technologies

```
DATA SCIENCE TOOLS ECOSYSTEM

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  PROGRAMMING LANGUAGES:                                                │
│  ───────────────────────                                               │
│                                                                         │
│  ┌──────────────┬─────────────────────────────────────────────────┐    │
│  │   Python     │ Most popular, general purpose, rich ecosystem  │    │
│  │              │ Libraries: Pandas, NumPy, Scikit-learn         │    │
│  ├──────────────┼─────────────────────────────────────────────────┤    │
│  │      R       │ Statistical computing, visualization           │    │
│  │              │ Packages: ggplot2, dplyr, caret                 │    │
│  ├──────────────┼─────────────────────────────────────────────────┤    │
│  │     SQL      │ Database querying, data manipulation           │    │
│  ├──────────────┼─────────────────────────────────────────────────┤    │
│  │    Julia     │ High-performance scientific computing          │    │
│  └──────────────┴─────────────────────────────────────────────────┘    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TOOLS BY PHASE:                                                       │
│                                                                         │
│  Data Collection     ───► APIs, Web Scraping (BeautifulSoup)          │
│                                                                         │
│  Data Storage        ───► SQL databases, NoSQL (MongoDB),             │
│                           Cloud (AWS S3, GCP, Azure)                  │
│                                                                         │
│  Data Processing     ───► Pandas, Spark, Dask                         │
│                                                                         │
│  Visualization       ───► Matplotlib, Seaborn, Plotly,               │
│                           Tableau, PowerBI                            │
│                                                                         │
│  Machine Learning    ───► Scikit-learn, TensorFlow, PyTorch           │
│                                                                         │
│  Notebooks           ───► Jupyter Notebook, Google Colab              │
│                                                                         │
│  Version Control     ───► Git, GitHub, DVC (Data Version Control)     │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  POPULAR DATA SCIENCE STACK:                                           │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                 │   │
│  │   Python + Jupyter + Pandas + NumPy + Matplotlib + Scikit-learn │   │
│  │                                                                 │   │
│  │   The "Swiss Army Knife" for Data Scientists                   │   │
│  │                                                                 │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 9. Career Paths in Data Science

```
DATA SCIENCE CAREER PATHS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌────────────────────┬────────────────────────────────────────────┐   │
│  │ Role               │ Focus                                      │   │
│  ├────────────────────┼────────────────────────────────────────────┤   │
│  │ Data Analyst       │ Analyze data, create reports, SQL, Excel  │   │
│  │                    │ Entry level → Mid level                   │   │
│  ├────────────────────┼────────────────────────────────────────────┤   │
│  │ Data Scientist     │ Build ML models, statistical analysis     │   │
│  │                    │ Python/R, modeling, communication         │   │
│  ├────────────────────┼────────────────────────────────────────────┤   │
│  │ Data Engineer      │ Build data pipelines, infrastructure      │   │
│  │                    │ ETL, databases, cloud platforms           │   │
│  ├────────────────────┼────────────────────────────────────────────┤   │
│  │ ML Engineer        │ Deploy ML models to production            │   │
│  │                    │ Software engineering + ML                 │   │
│  ├────────────────────┼────────────────────────────────────────────┤   │
│  │ Data Architect     │ Design data infrastructure                │   │
│  │                    │ Senior role, strategy focused             │   │
│  ├────────────────────┼────────────────────────────────────────────┤   │
│  │ Research Scientist │ Develop new algorithms, publish papers    │   │
│  │                    │ PhD typically required                    │   │
│  └────────────────────┴────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  CAREER PROGRESSION:                                                   │
│                                                                         │
│  Entry Level                                                           │
│       │                                                                │
│       ▼                                                                │
│  Data Analyst ────────────────────────────────────►                   │
│       │                                            │                   │
│       ▼                                            ▼                   │
│  Data Scientist ──────────► Senior Data Scientist ─► Chief Data       │
│       │                              │              Officer           │
│       │                              │                                 │
│       ▼                              ▼                                 │
│  ML Engineer ────────────────► ML Architect                           │
│       │                                                                │
│       ▼                                                                │
│  Data Engineer ──────────────► Data Architect                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

### Latihan 1: Konsep

```
SOAL:

1. Jelaskan apa yang dimaksud dengan Data Science!

2. Sebutkan dan jelaskan 5 V's dari Big Data!

3. Apa perbedaan antara:
   a) Descriptive vs Predictive Analytics
   b) Data Science vs Data Analytics
   c) Data Scientist vs Data Engineer

4. Sebutkan 6 fase dalam CRISP-DM framework!

5. Berikan 3 contoh aplikasi Data Science di industri
   yang berbeda!
```

### Latihan 2: Refleksi

```
DISKUSI:

1. Mengapa data preparation menghabiskan 80% waktu
   dalam proyek data science?

2. Apa tantangan utama dalam implementasi data science
   di organisasi?

3. Skill apa yang perlu dikuasai untuk menjadi
   Data Scientist?
```

---

## 11. Rangkuman

```
RINGKASAN PENGANTAR SAINS DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DATA SCIENCE                                                       │
│     • Interdisipliner: Math/Stats + CS + Domain                       │
│     • Ekstrak insight dan knowledge dari data                         │
│                                                                         │
│  2. BIG DATA (5 V's)                                                   │
│     • Volume, Velocity, Variety, Veracity, Value                      │
│                                                                         │
│  3. DATA SCIENCE LIFECYCLE                                             │
│     • Problem → Collection → Preparation → Exploration                │
│     • Modeling → Evaluation → Deployment                              │
│                                                                         │
│  4. CRISP-DM                                                           │
│     • 6 phases, iterative process                                     │
│     • Industry standard framework                                      │
│                                                                         │
│  5. TYPES OF ANALYTICS                                                 │
│     • Descriptive: What happened?                                     │
│     • Diagnostic: Why?                                                 │
│     • Predictive: What will happen?                                   │
│     • Prescriptive: What to do?                                       │
│                                                                         │
│  6. TOOLS                                                              │
│     • Python, R, SQL (languages)                                       │
│     • Pandas, Scikit-learn, TensorFlow (libraries)                    │
│     • Jupyter, Tableau, Git (tools)                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Referensi

1. Provost, F., & Fawcett, T. (2013). *Data Science for Business*. O'Reilly Media.
2. Grus, J. (2019). *Data Science from Scratch* (2nd ed.). O'Reilly Media.
3. CRISP-DM Documentation: https://www.datascience-pm.com/crisp-dm-2/
4. McKinsey Global Institute. (2016). *The Age of Analytics*.

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Tipe Data dan Sumber Data**
- Structured vs Unstructured data
- Data sources: databases, APIs, web scraping
- Data formats: CSV, JSON, XML
- Data quality dimensions
