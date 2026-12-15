# Employee Attrition Analysis

**Project Number:** 10  
**Domain:** HR and Education  
**Academic Level:** B.Tech Second Year, ABES Engineering College  

An end-to-end Data Analytics project analyzing employee turnover patterns using **Python (Pandas, Matplotlib, Seaborn, Pytest)**, **Oracle SQL (FreeSQL-compatible)**, and **Power BI Desktop** on the genuine IBM HR Analytics dataset (`1,470` employee records).

---

## Key Results Summary

| Metric / Segment | Headcount | Attrition Count | Attrition Rate |
| :--- | :---: | :---: | :---: |
| **Overall Workforce** | **1,470** | **237** | **16.12%** |
| Department — Sales | 446 | 92 | 20.63% |
| Department — Human Resources | 63 | 12 | 19.05% |
| Department — Research & Development | 961 | 133 | 13.84% |
| Tenure — 0–2 Years | 342 | 102 | 29.82% |
| Tenure — 10+ Years | 246 | 20 | 8.13% |
| Salary Band — Low (`<3,000`) | 395 | 113 | 28.61% |
| OverTime — Yes | 416 | 127 | 30.53% |
| OverTime — No | 1,054 | 110 | 10.44% |

---

## Technologies Used

- **Python 3.11+**: Data acquisition, cleaning, outlier detection, EDA, SQL generation
- **Pandas & NumPy**: Data wrangling, IQR outlier detection, group aggregations
- **Matplotlib & Seaborn**: Publication-ready corporate charts
- **Pytest**: Automated validation and edge-case test suite
- **Oracle SQL (FreeSQL / LiveSQL)**: Normalized schema, data load script, analytical queries, views
- **Power BI Desktop & DAX**: Interactive KPIs, slicers (`Department`, `Gender`), `Department → JobRole` drill-down

---

## Project Structure

```text
Employee-Attrition-Analysis/
├── data/
│   ├── employees.csv               # Raw IBM HR dataset (1,470 rows, 35 columns)
│   └── cleaned_employees.csv       # Cleaned dataset with derived bands & flags
├── sql/
│   ├── schema.sql                  # Oracle DDL (departments & employees tables)
│   ├── load.sql                    # Auto-generated Oracle INSERT script (1,470 rows)
│   ├── queries.sql                 # Oracle analytical queries with NULLIF safety
│   └── views.sql                   # Reusable Oracle summary views
├── dashboard/
│   ├── dax_measures.txt            # Complete DAX KPI measures & sort columns
│   └── PowerBI_Setup.md            # Step-by-step Power BI Desktop build guide
├── docs/
│   ├── charts/                     # 6 generated PNG charts from eda.py
│   ├── Dataset_Source.md           # Verified dataset URL & limitations
│   ├── ER_Diagram.md               # Mermaid ER diagram matching schema.sql
│   ├── Insights_Summary.md         # Chart-supported findings & manual checks
│   ├── Problem_Statement.md        # Problem statement, objectives & KPI definitions
│   ├── Test_Cases.md               # 10 automated test cases & results
│   └── data_quality_report.txt     # Auto-generated cleaning & IQR outlier audit
├── download_data.py                # Downloads & verifies IBM HR dataset
├── clean_data.py                   # Cleans data, flags IQR outliers, builds quality report
├── eda.py                          # Computes dynamic rates & saves 6 charts
├── generate_sql.py                 # Generates sql/load.sql from cleaned_employees.csv
├── test_data.py                    # Pytest suite (edge cases + CSV/SQL consistency)
├── requirements.txt                # Python dependencies
├── .gitignore
└── README.md
```

---

## Setup & Execution Steps (Windows PowerShell)

```powershell
# 1. Navigate to the project folder
cd Employee-Attrition-Analysis

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. Download and verify the IBM HR dataset
python download_data.py

# 4. Clean the dataset and generate docs/data_quality_report.txt
python clean_data.py

# 5. Run Exploratory Data Analysis and generate charts in docs/charts/
python eda.py

# 6. Generate Oracle SQL load script (sql/load.sql)
python generate_sql.py

# 7. Run automated validation & edge-case tests
python -m pytest test_data.py -v
```

### Running Oracle SQL Scripts (Oracle FreeSQL / LiveSQL)
1. Open Oracle FreeSQL / LiveSQL and create a worksheet.
2. Run `sql/schema.sql` to create `departments` and `employees`.
3. Run `sql/load.sql` to insert all 3 departments and 1,470 employee records (`&` is safely encoded via `CHR(38)`).
4. Run `sql/views.sql` to create reusable KPI views, then execute queries from `sql/queries.sql`.

### Building the Power BI Dashboard
Follow [dashboard/PowerBI_Setup.md](dashboard/PowerBI_Setup.md) and paste the DAX formulas from [dashboard/dax_measures.txt](dashboard/dax_measures.txt) in Power BI Desktop to create and save `dashboard/EmployeeAttrition.pbix`. *(No `.pbix` binary or demo video is pre-generated in this repository; follow the setup guide and demonstration script below to capture them.)*

---

## 1–2 Minute Screen Recording Demonstration Script (For College Viva)

1. **0:00 – 0:20 | Introduction & Dataset:** Show the repository folder and `data/employees.csv` (`1,470` rows, `237` attrition cases). State Project #10: *Employee Attrition Analysis* (ABES Engineering College).
2. **0:20 – 0:45 | Python Pipeline & Quality Report:** Run `python clean_data.py` and `python -m pytest test_data.py -v`. Show `docs/data_quality_report.txt` highlighting the median tenure policy and the `114` IQR salary outliers flagged without deletion.
3. **0:45 – 1:10 | EDA & Key Insights:** Open `docs/charts/` and walk through 3 findings: OverTime (`30.53%` vs `10.44%`), Early Tenure `0–2 Years` (`29.82%`), and `Sales` department (`20.63%`).
4. **1:10 – 1:35 | Oracle FreeSQL:** Show `sql/schema.sql` (PK/FK) and run a department attrition query from `sql/queries.sql` demonstrating `NULLIF` division-by-zero protection.
5. **1:35 – 2:00 | Power BI Dashboard:** Show the 6 KPI cards (`1,470`, `237`, `1,233`, `16.12%`), toggle the `Department` and `Gender` slicers, and click **Drill Down** from `Department` to `JobRole` (highlighting `Sales Representative` at `39.76%`).
