<div align="center">

![alt text](image-7.png)

# Interview Questions

### Complete Interview Preparation Guide | Beginner to Advanced

![Status](https://img.shields.io/badge/Status-Active-16A34A?style=for-the-badge&logo=github&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner%20to%20Advanced-2563EB?style=for-the-badge&logo=bookstack&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Data%20Engineering-0891B2?style=for-the-badge&logo=databricks&logoColor=white)

</div>

---

## 1. ADF Fundamentals


1. What is Azure Data Factory?
2. Explain the architecture of Azure Data Factory.
3. What are the different components of ADF?
4. What is a Pipeline in ADF?
5. What is an Activity in ADF?
6. What is a Dataset?
7. What is a Linked Service?
8. What is the difference between Linked Service and Dataset?
9. What is an Integration Runtime?
10. Explain the different types of Integration Runtime.
11. What is Azure Data Factory Studio?
12. What is the difference between Azure Data Factory and Azure Synapse Pipelines?
13. What is a Trigger in ADF?
14. What are the different types of triggers?
15. What is the difference between a Pipeline and a Data Flow?
16. What is Mapping Data Flow?
17. What is a Self-hosted Integration Runtime?
18. What is Azure Integration Runtime?
19. What is a Managed Virtual Network?
20. How does ADF connect to an on-premises SQL Server?
21. What is the purpose of a control flow?
22. What is the difference between a parameter and a variable?
23. What are global parameters in ADF?
24. What is a tumbling window trigger?
25. How do you monitor pipeline execution?

----

## 2. Activities and Pipeline Questions

26. What are the different activities available in ADF?
27. Explain the Copy Data activity.
28. What is the Lookup activity?
29. What is the Get Metadata activity?
30. What is the ForEach activity?
31. What is the If Condition activity?
32. What is the Until activity?
33. What is the Wait activity?
34. What is the Execute Pipeline activity?
35. What is the Web activity?
36. What is the Stored Procedure activity?
37. What is the Azure Function activity?
38. What is the Validation activity?
39. What is the Filter activity?
40. What is the Switch activity?
41. What is the difference between Execute Pipeline and Stored Procedure activities?
42. How do you pass parameters from one pipeline to another?
43. How do you execute multiple activities in parallel?
44. How do you configure dependency conditions between activities?
45. How do you implement retry logic?

----

## 3. Dynamic Content and Expressions

46. What is dynamic content in ADF?
47. What is the difference between parameters and variables?
48. How do you use `@pipeline().parameters`?
49. Explain `@activity()` expressions.
50. How do you use `@variables()`?
51. How do you get the current date in ADF?
52. What is the use of `formatDateTime()`?
53. What is the difference between `utcNow()` and `pipeline().TriggerTime`?
54. How do you concatenate strings in ADF?
55. How do you use `if()` expressions?
56. What is the use of `coalesce()`?
57. How do you access the output of a Lookup activity?
58. How do you dynamically generate file names?
59. How do you pass dynamic folder paths to datasets?
60. How do you implement dynamic table names?

----

## 4. Incremental Loading and CDC

61. What is incremental data loading?
62. What is the difference between full load and incremental load?
63. How do you implement incremental loading in ADF?
64. What is a watermark column?
65. How do you maintain a watermark table?
66. How do you extract only newly inserted or updated records?
67. What is Change Data Capture (CDC)?
68. What is the difference between CDC and Change Tracking?
69. How do you implement CDC using ADF?
70. How do you handle deleted records in incremental loading?
71. How do you implement SCD Type 1 using ADF?
72. How do you implement SCD Type 2 using ADF?
73. How do you handle late-arriving data?
74. How do you avoid duplicate records during incremental loading?
75. How do you restart an incremental pipeline after failure?

----

## 5. Advanced ADF and Production Questions

76. What is pipeline concurrency?
77. How do you optimize Copy Data activity performance?
78. What is DIU in Azure Data Factory?
79. What is parallel copy in ADF?
80. What is partition-based data loading?
81. How do you handle large datasets in ADF?
82. How do you implement error handling in ADF?
83. How do you implement logging and auditing?
84. How do you configure Azure Monitor with ADF?
85. How do you integrate ADF with Azure Key Vault?
86. What is Managed Identity?
87. How do you implement CI/CD in Azure Data Factory?
88. What is the difference between Debug and Trigger Now?
89. How do you deploy ADF pipelines across Dev, QA and Production?
90. How do you troubleshoot a failed pipeline?
91. How do you handle schema drift?
92. How do you secure sensitive data in ADF?
93. What are the limitations of Mapping Data Flows?
94. How do you avoid unnecessary pipeline execution costs?
95. How do you implement parameterized reusable pipelines?

----

## 6. Real-Time Scenario-Based Questions
 
96. You have 100 tables in SQL Server. How will you load all tables dynamically into ADLS?          
97. Your pipeline failed after loading 70% of the data. How will you restart it without duplicates? 
98. You receive multiple files daily with different names. How will you process them dynamically?   
99. How will you process only files that have not been processed previously?                        
100. Your source table contains 100 million records. How will you optimize data extraction?          
101. How will you load data from multiple databases in parallel?                                     
102. How will you handle a missing file in the source folder?                                        
103. How will you implement a metadata-driven framework?                                             
104. How will you handle source and target schema changes?                                           
105. How will you send an email notification when a pipeline fails?                                  
106. How will you implement a dependency between multiple pipelines?                                 
107. How will you process files based on their creation date?                                        
108. How will you implement incremental loading when the source has no modified date column?         
109. How will you prevent two pipeline runs from processing the same file?                           
110. How will you handle API pagination using ADF?                                                   
111. How will you extract data from a REST API and store it in ADLS?                                 
112. How will you handle API rate limits?                                                            
113. How will you implement a retry mechanism for intermittent API failures?                         
114. How will you orchestrate ADF and Azure Databricks notebooks?                                    
115. How will you build an end-to-end banking data pipeline using ADF?                               
116. How will you reconcile source and target record counts?                                         
117. How will you manage pipeline execution for business holidays?                                   
118. How will you handle a corrupt source file?                                                      
119. How will you implement a file archival mechanism after successful processing?                   
120. How will you design a reusable enterprise-level ADF framework?                                  

----

## 7. Important practical questions with answers

Here are five examples to get started.

Q1. What is the difference between Linked Service and Dataset?

**Answer:**

- Linked Service defines the connection information to a data store or compute resource.
- Dataset defines the structure, location, and format of the data you want to access.

Example: Linked Service connects to ADLS Gen2, while Dataset identifies a particular CSV file inside a container.

Q2. How do you implement incremental loading in ADF?

**Answer:**

1. Create a watermark table in Azure SQL Database.
2. Read the previous watermark value using Lookup activity.
3. Fetch the latest watermark value from the source.
4. Copy records where the modified date is greater than the previous watermark and within the new watermark boundary.
5. Load the data into the destination.
6. Update the watermark only after successful loading.

Q3. What is Integration Runtime?

**Answer:**

Integration Runtime is the compute infrastructure used by ADF to perform data movement, activity dispatch, and certain transformation operations.

Three main types:

- Azure Integration Runtime
- Self-hosted Integration Runtime
- Azure-SSIS Integration Runtime

Q4. How do you handle pipeline failures?

**Answer:**

- Configure retry policies.
- Use failure dependency conditions.
- Capture error messages and activity outputs.
- Store execution details in an audit table.
- Configure Azure Monitor alerts.
- Implement restart and recovery mechanisms.

Q5. How do you integrate ADF with Databricks?

**Answer:**

1. Create an Azure Databricks Linked Service.
2. Configure authentication using Managed Identity or supported credentials.
3. Create a Databricks Notebook activity.
4. Pass dynamic parameters to the notebook.
5. Execute the notebook from the ADF pipeline.
6. Capture notebook output and handle failures.
