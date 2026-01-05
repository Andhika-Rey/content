# File Handling in Python
**Persona:** Dr. Budi Hartono, S.Kom., M.Kom., Ph.D.
**Mata Kuliah:** Pemrograman Dasar Sains Data
**Kode:** 01056
**SKS:** 3
**Semester:** 3
**Tanggal:** 2025-12-14
**Level:** Beginner to Intermediate
**Keywords:** file I/O, read, write, CSV, JSON, context manager, os, pathlib

---

## 1. File Handling Overview

```
FILE HANDLING IN PYTHON

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  File handling = membaca dan menulis data dari/ke file.               │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  BASIC WORKFLOW:                                                       │
│                                                                         │
│  ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐          │
│  │  OPEN   │────►│  READ/  │────►│ PROCESS │────►│  CLOSE  │          │
│  │  FILE   │     │  WRITE  │     │  DATA   │     │  FILE   │          │
│  └─────────┘     └─────────┘     └─────────┘     └─────────┘          │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  FILE MODES:                                                           │
│                                                                         │
│  ┌──────────┬─────────────────────────────────────────────────────┐   │
│  │  Mode    │  Description                                        │   │
│  ├──────────┼─────────────────────────────────────────────────────┤   │
│  │  'r'     │  Read (default) - file must exist                  │   │
│  │  'w'     │  Write - creates new or overwrites existing        │   │
│  │  'a'     │  Append - adds to end of file                      │   │
│  │  'x'     │  Exclusive create - fails if file exists           │   │
│  │  'r+'    │  Read and write                                    │   │
│  │  'w+'    │  Write and read (truncates file)                   │   │
│  │  'a+'    │  Append and read                                   │   │
│  │  'b'     │  Binary mode (add to any mode: 'rb', 'wb')         │   │
│  │  't'     │  Text mode (default)                               │   │
│  └──────────┴─────────────────────────────────────────────────────┘   │
│                                                                         │
│  ─────────────────────────────────────────────────────────────────────  │
│                                                                         │
│  COMMON FILE TYPES FOR DATA SCIENCE:                                   │
│                                                                         │
│  • TXT   - Plain text                                                 │
│  • CSV   - Comma-separated values (tabular data)                     │
│  • JSON  - JavaScript Object Notation (structured data)              │
│  • Excel - .xlsx, .xls (spreadsheets)                                │
│  • Pickle - Python object serialization                              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Basic File Operations

```python
# BASIC FILE OPERATIONS

# ═══════════════════════════════════════════════════════════════════
# READING FILES - Method 1: Traditional
# ═══════════════════════════════════════════════════════════════════
# Open file
file = open("data.txt", "r")

# Read content
content = file.read()       # Read entire file as string
print(content)

# Close file (IMPORTANT!)
file.close()

# ═══════════════════════════════════════════════════════════════════
# READING FILES - Method 2: Context Manager (RECOMMENDED!)
# ═══════════════════════════════════════════════════════════════════
# Automatically closes file even if error occurs
with open("data.txt", "r") as file:
    content = file.read()
    print(content)
# File automatically closed here

# ═══════════════════════════════════════════════════════════════════
# READING METHODS
# ═══════════════════════════════════════════════════════════════════
with open("data.txt", "r") as file:
    # Read entire file
    content = file.read()
    
    # Read one line
    line = file.readline()
    
    # Read all lines as list
    lines = file.readlines()      # ['line1\n', 'line2\n', ...]
    
    # Read n characters
    chars = file.read(100)        # Read first 100 characters

# Iterate line by line (memory efficient for large files)
with open("data.txt", "r") as file:
    for line in file:
        print(line.strip())       # strip() removes \n

# ═══════════════════════════════════════════════════════════════════
# WRITING FILES
# ═══════════════════════════════════════════════════════════════════
# Write mode - creates new or overwrites
with open("output.txt", "w") as file:
    file.write("Hello, World!\n")
    file.write("Python is great!\n")

