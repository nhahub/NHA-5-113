# NYC EMS Response Analytics

An end-to-end analytics project using NYC EMS incident dispatch data to explore emergency demand and EMS response performance across time and geography. Python retrieves and cleans the data, SQL Server models it, and a 10-page Power BI report presents it.

## Project objective

The project analyzes historical EMS incidents to help EMS operations managers understand:
- When incident demand is highest.
- Which boroughs and dispatch areas have the greatest incident volume.
- How response performance varies by time, geography, and incident classification.
- Whether higher-demand periods are associated with longer response times.
- Which operational patterns (SLA, hospital wall time, shifts, non-transport demand) warrant further investigation.

The analysis supports operational understanding and planning. It does **not** establish causation or prescribe staffing changes.

## Project architecture

```text
NHA-5-113/
├── EMS-Python/
│   ├── Api_Fetching.ipynb
│   ├── 01_data_validation.ipynb
│   └── Post_EDA&Business_questions.ipynb
├── EMS-SQL/
│   ├── .sql scripts/              (01 to 07)
│   └── EMS_Evidence/              (ERD, audit screenshots, EMS_Data_Dictionary.xlsx)
├── NYC/
│   ├── NYC-EMS-PowerBi Updated.Report/          (10 report pages)
│   ├── NYC-EMS-PowerBi Updated.SemanticModel/   (model, 42 DAX measures)
│   └── NYC-EMS-PowerBi Updated.pbip
├── .gitignore
└── README.md
```

The `.pbip` file and its `.Report` and `.SemanticModel` folders must stay together.

## Data flow

```text
Socrata API -> CSV -> Parquet -> cleaned data (Python)
   -> SQL Server NYC_EMS_DW: Bronze -> Silver -> Gold (star schema) -> features -> 6 analytical views
   -> Power BI (10 pages)
```

## Technology stack

| Stage | Tools | Purpose |
|---|---|---|
| Acquisition and preparation | Python, Pandas, requests, sodapy, PyArrow, Jupyter, Socrata API | Retrieve, validate, clean and explore the data |
| Warehouse | SQL Server, T-SQL, SSMS (or VS Code SQL extension) | Load, transform and model the data; audit every layer |
| Reporting | Power BI Desktop (PBIP), DAX | KPIs, trends, response performance, geography, operations |
| Collaboration | Git / GitHub | Version control |

## Data source and scope

- Source: NYC Open Data, EMS Incident Dispatch Data (dataset `76xm-jjuj`).
- Analysis window: **2023-10-01 inclusive to 2026-10-01 exclusive**.
- Extracted rows: **4,862,291**. The live source may change, so check the count of your own extract (the fetch notebook does this).

Raw CSV and Parquet files are not stored in Git because of their size.

## Prerequisites

