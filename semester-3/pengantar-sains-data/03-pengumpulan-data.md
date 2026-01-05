# Pengumpulan Data
**Persona:** Dr. Maya Kartika, S.Si., M.Sc., Ph.D.
**Mata Kuliah:** Pengantar Sains Data
**Kode:** 01055
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Beginner to Intermediate
**Keywords:** data collection, web scraping, API, REST, Pandas, database, SQL, data import, BeautifulSoup

---

## 1. Metode Pengumpulan Data

```
DATA COLLECTION METHODS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│                        DATA COLLECTION METHODS                         │
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │                                                                    │ │
│  │  ┌──────────────────┐    ┌──────────────────┐                    │ │
│  │  │    PRIMARY       │    │    SECONDARY     │                    │ │
│  │  │     DATA         │    │      DATA        │                    │ │
│  │  │                  │    │                  │                    │ │
│  │  │ • Surveys        │    │ • Existing DB    │                    │ │
│  │  │ • Experiments    │    │ • Public datasets│                    │ │
│  │  │ • Observations   │    │ • APIs           │                    │ │
│  │  │ • IoT sensors    │    │ • Web scraping   │                    │ │
│  │  │ • Interviews     │    │ • Research data  │                    │ │
│  │  └──────────────────┘    └──────────────────┘                    │ │
│  │         │                         │                                │ │
│  │         │                         │                                │ │
│  │         ▼                         ▼                                │ │
│  │  ┌───────────────────────────────────────────────────────────┐   │ │
│  │  │              DATA SCIENCE PROJECT                         │   │ │
│  │  └───────────────────────────────────────────────────────────┘   │ │
│  │                                                                    │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  PRIMARY DATA:                                                         │
│  • Collected directly by researcher                                   │
│  • Fresh, specific to research question                               │
│  • More expensive and time-consuming                                  │
│                                                                         │
│  SECONDARY DATA:                                                       │
│  • Already collected by someone else                                  │
│  • Faster and cheaper to obtain                                       │
│  • May not perfectly fit research needs                               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Membaca File dengan Pandas

```
PANDAS FOR DATA IMPORT

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Pandas adalah library Python utama untuk manipulasi data tabular.     │
│                                                                         │
│  Installation:                                                         │
│  pip install pandas                                                    │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  READING CSV FILES:                                                    │
│  ──────────────────                                                    │
│                                                                         │
│  import pandas as pd                                                   │
│                                                                         │
│  # Basic read                                                          │
│  df = pd.read_csv('data.csv')                                          │
│                                                                         │
│  # With options                                                        │
│  df = pd.read_csv('data.csv',                                          │
│                   sep=',',           # delimiter                       │
│                   header=0,          # row number for headers          │
│                   index_col='id',    # column to use as index          │
│                   usecols=['col1', 'col2'],  # specific columns        │
│                   na_values=['NA', 'missing'],  # treat as NaN         │
│                   encoding='utf-8')  # file encoding                   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  READING EXCEL FILES:                                                  │
│  ────────────────────                                                  │
│                                                                         │
│  # pip install openpyxl                                                │
│  df = pd.read_excel('data.xlsx')                                       │
│  df = pd.read_excel('data.xlsx', sheet_name='Sheet2')                  │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  READING JSON FILES:                                                   │
│  ───────────────────                                                   │
│                                                                         │
│  df = pd.read_json('data.json')                                        │
│  df = pd.read_json('data.json', orient='records')                      │
│                                                                         │
│  # Nested JSON                                                         │
│  from pandas import json_normalize                                     │
│  df = json_normalize(json_data, record_path=['items'])                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.1 Quick Data Exploration

```python
# After loading data, explore it:

import pandas as pd

df = pd.read_csv('sales_data.csv')

# First look at the data
print(df.head())        # First 5 rows
print(df.tail())        # Last 5 rows
print(df.shape)         # (rows, columns)
print(df.columns)       # Column names
print(df.dtypes)        # Data types
print(df.info())        # Summary info
print(df.describe())    # Statistics for numeric columns

# Check for missing values
print(df.isnull().sum())
```

---

## 3. Mengakses Database dengan SQL

