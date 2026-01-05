# Data Analytics
**Persona:** Dr. Rd. Rohmat Saedudin, S.T., M.T.
**Mata Kuliah:** Manajemen Data
**Code:** 01102
**SKS:** 3
**Semester:** 4
**Date:** 2025-12-20
**Level:** Intermediate
**Keywords:** data analytics, descriptive, predictive, prescriptive, BI, visualization, KPI

---

## 1. Pendahuluan

```
DATA ANALYTICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DATA ANALYTICS?                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Proses MENGANALISIS data untuk menemukan PATTERNS, INSIGHTS, │   │
│  │   dan TRENDS yang mendukung pengambilan KEPUTUSAN bisnis"      │   │
│  │                                                                  │   │
│  │                                                                  │   │
│  │    RAW DATA ───► ANALYSIS ───► INSIGHTS ───► DECISIONS         │   │
│  │     (What)       (Process)     (Knowledge)    (Action)          │   │
│  │                                                                  │   │
│  │                                                                  │   │
│  │  Data-Driven Decision Making:                                   │   │
│  │  Keputusan berdasarkan DATA, bukan intuisi atau asumsi        │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ANALYTICS MATURITY LEVELS:                                             │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  VALUE                                                          │   │
│  │    ▲                                    ┌─────────────────┐     │   │
│  │    │                               ┌────┤ PRESCRIPTIVE    │     │   │
│  │    │                          ┌────┘    │ What should we  │     │   │
│  │    │                     ┌────┘         │ do?             │     │   │
│  │    │                ┌────┘              └─────────────────┘     │   │
│  │    │           ┌────┘ ┌─────────────────┐                       │   │
│  │    │      ┌────┘      │ PREDICTIVE      │                       │   │
│  │    │ ┌────┘           │ What will       │                       │   │
│  │    │ │                │ happen?         │                       │   │
│  │    │ │                └─────────────────┘                       │   │
│  │    │ │ ┌─────────────────┐ ┌─────────────────┐                 │   │
│  │    │ │ │ DIAGNOSTIC      │ │ DESCRIPTIVE     │                 │   │
│  │    │ │ │ Why did it      │ │ What happened?  │                 │   │
│  │    └─┴─┴─────────────────┴─┴─────────────────┴───► COMPLEXITY  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TUJUAN PEMBELAJARAN:                                                   │
│  • Memahami 4 jenis analytics                                         │
│  • Mengenal tools dan teknik analytics                                │
│  • Memahami konsep Business Intelligence                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Descriptive Analytics

```
DESCRIPTIVE ANALYTICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DESCRIPTIVE ANALYTICS?                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menganalisis data HISTORIS untuk memahami                     │   │
│  │   APA YANG TERJADI di masa lalu"                               │   │
│  │                                                                  │   │
│  │  Question: "What happened?"                                     │   │
│  │                                                                  │   │
│  │  Examples:                                                      │   │
│  │  • Sales last month was $1.2M                                  │   │
│  │  • 500 new customers signed up                                 │   │
│  │  • Average order value is $50                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEKNIK:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. AGGREGATION (Summary Statistics)                           │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • SUM, COUNT, AVG, MIN, MAX                           │ │   │
│  │     │ • Total sales: SUM(amount)                            │ │   │
│  │     │ • Avg order: AVG(order_value)                         │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. GROUPING (Segmentation)                                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • GROUP BY category, region, time                     │ │   │
│  │     │ • Sales by product category                           │ │   │
│  │     │ • Customers by region                                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. TIME SERIES                                                 │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Trends over time (daily, monthly, yearly)           │ │   │
│  │     │ • Month-over-month growth                             │ │   │
│  │     │ • YTD (Year to Date) comparison                       │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  OUTPUT:                                                                │
│  • Reports, Dashboards, KPI metrics                                   │
│  • Charts: Bar, Line, Pie, Tables                                     │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Diagnostic Analytics