1. Windows (the team's SQL Server setup).
2. Python 3 with Jupyter support in VS Code, and the packages `pandas`, `requests`, `sodapy`, `pyarrow`, `matplotlib`.
3. SQL Server (Express is enough) and SSMS or the VS Code SQL extension.
4. Power BI Desktop with Power BI Project (`.pbip`) support.
5. A Socrata App Token.

## How to run the project

### 1. Clone

```bash
git clone https://github.com/nhahub/NHA-5-113.git
cd NHA-5-113
```

### 2. Set up Python

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install pandas requests sodapy pyarrow matplotlib
```

### 3. Get a Socrata App Token and fetch the data

**3.1 Create your App Token**

1. Log in at https://evergreen.data.socrata.com/login
2. Click your user name.
3. Go to the **App Token** section and create a new token.
4. Copy the token. Keep it private: never paste it into a notebook, a file in the repository or a commit.

**3.2 Save the token as an environment variable**

Open PowerShell and run this command, replacing `YOUR_NEW_TOKEN` with your token:

```powershell
[Environment]::SetEnvironmentVariable("SOCRATA_APP_TOKEN", "YOUR_NEW_TOKEN", "User")
```

Close and reopen VS Code (and any open terminal) so it picks up the new variable. The notebook stops with an error if `SOCRATA_APP_TOKEN` is not set.

**3.3 Run the fetch notebook**

Open `EMS-Python/Api_Fetching.ipynb`. Edit the file paths at the top of the cells to match your machine, then run it. It exports the CSV for the date range, checks the row count against 4,862,291, and converts the file to Parquet.

### 4. Validate and clean

Run `EMS-Python/01_data_validation.ipynb` (update the path to the Parquet file if needed). It checks dates, IDs, validity flags, timestamps, zero-second responses, duplicates, hospital fields, geography and severity, then writes `ems_incidents_clean.parquet`, `ems_incidents_clean.csv` and a `cleaning_log.csv` to an `outputs` folder. No rows are removed.

`Post_EDA&Business_questions.ipynb` answers 16 business questions (BQ01 to BQ16) and saves each result as a CSV.

### 5. Build the SQL Server warehouse

1. Create an empty database named **`NYC_EMS_DW`**.
2. Import `ems_incidents_clean.csv` into it as the table **`dbo.ems_incidents_clean`** with the SSMS **Import Flat File** wizard (right-click the database, then Tasks, then Import Flat File). On the "Modify Columns" step, set the data type of every column exactly as shown below:

![Import Flat File data types](images/sql_import_flat_file_data_types.png)

| Data type | Columns |
|---|---|
| `INT` | incident_id, dispatch_response_seconds, incident_response_seconds, incident_travel_seconds |
| `DATETIME2` | incident_datetime, first_assignment_datetime, first_activation_datetime, first_on_scene_datetime, first_to_hosp_datetime, first_hosp_arrival_datetime, incident_close_datetime |
| `NVARCHAR(50)` | initial_call_type, final_call_type, incident_disposition_code, borough, incident_dispatch_area, is_transfer |
| `NVARCHAR(10)` | zipcode |
| `TINYINT` | initial_severity_level, final_severity_level, police_precinct, city_council_district, community_school_district, congressional_district |
| `SMALLINT` | community_district |
| `BIT` | is_valid_dispatch_response, is_valid_incident_response, is_held, is_reopened, is_special_event, is_standby, is_zero_response |

`is_transfer` stays text (`NVARCHAR(50)`) on import; script `04_silver.sql` converts it to a flag. Using these exact types keeps the row counts and later scripts consistent.
3. Run the scripts in `EMS-SQL/.sql scripts/` in this order:

| Order | Script | What it does |
|---|---|---|
| 1 | `01_setup_schemas_audit.sql` | Creates the bronze, silver, gold and audit schemas and the `audit.DataQualityReport` table |
| 2 | `02_bronze_load_and_reconciliation.sql` | Copies the imported table into `bronze.EMS_Incident` and logs row-count and ID checks |
| 3 | `03_bronze_profiling.sql` | Profiles dates, nulls, response times, boroughs, areas and dispositions |
| 4 | `04_silver.sql` | Standardizes text and flags; no rows are deleted |
| 5 | `05_gold_star_schema.sql` | Builds the star schema: `FactEMSIncident` and six dimensions |
| 6 | `06_feature_engineering.sql` | Creates `gold.PeakHour`, `gold.vw_EMS_Incident_Features`, `gold.vw_EMS_Analysis` and `gold.vw_EMS_Valid_Response` |
| 7 | `07_views.sql` | Creates the six analytical views used by Power BI |

4. Scripts 02, 04, 05, 06 and 07 each write their checks to `audit.DataQualityReport` (the table is created by script 01). After running them, run `SELECT * FROM audit.DataQualityReport ORDER BY Check_ID;`. Every row-count check should show `PASS` with 4,862,291 rows. `REVIEW` rows are known data-quality findings, not errors (see below).

### 6. Open and refresh Power BI

1. Open `NYC/NYC-EMS-PowerBi Updated.pbip` in Power BI Desktop.
2. The model reads from `localhost\SQLEXPRESS`, database `NYC_EMS_DW`. If your SQL Server instance has a different name, change it in Data source settings.
   If you build the model from scratch (Get Data, then SQL Server, database `NYC_EMS_DW`), tick only the objects shown below in the Navigator:

   ![Tables and views to import in Power BI](images/powerbi_tables_to_import.png)

   | Import (ticked) | Objects |
   |---|---|
   | Fact table | `gold.FactEMSIncident` |
   | Dimensions (6) | `gold.DimCallType`, `gold.DimDate`, `gold.DimDisposition`, `gold.DimLocation`, `gold.DimSeverity`, `gold.DimTime` |
   | Analytical views (6) | `gold.vw_ems_call_type_analysis`, `gold.vw_ems_demand_trends`, `gold.vw_ems_geographic_analysis`, `gold.vw_ems_operational_analysis`, `gold.vw_ems_overall_kpis`, `gold.vw_ems_response_performance` |

   Leave these **unticked**, because they are working or checking objects the report does not use: `gold.vw_EMS_Analysis`, `gold.vw_EMS_Incident_Features`, `gold.vw_EMS_Valid_Response`, `gold.PeakHour`, `audit.DataQualityReport`, `bronze.EMS_Incident` and `ems_incidents_clean`.
3. Sign in if asked, refresh, and check that all 10 pages populate.

**Report pages:** Executive Overview, MAP, SLA & Trends, Response Bottlenecks, Hospital Wall Time, Triage & Escalations, Spatial Efficiency, Shift Operations, Clinical & Protocols, Ghost Demand. Each page answers one business question.

A Git clone does not include the database or its data. Each team member builds their own copy.

## Key results (from the SQL evidence)

| KPI | Value |
|---|---|
| Total incidents | 4,862,291 |
| Valid responses | 4,527,580 (93.34% valid response rate) |
| Average / median / P90 response | 16.58 / 9.57 / 31.30 minutes |
| Valid responses over 10 minutes | 47.20% |
| Peak demand hour | 14:00 |
| Weekend incident share | 27.39% |

## Data-quality findings (kept and flagged, not deleted)

- 326,101 incidents have an invalid response flag (excluded from response KPIs).
- 43,534 zero-second responses (kept, flagged).
- 108 incidents with timestamps out of order (flagged).
- 17 incidents with an unknown borough; 72,096 with a missing ZIP code.
- 15 disposition codes have no official description.

## Project assumptions (not official FDNY rules)

- Standby incidents are excluded from response KPIs only.
- The response threshold is 10 minutes, a placeholder benchmark. The SLA & Trends page separately tracks an 8-minute SLA.
- Response bands: under 5, 5 to 10, 10 to 15, over 15 minutes.
- Peak hours are the top 5 hours by incident volume.

The full definitions are in `EMS-SQL/EMS_Evidence/EMS_Data_Dictionary.xlsx`.

## Interpretation and limitations

- Response times follow the documented timestamp definitions and validity rules.
- Relationships in historical data are associations, not proof of causation.
- Severity, call-type and disposition codes should be read with documented definitions or an explicit mapping.
- Recommendations are areas for management review, not staffing or deployment instructions.

## Security and data management

- Never commit Socrata tokens, passwords, connection strings or `.env` files. The token is read from the `SOCRATA_APP_TOKEN` environment variable.
- Do not commit raw CSV/Parquet extracts, SQL Server database files or local Power BI cache.
- Keep the `.pbip`, `.Report` and `.SemanticModel` files in Git so teammates can collaborate.

## Team

- Mahmoud Abdelrahman: Team Leader (API fetching, validation)
- Mahmoud Mohammed: SQL Server warehouse
- Omar Ibrahim: Power BI
- Pola Said: Power BI
- Ahmed Hamed: Post-EDA and business questions
