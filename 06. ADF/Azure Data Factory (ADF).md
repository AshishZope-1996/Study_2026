
<div align="center">

# Azure Data Factory (ADF)
#### Beginner to Advanced Guide

</div>


> **Purpose:** A practical study and interview guide for Azure Data Factory.
> **Audience:** Beginners, aspiring data engineers, and professionals preparing for ADF interviews.
> **How to use it:** Study each section, complete the hands-on task, and explain the core concept in your own words.
<!-- 
## Table of Contents

1. [Introduction](#1-introduction-to-azure-data-factory)
2. [ADF Architecture](#2-azure-data-factory-architecture)
3. [Creating Your First Data Factory](#3-creating-your-first-data-factory)
4. [Linked Services](#4-linked-services)
5. [Datasets](#5-datasets)
6. [Integration Runtime](#6-integration-runtime)
7. [Pipelines and Activities](#7-pipelines-and-activities)
8. [Copy Activity](#8-copy-activity)
9. [Parameters, Variables and Dynamic Content](#9-parameters-variables-and-dynamic-content)
10. [Triggers and Scheduling](#10-triggers-and-scheduling)
11. [Incremental Data Loading](#11-incremental-data-loading)
12. [Metadata-Driven Pipelines](#12-metadata-driven-pipelines)
13. [Data Transformation](#13-data-transformation)
14. [Error Handling and Monitoring](#14-error-handling-and-monitoring)
15. [Security and Azure Key Vault](#15-security-and-azure-key-vault)
16. [Git Integration and CI/CD](#16-git-integration-and-cicd)
17. [End-to-End Banking Project](#17-end-to-end-banking-project-using-adf)
18. [Performance Optimization](#18-performance-optimization)
19. [Top 20 Interview Questions](#19-top-20-azure-data-factory-interview-questions)
20. [Ten-Day Learning Roadmap](#20-ten-day-azure-data-factory-learning-roadmap)

--- -->

## 1. Introduction to Azure Data Factory

## What is Azure Data Factory?

Azure Data Factory (ADF) is a cloud-based data integration and orchestration service provided by Microsoft Azure.

It allows data engineers to:

- Extract data from different sources.
- Move data between different platforms.
- Transform data using supported compute services.
- Schedule and automate ETL/ELT workflows.
- Monitor pipeline execution.
- Build scalable data integration solutions.

### Real-Time Example

Imagine a banking company receives customer information from multiple sources:

- SQL Server
- Oracle Database
- REST APIs
- CSV Files
- SFTP Servers

ADF can orchestrate the complete process of collecting this information and loading it into Azure Data Lake Storage.

## ETL vs ELT

| ETL                                   | ELT                                      |
| ------------------------------------- | ---------------------------------------- |
| Extract → Transform → Load            | Extract → Load → Transform               |
| Transformation happens before loading | Transformation happens after loading     |
| Requires a transformation engine      | Uses the destination or external compute |
| Useful for traditional processing     | Common in modern cloud data platforms    |

ADF supports both ETL and ELT patterns. The preferred pattern depends on the source, destination, transformation complexity, cost and performance requirements.

**In practice:** ADF commonly orchestrates ingestion and transformation, while compute services such as Mapping Data Flows, Azure Databricks or SQL process the data.

## 2. Azure Data Factory Architecture

ADF architecture consists of several important components that work together.

### Main Components

| Component           | Description                                 |
| ------------------- | ------------------------------------------- |
| Pipeline            | Collection of activities forming a workflow |
| Activity            | Individual task inside a pipeline           |
| Linked Service      | Connection information for a data source    |
| Dataset             | Represents the data structure or location   |
| Integration Runtime | Compute and connectivity infrastructure     |
| Trigger             | Starts pipeline execution                   |
| Parameter           | Input value supplied at runtime             |
| Variable            | Stores a value during pipeline execution    |

### How Components Work Together
![alt text](image-4.png)

### Important Interview Point

ADF is primarily an orchestration and data integration service. It can coordinate transformations using services such as Azure Databricks, SQL and Mapping Data Flows. A pipeline run is an orchestration execution; the compute performing a transformation is handled by the selected activity or Integration Runtime.

## 3. Creating Your First Data Factory

### Step-by-Step Process

1. Open Azure Portal.
2. Search for Azure Data Factory.
3. Select Create.
4. Select your Azure Subscription.
5. Select or create a Resource Group.
6. Enter a unique Data Factory name.
7. Select the Azure region.
8. Review and create.
9. Open the created Data Factory.
10. Select Launch Studio.

### Important ADF Studio Sections

| Section | Purpose                                    |
| ------- | ------------------------------------------ |
| Home    | Overview and quick access                  |
| Author  | Create pipelines and datasets              |
| Monitor | Monitor pipeline execution                 |
| Manage  | Manage connections and Integration Runtime |

Hands-on task: Create an ADF instance and explore each section.

## 4. Linked Services

## What is a Linked Service?

A Linked Service defines the connection information required to connect Azure Data Factory with an external data source or compute service.

Think of it as a connection configuration.

### Common Linked Services

- Azure SQL Database
- Azure Blob Storage
- Azure Data Lake Storage Gen2
- SQL Server
- Oracle
- Azure Databricks
- REST API
- SFTP
- Amazon S3

### How to Create a Linked Service

1. Open ADF Studio.
2. Navigate to Manage.
3. Select Linked Services.
4. Click New.
5. Select the required connector.
6. Configure authentication.
7. Enter connection details.
8. Test the connection.
9. Save.

### Authentication Methods

- Managed Identity
- Service Principal
- Account Key
- SQL Authentication
- Other connector-supported authentication methods

**Best practices**

- Prefer Managed Identity or Microsoft Entra authentication where supported.
- Store secrets in Azure Key Vault rather than in pipeline or linked-service properties.
- Grant only the permissions required by the workload.
- Test connections before publishing.
- Use separate linked services or parameters for DEV, TEST and PROD where appropriate.

## 5. Datasets

## What is a Dataset?

A dataset represents the data that ADF wants to read or write.

It identifies a specific table, file, folder or other supported data structure.

### Example

Suppose we have an Azure SQL Database.

Database: `BankingDB`

Table: `Customer`

A dataset can represent:

```plaintext
Database: BankingDB
Schema: dbo
Table: Customer
```

For ADLS Gen2:

```plaintext
Container: raw
Folder: customer
File: customer.csv
Format: CSV
```

### Linked Service vs Dataset

| Linked Service                  | Dataset                            |
| ------------------------------- | ---------------------------------- |
| Defines connection              | Defines data location              |
| Contains authentication details | Contains table or file information |
| Connects to a data store        | Identifies specific data           |
| Can be reused                   | Can be reused                      |

### Parameterized Datasets

Instead of creating multiple datasets for different files, use parameters.

Example:

```plaintext
Dataset Parameter: p_fileName
```

Dynamic content:

```plaintext
@dataset().p_fileName
```

This allows the same dataset to access multiple files.

## 6. Integration Runtime

## What is Integration Runtime?

Integration Runtime (IR) is the infrastructure used by Azure Data Factory to perform data movement, execute Mapping Data Flows and dispatch activities to external compute services.

The Integration Runtime also determines where a pipeline activity runs and which networks it can access.

### Three Types of Integration Runtime

| Type           | Usage                                        |
| -------------- | -------------------------------------------- |
| Azure IR       | Cloud-to-cloud data integration              |
| Self-hosted IR | On-premises and private network connectivity |
| Azure-SSIS IR  | Execute existing SSIS packages               |

### 1. Azure Integration Runtime

Used when working with cloud-based data sources.

Example:

```plaintext
Azure SQL Database
       |
       v
Azure Integration Runtime
       |
       v
ADLS Gen2
```

### 2. Self-Hosted Integration Runtime

Used when accessing data sources inside private networks or on-premises environments.

Example:

```plaintext
On-Premises SQL Server
          |
          v
     Self Hosted IR
          |
          v
    Azure Data Factory
          |
          v
       ADLS Gen2
```

### 3. Azure-SSIS Integration Runtime

Used to execute existing SQL Server Integration Services packages in Azure.

### Interview Question

Q: When would you use Self-Hosted Integration Runtime?

Answer:

When Azure Data Factory needs to connect to an on-premises SQL Server or a private-network data source that is not directly reachable through Azure Integration Runtime.

## 7. Pipelines and Activities

## What is a Pipeline?

A pipeline is a logical workflow containing one or more activities.

Example:

```plaintext
Pipeline: PL_Customer_Load

       |
       v
     Lookup
       |
       v
   Copy Activity
       |
       v
   Stored Procedure
       |
       v
   Logging Activity
```

## What is an Activity?

An activity represents an individual operation performed inside a pipeline.

### Important Activities

| Activity         | Purpose                        |
| ---------------- | ------------------------------ |
| Copy             | Copy data between sources      |
| Lookup           | Retrieve configuration or data |
| Get Metadata     | Retrieve file/folder metadata  |
| ForEach          | Iterate over multiple items    |
| If Condition     | Execute based on a condition   |
| Switch           | Multiple conditional branches  |
| Execute Pipeline | Execute another pipeline       |
| Stored Procedure | Execute database procedures    |
| Web              | Call HTTP endpoints            |
| Wait             | Pause execution                |
| Fail             | Fail pipeline intentionally    |
| Set Variable     | Assign a variable value        |

### Activity Dependency Conditions

- **Succeeded:** Run only after the previous activity completes successfully.
- **Failed:** Run only after the previous activity fails.
- **Skipped:** Run only after the previous activity is skipped.
- **Completed:** Run regardless of success or failure. Use this for cleanup or logging, but avoid it when a step depends on successful processing.

Example:

```plaintext
Copy Activity
     |
     +---- Succeeded ----> Success Logging
     |
     +---- Failed -------> Error Logging
```

## 8. Copy Activity

## What is Copy Activity?

Copy Activity is used to move data from a source system to a destination system.

### Example

```plaintext
Source: Azure SQL Database
Target: Azure Data Lake Storage

        Azure SQL
            |
            v
       Copy Activity
            |
            v
        ADLS Gen2
```

### Steps to Configure Copy Activity

1. Create a pipeline.
2. Add Copy Data activity.
3. Configure source dataset.
4. Configure source query or table.
5. Configure sink dataset.
6. Configure destination path.
7. Configure column mapping.
8. Debug the pipeline.
9. Validate the output.

### Supported Source and Destination Examples

| Source     | Destination |
| ---------- | ----------- |
| SQL Server | ADLS Gen2   |
| Oracle     | Azure Blob  |
| REST API   | ADLS Gen2   |
| SFTP       | Azure Blob  |
| Azure SQL  | Azure SQL   |
| Amazon S3  | ADLS Gen2   |

### Important Copy Activity Features

- Column mapping
- Data type conversion
- Parallel copy
- Retry configuration
- Timeout
- Fault tolerance
- Pre-copy scripts for supported database sinks

Interview Tip: Copy Activity is used for data movement, not as a replacement for complex transformation engines.

## 9. Parameters, Variables and Dynamic Content

These features help create reusable and dynamic pipelines.

## Parameters

Parameters are input values passed during pipeline execution.

Example:

```plaintext
Pipeline Parameter:
p_tableName = Customer
```

Access parameter:

```plaintext
@pipeline().parameters.p_tableName
```

## Variables

Variables store values that can change during pipeline execution.

Example:

```plaintext
Variable Name: v_fileCount
Type: Integer
Default Value: 0
```

Set Variable:

```plaintext
@add(variables('v_fileCount'), 1)
```

## Common Dynamic Expressions

```plaintext
@pipeline().RunId

@pipeline().Pipeline

@pipeline().TriggerTime

@utcNow()

@variables('v_fileName')

@pipeline().parameters.p_tableName

@concat('raw/', pipeline().parameters.p_tableName)

@formatDateTime(utcNow(), 'yyyy/MM/dd')
```

Expression syntax is case-sensitive. Confirm property names and output shapes, especially when using `Lookup`, `ForEach`, `item()` or `activity()` expressions.

### Real-Time Example: Dynamic File Path

```plaintext
raw/customer/2026/12/30/customer.csv
```

Expression:

```plaintext
@concat(
    'raw/customer/',
    formatDateTime(utcNow(), 'yyyy/MM/dd'),
    '/customer.csv'
)
```

## 10. Triggers and Scheduling

## What is a Trigger?

A trigger automatically starts a pipeline based on a defined condition.

### Types of Triggers

| Trigger                 | Purpose                                 |
| ----------------------- | --------------------------------------- |
| Schedule Trigger        | Runs at a specified time                |
| Tumbling Window Trigger | Executes fixed, contiguous time windows |
| Event-Based Trigger     | Starts when a supported event occurs    |

**Selecting a trigger**

- Use a **Schedule Trigger** for a simple calendar-based run.
- Use a **Tumbling Window Trigger** when the pipeline must process time slices or maintain window dependencies and rerun semantics.
- Use an **Event-Based Trigger** when a supported blob or storage event should start the pipeline.

### Example: Daily Execution

```plaintext
Pipeline Name: PL_Daily_Customer_Load

Trigger: Schedule Trigger

Frequency: Daily
Time: 01:00 AM UTC
```

### Event-Based Trigger Example

```plaintext
New File Arrives in ADLS
           |
           v
      Event Trigger
           |
           v
      ADF Pipeline
           |
           v
      Copy Activity
```

### Interview Question

Q: Difference between Schedule and Tumbling Window Trigger?

Answer:

A schedule trigger executes according to a defined schedule. A tumbling window trigger executes fixed, contiguous time windows and supports window-based dependencies and retry behavior.

## 11. Incremental Data Loading

## What is Incremental Loading?

Incremental loading means loading only newly inserted or modified records instead of loading the entire dataset every time.

### Full Load vs Incremental Load

| Full Load              | Incremental Load          |
| ---------------------- | ------------------------- |
| Loads all records      | Loads changed records     |
| More data movement     | Less data movement        |
| Simpler implementation | Requires tracking changes |
| May be expensive       | Usually more efficient    |

## Watermark Concept

A watermark stores the last successfully processed value.

Example:

| Table    | Last Watermark      |
| -------- | ------------------- |
| Customer | 2026-12-28 00:00:00 |

### Incremental Load Architecture

```plaintext
        Source Database
               |
               v
        Read Old Watermark
               |
               v
        Read New Watermark
               |
               v
        Extract Changed Data
               |
               v
          Copy Activity
               |
               v
            ADLS
               |
               v
        Validate Load
               |
               v
        Update Watermark
```

### SQL Example

```sql
SELECT *
FROM dbo.Customer
WHERE modified_date > @old_watermark
  AND modified_date <= @new_watermark;
```

ADF does not execute the `@old_watermark` and `@new_watermark` placeholders directly. They are pipeline expression variables passed into a parameterized source query or stored procedure.

### Implementation Steps

1. Read the previous watermark.
2. Determine the current upper watermark.
3. Extract records between the two values.
4. Copy data into the destination.
5. Validate the loaded data.
6. Update the watermark after successful completion.

### Important Considerations

- Handle duplicate records.
- Handle late-arriving records.
- Update watermark only after successful loading.
- Use proper retry logic.
- Handle deleted records separately if the source does not expose deletes through the watermark column.

### Watermark vs CDC

| Watermark                           | CDC                                 |
| ----------------------------------- | ----------------------------------- |
| Based on timestamp or increasing ID | Based on captured database changes  |
| Simple implementation               | More detailed change tracking       |
| Hard deletes need extra handling    | Can capture deletes when configured |
| Depends on source column            | Depends on source CDC capabilities  |

## 12. Metadata-Driven Pipelines

## What is Metadata-Driven Ingestion?

A metadata-driven pipeline uses configuration tables to process multiple tables or files dynamically.

Instead of creating one pipeline for each table, we create a reusable pipeline.

### Example Configuration Table

| Source Table | Target Folder | Load Type   |
| ------------ | ------------- | ----------- |
| Customer     | customer      | Incremental |
| Account      | account       | Full        |
| Transaction  | transaction   | Incremental |

### Architecture

```plaintext
        Metadata Table
              |
              v
            Lookup
              |
              v
            ForEach
              |
              v
       Read Table Details
              |
              v
         Copy Activity
              |
              v
          ADLS Gen2
```

### Implementation

Step 1: Create a metadata table.

```sql
CREATE TABLE dbo.IngestionConfig
(
    source_table VARCHAR(100),
    target_folder VARCHAR(100),
    load_type VARCHAR(50),
    is_active BIT
);
```

Step 2: Insert configuration.

```sql
INSERT INTO dbo.IngestionConfig
VALUES
('Customer', 'customer', 'Incremental', 1),
('Account', 'account', 'Full', 1),
('Transaction', 'transaction', 'Incremental', 1);
```

Step 3: Create Lookup Activity.

Retrieve active configuration records.

```sql
SELECT *
FROM dbo.IngestionConfig
WHERE is_active = 1;
```

Step 4: Add ForEach Activity.

Iterate over the Lookup output.

Step 5: Pass dynamic table and folder values.

```plaintext
@item().source_table
```

```plaintext
@item().target_folder
```

Benefits

- Reusable pipelines.
- Less development effort.
- Easy onboarding of new tables.
- Centralized configuration.
- Better maintainability.

## 13. Data Transformation

ADF supports multiple transformation approaches.

## 1. Mapping Data Flow

Mapping Data Flow provides a visual transformation interface backed by Spark.

Common transformations:

- Select
- Filter
- Join
- Aggregate
- Derived Column
- Conditional Split
- Sort
- Exists

## 2. Azure Databricks

ADF can orchestrate Databricks notebooks for advanced Spark transformations.

Example:

```plaintext
ADF Pipeline
     |
     v
Databricks Notebook Activity
     |
     v
PySpark Processing
     |
     v
Delta Lake
```

## 3. SQL Stored Procedures

Use SQL when the transformation is suitable for database-side execution.

Example:

```sql
EXEC dbo.usp_LoadCustomer;
```

### Which Should You Use?

| Requirement                   | Recommended Approach   |
| ----------------------------- | ---------------------- |
| Simple data movement          | Copy Activity          |
| Visual transformations        | Mapping Data Flow      |
| Complex Spark transformations | Databricks             |
| Database operations           | SQL / Stored Procedure |

## 14. Error Handling and Monitoring

Production pipelines must be designed to handle failures.

## Error Handling Techniques

- Retry policies.
- Timeout configuration.
- Failure dependency paths.
- Logging.
- Notifications.
- Data validation.
- Quarantine for invalid records.
- Safe rerun design.

### Example Failure Flow

```plaintext
       Copy Activity
             |
       +-----+-----+
       |           |
    Success      Failure
       |           |
       v           v
    Logging     Error Logging
       |           |
       v           v
   Complete    Notification
```

## Monitoring

Navigate to:

```plaintext
ADF Studio
    |
    v
  Monitor
    |
    v
Pipeline Runs
    |
    v
Activity Runs
```

### Important Monitoring Information

| Field         | Purpose              |
| ------------- | -------------------- |
| Pipeline Name | Identify pipeline    |
| Run ID        | Identify execution   |
| Activity Name | Identify activity    |
| Start Time    | Execution start      |
| End Time      | Execution completion |
| Status        | Success or failure   |
| Rows Read     | Source records       |
| Rows Written  | Destination records  |
| Error Message | Failure details      |

### Common Errors

| Error                 | Possible Reason                      |
| --------------------- | ------------------------------------ |
| Authentication Failed | Invalid credentials or permissions   |
| Connection Timeout    | Network or IR issue                  |
| File Not Found        | Incorrect path                       |
| SQL Error             | Query or datatype issue              |
| API Throttling        | API request limit                    |
| Schema Mismatch       | Source and target schema differences |

For production troubleshooting:

1. Use the Pipeline Run ID to correlate the failure.
2. Open the failed activity run to inspect input, output and error details.
3. Verify authentication and network connectivity.
4. Reproduce the smallest failing operation.
5. Fix the root cause and rerun only the required scope.

## 15. Security and Azure Key Vault

Security is an important part of production data engineering.

### Important Security Practices

1. Use Managed Identity wherever supported.
2. Store secrets in Azure Key Vault.
3. Avoid hardcoding passwords.
4. Follow least-privilege access.
5. Use private endpoints where required.
6. Restrict access to production resources.
7. Separate DEV, TEST and PROD environments.

### Azure Key Vault Integration

```plaintext
        Azure Data Factory
                |
                v
          Managed Identity
                |
                v
           Azure Key Vault
                |
                v
          Retrieve Secret
                |
                v
           Data Source
```

### Steps

1. Create Azure Key Vault.
2. Store the required secret.
3. Enable or use the ADF managed identity.
4. Grant required Key Vault permissions.
5. Create a Key Vault linked service.
6. Reference the secret from the appropriate linked service.

## 16. Git Integration and CI/CD

ADF supports Git integration for source control and controlled deployment.

### Why Git Integration?

- Track changes.
- Collaborate with team members.
- Maintain version history.
- Review code before deployment.
- Support environment-based deployments.

ADF Git integration stores authoring resources in a Git repository, while publishing creates ARM templates that can be deployed to a target factory.

### Typical Workflow

```plaintext
       Developer
           |
           v
      Feature Branch
           |
           v
       Commit Code
           |
           v
       Pull Request
           |
           v
    Collaboration Branch
           |
           v
          Publish
           |
           v
       Build Artifacts
           |
           v
        TEST
           |
           v
        PROD
```

### Environment Strategy

| Environment | Purpose     |
| ----------- | ----------- |
| DEV         | Development |
| TEST        | Testing     |
| PROD        | Production  |

### Deployment Checklist

- [ ] Linked services reference the correct DEV, TEST or PROD resource.
- [ ] Environment-specific parameters and values are updated.
- [ ] Key Vault references and managed identities are validated.
- [ ] Integration Runtimes are reachable in the target environment.
- [ ] Triggers are enabled or disabled according to the deployment stage.
- [ ] A smoke test and production-like test pipeline are run after deployment.
- [ ] Monitoring alerts and diagnostic settings are configured.

## 17. End-to-End Banking Project Using ADF

## Project: Customer Data Ingestion Platform

Domain: Banking / FinTech

Source: Azure SQL Database

Target: Azure Data Lake Storage Gen2

Processing: Azure Databricks

Orchestration: Azure Data Factory

### Business Requirement

A banking application maintains customer information in an Azure SQL Database.

The business wants to ingest new and modified customer records daily and make the data available for analytics.

### Architecture

```plaintext
             BANKING APPLICATION
                     |
                     v
              AZURE SQL DATABASE
                     |
                     v
             AZURE DATA FACTORY
                     |
             +-------+-------+
             |               |
             v               v
          LOOKUP          LOOKUP
       OLD WATERMARK   NEW WATERMARK
             |               |
             +-------+-------+
                     |
                     v
                COPY ACTIVITY
                     |
                     v
              ADLS GEN2 - BRONZE
                     |
                     v
               AZURE DATABRICKS
                     |
                     v
                SILVER LAYER
                     |
                     v
                 GOLD LAYER
                     |
                     v
              POWER BI REPORTS
```

### Source Table

```sql
CREATE TABLE dbo.Customer
(
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100),
    email VARCHAR(150),
    city VARCHAR(100),
    modified_date DATETIME
);
```

### Sample Data

```sql
INSERT INTO dbo.Customer
VALUES
(1, 'Rahul', 'rahul@gmail.com', 'Pune', GETDATE()),
(2, 'Amit', 'amit@gmail.com', 'Mumbai', GETDATE()),
(3, 'Priya', 'priya@gmail.com', 'Bengaluru', GETDATE());
```

### Target Folder Structure

```plaintext
ADLS Gen2
    |
    +--- bronze
    |      |
    |      +--- customer
    |
    +--- silver
    |      |
    |      +--- customer
    |
    +--- gold
           |
           +--- customer_summary
```

### Pipeline Activities

| Activity         | Purpose                     |
| ---------------- | --------------------------- |
| Lookup           | Read previous watermark     |
| Lookup           | Read current watermark      |
| Copy             | Extract incremental records |
| Validation       | Validate loaded data        |
| Databricks       | Transform data              |
| Logging          | Store execution details     |
| Stored Procedure | Update watermark            |

### Interview Explanation

"In my data engineering project, Azure Data Factory was used as the orchestration layer to ingest customer data from Azure SQL Database into ADLS Gen2.

We implemented incremental loading using a watermark-based approach to avoid extracting the entire dataset every day.

After successful ingestion, the data was processed using Azure Databricks and organized into Bronze, Silver and Gold layers.

We also implemented monitoring, error handling, logging and environment-based deployment to make the workflow production-ready."

## 18. Performance Optimization

ADF performance depends on source systems, destination systems, network, Integration Runtime and workload design.

### Copy Activity Optimization

- Read only required columns.
- Apply source-side filters.
- Use partitioned reads for suitable large datasets.
- Tune parallel copy.
- Monitor source database load.
- Avoid unnecessary data movement.
- Use efficient file formats such as Parquet.

### Pipeline Optimization

- Reuse parameterized datasets.
- Use metadata-driven ingestion.
- Execute independent activities in parallel where safe.
- Avoid unnecessary Lookup activities.
- Separate orchestration from complex transformations.

### Cost Optimization

- Monitor data movement.
- Avoid unnecessary pipeline executions.
- Review Mapping Data Flow compute usage.
- Select suitable Integration Runtime configurations.
- Review Azure pricing for the actual region and workload.
<!-- 
## 19. Top 20 Azure Data Factory Interview Questions

### Q1. What is Azure Data Factory?

Answer: Azure Data Factory is a cloud-based data integration and orchestration service used to move and coordinate processing of data.

### Q2. What is a Pipeline?

Answer: A pipeline is a logical workflow containing multiple activities.

### Q3. What is an Activity?

Answer: An activity represents an individual operation inside a pipeline.

### Q4. What is a Linked Service?

Answer: A Linked Service defines the connection information required to connect to a data source or compute service.

### Q5. What is a Dataset?

Answer: A Dataset represents the data structure or location that an activity reads or writes.

### Q6. What is Integration Runtime?

Answer: Integration Runtime provides the infrastructure for data movement, Mapping Data Flow execution and activity dispatch.

### Q7. What are the three types of Integration Runtime?

Answer:

- Azure IR
- Self-hosted IR
- Azure-SSIS IR

### Q8. What is Copy Activity?

Answer: Copy Activity moves data from a source to a destination.

### Q9. What is Lookup Activity?

Answer: Lookup retrieves data or configuration information that can be used by subsequent pipeline activities.

### Q10. What is ForEach Activity?

Answer: ForEach iterates over an array and executes activities for each item.

### Q11. What is the difference between Parameter and Variable?

Answer: Parameters supply input values to a pipeline run, while variables store mutable values during execution.

### Q12. What is a Trigger?

Answer: A trigger starts a pipeline based on a schedule, time window or supported event.

### Q13. What is Incremental Loading?

Answer: Incremental loading extracts only newly inserted or modified records instead of loading the entire dataset.

### Q14. What is a Watermark?

Answer: A watermark identifies the last successfully processed value, such as a timestamp or increasing ID.

### Q15. What is Metadata-Driven Ingestion?

Answer: It is a reusable ingestion approach where configuration tables control which tables or files should be processed.

### Q16. How do you handle failures in ADF?

Answer: Using retry policies, timeout settings, failure dependency paths, logging, notifications and safe rerun strategies.

### Q17. How do you secure credentials in ADF?

Answer: Prefer Managed Identity and use Azure Key Vault for secrets when required.

### Q18. How do you monitor ADF pipelines?

Answer: Using the Monitor section in ADF Studio and Azure Monitor diagnostics and alerts where configured.

### Q19. Can ADF execute Databricks notebooks?

Answer: Yes. ADF supports Databricks Notebook Activity to orchestrate notebook execution.

### Q20. How do you implement CI/CD in ADF?

Answer: Use Git integration, feature branches, pull requests, publishing and controlled deployment across environments.

## 20. Ten-Day Azure Data Factory Learning Roadmap

| Day    | Topic                   | Practical Task                            |
| ------ | ----------------------- | ----------------------------------------- |
| Day 1  | ADF Fundamentals        | Create Data Factory                       |
| Day 2  | Linked Services         | Connect Azure SQL and ADLS                |
| Day 3  | Datasets                | Create SQL and CSV datasets               |
| Day 4  | Copy Activity           | Build a copy pipeline                     |
| Day 5  | Activities              | Practice Lookup, ForEach and If Condition |
| Day 6  | Parameters              | Build dynamic pipelines                   |
| Day 7  | Triggers                | Create scheduled pipeline                 |
| Day 8  | Incremental Loading     | Implement watermark                       |
| Day 9  | Monitoring and Security | Implement logging and secure connections  |
| Day 10 | Git and CI/CD           | Build and deploy a mini-project           |

## Five Best Official Microsoft Learning Resources

1. [ADF Overview](https://learn.microsoft.com/en-us/azure/data-factory/introduction)
2. [Create Your First Pipeline](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-get-started)
3. [Integration Runtime Concepts](https://learn.microsoft.com/en-us/azure/data-factory/concepts-integration-runtime)
4. [Linked Services and Datasets](https://learn.microsoft.com/en-us/azure/data-factory/concepts-datasets-linked-services)
5. [Microsoft Learn: Data Integration with ADF](https://learn.microsoft.com/en-us/training/modules/data-integration-azure-data-factory/)

## Final Revision Checklist

- [ ] Explain ADF architecture.
- [ ] Distinguish pipelines, activities, datasets and linked services.
- [ ] Create linked services using secure authentication.
- [ ] Configure and parameterize datasets.
- [ ] Select the correct Integration Runtime.
- [ ] Configure Copy Activity with mapping and retry settings.
- [ ] Use Lookup and ForEach correctly.
- [ ] Build dynamic pipelines with parameters and expressions.
- [ ] Configure schedule, tumbling-window and event triggers.
- [ ] Implement incremental loading and rerun safely.
- [ ] Compare watermark and CDC approaches.
- [ ] Build a metadata-driven pipeline.
- [ ] Integrate a transformation service.
- [ ] Add logging, notifications and failure branches.
- [ ] Store secrets in Azure Key Vault.
- [ ] Explain Git and CI/CD deployment.
- [ ] Build and explain an end-to-end project.

The Data Engineer

Created for learners and aspiring data engineers.

Author: Ashish Zope

Instagram: @decode.dataengineer

Learn | Practice | Build | Share -->