```
DIAGNOSTIC ANALYTICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU DIAGNOSTIC ANALYTICS?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menganalisis data untuk memahami MENGAPA sesuatu terjadi"    │   │
│  │                                                                  │   │
│  │  Question: "Why did it happen?"                                 │   │
│  │                                                                  │   │
│  │  Examples:                                                      │   │
│  │  • Why did sales drop in Q3?                                   │   │
│  │  • Why did customer churn increase?                            │   │
│  │  • What caused the spike in website traffic?                   │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEKNIK:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. DRILL-DOWN ANALYSIS                                        │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ Total Sales ↓                                         │ │   │
│  │     │   ├── By Region ↓                                     │ │   │
│  │     │   │     ├── By Store ↓                                │ │   │
│  │     │   │     │     └── By Product                          │ │   │
│  │     │                                                        │ │   │
│  │     │ Drill down to find the problem source                 │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. CORRELATION ANALYSIS                                       │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Find relationships between variables               │ │   │
│  │     │ • Example: Price ↑ → Sales ↓ (negative correlation)  │ │   │
│  │     │ • Correlation ≠ Causation                            │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. ROOT CAUSE ANALYSIS                                        │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • 5 Whys technique                                    │ │   │
│  │     │ • Fishbone diagram (Ishikawa)                        │ │   │
│  │     │ • Find underlying cause, not just symptoms           │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. DATA DISCOVERY                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Ad-hoc queries                                      │ │   │
│  │     │ • Exploratory data analysis (EDA)                    │ │   │
│  │     │ • Hypothesis testing                                  │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Predictive Analytics

```
PREDICTIVE ANALYTICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU PREDICTIVE ANALYTICS?                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menggunakan data HISTORIS dan STATISTICAL MODELS untuk       │   │
│  │   memprediksi APA YANG AKAN TERJADI di masa depan"            │   │
│  │                                                                  │   │
│  │  Question: "What will happen?"                                  │   │
│  │                                                                  │   │
│  │  Examples:                                                      │   │
│  │  • Predicted sales next quarter: $1.5M                        │   │
│  │  • Customer likely to churn: 75% probability                  │   │
│  │  • Demand forecast for next month                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEKNIK:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. REGRESSION                                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Predict continuous values                           │ │   │
│  │     │ • Linear, Polynomial, Multiple Regression            │ │   │
│  │     │ • Example: Predict house price based on features     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. CLASSIFICATION                                              │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Predict categorical outcomes                        │ │   │
│  │     │ • Logistic Regression, Decision Tree, Random Forest  │ │   │
│  │     │ • Example: Will customer churn? (Yes/No)             │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. TIME SERIES FORECASTING                                    │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Predict future values based on historical pattern  │ │   │
│  │     │ • ARIMA, Prophet, Exponential Smoothing              │ │   │
│  │     │ • Example: Forecast monthly sales                    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. CLUSTERING                                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Group similar data points                          │ │   │
│  │     │ • K-Means, Hierarchical Clustering                   │ │   │
│  │     │ • Example: Customer segmentation                     │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TOOLS: Python (scikit-learn, pandas), R, TensorFlow, Azure ML       │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Prescriptive Analytics