# Write multiple lines
lines = ["Line 1\n", "Line 2\n", "Line 3\n"]
with open("output.txt", "w") as file:
    file.writelines(lines)

# Append mode - adds to existing
with open("output.txt", "a") as file:
    file.write("This is appended.\n")

# ═══════════════════════════════════════════════════════════════════
# FILE ENCODING
# ═══════════════════════════════════════════════════════════════════
# UTF-8 is recommended for international characters
with open("data.txt", "r", encoding="utf-8") as file:
    content = file.read()

# Handle encoding errors
with open("data.txt", "r", encoding="utf-8", errors="ignore") as file:
    content = file.read()
```

---

## 3. Working with CSV Files

```python
# CSV FILE HANDLING

import csv

# ═══════════════════════════════════════════════════════════════════
# READING CSV
# ═══════════════════════════════════════════════════════════════════
# Sample CSV file: data.csv
# name,age,city
# Alice,25,Jakarta
# Bob,30,Bandung
# Charlie,28,Surabaya

# Using csv.reader (returns list of lists)
with open("data.csv", "r") as file:
    reader = csv.reader(file)
    header = next(reader)         # Get header row
    
    for row in reader:
        print(row)                # ['Alice', '25', 'Jakarta']
        name, age, city = row
        print(f"{name} is {age} years old from {city}")

# Using csv.DictReader (returns list of dicts)
with open("data.csv", "r") as file:
    reader = csv.DictReader(file)
    
    for row in reader:
        print(row)                # {'name': 'Alice', 'age': '25', 'city': 'Jakarta'}
        print(f"{row['name']} is from {row['city']}")

# ═══════════════════════════════════════════════════════════════════
# WRITING CSV
# ═══════════════════════════════════════════════════════════════════
# Using csv.writer
data = [
    ["name", "age", "city"],
    ["Alice", 25, "Jakarta"],
    ["Bob", 30, "Bandung"],
]

with open("output.csv", "w", newline="") as file:
    writer = csv.writer(file)
    writer.writerows(data)        # Write all rows
    # or
    # for row in data:
    #     writer.writerow(row)    # Write one row at a time

# Using csv.DictWriter
data = [
    {"name": "Alice", "age": 25, "city": "Jakarta"},
    {"name": "Bob", "age": 30, "city": "Bandung"},
]

with open("output.csv", "w", newline="") as file:
    fieldnames = ["name", "age", "city"]
    writer = csv.DictWriter(file, fieldnames=fieldnames)
    
    writer.writeheader()          # Write header row
    writer.writerows(data)        # Write all data rows

# ═══════════════════════════════════════════════════════════════════
# CSV OPTIONS
# ═══════════════════════════════════════════════════════════════════
# Custom delimiter (e.g., semicolon for European CSVs)
with open("data.csv", "r") as file:
    reader = csv.reader(file, delimiter=";")
    for row in reader:
        print(row)

# Tab-separated values (TSV)
with open("data.tsv", "r") as file:
    reader = csv.reader(file, delimiter="\t")
```

---

## 4. Working with JSON Files

```python
# JSON FILE HANDLING

import json

# ═══════════════════════════════════════════════════════════════════
# READING JSON
# ═══════════════════════════════════════════════════════════════════
# Sample JSON file: data.json
# {
#     "name": "Alice",
#     "age": 25,
#     "skills": ["Python", "SQL", "ML"],
#     "education": {
#         "degree": "Master",
#         "major": "Data Science"
#     }
# }

# Read from file
with open("data.json", "r") as file:
    data = json.load(file)        # Parse JSON to Python dict

print(data["name"])               # Alice
print(data["skills"])             # ['Python', 'SQL', 'ML']
print(data["education"]["major"]) # Data Science

# Read JSON string
json_string = '{"name": "Bob", "age": 30}'
data = json.loads(json_string)    # Parse JSON string

# ═══════════════════════════════════════════════════════════════════
# WRITING JSON
# ═══════════════════════════════════════════════════════════════════
data = {
    "name": "Charlie",
    "age": 28,
    "skills": ["Java", "C++"],
    "active": True,
    "salary": None
}

