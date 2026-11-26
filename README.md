# 🏥 Healthcare Data Warehouse

A Python and SQLite-based **Healthcare Data Warehouse** project that integrates healthcare data through ETL processing, dimensional modeling, and OLAP analysis to support structured reporting and analytical queries.

## 📌 Project Overview

This project organizes healthcare information into a centralized data warehouse using dimension and fact tables. It processes CSV datasets, loads them into an SQLite database, and performs OLAP operations to analyze patient visits and treatment costs.

The project demonstrates core Data Warehousing concepts, including ETL, dimensional modeling, relational database design, and multidimensional data analysis.

## ✨ Key Features

- **ETL Processing:** Extract data from CSV files and load it into an SQLite database.
- **Dimensional Modeling:** Implements Star, Snowflake, and Fact Constellation schema examples.
- **Healthcare Analytics:** Organizes patient visits, medication records, doctors, hospitals, and dates.
- **OLAP Operations:** Demonstrates Slice, Dice, Roll-up, Drill-down, and Pivot-style analysis.
- **Data Validation:** Supports database integrity and relationship checks.
- **Automated Execution:** Rebuild the warehouse and generate OLAP results using a Python script.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | ETL processing and automation |
| SQLite | Data warehouse storage |
| SQL | Table creation and analytical queries |
| CSV | Source datasets |
| Git and GitHub | Version control and project hosting |

## 🏗️ Data Warehouse Architecture

The warehouse contains four dimension tables and two fact tables.

### Dimension Tables

- `Dim_Patient` — Patient demographic and insurance attributes.
- `Dim_Doctor` — Doctor details and medical specialties.
- `Dim_Hospital` — Hospital details and locations.
- `Dim_Date` — Date attributes, including year, month, and quarter.

### Fact Tables

- `Fact_Patient_Visits` — Patient visits, visit types, statuses, treatment costs, and length of stay.
- `Fact_Medication_Records` — Medication details, quantities, costs, and related visit information.

### Schema Design

The project includes SQL examples for three dimensional modeling approaches:

- **Star Schema:** Central fact table connected to dimension tables.
- **Snowflake Schema:** Dimension data organized into normalized related tables.
- **Fact Constellation Schema:** Multiple fact tables sharing relevant dimensions.

The SQL schema files demonstrate these modeling approaches.

## 🔄 ETL Workflow

1. Read source datasets from the `data/` directory.
2. Create the SQLite database and required tables.
3. Load dimension tables.
4. Load patient visit and medication fact tables.
5. Execute analytical SQL queries.
6. Save OLAP results to `output/olap_results.txt`.

## 📊 OLAP Operations

| Operation | Description |
|---|---|
| Slice | Analyze patient visits for a selected year. |
| Dice | Filter visits by state, specialty, and visit status. |
| Roll-up | Aggregate visit counts and treatment costs by quarter. |
| Drill-down | Examine visit counts at the monthly level. |
| Pivot-style analysis | Compare visit types across visit statuses. |

### Sample Analysis Results

The current generated results include:

- **Total patient visits:** 500
- **Visits in 2025:** 500
- **Completed cardiology visits in Andhra Pradesh:** 10
- **Quarterly visit counts:** Q1 — 118, Q2 — 112, Q3 — 126, Q4 — 144

These figures describe the current project dataset and may change if the input data changes.

## 📁 Project Structure

```text
HealthcareDW_Project/
├── data/
│   ├── dates.csv
│   ├── doctors.csv
│   ├── hospitals.csv
│   ├── medication_records.csv
│   ├── patients.csv
│   └── patient_visits.csv
├── output/
│   ├── healthcare_dw.db
│   └── olap_results.txt
├── scripts/
│   └── build_warehouse.py
├── sql/
│   ├── schema_constellation.sql
│   ├── schema_snowflake.sql
│   └── schema_star.sql
├── .gitignore
└── README.md
```

## ⚙️ Prerequisites

- Python 3.10 or later
- Git (optional, for version control)

The project uses Python's built-in `sqlite3`, `csv`, and `pathlib` modules, so no additional Python packages are required for the current script.

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd HealthcareDW_Project
```

Replace `<YOUR_GITHUB_REPOSITORY_URL>` with your actual GitHub repository URL.

### 2. Run the ETL script

```bash
python scripts/build_warehouse.py
```

### 3. Review the generated results

After successful execution, inspect:

- `output/healthcare_dw.db` — SQLite data warehouse.
- `output/olap_results.txt` — Generated OLAP analysis results.

**Note:** The build script recreates the database. Back up any database changes you want to preserve before running it again.

## 🧪 Validation and Testing

The project has been checked for:

- SQLite database integrity.
- Foreign-key violations in the existing database.
- Expected dimension and fact table row counts.
- Referential consistency between related records.
- OLAP output formatting and analytical totals.

These checks describe the validations performed during development; rerun them after making changes to confirm the current state.

## 🎯 Learning Outcomes

This project demonstrates practical understanding of:

- Data warehouse architecture and data marts.
- ETL pipeline implementation.
- Fact and dimension table design.
- Star, Snowflake, and Fact Constellation schemas.
- SQL-based aggregation and analysis.
- OLAP operations for multidimensional reporting.
- Database validation and Git-based version control.

## 🔒 Data Privacy

Use only synthetic, fictional, or appropriately anonymized datasets when publishing this project publicly. Do not upload real patient information, confidential medical records, or sensitive personal data.

## 👩‍💻 Author

**Neelakantam Navya**

Student | Computer Science and Engineering

---

*Built as a learning project to explore healthcare data warehousing, ETL processing, dimensional modeling, and OLAP analytics.*
