# Customer Transactions and Loan Data Pipeline

This project demonstrates an end‑to‑end data pipeline that ingests customer account, transactions and loan data from raw CSV files, stages them through **Bronze → Silver → Gold** layers in Azure Data Lake Storage (ADLS) and Databricks, and manages the final Gold layer using **Slowly Changing Dimension (SCD) Type 1** logic.  The pipeline is designed for analytics on bank customers: it cleans, transforms and merges five raw data sets (accounts, customers, loans, loan payments and transactions) into a unified Delta Lake model and surfaces the results to Power BI.

## Overview

The goal of the pipeline is to take raw data residing in Azure Data Lake Storage and turn it into a curated, query‑ready data model for reporting and dashboarding.  The solution uses **Databricks** for scalable data processing, **Delta Lake** for ACID‑compliant storage, and **Azure Key Vault** for secure credential management.  The high‑level flow is:

1. **Ingest raw files (Bronze layer)** – Five CSV files—`accounts.csv`, `customers.csv`, `loans.csv`, `loan_payments.csv` and `transactions.csv`—are copied from a backend storage location into an ADLS Gen 2 *bronze* container via a self‑hosted integration runtime.  Databricks connects to ADLS using a mount point secured through OAuth/Key Vault secrets.

2. **Clean and standardize (Silver layer)** – Using PySpark, the notebook `bronze to silver.ipynb` reads the bronze data, removes duplicates and nulls, converts string date fields into proper date types, and performs joins between tables (e.g., accounts ↔ customers ↔ loans).  The resulting cleaned tables are saved back to ADLS as Delta files in the *silver* container.

3. **Load SCD Type 1 tables (Gold layer)** – The notebook `Silver to Gold.ipynb` creates a `bankdb` database in the Hive metastore and defines five Gold tables (Accounts, Customers, Loans, LoanPayments and Transactions).  For each table it reads the Silver Delta files, drops rows with null primary keys, adds metadata columns (CreatedDate, UpdatedDate, CreatedBy, UpdatedBy), computes a hash key for change detection (using `crc32` and `concat_ws`), and merges the data into Gold tables with **SCD Type 1** semantics (i.e., updates overwrite existing records instead of versioning).  The logic uses the `DeltaTable` API to handle inserts and updates and only writes rows where a change is detected.

4. **Analysis & visualization** – After populating the Gold layer, the data can be queried directly in Databricks or visualized in Power BI.  The sample report shows a **Clustered Bar Chart** comparing how much each customer borrowed, paid back and transacted—revealing that while loan balances are high, repayments and daily transactions are relatively low.

## Setup and Authentication

To mount ADLS Gen 2 storage to Databricks, an Azure Active Directory (AAD) service principal is registered and granted the **Storage Blob Data Contributor** role.  The client ID, tenant ID and client secret are stored in Azure Key Vault.  A secret scope is created in Databricks (e.g., `storage_account_scope`), and the mount point is defined with the appropriate OAuth configuration in the notebook `mount point for ADLS to Databricks.ipynb`.  This secure setup allows notebooks to read and write to ADLS without hard‑coding credentials.

## Project Structure

| File | Description |
| --- | --- |
| `bronze to silver.ipynb` | Databricks notebook to read the raw CSVs from the Bronze layer, perform deduplication, type conversions and joins, and save the cleaned data to the Silver Delta tables. |
| `Silver to Gold.ipynb` | Notebook that defines the Gold tables in the Hive metastore and applies SCD Type 1 merge logic to load data from Silver to Gold. |
| `mount point for ADLS to Databricks.ipynb` | Notebook demonstrating how to mount an ADLS Gen 2 container to Databricks using OAuth credentials stored in Azure Key Vault. |
| `Customer Transactions Loan Data Pipeline_02_Sapana‑patel.pdf` | Project report describing the architecture, ingest/transform/load steps, the SCD logic and the Power BI report. |

## Running the notebooks

1. Configure your Databricks workspace to access an Azure Key Vault secret scope with the service principal credentials and ADLS account details as described in the report.
2. Attach the three notebooks to a cluster running Databricks Runtime 10.4 or later.
3. Run `mount point for ADLS to Databricks.ipynb` once to mount the ADLS Gen 2 container.
4. Run `bronze to silver.ipynb` to read the Bronze data and write Delta tables to the Silver layer.
5. Run `Silver to Gold.ipynb` to populate the Gold tables using SCD Type 1 merge logic.
6. Use SQL or Power BI to query the `bankdb` database and explore insights.

## Challenges and Lessons Learned

- **Secure credential management** – Instead of embedding secrets in notebooks, the pipeline uses Azure Key Vault and Databricks secret scopes to centrally manage service principal credentials.
- **Schema evolution and deduplication** – Raw files can contain duplicate records and inconsistent data types.  The Bronze‑to‑Silver notebook performs deduplication, null filtering and explicit type casting (e.g., converting strings to dates) to ensure a reliable schema.
- **Change detection** – Implementing SCD Type 1 merge logic requires calculating hash keys to detect changes at the row level.  Using `crc32(concat_ws(...))` enables efficient comparison of old versus new records.
- **Power BI integration** – Loading data into Delta tables simplifies consumption in Power BI, as Delta provides ACID guarantees and version control without requiring complex ETL logic.

## License

This project is provided for educational purposes and does not include production data.  Feel free to adapt the notebooks and report for your own learning or projects.