# Write to file
with open("output.json", "w") as file:
    json.dump(data, file)

# Write with formatting (pretty print)
with open("output.json", "w") as file:
    json.dump(data, file, indent=4)

# Convert to JSON string
json_string = json.dumps(data, indent=4)
print(json_string)

# ═══════════════════════════════════════════════════════════════════
# JSON OPTIONS
# ═══════════════════════════════════════════════════════════════════
# Sort keys alphabetically
json_string = json.dumps(data, indent=4, sort_keys=True)

# Handle non-ASCII characters
json_string = json.dumps(data, ensure_ascii=False)

# Custom encoder for complex objects
from datetime import datetime

class DateEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, datetime):
            return obj.isoformat()
        return super().default(obj)

data = {"event": "meeting", "date": datetime.now()}
json_string = json.dumps(data, cls=DateEncoder)

# ═══════════════════════════════════════════════════════════════════
# WORKING WITH JSON ARRAYS
# ═══════════════════════════════════════════════════════════════════
# JSON array of objects
students = [
    {"name": "Alice", "grade": 85},
    {"name": "Bob", "grade": 92},
    {"name": "Charlie", "grade": 78}
]

# Write
with open("students.json", "w") as file:
    json.dump(students, file, indent=4)

# Read
with open("students.json", "r") as file:
    students = json.load(file)
    for student in students:
        print(f"{student['name']}: {student['grade']}")
```

---

## 5. Python Pickle

```python
# PICKLE - Python Object Serialization

import pickle

# ═══════════════════════════════════════════════════════════════════
# SAVE PYTHON OBJECTS
# ═══════════════════════════════════════════════════════════════════
# Any Python object can be serialized
data = {
    "list": [1, 2, 3],
    "tuple": (4, 5, 6),
    "set": {7, 8, 9},
    "nested": {"a": [1, 2], "b": [3, 4]}
}

# Save to file
with open("data.pkl", "wb") as file:       # Binary write mode!
    pickle.dump(data, file)

# ═══════════════════════════════════════════════════════════════════
# LOAD PYTHON OBJECTS
# ═══════════════════════════════════════════════════════════════════
with open("data.pkl", "rb") as file:       # Binary read mode!
    loaded_data = pickle.load(file)

print(loaded_data)

# ═══════════════════════════════════════════════════════════════════
# SAVE ML MODELS
# ═══════════════════════════════════════════════════════════════════
# Common use case in Data Science
from sklearn.ensemble import RandomForestClassifier

# Train model
model = RandomForestClassifier()
# model.fit(X_train, y_train)

# Save trained model
with open("model.pkl", "wb") as file:
    pickle.dump(model, file)

# Load model for prediction
with open("model.pkl", "rb") as file:
    loaded_model = pickle.load(file)
# predictions = loaded_model.predict(X_test)

# ═══════════════════════════════════════════════════════════════════
# PICKLE vs JSON
# ═══════════════════════════════════════════════════════════════════
#
# PICKLE:
# + Can serialize any Python object
# + Preserves exact types
# + Binary format (faster, smaller)
# - Python only
# - Not human-readable
# - Security risk (don't load untrusted pickles!)
#
# JSON:
# + Language agnostic
# + Human readable
# + Secure
# - Limited to basic types (dict, list, str, int, float, bool, None)
```

---

## 6. OS and Path Operations

```python
# OS AND PATH OPERATIONS

import os
from pathlib import Path

# ═══════════════════════════════════════════════════════════════════
# OS MODULE
# ═══════════════════════════════════════════════════════════════════
# Current working directory
print(os.getcwd())

# Change directory
# os.chdir("/path/to/directory")

# List directory contents
print(os.listdir("."))              # Current directory
print(os.listdir("data"))           # Specific directory

# Check existence
print(os.path.exists("data.txt"))   # True/False
print(os.path.isfile("data.txt"))   # Is it a file?
print(os.path.isdir("data"))        # Is it a directory?

