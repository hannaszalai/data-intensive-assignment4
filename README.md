
# Data-Intensive Systems - Assignment 4

## Hanna Szalai

A small Python application that demonstrates how data can be split and replicated across a SQL database (SQLite) and a NoSQL document store (TinyDB), with a Streamlit web interface for browsing, searching, and editing records.
---

## Video Demo

[![Assignment 4 Video](https://img.youtube.com/vi/tOHIYRBaVEA/hqdefault.jpg)](https://youtu.be/tOHIYRBaVEA)

---

## Project Structure

```
data-intensive-assignment3/
├── Sales_transactions_2022_2025.csv  # source dataset (18,045 rows of sales transactions)
├── init_db.py                        # splits the CSV and loads it into the two databases
├── app.py                            # Streamlit web application
├── requirements.txt                  # Python dependencies
├── sql_database.db                   # created by init_db.py (SQLite)
├── nosql_database.json               # created by init_db.py (TinyDB)
└── README.md
```

---

## Databases Used

| Database | Technology | File |
|----------|-----------|------|
| SQL      | SQLite (`sqlite3` stdlib) | `sql_database.db` |
| NoSQL    | TinyDB (`tinydb`) | `nosql_database.json` |

SQLite is a relational database that stores rows in a table with strict column types.  
TinyDB is a lightweight document store where each record is a JSON object

---

## Data Split (1/3 Rule)

The 18,045-row CSV is divided into three equal parts of 6,015 rows each:

| Partition | Row IDs | Stored in |
|-----------|---------|-----------|
| Part 1    | 1 – 6,015     | SQL only |
| Part 2    | 6,016 – 12,030 | NoSQL only |
| Part 3    | 12,031 – 18,045 | **Both** (replicated data) |

This means:
- SQL holds 12,030 rows total (Part 1 + Part 3).
- NoSQL holds 12,030 rows total (Part 2 + Part 3).
- Part 3 is the overlapping replicated set used to demonstrate replication protocols.

---

## Setup & Installation

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Initialise the databases

Make sure `Sales_transactions_2022_2025.csv` is in the project folder, then run:

```bash
python init_db.py
```

This clears any old database files and re-loads them from scratch. Expected output:

```
Database initialisation complete.
  CSV rows total : 18045
  SQL only       : 6015 rows  (ids 1 - 6015)
  NoSQL only     : 6015 rows  (ids 6016 - 12030)
  Both (replicated): 6015 rows  (ids 12031 - 18045)
  SQL total rows : 12030
  NoSQL total rows: 12030
```

### 3. Run the app

```bash
streamlit run app.py
```

The app opens automatically at `http://localhost:8501`.

---

## Application Features

### View Modes (sidebar dropdown)

- **SQL Database Only** – queries only SQLite and shows those records.
- **NoSQL Database Only** – queries only TinyDB and shows those records.
- **All Databases (Combined View)** – merges both sources, deduplicates by record ID, and adds a `Source` column showing `SQL`, `NoSQL`, or `Both (Replicated)`.

### Search

Type any keyword in the sidebar search box to filter records across all text columns (customer name, city, product name, order status, etc.) or by record ID.

### Edit a Record

1. Enter a record ID in the "Edit a Record" section and click **Load Record**.
2. Modify the editable fields in the form.
3. Click **Save Changes**.

If the record exists in only one database, there is an option to also replicate it to the other database (user-initiated replication).

### Replication Protocol

Select the protocol with the radio button in the sidebar:

**Eager (Synchronous) Replication**  
Both SQL and NoSQL are updated in the same operation before the success message is shown. Used for replicated records (IDs 12,031–18,045).

**Lazy (Asynchronous) Replication**  
SQL (primary) is updated first and the success message is shown immediately. The NoSQL replica is updated after a simulated 2-second delay in a background thread. A log entry confirms when the replica is done.

### Replication Log

A text area at the bottom of the page records every update with a timestamp and a description of what was replicated and how. The log can be cleared with the **Clear log** button.

---

## Notes

- Re-running `init_db.py` at any time resets both databases to their original state.
- TinyDB requires no background server — it reads and writes a plain JSON file.
