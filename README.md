# Learning Log

A daily log of what I worked on and learned (outside of project commits).

## 2026-12-14
- DataLemur SQL

## 2026-12-13
- Review Udemy Section 16 practice exam v1.1

## 2026-12-12
- Udemy Section 16 practice exam v1.1

## 2026-12-11
- DataLemur SQL + LC Python (Stack)

## 2026-12-10
- DataLemur SQL + LC Python (Stack)

## 2026-12-09
- DataLemur SQL + LC Python (Hash Map / Set)

## 2026-12-07
- LC Python (Prefix Sum)

## 2026-12-06
- DataLemur SQL

## 2026-12-05
- DataLemur SQL + LC Python (Sliding Window)

## 2026-12-04
- DataLemur SQL + LC Python (Sliding Window)

## 2026-12-03
- DataLemur SQL + LC Python (Two Pointers)

## 2026-12-02
- DataLemur SQL + LC Python (Two Pointers)
- Tutorials Dojo Section-Based Exam --Data Security and Governance (DEA-C01)

## 2026-12-01
- Tutorials Dojo Section-Based Exam --Data Operations and Support (DEA-C01)
- DataLemur SQL + LC Python (Array/String)

## 2026-11-30
- LC SQL 50 (Advanced Select and Joins, Subqueries, Advanced String Functions / Regex / Clause)
- Tutorials Dojo Section-Based Exam --Data Ingestion and Transformation (DEA-C01)

## 2026-11-29
- K&M AWS DEA-C01 Practice Test 1 Review
- LC SQL 50 (Basic Aggregate Functions, Sorting and Grouping)

## 2026-11-28
- K&M AWS DEA-C01 (Practice Test 1)
- LC SQL 50 (Select, Basic Joins)

## 2026-11-27
- K&M AWS DEA-C01 (Developer Tools, Everything Else, Wrapping Up)

## 2026-11-26
- K&M AWS DEA-C01 (Machine Learning)

## 2026-11-25
- K&M AWS DEA-C01 (Management and Governance)

## 2026-11-24
- K&M AWS DEA-C01 (Networking and Content Delivery)

## 2026-11-23
- K&M AWS DEA-C01 (Security, Identity, and Compliance)

## 2026-11-22
- K&M AWS DEA-C01 (Analytics, Application Integration)

## 2026-11-20
- K&M AWS DEA-C01 (Containers)

## 2026-11-19
- K&M AWS DEA-C01 (Migration and Transfer, Compute)

## 2026-11-18
- Tutorials Dojo Section-Based Exam --Data Store Management (DEA-C01)

## 2026-11-17
- Kane & Maarek AWS DEA-C01 prep (Introduction, Data Engineering Fundamentals, Storage, Database)

## 2026-11-15
- Took DEA-C01 baseline practice exam

## 2026-11-11
- Define target titles and research

## 2026-11-09
- Review mock interview answers

## 2026-11-08
- Mock interview on project

## 2026-11-07
- Finish national defense spending project and final review

## 2026-10-22
- Grouping data plan questions into summary tables for the final phase of the project: PowerBI

## 2026-10-06
- Currently in the extraction/s3 phase of national-defense-spend project
- Running into issue potentially related to office code and federal account changes due to DATA Act and other earlier year changes

## 2026-09-20
- Cleaning and categorizing the sample data by associating columns with respective fact and dimension model.
- Exploring usa spend api end points, decided on using download generation endpoint instead of row-level JSON as it caps at 10,000 records per query

## 2026-09-18
- So far have 19 core quetions across 13 categories for our project to answer. We have an additional 13 questions in the backlog
- Pull and review 050 contract/IDV sample data (bulk archive file)

## 2026-09-17
- Write out data plan, at least 2 questions per category

## 2026-09-16
- Decided on a project analyzing the US Federal Spending
- Deciding the agency scope, award type scope, and other angles this project will take

## 2026-09-15
- Researching ideas for capstone project

## 2026-09-11
- Set up local Airflow via Docker Compose (WSL2, Docker Desktop). Make sure to use UTF-8/ASCII for AIRFLOW_UID in .env

## 2026-09-10
- Store raw data in s3 and query it directly with Athena

## 2026-09-09
- Setting up AWS Redshift, learning about setting policies through root user / IAM user
- Migrated de-market-analysis to AWS: S3, IAM roles, Redshift Serverless, dbt (new `redshift` target alongside local DuckDB).

## 2026-09-07
- Finish de-market-analysis project, push to github
- Learn AWS Core Services: basics of AWS IAM, S3, and VPC

## 2026-08-23
- Start data engineering market analysis project to build in dbt and gain insight

## 2026-08-22
- Learn dbt Generic and Singular tests, use dbt AI for data test generation
- Test sources for data integrity, test models for transformation integrity
- Finish documentation and deployment sections
- Finished dbt Fundamentals (dbt Studio) course

## 2026-08-21
- Learn dbt Understanding Sources and Data Testing (unique, not_null, accepted_values, relationships)

## 2026-08-20
- Learn dbt concepts on models, modularity, the ref Macro, naming conventions (src, stg, int, fct, dim), and dbt cmds

## 2026-08-19
- dbt and SnowFlake set up, working on dbt models

## 2026-08-18
- Finished the EIA STEO analysis project: refactored the pipeline into functions (extract, clean, reshape, compute_metrics, compute_correlation, generate_graph, export_results)
- Started this learning log
- Start dbt Fundamentals (dbt Studio)