# Create directory
os.mkdir("new_folder")              # Create single directory
os.makedirs("path/to/new")          # Create nested directories

# Remove
os.remove("file.txt")               # Remove file
os.rmdir("empty_folder")            # Remove empty directory
import shutil
shutil.rmtree("folder")             # Remove directory with contents

# Rename/Move
os.rename("old.txt", "new.txt")

# File information
print(os.path.getsize("data.txt"))  # File size in bytes

# Path manipulation
print(os.path.join("folder", "file.txt"))  # folder/file.txt
print(os.path.basename("/path/to/file.txt"))  # file.txt
print(os.path.dirname("/path/to/file.txt"))   # /path/to
print(os.path.splitext("file.txt"))           # ('file', '.txt')

# ═══════════════════════════════════════════════════════════════════
# PATHLIB (Modern, Object-Oriented)
# ═══════════════════════════════════════════════════════════════════
from pathlib import Path

# Create path object
path = Path("data/file.txt")
path = Path.cwd()                   # Current working directory
path = Path.home()                  # Home directory

# Path operations
print(path.exists())
print(path.is_file())
print(path.is_dir())

# Parts of path
file_path = Path("/home/user/data/file.txt")
print(file_path.name)               # file.txt
print(file_path.stem)               # file
print(file_path.suffix)             # .txt
print(file_path.parent)             # /home/user/data
print(file_path.parts)              # ('/', 'home', 'user', 'data', 'file.txt')

# Join paths
data_dir = Path("data")
file_path = data_dir / "raw" / "data.csv"
print(file_path)                    # data/raw/data.csv

# List directory
for item in Path(".").iterdir():
    print(item)

# Find files with pattern
for csv_file in Path("data").glob("*.csv"):
    print(csv_file)

# Recursive search
for py_file in Path(".").rglob("*.py"):
    print(py_file)

# Create/Remove
Path("new_folder").mkdir(exist_ok=True)
Path("file.txt").touch()            # Create empty file
Path("file.txt").unlink()           # Remove file
```

---

## 7. Working with Large Files

```python
# HANDLING LARGE FILES

# ═══════════════════════════════════════════════════════════════════
# READING LARGE FILES - LINE BY LINE
# ═══════════════════════════════════════════════════════════════════
# Memory efficient - only one line in memory at a time
with open("large_file.txt", "r") as file:
    for line in file:
        process(line)              # Process each line

# ═══════════════════════════════════════════════════════════════════
# READING IN CHUNKS
# ═══════════════════════════════════════════════════════════════════
def read_in_chunks(file_path, chunk_size=1024):
    """Read file in chunks of specified size"""
    with open(file_path, "r") as file:
        while True:
            chunk = file.read(chunk_size)
            if not chunk:
                break
            yield chunk

for chunk in read_in_chunks("large_file.txt"):
    process(chunk)

# ═══════════════════════════════════════════════════════════════════
# READING LARGE CSV WITH PANDAS
# ═══════════════════════════════════════════════════════════════════
import pandas as pd

# Read in chunks
chunk_size = 10000
chunks = []

for chunk in pd.read_csv("large_data.csv", chunksize=chunk_size):
    # Process each chunk
    processed = chunk[chunk["value"] > 100]
    chunks.append(processed)

result = pd.concat(chunks)

# Or process without storing all in memory
for chunk in pd.read_csv("large_data.csv", chunksize=chunk_size):
    save_to_database(chunk)

# ═══════════════════════════════════════════════════════════════════
# WRITING LARGE FILES EFFICIENTLY
# ═══════════════════════════════════════════════════════════════════
# Write in batches
batch_size = 1000
data = get_large_data()             # Generator or iterator

with open("output.txt", "w") as file:
    batch = []
    for item in data:
        batch.append(f"{item}\n")
        if len(batch) >= batch_size:
            file.writelines(batch)
            batch = []
    
    # Write remaining items
    if batch:
        file.writelines(batch)