```
PRESCRIPTIVE ANALYTICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU PRESCRIPTIVE ANALYTICS?                                        │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Menggunakan analytics untuk merekomendasikan TINDAKAN        │   │
│  │   OPTIMAL yang harus diambil"                                  │   │
│  │                                                                  │   │
│  │  Question: "What should we do?"                                │   │
│  │                                                                  │   │
│  │  Examples:                                                      │   │
│  │  • Recommended: Reduce price by 10% to maximize revenue       │   │
│  │  • Optimal inventory level: 500 units                         │   │
│  │  • Best route for delivery (shortest time/cost)               │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  TEKNIK:                                                                │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1. OPTIMIZATION                                                │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Find best solution given constraints                │ │   │
│  │     │ • Linear Programming, Integer Programming            │ │   │
│  │     │ • Example: Maximize profit with limited resources    │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  2. SIMULATION                                                  │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Model different scenarios                          │ │   │
│  │     │ • Monte Carlo simulation                             │ │   │
│  │     │ • What-if analysis                                   │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  3. RECOMMENDATION SYSTEMS                                      │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Suggest products/actions based on data             │ │   │
│  │     │ • Collaborative filtering, Content-based            │ │   │
│  │     │ • Example: Netflix recommendations                   │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  │  4. DECISION AUTOMATION                                         │   │
│  │     ┌────────────────────────────────────────────────────────┐ │   │
│  │     │ • Automated decision making                          │ │   │
│  │     │ • Rule engines, AI/ML models                        │ │   │
│  │     │ • Example: Auto-approve loans under threshold       │ │   │
│  │     └────────────────────────────────────────────────────────┘ │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Business Intelligence (BI)

```
BUSINESS INTELLIGENCE (BI)

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU BUSINESS INTELLIGENCE?                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Teknologi dan proses untuk mengubah DATA menjadi INSIGHTS   │   │
│  │   yang dapat DITINDAKLANJUTI untuk keputusan bisnis"          │   │
│  │                                                                  │   │
│  │  BI = Data + Analytics + Visualization + Decision Making      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BI ARCHITECTURE:                                                       │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  DATA SOURCES      ETL        DW            BI LAYER           │   │
│  │  ┌─────────┐              ┌────────┐    ┌────────────────┐     │   │
│  │  │ ERP     │──┐           │        │    │  Dashboards    │     │   │
│  │  │ CRM     │──┼──► ETL ──►│  DATA  │───►│  Reports       │     │   │
│  │  │ Files   │──┘           │WAREHOUSE│    │  Self-service  │     │   │
│  │  └─────────┘              │        │    │  Analytics     │     │   │
│  │                           └────────┘    └────────────────┘     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  BI TOOLS:                                                              │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Tool            │ Vendor     │ Strength                      │    │
│  │──────────────────┼────────────┼───────────────────────────────│    │
│  │  Power BI        │ Microsoft  │ Excel integration, affordable │    │
│  │  Tableau         │ Salesforce │ Beautiful visualizations      │    │
│  │  Looker          │ Google     │ Data modeling, embedded BI   │    │
│  │  Qlik Sense      │ Qlik       │ In-memory analytics          │    │
│  │  Metabase        │ Open Source│ Simple, self-service         │    │
│  │  Apache Superset │ Open Source│ Modern, scalable             │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. KPIs and Metrics

```
KPIS AND METRICS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  APA ITU KPI?                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  KPI (Key Performance Indicator):                               │   │
│  │  "Metric KUNCI yang mengukur PROGRESS terhadap GOALS bisnis"   │   │
│  │                                                                  │   │
│  │  Metric = Any measurable value                                 │   │
│  │  KPI = Metric yang PALING PENTING untuk business success      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  CONTOH KPI PER AREA:                                                   │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  SALES                           MARKETING                      │   │
│  │  ┌──────────────────────┐       ┌──────────────────────┐       │   │
│  │  │ • Revenue            │       │ • Customer Acquisition│       │   │
│  │  │ • Sales Growth %     │       │   Cost (CAC)          │       │   │
│  │  │ • Conversion Rate    │       │ • Marketing ROI       │       │   │
│  │  │ • Average Deal Size  │       │ • Lead Conversion Rate│       │   │
│  │  └──────────────────────┘       └──────────────────────┘       │   │
│  │                                                                  │   │
│  │  CUSTOMER                        OPERATIONS                     │   │
│  │  ┌──────────────────────┐       ┌──────────────────────┐       │   │
│  │  │ • Customer Lifetime  │       │ • Order Fulfillment  │       │   │
│  │  │   Value (CLV)        │       │   Rate               │       │   │
│  │  │ • Churn Rate         │       │ • Average Processing │       │   │
│  │  │ • Net Promoter Score │       │   Time               │       │   │
│  │  │ • Customer Sat Score │       │ • Inventory Turnover │       │   │
│  │  └──────────────────────┘       └──────────────────────┘       │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  SMART KPIs:                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  S - Specific     : Jelas dan spesifik                         │   │
│  │  M - Measurable   : Dapat diukur dengan data                   │   │
│  │  A - Achievable   : Realistis dan dapat dicapai                │   │
│  │  R - Relevant     : Relevan dengan goals bisnis                │   │
│  │  T - Time-bound   : Ada deadline/periode                       │   │
│  │                                                                  │   │
│  │  Example: "Increase monthly revenue by 15% in Q4 2024"         │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Data Visualization

```
DATA VISUALIZATION

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  CHOOSING THE RIGHT CHART:                                              │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  PURPOSE              CHART TYPE          EXAMPLE               │   │
│  │  ──────────────────   ──────────────────  ───────────────────   │   │
│  │  COMPARISON           Bar Chart           Sales by Region       │   │
│  │  (categorical)        Column Chart        Products comparison   │   │
│  │                                                                  │   │
│  │  TREND                Line Chart          Monthly revenue       │   │
│  │  (over time)          Area Chart          Growth over years     │   │
│  │                                                                  │   │
│  │  COMPOSITION          Pie Chart           Market share          │   │
│  │  (part of whole)      Stacked Bar         Category breakdown   │   │
│  │                       Treemap             Hierarchical data     │   │
│  │                                                                  │   │
│  │  DISTRIBUTION         Histogram           Age distribution      │   │
│  │                       Box Plot            Value ranges          │   │
│  │                       Scatter Plot        Correlation           │   │
│  │                                                                  │   │
│  │  RELATIONSHIP         Scatter Plot        Price vs Sales        │   │
│  │                       Bubble Chart        3 variables           │   │
│  │                       Heatmap             Correlation matrix    │   │
│  │                                                                  │   │
│  │  GEOGRAPHIC           Map                 Sales by location     │   │
│  │                       Choropleth          Regional metrics      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  VISUALIZATION BEST PRACTICES:                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ✓ Choose the right chart for your data                       │   │
│  │  ✓ Keep it simple (avoid chart junk)                          │   │
│  │  ✓ Label axes and provide context                             │   │
│  │  ✓ Use consistent colors                                       │   │
│  │  ✓ Highlight key insights                                     │   │
│  │  ✓ Make it accessible (colorblind-friendly)                   │   │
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
│  4 TYPES OF ANALYTICS:                                                  │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │  Type         │ Question           │ Technique               │    │
│  │───────────────┼────────────────────┼─────────────────────────│    │
│  │  Descriptive  │ What happened?     │ Aggregation, Reports    │    │
│  │  Diagnostic   │ Why did it happen? │ Drill-down, Correlation │    │
│  │  Predictive   │ What will happen?  │ ML, Regression, Forecast│    │
│  │  Prescriptive │ What should we do? │ Optimization, Simulation│    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  BUSINESS INTELLIGENCE:                                                 │
│  • Transform data into actionable insights                            │
│  • Tools: Power BI, Tableau, Looker                                   │
│                                                                         │
│  KPIs:                                                                  │
│  • Key metrics for business success                                   │
│  • SMART: Specific, Measurable, Achievable, Relevant, Time-bound     │
│                                                                         │
│  VISUALIZATION:                                                         │
│  • Choose right chart for purpose                                     │
│  • Comparison, Trend, Composition, Distribution, Relationship        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Latihan

