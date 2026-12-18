# Exploratory Data Analysis w/ SQL: Job Market Analysis

![Project 1 Overview](../Images/1_1_Project1_EDA.png)


A SQL project analyzing the data engineer job market using real world job posting data. It demonstrates my ability to **write production-quality analytical SQL, design efficient queries, and turn business questions into data-driven insights**.

markdown
## Problem & Context

Someone preparing for data engineering roles has limited time and many tools to choose from. This project uses job posting data to answer three questions:

- Which skills are most in demand for data engineers?
- Which skills command the highest salaries?
- Which skills offer the best balance of demand and pay?

![Data Warehouse Schema](../Images/1_2_Data_Warehouse.png)

## Executive Summary

| Question | Query |
|---|---|
| Which skills are most in demand? | [`01_top_demanded_skills.sql`](./01_top_demanded_skills.sql) |
| Which skills pay the most? | [`02_top_paying_skills.sql`](./02_top_paying_skills.sql) |
| Which skills balance demand and pay? | [`03_optimal_skills.sql`](./03_optimal_skills.sql) |


## Key Findings

- **SQL and Python** lead demand, with over 1,100 postings each in the combined analysis.
- **Terraform** ranks first on the combined score, with a $184K median salary across 193 postings.
- **AWS, Spark and Airflow** pair solid demand with median salaries of $137K to $150K.
- **Kafka** has a high median salary of $145K across 292 postings.

## Data Model

The data follows a star schema:

| Table | Type | Contents |
|---|---|---|
| `job_postings_fact` | Fact | Job titles, locations, salaries and dates |
| `company_dim` | Dimension | Company details |
| `skills_dim` | Dimension | Skill names and types |
| `skills_job_dim` | Bridge | Links job postings to skills |


## SQL Techniques

### Query Design & Optimization

- **Complex Joins**: Multi-table `INNER JOIN` operations across `job_postings_fact`, `skills_job_dim`, and `skills_dim`
- **Aggregations**: `COUNT()`, `MEDIAN()`, `ROUND()` for statistical analysis
- **Filtering**: Boolean logic with `WHERE` clauses and multiple conditions (`job_title_short`, `job_work_from_home`, `salary_year_avg IS NOT NULL`)
- **Sorting & Limiting**: `ORDER BY` with `DESC` and `LIMIT` for top-N analysis

### Data Analysis Techniques

- **Grouping**: `GROUP BY` for categorical analysis by skill
- **Mathematical Functions**: `LN()` for natural logarithm transformation to normalize demand metrics
- **Calculated Metrics**: Derived optimal score combining log-transformed demand with median salary
- **HAVING Clause**: Filtering aggregated results (skills with >= 100 postings)
- **NULL Handling**: Proper filtering of incomplete records (`salary_year_avg IS NOT NULL`)

## Tools

**DuckDB** · **SQL** · **VS Code** · **Git and GitHub**