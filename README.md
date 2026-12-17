# Airbnb Data Engineering Project | Snowflake + dbt

An end-to-end data engineering project that demonstrates how Airbnb data can be transformed into analytics-ready datasets using **Snowflake, dbt, SQL, and Python**.

The project follows a modern ELT (Extract, Load, Transform) approach, organizing raw data into Bronze, Silver, and Gold layers to improve data quality, maintainability, and analytical usability.

## Project Overview

The goal of this project is to build a structured data transformation pipeline using Airbnb datasets containing information about bookings, listings, and hosts.

The pipeline transforms raw source data into clean, standardized, and business-ready models that can support reporting and analytical use cases.

## Architecture

The project follows a Medallion Architecture:

```text
             Airbnb Source Data
                     |
                     v
              Snowflake
                     |
                     v
              BRONZE LAYER
          Raw data and ingestion
                     |
                     v
              SILVER LAYER
       Cleaning and transformation
                     |
                     v
               GOLD LAYER
        Business-ready data models
                     |
              +------+------+
              |             |
              v             v
          Fact Tables   Dimension Tables
              |
              v
        Analytics / Reporting
```

### 1. Bronze Layer
- Loads raw Airbnb source data into Snowflake.
- Maintains the initial structure of the source datasets.
- Uses dbt incremental materialization to process incoming records.

### 2. Silver Layer
- Performs data transformations and standardization.
- Applies reusable SQL logic through custom dbt macros.
- Creates refined models for bookings, listings, and hosts.
- Uses incremental models with unique keys.

### 3. Gold Layer
- Creates business-ready analytical datasets.
- Implements fact and dimension modelling concepts.
- Uses a Star Schema approach to organize data for analytical queries.
- Includes an OBT (One Big Table) model for simplified analytical consumption.

## Key Concepts Implemented

- **ELT Pipeline:** Transforming data within Snowflake using dbt.
- **Medallion Architecture:** Bronze, Silver, and Gold data layers.
- **Incremental Models:** Processing new records without rebuilding the entire dataset on every run.
- **Unique Keys:** Identifying records for incremental model processing and merging.
- **dbt Macros:** Reusable SQL logic using Jinja.
- **Jinja Templating:** Dynamic SQL generation using loops, conditions, and variables.
- **Snapshots:** Tracking historical changes in source records using timestamp-based snapshots.
- **Star Schema:** Separating fact and dimension entities for analytical workloads.
- **OBT:** Creating a denormalized dataset for simplified reporting.

## Technology Stack

| Technology | Purpose |
|---|---|
| Snowflake | Cloud data warehouse |
| dbt Core | Data transformation and modelling |
| dbt-snowflake | Snowflake adapter for dbt |
| SQL | Data transformation |
| Python | Project environment and dependency management |
| Jinja | Dynamic SQL generation |
| UV | Python dependency management |
| Git & GitHub | Version control |

## Project Structure

```text
Airbnb_Snowflake_DBT_Data_Engineer_Project/
│
├── Data/
│   └── Source datasets
│
├── aws_dbt_snowflake_project/
│   │
│   ├── analyses/
│   ├── macros/
│   │   ├── generate_schema_name.sql
│   │   ├── multiply.sql
│   │   └── tag.sql
│   │
│   ├── models/
│   │   ├── sources/
│   │   ├── bronze/
│   │   ├── silver/
│   │   └── gold/
│   │       └── ephemeral/
│   │
│   ├── snapshots/
│   ├── seeds/
│   ├── tests/
│   ├── dbt_project.yml
│   └── profiles.yml (local configuration, not committed)
│
├── src/
├── pyproject.toml
├── uv.lock
├── .python-version
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

Make sure you have:

- Python 3.12 or compatible version
- Snowflake account
- Git
- UV package manager

### 1. Clone the repository

```bash
git clone https://github.com/mddanish72/Airbnb-Snowflake-DBT-Data-Engineering.git
```

### 2. Navigate to the project directory

```bash
cd Airbnb-Snowflake-DBT-Data-Engineering
```

### 3. Set up the Python environment

```bash
uv sync --project .
```

Activate the environment on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Configure Snowflake connection

Configure your local dbt profile in the appropriate `profiles.yml` file.

Provide your Snowflake account, username, authentication method, role, warehouse, database, and schema.

**Note:** Never commit Snowflake passwords, private keys, or other credentials to GitHub.

### 5. Navigate to the dbt project

```bash
cd aws_dbt_snowflake_project
```

### 6. Install dbt dependencies

```bash
dbt deps
```

### 7. Validate Snowflake connection

```bash
dbt debug
```

### 8. Compile dbt models

```bash
dbt compile
```

### 9. Run dbt models

```bash
dbt run
```

### 10. Execute snapshots

```bash
dbt snapshot
```

## Learning Outcomes

Through this project, I gained practical experience with:

- Building an ELT pipeline using Snowflake and dbt.
- Designing layered data transformation workflows.
- Writing modular and reusable SQL transformations.
- Working with incremental materialization and unique keys.
- Implementing dbt macros using Jinja.
- Tracking historical data changes using dbt snapshots.
- Understanding fact and dimension modelling.
- Managing project dependencies and version control using UV and Git.

## Author

**MD Danish**

GitHub: [@mddanish72](https://github.com/mddanish72)

Project Repository: [Airbnb Snowflake DBT Data Engineering](https://github.com/mddanish72/Airbnb-Snowflake-DBT-Data-Engineering)

---

*This project was developed as a hands-on learning experience in modern data engineering, cloud data warehousing, and analytics engineering.*