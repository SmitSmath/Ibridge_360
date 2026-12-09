# CareAxis Healthcare Data Warehouse

## Capstone Project: ETL, Star Schema Design, and SQL Analytics

**Author:** Smitha  
**Tools:** Python, Pandas, Oracle Database, SQL  
**Project type:** Healthcare admissions analytics and data warehousing

## Project overview

CareAxis Healthcare needs a consistent way to analyze hospital admissions alongside laboratory results. This capstone demonstrates a small data warehouse workflow: read source CSV files with Pandas, clean and transform the data, build dimension and fact tables, load the warehouse into Oracle, and use SQL to answer operational questions.

The sample project uses 20 admissions (patients P301–P320) and synthetic laboratory rows. The laboratory values demonstrate data engineering only and are not medical guidance or real patient records.

## Project objectives

- Inspect admissions and laboratory data for missing values, types, and duplicates.
- Calculate length of stay from admission and discharge dates.
- Classify laboratory results as `Normal`, `Abnormal`, or `Unknown` using supplied reference ranges.
- Count abnormal results by patient and attach the count to admission records.
- Create a dimensional model for date, ward, and diagnosis.
- Load the warehouse tables into Oracle and query the data with SQL.

## Architecture

Admissions CSV ──┐
                 ├──> BRONZE: Raw data
Lab Reports CSV ─┘
                         │
                         ▼
              SILVER: Cleaned and standardized data
                         │
                         ▼
                 GOLD: Oracle data warehouse
                  ┌──────┼───────────┐
                  ▼      ▼           ▼
              DIM_DATE DIM_WARD DIM_DIAGNOSIS
                  └──────┼───────────┘
                         ▼
                 FACT_ADMISSIONS
                         │
                         ▼
              Power BI semantic model
                         │
                         ▼
              Reports and dashboards

The fact table grain is **one row per admission**.

### Current star schema

| Table | Purpose |
|---|---|
| `FACT_ADMISSIONS` | Admission-level measures and keys to date, ward, and diagnosis dimensions |
| `DIM_DATE` | Admission calendar date, day, month, quarter, and year |
| `DIM_WARD` | Ward labels and surrogate keys |
| `DIM_DIAGNOSIS` | Diagnosis labels and surrogate keys |

The project brief also mentions a branch dimension. `DIM_BRANCH` and a `BRANCH_KEY` are not present in the current fact-table implementation because the available admission fields do not supply branch assignments.

## ETL workflow

### 1. Load and inspect the CSV files

```python
import pandas as pd

admission = pd.read_csv("admissions_20.csv")
lab_report_clean = pd.read_csv("lab_reports.csv")

print(admission.shape)
print(lab_report_clean.shape)
display(admission.head())
display(lab_report_clean.head())
```

Review `info()`, `describe()`, and missing-value rows before transforming the data.

### 2. Clean records and calculate length of stay

```python
lab_report_clean = lab_report_clean.drop_duplicates().copy()

admission["admit_date"] = pd.to_datetime(admission["admit_date"], errors="coerce")
admission["discharge_date"] = pd.to_datetime(admission["discharge_date"], errors="coerce")

admission["length_of_stay_days"] = (
    admission["discharge_date"] - admission["admit_date"]
).dt.days
```

Missing discharge dates remain null, since the patient may still be admitted. The code calculates completed stays only.

### 3. Classify laboratory results

A result is abnormal if it is below `reference_min` or above `reference_max`. Missing or invalid values remain `Unknown`.

```python
for col in ["result_value", "reference_min", "reference_max"]:
    lab_report_clean[col] = pd.to_numeric(lab_report_clean[col], errors="coerce")

lab_report_clean["result_flag"] = "Unknown"
has_values = lab_report_clean[
    ["result_value", "reference_min", "reference_max"]
].notna().all(axis=1)

is_abnormal = (
    (lab_report_clean["result_value"] < lab_report_clean["reference_min"])
    | (lab_report_clean["result_value"] > lab_report_clean["reference_max"])
)

lab_report_clean.loc[has_values & is_abnormal, "result_flag"] = "Abnormal"
lab_report_clean.loc[has_values & ~is_abnormal, "result_flag"] = "Normal"
```

### 4. Count abnormal tests per patient

```python
abnormal_per_patient = (
    lab_report_clean.loc[lab_report_clean["result_flag"] == "Abnormal"]
    .groupby("patient_id")
    .size()
    .rename("abnormal_test_count")
)

admission = admission.merge(
    abnormal_per_patient,
    on="patient_id",
    how="left"
)
admission["abnormal_test_count"] = (
    admission["abnormal_test_count"].fillna(0).astype(int)
)
```

