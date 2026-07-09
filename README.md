# Institute Analytics Mini Warehouse
### ABC Engineering College — Analytics Dashboard
**Submitted for:** Machine Test Assignment — Data Analytics / Data Engineering Intern


---

## 1. Project Overview

This project is a small end-to-end analytics system built for a fictional demo institute,
**ABC Engineering College**. It covers admissions, academics, attendance, placements,
faculty strength, and NAAC/NIRF-style quality metrics — allowing management to understand
institute performance through a single interactive dashboard.

The system follows a complete data pipeline:

```
Synthetic Data Generation  →  ETL (clean & load)  →  Columnar/OLAP Database  →  API  →  Dashboard
     (Python + Faker)          (Python + DuckDB)        (DuckDB)              (Flask)   (HTML/JS/Chart.js)
```

---

## 2. Dataset

**Source:** Synthetic (self-generated) data, created using Python's `Faker` library.

**Why synthetic data was used:** Real institute-level data (individual student marks, attendance,
placement records) is private and not available through open datasets such as Kaggle or NIRF/NAAC
public disclosures at the individual-record level. To keep the project realistic, honest, and
timely, synthetic data was generated to statistically resemble patterns typically seen in
NIRF/NAAC/IQAC public reports (student-faculty ratios, placement percentages, grading patterns).

