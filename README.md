<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Insurance Claims Data Warehouse

**Project Link:** [View Project](https://learn.nextwork.org/projects/4571746c-c90c-4161-9d58-8837413db056)

**Author:** Mel Mendez  
**Email:** mel.mendez37@gmail.com

---

![Image](https://learn.nextwork.org/triumphant_beige_noble_prickly_pear/uploads/4571746c-c90c-4161-9d58-8837413db056_qftnusqe)

## Building an Insurance Claims Data Warehouse

### Project goals and motivation

In this project, I'm building an ETL pipeline that extracts 1000 raw insurance claims records, transforms them using pandas, and load them to a star schema in PostgreSQL with four dimension tables and one fact table so that I can run analytical queries and spot insurance fraud rates, identify severity patterns and high-risk customer segments.

## Setting Up the Project Environment

### Environment and database setup

In this step, I will set up the project directory, install Python dependencies, create the PostgreSQL data warehouse database, set up the file structure and download the source data in order to build the ETL pipeline.

![Image](https://learn.nextwork.org/triumphant_beige_noble_prickly_pear/uploads/4571746c-c90c-4161-9d58-8837413db056_g4m7f76h)

## Extracting and Profiling the Raw Data

### Extraction approach

In this step, I'm extracting the insurance claims CSV into a pandas DataFrame and checks the data for quality issues (ex. missing value patterns and data types) so that I can understand how to fix them.

![Image](https://learn.nextwork.org/triumphant_beige_noble_prickly_pear/uploads/4571746c-c90c-4161-9d58-8837413db056_c8b370iz)

### Data quality issues discovered

After data profiling, I found that the dataset uses '?' for null/missing values which is unrecognizable for Pandas. Dates are stored as object instead of a datetime type, and fraud_reported uses Y and N strings instead of boolean True/False values. 

## Transforming and Modeling the Data

### Transformation strategy

In this step, I'm cleaning raw data by replacing placeholders, converting types, and parsing dates, standardizing categorical values and create derived columns for severity tiers and age groups, and split the cleaned DataFrame into dimension and fact DataFrames matching the star schema design so that the data is ready for easier analysis.

![Image](https://learn.nextwork.org/triumphant_beige_noble_prickly_pear/uploads/4571746c-c90c-4161-9d58-8837413db056_9eqr8p75)

### Surrogate key generation for dimension tables

Each dimension DataFrame gets a 1-based index that will become its surrogate primary key in PostgreSQL.

## Designing and Loading the Star Schema

### Star schema design decisions

In this step, I'm writing the DDL (Data Definition Language) that creates the star schema so that I can execute it against my PostgreSQL database through SQLAlchemy and load all rows into the database using pandas.

![Image](https://learn.nextwork.org/triumphant_beige_noble_prickly_pear/uploads/4571746c-c90c-4161-9d58-8837413db056_pkmkscke)

### Why dimension tables load first

I loaded dimensions first to avoid foreign key violations by making sure create_schema(engine) ran first to reset the tables, then process dimensions using the load() function before the fact table.

## Running Analytical Queries Against the Warehouse

### Business intelligence queries

In this step, I'm writing SQL queries that joins fact and dimension tables so that I can obtain insurance insights such as fraud rates, claim severity, top auto makes. Additionally, I'm adding the main block and run the entire pipeline end-to-end.

### The power of star schema joins

The query that shows the star schema's power is risk segmentation query within the run_queries function because it joins fact table with two dimension tables. This multi-dimensional grouping reveals which age group and state combinations file the highest average claims.

## Adding Production-Grade Data Quality Validation

![Image](https://learn.nextwork.org/triumphant_beige_noble_prickly_pear/uploads/4571746c-c90c-4161-9d58-8837413db056_iew97lqs)

### Row count reconciliation in action

In this project extension, the check that would catch dropped rows is the referential integrity data quality check. Referential integrity means every foreign key in fact_claims points to a row that actually exists in the corresponding dimension table. An orphan record (a foreign key pointing to nothing) means my JOINs will silently drop rows from query results.

## Reflections and Takeaways

### Key tools and concepts

The key tools I used include: PostgreSQL, Python environment (pandas, sqlalchemy, psycopg2-binary), and project tools (etl_pipeline.py, schema.sql, and data/insurance_claims.csv). Key concepts I learnt include setting up the project environment which included dependencies and tools necessary before building the entire pipeline, extracting and profiling the raw dataset to identify data quality issues that needs addressing, cleaning the data and splitting them into fact and dimension DataFrames for matching the star schema design, writing the SQL schema file defining the fact and dimension tables to be loaded the PostgreSQL database, and creating analytical and multi-join risk segmentation (customers, policies, claims) queries to answer business questions.

### Time and challenges

This project took me approximately a day to complete. The most challenging part was accessing my PostgreSQL database which led to having problems within the virtual environment. This is because the initial setup for PostgreSQL was not installed using Homebrew.

I did this project today to learn how to setup a Python environment locally and build a complete end-to-end pipeline for me to practice my data engineering skills.

---

*Built with [NextWork](https://learn.nextwork.org) - [View this project](https://learn.nextwork.org/projects/4571746c-c90c-4161-9d58-8837413db056)*
