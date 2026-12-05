# Hospital Patient Flow & Billing Analytics

An end-to-end healthcare data analytics project built using **Databricks, PySpark, SQL, Lakeflow Pipelines, and AI/BI Dashboards**. This project transforms raw hospital data into reliable, structured datasets and generates meaningful insights into patient flow, appointments, doctor workload, bed utilization, and billing performance.

## Project Overview

Healthcare organizations generate large amounts of operational data related to patients, appointments, admissions, and billing. Analyzing this information helps hospitals understand operational efficiency, improve patient experiences, monitor resource utilization, and track financial performance.

This project implements a Medallion Architecture (Bronze, Silver, and Gold) in Databricks to process four healthcare datasets and create analytical tables for reporting and visualization.

## Project Objectives

- Ingest and process raw healthcare datasets.
- Clean, validate, and transform data.
- Identify invalid and rejected records.
- Build analytical datasets for business reporting.
- Analyze appointment performance and patient waiting times.
- Monitor doctor workload and hospital bed utilization.
- Evaluate billing, insurance coverage, and collection performance.
- Develop an interactive healthcare analytics dashboard.

## Technologies Used

| Technology | Purpose |
|---|---|
| Databricks | Data engineering and analytics platform |
| PySpark | Data ingestion and transformation |
| SQL | Data analysis and validation |
| Lakeflow Pipelines | ETL pipeline orchestration |
| Databricks Workflows | Workflow automation |
| Databricks AI/BI Dashboards | Data visualization and reporting |
| Python | Data processing and transformation |
| GitHub | Project version control and documentation |

## Dataset Overview

The project uses four raw CSV datasets:

| Dataset | Description |
|---|---|
| patients.csv | Patient information |
| appointments.csv | Hospital appointment records |
| admissions.csv | Patient admission records |
| billing.csv | Hospital billing information |

The datasets are stored in a Databricks Volume and used as the source for the ETL pipeline.

## Data Architecture

The project follows the Medallion Architecture with three layers:

### 1. Bronze Layer – Raw Data Ingestion

- Ingests the four source CSV datasets.
- Uses Auto Loader for data ingestion.
- Adds ingestion metadata, including ingestion timestamps and source file information.
- Creates four Bronze tables.

### 2. Silver Layer – Data Cleaning and Validation

- Performs data cleaning and transformation.
- Handles missing and invalid values.
- Applies data type conversions and validation rules.
- Identifies duplicate records.
- Separates valid and rejected records for data quality management.

The Silver layer contains:
- 4 validated tables
- 4 cleaned and valid tables
- 4 rejected-record tables

### 3. Gold Layer – Business Analytics

Creates four analytical materialized views:

- `gold_appointment_performance`
- `gold_doctor_workload`
- `gold_bed_utilization`
- `gold_billing_summary`

These tables support business reporting and dashboard development.

## ETL Pipeline

The project uses a Databricks Lakeflow Pipeline to execute the Bronze, Silver, and Gold transformations.

**Pipeline Flow:**

Raw CSV Datasets → Bronze Layer → Silver Layer → Gold Layer → AI/BI Dashboard

The pipeline is configured in triggered mode.

## Workflow Automation

A Databricks Workflow named `healthcare_analytics_workflow` automates the project execution.

It contains two tasks:

1. `run_hospital_etl_pipeline` – Executes the healthcare ETL pipeline.
2. `run_healthcare_validation` – Runs the validation notebook after successful pipeline execution.

The validation task is configured to run only when its dependency succeeds.

## Data Validation Results

The following record counts were verified after pipeline execution.

### Bronze Layer

| Table | Records |
|---|---:|
| bronze_patients | 606 |
| bronze_appointments | 3,008 |
| bronze_admissions | 704 |
| bronze_billing | 2,800 |

### Silver Layer – Valid Records

| Table | Records |
|---|---:|
| silver_patients | 580 |
| silver_appointments | 2,958 |
| silver_admissions | 676 |
| silver_billing | 2,757 |

### Silver Layer – Rejected Records

| Table | Records |
|---|---:|
| silver_patients_rejected | 26 |
| silver_appointments_rejected | 50 |
| silver_admissions_rejected | 28 |
| silver_billing_rejected | 43 |

### Gold Layer – Validation

- Total appointments reconciled: 2,958
- Total doctors: 36
- Total admissions reconciled: 676
- Total billed amount: 42,389,839.91

All the above record counts and reconciliation checks were successfully verified.

## Dashboard – Hospital Patient Flow & Billing Analytics

An AI/BI dashboard was developed in Databricks with three analytical pages.

### 1. Appointment Experience

Focuses on appointment performance and patient waiting times.

Key metrics and visualizations:
- Total appointments
- Completed appointments
- No-show rate
- Average waiting time
- Daily appointment trends
- No-show rate by department
- Average waiting time by branch
- Appointment status distribution

### 2. Doctors and Bed Use

Provides insights into doctor workload and hospital resource utilization.

Key metrics and visualizations:
- Total doctors
- Average consultation duration
- Total admissions
- Average length of stay
- Doctor workload
- Completion rate by department
- Admissions by ward type
- Average length of stay by ward type

### 3. Billing and Collections

Analyzes hospital billing and financial performance.

Key metrics and visualizations:
- Total billed amount
- Insurance covered amount
- Patient paid amount
- Outstanding amount
- Collection rate
- Billing trends
- Outstanding amount by branch
- Collection rate by insurance type
- Billing by bill type

## Key Business Insights

- 2,958 valid appointments were identified.
- The overall appointment no-show rate was 10.31%.
- The average patient waiting time was 18.45 minutes.
- A total of 676 valid admissions were processed.
- The average length of stay was approximately 84.9 hours.
- The total billed amount was 42,389,839.91.
- The overall collection rate was 89.36%.

These insights help demonstrate how healthcare operational and financial data can support better business decisions.

## Project Structure

```text
Hospital-Patient-Flow-and-Billing-Analytics/
│
├── transformations/
│   ├── bronze.py
│   ├── silver.py
│   └── gold.py
│
├── healthcare_validation.py
│
├── Hospital_Patient_Flow_Analytics_Dashboard.pdf
│
└── README.md
```

## Learning Outcomes

Through this project, I gained practical experience in:

- Working with Databricks and PySpark.
- Implementing Medallion Architecture.
- Building data ingestion and transformation pipelines.
- Performing data cleaning and quality validation.
- Creating analytical tables using SQL.
- Automating ETL execution using Databricks Workflows.
- Developing interactive AI/BI dashboards.
- Validating data through record counts and reconciliation checks.
- Documenting and managing projects using GitHub.

## Conclusion

The Hospital Patient Flow & Billing Analytics project demonstrates an end-to-end healthcare data engineering and analytics workflow, from raw data ingestion to data transformation, validation, and business intelligence reporting.

It provided hands-on experience in building a structured data pipeline and converting raw operational datasets into meaningful business insights using Databricks.

---

**Project Domain:** Healthcare Analytics  
**Architecture:** Medallion Architecture (Bronze, Silver, Gold)  
**Platform:** Databricks  
**Repository:** Hospital Patient Flow & Billing Analytics