```
DATABASE ACCESS

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Python dapat terhubung ke berbagai database menggunakan connectors.   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  SQLITE (File-based, no server):                                       │
│  ────────────────────────────────                                      │
│                                                                         │
│  import sqlite3                                                        │
│  import pandas as pd                                                   │
│                                                                         │
│  # Connect to database                                                 │
│  conn = sqlite3.connect('database.db')                                 │
│                                                                         │
│  # Read data with SQL query                                            │
│  query = """                                                           │
│      SELECT name, age, city                                            │
│      FROM customers                                                    │
│      WHERE age > 25                                                    │
│  """                                                                   │
│  df = pd.read_sql_query(query, conn)                                   │
│                                                                         │
│  # Don't forget to close connection                                    │
│  conn.close()                                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  MYSQL:                                                                │
│  ──────                                                                │
│                                                                         │
│  # pip install mysql-connector-python                                  │
│  import mysql.connector                                                │
│                                                                         │
│  conn = mysql.connector.connect(                                       │
│      host='localhost',                                                 │
│      user='username',                                                  │
│      password='password',                                              │
│      database='mydb'                                                   │
│  )                                                                     │
│                                                                         │
│  df = pd.read_sql_query("SELECT * FROM users", conn)                   │
│  conn.close()                                                          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  USING SQLALCHEMY (Recommended):                                       │
│  ────────────────────────────────                                      │
│                                                                         │
│  # pip install sqlalchemy                                              │
│  from sqlalchemy import create_engine                                  │
│                                                                         │
│  # Connection string format                                            │
│  engine = create_engine('sqlite:///database.db')                       │
│  engine = create_engine('mysql://user:pass@localhost/db')              │
│  engine = create_engine('postgresql://user:pass@localhost/db')         │
│                                                                         │
│  df = pd.read_sql_query("SELECT * FROM table", engine)                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Web APIs dan REST

```
WEB APIs

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  API (Application Programming Interface) memungkinkan aplikasi         │
│  berkomunikasi satu sama lain.                                         │
│                                                                         │
│  REST API menggunakan HTTP methods: GET, POST, PUT, DELETE             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HOW API WORKS:                                                        │
│                                                                         │
│  ┌─────────────┐                           ┌─────────────┐             │
│  │   Client    │   HTTP Request (GET)      │   Server    │             │
│  │  (Python)   │──────────────────────────►│   (API)     │             │
│  │             │                           │             │             │
│  │             │   HTTP Response (JSON)    │             │             │
│  │             │◄──────────────────────────│             │             │
│  └─────────────┘                           └─────────────┘             │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  USING REQUESTS LIBRARY:                                               │
│  ─────────────────────────                                             │
│                                                                         │
│  import requests                                                       │
│  import pandas as pd                                                   │
│                                                                         │
│  # Simple GET request                                                  │
│  response = requests.get('https://api.example.com/data')               │
│                                                                         │
│  # Check status                                                        │
│  print(response.status_code)  # 200 = OK                              │
│                                                                         │
│  # Get JSON data                                                       │
│  data = response.json()                                                │
│                                                                         │
│  # Convert to DataFrame                                                │
│  df = pd.DataFrame(data)                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  API WITH PARAMETERS:                                                  │
│  ────────────────────                                                  │
│                                                                         │
│  params = {                                                            │
│      'api_key': 'your_api_key',                                        │
│      'city': 'Jakarta',                                                │
│      'limit': 100                                                      │
│  }                                                                     │
│  response = requests.get('https://api.example.com/weather',           │
│                          params=params)                                │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  HANDLING ERRORS:                                                      │
│  ────────────────                                                      │
│                                                                         │
│  response = requests.get(url)                                          │
│  if response.status_code == 200:                                       │
│      data = response.json()                                            │
│  elif response.status_code == 404:                                     │
│      print("Not found")                                                │
│  else:                                                                 │
│      print(f"Error: {response.status_code}")                           │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 4.1 Real API Example

```python
# Example: Fetching data from a public API

import requests
import pandas as pd

# JSONPlaceholder - Free fake API for testing
url = "https://jsonplaceholder.typicode.com/users"

response = requests.get(url)

if response.status_code == 200:
    users = response.json()
    
    # Create DataFrame
    df = pd.DataFrame(users)
    
    print(df[['id', 'name', 'email', 'phone']].head())
    
    # Output:
    #    id          name                     email         phone
    # 0   1  Leanne Graham        Sincere@april.biz  1-770-736-8031
    # 1   2   Ervin Howell       Shanna@melissa.tv  010-692-6593
    # ...

else:
    print(f"Error: {response.status_code}")
```

---

## 5. Web Scraping