### 5. Build the dimensions and fact table

Create a date dimension with `date_key`, `full_date`, day, month, quarter, and year. Create ward and diagnosis dimensions from their unique labels. Merge the dimension keys back into admissions, then select the admission measures and keys for `FACT_ADMISSIONS`.

```python
fact_admission = admission[[
    "patient_id", "date_key", "ward_key", "diagnosis_key",
    "age", "length_of_stay_days", "abnormal_test_count"
]].copy()

fact_admission.columns = [
    "PATIENT_ID", "DATE_KEY", "WARD_KEY", "DIAGNOSIS_KEY",
    "AGE", "LENGTH_OF_STAY_DAYS", "ABNORMAL_TEST_COUNT"
]
```

### 6. Create Oracle tables and load the data

Create the dimensions before `FACT_ADMISSIONS` so the foreign-key references are available. The fact table uses an Oracle identity column for `ADMISSION_KEY`. Load dimension rows first, then fact rows, and commit the transaction.

Use the actual host, port, and service name provided for your Oracle database. Keep credentials outside source code (for example, use environment variables or `getpass`). Never commit passwords, wallets, or private connection details to GitHub.

## Example SQL analysis

### Average length of stay by ward

```sql
SELECT w.WARD_NAME,
       ROUND(AVG(f.LENGTH_OF_STAY_DAYS), 2) AS AVG_STAY_DAYS
FROM FACT_ADMISSIONS f
JOIN DIM_WARD w ON w.WARD_KEY = f.WARD_KEY
GROUP BY w.WARD_NAME
ORDER BY AVG_STAY_DAYS DESC;
```

### Abnormal result counts by diagnosis

```sql
SELECT d.DIAGNOSIS_NAME,
       SUM(f.ABNORMAL_TEST_COUNT) AS ABNORMAL_TESTS
FROM FACT_ADMISSIONS f
JOIN DIM_DIAGNOSIS d ON d.DIAGNOSIS_KEY = f.DIAGNOSIS_KEY
GROUP BY d.DIAGNOSIS_NAME
ORDER BY ABNORMAL_TESTS DESC;
```

The second query sums a patient-level lab count copied to admissions. If a patient has more than one admission, this may count the same patient-level abnormal results more than once.

## Setup

1. Install Python and the required packages:

   ```bash
   pip install pandas oracledb
   ```

2. Place the source CSV files in the project folder, or update the paths in the notebook/script.
3. Run the Pandas preparation and dimension/fact construction cells in order.
4. Create the Oracle tables using the DDL in the project guide or SQL script.
5. Configure the Oracle connection with your own secure credentials and confirmed service details.
6. Load the dimension rows, then the fact rows.
7. Run the analysis queries and validate row counts and foreign-key matches.

## Data quality and modeling notes

- Missing required dimension keys after merging should be investigated before loading the fact table.
- Invalid or incomplete lab readings are kept as `Unknown`; they should not be counted as abnormal.
- Duplicate lab records should be removed only when they are exact duplicates. Investigate repeated test IDs with conflicting values.
- `FACT_ADMISSIONS` is at admission grain. A separate `FACT_LAB_RESULTS` table with one row per test is recommended for test-level analysis and to avoid repeating patient-level counts.
- Branch comparisons require a sourced branch value or a documented assignment rule; do not invent branch assignments.
- This is a learning project with synthetic sample laboratory data, not a clinical decision-support system.

## Suggested repository structure

```text
careaxis-healthcare-data-warehouse/
├── README.md
├── data/
│   ├── admissions_20.csv
│   └── lab_reports.csv
├── notebooks/

│   └── careaxis_etl.ipynb
├── sql/
│   ├── create_warehouse_tables.sql
│   └── analysis_queries.sql
└── docs/
    └── CareAxis_Healthcare_Data_Warehouse_Project_Guide.pdf
```

Include only files you are authorized to share. Keep real patient data and database credentials out of the repository.

## Future improvements

- Add a branch dimension once branch assignments are available.
- Add a laboratory result fact table for individual test analysis.
- Add automated ETL validation for required columns, key matches, and row-count reconciliation.
- Add a controlled reload or upsert strategy to prevent duplicate warehouse rows on reruns.
- Add a Power BI dashboard connected to Oracle for ward, diagnosis, and time-based analysis.

## Author

**Smitha**  
CareAxis Healthcare Data Warehouse Capstone
