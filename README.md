# NYC EMS Response Analytics

An end-to-end analytics project using New York City EMS incident dispatch data to explore emergency demand patterns and EMS response performance across time and geography.

## Project objective

The project analyzes historical EMS incidents to help stakeholders understand:
- When incident demand is highest.
- Which boroughs and dispatch areas experience the greatest incident volume.
- How response performance varies by time, geography, and incident classification.
- Whether higher demand periods are associated with longer response times.
- Which operational patterns may warrant further investigation.

The analysis is intended to support operational understanding and evidence-based planning. It does **not** establish causation or prescribe staffing changes by itself.

## Project architecture

```text
NYC-EMS-Project/
├── EMS-Python/
│   ├── outputs/
│   ├── 01_data_validation.ipynb
│   ├── Api_Fetching_SODA3_Secure.ipynb
│   └── Post_EDA&Business_questions.ipynb
├── EMS-SQL/
│   ├── .sql scripts/
│   └── EMS_Evidence/
├── NYC/
│   ├── NYC-EMS-PowerBi Updated.Report/
│   ├── NYC-EMS-PowerBi Updated.SemanticModel/
│   └── NYC-EMS-PowerBi Updated.pbip
├── .gitignore
└── README.md
```

The exact filenames may vary slightly by the committed project version. The PBIP file and its accompanying `.Report` and `.SemanticModel` folders must remain together.

## Technology stack

| Stage | Tools | Purpose |
|---|---|---|
| Data acquisition and preparation | Python, Pandas, Socrata API | Retrieve, validate, clean, and explore source data |
| Data warehouse | SQL Server / T-SQL | Load data, transform it, build the warehouse model, and prepare analytical views |
| Reporting | Power BI Desktop (PBIP) | Explore KPIs, trends, response performance, and geographic patterns |

## Data source and scope

- Source: NYC Open Data — EMS Incident Dispatch Data.
- Dataset identifier: `76xm-jjuj`.
- Analysis window: **2023-10-01 inclusive to 2026-10-01 exclusive**.
- Previously observed extraction count: **4,862,291 rows**. The live source may change, so validate the count against the downloaded extract used for a particular project run.

The raw CSV and Parquet extracts are intentionally not stored in this Git repository because of their size. Obtain the data through the secure API notebook or use the team's approved data-transfer method.

## Prerequisites

Install the following before running the project:

1. Windows (if using the team's SQL Server setup).
2. Python 3 and Jupyter support in VS Code.
3. Python packages used by the notebooks (at minimum `pandas`, `requests`, and any additional packages imported by the notebooks).
4. SQL Server and a compatible SQL client such as SQL Server Management Studio (SSMS) or the VS Code SQL extension.
5. Power BI Desktop with support for Power BI Project (`.pbip`) files.
6. A Socrata Application Token for the API export notebook.

## How to run the project on a new machine

### 1. Clone the repository

```bash
git clone https://github.com/nhahub/NHA-5-113.git
cd NHA-5-113
```

Open the project folder in VS Code.

### 2. Set up Python

Create and activate a virtual environment (recommended):

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install pandas requests sodapy pyarrow
```

Install any other package imported by the notebooks if prompted.

### 3. Retrieve the dataset

Open the API fetching notebook in `EMS-Python` and run its cells.

- Enter your own Socrata App Token when prompted.
- The token should never be committed to Git.
- Download the CSV for the specified date range.
- Run the validation notebook and confirm the row count, date boundaries, schema, and data quality before loading.

The downloaded CSV/Parquet files are local working data and are excluded from Git by `.gitignore`.

### 4. Create and load the SQL Server database

The required database name is:

```text
NYC_EMS_DW
```

On the local SQL Server instance:

1. Create the database using the project's database setup script or the team's documented database-creation procedure.
2. Open the SQL scripts under `EMS-SQL/.sql scripts/`.
3. Execute the scripts in their intended dependency order. The current project sequence is:

```text
01_setup_schemas_audit.sql
02_bronze_load_and_reconciliation.sql
03_bronze_profiling.sql
04_silver.sql
05_gold_star_schema.sql
06_feature_engineering.sql
07_analysis_queries.sql
08_views.sql
09_data_quality_final.sql
```

4. Load the downloaded CSV into the expected staging/Bronze source table using the loading instructions in the SQL scripts.
5. Review the reconciliation and data-quality outputs before using the warehouse for reporting.

**Important:** SQL Server databases are local to each team member unless a shared server is explicitly configured. Each person must create/load the database on their own SQL Server instance. A Git clone does not include the database itself or its data files.

### 5. Open and refresh the Power BI project

1. Open `NYC/NYC-EMS-PowerBi Updated.pbip` in Power BI Desktop.
2. Ensure the local SQL Server instance contains the `NYC_EMS_DW` database and that the SQL scripts and data load have completed.
3. In Power BI, inspect the data source settings and point the model to that machine's SQL Server instance and database `NYC_EMS_DW`.
4. Sign in / configure credentials if Power BI requests them.
5. Refresh the model and verify that the report visuals populate.

**Connection note:** The PBIP project stores the report and semantic-model definitions; it does not create the SQL database, load the CSV, or automatically discover another user's local SQL Server instance. Each user may need to configure the server/connection and credentials on their own machine before refreshing. Local Power BI settings and cache files are not required to share the project.

## Repository contents

- `EMS-Python/`: data acquisition, validation, and exploratory analysis notebooks.
- `EMS-SQL/`: SQL Server database setup, staging/warehouse transformations, analytical queries, views, and supporting evidence.
- `NYC/`: Power BI Project report and semantic model.

## Analytical themes

The project is organized around the following questions:

1. How does EMS incident demand change over time?
2. What are the peak hours, weekdays, and months for incident volume?
3. Which boroughs and dispatch areas have the highest incident demand?
4. How are response-time measures distributed, including average, median, and P90?
5. How does response performance vary by time, geography, and incident type?
6. Are high-demand periods associated with changes in response performance?
7. Which incident classifications and operational indicators are most common?

## Interpretation and limitations

- Response-time calculations must follow the project's documented timestamp definitions and validity rules.
- Missing or unknown geographic values should be handled consistently and documented; removing or replacing a null in a visual does not prove that the underlying warehouse record was repaired.
- Severity, call-type, and disposition codes should be interpreted using documented source definitions or an explicit project mapping.
- Relationships observed in historical data are associations, not proof of causation.
- Operational recommendations should be framed as areas for management review, not as definitive staffing or deployment instructions.

## Security and data management

- Never commit Socrata tokens, passwords, connection strings, `.env` files, or other credentials.
- Do not commit the raw CSV/Parquet extracts, SQL Server database files, or local Power BI cache/settings.
- Keep the PBIP `.pbip`, `.Report`, and `.SemanticModel` project files in Git so teammates can collaborate on the report and model definitions.
- The `.gitignore` excludes local datasets and machine-specific files; it does not delete them from your computer.

## Team

- Mahmoud Abdelrahman — Team Leader
- Mahmoud Mohammed — Team Member
- Omar Ibrahim — Team Member
- Pola Said — Team Member
- Ahmed Hamed — Team Member