**Assumptions made (documented per assignment requirement):**
- 4 departments: Computer Science, Mechanical, Electronics, Civil
- 80 students admitted per department per year
- Admission years covered: 2020–2024
- 15 faculty members per department (60 total)
- Attendance recorded across 6 representative months per student
- Only 2020–2021 admission batches are treated as "placed" (since later batches haven't graduated yet)
- Quality metrics (NAAC grade, NIRF rank, research count) generated per department per year

**Generation script:** `generate_data.py` — creates 8 CSV files inside the `/data` folder.

---

## 3. Database Design (Schema)

**Database used:** **DuckDB** — a genuine columnar/OLAP database (same storage family as
ClickHouse/BigQuery), chosen over MSSQL because it requires no server installation, runs as a
single local file, and uses standard SQL — making it ideal for a fast, reliable local setup
without Windows installation issues.

**8 tables designed**, matching the assignment's minimum requirement:

| Table | Purpose | Key Relationships |
|---|---|---|
| `departments` | Master list of academic departments | Referenced by faculty, students, quality_metrics |
| `faculty` | Faculty details, designation, qualification, research count | Linked to `departments` via `dept_id` |
| `students` | Student master data (gender, category, batch) | Linked to `departments` via `dept_id` |
| `admissions` | Year-wise admission records | Linked to `students` and `departments` |
| `attendance` | Monthly attendance percentage per student | Linked to `students` |
| `exam_results` | Semester-wise marks and pass/fail status | Linked to `students` |
| `placements` | Placement outcome, company, package | Linked to `students` |
| `quality_metrics` | NAAC/NIRF-style indicators per department per year | Linked to `departments` |

Full table definitions are in `schema.sql`.

---

## 4. ETL Process

**Script:** `load_data.py`

**Steps performed:**
1. Executes `schema.sql` to create all 8 tables (safe to re-run, uses `IF NOT EXISTS`).
2. Clears any existing rows in each table (`DELETE FROM table`) to avoid duplicate inserts on repeat runs — ensures the ETL is **repeatable**.
3. Loads each CSV file directly into its corresponding table using DuckDB's native `read_csv_auto()`.
4. Prints row counts loaded per table, so any load failure is immediately visible.
5. Runs basic **data quality checks**: counts of null student names and duplicate student IDs, to catch data issues early (satisfies the "Data quality" bonus criterion).

**Result after running:**
| Table | Rows Loaded |
|---|---|
| departments | 4 |
| faculty | 60 |
| students | 1,600 |
| admissions | 1,600 |
| attendance | 9,600 |
| exam_results | 3,200 |
| placements | 640 |
| quality_metrics | 20 |

---

## 5. SQL Analytics Queries

10 management-level SQL queries were written (exceeding the minimum requirement of 8), covering
every dashboard view required by the assignment. Full queries are in `queries.sql`. Summary:

1. Overview — total students, departments, faculty
2. Overview — overall pass percentage
3. Admissions — year-wise admission counts
4. Admissions — program-wise and gender-wise split
5. Academics — department-wise average marks
6. Attendance — department-wise average attendance
7. Attendance — low-attendance watchlist (below 65%)
8. Placements — placement rate and average package by batch
9. Placements — top recruiting companies
10. Quality — NAAC grade, NIRF rank, and student-faculty ratio by department

---

## 6. API Layer

**Tech:** Flask (Python), with CORS enabled so the dashboard can call it from the browser.

**Endpoints exposed** (`app.py`):
```
GET /api/overview
GET /api/admissions
GET /api/admissions_by_program
GET /api/academics
GET /api/attendance
GET /api/low_attendance
GET /api/placements
GET /api/recruiters
GET /api/quality
```
Each endpoint runs a live SQL query against `institute.duckdb` and returns JSON — no chart values
are hardcoded in the dashboard, satisfying that requirement directly.

---

## 7. Dashboard

**Tech:** HTML, CSS, JavaScript, Chart.js (via CDN — no build tools needed).

**Views implemented** (matching the assignment's dashboard table exactly):

| View | What it shows |
|---|---|
| Overview | Total students, departments, faculty, pass %, placement % (KPI cards) |
| Admissions | Year-wise admission trend + program/gender split |
| Academics | Department-wise average marks |
| Attendance | Department-wise average attendance + low-attendance student watchlist |
| Placements | Batch-wise placement rate trend + top recruiters |
| Quality | NAAC grade, NIRF rank, student-faculty ratio table with interpretation note |

The dashboard fetches all data live from the Flask API at runtime.

---

## 8. NIRF / NAAC / IQAC Integration

The **Quality** view directly reports:
- **Student-Faculty Ratio** — lower is generally better (more individual attention per student), a core NIRF parameter.
- **NAAC Grade** (A++, A+, A, B++) — accreditation quality grade from institutional audits.
- **NIRF Rank** — simulated ranking indicator per department.
- **Research Count** — number of published research papers, reflecting research output strength.

A short interpretation line is auto-generated on the dashboard identifying the department with
the strongest student-faculty ratio for the most recent data year.

---

## 9. How to Run This Project Locally

**Prerequisites:** Python 3.9+, pip

**Setup steps:**
```bash
# 1. Install dependencies
pip install duckdb pandas faker flask flask-cors

# 2. Generate synthetic data (creates CSVs in /data)
python generate_data.py

# 3. Load data into the DuckDB database
python load_data.py

# 4. Start the API server (leave this terminal running)
python app.py

# 5. In a SECOND terminal, serve the dashboard as a proper web page
#    (required because browsers block file:// pages from making API calls)
python -m http.server 8000

# 6. Open in your browser:
http://127.0.0.1:8000/dashboard.html
```

**Note:** Two terminals must run simultaneously — one for the Flask API (port 5000) and one for
serving the dashboard (port 8000).

---

## 10. Known Limitations

- Data is synthetic, not sourced from a real institute, due to the private nature of individual
  student records. This is documented transparently rather than presented as real data.
- The API has no authentication layer — acceptable for a local learning/demo project, but would
  need securing before any production use.
- Dashboard filtering (e.g., filter-by-department across all views) is minimal due to the 1-day
  build timeline; charts currently show aggregate views across all departments together, with
  department-level low-attendance and recruiter detail available in table form.
- Placement records are only generated for 2020–2021 admission batches, since later batches are
  assumed not yet graduated — this is a modeling simplification, not a data error.
- Tested locally on Windows using DuckDB; MSSQL fallback was not required as DuckDB installed
  and ran without issues.

---

## 11. Problems Faced During Development (for live demo discussion)

- Initial run of `load_data.py` failed with a `FileNotFoundError` because the `/data` subfolder
  had not yet been created — resolved by creating the folder before running the generator.
- Re-running the ETL script caused a `Catalog Error: Table already exists`, since `schema.sql`
  used plain `CREATE TABLE`. Fixed by switching to `CREATE TABLE IF NOT EXISTS` and adding a
  `DELETE FROM table` step before each reload, making the ETL safely repeatable.
- The dashboard initially failed to load data when opened directly as a `file:///` page —
  browsers (Edge/Chrome) block `fetch()` calls from local file pages as a security measure.
  Resolved by serving the dashboard through Python's built-in HTTP server
  (`python -m http.server 8000`) instead of double-clicking the HTML file.

---

## 12. Tech Stack Summary

| Layer | Technology |
|---|---|
| Data Generation | Python, Faker |
| Database | DuckDB (columnar/OLAP) |
| ETL | Python, DuckDB SQL |
| API | Flask, Flask-CORS |
| Dashboard | HTML, CSS, JavaScript, Chart.js |
| Local Dashboard Hosting | Python `http.server` |

---

## 13. Files in This Submission

```
Institute_Analytics_Project/
├── data/                     # Generated CSV files (8 files)
├── generate_data.py          # Synthetic data generator
├── schema.sql                # Database table definitions
├── load_data.py              # ETL script (load + clean + validate)
├── queries.sql                # 10 management-level SQL queries
├── app.py                    # Flask API server
├── dashboard.html            # Interactive dashboard (HTML/JS/Chart.js)
├── institute.duckdb          # The loaded database file
└── README.md                 # This documentation
```