# ═══════════════════════════════════════════════════════════════════
# MEMORY-MAPPED FILES
# ═══════════════════════════════════════════════════════════════════
import mmap

# Efficient access to large files
with open("large_file.bin", "r+b") as file:
    mm = mmap.mmap(file.fileno(), 0)
    
    # Access like a string
    print(mm[:100])                # First 100 bytes
    
    # Find pattern
    position = mm.find(b"pattern")
    
    mm.close()
```

---

## 8. Exception Handling for Files

```python
# ERROR HANDLING FOR FILE OPERATIONS

# ═══════════════════════════════════════════════════════════════════
# BASIC ERROR HANDLING
# ═══════════════════════════════════════════════════════════════════
try:
    with open("nonexistent.txt", "r") as file:
        content = file.read()
except FileNotFoundError:
    print("File not found!")
except PermissionError:
    print("Permission denied!")
except Exception as e:
    print(f"Error: {e}")

# ═══════════════════════════════════════════════════════════════════
# COMPLETE ERROR HANDLING
# ═══════════════════════════════════════════════════════════════════
def read_file_safe(filepath):
    """Safely read file with error handling"""
    try:
        with open(filepath, "r", encoding="utf-8") as file:
            return file.read()
    except FileNotFoundError:
        print(f"Error: File '{filepath}' not found")
        return None
    except PermissionError:
        print(f"Error: Permission denied for '{filepath}'")
        return None
    except UnicodeDecodeError:
        print(f"Error: Unable to decode '{filepath}'")
        return None
    except Exception as e:
        print(f"Error reading file: {e}")
        return None

# ═══════════════════════════════════════════════════════════════════
# CHECK BEFORE OPENING
# ═══════════════════════════════════════════════════════════════════
import os
from pathlib import Path

def safe_read(filepath):
    path = Path(filepath)
    
    if not path.exists():
        raise FileNotFoundError(f"File not found: {filepath}")
    
    if not path.is_file():
        raise ValueError(f"Not a file: {filepath}")
    
    if not os.access(filepath, os.R_OK):
        raise PermissionError(f"Cannot read: {filepath}")
    
    with open(filepath, "r") as file:
        return file.read()

# ═══════════════════════════════════════════════════════════════════
# TRY-EXCEPT-ELSE-FINALLY
# ═══════════════════════════════════════════════════════════════════
try:
    file = open("data.txt", "r")
    content = file.read()
except FileNotFoundError:
    print("File not found")
else:
    # Runs only if no exception
    process(content)
finally:
    # Always runs (cleanup)
    if 'file' in locals() and not file.closed:
        file.close()
```

---

## 9. Practical Examples

```python
# PRACTICAL FILE HANDLING EXAMPLES

# ═══════════════════════════════════════════════════════════════════
# CONFIG FILE READER
# ═══════════════════════════════════════════════════════════════════
def load_config(config_path):
    """Load configuration from JSON file"""
    import json
    from pathlib import Path
    
    path = Path(config_path)
    
    if not path.exists():
        return {}
    
    with open(path, "r") as file:
        return json.load(file)

def save_config(config, config_path):
    """Save configuration to JSON file"""
    import json
    
    with open(config_path, "w") as file:
        json.dump(config, file, indent=4)

# ═══════════════════════════════════════════════════════════════════
# LOG FILE HANDLER
# ═══════════════════════════════════════════════════════════════════
from datetime import datetime

def log_message(message, log_file="app.log"):
    """Append timestamped message to log file"""
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    
    with open(log_file, "a") as file:
        file.write(f"[{timestamp}] {message}\n")

def read_last_n_lines(filepath, n=10):
    """Read last n lines from file"""
    with open(filepath, "r") as file:
        lines = file.readlines()
        return lines[-n:]

# ═══════════════════════════════════════════════════════════════════
# DATA PIPELINE
# ═══════════════════════════════════════════════════════════════════
import csv
import json
from pathlib import Path

