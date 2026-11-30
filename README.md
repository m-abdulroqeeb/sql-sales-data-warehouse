# Multi-Source Sales Data Warehouse (SQL Server & Medallion Architecture)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/muhammad-abdulroqeeb)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC292B?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Medallion%20%7C%20Star%20Schema-blue?style=for-the-badge)

An end-to-end SQL Server data warehouse consolidating sales data from two disparate source systems (CRM and ERP) into a unified, clean, and business-ready Star Schema.

---

## 📌 Executive Summary & Problem Statement

Raw transactional data across organizations is often fragmented and inconsistent. In this project:
- **CRM and ERP** systems tracked the same customers using different keys and formats.
- Dates were stored inconsistently (raw integer strings `YYYYMMDD` vs. standard `DATE` types).
- Category codes, gender/marital status labels, and product naming conventions lacked alignment across platforms.

To resolve these friction points, I implemented the **Medallion Architecture** (`bronze` ➔ `silver` ➔ `gold`). Separating ingestion, cleansing, and dimensional modeling keeps the pipeline modular, idempotent (via truncate-and-load stored procedures), and easy to debug.

---

## 🏗️ Data Architecture & Pipeline Design

![Data Architecture](docs/data_architecture.png)

The processing pipeline is organized into three distinct schemas:

1. **Bronze Layer (`bronze`) — Raw Ingestion**
   - Loads raw CSV data from CRM and ERP source files as-is via T-SQL `BULK INSERT` stored procedures.
   - Retains full source structure without transformations so data anomalies can be audited against original files.
2. **Silver Layer (`silver`) — Standardization & Quality Assurance**
   - Cleanses, standardizes, and validates incoming data from Bronze.
   - Handles null/invalid values, casts integer dates to `DATE`, standardizes categorical values (e.g., mapping `M`/`F` and `S`/`M` to full labels), and deduplicates customer records using window functions (`ROW_NUMBER()`).
3. **Gold Layer (`gold`) — Dimensional Modeling & Reporting**
   - Transforms clean Silver data into a **Star Schema** (`gold.dim_customers`, `gold.dim_products`, `gold.fact_sales`) optimized for analytical queries.
   - Exposes reporting views (`gold.report_customers`, `gold.report_products`) to abstract complex joins for BI tools.

---

## 📁 Repository Structure

```text
sql-sales-data-warehouse/
├── dataset/
│   ├── source_crm/
│   └── source_erp/
├── docs/
│   ├── naming_conventions.md
│   ├── data_catalog.md
│   ├── data_architecture.png
│   ├── data_flow.png
│   ├── data_integration.png
│   └── data_model.png
├── scripts/
│   ├── bronze/
│   │   ├── ddl_bronze.sql
│   │   └── proc_load_bronze.sql
│   ├── silver/
│   │   ├── ddl_silver.sql
│   │   └── proc_load_silver.sql
│   └── gold/
│       └── ddl_gold.sql
├── tests/
│   ├── quality_checks_silver.sql
│   └── quality_checks_gold.sql
├── LICENSE
├── README.md
└── init_database.sql
```

---

## 🚀 Quick Start: Pipeline Execution & Validation

Follow these steps to deploy and run the data warehouse locally in SQL Server (SSMS / Azure Data Studio):

### 1. Database Initialization
Execute `init_database.sql` to create the target database and schema boundaries:

```sql
CREATE DATABASE DataWarehouse;
GO
CREATE SCHEMA bronze;
GO
CREATE SCHEMA silver;
GO
CREATE SCHEMA gold;
GO
```

### 2. DDL Deployment
Run the Data Definition Language (DDL) scripts in order to create tables across all layers:
- `scripts/bronze/ddl_bronze.sql`
- `scripts/silver/ddl_silver.sql`
- `scripts/gold/ddl_gold.sql`

### 3. Ingestion & Transformation Execution
Execute the stored procedures to orchestrate data movement through the layers:

```sql
-- Load raw CSV data into Bronze
EXEC bronze.proc_load_bronze;

-- Cleanse, standardize, and load into Silver
EXEC silver.proc_load_silver;
```

### 4. Data Quality Testing
Run the validation scripts in `tests/` to verify data integrity:
- `tests/quality_checks_silver.sql` — Verifies primary key uniqueness, unwanted whitespace, standardized domains, and valid date ranges.
- `tests/quality_checks_gold.sql` — Verifies referential integrity between `fact_sales` and dimension surrogate keys.

---

## 📈 Key Deliverables & Analytical Capabilities

- **Unified Star Schema:** Consolidated 6 raw ERP/CRM tables into 3 core analytical objects (`dim_customers`, `dim_products`, `fact_sales`) using surrogate keys.
- **Automated Data Quality Gates:** Built repeatable SQL validation checks catching orphan foreign keys, null primary keys, and invalid sales calculations (`sales != quantity * price`).
- **BI-Ready Reporting Views:** Delivered pre-aggregated views (`report_customers`, `report_products`) supporting customer segmentation, revenue tracking, and product performance analysis.

---

## 👤 About the Author

**Muhammad Abdulroqeeb** — Aspiring Data Engineer with a background in Information & Communication Science. Focused on SQL, dimensional modeling, ETL/ELT pipeline design, and building reliable data systems.

*Attribution: Built and customized as part of my data engineering portfolio, guided by [@datawithbaraa](https://www.youtube.com/@DataWithBaraa)'s SQL Data Warehouse curriculum.*  
*License: Distributed under the MIT License.*# sql-sales-data-warehouse
End-to-end SQL Server data warehouse consolidating CRM and ERP sales data into a Star Schema using the Medallion Architecture.