```
WEB SCRAPING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Web Scraping = mengekstrak data dari halaman web.                     │
│                                                                         │
│  ⚠ ETHICAL CONSIDERATIONS:                                            │
│  • Check robots.txt                                                    │
│  • Read Terms of Service                                               │
│  • Don't overload servers                                              │
│  • Respect rate limits                                                 │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  TOOLS:                                                                │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ Tool           │ Use Case                                       │   │
│  ├────────────────┼────────────────────────────────────────────────┤   │
│  │ BeautifulSoup  │ Parse HTML, simple scraping                   │   │
│  │ Scrapy         │ Large-scale scraping, framework               │   │
│  │ Selenium       │ Dynamic pages, JavaScript rendered            │   │
│  │ Playwright     │ Modern alternative to Selenium                │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BEAUTIFULSOUP BASICS:                                                 │
│  ─────────────────────                                                 │
│                                                                         │
│  pip install beautifulsoup4 requests                                   │
│                                                                         │
│  from bs4 import BeautifulSoup                                         │
│  import requests                                                       │
│                                                                         │
│  # Get the webpage                                                     │
│  url = "https://example.com"                                           │
│  response = requests.get(url)                                          │
│  html = response.text                                                  │
│                                                                         │
│  # Parse HTML                                                          │
│  soup = BeautifulSoup(html, 'html.parser')                             │
│                                                                         │
│  # Find elements                                                       │
│  title = soup.find('title').text                                       │
│  links = soup.find_all('a')                                            │
│  div = soup.find('div', class_='content')                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 5.1 Web Scraping Example

```python
# Example: Scraping a simple webpage

from bs4 import BeautifulSoup
import requests
import pandas as pd

# Fetch the page
url = "https://quotes.toscrape.com"
response = requests.get(url)
soup = BeautifulSoup(response.text, 'html.parser')

# Find all quotes
quotes = soup.find_all('div', class_='quote')

data = []
for quote in quotes:
    text = quote.find('span', class_='text').text
    author = quote.find('small', class_='author').text
    tags = [tag.text for tag in quote.find_all('a', class_='tag')]
    
    data.append({
        'quote': text,
        'author': author,
        'tags': ', '.join(tags)
    })

# Create DataFrame
df = pd.DataFrame(data)
print(df.head())

# Save to CSV
df.to_csv('quotes.csv', index=False)
```

### 5.2 HTML Structure

```
HTML STRUCTURE FOR SCRAPING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  Understanding HTML to find the right elements:                        │
│                                                                         │
│  <html>                                                                │
│    <head>                                                              │
│      <title>Page Title</title>                                         │
│    </head>                                                             │
│    <body>                                                              │
│      <div class="container">                                           │
│        <h1 id="main-title">Welcome</h1>                                │
│        <div class="products">                                          │
│          <div class="product">                                         │
│            <span class="name">Product A</span>                         │
│            <span class="price">$10</span>                              │
│          </div>                                                        │
│          <div class="product">                                         │
│            <span class="name">Product B</span>                         │
│            <span class="price">$20</span>                              │
│          </div>                                                        │
│        </div>                                                          │
│      </div>                                                            │
│    </body>                                                             │
│  </html>                                                               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FINDING ELEMENTS:                                                     │
│                                                                         │
│  soup.find('title')                    # <title>Page Title</title>    │
│  soup.find('h1', id='main-title')      # <h1 id="main-title">...      │
│  soup.find_all('div', class_='product')  # List of product divs       │
│  soup.select('.products .product')     # CSS selector                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 6. Public Data Sources