def csv_to_json(csv_path, json_path):
    """Convert CSV file to JSON"""
    data = []
    
    with open(csv_path, "r") as csv_file:
        reader = csv.DictReader(csv_file)
        for row in reader:
            data.append(row)
    
    with open(json_path, "w") as json_file:
        json.dump(data, json_file, indent=4)
    
    return len(data)

def merge_csv_files(input_files, output_file):
    """Merge multiple CSV files into one"""
    all_data = []
    header = None
    
    for filepath in input_files:
        with open(filepath, "r") as file:
            reader = csv.reader(file)
            file_header = next(reader)
            
            if header is None:
                header = file_header
            
            for row in reader:
                all_data.append(row)
    
    with open(output_file, "w", newline="") as file:
        writer = csv.writer(file)
        writer.writerow(header)
        writer.writerows(all_data)

# ═══════════════════════════════════════════════════════════════════
# FILE WATCHER
# ═══════════════════════════════════════════════════════════════════
import time
from pathlib import Path

def watch_file(filepath, interval=1):
    """Watch file for changes"""
    path = Path(filepath)
    last_modified = path.stat().st_mtime
    
    print(f"Watching {filepath}...")
    
    while True:
        current_modified = path.stat().st_mtime
        
        if current_modified != last_modified:
            print(f"File changed at {datetime.now()}")
            last_modified = current_modified
        
        time.sleep(interval)
```

---

## 10. Latihan

### Latihan 1: Basic File Operations

```
SOAL:

1. Buat program yang:
   - Membaca file teks
   - Menghitung jumlah baris, kata, dan karakter
   - Menampilkan statistik

2. Buat program copy file:
   - Input: source path dan destination path
   - Copy isi file dari source ke destination
   - Handle errors (file not found, permission, etc.)
```

### Latihan 2: CSV and JSON

```
SOAL:

1. Buat program yang:
   - Membaca CSV file berisi data mahasiswa (nim, nama, nilai)
   - Menghitung rata-rata nilai
   - Menampilkan 3 mahasiswa dengan nilai tertinggi
   - Menyimpan hasil ke file baru

2. Buat program inventory:
   - Data disimpan di JSON file
   - Fungsi: add_item, remove_item, update_quantity, list_items
   - Data persist ke file
```

---

## 11. Rangkuman

```
RINGKASAN FILE HANDLING

┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│  1. BASIC OPERATIONS                                                   │
│     with open(path, mode) as file:                                    │
│     Modes: r, w, a, x, rb, wb                                         │
│                                                                         │
│  2. READING                                                            │
│     file.read()      - entire file                                    │
│     file.readline()  - one line                                       │
│     file.readlines() - all lines as list                              │
│     for line in file - iterate (memory efficient)                     │
│                                                                         │
│  3. WRITING                                                            │
│     file.write(str)     - write string                                │
│     file.writelines([]) - write list of strings                      │
│                                                                         │
│  4. CSV                                                                │
│     csv.reader(), csv.writer()                                        │
│     csv.DictReader(), csv.DictWriter()                               │
│                                                                         │
│  5. JSON                                                               │
│     json.load(file), json.dump(data, file)                           │
│     json.loads(string), json.dumps(data)                             │
│                                                                         │
│  6. PICKLE                                                             │
│     pickle.dump(obj, file), pickle.load(file)                        │
│     For Python objects and ML models                                  │
│                                                                         │
│  7. PATH OPERATIONS                                                    │
│     os module and pathlib (Path)                                      │
│     mkdir, rmdir, exists, glob                                        │
│                                                                         │
│  8. ERROR HANDLING                                                     │
│     try-except for FileNotFoundError, PermissionError               │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 12. Referensi

1. Python Official - File I/O: https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files
2. Real Python - File Handling: https://realpython.com/read-write-files-python/

---

## 13. Materi Selanjutnya

Pada pertemuan berikutnya, kita akan membahas:

**NumPy Basics**
- Array creation and manipulation
- Mathematical operations
- Broadcasting
- Statistical functions
