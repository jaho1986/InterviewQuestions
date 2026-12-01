<a id="index"></a>

# AWS Glue: Essential Interview Questions

A shorter study guide with the most important questions, ordered by priority. Answers use simple English. Each answer has a short **Say it in an interview** line you can practice out loud.

**Suggested plan:** Study Levels 1 and 2 first. Then do Level 3. Use Level 4 only if the job needs it. Finish with the scenario questions.

## Index

### Level 1: The basics
1. [What are the main components of AWS Glue?](#q1)
2. [What are Crawlers?](#q2)
3. [What is the Data Catalog?](#q3)
4. [What is the difference between ETL Jobs and Crawlers?](#q4)
5. [What is the relationship between AWS Glue and Apache Spark?](#q5)
6. [What are DynamicFrames?](#q6)
7. [What is the difference between DynamicFrames and DataFrames?](#q7)

### Level 2: Using Glue in practice
8. [What is a Job Bookmark?](#q8)
9. [How do you do incremental updates?](#q9)
10. [What is data partitioning?](#q10)
11. [How do you optimize Glue performance?](#q11)
12. [How do you troubleshoot slow jobs?](#q12)
13. [What types of triggers does Glue have?](#q13)
14. [What are Glue Workflows?](#q14)
15. [How do you manage job dependencies?](#q15)
16. [How does Glue help build a data lake?](#q16)

### Level 3: Comparisons and architecture
17. [What is the difference between Glue and EMR?](#q17)
18. [What is the difference between Glue and Lake Formation?](#q18)
19. [What is the difference between DataBrew and Glue?](#q19)
20. [What is the difference between batch jobs and streaming jobs?](#q20)
21. [How does Glue handle security?](#q21)
22. [How does Glue pricing work?](#q22)

### Level 4: Streaming and operations (if the job needs it)
23. [How does Glue handle streaming data?](#q23)
24. [What is the Schema Registry?](#q24)
25. [What is streaming checkpointing?](#q25)
26. [How do you handle late-arriving data?](#q26)
27. [How do you monitor and handle errors?](#q27)
28. [How does Glue handle retries?](#q28)
29. [What are the key metrics to monitor?](#q29)

### Scenario questions
30. [Scenario: A job reprocesses old data every day](#s1)
31. [Scenario: Your queries on S3 are slow and expensive](#s2)
32. [Scenario: The source schema changed and the pipeline broke](#s3)
33. [Scenario: You must build a nightly pipeline with several steps](#s4)
34. [Scenario: Which tool should we choose, Glue or EMR?](#s5)
35. [Scenario: A job is too slow](#s6)

---

# Level 1: The basics

<a id="q1"></a>
### 1. What are the main components of AWS Glue?

- **Data Catalog:** stores metadata (information about data).
- **Crawlers:** find the schema of data.
- **ETL Jobs:** read, transform and write data.
- **Triggers:** start jobs or crawlers.
- **Development Endpoints:** test scripts step by step.

**Say it in an interview:** "Glue is serverless ETL. Crawlers discover data, the Data Catalog stores the metadata, jobs transform the data and triggers start them."

[⬆️ Back to index](#index)

---

<a id="q2"></a>
### 2. What are Crawlers?

A crawler connects to a data store, finds the format, infers the schema and creates or updates tables in the Data Catalog. It can run on a schedule to detect changes. It uses **classifiers** (built-in or custom) to understand formats such as JSON, CSV and XML.

**Say it in an interview:** "A crawler discovers data and builds metadata. It does not move or change the data."

[⬆️ Back to index](#index)

---

<a id="q3"></a>
### 3. What is the Data Catalog?

A managed, central metadata store. Athena, Redshift Spectrum and EMR can use it. It is compatible with the Hive Metastore API.

**Say it in an interview:** "It is the shared schema store for my data lake, so many services can query the same tables."

[⬆️ Back to index](#index)

---

<a id="q4"></a>
### 4. What is the difference between ETL Jobs and Crawlers?

- **Jobs** move and transform data.
- **Crawlers** only discover data and build metadata.

**Say it in an interview:** "Crawlers describe the data. Jobs change it."

[⬆️ Back to index](#index)

---

<a id="q5"></a>
### 5. What is the relationship between AWS Glue and Apache Spark?

Glue jobs run on a Spark runtime. Spark processes data in parallel across many workers. Advanced Glue work needs some Spark knowledge.

**Say it in an interview:** "Glue manages the Spark infrastructure for me, so I focus on the transformation logic."

[⬆️ Back to index](#index)

---

<a id="q6"></a>
### 6. What are DynamicFrames?

Glue's own data collection. It is like a Spark DataFrame, but it finds the schema by itself and handles messy or changing data well. It can flatten nested data (`unnest()`). You can convert it to and from a DataFrame.

[⬆️ Back to index](#index)

---

<a id="q7"></a>
### 7. What is the difference between DynamicFrames and DataFrames?

| | DynamicFrame | DataFrame |
|---|---|---|
| Made by | AWS Glue | Apache Spark |
| Schema | Flexible, automatic | Must be defined first |
| Best for | Messy or changing data, ETL | Standard Spark work |

**Say it in an interview:** "I use DynamicFrames to read messy data and then convert to a DataFrame for Spark operations when I need them."

[⬆️ Back to index](#index)

---

# Level 2: Using Glue in practice

<a id="q8"></a>
### 8. What is a Job Bookmark?

A job bookmark remembers which data a job already processed. The next run skips it. It is useful for incremental loads.

**Say it in an interview:** "Bookmarks stop me from reprocessing old data, which saves time and money."

[⬆️ Back to index](#index)

---

<a id="q9"></a>
### 9. How do you do incremental updates?

- Use job bookmarks.
- Process only new partitions.
- Add custom filter logic in your script.

[⬆️ Back to index](#index)

---

<a id="q10"></a>
### 10. What is data partitioning?

Splitting data by a key, such as date or region. Queries read only the partitions they need. This makes them faster and cheaper.

**Say it in an interview:** "I partition by date because most queries filter by date."

[⬆️ Back to index](#index)

---

<a id="q11"></a>
### 11. How do you optimize Glue performance?

- Use **pushdown predicates** (filter at the source).
- Partition data in S3.
- Use job bookmarks.
- Use auto-scaling.
- Keep transformations simple and use DynamicFrames.

[⬆️ Back to index](#index)

---

<a id="q12"></a>
### 12. How do you troubleshoot slow jobs?

1. Add more DPUs.
2. Use pushdown predicates.
3. Simplify transformations.
4. Partition the data.
5. Read the CloudWatch logs.

[⬆️ Back to index](#index)

---

<a id="q13"></a>
### 13. What types of triggers does Glue have?

- **Schedule:** runs at set times.
- **Event-based:** runs after an event, such as a job finishing.
- **On-demand:** you start it by hand.

[⬆️ Back to index](#index)

---

<a id="q14"></a>
### 14. What are Glue Workflows?

A workflow runs crawlers, jobs and triggers as a graph (a **DAG**: steps go one way, no loops). It supports parallel and conditional steps, and you can see the status in the console.

[⬆️ Back to index](#index)

---

<a id="q15"></a>
### 15. How do you manage job dependencies?

Use triggers that react to success or failure. Use workflows to see the order of steps. For wider orchestration, use Step Functions or EventBridge.

[⬆️ Back to index](#index)

---

<a id="q16"></a>
### 16. How does Glue help build a data lake?

1. Crawlers find schemas of files in S3.
2. The Data Catalog stores the metadata.
3. ETL jobs clean and reshape raw data.
4. Athena queries the result.

[⬆️ Back to index](#index)

---

# Level 3: Comparisons and architecture

<a id="q17"></a>
### 17. What is the difference between Glue and EMR?

- **Glue:** serverless and automated. Best for standard ETL.
- **EMR:** managed big data platform with more control. Best for custom workloads.

**Say it in an interview:** "I choose Glue for less operational work and EMR when I need cluster-level control."

[⬆️ Back to index](#index)

---

<a id="q18"></a>
### 18. What is the difference between Glue and Lake Formation?

- **Glue:** ETL and cataloging.
- **Lake Formation:** builds and secures data lakes with fine-grained access control.

They share the same catalog and work together.

[⬆️ Back to index](#index)

---

<a id="q19"></a>
### 19. What is the difference between DataBrew and Glue?

- **DataBrew:** no-code data preparation with 250+ built-in transformations.
- **Glue:** builds and runs ETL pipelines with code or a visual tool.

[⬆️ Back to index](#index)

---

<a id="q20"></a>
### 20. What is the difference between batch jobs and streaming jobs?

- **Batch:** has a clear start and end.
- **Streaming:** runs continuously and reads from sources such as Kinesis or Kafka.

[⬆️ Back to index](#index)

---

<a id="q21"></a>
### 21. How does Glue handle security?

- Encryption at rest and in transit.
- **IAM roles** for permissions.
- **VPC endpoints** for private connections.
- **KMS** keys for encrypted data.
- **Lake Formation** for data access control.

[⬆️ Back to index](#index)

---

<a id="q22"></a>
### 22. How does Glue pricing work?

You pay for **DPU-hours** (a DPU is a unit of compute power) for jobs and crawlers. The Data Catalog charges for stored objects and requests. To save money: partition data, run crawlers only when needed and match DPUs to the job size.

[⬆️ Back to index](#index)

---

# Level 4: Streaming and operations

<a id="q23"></a>
### 23. How does Glue handle streaming data?

Streaming ETL jobs read from Kinesis Data Streams or Kafka. They write the results to a data lake or warehouse.

[⬆️ Back to index](#index)

---

<a id="q24"></a>
### 24. What is the Schema Registry?

A tool that versions and validates schemas in real time. It checks compatibility between versions and works with Kafka, MSK and Kinesis. It supports Avro and JSON.

[⬆️ Back to index](#index)

---

<a id="q25"></a>
### 25. What is streaming checkpointing?

A checkpoint saves progress. After a failure, the job restarts from the last checkpoint and does not reprocess data.

[⬆️ Back to index](#index)

---

<a id="q26"></a>
### 26. How do you handle late-arriving data?

Use **windowing** (group data by time), custom script logic and reprocessing from checkpoints.

[⬆️ Back to index](#index)

---

<a id="q27"></a>
### 27. How do you monitor and handle errors?

- CloudWatch logs and metrics.
- Error logs in S3.
- Job Metrics dashboard.
- SNS notifications.
- Configurable retries.

[⬆️ Back to index](#index)

---

<a id="q28"></a>
### 28. How does Glue handle retries?

You set the maximum number of retries and the delay between tries. Glue retries automatically.

[⬆️ Back to index](#index)

---

<a id="q29"></a>
### 29. What are the key metrics to monitor?

Job completion time, DPU usage, error count, records processed and crawler metrics.

[⬆️ Back to index](#index)

---

# Scenario questions

Interviewers often ask "what would you do if...?" Use this simple pattern: **1) name the problem, 2) give your solution, 3) explain why it works.**

<a id="s1"></a>
### 30. Scenario: A job reprocesses old data every day

**Problem:** The job reads all files every run. It is slow and costly.

**Answer:** Enable **job bookmarks** so the job skips processed data. Also partition the data by date and process only new partitions.

**Why it works:** The job reads less data, so it runs faster and costs less.

[⬆️ Back to index](#index)

---

<a id="s2"></a>
### 31. Scenario: Your queries on S3 are slow and expensive

**Problem:** Athena scans too much data.

**Answer:** Use an ETL job to convert data to a columnar format such as **Parquet** and **partition** it by a key such as date. Add a **partition index** for tables with many partitions. Make sure the Data Catalog is up to date.

**Why it works:** Queries scan only the data they need. (Parquet is a recommended practice here. The source article covers partitioning and Parquet support, but not this exact scenario.)

[⬆️ Back to index](#index)

---

<a id="s3"></a>
### 32. Scenario: The source schema changed and the pipeline broke

**Problem:** A new column appeared and the job failed.

**Answer:** Use **DynamicFrames**, which handle flexible schemas. Run the crawler to update the catalog. Use the **Schema Registry** to check compatibility, and fix conflicts in the script if needed.

**Why it works:** Glue adapts to schema changes with little manual work.

[⬆️ Back to index](#index)

---

<a id="s4"></a>
### 33. Scenario: You must build a nightly pipeline with several steps

**Problem:** A crawler, then two jobs, then a final job. They must run in order.

**Answer:** Build a **Glue Workflow** with a schedule trigger. Add event-based triggers so each step starts when the previous one succeeds. Set up CloudWatch and SNS alerts for failures. For a pipeline across many services, use **Step Functions**.

**Why it works:** The workflow manages order and shows the status of each step.

[⬆️ Back to index](#index)

---

<a id="s5"></a>
### 34. Scenario: Which tool should we choose, Glue or EMR?

**Answer:** If the work is standard ETL and the team wants low maintenance, choose **Glue** (serverless). If the team needs deep control of the cluster or custom big data tools, choose **EMR**.

**Why it works:** It shows you balance control against operational effort.

[⬆️ Back to index](#index)

---

<a id="s6"></a>
### 35. Scenario: A job is too slow

**Answer:** First read the CloudWatch logs and metrics to find the bottleneck. Then: use pushdown predicates, partition the data, simplify transformations and add DPUs or enable auto-scaling.

**Why it works:** You diagnose before you change things, which is what interviewers want to hear.

[⬆️ Back to index](#index)

---

**Source:** [AWS Glue Interview Questions and Answers](https://skphd.medium.com/aws-glue-interview-questions-and-answers-849135f1e6e4). Scenario questions are examples written for practice.