```
LATIHAN

1. Jelaskan perbedaan 4 jenis analytics (Descriptive, Diagnostic, 
   Predictive, Prescriptive)!

2. Berikan contoh pertanyaan bisnis untuk setiap jenis analytics!

3. Apa perbedaan Regression dan Classification dalam Predictive Analytics?

4. Jelaskan apa itu Business Intelligence dan sebutkan 3 BI tools!

5. Apa perbedaan Metric dan KPI? Berikan contoh KPI untuk departemen Sales!

6. Jelaskan kriteria SMART untuk KPI!

7. Jenis chart apa yang tepat untuk:
   a. Membandingkan sales per region
   b. Melihat trend revenue bulanan
   c. Menunjukkan market share
   d. Melihat hubungan price vs demand
```

---

## 11. Referensi

1. Provost, F. - Data Science for Business
2. Few, S. - Information Dashboard Design
3. Tableau Documentation
4. Microsoft Power BI Documentation

---

## 12. Penutup

```
PENUTUP MATA KULIAH MANAJEMEN DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  RINGKASAN MATERI:                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  1.  Pengantar Manajemen Data     │  Data, Information, DAMA   │   │
│  │  2.  Arsitektur Data & Database   │  DBMS, SQL, NoSQL          │   │
│  │  3.  Data Modeling                │  ERD, Normalization        │   │
│  │  4.  SQL Advanced                 │  Subquery, Views, Triggers │   │
│  │  5.  Data Integration (ETL)       │  Extract, Transform, Load  │   │
│  │  6.  Data Warehouse               │  Star Schema, Dimensional  │   │
│  │  7.  Big Data                     │  Hadoop, Spark, 5V         │   │
│  │  8.  Data Security                │  Encryption, Access Control│   │
│  │  9.  Master Data Management       │  Golden Record, Governance │   │
│  │  10. Data Analytics               │  BI, Predictive, KPIs      │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  Selamat! Anda telah menyelesaikan mata kuliah Manajemen Data.        │
│                                                                         │
│  "Data is the new oil. It's valuable, but if unrefined                │
│   it cannot really be used." - Clive Humby                            │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```
