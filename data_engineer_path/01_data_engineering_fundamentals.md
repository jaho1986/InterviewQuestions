# Data Engineering Fundamentals: Study Guide (Q1-Q20 + 6 Interview Questions)

Short and simple answers for English learners. This guide covers 20 technical questions (fundamentals, data pipelines, ingestion, and ETL) and 6 general interview questions (D1-D6).

## Table of Contents

- **[1. Fundamentals and Roles](#1-fundamentals-and-roles)**
   - [Q1. What is Data Engineering?](#q1-what-is-data-engineering)
   - [Q2. What are the main responsibilities of a Data Engineer?](#q2-what-are-the-main-responsibilities-of-a-data-engineer)
   - [Q3. What is the Data Engineering lifecycle?](#q3-what-is-the-data-engineering-lifecycle)
   - [Q4. What is the difference between Data Engineering and Data Science?](#q4-what-is-the-difference-between-data-engineering-and-data-science)
   - [Q5. What is the difference between Data Engineering and Data Analysis?](#q5-what-is-the-difference-between-data-engineering-and-data-analysis)
- **[2. Pipelines, Ingestion, and ETL](#2-pipelines-ingestion-and-etl)**
   - [Q6. What is a data pipeline?](#q6-what-is-a-data-pipeline)
   - [Q7. What is the difference between a data pipeline and an ETL pipeline?](#q7-what-is-the-difference-between-a-data-pipeline-and-an-etl-pipeline)
   - [Q8. What are structured, semi-structured, and unstructured data?](#q8-what-are-structured-semi-structured-and-unstructured-data)
   - [Q9. What is the difference between OLTP and OLAP?](#q9-what-is-the-difference-between-oltp-and-olap)
   - [Q10. What is data ingestion?](#q10-what-is-data-ingestion)
   - [Q11. What are the common data ingestion methods?](#q11-what-are-the-common-data-ingestion-methods)
   - [Q12. What is the difference between batch processing and stream processing?](#q12-what-is-the-difference-between-batch-processing-and-stream-processing)
   - [Q13. What is the role of Apache Kafka in Data Engineering?](#q13-what-is-the-role-of-apache-kafka-in-data-engineering)
   - [Q14. What is Change Data Capture (CDC)?](#q14-what-is-change-data-capture-cdc)
   - [Q15. What are the benefits and challenges of ingesting data from many sources?](#q15-what-are-the-benefits-and-challenges-of-ingesting-data-from-many-sources)
   - [Q16. What are the stages of ETL?](#q16-what-are-the-stages-of-etl)
   - [Q17. What is the difference between ETL and ELT?](#q17-what-is-the-difference-between-etl-and-elt)
   - [Q18. What data quality checks are common?](#q18-what-data-quality-checks-are-common)
   - [Q19. What is idempotency in a data pipeline?](#q19-what-is-idempotency-in-a-data-pipeline)
   - [Q20. What are some tools used for ETL?](#q20-what-are-some-tools-used-for-etl)
- **[3. General Interview Questions (DataCamp)](#3-general-interview-questions-datacamp)**
   - [D1. What makes you the best candidate for this position?](#d1-what-makes-you-the-best-candidate-for-this-position)
   - [D2. What are the daily responsibilities of a data engineer?](#d2-what-are-the-daily-responsibilities-of-a-data-engineer)
   - [D3. What is the toughest thing about being a data engineer?](#d3-what-is-the-toughest-thing-about-being-a-data-engineer)
   - [D4. What data tools or frameworks do you have experience with? Do you prefer some over others?](#d4-what-data-tools-or-frameworks-do-you-have-experience-with-do-you-prefer-some-over-others)
   - [D5. How do you stay updated with the latest trends in data engineering?](#d5-how-do-you-stay-updated-with-the-latest-trends-in-data-engineering)
   - [D6. Can you describe a time when you worked with a cross-functional team?](#d6-can-you-describe-a-time-when-you-worked-with-a-cross-functional-team)

---

## 1. Fundamentals and Roles

### Q1. What is Data Engineering?
Data Engineering is the work of building and running systems that collect, store, and prepare data. The goal is to make data reliable and ready to use for analysts, data scientists, and applications.

[⬆️ Back to index](#table-of-contents)


### Q2. What are the main responsibilities of a Data Engineer?
- Build and maintain data pipelines.
- Manage data warehouses and data lakes.
- Make sure the data is clean and correct (data quality).
- Keep cost and performance under control.
- Work with analysts and data scientists so they can get the data they need.

[⬆️ Back to index](#table-of-contents)


### Q3. What is the Data Engineering lifecycle?
It has these stages:
1. **Generation:** data is created (apps, sensors, databases).
2. **Ingestion:** data is collected and brought into the system.
3. **Storage:** data is saved.
4. **Processing:** data is cleaned and transformed.
5. **Serving:** data is delivered to users and tools.

**Monitoring and governance** (security, quality, rules) run across all stages.

[⬆️ Back to index](#table-of-contents)


### Q4. What is the difference between Data Engineering and Data Science?
- **Data Engineering** builds the infrastructure and pipelines that move and prepare data.
- **Data Science** uses that data to find insights and build predictive models.

Simple idea: engineers build the road; scientists drive on it.

[⬆️ Back to index](#table-of-contents)


### Q5. What is the difference between Data Engineering and Data Analysis?
- **Data Engineering** builds and maintains the systems that deliver data.
- **Data Analysis** reads and interprets the data to help the business make decisions.

[⬆️ Back to index](#table-of-contents)


---

## 2. Pipelines, Ingestion, and ETL

### Q6. What is a data pipeline?
A data pipeline is an automated process that moves data from a source to a destination. Common stages are:
1. Ingestion
2. Validation
3. Transformation
4. Storage
5. Monitoring

[⬆️ Back to index](#table-of-contents)


### Q7. What is the difference between a data pipeline and an ETL pipeline?
- A **data pipeline** is the general idea: any automated movement of data.
- An **ETL pipeline** is one specific type. It transforms the data *before* loading it into the destination.

Every ETL pipeline is a data pipeline, but not the other way around.

[⬆️ Back to index](#table-of-contents)


### Q8. What are structured, semi-structured, and unstructured data?
| Type | Description | Examples |
|---|---|---|
| Structured | Fixed schema, rows and columns | SQL tables, CSV |
| Semi-structured | Has tags or keys, but flexible shape | JSON, XML |
| Unstructured | No fixed format | Text, images, audio, video |

[⬆️ Back to index](#table-of-contents)


### Q9. What is the difference between OLTP and OLAP?
- **OLTP** (Online Transaction Processing): handles many small, fast operations for daily business, such as placing an order. It works with current data.
- **OLAP** (Online Analytical Processing): handles complex queries over large amounts of historical data, such as monthly sales reports.

[⬆️ Back to index](#table-of-contents)


### Q10. What is data ingestion?
Data ingestion is the process of collecting data from sources and loading it into a storage system. It can be done in **batches** (groups of data at set times) or by **streaming** (data arrives continuously).

[⬆️ Back to index](#table-of-contents)


### Q11. What are the common data ingestion methods?
- **Batch:** load large amounts of data on a schedule (for example, every night).
- **Real-time streaming:** process each event as soon as it arrives.
- **Micro-batch:** load very small batches very often (for example, every few seconds).
- **Change Data Capture (CDC):** capture only the changes in a database.
- **API-based:** pull or receive data through APIs.
- **File-based:** load files such as CSV or JSON.

[⬆️ Back to index](#table-of-contents)


### Q12. What is the difference between batch processing and stream processing?
| | Batch | Stream |
|---|---|---|
| Data | Large groups, processed together | One event at a time |
| Timing | On a schedule | Continuous |
| Latency | High (minutes to hours) | Low (milliseconds to seconds) |
| Example | Nightly sales report | Fraud detection |

[⬆️ Back to index](#table-of-contents)


### Q13. What is the role of Apache Kafka in Data Engineering?
Kafka is a distributed platform for streaming events. Its main benefits are:
- **Publish-subscribe:** producers send messages to topics, and consumers read them.
- **Scalable and replicated:** it handles large volumes and does not lose data if a server fails.
- **Decoupling:** producers and consumers do not depend on each other.
- **Real-time integration:** it connects many systems with low delay.

[⬆️ Back to index](#table-of-contents)


### Q14. What is Change Data Capture (CDC)?
CDC detects inserts, updates, and deletes in a source database and sends them to other systems in near real time. This is faster and lighter than copying the whole table again.

[⬆️ Back to index](#table-of-contents)


### Q15. What are the benefits and challenges of ingesting data from many sources?
**Benefits:** one central place for data, a complete view of the business, easier analysis.

**Challenges:**
- **Schema drift:** a source changes its structure without warning.
- **Data quality:** different sources have different errors and formats.
- **Security:** each source needs safe access and protection.

[⬆️ Back to index](#table-of-contents)


### Q16. What are the stages of ETL?
- **Extract:** read data from the sources (all of it, or only new and changed data).
- **Transform:** clean it, make formats the same, and apply business rules.
- **Load:** write the data to the destination (all of it, or only the new data).

[⬆️ Back to index](#table-of-contents)


### Q17. What is the difference between ETL and ELT?
- **ETL:** transform the data first, then load it.
- **ELT:** load the raw data first, then transform it inside the target system (for example, a cloud warehouse).

ELT is common today because modern warehouses are powerful and can transform large data quickly.

[⬆️ Back to index](#table-of-contents)


### Q18. What data quality checks are common?
- **Null check:** no missing values where they are required.
- **Duplicate check:** no repeated records.
- **Schema and type check:** columns and data types are as expected.
- **Range check:** values are inside valid limits (for example, age is not negative).
- **Referential integrity:** foreign keys point to existing records.
- **Uniqueness:** unique fields have no repeated values.
- **Business rules:** data follows company rules.

[⬆️ Back to index](#table-of-contents)


### Q19. What is idempotency in a data pipeline?
A job is **idempotent** if running it again gives the same result, with no duplicate data. This is important because pipelines often need retries after failures.

[⬆️ Back to index](#table-of-contents)


### Q20. What are some tools used for ETL?
- **Apache NiFi:** moves and routes data with a visual interface.
- **AWS Glue:** a managed (serverless) ETL service from Amazon Web Services. It finds, prepares, and moves data.
- **Apache Airflow:** schedules and organizes pipeline tasks (orchestration).
- **dbt:** transforms data using SQL inside the warehouse.

[⬆️ Back to index](#table-of-contents)

---

## 3. General Interview Questions (DataCamp)

### D1. What makes you the best candidate for this position?
**How to answer:** Connect your experience to the job description. Mention skills such as building data pipelines, data modeling, and ETL. Research the company first, so you know what the hiring manager wants.

**Example:** "I have three years of experience building ETL pipelines in Python and SQL. I also worked with cloud tools. I read that your team is moving to the cloud, so my experience can help you right away."

[⬆️ Back to index](#table-of-contents)

### D2. What are the daily responsibilities of a data engineer?
**How to answer:** Describe the typical work, then add examples from your past jobs:
- Build and maintain databases and data solutions for business needs.
- Develop and monitor data pipelines.
- Keep data clean and reliable.
- Improve system performance.
- Follow data governance and security rules.

[⬆️ Back to index](#table-of-contents)

### D3. What is the toughest thing about being a data engineer?
**How to answer:** Pick a real challenge and explain how you handle it. Common challenges are:
- Tools change very fast, so you must keep learning.
- Governance and security rules are strict.
- You need a disaster recovery plan.
- Business goals and technical limits can conflict.
- Large volumes of data are hard to manage while keeping good quality.

[⬆️ Back to index](#table-of-contents)

### D4. What data tools or frameworks do you have experience with? Do you prefer some over others?
**How to answer:** Name only tools you have really used. Group them by category:
- Databases and data warehouses
- Orchestration and pipelines
- Cloud platforms
- Transformation tools
- Batch and streaming processing

Explain why you prefer some tools (for example, "I prefer dbt because it makes SQL easy to test"). The interviewer wants to see your real experience.

[⬆️ Back to index](#table-of-contents)

### D5. How do you stay updated with the latest trends in data engineering?
**How to answer:** Say how you keep learning and name specific sources:
- Newsletters and blogs
- Online communities
- Webinars and conferences
- Online courses

**Example:** "I read two data newsletters every week and I take one online course every few months."

[⬆️ Back to index](#table-of-contents)

### D6. Can you describe a time when you worked with a cross-functional team?
**How to answer:** Give one real example. Work with other teams, such as data scientists, analysts, or IT, is common. Show:
- Your **communication** skills.
- That you understand **other points of view**.
- The **challenge** you faced.
- How you helped the project **succeed**.

**Tip:** Use the STAR method: Situation, Task, Action, Result.

[⬆️ Back to index](#table-of-contents)
