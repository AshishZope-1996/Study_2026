# End-to-End Data Engineering Handbook
## Banking & FinTech | OLTP to OLAP

> **A practical, beginner-friendly guide to designing a cloud data pipeline — from operational banking data to analytical insights.**

| Item | Details |
|---|---|
| **Author** | Ashish Zope \| @decode.dataengineer |
| **Technology focus** | Azure Data Factory · ADLS Gen2 · Azure Databricks · PySpark · Delta Lake · SQL · Power BI |
| **Audience** | Learners and data engineers preparing to build, explain, and operate an end-to-end analytics platform |
| **Depth** | Beginner-friendly foundations with technical depth for mid-level and senior data engineering interviews |

---

## Contents

1. [Project Overview](#1-project-overview)
2. [Business Requirements](#2-business-requirements)
3. [Technology Stack](#3-technology-stack)
4. [End-to-End Architecture](#4-complete-end-to-end-architecture)
5. [OLTP Source Systems](#5-step-1--oltp-source-systems)
6. [Ingestion with Azure Data Factory](#6-step-2--data-ingestion-using-azure-data-factory)
7. [ADLS Gen2 Landing Zone](#7-step-3--adls-gen2-landing-zone)
8. [Bronze Layer](#8-step-4--bronze-layer-raw-data)
9. [Silver Layer and CDC](#9-step-5--silver-layer-cleaned-data)
10. [Gold Layer and Star Schema](#10-step-6--gold-layer-business-ready-data)
11. [Slowly Changing Dimensions](#11-step-7--scd-slowly-changing-dimensions)
12. [OLAP and Analytical Serving](#12-step-8--olap-online-analytical-processing)
13. [Power BI Reporting](#13-step-9--power-bi-business-dashboard)
14. [Error Handling and Data Quality](#14-step-10--error-handling-and-data-quality)
15. [Performance Optimization](#15-step-11--performance-optimization)
16. [ADF Orchestration](#16-step-12--adf-complete-orchestration)
17. [CI/CD](#17-step-13--cicd-implementation)
18. [Project Folder Structure](#18-complete-project-folder-structure)
19. [Interview Project Explanation](#19-real-world-interview-explanation)
20. [Interview Questions](#20-important-senior-data-engineer-interview-questions)
21. [Quick Revision](#21-final-end-to-end-data-flow--quick-revision)
22. [14-Day Implementation Roadmap](#22-recommended-14-day-implementation-roadmap)
23. [Summary](#23-summary)
24. [Final Revision Checklist](#24-final-revision-checklist)
25. [Conclusion](#25-conclusion)

> **How to use this handbook:** Follow the numbered flow from source to reporting. Each implementation explains its purpose and operating behavior, then points to its example, expected result, and interview talking point. SQL and PySpark samples are teaching examples: configure environment-specific paths, credentials, schemas, and policies before running them.

---

# 1. Project Overview

Imagine you are working as a Data Engineer in a banking company.

The bank generates huge amounts of data through different operational applications.

For example:

- Customer Management System
- Core Banking System
- Loan Management System
- Payment Processing System
- Credit Card Management System
- Account Management System

The business wants to analyze this data to understand customer behavior, transaction trends, loan performance, revenue, and financial operations.

However, data is distributed across multiple databases and applications.

Our responsibility is to build a centralized data platform that collects data from these systems, processes it, cleans it, transforms it, and delivers business-ready information.

### What, Why, and How

| Question | Explanation |
|---|---|
| **What is this project?** | A batch-oriented analytical data platform that moves operational banking data into curated datasets and reports. |
| **Why build it?** | Operational databases serve application transactions; analysts need a governed, historical, query-friendly view across business systems. |
| **How does it work?** | ADF extracts and orchestrates; ADLS stores files; Databricks and Delta process Bronze, Silver, and Gold; an OLAP serving layer feeds Power BI. |
| **Example** | A daily transaction extract is validated, summarized by customer and date, and made available for a transaction trend report. |
| **Expected outcome** | Traceable raw data, validated curated tables, and consistent reporting datasets; actual row counts and KPI values depend on source data. |
| **Interview explanation** | Describe the complete path, what each layer owns, and how you handle incremental changes, quality, retries, and reconciliation. |

This is a reference design, not a claim that a particular deployment or production outcome has been achieved.

### Project Objective

Build an end-to-end data engineering solution that transforms operational data into analytical and business-ready datasets.

**Our data journey:**

OLTP → Data Ingestion → Landing → Bronze → Silver → Gold → OLAP → Power BI

---

# 2. Business Requirements

Our banking organization wants to achieve the following:

1. Collect data from multiple operational systems.
2. Perform full and incremental data ingestion.
3. Process millions of banking transactions.
4. Remove duplicate and invalid records.
5. Implement CDC (Change Data Capture).
6. Maintain historical customer information using SCD Type 2.
7. Create business-ready fact and dimension tables.
8. Generate daily and monthly business reports.
9. Implement monitoring and error handling.
10. Build a scalable and reliable data platform.

### Business Questions

The final platform should answer questions such as:

- How many active customers do we have?
- What is the total transaction amount per day?
- Which customers perform the highest transactions?
- Which branches generate the highest revenue?
- What is the total loan outstanding amount?
- How many transactions failed?
- What is the month-over-month transaction growth?

---

# 3. Technology Stack

| Technology | Responsibility |
|---|---|
| PostgreSQL / SQL Server | OLTP Source Database |
| Azure Data Factory | Data Ingestion & Orchestration |
| Azure Data Lake Storage Gen2 | Data Lake Storage |
| Azure Databricks | Data Processing |
| PySpark | Data Transformation |
| Delta Lake | Reliable Data Storage |
| Azure SQL / Databricks SQL | Analytical Data Serving |
| Power BI | Business Reporting |
| Azure Monitor | Monitoring & Alerts |
| Azure Key Vault | Secret Management |
| Azure DevOps | CI/CD |
| Git | Version Control |

---

# 4. Complete End-to-End Architecture

## Architecture Diagram

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eaf3ff","primaryTextColor":"#17324d","primaryBorderColor":"#2878b5","lineColor":"#168c8c","secondaryColor":"#e8f6f4","tertiaryColor":"#f5f8fc","fontFamily":"Arial"}}}%%
flowchart TD

    A[OLTP Source Systems]

    A1[Customer Database]
    A2[Core Banking Database]
    A3[Loan Database]
    A4[Transaction Database]
    A5[Payment Database]

    A --> A1
    A --> A2
    A --> A3
    A --> A4
    A --> A5

    A1 --> B[Azure Data Factory]
    A2 --> B
    A3 --> B
    A4 --> B
    A5 --> B

    B --> C[ADLS Gen2 Landing Zone]

    C --> D[Bronze Layer]

    D --> E[Silver Layer]

    E --> F[Gold Layer]

    F --> G[OLAP / Analytical Serving]

    G --> H[Power BI Dashboards]

    H --> I[Business Users]

    J[Azure Monitor] -. Monitoring .-> B
    J -. Monitoring .-> D
    J -. Monitoring .-> E
    J -. Monitoring .-> F

    K[Azure DevOps / Git] -. CI/CD .-> B
    K -. Deployment .-> D
    K -. Deployment .-> E
    K -. Deployment .-> F
```

### Complete Data Flow

1. Operational data is generated in OLTP databases.
2. Azure Data Factory extracts data from source systems.
3. Extracted files are stored in ADLS Gen2.
4. Bronze layer stores raw data.
5. Silver layer cleans and validates data.
6. Gold layer creates business-ready datasets.
7. OLAP systems serve analytical queries.
8. Power BI generates business dashboards.

### How to Read the Architecture

| Flow | Responsibility | Main hand-off |
|---|---|---|
| **OLTP → ADF** | Read eligible source records using a full-load or incremental strategy. | Source query or CDC feed and a recorded extraction boundary |
| **ADF → Landing** | Orchestrate extraction and persist an immutable copy of each delivered batch. | Files plus batch and source metadata |
| **Landing → Bronze → Silver** | Preserve the delivered data, then validate, standardize, deduplicate, and quarantine rejected rows. | Delta tables and data-quality results |
| **Silver → Gold → OLAP** | Apply business definitions and publish facts, dimensions, and aggregates. | Curated analytical model |
| **OLAP → Power BI** | Serve governed measures and visual exploration to business users. | Semantic model, reports, and dashboards |

> **Design note:** The diagram shows logical responsibilities, not a mandatory one-to-one deployment. For example, the Gold Delta tables may themselves be the serving layer, or they may be published to a separate warehouse depending on latency, concurrency, governance, and cost requirements.

---

# 5. Step 1 – OLTP Source Systems

OLTP stands for Online Transaction Processing.

These are operational databases where actual business transactions happen.

For example:

When a customer transfers ₹5,000 from one account to another, the banking application updates its operational database.

### Source Tables

| Table Name | Description |
|---|---|
| customer | Customer information |
| account | Bank account details |
| transactions | Transaction information |
| loan | Loan information |
| payment | Payment information |
| branch | Branch information |

### Sample Customer Table

```sql
CREATE TABLE customer (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    email VARCHAR(150),
    city VARCHAR(100),
    created_date TIMESTAMP,
    modified_date TIMESTAMP
);
```

### Sample Transaction Table

```sql
CREATE TABLE transactions (
    transaction_id VARCHAR(50) PRIMARY KEY,
    customer_id INT,
    account_id INT,
    amount DECIMAL(18,2),
    transaction_type VARCHAR(50),
    status VARCHAR(30),
    transaction_date TIMESTAMP,
    modified_date TIMESTAMP
);
```

### Sample Data

| transaction_id | customer_id | amount | status |
|---|---:|---:|---|
| TX001 | 101 | 5000 | SUCCESS |
| TX002 | 102 | 3000 | SUCCESS |
| TX003 | 101 | 2000 | FAILED |
| TX004 | 103 | 7000 | SUCCESS |

**Important:** OLTP databases are optimized for inserting and updating operational records, not for complex analytical reporting.

### What, Why, and How

| What | Why | How in this example |
|---|---|---|
| An OLTP source is the database used by an operational application. | Transactions need reliable, low-latency inserts and updates; analytical scans can interfere with that workload. | ADF reads the source tables through a read-only identity and a bounded extraction query or CDC feed. |
| A source table describes an operational entity or event. | Stable keys and change metadata make extraction, deduplication, and reconciliation possible. | `customer` holds customer attributes; `transactions` holds monetary events and their status. |

**Real-world example:** A transfer may create a transaction record and update account balances in the source application. The analytics pipeline reads transaction history without becoming the system that authorizes or posts the transfer.

**Expected output:** Source tables such as the examples below, with primary keys and suitable change-tracking columns. The sample transaction rows remain illustrative; they are not measured project results.

**Interview explanation:** “OLTP is the operational system of record. I extract from it with a controlled, read-oriented pattern and keep analytical workloads in the lake or warehouse.”

> **Implementation note:** The DDL below is illustrative SQL. `TIMESTAMP` and identity/decimal semantics vary by database; choose types, constraints, indexes, and permissions for the actual source engine.

---

# 6. Step 2 – Data Ingestion Using Azure Data Factory

Now we need to move data from OLTP databases to our data lake.

We use Azure Data Factory (ADF).

### Responsibilities of ADF

- Connect to source databases.
- Extract data from multiple tables.
- Perform full and incremental loading.
- Schedule pipelines.
- Execute Copy Activities.
- Trigger Databricks notebooks.
- Handle retries and failures.
- Maintain pipeline execution logs.

### What, Why, and How

| What is ADF? | Why use it? | How does this pipeline work? |
|---|---|---|
| A managed Azure data integration and orchestration service. | It coordinates source reads, file delivery, dependencies, retries, and downstream processing. | Linked services define connections, datasets describe data locations, activities perform work, and pipeline parameters make the flow reusable. |

**Real-world example:** A scheduled pipeline reads a per-table watermark, copies eligible transaction rows to a batch-specific landing path, then starts the Databricks transformation only after the copy succeeds.

**Expected output:** A successful pipeline run has source/target counts, a batch identifier, an extraction boundary, and a recorded status. The actual output is visible in ADF run monitoring and the audit store.

**Interview explanation:** Explain the linked service, integration runtime, parameterization, dependency conditions, retry policy, and how the watermark is committed only after the intended work succeeds.

> **Security and operations:** Prefer managed identity where supported, store secrets in Key Vault, restrict source privileges, and configure retries/timeouts to match source capacity. Retries alone do not make a copy idempotent.

## ADF Pipeline Architecture

```mermaid
flowchart TD

    A[Start Pipeline]

    A --> B[Lookup Watermark Table]
    B --> C[Get Last Successful Load Time]
    C --> D[ForEach Source Table]
    D --> E[Copy Activity]
    E --> F[Extract Source Data]
    F --> G[Write Data to ADLS]
    G --> H[Execute Databricks Notebook]
    H --> I[Validate batch and commit watermark]
    I --> J[Update Audit Table]
    J --> K[Pipeline Completion]

    E -->|failure| L[Record failure; keep watermark]
    H -->|failure| L
    I -->|failure| L
```

## Full Load

Full load means extracting all records from the source table.

```sql
SELECT *
FROM transactions;
```

Example:

If the source table contains 10 lakh records, all 10 lakh records are extracted.

Use full loads for initial seeding, small reference tables, or an explicitly approved rebuild. For large operational tables, coordinate the load window and source impact.

**Expected output:** A snapshot containing all rows visible to the extraction, with a recorded snapshot/batch boundary where the source supports one.

## Incremental Load

Incremental load means extracting only newly inserted or modified records.

```sql
SELECT *
FROM transactions
WHERE modified_date > '2026-12-28 00:00:00';
```

Instead of extracting the complete table, we extract only changed records.

The timestamp shown is a teaching example, not a production watermark strategy. In ADF, bind a persisted lower bound and a captured upper bound as parameters rather than embedding a literal:

```sql
SELECT
    transaction_id,
    customer_id,
    account_id,
    amount,
    transaction_type,
    status,
    transaction_date,
    modified_date
FROM transactions
WHERE modified_date > :previous_watermark
  AND modified_date <= :current_upper_bound;
```

Parameter syntax differs by source connector; use that connector's supported parameter mechanism. Capturing a fixed upper bound makes a run reproducible. If the source only offers timestamps with limited precision, use a tie-breaker such as a monotonically increasing key, an overlap window plus idempotent deduplication, or native CDC. Do not advance the saved watermark past data that has not been durably delivered and processed.

**Expected output:** Only inserts or updates within the bounded interval. A timestamp filter does not detect hard deletes.

### Watermark Table

Create a control table to maintain the last successful extraction timestamp.

```sql
CREATE TABLE control_watermark (
    table_name VARCHAR(100),
    last_watermark TIMESTAMP,
    updated_date TIMESTAMP
);
```

Example:

| table_name | last_watermark |
|---|---|
| customer | 2026-12-28 00:00:00 |
| transactions | 2026-12-28 00:00:00 |
| loan | 2026-12-28 00:00:00 |

**Important:** Update the watermark only after successful processing. In production, use a safe high-watermark boundary and overlap/reconciliation where necessary to avoid missing late-arriving changes.

For hard deletes, use CDC or source deletion indicators because timestamp-based incremental loading alone cannot identify deleted records.

**How to operate it:** Read the last committed boundary at run start; capture the new upper boundary; process and validate that interval; then atomically record the boundary and batch status. If the run fails, replay the same interval safely. A single timestamp column is not sufficient when updates can arrive late or timestamp values collide.

**Interview explanation:** “A watermark is a persisted progress marker, not just a filter value. I commit it only after a successful, reconciled batch and design replay to be idempotent.”

---

# 7. Step 3 – ADLS Gen2 Landing Zone

After extracting data using ADF, we store it in Azure Data Lake Storage Gen2.

This is our landing zone.

### Folder Structure

```text
banking-data-lake/

    landing/

        customer/
        transactions/
        account/
        loan/
        payment/

    bronze/

        customer/
        transactions/
        account/
        loan/
        payment/

    silver/

        customer/
        transactions/
        account/
        loan/
        payment/

    gold/

        fact_transactions/
        fact_loans/
        dim_customer/
        dim_account/
        dim_branch/
        dim_date/

    quarantine/

    logs/

    archive/
```

### Example File Path

```text
landing/transactions/

    year=2026/
        month=12/
            day=29/

                transactions_001.parquet
                transactions_002.parquet
```

### Why Do We Need a Landing Zone?

- Preserve extracted source data.
- Maintain ingestion history.
- Reprocess failed transformations.
- Separate extraction from transformation.
- Support auditing and reconciliation.

### What, Why, and How

| What | Why | How |
|---|---|---|
| A landing zone is the durable hand-off between extraction and transformation. | It decouples source availability from compute availability and allows controlled replay. | ADF writes files under a source/table/batch or event-time path; downstream jobs record which batch they consumed. |

**Real-world example:** If a Databricks job fails after ADF has copied a batch, rerun the transformation against that landed batch instead of re-querying a busy core system.

**Expected output:** Immutable batch files, typically partitioned by a useful business or ingestion date. A batch manifest or audit row should record the source, path, schema/version, counts, and extraction bounds.

**Practical tip:** Parquet is a common columnar landing format for structured data; preserve original payloads when replay/audit requirements demand it. Partition for access and lifecycle patterns, not for every high-cardinality field.

**Interview explanation:** “Landing separates ingestion from transformation and gives us a replayable boundary. Bronze is the managed raw table layer; it is not simply another name for landing.”

---

# 8. Step 4 – Bronze Layer (Raw Data)

Bronze is the first layer of Medallion Architecture.

We load raw data from the landing zone into Delta tables using Azure Databricks.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eaf3ff","primaryTextColor":"#17324d","primaryBorderColor":"#2878b5","lineColor":"#168c8c","secondaryColor":"#e8f6f4","tertiaryColor":"#f5f8fc","fontFamily":"Arial"}}}%%
flowchart LR
    A[OLTP] --> B[ADF extraction]
    B --> C[ADLS landing<br/>immutable batch files]
    C --> D[Bronze<br/>raw Delta + lineage]
    D --> E[Silver<br/>validated + standardized]
    E --> F[Gold<br/>facts, dimensions, aggregates]
    F --> G[OLAP serving]
    G --> H[Power BI]
```

### What, Why, and How

| What | Why | How |
|---|---|---|
| Bronze is the persisted raw/near-raw Delta representation of delivered source data. | It preserves lineage and supports replay without repeatedly querying OLTP. | Read a known landing batch, add operational metadata, and append or merge it idempotently into a table. |

**Real-world example:** A transaction file from one ADF run is stored with its source name, ingestion time, and batch ID so that a later data-quality issue can be traced to its delivered batch.

### Responsibilities

- Preserve source data.
- Add ingestion timestamp.
- Add source system information.
- Maintain batch ID.
- Track ingestion history.
- Avoid complex business transformations.

### Bronze Architecture

```mermaid
flowchart TD

    A[ADLS Landing Files]

    A --> B[Databricks Notebook]

    B --> C[Read Raw Data]

    C --> D[Add Metadata]

    D --> E[Write Delta Table]

    E --> F[Bronze Transactions]
```

### PySpark Implementation

The code below demonstrates the transformation. The path, catalog, and batch identifier are placeholders; pass them as job parameters and use a governed Unity Catalog external location or approved storage credential in a real workspace. `/mnt` mounts are a legacy pattern and should not be assumed to exist.

```python
from pyspark.sql.functions import (
    current_timestamp,
    lit
)

df = spark.read.parquet(
    "/mnt/landing/transactions/"
)

bronze_df = (
    df
    .withColumn(
        "ingestion_timestamp",
        current_timestamp()
    )
    .withColumn(
        "source_system",
        lit("CORE_BANKING")
    )
    .withColumn(
        "batch_id",
        lit("B001")
    )
)

bronze_df.write \
    .format("delta") \
    .mode("append") \
    .saveAsTable("bronze.transactions")
```

### Bronze Output

The table retains the source columns and adds lineage columns. Sample metadata values are illustrative.

| transaction_id | customer_id | amount | status |
|---|---:|---:|---|
| TX001 | 101 | 5000 | SUCCESS |
| TX002 | 102 | 3000 | SUCCESS |
| TX003 | 101 | 2000 | FAILED |
| TX004 | 103 | 7000 | SUCCESS |

Each row also carries `source_system = CORE_BANKING`, `batch_id = B001`, and an `ingestion_timestamp` set by the job.

**Expected output:** One raw-preserving Delta batch with all source rows, including failed transactions; “failed” is a business status, not automatically a data-quality rejection.

**Interview explanation:** “We use Bronze as our raw historical storage layer. It helps us maintain source traceability and reprocess data without extracting everything again from the operational system.” The example uses append mode for clarity; production reruns must be idempotent (for example, by batch identity and a deterministic merge/replace strategy) so a retry does not duplicate a previously committed batch.

---

# 9. Step 5 – Silver Layer (Cleaned Data)

Silver is the transformation and validation layer.

Here we use PySpark to clean and standardi# End-to-End Data Engineering Handbook
## Banking & FinTech | OLTP to OLAP

> **A practical, beginner-friendly guide to designing a cloud data pipeline — from operational banking data to analytical insights.**

| Item | Details |
|---|---|
| **Author** | Ashish Zope \| @decode.dataengineer |
| **Technology focus** | Azure Data Factory · ADLS Gen2 · Azure Databricks · PySpark · Delta Lake · SQL · Power BI |
| **Audience** | Learners and data engineers preparing to build, explain, and operate an end-to-end analytics platform |
| **Depth** | Beginner-friendly foundations with technical depth for mid-level and senior data engineering interviews |

---

## Contents

1. [Project Overview](#1-project-overview)
2. [Business Requirements](#2-business-requirements)
3. [Technology Stack](#3-technology-stack)
4. [End-to-End Architecture](#4-complete-end-to-end-architecture)
5. [OLTP Source Systems](#5-step-1--oltp-source-systems)
6. [Ingestion with Azure Data Factory](#6-step-2--data-ingestion-using-azure-data-factory)
7. [ADLS Gen2 Landing Zone](#7-step-3--adls-gen2-landing-zone)
8. [Bronze Layer](#8-step-4--bronze-layer-raw-data)
9. [Silver Layer and CDC](#9-step-5--silver-layer-cleaned-data)
10. [Gold Layer and Star Schema](#10-step-6--gold-layer-business-ready-data)
11. [Slowly Changing Dimensions](#11-step-7--scd-slowly-changing-dimensions)
12. [OLAP and Analytical Serving](#12-step-8--olap-online-analytical-processing)
13. [Power BI Reporting](#13-step-9--power-bi-business-dashboard)
14. [Error Handling and Data Quality](#14-step-10--error-handling-and-data-quality)
15. [Performance Optimization](#15-step-11--performance-optimization)
16. [ADF Orchestration](#16-step-12--adf-complete-orchestration)
17. [CI/CD](#17-step-13--cicd-implementation)
18. [Project Folder Structure](#18-complete-project-folder-structure)
19. [Interview Project Explanation](#19-real-world-interview-explanation)
20. [Interview Questions](#20-important-senior-data-engineer-interview-questions)
21. [Quick Revision](#21-final-end-to-end-data-flow--quick-revision)
22. [14-Day Implementation Roadmap](#22-recommended-14-day-implementation-roadmap)
23. [Summary](#23-summary)
24. [Final Revision Checklist](#24-final-revision-checklist)
25. [Conclusion](#25-conclusion)

> **How to use this handbook:** Follow the numbered flow from source to reporting. Each implementation explains its purpose and operating behavior, then points to its example, expected result, and interview talking point. SQL and PySpark samples are teaching examples: configure environment-specific paths, credentials, schemas, and policies before running them.

---

# 1. Project Overview

Imagine you are working as a Data Engineer in a banking company.

The bank generates huge amounts of data through different operational applications.

For example:

- Customer Management System
- Core Banking System
- Loan Management System
- Payment Processing System
- Credit Card Management System
- Account Management System

The business wants to analyze this data to understand customer behavior, transaction trends, loan performance, revenue, and financial operations.

However, data is distributed across multiple databases and applications.

Our responsibility is to build a centralized data platform that collects data from these systems, processes it, cleans it, transforms it, and delivers business-ready information.

### What, Why, and How

| Question | Explanation |
|---|---|
| **What is this project?** | A batch-oriented analytical data platform that moves operational banking data into curated datasets and reports. |
| **Why build it?** | Operational databases serve application transactions; analysts need a governed, historical, query-friendly view across business systems. |
| **How does it work?** | ADF extracts and orchestrates; ADLS stores files; Databricks and Delta process Bronze, Silver, and Gold; an OLAP serving layer feeds Power BI. |
| **Example** | A daily transaction extract is validated, summarized by customer and date, and made available for a transaction trend report. |
| **Expected outcome** | Traceable raw data, validated curated tables, and consistent reporting datasets; actual row counts and KPI values depend on source data. |
| **Interview explanation** | Describe the complete path, what each layer owns, and how you handle incremental changes, quality, retries, and reconciliation. |

This is a reference design, not a claim that a particular deployment or production outcome has been achieved.

### Project Objective

Build an end-to-end data engineering solution that transforms operational data into analytical and business-ready datasets.

**Our data journey:**

OLTP → Data Ingestion → Landing → Bronze → Silver → Gold → OLAP → Power BI

---

# 2. Business Requirements

Our banking organization wants to achieve the following:

1. Collect data from multiple operational systems.
2. Perform full and incremental data ingestion.
3. Process millions of banking transactions.
4. Remove duplicate and invalid records.
5. Implement CDC (Change Data Capture).
6. Maintain historical customer information using SCD Type 2.
7. Create business-ready fact and dimension tables.
8. Generate daily and monthly business reports.
9. Implement monitoring and error handling.
10. Build a scalable and reliable data platform.

### Business Questions

The final platform should answer questions such as:

- How many active customers do we have?
- What is the total transaction amount per day?
- Which customers perform the highest transactions?
- Which branches generate the highest revenue?
- What is the total loan outstanding amount?
- How many transactions failed?
- What is the month-over-month transaction growth?

---

# 3. Technology Stack

| Technology | Responsibility |
|---|---|
| PostgreSQL / SQL Server | OLTP Source Database |
| Azure Data Factory | Data Ingestion & Orchestration |
| Azure Data Lake Storage Gen2 | Data Lake Storage |
| Azure Databricks | Data Processing |
| PySpark | Data Transformation |
| Delta Lake | Reliable Data Storage |
| Azure SQL / Databricks SQL | Analytical Data Serving |
| Power BI | Business Reporting |
| Azure Monitor | Monitoring & Alerts |
| Azure Key Vault | Secret Management |
| Azure DevOps | CI/CD |
| Git | Version Control |

---

# 4. Complete End-to-End Architecture

## Architecture Diagram

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eaf3ff","primaryTextColor":"#17324d","primaryBorderColor":"#2878b5","lineColor":"#168c8c","secondaryColor":"#e8f6f4","tertiaryColor":"#f5f8fc","fontFamily":"Arial"}}}%%
flowchart TD

    A[OLTP Source Systems]

    A1[Customer Database]
    A2[Core Banking Database]
    A3[Loan Database]
    A4[Transaction Database]
    A5[Payment Database]

    A --> A1
    A --> A2
    A --> A3
    A --> A4
    A --> A5

    A1 --> B[Azure Data Factory]
    A2 --> B
    A3 --> B
    A4 --> B
    A5 --> B

    B --> C[ADLS Gen2 Landing Zone]

    C --> D[Bronze Layer]

    D --> E[Silver Layer]

    E --> F[Gold Layer]

    F --> G[OLAP / Analytical Serving]

    G --> H[Power BI Dashboards]

    H --> I[Business Users]

    J[Azure Monitor] -. Monitoring .-> B
    J -. Monitoring .-> D
    J -. Monitoring .-> E
    J -. Monitoring .-> F

    K[Azure DevOps / Git] -. CI/CD .-> B
    K -. Deployment .-> D
    K -. Deployment .-> E
    K -. Deployment .-> F
```

### Complete Data Flow

1. Operational data is generated in OLTP databases.
2. Azure Data Factory extracts data from source systems.
3. Extracted files are stored in ADLS Gen2.
4. Bronze layer stores raw data.
5. Silver layer cleans and validates data.
6. Gold layer creates business-ready datasets.
7. OLAP systems serve analytical queries.
8. Power BI generates business dashboards.

### How to Read the Architecture

| Flow | Responsibility | Main hand-off |
|---|---|---|
| **OLTP → ADF** | Read eligible source records using a full-load or incremental strategy. | Source query or CDC feed and a recorded extraction boundary |
| **ADF → Landing** | Orchestrate extraction and persist an immutable copy of each delivered batch. | Files plus batch and source metadata |
| **Landing → Bronze → Silver** | Preserve the delivered data, then validate, standardize, deduplicate, and quarantine rejected rows. | Delta tables and data-quality results |
| **Silver → Gold → OLAP** | Apply business definitions and publish facts, dimensions, and aggregates. | Curated analytical model |
| **OLAP → Power BI** | Serve governed measures and visual exploration to business users. | Semantic model, reports, and dashboards |

> **Design note:** The diagram shows logical responsibilities, not a mandatory one-to-one deployment. For example, the Gold Delta tables may themselves be the serving layer, or they may be published to a separate warehouse depending on latency, concurrency, governance, and cost requirements.

---

# 5. Step 1 – OLTP Source Systems

OLTP stands for Online Transaction Processing.

These are operational databases where actual business transactions happen.

For example:

When a customer transfers ₹5,000 from one account to another, the banking application updates its operational database.

### Source Tables

| Table Name | Description |
|---|---|
| customer | Customer information |
| account | Bank account details |
| transactions | Transaction information |
| loan | Loan information |
| payment | Payment information |
| branch | Branch information |

### Sample Customer Table

```sql
CREATE TABLE customer (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    email VARCHAR(150),
    city VARCHAR(100),
    created_date TIMESTAMP,
    modified_date TIMESTAMP
);
```

### Sample Transaction Table

```sql
CREATE TABLE transactions (
    transaction_id VARCHAR(50) PRIMARY KEY,
    customer_id INT,
    account_id INT,
    amount DECIMAL(18,2),
    transaction_type VARCHAR(50),
    status VARCHAR(30),
    transaction_date TIMESTAMP,
    modified_date TIMESTAMP
);
```

### Sample Data

| transaction_id | customer_id | amount | status |
|---|---:|---:|---|
| TX001 | 101 | 5000 | SUCCESS |
| TX002 | 102 | 3000 | SUCCESS |
| TX003 | 101 | 2000 | FAILED |
| TX004 | 103 | 7000 | SUCCESS |

**Important:** OLTP databases are optimized for inserting and updating operational records, not for complex analytical reporting.

### What, Why, and How

| What | Why | How in this example |
|---|---|---|
| An OLTP source is the database used by an operational application. | Transactions need reliable, low-latency inserts and updates; analytical scans can interfere with that workload. | ADF reads the source tables through a read-only identity and a bounded extraction query or CDC feed. |
| A source table describes an operational entity or event. | Stable keys and change metadata make extraction, deduplication, and reconciliation possible. | `customer` holds customer attributes; `transactions` holds monetary events and their status. |

**Real-world example:** A transfer may create a transaction record and update account balances in the source application. The analytics pipeline reads transaction history without becoming the system that authorizes or posts the transfer.

**Expected output:** Source tables such as the examples below, with primary keys and suitable change-tracking columns. The sample transaction rows remain illustrative; they are not measured project results.

**Interview explanation:** “OLTP is the operational system of record. I extract from it with a controlled, read-oriented pattern and keep analytical workloads in the lake or warehouse.”

> **Implementation note:** The DDL below is illustrative SQL. `TIMESTAMP` and identity/decimal semantics vary by database; choose types, constraints, indexes, and permissions for the actual source engine.

---

# 6. Step 2 – Data Ingestion Using Azure Data Factory

Now we need to move data from OLTP databases to our data lake.

We use Azure Data Factory (ADF).

### Responsibilities of ADF

- Connect to source databases.
- Extract data from multiple tables.
- Perform full and incremental loading.
- Schedule pipelines.
- Execute Copy Activities.
- Trigger Databricks notebooks.
- Handle retries and failures.
- Maintain pipeline execution logs.

### What, Why, and How

| What is ADF? | Why use it? | How does this pipeline work? |
|---|---|---|
| A managed Azure data integration and orchestration service. | It coordinates source reads, file delivery, dependencies, retries, and downstream processing. | Linked services define connections, datasets describe data locations, activities perform work, and pipeline parameters make the flow reusable. |

**Real-world example:** A scheduled pipeline reads a per-table watermark, copies eligible transaction rows to a batch-specific landing path, then starts the Databricks transformation only after the copy succeeds.

**Expected output:** A successful pipeline run has source/target counts, a batch identifier, an extraction boundary, and a recorded status. The actual output is visible in ADF run monitoring and the audit store.

**Interview explanation:** Explain the linked service, integration runtime, parameterization, dependency conditions, retry policy, and how the watermark is committed only after the intended work succeeds.

> **Security and operations:** Prefer managed identity where supported, store secrets in Key Vault, restrict source privileges, and configure retries/timeouts to match source capacity. Retries alone do not make a copy idempotent.

## ADF Pipeline Architecture

```mermaid
flowchart TD

    A[Start Pipeline]

    A --> B[Lookup Watermark Table]
    B --> C[Get Last Successful Load Time]
    C --> D[ForEach Source Table]
    D --> E[Copy Activity]
    E --> F[Extract Source Data]
    F --> G[Write Data to ADLS]
    G --> H[Execute Databricks Notebook]
    H --> I[Validate batch and commit watermark]
    I --> J[Update Audit Table]
    J --> K[Pipeline Completion]

    E -->|failure| L[Record failure; keep watermark]
    H -->|failure| L
    I -->|failure| L
```

## Full Load

Full load means extracting all records from the source table.

```sql
SELECT *
FROM transactions;
```

Example:

If the source table contains 10 lakh records, all 10 lakh records are extracted.

Use full loads for initial seeding, small reference tables, or an explicitly approved rebuild. For large operational tables, coordinate the load window and source impact.

**Expected output:** A snapshot containing all rows visible to the extraction, with a recorded snapshot/batch boundary where the source supports one.

## Incremental Load

Incremental load means extracting only newly inserted or modified records.

```sql
SELECT *
FROM transactions
WHERE modified_date > '2026-12-28 00:00:00';
```

Instead of extracting the complete table, we extract only changed records.

The timestamp shown is a teaching example, not a production watermark strategy. In ADF, bind a persisted lower bound and a captured upper bound as parameters rather than embedding a literal:

```sql
SELECT
    transaction_id,
    customer_id,
    account_id,
    amount,
    transaction_type,
    status,
    transaction_date,
    modified_date
FROM transactions
WHERE modified_date > :previous_watermark
  AND modified_date <= :current_upper_bound;
```

Parameter syntax differs by source connector; use that connector's supported parameter mechanism. Capturing a fixed upper bound makes a run reproducible. If the source only offers timestamps with limited precision, use a tie-breaker such as a monotonically increasing key, an overlap window plus idempotent deduplication, or native CDC. Do not advance the saved watermark past data that has not been durably delivered and processed.

**Expected output:** Only inserts or updates within the bounded interval. A timestamp filter does not detect hard deletes.

### Watermark Table

Create a control table to maintain the last successful extraction timestamp.

```sql
CREATE TABLE control_watermark (
    table_name VARCHAR(100),
    last_watermark TIMESTAMP,
    updated_date TIMESTAMP
);
```

Example:

| table_name | last_watermark |
|---|---|
| customer | 2026-12-28 00:00:00 |
| transactions | 2026-12-28 00:00:00 |
| loan | 2026-12-28 00:00:00 |

**Important:** Update the watermark only after successful processing. In production, use a safe high-watermark boundary and overlap/reconciliation where necessary to avoid missing late-arriving changes.

For hard deletes, use CDC or source deletion indicators because timestamp-based incremental loading alone cannot identify deleted records.

**How to operate it:** Read the last committed boundary at run start; capture the new upper boundary; process and validate that interval; then atomically record the boundary and batch status. If the run fails, replay the same interval safely. A single timestamp column is not sufficient when updates can arrive late or timestamp values collide.

**Interview explanation:** “A watermark is a persisted progress marker, not just a filter value. I commit it only after a successful, reconciled batch and design replay to be idempotent.”

---

# 7. Step 3 – ADLS Gen2 Landing Zone

After extracting data using ADF, we store it in Azure Data Lake Storage Gen2.

This is our landing zone.

### Folder Structure

```text
banking-data-lake/

    landing/

        customer/
        transactions/
        account/
        loan/
        payment/

    bronze/

        customer/
        transactions/
        account/
        loan/
        payment/

    silver/

        customer/
        transactions/
        account/
        loan/
        payment/

    gold/

        fact_transactions/
        fact_loans/
        dim_customer/
        dim_account/
        dim_branch/
        dim_date/

    quarantine/

    logs/

    archive/
```

### Example File Path

```text
landing/transactions/

    year=2026/
        month=12/
            day=29/

                transactions_001.parquet
                transactions_002.parquet
```

### Why Do We Need a Landing Zone?

- Preserve extracted source data.
- Maintain ingestion history.
- Reprocess failed transformations.
- Separate extraction from transformation.
- Support auditing and reconciliation.

### What, Why, and How

| What | Why | How |
|---|---|---|
| A landing zone is the durable hand-off between extraction and transformation. | It decouples source availability from compute availability and allows controlled replay. | ADF writes files under a source/table/batch or event-time path; downstream jobs record which batch they consumed. |

**Real-world example:** If a Databricks job fails after ADF has copied a batch, rerun the transformation against that landed batch instead of re-querying a busy core system.

**Expected output:** Immutable batch files, typically partitioned by a useful business or ingestion date. A batch manifest or audit row should record the source, path, schema/version, counts, and extraction bounds.

**Practical tip:** Parquet is a common columnar landing format for structured data; preserve original payloads when replay/audit requirements demand it. Partition for access and lifecycle patterns, not for every high-cardinality field.

**Interview explanation:** “Landing separates ingestion from transformation and gives us a replayable boundary. Bronze is the managed raw table layer; it is not simply another name for landing.”

---

# 8. Step 4 – Bronze Layer (Raw Data)

Bronze is the first layer of Medallion Architecture.

We load raw data from the landing zone into Delta tables using Azure Databricks.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eaf3ff","primaryTextColor":"#17324d","primaryBorderColor":"#2878b5","lineColor":"#168c8c","secondaryColor":"#e8f6f4","tertiaryColor":"#f5f8fc","fontFamily":"Arial"}}}%%
flowchart LR
    A[OLTP] --> B[ADF extraction]
    B --> C[ADLS landing<br/>immutable batch files]
    C --> D[Bronze<br/>raw Delta + lineage]
    D --> E[Silver<br/>validated + standardized]
    E --> F[Gold<br/>facts, dimensions, aggregates]
    F --> G[OLAP serving]
    G --> H[Power BI]
```

### What, Why, and How

| What | Why | How |
|---|---|---|
| Bronze is the persisted raw/near-raw Delta representation of delivered source data. | It preserves lineage and supports replay without repeatedly querying OLTP. | Read a known landing batch, add operational metadata, and append or merge it idempotently into a table. |

**Real-world example:** A transaction file from one ADF run is stored with its source name, ingestion time, and batch ID so that a later data-quality issue can be traced to its delivered batch.

### Responsibilities

- Preserve source data.
- Add ingestion timestamp.
- Add source system information.
- Maintain batch ID.
- Track ingestion history.
- Avoid complex business transformations.

### Bronze Architecture

```mermaid
flowchart TD

    A[ADLS Landing Files]

    A --> B[Databricks Notebook]

    B --> C[Read Raw Data]

    C --> D[Add Metadata]

    D --> E[Write Delta Table]

    E --> F[Bronze Transactions]
```

### PySpark Implementation

The code below demonstrates the transformation. The path, catalog, and batch identifier are placeholders; pass them as job parameters and use a governed Unity Catalog external location or approved storage credential in a real workspace. `/mnt` mounts are a legacy pattern and should not be assumed to exist.

```python
from pyspark.sql.functions import (
    current_timestamp,
    lit
)

df = spark.read.parquet(
    "/mnt/landing/transactions/"
)

bronze_df = (
    df
    .withColumn(
        "ingestion_timestamp",
        current_timestamp()
    )
    .withColumn(
        "source_system",
        lit("CORE_BANKING")
    )
    .withColumn(
        "batch_id",
        lit("B001")
    )
)

bronze_df.write \
    .format("delta") \
    .mode("append") \
    .saveAsTable("bronze.transactions")
```

### Bronze Output

The table retains the source columns and adds lineage columns. Sample metadata values are illustrative.

| transaction_id | customer_id | amount | status |
|---|---:|---:|---|
| TX001 | 101 | 5000 | SUCCESS |
| TX002 | 102 | 3000 | SUCCESS |
| TX003 | 101 | 2000 | FAILED |
| TX004 | 103 | 7000 | SUCCESS |

Each row also carries `source_system = CORE_BANKING`, `batch_id = B001`, and an `ingestion_timestamp` set by the job.

**Expected output:** One raw-preserving Delta batch with all source rows, including failed transactions; “failed” is a business status, not automatically a data-quality rejection.

**Interview explanation:** “We use Bronze as our raw historical storage layer. It helps us maintain source traceability and reprocess data without extracting everything again from the operational system.” The example uses append mode for clarity; production reruns must be idempotent (for example, by batch identity and a deterministic merge/replace strategy) so a retry does not duplicate a previously committed batch.

---

# 9. Step 5 – Silver Layer (Cleaned Data)

Silver is the transformation and validation layer.

Here we use PySpark to clean and standardize data.

### What, Why, and How

| What | Why | How |
|---|---|---|
| Silver contains standardized, validated records with explicit handling for duplicates and invalid data. | Gold logic and reports should consume consistent, explainable data rather than repeatedly reimplement quality rules. | Apply schema/cast checks, business rules, deduplication, and CDC; write accepted and rejected rows to controlled destinations. |

**Real-world example:** Repeated delivery of a transaction can be deduplicated by business key and source change sequence; a missing amount can be quarantined with a reason instead of silently dropped.

### Transformations

1. Remove duplicate records.
2. Handle null values.
3. Validate data types.
4. Standardize date formats.
5. Validate transaction amounts.
6. Apply CDC operations.
7. Identify invalid records.
8. Maintain audit columns.

### Example Input

| transaction_id | customer_id | amount |
|---|---|---:|
| TX001 | 101 | 5000 |
| TX002 | 102 | 3000 |
| TX002 | 102 | 3000 |
| TX003 | 101 | NULL |
| TX004 | 103 | -700 |

### Problems

- TX002 is duplicated.
- TX003 contains a null amount.
- TX004 contains an invalid negative amount under our business rule.

### PySpark Implementation

This example applies the stated training rule that a null or negative amount is invalid. Real banking domains may use negative amounts for reversals or refunds; define the rule with the business owner before applying it.

```python
from pyspark.sql.functions import (
    col,
    row_number,
    when
)

from pyspark.sql.window import Window

df = spark.table("bronze.transactions")

window_spec = (
    Window
    .partitionBy("transaction_id")
    .orderBy(
        col("ingestion_timestamp").desc(),
        col("batch_id").desc()
    )
)

dedup_df = (
    df
    .withColumn(
        "rn",
        row_number().over(window_spec)
    )
    .filter(col("rn") == 1)
    .drop("rn")
)

classified_df = dedup_df.withColumn(
    "rejection_reason",
    when(col("amount").isNull(), "AMOUNT_IS_NULL")
    .when(col("amount") < 0, "AMOUNT_IS_NEGATIVE")
)

valid_df = classified_df.filter(
    col("rejection_reason").isNull()
).drop("rejection_reason")

invalid_df = classified_df.filter(
    col("rejection_reason").isNotNull()
)

valid_df.write \
    .format("delta") \
    .mode("overwrite") \
    .saveAsTable("silver.transactions")

invalid_df.write \
    .format("delta") \
    .mode("append") \
    .saveAsTable("quarantine.transactions")
```

`row_number()` keeps one row per transaction ID. If two deliveries have the same ingestion timestamp and batch ID, the ordering still needs a stable source sequence/version (or another deterministic tie-breaker); otherwise which duplicate wins is not guaranteed. The overwrite shown is appropriate only for a complete-table teaching run. Incremental production loads generally use a batch-aware `MERGE` or another idempotent write pattern and retain quarantine metadata. The quarantine append is also illustrative; production replays should key rejected rows by source event and batch so a retry does not create duplicate rejection records.

### Silver Output

| Destination | transaction_id | customer_id | amount | rejection_reason |
|---|---|---:|---:|---|
| `silver.transactions` | TX001 | 101 | 5000 | — |
| `silver.transactions` | TX002 | 102 | 3000 | — |
| `quarantine.transactions` | TX003 | 101 | NULL | AMOUNT_IS_NULL |
| `quarantine.transactions` | TX004 | 103 | -700 | AMOUNT_IS_NEGATIVE |

The duplicate TX002 is represented once in Silver. The sample input does not include ingestion metadata, so its winner depends on the ordering fields available in the actual Bronze data.

**Expected output:** Two accepted unique transactions and two quarantined invalid rows for the example input. Counts should be recorded and reconciled per batch.

**Interview explanation:** Explain the quality rule, deterministic deduplication keys, quarantine reason, and why the shown table overwrite is only for a full-refresh example.

### CDC – Change Data Capture

CDC identifies changes occurring in the source system.

**What / why / how:** Change Data Capture represents inserts, updates, and deletes so downstream tables can stay synchronized without re-reading the entire source. A source connector, transaction log, or explicit change feed emits changes; the pipeline orders and applies them to the current-state table. The code below is a Delta SQL pattern and assumes the source is already deduplicated to one applicable change per key for the processing batch.

Three major operations:

| Operation | Meaning |
|---|---|
| INSERT | New record |
| UPDATE | Existing record modified |
| DELETE | Existing record deleted |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eaf3ff","primaryTextColor":"#17324d","primaryBorderColor":"#2878b5","lineColor":"#168c8c","secondaryColor":"#e8f6f4","tertiaryColor":"#f5f8fc","fontFamily":"Arial"}}}%%
flowchart LR
    A[Source change event] --> B{Operation}
    B -->|INSERT| C[Create current row]
    B -->|UPDATE| D[Apply latest values]
    B -->|DELETE| E[Delete or mark deleted]
    C --> F[Silver current state]
    D --> F
    E --> F
    G[Event order + dedup + replay controls] -. govern .-> F
```

Example:

A customer changes their city from Pune to Mumbai.

We receive the updated customer record from the source system.

Using Delta MERGE:

```sql
MERGE INTO silver.customer AS target

USING staging.customer AS source

ON target.customer_id = source.customer_id

WHEN MATCHED
AND source.operation = 'DELETE'
THEN DELETE

WHEN MATCHED
THEN UPDATE SET *

WHEN NOT MATCHED
AND source.operation <> 'DELETE'
THEN INSERT *;
```

This maintains the current state of the Silver table.

**Important:** Production CDC processing must handle event ordering, duplicate events, replay and late-arriving changes.

**Real-world example:** A DELETE event for a customer must remove or mark the current Silver record according to retention and downstream history requirements; it cannot be inferred from a missing row in an ordinary timestamp extract.

**Expected output:** The Silver current-state row reflects the latest valid source event. Preserve event sequence/operation metadata in the ingestion or audit history when replay and investigation are required.

**Interview explanation:** “CDC is an event-application problem as well as an extraction problem: I need ordering, idempotency, delete semantics, and a replay strategy, not just a MERGE statement.”

---

# 10. Step 6 – Gold Layer (Business-Ready Data)

Gold is the final curated layer.

Here we create business-ready datasets.

### What, Why, and How

| What | Why | How |
|---|---|---|
| Gold is the consumption-oriented layer of curated business facts, dimensions, and aggregates. | Shared definitions reduce inconsistent reporting and make common analytical queries easier to use. | Set the grain first, resolve dimension keys, apply approved business rules, and publish tested Delta tables or warehouse objects. |

**Real-world example:** A transaction fact can have one row per posted transaction, while a separate customer summary can have one row per customer and reporting period. Those are different grains and should not be confused.

### Responsibilities

- Create fact tables.
- Create dimension tables.
- Apply business logic.
- Calculate KPIs.
- Create aggregations.
- Prepare reporting datasets.

## Star Schema Architecture

```mermaid
flowchart TD

    A[DIM CUSTOMER]

    B[DIM ACCOUNT]

    C[DIM BRANCH]

    D[DIM DATE]

    E[FACT TRANSACTIONS]

    A --> E
    B --> E
    C --> E
    D --> E
```

### Dimension Tables

| Table | Description |
|---|---|
| dim_customer | Customer details |
| dim_account | Account details |
| dim_branch | Branch information |
| dim_date | Calendar information |

### Fact Tables

| Table | Description |
|---|---|
| fact_transactions | Transaction metrics |
| fact_loans | Loan metrics |
| fact_payments | Payment metrics |

> **Modeling rule:** State the grain of every fact in plain language (for example, “one row per source transaction”). Use surrogate dimension keys where the warehouse model requires them, retain business keys for traceability, and define how late-arriving facts and unknown dimension members are handled.

### Gold PySpark Implementation

This code creates a customer-level aggregate, not the transaction-grain `fact_transactions` table listed above. It is intentionally named `gold.customer_transaction_summary`; use the relevant transaction key, date key, and dimension keys when building the actual fact table.

```python
from pyspark.sql.functions import (
    sum,
    count,
    col
)

df = spark.table("silver.transactions")

gold_df = (
    df
    .filter(
        col("status") == "SUCCESS"
    )
    .groupBy("customer_id")
    .agg(
        sum("amount").alias(
            "total_transaction_amount"
        ),
        count("transaction_id").alias(
            "total_transactions"
        )
    )
)

gold_df.write \
    .format("delta") \
    .mode("overwrite") \
    .saveAsTable(
        "gold.customer_transaction_summary"
    )
```

### Gold Output

| customer_id | total_transaction_amount | total_transactions |
|---|---:|---:|
| 101 | 5000 | 1 |
| 102 | 3000 | 1 |
| 103 | 7000 | 1 |

Now the business team can directly consume these datasets.

**Expected output:** One row for each customer with at least one successful transaction in the input. The displayed values illustrate the earlier sample transactions; real amounts depend on the input batch and business definitions.

**Interview explanation:** Describe the output grain, success-status rule, aggregate measures, and how the table is refreshed or incrementally maintained. Mention that a customer summary and a transaction fact serve different query needs.

---

# 11. Step 7 – SCD (Slowly Changing Dimensions)

SCD is used to maintain historical changes in dimension tables.

### What, Why, and How

| What | Why | How |
|---|---|---|
| Slowly Changing Dimension (SCD) techniques define how dimension attribute changes are retained. | Analysts may need either the latest state only or the state that was true at an earlier time. | Select Type 1 or Type 2 according to the attribute and reporting requirement; process only valid, deduplicated changes. |

**Real-world example:** A customer moves from Pune to Mumbai. A “current customer count by city” can use the latest row, while an as-of report needs the historical row valid on the transaction date.

Example:

A customer changes their city.

Old value: Pune

New value: Mumbai

## SCD Type 1

Overwrite the existing record.

| customer_id | customer_name | city |
|---|---|---|
| 101 | Rahul | Mumbai |

Previous information is lost.

## SCD Type 2

Maintain historical records.

| customer_id | city | is_current | start_date | end_date |
|---|---|---|---|---|
| 101 | Pune | False | 2025-01-01 | 2026-12-28 |
| 101 | Mumbai | True | 2026-12-29 | NULL |

### Why SCD Type 2?

It allows the business to understand historical customer information.

For example:

"What was the customer's registered city when a transaction occurred last year?"

We implement SCD Type 2 using Delta MERGE and a controlled insert/update process.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eaf3ff","primaryTextColor":"#17324d","primaryBorderColor":"#2878b5","lineColor":"#168c8c","secondaryColor":"#e8f6f4","tertiaryColor":"#f5f8fc","fontFamily":"Arial"}}}%%
flowchart LR
    A[Changed customer] --> B[Expire current version]
    B --> C[Insert new current version]
    C --> D[Keep both versions]
    D --> E[As-of historical analysis]
```

### SCD Type 2 Delta SQL Pattern

The following pattern assumes `staged_customer_changes` contains only genuinely changed customers, has one deterministically selected row per customer for this batch, and includes `change_effective_ts`. First create one action to expire the old current row and a second action that cannot match, to insert the new version:

```sql
CREATE OR REPLACE TEMP VIEW scd2_actions AS
SELECT
    customer_id AS merge_key,
    customer_id,
    customer_name,
    city,
    change_effective_ts,
    'EXPIRE' AS action
FROM staged_customer_changes

UNION ALL

SELECT
    CAST(NULL AS INT) AS merge_key,
    customer_id,
    customer_name,
    city,
    change_effective_ts,
    'INSERT' AS action
FROM staged_customer_changes;
```

```sql
MERGE INTO gold.dim_customer AS target
USING scd2_actions AS source
ON target.customer_id = source.merge_key
AND target.is_current = TRUE

WHEN MATCHED AND source.action = 'EXPIRE'
THEN UPDATE SET
    target.is_current = FALSE,
    target.end_date = source.change_effective_ts

WHEN NOT MATCHED AND source.action = 'INSERT'
THEN INSERT (
    customer_id,
    customer_name,
    city,
    is_current,
    start_date,
    end_date
)
VALUES (
    source.customer_id,
    source.customer_name,
    source.city,
    TRUE,
    source.change_effective_ts,
    CAST(NULL AS TIMESTAMP)
);
```

Adapt column types and effective-date conventions to the target schema. For a first-seen customer, the unmatched INSERT action creates the first current version. For an update, the EXPIRE action closes the current row and the INSERT action creates the next version. A production job should also detect unchanged rows, reject duplicate current versions, make replays idempotent, and define how out-of-order effective dates are corrected.

**Expected output for the example:** Pune's row becomes non-current with an end timestamp; Mumbai's row becomes current with a start timestamp. A Type 2 model retains both versions.

**Interview explanation:** “Type 2 preserves versions using effective dates and a current-row indicator. I validate one current row per business key and make the merge safe for retries and late-arriving changes.”

---

# 12. Step 8 – OLAP (Online Analytical Processing)

Now our data is available in the Gold layer.

We expose this data to analytical systems.

### What, Why, and How

| What | Why | How |
|---|---|---|
| OLAP is the analytical workload and serving path for querying historical, modeled data. | It supports scans, joins, aggregations, and trend analysis without placing that workload on transactional systems. | Serve Gold tables through an analytical engine such as Databricks SQL or Azure SQL, with access controls and workload-appropriate compute. |

**Real-world example:** An analyst groups successful transactions by customer and reporting month using a curated transaction fact.

### OLAP Responsibilities

- Complex analytical queries.
- Historical analysis.
- Aggregations.
- Business reporting.
- Trend analysis.

### OLTP vs OLAP

| OLTP | OLAP |
|---|---|
| Operational system | Analytical system |
| Frequent inserts and updates | Heavy read queries |
| Current transaction data | Historical and aggregated data |
| Application users | Business analysts |
| Transaction processing | Decision making |

### Example OLAP Query

Find the total successful transaction amount for each customer.

```sql
SELECT
    customer_id,
    SUM(amount) AS total_amount,
    COUNT(*) AS total_transactions
FROM gold.fact_transactions
WHERE status = 'SUCCESS'
GROUP BY customer_id
ORDER BY total_amount DESC;
```

**Expected output:** One row per customer with successful transaction activity, ordered by the aggregate amount. For reproducible reporting, include the reporting period, currency treatment, and a defined rule for refunds/reversals.

**Interview explanation:** Contrast OLAP's historical analytical queries with OLTP's transaction processing, then identify the serving engine and Gold model used in this design.

> **Serving choice:** Delta tables in Databricks SQL may be the analytical serving layer. A separate Azure SQL or warehouse target is an architectural option, not an automatic extra copy; choose based on concurrency, latency, governance, and cost.

---

# 13. Step 9 – Power BI Business Dashboard

The final Gold datasets are consumed by Power BI.

### What, Why, and How

| What | Why | How |
|---|---|---|
| Power BI is the reporting and exploration layer for business users. | A semantic model provides reusable measures and relationships over governed analytical data. | Connect to the approved Gold/OLAP endpoint, model dimensions and facts, define measures, and publish role-appropriate reports. |

**Real-world example:** A report page can show transaction amount by day and branch, with filters for status and customer segment.

### Example Dashboard KPIs

| KPI | Illustrative Value |
|---|---:|
| Total Customers | 75,000 |
| Active Customers | 65,000 |
| Total Transactions | 1,50,000 |
| Transaction Amount | ₹25 Cr |
| Loan Outstanding | ₹120 Cr |
| Failed Transactions | 2,500 |

> **Illustrative values only:** The figures above are retained as sample placeholders from the original draft. They are not verified metrics or claims about a deployed project; replace them with measured values from an identified dataset before publishing results.

### Example Power BI Measure

```DAX
Successful Transaction Amount =
CALCULATE(
    SUM(fact_transactions[amount]),
    fact_transactions[status] = "SUCCESS"
)
```

**Expected output:** A report with slicable, consistently defined measures backed by the selected model. The exact visual values depend on the source data, refresh time, filter context, and currency rules.

**Interview explanation:** Explain the model relationship and measure definition, then how refresh, permissions, and data freshness are communicated to report users.

### Business Benefits

- Daily transaction monitoring.
- Customer analysis.
- Branch-wise performance.
- Loan performance monitoring.
- Failed payment analysis.
- Revenue analysis.

**Final Objective: Convert operational data into meaningful business insights.**

---

# 14. Step 10 – Error Handling and Data Quality

A production data pipeline must handle failures and invalid records.

### What, Why, and How

| What | Why | How |
|---|---|---|
| Data quality and operational controls detect invalid data and incomplete or failed runs. | A technically successful task can still produce incorrect or incomplete business data. | Validate schema, required fields, keys, business rules, and source-to-target metrics; record each result against a batch ID. |

**Real-world example:** If ADF copies a batch but a Databricks validation fails, retain the landed batch, mark processing as failed, alert the owner, and retry the transformation without advancing the source watermark.

### Error Handling Scenarios

| Scenario | Solution |
|---|---|
| Source database unavailable | Retry mechanism |
| Invalid records | Quarantine |
| Duplicate records | Deduplication |
| Missing mandatory fields | Data validation |
| Schema changes | Schema validation |
| Databricks failure | Error logging and retry |
| Partial pipeline execution | Batch tracking and recovery |

### Pipeline Audit Table

The DDL below uses Databricks SQL types (`STRING`, `BIGINT`, and `TIMESTAMP`). Create the `control` schema first if it does not exist; other database engines may require different types.

```sql
CREATE SCHEMA IF NOT EXISTS control;

CREATE TABLE control.pipeline_audit (

    batch_id STRING,

    pipeline_name STRING,

    status STRING,

    source_count BIGINT,

    target_count BIGINT,

    rejected_count BIGINT,

    duplicate_count BIGINT,

    start_time TIMESTAMP,

    end_time TIMESTAMP,

    error_message STRING

);
```

### Data Reconciliation

Compare source and target counts.

```sql
SELECT
    COUNT(*) AS total_records,
    SUM(amount) AS total_amount
FROM silver.transactions;
```

Also perform key-level and aggregate-level reconciliation.

For a batch-level count comparison, persist source and target counts for the same extraction bounds and compare them after applying an agreed rule for rejected rows:

```sql
SELECT
    batch_id,
    source_count,
    target_count,
    rejected_count,
    duplicate_count,
    CASE
        WHEN source_count = target_count + rejected_count + duplicate_count THEN 'PASS'
        ELSE 'CHECK'
    END AS reconciliation_status
FROM control.pipeline_audit
WHERE batch_id = 'B001';
```

This equality is suitable only when every delivered row is accounted for exactly once as accepted, rejected, or a duplicate removed by policy. Define separate reconciliation rules for deletes, filtered business statuses, late events, and one-to-many transformations.

**Expected output:** An auditable run status, row counts, rejected counts, and failure context keyed to a batch. Counts alone do not prove correctness; add key-level and financial aggregate checks where appropriate.

**Interview explanation:** Describe detection, quarantine, audit, alerting, retry, and recovery separately. A retry should not silently advance a watermark or duplicate committed output.

---

# 15. Step 11 – Performance Optimization

Performance optimization is very important for Senior Data Engineer interviews.

### What, Why, and How

| What | Why | How |
|---|---|---|
| Performance tuning reduces unnecessary I/O, shuffle, compute, and small-file overhead. | Faster and more predictable pipelines improve freshness and can reduce resource use. | Measure the slow stage and data shape first, then choose a targeted Spark, Delta, or query optimization. |

**Real-world example:** If a large fact table repeatedly joins to a small branch dimension, a broadcast join may help when that dimension safely fits in executor memory.

| Technique | Benefit |
|---|---|
| Partitioning | Reduces data scanning |
| Predicate Pushdown | Reads required records |
| Broadcast Join | Optimizes joins with small tables |
| Repartition | Controls parallelism |
| Coalesce | Reduces output partitions |
| Delta OPTIMIZE | Improves file layout |
| Z-ORDER | Improves data skipping |
| AQE | Optimizes Spark execution |
| Caching | Avoids repeated computation |

### Delta Optimization

```sql
OPTIMIZE gold.fact_transactions
ZORDER BY (customer_id);
```

### Broadcast Join

```python
from pyspark.sql.functions import broadcast

result_df = large_df.join(
    broadcast(small_df),
    "customer_id",
    "inner"
)
```

Always choose optimization techniques based on actual data size, query patterns and Spark execution plans.

**Expected output:** A measured improvement in an identified workload, such as lower scan/shuffle volume or runtime, without changing query results. No universal setting or guaranteed speed-up applies.

**Interview explanation:** Start with the physical plan, Spark UI, data/file sizes, skew, and query pattern. Explain why the selected technique fits, and compare before/after metrics rather than claiming optimization by name alone.

> **Practical cautions:** Avoid over-partitioning and indiscriminate caching. `OPTIMIZE` and Z-ORDER are workload/platform-dependent; schedule and validate their cost. AQE availability and defaults depend on the Spark runtime.

---

# 16. Step 12 – ADF Complete Orchestration

We create one master pipeline to control the entire workflow.

### What, Why, and How

| What | Why | How |
|---|---|---|
| A master ADF pipeline coordinates ingestion, transformation, validation, and status updates. | Explicit dependencies make execution order, failure propagation, and operational ownership visible. | Parameterize child pipelines, use success/failure dependency paths, capture batch context, and update audit state at defined boundaries. |

**Real-world example:** If Silver validation fails, do not run Gold publication; write the failure and batch ID to audit, then alert the support channel.

### Master Pipeline

```mermaid
flowchart TD

    A[PL_MASTER_BANKING]

    A --> B[Load Control Table]
    B -->|success| C[Extract Source Data]
    C -->|success| D[Landing Data]
    D -->|success| E[Bronze Processing]
    E -->|success| F[Silver Processing]
    F -->|success| G[Gold Processing]
    G -->|success| H[Data Validation]
    H -->|success| I[Commit Watermark]
    I -->|success| J[Update Audit Table]
    J --> K[Pipeline Success]

    B -->|failure| L[Failure Handling]
    C -->|failure| L
    D -->|failure| L
    E -->|failure| L
    F -->|failure| L
    G -->|failure| L
    H -->|failure| L
    I -->|failure| L
    J -->|failure| L

    L --> M[Log Error]
    M --> N[Send Alert]
```

### ADF Activity Responsibilities

| Activity | Responsibility |
|---|---|
| Lookup | Read watermark |
| Copy Data | Extract and load data |
| ForEach | Process multiple tables |
| If Condition | Check execution status |
| Execute Pipeline | Trigger child pipeline |
| Databricks Notebook | Execute PySpark |
| Stored Procedure | Update control tables |
| Web Activity | Trigger external notification where required |

**Expected output:** A run graph with success/failure outcomes for each stage, child-run IDs, audit data, and alerts for actionable failures. Keep failure handling from turning a failed run into a success-shaped result.

**Interview explanation:** Walk through dependency conditions, retry behavior, idempotent reruns, watermark commit timing, and how an operator resumes from a failed stage.

---

# 17. Step 13 – CI/CD Implementation

We use Azure DevOps for continuous integration and deployment.

### What, Why, and How

| What | Why | How |
|---|---|---|
| CI/CD is the versioned process for validating and promoting code/configuration between environments. | It reduces manual drift and makes releases reviewable and repeatable. | Store source in Git, run tests and validation on a reviewed change, deploy environment-specific configuration, and verify after deployment. |

**Real-world example:** A pull request runs unit/data-quality checks before an approved ADF or Databricks change is promoted to a development environment.

### Deployment Flow

```mermaid
flowchart TD

    A[Developer]

    A --> B[Write PySpark / SQL Code]

    B --> C[Git Repository]

    C --> D[Pull Request]

    D --> E[Code Review]

    E --> F[Automated Testing]

    F --> G[DEV Deployment]

    G --> H[QA / UAT Deployment]

    H --> I[Production Deployment]

    I --> J[Monitoring]
```

### Environment Structure

```text
DEV
 |
 v
QA
 |
 v
UAT
 |
 v
PRODUCTION
```

### CI/CD Benefits

- Automated deployment.
- Version control.
- Code review.
- Environment management.
- Reduced manual errors.
- Consistent production releases.

Use Azure Key Vault for secure credentials and environment-specific configuration.

**Expected output:** A traceable release tied to a source revision, approval, validation result, and target environment. Do not store credentials in notebooks, pipeline JSON, or repository variables.

**Interview explanation:** Discuss branching/review, automated checks, parameterization, secrets, environment promotion, rollback/recovery, and post-deployment verification.

---

# 18. Complete Project Folder Structure

```text
banking-data-engineering/

    adf/

        pipelines/
        datasets/
        linked_services/

    databricks/

        bronze/

            customer.py
            transactions.py

        silver/

            customer_cleaning.py
            transaction_cleaning.py
            cdc_processing.py

        gold/

            fact_transactions.py
            fact_loans.py
            dim_customer.py
            business_summary.py

        common/

            config.py
            logging.py
            validation.py

    sql/

        create_tables.sql
        reconciliation.sql
        business_queries.sql

    tests/

        test_customer.py
        test_transactions.py

    docs/

        architecture.md

    README.md
```

---

# 19. Real-World Interview Explanation

### Question: Explain your end-to-end data engineering project.

**Reference answer to adapt:** Use this as a structure, and change the tense, ownership, tools, and outcomes to match your actual hands-on experience. Do not claim a production deployment, implementation, or measured result unless you can substantiate it.

"A reference architecture for an end-to-end banking data platform uses Microsoft Azure.

In this design, data originates from multiple OLTP systems, including customer, account, loan and transaction databases.

Azure Data Factory can extract data through full and incremental loading mechanisms and store the extracted data in Azure Data Lake Storage Gen2.

The architecture uses Medallion Architecture with Azure Databricks and Delta Lake.

The Bronze layer stores raw data. The Silver layer performs data cleansing, deduplication, validation, CDC and business-level standardization.

The Gold layer contains fact and dimension tables and business aggregations built using PySpark and SQL.

Curated datasets can be exposed through Databricks SQL and Power BI for business reporting and analytical requirements.

The design also includes pipeline monitoring, error handling, data reconciliation, performance optimization and CI/CD using Azure DevOps.

The overall objective is a scalable, reliable and business-ready data platform."

---

# 20. Important Senior Data Engineer Interview Questions

Prepare these questions after understanding the complete architecture.

### SQL

1. Difference between INNER JOIN and LEFT JOIN?
2. Find duplicate records.
3. Find the second-highest salary.
4. Explain ROW_NUMBER, RANK and DENSE_RANK.
5. Difference between CTE and subquery.
6. How do you optimize complex SQL queries?

### Azure Data Factory

1. What is Azure Data Factory?
2. What is the difference between Pipeline and Dataset?
3. Explain Lookup and ForEach activities.
4. How do you implement incremental loading?
5. What is a watermark?
6. How do you handle pipeline failures?
7. What are Integration Runtimes?

### PySpark

1. What is Spark architecture?
2. Difference between transformations and actions?
3. What is lazy evaluation?
4. Difference between repartition and coalesce?
5. What is broadcast join?
6. How do you remove duplicate records?
7. How do you handle skewed data?
8. What is the difference between narrow and wide transformations?

### Delta Lake

1. What is Delta Lake?
2. Explain ACID transactions.
3. What is Delta MERGE?
4. What is Time Travel?
5. What is OPTIMIZE?
6. What is Z-ORDER?
7. How do you implement CDC?

### Data Warehousing

1. Explain Medallion Architecture.
2. What is Star Schema?
3. Difference between Fact and Dimension tables?
4. Explain SCD Type 1 and Type 2.
5. Difference between OLTP and OLAP?
6. What are surrogate keys?

### Production Scenarios

1. How do you handle duplicate data?
2. What happens if a pipeline fails halfway?
3. How do you process late-arriving data?
4. How do you handle schema evolution?
5. How do you reconcile source and target records?
6. How do you optimize a pipeline processing millions of records?
7. How do you implement logging and monitoring?

---

# 21. Final End-to-End Data Flow – Quick Revision

```text
1. OLTP DATABASE
       |
       v
2. AZURE DATA FACTORY
       |
       v
3. ADLS GEN2 LANDING
       |
       v
4. BRONZE LAYER
   Raw Data Storage
       |
       v
5. SILVER LAYER
   Cleaning and Validation
   Deduplication
   CDC
       |
       v
6. GOLD LAYER
   Fact Tables
   Dimension Tables
   Business Aggregations
       |
       v
7. OLAP / ANALYTICAL SERVING
       |
       v
8. POWER BI
       |
       v
9. BUSINESS INSIGHTS
```

### Remember the Responsibilities

| Layer | Main Responsibility |
|---|---|
| OLTP | Generate operational data |
| ADF | Extract and orchestrate |
| Landing | Store extracted files |
| Bronze | Preserve raw data |
| Silver | Clean and validate |
| Gold | Prepare business-ready data |
| OLAP | Support analytical queries |
| Power BI | Visualize business insights |

---

# 22. Recommended 14-Day Implementation Roadmap

| Day | Implementation |
|---|---|
| Day 1 | Business requirements and source tables |
| Day 2 | Sample datasets and source database |
| Day 3 | ADF full-load ingestion |
| Day 4 | Incremental loading and watermark |
| Day 5 | Bronze layer implementation |
| Day 6 | Silver data cleansing |
| Day 7 | CDC implementation |
| Day 8 | SCD Type 1 and Type 2 |
| Day 9 | Gold fact tables |
| Day 10 | Gold dimension tables and aggregations |
| Day 11 | Power BI reporting |
| Day 12 | Error handling and monitoring |
| Day 13 | Performance optimization |
| Day 14 | CI/CD and interview preparation |

---

# 23. Summary

The pipeline has a clear responsibility at each boundary:

1. **OLTP** remains the operational source of truth.
2. **ADF** extracts bounded data and orchestrates work.
3. **ADLS landing** preserves delivered batches for traceability and replay.
4. **Bronze** retains raw data and lineage.
5. **Silver** standardizes data, applies quality rules, and handles CDC.
6. **Gold** publishes business-defined facts, dimensions, and aggregates.
7. **OLAP** serves analytical queries.
8. **Power BI** presents governed measures to business users.

Reliable delivery depends on idempotent processing, watermarks committed after success, explicit data-quality outcomes, auditable batches, and workload-driven optimization.

---

# 24. Final Revision Checklist

Use this checklist to review your understanding or prepare a project walkthrough:

- [ ] Can I explain the business questions and the source-of-truth OLTP systems?
- [ ] Can I describe full load, bounded incremental load, CDC, watermark commit, and replay behavior?
- [ ] Can I distinguish ADLS landing from the Bronze raw Delta layer?
- [ ] Can I explain Silver validation, deterministic deduplication, quarantine, and accepted/rejected counts?
- [ ] Can I state the grain of each Gold fact and explain its dimension relationships?
- [ ] Can I compare SCD Type 1 and Type 2, including effective dates and current-row rules?
- [ ] Can I identify the OLAP serving endpoint and explain how Power BI consumes the semantic model?
- [ ] Can I describe batch auditing, source-to-target reconciliation, alerting, and failure recovery?
- [ ] Can I justify performance changes with query plans, execution metrics, and data characteristics?
- [ ] Can I explain CI/CD promotion, environment configuration, secret handling, and release verification?
- [ ] Have I replaced illustrative sample values with verified data before presenting any measured result?

---

# 25. Conclusion

A Data Engineer's responsibility is not just to write PySpark code or execute SQL queries.

A Data Engineer must understand the complete journey of data:

**Where does data originate?**

**How is it extracted?**

**Where is it stored?**

**How is it transformed?**

**How is data quality maintained?**

**How does it reach business users?**

**How do we monitor and optimize the complete pipeline?**

When you understand the complete journey from OLTP to OLAP, you understand the foundation of real-world Data Engineering.

**FROM DATA TO DECISIONS – THAT IS THE REAL PURPOSE OF DATA ENGINEERING!**

---

**Created for:** @decode.dataengineer

**Author:** Ashish Zope

**Topics:** Data Engineering | Azure | ADF | Databricks | PySpark | SQL | Delta Lake | Data Warehousing | ETL | ELTze data.

### What, Why, and How

| What | Why | How |
|---|---|---|
| Silver contains standardized, validated records with explicit handling for duplicates and invalid data. | Gold logic and reports should consume consistent, explainable data rather than repeatedly reimplement quality rules. | Apply schema/cast checks, business rules, deduplication, and CDC; write accepted and rejected rows to controlled destinations. |

**Real-world example:** Repeated delivery of a transaction can be deduplicated by business key and source change sequence; a missing amount can be quarantined with a reason instead of silently dropped.

### Transformations

1. Remove duplicate records.
2. Handle null values.
3. Validate data types.
4. Standardize date formats.
5. Validate transaction amounts.
6. Apply CDC operations.
7. Identify invalid records.
8. Maintain audit columns.

### Example Input

| transaction_id | customer_id | amount |
|---|---|---:|
| TX001 | 101 | 5000 |
| TX002 | 102 | 3000 |
| TX002 | 102 | 3000 |
| TX003 | 101 | NULL |
| TX004 | 103 | -700 |

### Problems

- TX002 is duplicated.
- TX003 contains a null amount.
- TX004 contains an invalid negative amount under our business rule.

### PySpark Implementation

This example applies the stated training rule that a null or negative amount is invalid. Real banking domains may use negative amounts for reversals or refunds; define the rule with the business owner before applying it.

```python
from pyspark.sql.functions import (
    col,
    row_number,
    when
)

from pyspark.sql.window import Window

df = spark.table("bronze.transactions")

window_spec = (
    Window
    .partitionBy("transaction_id")
    .orderBy(
        col("ingestion_timestamp").desc(),
        col("batch_id").desc()
    )
)

dedup_df = (
    df
    .withColumn(
        "rn",
        row_number().over(window_spec)
    )
    .filter(col("rn") == 1)
    .drop("rn")
)

classified_df = dedup_df.withColumn(
    "rejection_reason",
    when(col("amount").isNull(), "AMOUNT_IS_NULL")
    .when(col("amount") < 0, "AMOUNT_IS_NEGATIVE")
)

valid_df = classified_df.filter(
    col("rejection_reason").isNull()
).drop("rejection_reason")

invalid_df = classified_df.filter(
    col("rejection_reason").isNotNull()
)

valid_df.write \
    .format("delta") \
    .mode("overwrite") \
    .saveAsTable("silver.transactions")

invalid_df.write \
    .format("delta") \
    .mode("append") \
    .saveAsTable("quarantine.transactions")
```

`row_number()` keeps one row per transaction ID. If two deliveries have the same ingestion timestamp and batch ID, the ordering still needs a stable source sequence/version (or another deterministic tie-breaker); otherwise which duplicate wins is not guaranteed. The overwrite shown is appropriate only for a complete-table teaching run. Incremental production loads generally use a batch-aware `MERGE` or another idempotent write pattern and retain quarantine metadata. The quarantine append is also illustrative; production replays should key rejected rows by source event and batch so a retry does not create duplicate rejection records.

### Silver Output

| Destination | transaction_id | customer_id | amount | rejection_reason |
|---|---|---:|---:|---|
| `silver.transactions` | TX001 | 101 | 5000 | — |
| `silver.transactions` | TX002 | 102 | 3000 | — |
| `quarantine.transactions` | TX003 | 101 | NULL | AMOUNT_IS_NULL |
| `quarantine.transactions` | TX004 | 103 | -700 | AMOUNT_IS_NEGATIVE |

The duplicate TX002 is represented once in Silver. The sample input does not include ingestion metadata, so its winner depends on the ordering fields available in the actual Bronze data.

**Expected output:** Two accepted unique transactions and two quarantined invalid rows for the example input. Counts should be recorded and reconciled per batch.

**Interview explanation:** Explain the quality rule, deterministic deduplication keys, quarantine reason, and why the shown table overwrite is only for a full-refresh example.

### CDC – Change Data Capture

CDC identifies changes occurring in the source system.

**What / why / how:** Change Data Capture represents inserts, updates, and deletes so downstream tables can stay synchronized without re-reading the entire source. A source connector, transaction log, or explicit change feed emits changes; the pipeline orders and applies them to the current-state table. The code below is a Delta SQL pattern and assumes the source is already deduplicated to one applicable change per key for the processing batch.

Three major operations:

| Operation | Meaning |
|---|---|
| INSERT | New record |
| UPDATE | Existing record modified |
| DELETE | Existing record deleted |

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eaf3ff","primaryTextColor":"#17324d","primaryBorderColor":"#2878b5","lineColor":"#168c8c","secondaryColor":"#e8f6f4","tertiaryColor":"#f5f8fc","fontFamily":"Arial"}}}%%
flowchart LR
    A[Source change event] --> B{Operation}
    B -->|INSERT| C[Create current row]
    B -->|UPDATE| D[Apply latest values]
    B -->|DELETE| E[Delete or mark deleted]
    C --> F[Silver current state]
    D --> F
    E --> F
    G[Event order + dedup + replay controls] -. govern .-> F
```

Example:

A customer changes their city from Pune to Mumbai.

We receive the updated customer record from the source system.

Using Delta MERGE:

```sql
MERGE INTO silver.customer AS target

USING staging.customer AS source

ON target.customer_id = source.customer_id

WHEN MATCHED
AND source.operation = 'DELETE'
THEN DELETE

WHEN MATCHED
THEN UPDATE SET *

WHEN NOT MATCHED
AND source.operation <> 'DELETE'
THEN INSERT *;
```

This maintains the current state of the Silver table.

**Important:** Production CDC processing must handle event ordering, duplicate events, replay and late-arriving changes.

**Real-world example:** A DELETE event for a customer must remove or mark the current Silver record according to retention and downstream history requirements; it cannot be inferred from a missing row in an ordinary timestamp extract.

**Expected output:** The Silver current-state row reflects the latest valid source event. Preserve event sequence/operation metadata in the ingestion or audit history when replay and investigation are required.

**Interview explanation:** “CDC is an event-application problem as well as an extraction problem: I need ordering, idempotency, delete semantics, and a replay strategy, not just a MERGE statement.”

---

# 10. Step 6 – Gold Layer (Business-Ready Data)

Gold is the final curated layer.

Here we create business-ready datasets.

### What, Why, and How

| What | Why | How |
|---|---|---|
| Gold is the consumption-oriented layer of curated business facts, dimensions, and aggregates. | Shared definitions reduce inconsistent reporting and make common analytical queries easier to use. | Set the grain first, resolve dimension keys, apply approved business rules, and publish tested Delta tables or warehouse objects. |

**Real-world example:** A transaction fact can have one row per posted transaction, while a separate customer summary can have one row per customer and reporting period. Those are different grains and should not be confused.

### Responsibilities

- Create fact tables.
- Create dimension tables.
- Apply business logic.
- Calculate KPIs.
- Create aggregations.
- Prepare reporting datasets.

## Star Schema Architecture

```mermaid
flowchart TD

    A[DIM CUSTOMER]

    B[DIM ACCOUNT]

    C[DIM BRANCH]

    D[DIM DATE]

    E[FACT TRANSACTIONS]

    A --> E
    B --> E
    C --> E
    D --> E
```

### Dimension Tables

| Table | Description |
|---|---|
| dim_customer | Customer details |
| dim_account | Account details |
| dim_branch | Branch information |
| dim_date | Calendar information |

### Fact Tables

| Table | Description |
|---|---|
| fact_transactions | Transaction metrics |
| fact_loans | Loan metrics |
| fact_payments | Payment metrics |

> **Modeling rule:** State the grain of every fact in plain language (for example, “one row per source transaction”). Use surrogate dimension keys where the warehouse model requires them, retain business keys for traceability, and define how late-arriving facts and unknown dimension members are handled.

### Gold PySpark Implementation

This code creates a customer-level aggregate, not the transaction-grain `fact_transactions` table listed above. It is intentionally named `gold.customer_transaction_summary`; use the relevant transaction key, date key, and dimension keys when building the actual fact table.

```python
from pyspark.sql.functions import (
    sum,
    count,
    col
)

df = spark.table("silver.transactions")

gold_df = (
    df
    .filter(
        col("status") == "SUCCESS"
    )
    .groupBy("customer_id")
    .agg(
        sum("amount").alias(
            "total_transaction_amount"
        ),
        count("transaction_id").alias(
            "total_transactions"
        )
    )
)

gold_df.write \
    .format("delta") \
    .mode("overwrite") \
    .saveAsTable(
        "gold.customer_transaction_summary"
    )
```

### Gold Output

| customer_id | total_transaction_amount | total_transactions |
|---|---:|---:|
| 101 | 5000 | 1 |
| 102 | 3000 | 1 |
| 103 | 7000 | 1 |

Now the business team can directly consume these datasets.

**Expected output:** One row for each customer with at least one successful transaction in the input. The displayed values illustrate the earlier sample transactions; real amounts depend on the input batch and business definitions.

**Interview explanation:** Describe the output grain, success-status rule, aggregate measures, and how the table is refreshed or incrementally maintained. Mention that a customer summary and a transaction fact serve different query needs.

---

# 11. Step 7 – SCD (Slowly Changing Dimensions)

SCD is used to maintain historical changes in dimension tables.

### What, Why, and How

| What | Why | How |
|---|---|---|
| Slowly Changing Dimension (SCD) techniques define how dimension attribute changes are retained. | Analysts may need either the latest state only or the state that was true at an earlier time. | Select Type 1 or Type 2 according to the attribute and reporting requirement; process only valid, deduplicated changes. |

**Real-world example:** A customer moves from Pune to Mumbai. A “current customer count by city” can use the latest row, while an as-of report needs the historical row valid on the transaction date.

Example:

A customer changes their city.

Old value: Pune

New value: Mumbai

## SCD Type 1

Overwrite the existing record.

| customer_id | customer_name | city |
|---|---|---|
| 101 | Rahul | Mumbai |

Previous information is lost.

## SCD Type 2

Maintain historical records.

| customer_id | city | is_current | start_date | end_date |
|---|---|---|---|---|
| 101 | Pune | False | 2025-01-01 | 2026-12-28 |
| 101 | Mumbai | True | 2026-12-29 | NULL |

### Why SCD Type 2?

It allows the business to understand historical customer information.

For example:

"What was the customer's registered city when a transaction occurred last year?"

We implement SCD Type 2 using Delta MERGE and a controlled insert/update process.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#eaf3ff","primaryTextColor":"#17324d","primaryBorderColor":"#2878b5","lineColor":"#168c8c","secondaryColor":"#e8f6f4","tertiaryColor":"#f5f8fc","fontFamily":"Arial"}}}%%
flowchart LR
    A[Changed customer] --> B[Expire current version]
    B --> C[Insert new current version]
    C --> D[Keep both versions]
    D --> E[As-of historical analysis]
```

### SCD Type 2 Delta SQL Pattern

The following pattern assumes `staged_customer_changes` contains only genuinely changed customers, has one deterministically selected row per customer for this batch, and includes `change_effective_ts`. First create one action to expire the old current row and a second action that cannot match, to insert the new version:

```sql
CREATE OR REPLACE TEMP VIEW scd2_actions AS
SELECT
    customer_id AS merge_key,
    customer_id,
    customer_name,
    city,
    change_effective_ts,
    'EXPIRE' AS action
FROM staged_customer_changes

UNION ALL

SELECT
    CAST(NULL AS INT) AS merge_key,
    customer_id,
    customer_name,
    city,
    change_effective_ts,
    'INSERT' AS action
FROM staged_customer_changes;
```

```sql
MERGE INTO gold.dim_customer AS target
USING scd2_actions AS source
ON target.customer_id = source.merge_key
AND target.is_current = TRUE

WHEN MATCHED AND source.action = 'EXPIRE'
THEN UPDATE SET
    target.is_current = FALSE,
    target.end_date = source.change_effective_ts

WHEN NOT MATCHED AND source.action = 'INSERT'
THEN INSERT (
    customer_id,
    customer_name,
    city,
    is_current,
    start_date,
    end_date
)
VALUES (
    source.customer_id,
    source.customer_name,
    source.city,
    TRUE,
    source.change_effective_ts,
    CAST(NULL AS TIMESTAMP)
);
```

Adapt column types and effective-date conventions to the target schema. For a first-seen customer, the unmatched INSERT action creates the first current version. For an update, the EXPIRE action closes the current row and the INSERT action creates the next version. A production job should also detect unchanged rows, reject duplicate current versions, make replays idempotent, and define how out-of-order effective dates are corrected.

**Expected output for the example:** Pune's row becomes non-current with an end timestamp; Mumbai's row becomes current with a start timestamp. A Type 2 model retains both versions.

**Interview explanation:** “Type 2 preserves versions using effective dates and a current-row indicator. I validate one current row per business key and make the merge safe for retries and late-arriving changes.”

---

# 12. Step 8 – OLAP (Online Analytical Processing)

Now our data is available in the Gold layer.

We expose this data to analytical systems.

### What, Why, and How

| What | Why | How |
|---|---|---|
| OLAP is the analytical workload and serving path for querying historical, modeled data. | It supports scans, joins, aggregations, and trend analysis without placing that workload on transactional systems. | Serve Gold tables through an analytical engine such as Databricks SQL or Azure SQL, with access controls and workload-appropriate compute. |

**Real-world example:** An analyst groups successful transactions by customer and reporting month using a curated transaction fact.

### OLAP Responsibilities

- Complex analytical queries.
- Historical analysis.
- Aggregations.
- Business reporting.
- Trend analysis.

### OLTP vs OLAP

| OLTP | OLAP |
|---|---|
| Operational system | Analytical system |
| Frequent inserts and updates | Heavy read queries |
| Current transaction data | Historical and aggregated data |
| Application users | Business analysts |
| Transaction processing | Decision making |

### Example OLAP Query

Find the total successful transaction amount for each customer.

```sql
SELECT
    customer_id,
    SUM(amount) AS total_amount,
    COUNT(*) AS total_transactions
FROM gold.fact_transactions
WHERE status = 'SUCCESS'
GROUP BY customer_id
ORDER BY total_amount DESC;
```

**Expected output:** One row per customer with successful transaction activity, ordered by the aggregate amount. For reproducible reporting, include the reporting period, currency treatment, and a defined rule for refunds/reversals.

**Interview explanation:** Contrast OLAP's historical analytical queries with OLTP's transaction processing, then identify the serving engine and Gold model used in this design.

> **Serving choice:** Delta tables in Databricks SQL may be the analytical serving layer. A separate Azure SQL or warehouse target is an architectural option, not an automatic extra copy; choose based on concurrency, latency, governance, and cost.

---

# 13. Step 9 – Power BI Business Dashboard

The final Gold datasets are consumed by Power BI.

### What, Why, and How

| What | Why | How |
|---|---|---|
| Power BI is the reporting and exploration layer for business users. | A semantic model provides reusable measures and relationships over governed analytical data. | Connect to the approved Gold/OLAP endpoint, model dimensions and facts, define measures, and publish role-appropriate reports. |

**Real-world example:** A report page can show transaction amount by day and branch, with filters for status and customer segment.

### Example Dashboard KPIs

| KPI | Illustrative Value |
|---|---:|
| Total Customers | 75,000 |
| Active Customers | 65,000 |
| Total Transactions | 1,50,000 |
| Transaction Amount | ₹25 Cr |
| Loan Outstanding | ₹120 Cr |
| Failed Transactions | 2,500 |

> **Illustrative values only:** The figures above are retained as sample placeholders from the original draft. They are not verified metrics or claims about a deployed project; replace them with measured values from an identified dataset before publishing results.

### Example Power BI Measure

```DAX
Successful Transaction Amount =
CALCULATE(
    SUM(fact_transactions[amount]),
    fact_transactions[status] = "SUCCESS"
)
```

**Expected output:** A report with slicable, consistently defined measures backed by the selected model. The exact visual values depend on the source data, refresh time, filter context, and currency rules.

**Interview explanation:** Explain the model relationship and measure definition, then how refresh, permissions, and data freshness are communicated to report users.

### Business Benefits

- Daily transaction monitoring.
- Customer analysis.
- Branch-wise performance.
- Loan performance monitoring.
- Failed payment analysis.
- Revenue analysis.

**Final Objective: Convert operational data into meaningful business insights.**

---

# 14. Step 10 – Error Handling and Data Quality

A production data pipeline must handle failures and invalid records.

### What, Why, and How

| What | Why | How |
|---|---|---|
| Data quality and operational controls detect invalid data and incomplete or failed runs. | A technically successful task can still produce incorrect or incomplete business data. | Validate schema, required fields, keys, business rules, and source-to-target metrics; record each result against a batch ID. |

**Real-world example:** If ADF copies a batch but a Databricks validation fails, retain the landed batch, mark processing as failed, alert the owner, and retry the transformation without advancing the source watermark.

### Error Handling Scenarios

| Scenario | Solution |
|---|---|
| Source database unavailable | Retry mechanism |
| Invalid records | Quarantine |
| Duplicate records | Deduplication |
| Missing mandatory fields | Data validation |
| Schema changes | Schema validation |
| Databricks failure | Error logging and retry |
| Partial pipeline execution | Batch tracking and recovery |

### Pipeline Audit Table

The DDL below uses Databricks SQL types (`STRING`, `BIGINT`, and `TIMESTAMP`). Create the `control` schema first if it does not exist; other database engines may require different types.

```sql
CREATE SCHEMA IF NOT EXISTS control;

CREATE TABLE control.pipeline_audit (

    batch_id STRING,

    pipeline_name STRING,

    status STRING,

    source_count BIGINT,

    target_count BIGINT,

    rejected_count BIGINT,

    duplicate_count BIGINT,

    start_time TIMESTAMP,

    end_time TIMESTAMP,

    error_message STRING

);
```

### Data Reconciliation

Compare source and target counts.

```sql
SELECT
    COUNT(*) AS total_records,
    SUM(amount) AS total_amount
FROM silver.transactions;
```

Also perform key-level and aggregate-level reconciliation.

For a batch-level count comparison, persist source and target counts for the same extraction bounds and compare them after applying an agreed rule for rejected rows:

```sql
SELECT
    batch_id,
    source_count,
    target_count,
    rejected_count,
    duplicate_count,
    CASE
        WHEN source_count = target_count + rejected_count + duplicate_count THEN 'PASS'
        ELSE 'CHECK'
    END AS reconciliation_status
FROM control.pipeline_audit
WHERE batch_id = 'B001';
```

This equality is suitable only when every delivered row is accounted for exactly once as accepted, rejected, or a duplicate removed by policy. Define separate reconciliation rules for deletes, filtered business statuses, late events, and one-to-many transformations.

**Expected output:** An auditable run status, row counts, rejected counts, and failure context keyed to a batch. Counts alone do not prove correctness; add key-level and financial aggregate checks where appropriate.

**Interview explanation:** Describe detection, quarantine, audit, alerting, retry, and recovery separately. A retry should not silently advance a watermark or duplicate committed output.

---

# 15. Step 11 – Performance Optimization

Performance optimization is very important for Senior Data Engineer interviews.

### What, Why, and How

| What | Why | How |
|---|---|---|
| Performance tuning reduces unnecessary I/O, shuffle, compute, and small-file overhead. | Faster and more predictable pipelines improve freshness and can reduce resource use. | Measure the slow stage and data shape first, then choose a targeted Spark, Delta, or query optimization. |

**Real-world example:** If a large fact table repeatedly joins to a small branch dimension, a broadcast join may help when that dimension safely fits in executor memory.

| Technique | Benefit |
|---|---|
| Partitioning | Reduces data scanning |
| Predicate Pushdown | Reads required records |
| Broadcast Join | Optimizes joins with small tables |
| Repartition | Controls parallelism |
| Coalesce | Reduces output partitions |
| Delta OPTIMIZE | Improves file layout |
| Z-ORDER | Improves data skipping |
| AQE | Optimizes Spark execution |
| Caching | Avoids repeated computation |

### Delta Optimization

```sql
OPTIMIZE gold.fact_transactions
ZORDER BY (customer_id);
```

### Broadcast Join

```python
from pyspark.sql.functions import broadcast

result_df = large_df.join(
    broadcast(small_df),
    "customer_id",
    "inner"
)
```

Always choose optimization techniques based on actual data size, query patterns and Spark execution plans.

**Expected output:** A measured improvement in an identified workload, such as lower scan/shuffle volume or runtime, without changing query results. No universal setting or guaranteed speed-up applies.

**Interview explanation:** Start with the physical plan, Spark UI, data/file sizes, skew, and query pattern. Explain why the selected technique fits, and compare before/after metrics rather than claiming optimization by name alone.

> **Practical cautions:** Avoid over-partitioning and indiscriminate caching. `OPTIMIZE` and Z-ORDER are workload/platform-dependent; schedule and validate their cost. AQE availability and defaults depend on the Spark runtime.

---

# 16. Step 12 – ADF Complete Orchestration

We create one master pipeline to control the entire workflow.

### What, Why, and How

| What | Why | How |
|---|---|---|
| A master ADF pipeline coordinates ingestion, transformation, validation, and status updates. | Explicit dependencies make execution order, failure propagation, and operational ownership visible. | Parameterize child pipelines, use success/failure dependency paths, capture batch context, and update audit state at defined boundaries. |

**Real-world example:** If Silver validation fails, do not run Gold publication; write the failure and batch ID to audit, then alert the support channel.

### Master Pipeline

```mermaid
flowchart TD

    A[PL_MASTER_BANKING]

    A --> B[Load Control Table]
    B -->|success| C[Extract Source Data]
    C -->|success| D[Landing Data]
    D -->|success| E[Bronze Processing]
    E -->|success| F[Silver Processing]
    F -->|success| G[Gold Processing]
    G -->|success| H[Data Validation]
    H -->|success| I[Commit Watermark]
    I -->|success| J[Update Audit Table]
    J --> K[Pipeline Success]

    B -->|failure| L[Failure Handling]
    C -->|failure| L
    D -->|failure| L
    E -->|failure| L
    F -->|failure| L
    G -->|failure| L
    H -->|failure| L
    I -->|failure| L
    J -->|failure| L

    L --> M[Log Error]
    M --> N[Send Alert]
```

### ADF Activity Responsibilities

| Activity | Responsibility |
|---|---|
| Lookup | Read watermark |
| Copy Data | Extract and load data |
| ForEach | Process multiple tables |
| If Condition | Check execution status |
| Execute Pipeline | Trigger child pipeline |
| Databricks Notebook | Execute PySpark |
| Stored Procedure | Update control tables |
| Web Activity | Trigger external notification where required |

**Expected output:** A run graph with success/failure outcomes for each stage, child-run IDs, audit data, and alerts for actionable failures. Keep failure handling from turning a failed run into a success-shaped result.

**Interview explanation:** Walk through dependency conditions, retry behavior, idempotent reruns, watermark commit timing, and how an operator resumes from a failed stage.

---

# 17. Step 13 – CI/CD Implementation

We use Azure DevOps for continuous integration and deployment.

### What, Why, and How

| What | Why | How |
|---|---|---|
| CI/CD is the versioned process for validating and promoting code/configuration between environments. | It reduces manual drift and makes releases reviewable and repeatable. | Store source in Git, run tests and validation on a reviewed change, deploy environment-specific configuration, and verify after deployment. |

**Real-world example:** A pull request runs unit/data-quality checks before an approved ADF or Databricks change is promoted to a development environment.

### Deployment Flow

```mermaid
flowchart TD

    A[Developer]

    A --> B[Write PySpark / SQL Code]

    B --> C[Git Repository]

    C --> D[Pull Request]

    D --> E[Code Review]

    E --> F[Automated Testing]

    F --> G[DEV Deployment]

    G --> H[QA / UAT Deployment]

    H --> I[Production Deployment]

    I --> J[Monitoring]
```

### Environment Structure

```text
DEV
 |
 v
QA
 |
 v
UAT
 |
 v
PRODUCTION
```

### CI/CD Benefits

- Automated deployment.
- Version control.
- Code review.
- Environment management.
- Reduced manual errors.
- Consistent production releases.

Use Azure Key Vault for secure credentials and environment-specific configuration.

**Expected output:** A traceable release tied to a source revision, approval, validation result, and target environment. Do not store credentials in notebooks, pipeline JSON, or repository variables.

**Interview explanation:** Discuss branching/review, automated checks, parameterization, secrets, environment promotion, rollback/recovery, and post-deployment verification.

---

# 18. Complete Project Folder Structure

```text
banking-data-engineering/

    adf/

        pipelines/
        datasets/
        linked_services/

    databricks/

        bronze/

            customer.py
            transactions.py

        silver/

            customer_cleaning.py
            transaction_cleaning.py
            cdc_processing.py

        gold/

            fact_transactions.py
            fact_loans.py
            dim_customer.py
            business_summary.py

        common/

            config.py
            logging.py
            validation.py

    sql/

        create_tables.sql
        reconciliation.sql
        business_queries.sql

    tests/

        test_customer.py
        test_transactions.py

    docs/

        architecture.md

    README.md
```

---

# 19. Real-World Interview Explanation

### Question: Explain your end-to-end data engineering project.

**Reference answer to adapt:** Use this as a structure, and change the tense, ownership, tools, and outcomes to match your actual hands-on experience. Do not claim a production deployment, implementation, or measured result unless you can substantiate it.

"A reference architecture for an end-to-end banking data platform uses Microsoft Azure.

In this design, data originates from multiple OLTP systems, including customer, account, loan and transaction databases.

Azure Data Factory can extract data through full and incremental loading mechanisms and store the extracted data in Azure Data Lake Storage Gen2.

The architecture uses Medallion Architecture with Azure Databricks and Delta Lake.

The Bronze layer stores raw data. The Silver layer performs data cleansing, deduplication, validation, CDC and business-level standardization.

The Gold layer contains fact and dimension tables and business aggregations built using PySpark and SQL.

Curated datasets can be exposed through Databricks SQL and Power BI for business reporting and analytical requirements.

The design also includes pipeline monitoring, error handling, data reconciliation, performance optimization and CI/CD using Azure DevOps.

The overall objective is a scalable, reliable and business-ready data platform."

---

# 20. Important Senior Data Engineer Interview Questions

Prepare these questions after understanding the complete architecture.

### SQL

1. Difference between INNER JOIN and LEFT JOIN?
2. Find duplicate records.
3. Find the second-highest salary.
4. Explain ROW_NUMBER, RANK and DENSE_RANK.
5. Difference between CTE and subquery.
6. How do you optimize complex SQL queries?

### Azure Data Factory

1. What is Azure Data Factory?
2. What is the difference between Pipeline and Dataset?
3. Explain Lookup and ForEach activities.
4. How do you implement incremental loading?
5. What is a watermark?
6. How do you handle pipeline failures?
7. What are Integration Runtimes?

### PySpark

1. What is Spark architecture?
2. Difference between transformations and actions?
3. What is lazy evaluation?
4. Difference between repartition and coalesce?
5. What is broadcast join?
6. How do you remove duplicate records?
7. How do you handle skewed data?
8. What is the difference between narrow and wide transformations?

### Delta Lake

1. What is Delta Lake?
2. Explain ACID transactions.
3. What is Delta MERGE?
4. What is Time Travel?
5. What is OPTIMIZE?
6. What is Z-ORDER?
7. How do you implement CDC?

### Data Warehousing

1. Explain Medallion Architecture.
2. What is Star Schema?
3. Difference between Fact and Dimension tables?
4. Explain SCD Type 1 and Type 2.
5. Difference between OLTP and OLAP?
6. What are surrogate keys?

### Production Scenarios

1. How do you handle duplicate data?
2. What happens if a pipeline fails halfway?
3. How do you process late-arriving data?
4. How do you handle schema evolution?
5. How do you reconcile source and target records?
6. How do you optimize a pipeline processing millions of records?
7. How do you implement logging and monitoring?

---

# 21. Final End-to-End Data Flow – Quick Revision

```text
1. OLTP DATABASE
       |
       v
2. AZURE DATA FACTORY
       |
       v
3. ADLS GEN2 LANDING
       |
       v
4. BRONZE LAYER
   Raw Data Storage
       |
       v
5. SILVER LAYER
   Cleaning and Validation
   Deduplication
   CDC
       |
       v
6. GOLD LAYER
   Fact Tables
   Dimension Tables
   Business Aggregations
       |
       v
7. OLAP / ANALYTICAL SERVING
       |
       v
8. POWER BI
       |
       v
9. BUSINESS INSIGHTS
```

### Remember the Responsibilities

| Layer | Main Responsibility |
|---|---|
| OLTP | Generate operational data |
| ADF | Extract and orchestrate |
| Landing | Store extracted files |
| Bronze | Preserve raw data |
| Silver | Clean and validate |
| Gold | Prepare business-ready data |
| OLAP | Support analytical queries |
| Power BI | Visualize business insights |

---

# 22. Recommended 14-Day Implementation Roadmap

| Day | Implementation |
|---|---|
| Day 1 | Business requirements and source tables |
| Day 2 | Sample datasets and source database |
| Day 3 | ADF full-load ingestion |
| Day 4 | Incremental loading and watermark |
| Day 5 | Bronze layer implementation |
| Day 6 | Silver data cleansing |
| Day 7 | CDC implementation |
| Day 8 | SCD Type 1 and Type 2 |
| Day 9 | Gold fact tables |
| Day 10 | Gold dimension tables and aggregations |
| Day 11 | Power BI reporting |
| Day 12 | Error handling and monitoring |
| Day 13 | Performance optimization |
| Day 14 | CI/CD and interview preparation |

---

# 23. Summary

The pipeline has a clear responsibility at each boundary:

1. **OLTP** remains the operational source of truth.
2. **ADF** extracts bounded data and orchestrates work.
3. **ADLS landing** preserves delivered batches for traceability and replay.
4. **Bronze** retains raw data and lineage.
5. **Silver** standardizes data, applies quality rules, and handles CDC.
6. **Gold** publishes business-defined facts, dimensions, and aggregates.
7. **OLAP** serves analytical queries.
8. **Power BI** presents governed measures to business users.

Reliable delivery depends on idempotent processing, watermarks committed after success, explicit data-quality outcomes, auditable batches, and workload-driven optimization.

---

# 24. Final Revision Checklist

Use this checklist to review your understanding or prepare a project walkthrough:

- [ ] Can I explain the business questions and the source-of-truth OLTP systems?
- [ ] Can I describe full load, bounded incremental load, CDC, watermark commit, and replay behavior?
- [ ] Can I distinguish ADLS landing from the Bronze raw Delta layer?
- [ ] Can I explain Silver validation, deterministic deduplication, quarantine, and accepted/rejected counts?
- [ ] Can I state the grain of each Gold fact and explain its dimension relationships?
- [ ] Can I compare SCD Type 1 and Type 2, including effective dates and current-row rules?
- [ ] Can I identify the OLAP serving endpoint and explain how Power BI consumes the semantic model?
- [ ] Can I describe batch auditing, source-to-target reconciliation, alerting, and failure recovery?
- [ ] Can I justify performance changes with query plans, execution metrics, and data characteristics?
- [ ] Can I explain CI/CD promotion, environment configuration, secret handling, and release verification?
- [ ] Have I replaced illustrative sample values with verified data before presenting any measured result?

---

# 25. Conclusion

A Data Engineer's responsibility is not just to write PySpark code or execute SQL queries.

A Data Engineer must understand the complete journey of data:

**Where does data originate?**

**How is it extracted?**

**Where is it stored?**

**How is it transformed?**

**How is data quality maintained?**

**How does it reach business users?**

**How do we monitor and optimize the complete pipeline?**

When you understand the complete journey from OLTP to OLAP, you understand the foundation of real-world Data Engineering.

**FROM DATA TO DECISIONS – THAT IS THE REAL PURPOSE OF DATA ENGINEERING!**

---

**Created for:** @decode.dataengineer

**Author:** Ashish Zope

**Topics:** Data Engineering | Azure | ADF | Databricks | PySpark | SQL | Delta Lake | Data Warehousing | ETL | ELT