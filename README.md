# Philippine Tech Skills Demand Tracker

## Problem Statement

I want to answer: **"What technical skills are most frequently requested in Philippine technology job postings, and how have these skill demands changed over time?"**

## Audience

This project is intended for students, career shifters, job seekers, recruiters, and educators who want to understand the current demand for technical skills in the Philippine job market. The insights can help learners prioritize the right technologies to study and assist recruiters and training providers in identifying industry trends.

## KPI or Main Metric

The main metrics for this project include:

* Frequency of requested technical skills (e.g., Python, SQL, AWS, Azure, Spark, Power BI)
* Number of job postings requiring each skill
* Most in-demand programming languages, databases, cloud platforms, and tools
* Trends in skill demand over time across all technology roles

## Data Source Notes

### Primary Source

- **Name:** Adzuna Jobs API
- **URL:** https://developer.adzuna.com/
- **Format:** JSON (via REST API)
- **Coverage:** Live and historical job postings in the Philippines; updated daily; includes job title, description, company, location, and salary where available
- **Why it fits the problem:** The API allows querying Philippine technology job postings by keyword, enabling extraction of skill mentions directly from job descriptions across all tech roles
- **Known limitations:** Free tier is limited to 1,000 requests/day; historical data depth may vary; some postings may not specify skills explicitly and require NLP parsing

### Fallback Source

- **Name:** Kaggle — Philippine Technology Job Postings Dataset
- **URL:** https://www.kaggle.com/datasets
- **Format:** CSV
- **Coverage:** Varies by dataset; typically includes job title, required skills, company, and location for Philippine-based tech roles
- **Why it fits the problem:** Provides a ready-to-analyze structured dataset of tech job postings that can be used to validate or supplement API-sourced data
- **Known limitations:** Datasets may be static snapshots and not updated regularly; coverage period and completeness depend on the specific dataset chosen

## First Pull Path

The first data pull will use the **Adzuna Jobs API** with the following approach:

- **Endpoint:** `GET https://api.adzuna.com/v1/api/jobs/ph/search/{page}`
- **Query keywords:** `"data engineer"`, `"software engineer"`, `"devops"`, `"cloud engineer"`, `"machine learning"`, `"business intelligence"`
- **Tool:** Python `requests` library
- **Output:** Raw JSON responses saved to `data/raw/adzuna_raw_<date>.json`
- **Script:** `scripts/ingest.py`

If the Adzuna API is unavailable or rate-limited, the fallback is to download a relevant CSV dataset from Kaggle and place it in `data/raw/` with a timestamp in the filename.

## Possible Final Dashboard

The final dashboard will provide an interactive view of the Philippine technology job market. Users will be able to:

* View the most in-demand skills across all technology roles (e.g., Data Engineering, Software Engineering, DevOps, Cloud, ML/AI, QA, BI, and more)
* Explore trends in skill demand over time
* Filter and compare demand across different job roles and categories
* Identify the most commonly requested programming languages, databases, cloud platforms, and development tools
* Gain insights to support career planning and learning decisions