```
PUBLIC DATA SOURCES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │ Source                    │ URL / Description                    │ │
│  ├───────────────────────────┼───────────────────────────────────────│ │
│  │ Kaggle                    │ kaggle.com/datasets                  │ │
│  │                           │ ML competitions, diverse datasets    │ │
│  ├───────────────────────────┼───────────────────────────────────────│ │
│  │ UCI ML Repository         │ archive.ics.uci.edu/ml               │ │
│  │                           │ Classic ML datasets                  │ │
│  ├───────────────────────────┼───────────────────────────────────────│ │
│  │ Google Dataset Search     │ datasetsearch.research.google.com    │ │
│  │                           │ Search across many sources           │ │
│  ├───────────────────────────┼───────────────────────────────────────│ │
│  │ Data.gov                  │ data.gov (US government)             │ │
│  │                           │ data.go.id (Indonesia)               │ │
│  ├───────────────────────────┼───────────────────────────────────────│ │
│  │ World Bank                │ data.worldbank.org                   │ │
│  │                           │ Development indicators               │ │
│  ├───────────────────────────┼───────────────────────────────────────│ │
│  │ Awesome Public Datasets   │ github.com/awesomedata               │ │
│  │                           │ Curated list on GitHub               │ │
│  └───────────────────────────┴───────────────────────────────────────┘ │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  POPULAR BUILT-IN DATASETS (for learning):                             │
│                                                                         │
│  from sklearn.datasets import load_iris, load_boston, load_digits     │
│  from seaborn import load_dataset                                      │
│                                                                         │
│  # Scikit-learn                                                        │
│  iris = load_iris()                                                    │
│  X, y = iris.data, iris.target                                         │
│                                                                         │
│  # Seaborn                                                             │
│  tips = load_dataset('tips')                                           │
│  titanic = load_dataset('titanic')                                     │
│  penguins = load_dataset('penguins')                                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. Best Practices

```
DATA COLLECTION BEST PRACTICES

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. DOCUMENT YOUR DATA SOURCE                                          │
│     ─────────────────────────                                          │
│     • Where did the data come from?                                   │
│     • When was it collected?                                          │
│     • What transformations were applied?                              │
│                                                                         │
│  2. CHECK DATA IMMEDIATELY                                             │
│     ─────────────────────────                                          │
│     df.shape         # Dimensions                                      │
│     df.info()        # Data types, missing values                      │
│     df.head()        # Sample rows                                     │
│     df.describe()    # Statistics                                      │
│                                                                         │
│  3. HANDLE ERRORS GRACEFULLY                                           │
│     ───────────────────────────                                        │
│     try:                                                               │
│         response = requests.get(url, timeout=10)                       │
│         response.raise_for_status()                                    │
│     except requests.exceptions.RequestException as e:                 │
│         print(f"Error: {e}")                                           │
│                                                                         │
│  4. RESPECT RATE LIMITS                                                │
│     ─────────────────────                                              │
│     import time                                                        │
│     for url in urls:                                                   │
│         response = requests.get(url)                                   │
│         time.sleep(1)  # Wait 1 second between requests               │
│                                                                         │
│  5. SAVE RAW DATA                                                      │
│     ──────────────                                                     │
│     • Always keep original data untouched                             │
│     • Work on copies for processing                                   │
│                                                                         │
│  6. USE VERSION CONTROL                                                │
│     ────────────────────                                               │
│     • Track changes to data scripts                                   │
│     • Consider DVC for large datasets                                 │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 8. Latihan

### Latihan 1: Membaca File

```
SOAL:

1. Download dataset "iris.csv" dari Kaggle atau gunakan
   seaborn's built-in dataset.

2. Load dataset menggunakan Pandas.

3. Tampilkan:
   a) 10 baris pertama
   b) Ukuran dataset (rows × columns)
   c) Tipe data setiap kolom
   d) Statistik deskriptif
```

### Latihan 2: API

```
SOAL:

Gunakan API JSONPlaceholder (https://jsonplaceholder.typicode.com):

1. Ambil data dari endpoint /posts
2. Konversikan ke DataFrame
3. Hitung berapa banyak post per userId
4. Simpan hasilnya ke file CSV
```

### Latihan 3: Web Scraping

```
SOAL:

Scrape halaman https://quotes.toscrape.com:

1. Ekstrak semua quotes beserta author-nya
2. Simpan ke DataFrame dengan kolom: quote, author
3. Hitung author mana yang paling banyak dikutip
4. Export ke file JSON
```

---

## 9. Rangkuman

```
RINGKASAN PENGUMPULAN DATA

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. METODE PENGUMPULAN                                                 │
│     • Primary: Survey, eksperimen, observasi                          │
│     • Secondary: Database, API, public datasets                       │
│                                                                         │
│  2. PANDAS UNTUK FILE                                                  │
│     • read_csv(), read_excel(), read_json()                           │
│     • Exploratory: head(), info(), describe()                         │
│                                                                         │
│  3. DATABASE ACCESS                                                    │
│     • SQLite, MySQL, PostgreSQL                                       │
│     • pd.read_sql_query() dengan connection                           │
│     • SQLAlchemy untuk abstraksi                                      │
│                                                                         │
│  4. WEB APIs                                                           │
│     • requests library untuk HTTP calls                               │
│     • JSON response → DataFrame                                        │
│     • Handle parameters dan errors                                     │
│                                                                         │
│  5. WEB SCRAPING                                                       │
│     • BeautifulSoup untuk parsing HTML                                │
│     • Find elements by tag, class, id                                 │
│     • ⚠ Respect robots.txt dan rate limits                           │
│                                                                         │
│  6. PUBLIC SOURCES                                                     │
│     • Kaggle, UCI ML, Government data                                 │
│     • Built-in: sklearn.datasets, seaborn                             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10. Referensi

1. McKinney, W. (2022). *Python for Data Analysis* (3rd ed.). O'Reilly Media.
2. Mitchell, R. (2018). *Web Scraping with Python* (2nd ed.). O'Reilly Media.
3. Pandas Documentation: https://pandas.pydata.org/docs/
4. Requests Documentation: https://docs.python-requests.org/

---

## 11. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**Data Cleaning**
- Handling missing values
- Removing duplicates
- Data type conversion
- Outlier detection
- Data transformation
